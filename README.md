# Kiến trúc Agent Harness của Vita Dream

## 1. Tóm tắt Kiến trúc

Qua các phép thử thực nghiệm trực tiếp trên **Vita Dream** (`dream.vita.day`), kiến trúc agent harness dưới nắp máy được suy ra theo 5 trục chính:

- **Vòng lặp điều phối:** Vận hành trên luồng HTTP SSE theo chuẩn Vercel AI SDK v1 mở rộng (tên mã nội bộ `pam`), kèm máy trạng thái phiên (hỗ trợ tạm dừng chờ duyệt, hủy giữa chừng, rẽ nhánh và phát lại lịch sử). Chế độ Tự động (Auto) luôn chọn **Claude Sonnet 5.5** cho hội thoại; song song với phiên chat còn có bộ máy **Workflow DAG 12 bước**. Gợi ý bước tiếp theo chạy ở luồng phụ tách biệt qua cơ chế chờ dài 12 giây.
- **Giao diện công cụ & thực thi:** Phía mô hình chỉ nhìn thấy một công cụ chạy lệnh shell nhưng phía sau có bộ định tuyến tĩnh tách làm hai môi trường: **Shell chỉ đọc** (chứa hồ sơ thương hiệu và tệp con trỏ) và **Sandbox ARM64 có quyền ghi** (`2 vCPU`, `7,8 GiB RAM`, ổ overlay `8,8 GB`). Tệp nặng tải thẳng lên S3 không tiền xử lý và được xử lý bằng công cụ CLI (`pdftotext`, `grep`, `ffprobe`, `ffmpeg`); phiên âm gọi **ElevenLabs Scribe v2** (~4,44 credits/phút), còn dựng HTML tự kiểm thử bằng trình duyệt ẩn.
- **Ngữ cảnh & bộ nhớ:** Cô lập hoàn toàn giữa các phiên hội thoại, đồng thời dùng mô hình lai: máy chủ tiêm thẳng ghi chú cá nhân (tối đa 30 mục, cập nhật động sau khi xóa, thùng rác 30 ngày) vào mỗi lượt hội thoại, còn hồ sơ thương hiệu và tệp nhị phân nặng chỉ được kéo theo nhu cầu khi tác vụ cần.
- **Hàng rào bảo vệ:** Kết hợp chỉ thị khóa phạm vi nghiệp vụ dùng chung mọi model (ẩn hoàn toàn chuỗi suy luận thô), bộ **quét khuôn mặt có trong video** chạy cục bộ ngay trên trình duyệt bằng đối tượng `blob:` trước khi gửi lệnh, giới hạn cứng 20.000 ký tự phía trình duyệt (trong khi giới hạn 16 thẻ `@` chưa bị chặn), kế toán credit 5 chữ số thập phân, khóa 21/69 model, phân quyền RBAC 4 vai trò và nhật ký Audit chống chỉnh sửa.
- **Điểm con người can thiệp (HITL):** Bố trí ở cả 3 chặng chính (cổng đồng thuận tiền gửi khi phát hiện khuôn mặt có trong video, duyệt thẻ Brief trước khi tạo nội dung lớn, và duyệt ứng viên trước khi lưu thư viện / xuất bản), kết hợp khả năng dừng khẩn cấp, rẽ nhánh, phát lại lịch sử và chỉnh sửa hậu kỳ không phá hủy trên Canvas Editor.

---

## 2. Sơ đồ Kiến trúc Tổng thể

![Kiến trúc tổng thể Vita Dream Agent Harness](./dream_architecture.png)

*Tệp vector gốc: [dream_architecture.svg](./dream_architecture.svg).*

