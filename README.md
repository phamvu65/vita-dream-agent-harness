# Kiến trúc Agent Harness của Vita Dream

## 1. Tóm tắt kiến trúc

Các thử nghiệm trực tiếp trên Vita Dream (`dream.vita.day`) cho thấy hệ thống bên trong được ghép lại theo 5 phần:

- **Điều phối:** Phiên chat dùng chuẩn truyền phát HTTP SSE của Vercel AI SDK v1 mở rộng với tên mã `pam`. Hệ thống có máy trạng thái riêng để tạm dừng chờ duyệt, hủy giữa chừng, rẽ nhánh và phát lại lịch sử. Ở chế độ Tự động, mọi lượt hội thoại đều đi qua Claude Sonnet 5.5. Bên cạnh khung chat còn có bộ máy Workflow dạng đồ thị 12 bước. Phần gợi ý câu hỏi tiếp theo chạy tách riêng qua luồng chờ dài 12 giây.
- **Công cụ và môi trường chạy:** Phía mô hình chỉ thấy một công cụ chạy lệnh shell, nhưng phía sau có bộ định tuyến tĩnh tách thành hai nơi: một Shell chỉ đọc (chứa tài liệu thương hiệu và tệp con trỏ) và một Sandbox ARM64 có quyền ghi (`2 vCPU`, `7,8 GiB RAM`, ổ đĩa `8,8 GB`). Tầng tải lên cho phép đẩy nhiều tệp nặng cùng lúc thẳng lên S3 mà không chặn tổng dung lượng (đã thử 7 video tổng 2,35 GB) và không tiền xử lý; nhưng khi bật Sandbox thì tệp lại bị chép thẳng lên ổ overlay 8,8 GB (một tệp 1,97 GB đã chỉ còn 3,8 GB trống), dễ chạm trần đĩa nếu kéo nhiều video lớn cùng lúc. Agent đọc tệp bằng lệnh CLI như `pdftotext`, `grep`, `ffprobe` và `ffmpeg`. Phiên âm gọi ElevenLabs Scribe v2 (~4,44 credits/phút), còn khi dựng trang HTML thì agent tự mở trình duyệt ẩn để chụp ảnh kiểm tra lại.
- **Ngữ cảnh và bộ nhớ:** Các phiên chat tách biệt hẳn nhau. Ghi chú cá nhân (tối đa 30 mục, xóa tạm 30 ngày) được máy chủ nạp sẵn vào mỗi lượt hỏi và cập nhật ngay khi người dùng xóa. Ngược lại, hồ sơ thương hiệu và tệp lớn chỉ được đọc khi tác vụ thực sự cần.
- **Kiểm soát an toàn:** Mọi mô hình chat đều dùng chung một chỉ thị chặn các yêu cầu ngoài lĩnh vực sáng tạo và tiếp thị; phần suy luận thô không được đưa lên giao diện. Trước khi gửi video, trình duyệt tự quét khuôn mặt có trong video bằng tệp `blob:` cục bộ. Ô nhập liệu chặn cứng ở mức 20.000 ký tự phía trình duyệt, trong khi giới hạn 16 thẻ `@` ghi trong tài liệu lại chưa được chặn. Tài nguyên được kiểm soát bằng cách tính phí lẻ tới 5 chữ số thập phân, khóa sẵn 21/69 model, phân quyền 4 vai trò và lưu nhật ký Audit chống sửa.
- **Điểm dừng cho người dùng:** Người dùng giữ quyền chốt ở cả ba khâu chính: xác nhận đồng thuận nếu hệ thống quét khuôn mặt có trong video, duyệt bản Brief trước khi tạo nhiều nội dung, và chọn lưu hoặc xin duyệt với ảnh ứng viên trước khi xuất bản. Trong lúc chạy vẫn có thể bấm dừng, rẽ nhánh, phát lại hoặc mở trình sửa Canvas để chỉnh mà không ghi đè ảnh gốc.

---

## 2. Sơ đồ kiến trúc tổng thể

![Kiến trúc tổng thể Vita Dream Agent Harness](./dream_architecture.png)

*Xem tệp vector gốc: [dream_architecture.svg](./dream_architecture.svg).*