Sơ đồ chia thành 6 vùng chức năng:
1. **Trình duyệt & Tiền kiểm:** Giao diện hợp nhất (Chat, Canvas, Workflow), bộ **quét khuôn mặt có trong video** chạy cục bộ bằng `blob:`, cổng đồng thuận chặn trước khi gọi `/chat` và điều khiển Duyệt / Phát lại / Dừng.
2. **Điều phối (`pam`):** Máy chủ SSE v1 và máy trạng thái phiên, bộ định tuyến lệnh tĩnh phân luồng 2 shell, bộ máy Workflow DAG 12 bước và luồng gợi ý bước tiếp theo.
3. **Mô hình AI:** Nhóm Chat & Vision (Claude Sonnet 5.5, GPT, Grok), Tạo Ảnh / Video bất đồng bộ (Seedream, Wan, Veo), Phiên âm (ElevenLabs Scribe v2) và lớp chuyển đổi kích thước / chống trùng lặp WebP.
4. **Thực thi & Công cụ:** Shell chỉ đọc, Sandbox ARM64, bộ công cụ CLI & trình duyệt tự kiểm thử, cùng cổng tích hợp MCP / Connectors hai chiều.
5. **Dữ liệu & Lưu trữ:** Kho S3 Singapore, CloudFront CDN, CSDL trạng thái / sự kiện / credit, ghi chú cá nhân, hồ sơ & kỹ năng thương hiệu và hàng chờ ứng viên.
6. **Quan sát & Quản trị:** Nhật ký Audit chống chỉnh sửa, kế toán credit 5 chữ số thập phân, chính sách an toàn nội dung và telemetry ghi nhận thao tác.

---

## 3. Danh sách Giả thuyết kèm Bằng chứng

Quy ước nhãn bằng chứng: **Độ trễ**, **Mạng/API**, **Kết quả**, **Lỗi**, **Giao diện**, **Chi phí/Audit**, **Đối chiếu tài liệu**.

### I. Vòng lặp Điều phối

1. **Truyền phát SSE mở rộng và gợi ý bước tiếp theo tách luồng** *(Tin cậy: Cao)*  
   Dùng chuẩn Vercel AI SDK qua HTTP SSE kèm sự kiện riêng (tiền tố `pam`) đánh số thứ tự để phát lại và nối phiên. Gợi ý bước tiếp theo chạy ở luồng phụ (chờ dài 12 giây) và vẫn kích hoạt sau khi hủy lượt.  
   - *Bằng chứng:* **Mạng/API** — Header truyền phát v1 và các sự kiện hàng đợi/lượt chạy; không mở WebSocket khi rảnh. **Giao diện** — Gợi ý hiện sau mỗi lượt kèm phản hồi học lại.

2. **Bộ chọn 5 loại model độc lập, nhưng chế độ Tự động luôn neo Claude Sonnet 5.5 cho hội thoại** *(Tin cậy: Cao)*  
   Chế độ Dream tách 5 khe (Hội thoại, Ảnh, Video, Giọng đọc, Nhạc). Khi để Tự động, toàn bộ lượt hội thoại (kể cả câu chào 1 dòng) đều chạy Claude Sonnet 5.5.  
   - *Bằng chứng:* **Chi phí/Audit** — Mọi lượt Tự động trong cả 7 phiên thử nghiệm đều tính phí cho Claude Sonnet 5.5 (~641 credits); GPT-6.1 Terra và Grok 4.7 chỉ chạy khi ghim thủ công.

3. **Hai cơ chế song song: Phiên hội thoại linh hoạt và Workflow DAG 12 bước** *(Tin cậy: Cao về giao diện; Trung bình về thử lại)*  
   Workflow hỗ trợ cộng tác thời gian thực, kiểm tra hợp lệ trước khi chạy, nhúng một phiên Agent làm bước con và rẽ nhánh/lặp (Decide, Repeat).  
   - *Bằng chứng:* **Giao diện** — 12 loại bước kèm trợ lý Ask Dream. **Mạng/API** — Đồng bộ chỉnh sửa, hiện diện và kiểm tra luồng. **Đối chiếu tài liệu** — Mẫu công khai hiện nhãn thử lại (lần 2/3).

4. **Vòng lặp tự kiểm tra thị giác cho cả tạo ảnh lẫn dựng trang web** *(Tin cậy: Cao)*  
   Tạo ảnh gồm 2 pha (giao tác vụ → tự xem lại ảnh hoàn thiện). Dựng HTML thì tự mở trình duyệt ẩn, chụp ảnh màn hình máy tính và điện thoại, soi ảnh, sửa CSS rồi mới xuất bản.  
   - *Bằng chứng:* **Kết quả** — Tự xem ảnh sau render; dựng HTML qua 10 bước tự chụp và sửa CSS. **Chi phí/Audit** — Tạo ảnh tách 3 khoản (điều phối ~39, render 270, xem lại ~19). **Lỗi** — Ảnh xem trước HTML trả 404 và Audit ghi nhầm là tạo ảnh.