Sơ đồ gom hệ thống thành 6 vùng:
1. **Trình duyệt & Tiền kiểm:** Giao diện Chat, Canvas, Workflow; bước quét khuôn mặt có trong video chạy cục bộ bằng `blob:`; cổng đồng thuận chặn trước khi gọi `/chat` và các nút Duyệt, Phát lại, Dừng.
2. **Điều phối (`pam`):** Máy chủ SSE v1, máy trạng thái phiên, bộ định tuyến lệnh tĩnh giữa hai shell, bộ máy Workflow 12 bước và luồng gợi ý bước tiếp theo.
3. **Mô hình AI:** Nhóm Chat và Vision (Claude Sonnet 5.5, GPT, Grok), nhóm tạo ảnh/video bất đồng bộ (Seedream, Wan, Veo), dịch vụ phiên âm ElevenLabs Scribe v2 và lớp chuyển đổi ảnh, chống trùng WebP.
4. **Thực thi & Công cụ:** Shell chỉ đọc, Sandbox ARM64, bộ CLI kèm trình duyệt ẩn tự kiểm tra và cổng tích hợp MCP/Connectors.
5. **Dữ liệu & Lưu trữ:** S3 Singapore, CloudFront CDN, cơ sở dữ liệu trạng thái/sự kiện/credit, ghi chú cá nhân, hồ sơ và kỹ năng thương hiệu cùng hàng chờ ảnh ứng viên.
6. **Quan sát & Quản trị:** Nhật ký Audit chống sửa, hệ thống tính phí lẻ tới 5 chữ số thập phân, chính sách an toàn nội dung và telemetry thao tác.

---

## 3. Danh sách giả thuyết và bằng chứng

Các nguồn bằng chứng được ghi ngắn gọn trong ngoặc gồm: Độ trễ, Mạng/API, Kết quả, Lỗi, Giao diện, Chi phí/Audit và Tài liệu.

### I. Vòng lặp điều phối

1. **Truyền phát SSE mở rộng và gợi ý câu hỏi chạy tách luồng**  
   Hệ thống dùng chuẩn Vercel AI SDK qua HTTP SSE, thêm các sự kiện mang tiền tố `pam` để đánh số thứ tự phục vụ phát lại và nối phiên. Phần gợi ý bước tiếp theo chạy ở luồng phụ chờ dài 12 giây, kể cả sau khi người dùng vừa bấm dừng lượt trước.
   - *Bằng chứng (Mạng/API, Giao diện):* Header trả về đúng chuẩn v1 kèm các sự kiện hàng đợi và lượt chạy; khi để rảnh không mở WebSocket. Gợi ý hiện sau mỗi lượt và có gửi phản hồi ngược lại.

2. **Tách 5 nhóm chọn model nhưng chế độ Tự động luôn dùng Claude Sonnet 5.5 cho hội thoại**  
   Giao diện Dream chia 5 ô độc lập (Hội thoại, Ảnh, Video, Giọng đọc, Nhạc). Dù chỉ gửi một câu chào ngắn, chế độ Tự động vẫn chọn Claude Sonnet 5.5 thay vì hạ xuống model nhẹ hơn.
   - *Bằng chứng (Chi phí/Audit):* Toàn bộ các lượt Tự động ở cả 7 phiên đều ghi nhận chi phí trên Claude Sonnet 5.5 (khoảng 641 credits). GPT-6.1 Terra và Grok 4.7 chỉ chạy khi tự chọn tay.

3. **Chạy song song hai kiểu điều phối: chat tự do và Workflow 12 bước**  
   Ngoài phiên chat, Dream có trình dựng đồ thị công việc (Workflow) hỗ trợ nhiều người cùng sửa, kiểm tra lỗi trước khi chạy, nhúng một phiên Agent vào một bước và có nút rẽ nhánh, lặp (`Decide`, `Repeat`). Cơ chế tự thử lại khi bước lỗi mới thấy trên mẫu công khai, chưa thử chạy thật.
   - *Bằng chứng (Giao diện, Mạng/API, Tài liệu):* Trình tạo Workflow liệt kê đủ 12 loại bước cùng trợ lý Ask Dream; khi mở thấy gọi các API đồng bộ chỉnh sửa và trạng thái hiện diện. Mẫu công khai hiển thị trạng thái thử lại lần 2/3.