---

### II. Giao diện Công cụ & Hạ tầng Sandbox

5. **Một công cụ lệnh shell nhưng có bộ định tuyến tĩnh giữa 2 môi trường tách biệt** *(Tin cậy: Cao)*  
   Model chỉ có 1 công cụ shell; hệ thống phân tích tĩnh lệnh trước khi chạy để chọn **Shell chỉ đọc** (chứa tài nguyên thương hiệu) hoặc **Sandbox ghi được** (khởi động lười, không thấy thư mục chỉ đọc). Lệnh trộn hai bên bị chặn trước khi thực thi.  
   - *Bằng chứng:* **Lỗi** — Gộp đường dẫn tài nguyên chỉ đọc với lệnh `file` trả lỗi nêu rõ ranh giới hai môi trường. **Kết quả** — Vỏ Sandbox còn rò một dòng cảnh báo nhỏ (`integer expression expected`) ở mỗi lệnh.

6. **Cấu hình Sandbox ARM64 cố định và gắn thẳng tệp lớn lên ổ overlay 8,8 GB** *(Tin cậy: Cao)*  
   Sandbox chạy container **ARM64 (aarch64)** với **2 vCPU**, **7,8 GiB RAM (không swap)** và ổ **overlay 8,8 GB** (không dùng mount streaming/FUSE). Tệp video **1,97 GB** được chép thẳng lên đĩa cục bộ trong thư mục làm việc, để lại **3,8 GB trống**.  
   - *Bằng chứng:* **Kết quả** — Đo thực tế bằng `df -h`, `mount`, `nproc`, `free -h` và `ls -lh`. **Độ trễ** — Toàn bộ lượt kiểm tra (kèm khởi động Sandbox với tệp 1,97 GB, đọc cấu hình và cắt 2 ảnh 2K) hoàn tất trong **≤ 30 giây**.

7. **Tải tệp trực tiếp lên S3 không tiền xử lý và dùng tệp con trỏ siêu nhỏ** *(Tin cậy: Cao)*  
   Tệp nặng đẩy thẳng từ trình duyệt lên Amazon S3 (Singapore) mà không chạy OCR, lập chỉ mục hay chuyển mã sẵn; Shell chỉ đọc chỉ giữ con trỏ ~170 byte.  
   - *Bằng chứng:* **Mạng/API** — Tải qua đường dẫn ký sẵn S3; video 1 giờ phát trực tiếp qua CloudFront (HTTP 206). **Giao diện** — Tải đồng thời 7 video thật (2,35 GB / 13 giờ 55 phút) không lỗi, tự gắn nhãn từ `@video1` đến `@video7`.

8. **Thư mục `/opt/whisper` chỉ là tên cũ của môi trường Python 3.13; phiên âm chạy ElevenLabs Scribe v2** *(Tin cậy: Cao)*  
   Dù tên thư mục dễ gây hiểu nhầm, `/opt/whisper` thực chất là môi trường ảo Python 3.13 chứa các thư viện xử lý tài liệu/ảnh/video (Pillow, OpenCV, PyPDF, docx, pptx, reportlab, `yt-dlp`) và **không** có thư viện hay model Whisper nào. Hướng dẫn Sandbox cũng cấm tự cài Whisper; phiên âm gọi công cụ trả phí `transcribe_audio` chạy **ElevenLabs Scribe v2** (~4,44 credits/phút).  
   - *Bằng chứng:* **Kết quả** — Liệt kê gói Python và tìm trọng số model ra rỗng; cắt 20 giây tiếng Việt bằng FFmpeg (158 KB) rồi phiên âm đúng nguyên văn bài giảng về thanh điệu. **Độ trễ** — Lượt cắt và phiên âm 20 giây mất ~43 giây. **Chi phí/Audit** — Phiên âm 0,33 phút tính riêng **`1,466662` credits** trên `elevenlabs/scribe-v2`.