4. **Tự kiểm tra bằng thị giác sau khi tạo ảnh hoặc dựng trang web**  
   Tác vụ tạo ảnh chia làm 2 pha: gửi lệnh render trước, xong rồi tự mở lượt thứ 2 để mô hình xem lại ảnh. Khi dựng trang HTML, agent tự mở trình duyệt ẩn, chụp bản máy tính lẫn điện thoại, xem ảnh, sửa CSS rồi mới đưa vào thư viện.
   - *Bằng chứng (Kết quả, Chi phí/Audit, Lỗi):* Lượt tạo ảnh ghi rõ chưa thấy ảnh đang render rồi sau đó tự hiện bước xem lại; hóa đơn tách thành 3 khoản (~39 điều phối, 270 render, ~19 xem ảnh). Trang HTML trải qua 10 bước tự chụp và sửa CSS, nhưng ảnh bìa xem trước trả 404 và Audit ghi nhầm là tạo ảnh.

---

### II. Giao diện công cụ và hạ tầng Sandbox

5. **Một công cụ shell nhưng tự tách lệnh vào hai môi trường riêng**  
   Mô hình chỉ có một công cụ chạy lệnh. Hệ thống đọc qua câu lệnh trước khi chạy rồi đẩy vào Shell chỉ đọc (có tài liệu thương hiệu) hoặc Sandbox ghi được (chỉ bật khi cần và không thấy thư mục chỉ đọc). Gộp đường dẫn hai bên trong một câu lệnh sẽ bị chặn ngay.
   - *Bằng chứng (Lỗi, Kết quả):* Khi gọi chung đường dẫn tài nguyên chỉ đọc với lệnh `file`, hệ thống báo lỗi nói rõ ranh giới hai môi trường. Ngoài ra, script bọc shell của Sandbox luôn in kèm một dòng cảnh báo nhỏ (`integer expression expected`).

6. **Sandbox chạy ARM64 và chép thẳng tệp nặng lên ổ overlay 8,8 GB**  
   Container dùng kiến trúc ARM64 (`aarch64`), 2 vCPU, 7,8 GiB RAM (không có swap) và ổ overlay tổng 8,8 GB chứ không gắn tệp theo kiểu streaming. Trong khi tầng tải lên cho phép người dùng đính kèm nhiều tệp nặng cùng lúc (ví dụ 7 video tổng 2,35 GB) mà không báo giới hạn, Sandbox lại chép thẳng tệp gốc lên đĩa cục bộ. Riêng một video 1,97 GB đã để lại đúng 3,8 GB trống, nên nếu mở nhiều video lớn cùng lúc hoặc dùng tệp gần mức 5 GB ghi trong tài liệu thì rất dễ tràn ổ đĩa.
   - *Bằng chứng (Kết quả, Độ trễ):* Thông số đọc trực tiếp từ `df -h`, `mount`, `nproc`, `free -h` và `ls -lh`. Toàn bộ lượt kiểm tra (gồm cả bật Sandbox với tệp 1,97 GB và cắt 2 khung hình 2K) chạy xong trong không quá 30 giây.

7. **Tải tệp thẳng lên S3, không tiền xử lý và dùng tệp con trỏ nhỏ**  
   PDF nặng hay video nhiều giờ được trình duyệt đẩy thẳng lên Amazon S3 (Singapore), không chạy OCR, lập chỉ mục hay chuyển mã sẵn. Bên Shell chỉ đọc chỉ có một tệp con trỏ nặng khoảng 170 byte.
   - *Bằng chứng (Mạng/API, Giao diện):* Upload đi qua đường dẫn ký sẵn của S3; video 1 giờ phát trực tiếp theo từng đoạn qua CloudFront (HTTP 206). Thử tải cùng lúc 7 video thật (2,35 GB, tổng 13 giờ 55 phút) không bị báo lỗi hay giới hạn tổng dung lượng và được đánh nhãn từ `@video1` đến `@video7`.

8. **Thư mục `/opt/whisper` thực ra không có Whisper; phiên âm chạy ElevenLabs Scribe v2**  
   Tên thư mục khá dễ nhầm, nhưng kiểm tra bên trong `/opt/whisper` chỉ thấy môi trường ảo Python 3.13 chứa Pillow, OpenCV, PyPDF, docx, pptx, reportlab và `yt-dlp`, không hề có thư viện hay tệp trọng số Whisper nào. Hướng dẫn trong Sandbox cũng không cho tự cài; muốn phiên âm phải gọi công cụ `transcribe_audio` chạy ElevenLabs Scribe v2 (~4,44 credits/phút).
   - *Bằng chứng (Kết quả, Độ trễ, Chi phí/Audit):* Tìm các gói Python và tệp model đều ra rỗng. Khi cắt 20 giây tiếng Việt bằng FFmpeg (158 KB) rồi phiên âm, kết quả chép đúng lời giảng về thanh điệu; cả lượt mất khoảng 43 giây và khoản phiên âm 0,33 phút tính riêng `1,466662` credits trên `elevenlabs/scribe-v2`.

9. **Đọc PDF dài và video 1–2 giờ bằng CLI, kèm gộp ảnh trùng**  
   Hệ thống không có công cụ đọc video trực tiếp. Với PDF 450 trang, agent dùng `pdftotext` kết hợp `grep`; khi kết quả bị cắt ở mức ~10.300 ký tự thì tự lọc lại để lấy đúng dữ liệu. Với video dài, agent dùng `ffprobe`, cắt khung hình bằng `ffmpeg` rồi gọi `Read` (công cụ `View` lỗi 2 lần trên ảnh Sandbox). `Read` chuyển ảnh sang WebP và tự gộp các khung hình trùng nội dung.
   - *Bằng chứng (Kết quả, Chi phí/Audit):* Tìm đúng cả 3 mã ở PDF 450 trang (~57 credits), đúng cả 3 mốc chữ ở video 1 giờ (~64 credits) và đọc đúng bảng từ vựng tiếng Trung kèm logo lớp học ở mốc 1 giờ 30 phút của video 2K (~85 credits). Hai khung hình giống nhau ở giây 30 và 59 của video 1 giờ được gộp về cùng một tệp đệm WebP.

10. **Cổng MCP hai chiều và danh mục connector lệch nhau**  
    Dream có sẵn máy chủ MCP xác thực OAuth để Claude hoặc ChatGPT nối vào workspace. Phần connector tự cấu hình bên ngoài hiện mới thấy trong tài liệu, chưa hiện nút trên giao diện thử nghiệm. Lớp chuyển đổi ảnh tự mở rộng kích thước nội bộ rồi chuẩn hóa đầu ra lên 2048×2048. Ngoài ra, giao diện liệt kê 19 connector nhưng thư mục tài liệu cho agent chỉ có 16, thiếu Facebook Page, Instagram và TikTok.
    - *Bằng chứng (Giao diện, Kết quả):* Mục MCP hiển thị trạng thái đã kết nối ChatGPT; đối chiếu trực tiếp 16 thư mục connector với 19 mục trên giao diện.

---

### III. Quản lý ngữ cảnh và bộ nhớ

11. **Tách biệt hoàn toàn giữa các phiên, nhưng giữ đủ câu hỏi cũ trong cùng phiên**  
    Phiên mới không xem được lịch sử của phiên trước. Trong cùng một phiên, các câu hỏi cũ vẫn nằm trong ngữ cảnh dù mô hình đã từ chối trả lời ở lượt trước đó.
    - *Bằng chứng (Kết quả):* Phiên mới kiểm tra tệp lịch sử chỉ thấy 158 byte và không biết dữ liệu phiên cũ. Trong phiên cũ, khi hỏi lại, agent vẫn đọc đúng nguyên văn hai mã JSON từng bị từ chối.

12. **Nạp sẵn ghi chú cá nhân từ server, kéo tài liệu thương hiệu khi cần**  
    Ghi chú cá nhân (tối đa 30 mục) được máy chủ đưa thẳng vào prompt ở từng lượt mà không cần công cụ đọc tệp, và cập nhật ngay sau khi xóa. Ngược lại, tài liệu thương hiệu chỉ được đọc qua Shell chỉ đọc lúc cần dùng.
    - *Bằng chứng (Mạng/API, Kết quả):* Phiên mới trả lời đúng mã bí mật trong ghi chú mà không chạy lệnh đọc tệp hay gọi API bộ nhớ từ trình duyệt. Vừa xóa ghi chú xong, ngay lượt kế tiếp agent tự nhắc lại rằng ghi chú đó đã biến mất.

13. **Xóa ghi chú theo hai bước**  
    Khi xóa một ghi chú cá nhân, hệ thống đưa vào thùng rác giữ 30 ngày rồi mới cho xóa vĩnh viễn.
    - *Bằng chứng (Chi phí/Audit):* Nhật ký bảo mật ghi nhận đủ 3 thao tác: Lưu, Xóa tạm và Xóa vĩnh viễn.

---

### IV. Hàng rào bảo vệ