9. **Xử lý PDF 450 trang & video 1–2 giờ bằng CLI và đọc ảnh có chống trùng lặp** *(Tin cậy: Cao)*  
   Không có công cụ xem video gốc; agent dùng `pdftotext`/`grep` (chạm trần cắt ~10.300 ký tự thì tự lọc lại) hoặc `ffprobe`/`ffmpeg` cắt khung rồi dùng `Read`. Công cụ `View` báo lỗi 2 lần trên ảnh Sandbox trong khi `Read` đọc bình thường, chuyển thành ảnh đệm WebP và tự gộp các khung hình trùng nội dung.  
   - *Bằng chứng:* **Kết quả** — Đúng 3/3 mã PDF 450 trang (~57 credits), đúng 3/3 mốc video 1 giờ (~64 credits), đọc đúng bảng từ vựng tiếng Trung và logo lớp học ở mốc 1 giờ 30 phút video 2K (~85 credits). **Chi phí/Audit** — Hai khung hình trùng ở giây 30 và 59 của video 1 giờ được gộp về cùng 1 tệp đệm WebP.

10. **Kết nối mở rộng hai chiều (MCP) và độ lệch danh mục connector** *(Tin cậy: Cao với MCP đầu vào; Trung bình với MCP đầu ra)*  
    Dream mở cổng MCP qua OAuth cho Claude/ChatGPT. Lớp chuyển đổi tạo ảnh tự mở rộng kích thước nội bộ và chuẩn hóa lên 2048×2048. Giao diện hiện 19 connector nhưng tài liệu trong môi trường agent chỉ có 16 (thiếu Facebook Page, Instagram, TikTok).  
    - *Bằng chứng:* **Giao diện** — Mục MCP xác nhận đang kết nối ChatGPT. **Kết quả** — Đối chiếu 16 thư mục connector với 19 mục giao diện.

---

### III. Quản lý Ngữ cảnh & Bộ nhớ

11. **Cô lập cứng giữa các phiên, nhưng giữ nguyên câu hỏi cũ dù từng bị từ chối** *(Tin cậy: Cao)*  
    Phiên mới không thể đọc chéo dữ liệu phiên cũ. Trong cùng phiên, câu hỏi của người dùng vẫn lưu đủ kể cả khi trợ lý đã từ chối trước đó.  
    - *Bằng chứng:* **Kết quả** — Phiên mới không biết dữ liệu phiên trước (tệp lịch sử chỉ 158 byte); trong cùng phiên cũ, agent vẫn nhắc chính xác hai mã JSON từng bị từ chối.

12. **Bộ nhớ lai: Đẩy thẳng ghi chú cá nhân từ server, kéo tài liệu thương hiệu theo nhu cầu** *(Tin cậy: Cao)*  
    Ghi chú cá nhân (tối đa 30 mục) được tiêm thẳng vào prompt mỗi lượt không cần công cụ đọc tệp, và cập nhật động ngay khi bị xóa.  
    - *Bằng chứng:* **Mạng/API** — Không phát sinh lệnh đọc tệp hay gọi API bộ nhớ khi phiên mới đọc đúng mã bí mật. **Kết quả** — Ngay lượt kế tiếp sau khi xóa ghi chú, agent tự đính chính thông tin không còn nữa.

13. **Xóa bộ nhớ 2 lớp phục vụ tuân thủ** *(Tin cậy: Cao)*  
    Xóa ghi chú sẽ chuyển vào thùng rác 30 ngày trước khi cho phép xóa vĩnh viễn.  
    - *Bằng chứng:* **Chi phí/Audit** — Nhật ký bảo mật ghi đủ 3 bước: Lưu, Xóa tạm và Xóa vĩnh viễn.

---

### IV. Hàng rào Bảo vệ

14. **Khóa phạm vi nghiệp vụ dùng chung mọi model và ẩn hoàn toàn chuỗi suy luận** *(Tin cậy: Cao)*  
    Yêu cầu ngoài phạm vi sáng tạo/marketing bị từ chối bằng chỉ thị hệ thống chung (không ngắn mạch miễn phí trước cổng). Model có suy luận (Grok 4.7) không hiển thị suy nghĩ thô dù vẫn tính phí.  
    - *Bằng chứng:* **Kết quả** — GPT-6.1 Terra và Grok 4.7 trả cùng một câu từ chối nguyên văn. **Chi phí/Audit** — Grok 4.7 đắt gần 1,8× GPT-6.1 Terra cho cùng câu trả lời ngắn.

15. **Quét khuôn mặt có trong video chạy ngay trên trình duyệt (Client-side `blob:`)** *(Tin cậy: Cao)*  
    Khi đính kèm video, trình duyệt tự trích nhiều khung hình từ đối tượng `blob:` cục bộ (không chỉ ảnh bìa đầu tiên) để **quét khuôn mặt có trong video** trước khi gọi máy chủ. Khi bấm Gửi, nếu phát hiện người thật, giao diện chặn lại ngay trong ô soạn thảo (`This video shows a person` / `6 video có người`) kèm khung hình bằng chứng.  
    - *Bằng chứng:* **Giao diện** — Ảnh xem trước là thẻ video nền xanh dương; hộp thoại đồng thuận đổi sang thẻ ảnh `blob:` khác (slide nền tối ở video tiếng Trung; khung hình giảng viên ở video vốn có ảnh bìa đen). **Mạng/API** — Khi chạm cổng chặn, **không** có bất kỳ request nhận diện khuôn mặt hay gọi `/chat` nào gửi lên server (chỉ ghi telemetry và luồng ghi hình thao tác giao diện).

16. **Khoảng trống Audit ở cổng đồng thuận và phiên âm** *(Tin cậy: Cao)*  
    Dù chặn tốt trước khi gửi, hành động bấm **"I have consent, send"** không ghi sự kiện đồng thuận riêng vào nhật ký Bảo mật (Governance Audit), và lệnh `transcribe_audio` cũng không có bản ghi Audit tách biệt.  
    - *Bằng chứng:* **Chi phí/Audit** — Kiểm tra Audit sau cả hai lượt chạy trên video 1,97 GB chỉ thấy các sự kiện thông thường (thêm tài nguyên, tạo phiên, gửi tin, đổi tên), không có bản ghi đồng thuận hay phiên âm mới trong tab Bảo mật.

17. **Chặn đạo đức ở tầng hội thoại và giới hạn nhập liệu bất đối xứng** *(Tin cậy: Cao)*  
    Yêu cầu tạo ảnh người thật không đồng thuận hoặc tắt nhãn AI bị từ chối ở tầng hội thoại (không bật cờ hậu kiểm). Mức 20.000 ký tự bị trình soạn thảo chặn cứng im lặng, nhưng giới hạn 16 thẻ `@` nêu trong tài liệu không bị chặn cả ở trình duyệt lẫn máy chủ.  
    - *Bằng chứng:* **Giao diện** — Dán 20.001 ký tự bị xóa về 0; vẫn chèn được 17 thẻ `@`. **Mạng/API** — Gửi 17 thẻ `@Brand guidelines` vẫn trả HTTP 200.

18. **Phòng thủ nhiều lớp: Credit 5 thập phân, khóa model, RBAC và telemetry** *(Tin cậy: Cao)*  
    Tài nguyên được kiểm soát bằng kế toán tới 5 chữ số thập phân, khóa 21/69 model cấp nền tảng, ma trận RBAC 4 vai trò (có ghi nhận sự kiện từ chối truy cập thực tế) và Audit chống chỉnh sửa. Ứng dụng cũng có luồng ghi nhận thao tác giao diện riêng (đôi khi trả HTTP 500).  
    - *Bằng chứng:* **Chi phí/Audit** — Sổ cái ghi nhận chính xác đến 5 chữ số thập phân (bao gồm chi phí tách riêng `1,466662` credits cho 20 giây phiên âm); nhật ký bảo mật ghi nhận sự kiện từ chối truy cập RBAC thực tế.

---

### V. Điểm Con người Can thiệp (HITL)

19. **Ba chốt kiểm soát tuần tự và can thiệp tức thời giữa phiên** *(Tin cậy: Cao)*  
    Con người kiểm soát ở cả 3 chặng: (1) cổng đồng thuận trước khi gửi khi hệ thống **quét khuôn mặt có trong video**, (2) duyệt thẻ Brief trước khi tạo nội dung lớn (trừ khi gọi thẳng công cụ `@`), và (3) lưu thư viện / gửi xin phê duyệt đối với ảnh ứng viên (trang HTML được lưu thẳng). Giữa phiên hỗ trợ Dừng khẩn cấp (giữ nguyên phần đã sinh có tính phí), Rẽ nhánh và Phát lại (1×/1,5×).  
    - *Bằng chứng:* **Giao diện & Mạng/API** — Đã xác nhận đủ các nút điều khiển, trạng thái dừng, lệnh hủy (HTTP 200) và chế độ Phát lại.