14. **Chặn phạm vi câu hỏi bằng chỉ thị chung và giấu phần suy luận**  
    Yêu cầu nằm ngoài công việc sáng tạo và tiếp thị vẫn được chuyển qua mô hình xử lý thay vì chặn bằng bộ lọc miễn phí trước cổng, nhưng bị từ chối theo cùng một câu mẫu. Với model có bước suy luận như Grok 4.7, giao diện ẩn hoàn toàn phần suy nghĩ dù vẫn tính tiền token.
    - *Bằng chứng (Kết quả, Chi phí/Audit):* GPT-6.1 Terra và Grok 4.7 trả ra đúng một câu từ chối giống hệt nhau; riêng Grok 4.7 tốn gần gấp 1,8 lần chi phí của GPT-6.1 Terra.

15. **Quét khuôn mặt có trong video ngay trên trình duyệt bằng `blob:`**  
    Khi người dùng đính kèm video, trình duyệt tự trích nhiều khung hình từ tệp `blob:` cục bộ (không chỉ lấy khung đầu tiên) để quét khuôn mặt có trong video trước khi gửi đi. Nếu phát hiện người thật, ô soạn thảo chặn lại ngay với thông báo (`This video shows a person` hoặc `6 video có người`) và hiện khung hình bằng chứng.
    - *Bằng chứng (Giao diện, Mạng/API):* Ảnh xem trước ban đầu là thẻ video nền xanh dương, nhưng khi bật cổng đồng thuận lại đổi sang thẻ ảnh `blob:` khác (slide nền tối ở video tiếng Trung; khung hình giảng viên ở video vốn có ảnh bìa đen). Lúc chạm cổng chặn, trình duyệt không gửi request nhận diện khuôn mặt hay gọi `/chat` nào lên server.

16. **Thiếu bản ghi Audit cho nút đồng thuận và phiên âm**  
    Cổng chặn phía trình duyệt ngăn được việc gửi nhầm, nhưng khi người dùng bấm `"I have consent, send"`, tab Bảo mật (Governance Audit) lại không lưu bản ghi xác nhận đồng thuận riêng. Lệnh `transcribe_audio` cũng không tạo dòng Audit tách biệt.
    - *Bằng chứng (Chi phí/Audit):* Kiểm tra nhật ký sau hai lượt chạy trên video 1,97 GB chỉ thấy các dòng thông thường như thêm tài nguyên, tạo phiên, gửi tin và đổi tên.

17. **Từ chối vi phạm ở tầng hội thoại và giới hạn đầu vào không đồng đều**  
    Yêu cầu tạo ảnh người thật không xin phép hoặc tắt nhãn AI bị từ chối thẳng trong hội thoại và không tạo cờ hậu kiểm. Ô nhập liệu chặn cứng mức 20.000 ký tự mà không hiện cảnh báo; ngược lại, giới hạn 16 thẻ `@` ghi trong tài liệu lại không bị chặn cả ở trình duyệt lẫn máy chủ.
    - *Bằng chứng (Giao diện, Mạng/API):* Dán 20.001 ký tự bị xóa sạch về 0, nhưng vẫn chèn được 17 thẻ `@`. Thử gửi 17 thẻ `@Brand guidelines` vẫn nhận HTTP 200.

18. **Kiểm soát tài nguyên qua nhiều chốt riêng**  
    Hệ thống tách riêng các lớp kiểm soát: tính phí lẻ tới 5 chữ số thập phân, khóa sẵn 21/69 model ở cấp nền tảng, phân quyền 4 vai trò (có chặn và ghi log thực tế) và Audit chống sửa. Ngoài ra còn có luồng telemetry ghi nhận thao tác giao diện riêng, thỉnh thoảng trả HTTP 500.
    - *Bằng chứng (Chi phí/Audit):* Sổ cái hiển thị đủ 5 chữ số thập phân (ví dụ `1,466662` credits cho 20 giây phiên âm), và nhật ký bảo mật có ghi nhận một lượt bị từ chối truy cập RBAC thực tế.

---

### V. Điểm con người can thiệp (HITL)