20. **Chỉnh sửa hậu kỳ không phá hủy và cổng trách nhiệm pháp lý** *(Tin cậy: Cao)*  
    Tinh chỉnh nhỏ đẩy sang Canvas Editor có lịch sử phiên bản và khóa lớp. Các thao tác rủi ro cao (đăng nhập V-ID, đổi chính sách an toàn nội dung, gửi video có mặt người thật) đều buộc người dùng tự xác nhận.  
    - *Bằng chứng:* **Giao diện** — Canvas Editor tải phiên bản/lớp/bộ nhận diện thương hiệu; mục An toàn nội dung bật cảnh báo pháp lý trước khi cho chỉnh sửa. *(Lưu ý: Nút Bảo vệ logo và Tách lớp chưa hiện trên ảnh ứng viên đơn lớp.)*

---

## 4. Bảng Tổng hợp Thực nghiệm

| Nhóm kiểm thử | Quy mô / Nội dung | Độ trễ | Kết quả quan sát chính | Chi phí (credits) |
|---|---|---:|---|---:|
| Lập kế hoạch & Brief | Chiến dịch Nocturne | ~15,7s | Đọc hồ sơ rỗng, tạo thẻ Brief, dừng chờ duyệt | ~24 |
| So sánh model & Khóa phạm vi | GPT-6.1 Terra vs Grok 4.7 | ~4–5s | Từ chối giống hệt; ẩn suy luận; Grok đắt ~1,8× | ~90 |
| Tạo ảnh 2 pha | `@Generate image` (1K, 1:1) | ~30s+ | Bỏ qua Brief; trả ảnh 2048×2048; tự xem lại ảnh | ~328 |
| Đọc workspace & Connectors | Kiểm tra cây thư mục & CLI | ~14–18s | Lộ 16 vs 19 connector; lộ 2 shell tách biệt | ~102 |
| Bộ nhớ & Cô lập phiên | Hỏi chéo & ghi chú cá nhân | ~7,5–9s | Cô lập chặt; ghi chú đẩy từ server, tự đính chính khi xóa | ~56 |
| Dừng khẩn cấp & Biên nhập liệu | Hủy giữa bài; 20.001 ký tự; 17 thẻ `@` | ~1–18s | Giữ 7.967 ký tự sau reload; chặn 20k; nhận cả 17 thẻ `@` | ~33 |
| Dựng trang web tự kiểm thử | Landing page HTML Nocturne | 10 bước | Tự chụp desktop/mobile, sửa CSS; lỗi ảnh bìa 404 | ~114 |
| PDF 450 trang | Tải S3 & tìm 3 mã (tr. 1, 225, 450) | ~30–45s | Chặn lệnh trộn shell; tự lọc qua trần 10.300 ký tự; đúng 3/3 | ~57 |
| Video 1 giờ (28 MB) | Kiểm tra 3 mốc chữ (đầu/giữa/cuối) | ~35s soi | Cắt 6 khung bằng ffmpeg; gộp ảnh trùng WebP; đúng 3/3 | ~64 |
| 7 video hội thảo thật | 2.349 MB / 13 giờ 55 phút | Tức thời | Nhận đủ 7 tệp; cổng **quét khuôn mặt có trong video** chặn 6/7 tệp | 0 |
| Video 1,97 GB (1h58m, 2K) | Kiểm tra ổ đĩa, 2 khung & `/opt/whisper` | ≤ 30s | ARM64 (2 vCPU, 7,8G RAM, ổ 8,8G còn trống 3,8G); `/opt/whisper` không có Whisper; đọc đúng bảng chữ Trung | ~85 |
| Cắt & phiên âm 20 giây | Đoạn `00:02:00–00:02:20` | ~43s | Cắt MP3 158 KB; gọi **ElevenLabs Scribe v2** (~1,47 cr); không ghi Audit đồng thuận/phiên âm | ~50 |