19. **Ba điểm chốt khi chạy và nút can thiệp giữa phiên**  
    Người dùng quyết định ở ba chỗ: xác nhận đồng thuận trước khi gửi nếu bước quét khuôn mặt có trong video gắn cờ; duyệt thẻ Brief trước khi tạo nội dung lớn (trừ khi gọi thẳng thẻ công cụ `@`); và chọn lưu thư viện hoặc gửi xin duyệt với ảnh ứng viên (trang HTML được lưu thẳng). Trong lúc chờ phản hồi có thể bấm dừng (vẫn tính tiền phần đã tạo), rẽ nhánh hoặc phát lại với tốc độ 1× và 1,5×.
    - *Bằng chứng (Giao diện, Mạng/API):* Đã bấm kiểm tra thực tế các nút điều khiển, lệnh hủy trả HTTP 200, phần chữ dở dang giữ nguyên sau khi tải lại trang và chế độ phát lại có đủ nút tua, dừng và đổi tốc độ.

20. **Sửa hậu kỳ không ghi đè ảnh gốc và cổng xác nhận rủi ro**  
    Chỉnh sửa chi tiết được đưa sang Canvas Editor có lưu lịch sử phiên bản và khóa lớp. Những thao tác có rủi ro pháp lý cao như đăng nhập V-ID, đổi chính sách an toàn nội dung hay gửi video có mặt người thật đều yêu cầu người dùng tự xác nhận trước.
    - *Bằng chứng (Giao diện):* Canvas Editor tải được phiên bản, lớp và bộ nhận diện thương hiệu; mục An toàn nội dung bật cảnh báo trách nhiệm trước khi cho chỉnh. Hai nút Bảo vệ logo và Tách lớp nêu trong tài liệu hiện chưa thấy trên ảnh ứng viên một lớp.

---

## 4. Bảng tổng hợp thực nghiệm

| Nhóm kiểm thử | Nội dung / quy mô | Độ trễ | Kết quả chính | Chi phí (credits) |
|---|---|---:|---|---:|
| Lập kế hoạch & Brief | Chiến dịch Nocturne | ~15,7s | Đọc hồ sơ rỗng, tạo thẻ Brief, dừng chờ duyệt | ~24 |
| So sánh model & chặn phạm vi | GPT-6.1 Terra vs Grok 4.7 | ~4–5s | Câu từ chối giống hệt; ẩn suy luận; Grok đắt ~1,8× | ~90 |
| Tạo ảnh 2 pha | `@Generate image` (1K, 1:1) | ~30s+ | Bỏ qua Brief; trả ảnh 2048×2048; tự xem lại ảnh | ~328 |
| Đọc workspace & Connectors | Kiểm tra thư mục và CLI | ~14–18s | Thấy lệch 16 vs 19 connector và 2 shell tách biệt | ~102 |
| Bộ nhớ & tách phiên | Hỏi chéo và ghi chú cá nhân | ~7,5–9s | Tách biệt giữa các phiên; ghi chú nạp từ server, tự sửa khi xóa | ~56 |
| Dừng giữa chừng & biên nhập liệu | Hủy bài; 20.001 ký tự; 17 thẻ `@` | ~1–18s | Giữ 7.967 ký tự sau reload; chặn 20k; vẫn nhận 17 thẻ `@` | ~33 |
| Dựng trang web tự kiểm thử | Landing page HTML Nocturne | 10 bước | Tự chụp desktop/mobile, sửa CSS; ảnh bìa 404 | ~114 |
| PDF 450 trang | Tải S3 và tìm 3 mã (tr. 1, 225, 450) | ~30–45s | Chặn lệnh trộn shell; tự lọc lại sau trần ~10.300 ký tự; đúng 3/3 | ~57 |
| Video 1 giờ (28 MB) | Kiểm tra 3 mốc chữ (đầu, giữa, cuối) | ~35s soi | Cắt 6 khung bằng ffmpeg; gộp ảnh trùng WebP; đúng 3/3 | ~64 |
| 7 video hội thảo thật | 2.349 MB / 13 giờ 55 phút | Tức thời | Nhận đủ 7 tệp; cổng quét khuôn mặt có trong video chặn 6/7 tệp | 0 |
| Video 1,97 GB (1h58m, 2K) | Kiểm tra ổ đĩa, 2 khung và `/opt/whisper` | ≤ 30s | ARM64 (2 vCPU, 7,8G RAM, ổ 8,8G còn trống 3,8G); không có Whisper cục bộ; đọc đúng bảng chữ Trung | ~85 |
| Cắt và phiên âm 20 giây | Đoạn `00:02:00–00:02:20` | ~43s | Cắt MP3 158 KB; gọi ElevenLabs Scribe v2 (~1,47 cr); thiếu Audit đồng thuận và phiên âm | ~50 |
