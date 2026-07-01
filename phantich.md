# TÀI LIỆU PHÂN TÍCH HỆ THỐNG (SYSTEM ANALYSIS DOCUMENT)
## Dự án: Số hóa hoàn toàn quy trình mở tài khoản qua eKYC (Zero Manual Operation eKYC)
### Ngân hàng số: ABC Bank
**Tác giả:** Senior Business Analyst (Digital Banking & FinTech)  
**Phiên bản:** 1.0  
**Ngày lập:** 01/07/2026  
**Trạng thái:** Dự thảo phê duyệt  

---

## 1. ACTORS (CÁC TÁC NHÂN THAM GIA HỆ THỐNG)

Để đạt được mục tiêu **"Zero manual operation"** (Tự động hóa 100%, không cần hậu kiểm thủ công từ Giao dịch viên/Hậu kiểm), hệ thống eKYC của ABC Bank được thiết kế để kết nối thời gian thực giữa các tác nhân người dùng, thiết bị đầu cuối, các engine xử lý trí tuệ nhân tạo (AI Engine) và hệ thống Core Banking cốt lõi.

| Tác nhân (Actor) | Phân loại | Mô tả vai trò & Trách nhiệm trong hệ thống |
| :--- | :--- | :--- |
| **Khách hàng (Customer)** | Human | Đối tượng trực tiếp thực hiện quy trình mở tài khoản trên ứng dụng di động (Mobile App) của ABC Bank. Cung cấp tài liệu định danh (CCCD gắn chip) và thông tin sinh trắc học. |
| **Mobile Banking SDK (eKYC Client)** | System (Client) | Tích hợp trên ứng dụng ABC Bank Mobile App. Chịu trách nhiệm tương tác trực tiếp với phần cứng điện thoại (Camera, NFC Reader, Cảm biến). Thực hiện tiền lọc chất lượng hình ảnh (lóa, mờ, mất góc), hướng dẫn khách hàng chụp ảnh và quét NFC thời gian thực. |
| **OCR & Document Verification Engine** | System (AI Core) | Dịch vụ AI phía máy chủ nhận hình ảnh CCCD gửi lên. Thực hiện phân loại tài liệu, nhận diện ký tự quang học (OCR) để trích xuất văn bản và phân tích các dấu hiệu bảo mật vật lý trên thẻ (con dấu, hoa văn, chữ ký) nhằm phát hiện tài liệu giả mạo (Fake Document Detection). |
| **Liveness Check Core** | System (AI Core) | Phân tích luồng video/hình ảnh sinh trắc học khuôn mặt từ thiết bị di động gửi lên. Sử dụng công nghệ AI Multi-modal Liveness (kết hợp Active - yêu cầu cử động/chớp mắt/quay đầu và Passive - phân tích độ sâu 3D, kết cấu da, phản xạ ánh sáng) để phát hiện tấn công giả mạo sinh trắc học (Presentation Attack Detection - PAD) như: ảnh in, video phát lại, mặt nạ 3D, Deepfake. |
| **Face Matching Engine** | System (AI Core) | Thực hiện so sánh đặc trưng sinh trắc học (biometric vectors) giữa khuôn mặt chụp trực tiếp qua camera điện thoại và ảnh chân dung gốc trích xuất từ chip NFC (đã ký số bởi Bộ Công An) hoặc ảnh chân dung lấy từ Cơ sở dữ liệu quốc gia về dân cư. |
| **Hệ thống xác thực của Bộ Công An (RAR / C06 / VNeID)** | Third-party System | Cung cấp dịch vụ xác thực danh tính quốc gia. Cho phép ABC Bank gửi dữ liệu mã hóa từ thẻ CCCD gắn chip (thông qua giao thức xác thực chéo chip - Chip Authentication) để xác định tính toàn vẹn của dữ liệu và kiểm tra trạng thái thẻ (còn hoạt động, bị mất, bị thu hồi). |
| **Fraud Detection System (FDS)** | System (Internal) | Hệ thống phát hiện gian lận tự động hoạt động song song. Phân tích vân tay thiết bị (Device Fingerprint), kiểm tra hệ điều hành (Root/Jailbreak), phát hiện định vị giả (GPS spoofing), mạng ảo (VPN/Proxy), và phân tích hành vi bất thường trong phiên giao dịch (Session Behavior). |
| **AML/PEP & Blacklist Engine** | System (Internal/External) | Hệ thống tự động đối chiếu thông tin khách hàng với danh sách đen nội bộ, danh sách truy nã quốc gia, và danh sách cấm vận toàn cầu (AML/PEP/Sanctions) như World-Check hoặc Dow Jones Risk & Compliance. |
| **Core Banking (Core T24/Finacle)** | System (Internal Core) | Hệ thống xử lý trung tâm của ngân hàng. Thực hiện tự động khởi tạo Hồ sơ thông tin khách hàng (CIF - Customer Information File), mở Tài khoản thanh toán (Account Opening), và phân bổ hạn mức giao dịch dựa trên phân nhóm rủi ro (Risk Profile). |
| **SMS/Email/Notification Gateway** | System (Internal Core) | Tự động phân phối tin nhắn OTP xác thực, gửi thông báo số tài khoản mới, tài liệu hợp đồng điện tử (e-Contract) và mật khẩu đăng nhập E-Banking ban đầu cho khách hàng. |
| **DMS (Document Management System)** | System (Internal) | Hệ thống quản lý tài liệu điện tử. Lưu trữ tự động hợp đồng mở tài khoản đã được ký số (e-Signature), ảnh chụp CCCD, kết quả sinh trắc học và báo cáo đánh giá rủi ro (Risk Assessment Report) của phiên eKYC để phục vụ công tác kiểm toán sau này. |

---

## 2. BUSINESS FLOW (LUỒNG NGHIỆP VỤ TỪNG BƯỚC)

### 2.1 Luồng chuẩn (Happy Path) - Tự động hóa 100% từ đầu đến cuối

Luồng nghiệp vụ tối ưu đảm bảo khách hàng có thể mở tài khoản thành công trong vòng dưới 2 phút mà không cần bất kỳ sự can thiệp thủ công nào từ nhân viên ngân hàng:

```mermaid
sequenceDiagram
    autonumber
    actor Customer as Khách hàng
    participant App as Mobile App SDK
    participant Gateway as API Gateway / ESB
    participant AI as eKYC AI Engine
    participant BCA as Hệ thống Bộ Công An (C06)
    participant FDS as Fraud & AML Engine
    participant Core as Core Banking

    Customer->>App: Tải App & Nhập Số điện thoại
    App->>Gateway: Gửi SĐT & Yêu cầu OTP
    Gateway->>Customer: SMS OTP
    Customer->>App: Nhập OTP xác thực
    App->>Customer: Yêu cầu chụp mặt trước/sau CCCD & Quét mã QR
    Customer->>App: Chụp ảnh CCCD & Quét QR
    App->>App: Tiền lọc chất lượng ảnh (Đạt yêu cầu)
    Customer->>App: Áp thẻ CCCD gắn chip vào lưng điện thoại (Quét NFC)
    App->>App: Đọc dữ liệu vùng mã hóa trên chip NFC (DG1, DG2, DG13...)
    Customer->>App: Quét khuôn mặt (Liveness Check)
    App->>Gateway: Gửi gói tin eKYC (Ảnh chụp, Dữ liệu NFC mã hóa, Video Liveness)
    
    rect rgb(240, 248, 255)
        Note over Gateway, AI: Bước Xác thực & Đối sánh tự động
        Gateway->>AI: Yêu cầu OCR, Liveness Check & Face Match
        AI->>AI: So khớp khuôn mặt Camera vs Ảnh gốc NFC (Match Score >= 85%)
        AI-->>Gateway: Trả về kết quả xác thực Sinh trắc học thành công
        Gateway->>BCA: Gửi dữ liệu thẻ & Chữ ký số chip để xác thực với CSDLQG
        BCA-->>Gateway: Phản hồi: Thẻ thật, Dữ liệu toàn vẹn
    end

    rect rgb(245, 255, 250)
        Note over Gateway, FDS: Kiểm tra rủi ro & Danh sách đen (AML)
        Gateway->>FDS: Truy vấn thông tin Thiết bị + AML/PEP/Blacklist
        FDS-->>Gateway: Phản hồi: Sạch (Không trùng PEP/AML, Thiết bị an toàn)
    end

    rect rgb(255, 248, 220)
        Note over Gateway, Core: Khởi tạo dữ liệu trên Core Banking
        Gateway->>Core: Gọi API Mở CIF & Tạo Tài khoản (Idempotent API)
        Core-->>Gateway: Trả về Số CIF & Số tài khoản thanh toán mới
    end

    Gateway->>App: Hiển thị thông báo mở tài khoản thành công
    Gateway->>Customer: Gửi e-Contract (qua Email) & Thông tin đăng nhập E-Banking
    App->>Customer: Yêu cầu thiết lập mã PIN & Sử dụng tài khoản ngay lập tức
```

#### Chi tiết luồng Happy Path:
1. **Bước 1: Tải app và xác thực kênh liên lạc**: Khách hàng tải ứng dụng, nhập số điện thoại chính chủ. Hệ thống gửi SMS OTP (hoặc Voice OTP). Khách hàng nhập OTP để xác minh.
2. **Bước 2: Thu thập tài liệu bằng OCR**: Khách hàng chụp ảnh mặt trước/sau CCCD. Ứng dụng tự động điều chỉnh camera để bắt nét. AI Engine thực hiện trích xuất toàn bộ trường thông tin.
3. **Bước 3: Đọc chip NFC (Bắt buộc để đạt Zero Manual Operation)**: Người dùng áp thẻ CCCD vào đầu đọc NFC. Hệ thống sử dụng giao thức bảo mật PACE (Password Authenticated Connection Establishment) để đọc vùng dữ liệu bảo mật trên chip. Dữ liệu trích xuất bao gồm: Thông tin cá nhân chi tiết (có cả địa chỉ thường trú chính xác), ảnh chân dung gốc chất lượng cao được mã hóa của Bộ Công An.
4. **Bước 4: Xác thực sinh trắc học khuôn mặt**: Ứng dụng yêu cầu người dùng thực hiện quét khuôn mặt. Liveness Check Engine kiểm tra người thật, Face Matching Engine so sánh ảnh quét trực tiếp với ảnh chân dung gốc trích xuất từ NFC chip. Chỉ số trùng khớp đạt 95% (vượt ngưỡng yêu cầu 85%).
5. **Bước 5: Thẩm định rủi ro tự động**: Hệ thống kiểm tra thiết bị không bị Root/Jailbreak, không chạy phần mềm giả lập, không sử dụng VPN. Hệ thống đối chiếu thông tin cá nhân với danh sách PEP và danh sách cấm vận AML quốc tế (kết quả trả về: Không trùng khớp).
6. **Bước 6: Ký hợp đồng điện tử**: Người dùng xác nhận đồng ý với các điều khoản mở tài khoản bằng chữ ký số một lần (OTP/Biometric Signature).
7. **Bước 7: Tự động khởi tạo tài khoản**: Hệ thống gửi yêu cầu khởi tạo CIF và tài khoản trực tiếp tới Core Banking thông qua ESB. Hệ thống Core tạo tài khoản tức thì và phân hạng mức rủi ro mặc định (hạn mức giao dịch eKYC ban đầu theo quy định Ngân hàng Nhà nước).
8. **Bước 8: Bàn giao dịch vụ**: Khách hàng nhận số tài khoản hiển thị trên màn hình, nhận email chứa hợp đồng dịch vụ đã ký số và SMS thông báo mật khẩu kích hoạt ứng dụng.

---

### 2.2 Luồng ngoại lệ và Lỗi thường gặp (Exception Paths)

Để đạt mục tiêu "Zero manual operation", mọi luồng ngoại lệ đều phải được xử lý bằng các kịch bản định tuyến tự động rõ ràng, hạn chế tối đa việc đẩy hồ sơ về hàng chờ phê duyệt thủ công (Manual Queue).

```
                            [ Quy trình eKYC bắt đầu ]
                                        │
                                        ▼
                            [ Kiểm tra Thiết bị & FDS ] ──── (Lỗi bảo mật) ───► [ Từ chối tự động & Khóa phiên ]
                                        │
                                        ▼
                            [ Chụp CCCD & Quét NFC ] ──── (Lỗi đọc NFC) ─────► [ Fallback: Quét OCR ảnh chụp + QR ]
                                        │                                                       │
                                        ▼                                                       ▼
                            [ Xác thực sinh trắc học ]                                [ Truy vấn API Bộ Công An ]
                                        │                                                       │
                   ┌────────────────────┴────────────────────┐                                  │
                   ▼ (Matching Score)                        ▼ (Liveness Fail)                  ▼
             [ >= 85%: PASS ]                          [ Fake / Deepfake ]               (Không tồn tại thông tin)
                   │                                         │                                  │
                   │                                         ▼                                  ▼
                   │                                   [ TỰ ĐỘNG TỪ CHỐI ]              [ Hướng dẫn ra quầy ]
                   │
         ┌─────────┴─────────┐
         ▼ (PEP/AML Check)   ▼ (Trùng PEP/AML)
    [ Sạch ]            [ PEP / Blacklist ]
         │                   │
         │                   ▼
         │             [ TỰ ĐỘNG TỪ CHỐI ] (Nếu Blacklist 100%)
         │             [ Thẩm định tự động nâng cao ] (Nếu PEP nghi vấn)
         ▼
    [ TỰ ĐỘNG MỞ TÀI KHOẢN ]
```

#### Chi tiết xử lý lỗi tự động:

| Tên Luồng ngoại lệ | Dấu hiệu nhận biết của hệ thống | Cách xử lý tự động (Không cần con người) |
| :--- | :--- | :--- |
| **Lỗi 1: Chất lượng ảnh kém** | Chỉ số kiểm tra ảnh (Image Quality Score) dưới 70% (ảnh mờ, tối, lóa sáng, mất góc thẻ). | SDK ở Client chặn ngay lập tức, không gửi yêu cầu về server. Hiển thị thông báo hướng dẫn cụ thể trên màn hình: *"Vui lòng đưa thẻ CCCD vào khung hình, chụp ở nơi đủ sáng và không bị lóa"* và yêu cầu chụp lại. |
| **Lỗi 2: Lỗi đọc chip NFC** | Điện thoại không hỗ trợ NFC (ví dụ các dòng máy Android đời cũ, iPhone dưới 7) hoặc chip NFC của thẻ bị hỏng. | Hệ thống tự động chuyển sang **Luồng Fallback eKYC thông thường**: Sử dụng OCR ảnh chụp kết hợp quét mã QR trên CCCD để trích xuất thông tin, đồng thời bắt buộc gọi API đối chiếu trực tiếp thông tin và ảnh chân dung với CSDL của Bộ Công An bằng số CCCD để xác thực thay thế cho dữ liệu NFC. |
| **Lỗi 3: Giả mạo tài liệu định danh** | OCR Engine phát hiện các dấu hiệu thẻ bị cắt dán, thay ảnh vật lý, thẻ photo màu, hoặc hình ảnh CCCD hiển thị từ một màn hình thiết bị khác (Replay Attack). | Hệ thống chấm điểm gian lận tài liệu đạt mức độ "High Risk". Tự động từ chối giao dịch, ghi nhận mã thiết bị (Device ID) và số CCCD này vào danh sách theo dõi gian lận (Fraud Watchlist) của ngân hàng. |
| **Lỗi 4: Tấn công sinh trắc học (Liveness Fail)** | Liveness Engine phát hiện cử động khuôn mặt không tự nhiên (Deepfake), phát hiện viền màn hình (Video Replay), hoặc độ sâu 3D khuôn mặt không khớp (Mặt nạ silicon). | Hệ thống từ chối mở tài khoản ngay lập tức. Hiển thị thông báo: *"Xác thực khuôn mặt không thành công. Vui lòng thực hiện lại bằng camera chính chủ trong môi trường đủ ánh sáng."* Khóa tài khoản đăng ký nếu thử lại thất bại quá 3 lần liên tiếp trong 24 giờ. |
| **Lỗi 5: Khuôn mặt không khớp (Grey Zone)** | Chỉ số so khớp khuôn mặt (Face Matching Score) nằm trong khoảng nghi vấn: **70% <= Match Score < 85%**. | Hệ thống không đẩy về nhân viên hậu kiểm. Thay vào đó, tự động chuyển luồng sang **Xác thực Video Bot tự động (AI-driven Video Bot)**: Hệ thống sinh ra một cuộc gọi video giả lập, yêu cầu khách hàng thực hiện các hành động ngẫu nhiên theo thời gian thực (đọc to dãy số hiển thị trên màn hình, quay trái/phải, đưa CCCD sát camera). Nếu Video Bot kiểm chứng thành công -> Cho phép tự động mở tài khoản. Nếu thất bại hoặc Match Score < 70% -> Từ chối tự động và hướng dẫn ra quầy giao dịch gần nhất. |
| **Lỗi 6: Khách hàng đã tồn tại trên hệ thống** | Hệ thống đối chiếu số CCCD hoặc Số điện thoại phát hiện đã có hồ sơ khách hàng (CIF) hiện hữu tại ABC Bank. | Hệ thống dừng luồng mở tài khoản mới để tránh tạo CIF trùng lặp. Tự động kiểm tra trạng thái dịch vụ của CIF cũ: <br>- Nếu CIF cũ chưa đăng ký E-Banking: Chuyển hướng sang luồng đăng ký nhanh dịch vụ E-Banking bằng xác thực sinh trắc học so khớp với ảnh gốc của CIF cũ.<br>- Nếu CIF cũ đã có E-Banking: Hướng dẫn khách hàng đăng nhập hoặc sử dụng luồng "Quên mật khẩu" tự động. |
| **Lỗi 7: Trùng danh sách đen (Blacklist/PEP)** | Hệ thống AML tự động đối chiếu họ tên và ngày sinh trùng khớp với danh sách đen hoặc danh sách trừng phạt tài trợ khủng bố. | Hệ thống tự động từ chối mở tài khoản. Để bảo mật nghiệp vụ và an toàn hệ thống, ứng dụng sẽ hiển thị thông báo lỗi kỹ thuật chung chung: *"Yêu cầu của Quý khách tạm thời chưa thể xử lý. Vui lòng liên hệ hotline 1900xxxx hoặc đến chi nhánh gần nhất để được hỗ trợ"*. Đồng thời, hệ thống tự động xuất báo cáo giao dịch đáng ngờ gửi nội bộ cho phòng Tuân thủ (Compliance). |

---

## 3. FUNCTIONAL REQUIREMENTS (YÊU CẦU CHỨC NĂNG)

Để hiện thực hóa triết lý **"Zero manual operation"**, hệ thống eKYC của ABC Bank được phân rã thành các module chức năng cốt lõi hoạt động tự động hóa hoàn toàn thông qua API và các thuật toán thông minh:

### 3.1 Module Client SDK & Thu thập Dữ liệu (Auto-Capture & Client-side Filtering)
*   **Chức năng chụp tài liệu tự động (Auto-capture)**: SDK tự động phân tích khung hình camera. Khi phát hiện thẻ CCCD nằm trọn trong khung hình, đủ độ nét và không bị lóa sáng, hệ thống tự động chụp mà không cần người dùng nhấn nút chụp, giảm thiểu lỗi do người dùng run tay.
*   **Tiền lọc chất lượng ảnh (Client-side Quality Filter)**: Thực hiện kiểm tra thời gian thực ở mức thiết bị:
    *   Độ sáng (Brightness) và Độ tương phản (Contrast).
    *   Độ mờ nhòe (Blur Detection).
    *   Góc chụp (Tilt/Perspective Angle) không nghiêng quá 15 độ.
    *   Không bị che khuất các thông tin quan trọng hoặc mất góc thẻ.
    *   *Mục tiêu*: Chặn các bức ảnh lỗi ngay tại client để tiết kiệm tài nguyên mạng và hạ tầng máy chủ xử lý AI phía sau.
*   **Đọc dữ liệu chip NFC**: Tích hợp module giao tiếp không tiếp xúc, hướng dẫn khách hàng vị trí đặt thẻ CCCD gắn chip (tùy thuộc dòng máy iOS/Android). Tự động gửi lệnh đọc các tệp tin nhóm dữ liệu (Data Groups - DG) bảo mật trên thẻ qua giao thức mã hóa PACE, lấy ra thông tin định danh gốc được ký số bởi Bộ Công An.

### 3.2 Module OCR & Xác thực Tài liệu Định danh (AI OCR & Anti-Spoofing Core)
*   **Trích xuất văn bản tự động**: Nhận dạng ký tự quang học với độ chính xác >= 99.8% đối với các trường thông tin chuẩn (Số CCCD, Họ tên, Ngày sinh, Quê quán, Nơi thường trú...).
*   **Tự động chuẩn hóa dữ liệu**: Tự động chuyển đổi tiếng Việt có dấu, sửa đổi các lỗi font chữ thường gặp, tách trường thông tin Tỉnh/Thành phố, Quận/Huyện, Phường/Xã tự động để đồng bộ với cơ sở dữ liệu danh mục hành chính của Core Banking.
*   **Xác minh tính toàn vẹn dữ liệu vật lý**:
    *   Đối chiếu chéo thông tin OCR trên mặt thẻ vật lý với thông tin trích xuất từ chip NFC. Nếu có bất kỳ sự sai lệch nào (Ví dụ: Tên trên mặt thẻ bị cạo sửa thành Nguyễn Văn A nhưng dữ liệu ký số trong chip NFC là Trần Văn B) -> Hệ thống tự động đánh dấu gian lận và dừng quy trình.
    *   Phát hiện các yếu tố giả mạo cấu trúc thẻ (recaptured document detection): Phân tích vân nhiễu sóng (Moire pattern), phản chiếu ánh sáng từ màn hình thiết bị khác để phát hiện thẻ chụp lại qua màn hình máy tính/điện thoại.

### 3.3 Module Xác thực Sinh trắc học & Đối sánh (Biometric Authentication & Face Match Core)
*   **Xác thực Liveness Check thụ động (Passive Liveness)**: Sử dụng các mô hình học sâu (Deep Learning) để phân tích một ảnh chân dung duy nhất từ camera trước nhằm phát hiện các dấu hiệu giả mạo sinh trắc học mà khách hàng không cần thực hiện cử động (tối ưu hóa UX). Phân tích cấu trúc pixel, độ sâu trường ảnh, kết cấu da để nhận diện mặt nạ, ảnh in chất lượng cao.
*   **Xác thực Liveness Check chủ động (Active Liveness)**: Trường hợp Passive Liveness trả về điểm nghi ngờ, hệ thống kích hoạt kịch bản chủ động ngẫu nhiên: Yêu cầu khách hàng quay đầu sang trái/phải, chớp mắt, hoặc mỉm cười để kiểm tra tính sống của thực thể.
*   **Đối sánh khuôn mặt tự động (Face Matching)**: Trích xuất các biometric vector của khuôn mặt khách hàng thu được từ camera và đối so với ảnh chân dung gốc trích xuất từ chip NFC. 
    *   Hệ thống tự động bỏ qua các yếu tố nhiễu như: Kính mắt, trang điểm nhẹ, râu, thay đổi kiểu tóc, lão hóa tự nhiên.
    *   Tính toán khoảng cách vector và trả về điểm số trùng khớp (Matching Score).

### 3.4 Module Phòng chống Gian lận & Tuân thủ (Fraud Detection & AML Compliance Core)
*   **Định danh thiết bị (Device Fingerprinting)**: Thu thập thông tin duy nhất của thiết bị (IMEI mã hóa, MAC address, IDFV/IDFA, thông tin hệ điều hành). Phát hiện thiết bị đã từng thực hiện hành vi gian lận trước đó, thiết bị đã root/jailbreak, hoặc chạy các tool giả lập (emulator) hệ điều hành.
*   **Tự động tra cứu Danh sách đen & PEP**: Kết nối trực tiếp qua API thời gian thực đến cơ sở dữ liệu AML toàn cầu.
    *   Tự động phân tích trùng khớp tên không dấu, viết tắt, đảo họ tên để tránh lọt lưới các đối tượng cố tình thay đổi cấu trúc tên viết.
    *   Chấm điểm rủi ro tuân thủ tự động (Compliance Risk Scoring).
*   **Phân tích vị trí & Hành vi**: Phát hiện truy cập từ địa chỉ IP thuộc danh sách proxy/VPN gian lận, khoảng cách di chuyển GPS bất thường trong thời gian ngắn (ví dụ: đăng ký từ IP Hà Nội nhưng GPS hiển thị tại nước ngoài).

### 3.5 Module Tích hợp Hệ thống & Khởi tạo Dịch vụ tự động (Core Banking & E-Banking Integration Gateway)
*   **Tự động mở CIF & Tài khoản (Zero-touch Provisioning)**:
    *   Khi hồ sơ eKYC đạt trạng thái "APPROVED" từ hệ thống AI và FDS, API Gateway tự động đóng gói dữ liệu và gọi API Core Banking mở CIF mới.
    *   Tự động tạo tài khoản thanh toán theo cấu hình mặc định hoặc tài khoản số đẹp theo đăng ký của khách hàng.
    *   Đảm bảo cơ chế **Idempotency** trên toàn bộ các cổng API tích hợp, đảm bảo một yêu cầu eKYC duy nhất không bao giờ bị tạo trùng CIF/Tài khoản trên Core Banking kể cả khi xảy ra lỗi gián đoạn mạng và gọi lại API (retry).
*   **Kích hoạt E-Banking & Cấp phép bảo mật trực tuyến**:
    *   Khởi tạo tài khoản đăng nhập E-Banking sử dụng chính Số điện thoại đăng ký của khách hàng.
    *   Kích hoạt phương thức xác thực giao dịch bảo mật cao (Smart OTP/Soft OTP) ngay trên ứng dụng bằng cách liên kết chữ ký eKYC khuôn mặt với thiết bị di động của khách hàng.

---

## 4. NON-FUNCTIONAL REQUIREMENTS (YÊU CẦU PHI CHỨC NĂNG)

Để vận hành một hệ thống eKYC tự động hóa hoàn toàn phục vụ hàng triệu khách hàng mà không cần hậu kiểm thủ công, các yêu cầu phi chức năng phải được thiết kế với tiêu chuẩn bảo mật và hiệu năng cực kỳ khắt khe của ngành tài chính - ngân hàng.

### 4.1 Security (Bảo mật & Phòng chống tấn công giả mạo)
*   **Mã hóa truyền tải (Data-in-Transit Encryption)**:
    *   Toàn bộ kết nối API giữa Mobile Client và Server phải sử dụng giao thức HTTPS bảo mật tối thiểu TLS 1.3.
    *   Áp dụng giải pháp **Certificate Pinning** để ngăn chặn tấn công giả mạo trung gian (Man-in-the-Middle - MitM).
    *   Triển khai mã hóa đầu cuối **End-to-End Encryption (E2EE)** cho các luồng truyền dữ liệu nhạy cảm (thông tin cá nhân, sinh trắc học khuôn mặt) từ lớp ứng dụng di động trước khi gửi đi, giải mã duy nhất tại máy chủ xử lý an toàn (Secure Zone) của ngân hàng.
*   **Mã hóa lưu trữ (Data-at-Rest Encryption)**:
    *   Thông tin cá nhân (PII - Personally Identifiable Information) và dữ liệu sinh trắc học lưu trữ trong cơ sở dữ liệu phải được mã hóa bằng thuật toán mã hóa đối xứng mạnh **AES-256** hoặc cao hơn. Các khóa mật mã (encryption keys) phải được quản lý bởi thiết bị bảo mật chuyên dụng **HSM (Hardware Security Module)**.
    *   Quy trình lưu trữ dữ liệu sinh trắc học khuôn mặt phải tuân thủ nghiêm ngặt quy định bảo vệ dữ liệu cá nhân (Nghị định 13/2023/NĐ-CP): Không lưu trữ trực tiếp ảnh chụp khuôn mặt thô dạng công khai mà chỉ lưu trữ dưới dạng vector đặc trưng sinh trắc học đã mã hóa một chiều (Biometric Template).
*   **Phòng chống tấn công bypass sinh trắc học**:
    *   Hệ thống API Gateway phải triển khai cơ chế chống chép lại chữ ký bảo mật (Anti-replay Signature) bằng cách đính kèm mã định danh phiên (Session ID), dấu thời gian (Timestamp) và mã ngẫu nhiên (Nonce) cho mỗi gói tin eKYC gửi lên.
    *   Liên tục cập nhật các mô hình AI của Liveness Check Core để phòng chống các hình thức tấn công mới sử dụng Deepfake thế hệ mới (mô hình GAN, khuếch tán hình ảnh) và các loại mặt nạ silicon độ phân giải cao.

### 4.2 Performance (Hiệu năng xử lý hệ thống)
*   **Thời gian phản hồi (Latency SLA)**:
    *   Thời gian xử lý OCR trích xuất thông tin trên máy chủ: **<= 1.0 giây / yêu cầu**.
    *   Thời gian xử lý Liveness Check & Face Matching: **<= 1.5 giây / yêu cầu**.
    *   Thời gian gọi API kiểm tra chéo với CSDL Bộ Công An (qua cổng RAR): **<= 1.5 giây / yêu cầu**.
    *   Thời gian tạo CIF và mở Tài khoản trên Core Banking: **<= 1.0 giây / yêu cầu**.
    *   *Tổng thời gian xử lý eKYC đầu cuối (End-to-End Latency từ lúc nhấn "Xác nhận" đến khi hiển thị số tài khoản)*: **<= 5.0 giây** trong điều kiện mạng ổn định.
*   **Khả năng chịu tải (Throughput & Concurrency)**:
    *   Hệ thống thiết kế chịu tải tối thiểu **500 TPS (Transactions Per Second)** ở điều kiện hoạt động bình thường cho toàn bộ luồng eKYC.
    *   Khả năng chịu tải đỉnh (Peak Load): Đạt mức **1,500 TPS** để đáp ứng các chiến dịch truyền thông lớn hoặc các dịp lễ Tết mà không gây nghẽn hệ thống.
    *   Hệ thống phải tự động điều chỉnh tài nguyên xử lý (Auto-scaling) ở mức container (Kubernetes Pods) dựa trên mức độ sử dụng CPU/RAM thực tế.

### 4.3 Availability & Scalability (Độ sẵn sàng & Khả năng mở rộng)
*   **Độ sẵn sàng (System Availability)**:
    *   Cam kết chỉ số SLA hoạt động tối thiểu đạt **99.99%** (tổng thời gian ngừng hoạt động ngoài kế hoạch không quá 52.5 phút/năm).
    *   Triển khai kiến trúc dự phòng thảm họa **Active - Active** tại hai Trung tâm dữ liệu vật lý (Data Center) độc lập địa lý, đảm bảo hệ thống tự động chuyển đổi tải (Failover) trong vòng dưới 10 giây nếu một Data Center gặp sự cố hoàn toàn.
*   **Khả năng mở rộng (Scalability)**:
    *   Kiến trúc hệ thống dạng **Microservices** tách biệt rõ ràng các dịch vụ: OCR Service, Liveness Service, FDS Service, Core Integration Service. Mỗi service có thể scale độc lập.
    *   Hệ thống không phụ thuộc vào trạng thái phiên (Stateless Architecture), cho phép dễ dàng mở rộng theo chiều ngang (Horizontal Scaling) bằng cách bổ sung thêm các node tính toán (Worker Nodes) sử dụng GPU cho các tác vụ xử lý AI nặng.

---

## 5. ASSUMPTIONS & BUSINESS RULES (GIẢ ĐỊNH & QUY TẮC NGHIỆP VỤ)

Quy tắc nghiệp vụ (Business Rules) là bộ khung logic cốt lõi giúp hệ thống đưa ra quyết định duyệt mở tài khoản tự động mà không cần con người can thiệp. Giả định (Assumptions) định hình các điều kiện kỹ thuật và pháp lý cần có để mô hình "Zero manual operation" vận hành hợp pháp và khả thi.

### 5.1 Quy tắc nghiệp vụ (Business Rules) đưa ra quyết định tự động

Để tự động hóa hoàn toàn, hệ thống áp dụng cơ chế phân loại rủi ro động và chấm điểm trùng khớp sinh trắc học để ra quyết định ngay lập tức:

```
[Kết quả Sinh trắc học & Xác thực Bộ Công An] + [Kết quả FDS & AML]
                            │
                            ▼
              ┌───────────────────────────┐
              │  Phân loại kết quả eKYC   │
              └─────────────┬─────────────┘
                            │
         ┌──────────────────┼──────────────────┐
         ▼                  ▼                  ▼
    [ Vùng Xanh ]      [ Vùng Xám ]       [ Vùng Đỏ ]
   (Green Zone)        (Grey Zone)         (Red Zone)
         │                  │                  │
         ▼                  ▼                  ▼
  Duyệt tự động 100%   Video Bot AI xác thực   Từ chối tự động 100%
  Hạn mức giao dịch    Nếu PASS -> Duyệt      Khóa thiết bị/số CCCD
  tiêu chuẩn           Nếu FAIL -> Hướng quầy  nếu có dấu hiệu gian lận
```

#### A. Logic chấm điểm trùng khớp sinh trắc học (Face Matching & Liveness Verification Rules)
Hệ thống phân chia kết quả đối sánh sinh trắc học thành 3 phân vùng xử lý tự động dựa trên Điểm trùng khớp (Matching Score - MS):
*   **Phân vùng Xanh (Green Zone) - MS >= 85%**: Khách hàng được đánh giá là trùng khớp sinh trắc học hoàn toàn với độ tin cậy tuyệt đối. Hệ thống cho phép tự động chuyển sang bước kiểm tra tiếp theo để mở tài khoản.
*   **Phân vùng Đỏ (Red Zone) - MS < 70%**: Khách hàng không trùng khớp sinh trắc học hoặc Liveness Check cảnh báo giả mạo. Hệ thống từ chối mở tài khoản tự động ngay lập tức và gửi thông báo từ chối.
*   **Phân vùng Xám (Grey Zone) - 70% <= MS < 85%**: Vùng nghi ngờ (do khách hàng thay đổi ngoại hình nhẹ hoặc chất lượng camera thiết bị trung bình). 
    *   *Quy tắc xử lý*: Hệ thống tự động kích hoạt cuộc gọi **AI Video Bot**. Robot AI sẽ hỏi khách hàng 3 câu hỏi ngẫu nhiên và yêu cầu khách hàng cử động khuôn mặt theo hướng dẫn trực tiếp. 
    *   Nếu AI Video Bot đánh giá đạt yêu cầu -> Hệ thống tự động phê duyệt mở tài khoản.
    *   Nếu AI Video Bot đánh giá không đạt yêu cầu -> Hệ thống tự động từ chối mở tài khoản và hướng dẫn khách hàng ra quầy giao dịch vật lý để xác thực trực tiếp.

#### B. Quy tắc xử lý khi thông tin Khách hàng đã tồn tại trên hệ thống (Existing Customer Check)
*   Nếu số CCCD hoặc Số điện thoại đăng ký trùng khớp với một hồ sơ khách hàng hiện hữu (CIF) trên Core Banking:
    *   *Quy tắc*: Dừng quy trình mở tài khoản mới (tránh trùng lặp CIF).
    *   Hệ thống tự động kiểm tra xem CIF cũ đã đăng ký dịch vụ E-Banking hay chưa.
    *   Nếu chưa đăng ký E-Banking: Cho phép khách hàng thực hiện đăng ký nhanh E-Banking bằng cách xác thực sinh trắc học eKYC đối chiếu trực tiếp với ảnh khuôn mặt gốc lưu trữ trong CIF cũ. Nếu khớp -> Kích hoạt E-Banking tự động cho CIF cũ.
    *   Nếu đã đăng ký E-Banking: Tự động chuyển hướng khách hàng sang màn hình Đăng nhập ứng dụng, kèm tùy chọn khôi phục mật khẩu tự động qua xác thực khuôn mặt (FaceID Recovery).

#### C. Quy tắc kiểm tra danh sách đen và PEP (AML/PEP/Sanctions Risk Rules)
*   **Trùng khớp 100% (Exact Match) với Blacklist/Sanctions**: Hệ thống tự động từ chối mở tài khoản ngay lập tức. Không có ngoại lệ.
*   **Trùng khớp một phần (Partial Match) hoặc Trùng danh sách PEP (Chính trị gia/Người có ảnh hưởng)**:
    *   *Quy tắc*: Áp dụng phân lớp rủi ro tự động. Đối với khách hàng là PEP, quy định của Ngân hàng Nhà nước yêu cầu thẩm định chuyên sâu (EDD).
    *   Hệ thống tự động hiển thị biểu mẫu khảo sát thông tin thu nhập và nguồn tiền (Source of Funds Questionnaire) trực tiếp trên ứng dụng di động để khách hàng tự khai báo.
    *   Sau khi khách hàng điền xong, hệ thống sử dụng thuật toán chấm điểm rủi ro tự động. Nếu điểm rủi ro nằm trong ngưỡng an toàn -> Tự động mở tài khoản nhưng gắn nhãn danh mục khách hàng PEP trên Core Banking để hệ thống giám sát giao dịch (Transaction Monitoring) theo dõi sau này. Nếu vượt ngưỡng -> Chuyển luồng ra quầy.

---

### 5.2 Các giả định (Assumptions) để đạt "Zero manual operation"

Để dự án số hóa quy trình mở tài khoản eKYC vận hành tự động 100% mà không gặp rào cản, ABC Bank thiết lập các giả định nền tảng sau đây về mặt hạ tầng kỹ thuật quốc gia, kết nối bên thứ ba và pháp lý:

1.  **Tính sẵn sàng và SLA kết nối của Cơ sở dữ liệu Quốc gia về Dân cư (Bộ Công An)**: Giả định rằng cổng dịch vụ xác thực thẻ CCCD gắn chip và sinh trắc học của Bộ Công An hoạt động ổn định 24/7 với SLA kết nối đạt tối thiểu 99.9%, thời gian phản hồi API trung bình dưới 1.5 giây. Mọi chi phí truy vấn API được ngân hàng chi trả tự động theo gói cước thỏa thuận.
2.  **Khả năng hỗ trợ phần cứng NFC của thiết bị di động trên thị trường**: Giả định rằng phần lớn khách hàng mục tiêu của ABC Bank sở hữu thiết bị di động có tích hợp đầu đọc NFC (chiếm tỷ lệ >= 85% tổng số thiết bị trên thị trường di động Việt Nam hiện nay, bao gồm iPhone chạy iOS 13 trở lên và các máy Android trung - cao cấp). Với 15% thiết bị không hỗ trợ NFC còn lại, luồng Fallback xác thực qua ảnh chụp và đối chiếu API Bộ Công An được chấp nhận về mặt rủi ro.
3.  **Khung pháp lý đồng bộ về Hợp đồng điện tử và Chữ ký số**: Giả định rằng Luật Giao dịch điện tử sửa đổi và các Thông tư hướng dẫn của Ngân hàng Nhà nước Việt Nam cho phép các tổ chức tín dụng hoàn thiện hồ sơ mở tài khoản thanh toán trực tuyến 100% bằng chữ ký điện tử (e-Signature) hoặc chữ ký số dùng một lần (Ad-hoc Digital Signature) mà không yêu cầu lưu trữ hồ sơ giấy vật lý có chữ ký tay của khách hàng.
4.  **Độ tin cậy của nhà cung cấp giải pháp eKYC Core**: Các thuật toán AI (OCR, Liveness Check, Face Matching) được cung cấp bởi đối tác công nghệ hàng đầu thế giới hoặc do ngân hàng tự phát triển đạt chứng nhận tiêu chuẩn quốc tế về sinh trắc học **ISO/IEC 30107-3** (chứng nhận khả năng chống tấn công giả mạo sinh trắc học cấp độ 1 và 2).

---

## KẾT LUẬN & ĐỀ XUẤT TRIỂN KHAI

Tài liệu phân tích hệ thống trên đây định hình một quy trình mở tài khoản trực tuyến khép kín, an toàn và tối ưu hiệu năng cho ABC Bank. Việc áp dụng công nghệ đọc chip NFC và xác thực sinh trắc học qua CSDL quốc gia của Bộ Công An giúp ngân hàng kiểm soát rủi ro gian lận ở mức tiệm cận 0%, tạo tiền đề pháp lý vững chắc để thực hiện mục tiêu chiến lược **"Zero manual operation"**.

**Khuyến nghị tiếp theo:**
1.  Phê duyệt tài liệu phân tích hệ thống để làm căn cứ thiết kế API chi tiết (API Specifications).
2.  Tiến hành xây dựng môi trường thử nghiệm (Sandbox) kết nối trực tiếp với cổng xác thực của Bộ Công An và đối tác cung cấp AI Engine.
3.  Thiết kế bộ chỉ số đo lường hiệu quả (KPIs) cho hệ thống thực tế: Tỷ lệ mở tài khoản tự động thành công (Straight-Through Processing - STP Rate), Tỷ lệ lỗi ở từng bước (Drop-off Rate), và Tỷ lệ từ chối sai (False Rejection Rate - FRR).

---
*Tài liệu này thuộc quyền sở hữu trí tuệ của ABC Bank. Nghiêm cấm sao chép, phát tán dưới mọi hình thức khi chưa được phê duyệt bằng văn bản.*

---

## 6. DANH SÁCH USER STORY

Dưới đây là danh sách các User Story bao phủ toàn bộ luồng nghiệp vụ từ phía Khách hàng và Hệ thống quản trị, đi kèm với các Tiêu chí nghiệm thu (Acceptance Criteria - AC) chi tiết cho cả trường hợp thành công và thất bại:

*   **User Story 1: Xác thực số điện thoại qua mã OTP**
    *   *Câu chuyện:* Là một Khách hàng mới của ABC Bank, Tôi muốn đăng ký bằng số điện thoại di động và thực hiện xác thực qua mã OTP, Để khởi động quy trình định danh điện tử eKYC và mở tài khoản trực tuyến một cách an sau.
    *   *Tiêu chí nghiệm thu (Acceptance Criteria):*
        *   AC 1.1 (Thành công): Khách hàng nhập số điện thoại hợp lệ chưa từng đăng ký trên hệ thống ngân hàng. Hệ thống gửi mã OTP gồm 6 chữ số qua tin nhắn SMS đến thiết bị di động trong vòng dưới 10 giây. Khách hàng nhập đúng mã OTP trong thời gian hiệu lực (2 phút), hệ thống xác thực thành công và tự động chuyển sang bước tiếp theo.
        *   AC 1.2 (Thất bại - OTP hết hạn hoặc sai): Khách hàng nhập sai mã OTP hoặc nhập mã OTP khi đã quá hạn 2 phút. Hệ thống hiển thị thông báo lỗi chi tiết trên màn hình và hiển thị nút "Gửi lại OTP". Nếu khách hàng bấm gửi lại quá 3 lần liên tiếp trong 5 phút, hệ thống tự động khóa tạm thời số điện thoại đăng ký trong vòng 15 phút.
        *   AC 1.3 (Thất bại - Số điện thoại không hợp lệ): Khách hàng nhập số điện thoại sai định dạng chuẩn của các nhà mạng Việt Nam (không đủ chữ số, chứa chữ cái hoặc ký tự đặc biệt). Hệ thống báo lỗi ngay tại trường nhập dữ liệu và vô hiệu hóa nút "Tiếp tục".

*   **User Story 2: Thu thập và xác thực tài liệu CCCD gắn chip qua NFC**
    *   *Câu chuyện:* Là một Khách hàng, Tôi muốn chụp ảnh thẻ CCCD và quét chip NFC bằng điện thoại di động của mình, Để hệ thống tự động trích xuất thông tin cá nhân và kiểm tra tính toàn vẹn của giấy tờ mà tôi không cần phải tự nhập liệu thủ công.
    *   *Tiêu chí nghiệm thu (Acceptance Criteria):*
        *   AC 2.1 (Thành công - NFC hoạt động): Khách hàng chụp ảnh mặt trước/sau CCCD rõ nét và áp thẻ vào vùng cảm biến NFC trên thiết bị. Hệ thống thực hiện kết nối PACE mã hóa, đọc thành công dữ liệu từ chip bảo mật. Hệ thống tự động so khớp thông tin chữ viết (OCR) trên bề mặt thẻ với thông tin ký số bởi Bộ Công An trong chip NFC trùng khớp 100%, điền sẵn thông tin vào biểu mẫu hiển thị và cho phép khách hàng xác nhận.
        *   AC 2.2 (Thành công - Fallback không NFC): Thiết bị của khách hàng không hỗ trợ NFC hoặc đầu đọc NFC bị lỗi. Hệ thống tự động kích hoạt luồng Fallback: yêu cầu quét mã QR trên CCCD kết hợp chụp ảnh thẻ thông thường, gọi API đối chiếu trực tiếp dữ liệu nhân thân và ảnh chân dung với Cơ sở dữ liệu quốc gia về dân cư của Bộ Công An, tự động duyệt pass khi dữ liệu trùng khớp.
        *   AC 2.3 (Thất bại - Phát hiện thẻ giả mạo/chỉnh sửa vật lý): Hệ thống phát hiện thông tin OCR trên mặt thẻ vật lý không khớp với thông tin ký số gốc trích xuất từ chip NFC, hoặc phát hiện ảnh CCCD chụp lại qua màn hình điện thoại/máy tính khác. Hệ thống tự động từ chối giao dịch, hiển thị thông báo từ chối chung, ghi nhận log gian lận cấp độ cao và gửi thông tin thiết bị về hệ thống FDS.

*   **User Story 3: Xác thực sinh trắc học khuôn mặt**
    *   *Câu chuyện:* Là một Khách hàng, Tôi muốn xác thực khuôn mặt của mình thông qua camera trước của thiết bị di động, Để hệ thống chứng minh tôi là người thật đang trực tiếp thực hiện giao dịch và so sánh trùng khớp khuôn mặt tôi với ảnh chân dung trên giấy tờ định danh.
    *   *Tiêu chí nghiệm thu (Acceptance Criteria):*
        *   AC 3.1 (Thành công - Green Zone): Khách hàng đưa khuôn mặt vào khung hình camera theo hướng dẫn thời gian thực. Hệ thống kiểm tra Liveness thụ động xác định là người thật và điểm so khớp khuôn mặt (Face Matching Score) đạt >= 85% so với ảnh chân dung gốc trích xuất từ chip NFC. Hệ thống tự động chuyển khách hàng đến bước ký hợp đồng điện tử.
        *   AC 3.2 (Thành công - Grey Zone qua Video Bot): Điểm so khớp khuôn mặt nằm trong khoảng nghi vấn từ 70% đến dưới 85%. Hệ thống tự động khởi chạy luồng AI Video Bot để yêu cầu khách hàng thực hiện các cử động ngẫu nhiên (chớp mắt, quay đầu, đọc to mã hiển thị). Khách hàng thực hiện đúng toàn bộ yêu cầu, hệ thống tự động phê duyệt chuyển sang bước tiếp theo.
        *   AC 3.3 (Thất bại - Giả mạo sinh trắc học): Hệ thống phát hiện khách hàng sử dụng ảnh in, video phát lại trên màn hình khác hoặc mặt nạ silicon để bypass camera. Liveness Engine đánh giá lỗi, hệ thống tự động từ chối mở tài khoản ngay lập tức và ghi nhận Device ID vào danh sách theo dõi gian lận sinh trắc học.
        *   AC 3.4 (Thất bại - Không trùng khớp khuôn mặt): Điểm so khớp khuôn mặt dưới 70% hoặc quá trình xác thực với AI Video Bot ở Grey Zone bị lỗi/quá giờ. Hệ thống hiển thị thông báo từ chối mở tài khoản tự động và hướng dẫn người dùng tới quầy giao dịch gần nhất.

*   **User Story 4: Tự động khởi tạo hồ sơ và mở tài khoản trên Core Banking**
    *   *Câu chuyện:* Là Hệ thống Core Banking của ABC Bank, Tôi muốn nhận gói thông tin eKYC đã được duyệt hoàn toàn từ API Gateway để tự động tạo mã CIF và số tài khoản thanh toán mới cho khách hàng, Để hoàn tất thủ tục mở tài khoản tức thì mà không cần sự can thiệp thủ công từ nhân viên ngân hàng.
    *   *Tiêu chí nghiệm thu (Acceptance Criteria):*
        *   AC 4.1 (Thành công): Nhận gói tin eKYC hợp lệ đã ký số từ API Gateway. Hệ thống Core Banking tự động kiểm tra số CCCD chưa tồn tại trên hệ thống, tạo mã khách hàng (CIF) mới, mở tài khoản thanh toán mặc định, cấu hình hạn mức giao dịch eKYC ban đầu và trả về kết quả số tài khoản trong vòng dưới 1.0 giây.
        *   AC 4.2 (Thành công - Cơ chế Idempotency): Trong trường hợp API Gateway gửi yêu cầu tạo tài khoản lặp lại do lỗi mất kết nối mạng giữa chừng (sử dụng cùng một mã giao dịch eKYC duy nhất), Core Banking nhận diện yêu cầu trùng lặp và phản hồi ngay lập tức thông tin CIF và tài khoản đã tạo trước đó thay vì khởi tạo trùng lặp lần thứ hai.
        *   AC 4.3 (Thất bại - CIF đã tồn tại): Hệ thống phát hiện số CCCD đã có tài khoản hiện hữu trên Core Banking. Hệ thống tự động từ chối tạo CIF mới, trả về mã lỗi đặc thù để API Gateway chuyển hướng người dùng sang luồng liên kết tài khoản/khôi phục E-Banking tự động.

*   **User Story 5: Tự động rà soát danh sách đen (Blacklist/PEP) và phòng chống gian lận**
    *   *Câu chuyện:* Là Hệ thống Quản trị rủi ro & Tuân thủ, Tôi muốn tự động đối chiếu thông tin cá nhân của khách hàng đăng ký với các danh sách đen AML/PEP và kiểm tra hành vi thiết bị, Để loại bỏ các rủi ro pháp lý và gian lận tài chính một cách tự động trước khi cho phép tạo tài khoản.
    *   *Tiêu chí nghiệm thu (Acceptance Criteria):*
        *   AC 5.1 (Thành công): Thông tin khách hàng hoàn toàn sạch (không trùng khớp danh sách PEP/AML) và phân tích thiết bị an toàn (không bị root/jailbreak, không dùng VPN giả lập). Hệ thống tự động xác nhận trạng thái phê duyệt rủi ro và chuyển tiếp giao dịch.
        *   AC 5.2 (Thành công - Thẩm định PEP tự động): Khách hàng trùng danh sách PEP mức độ rủi ro trung bình. Hệ thống tự động hiển thị biểu mẫu khảo sát nguồn tiền trực tuyến trên app. Khách hàng hoàn tất khai báo, hệ thống chấm điểm tự động đạt yêu cầu, cho phép mở tài khoản đồng thời tự động cập nhật nhãn cảnh báo PEP trên Core Banking để phục vụ giám sát giao dịch sau này.
        *   AC 5.3 (Thất bại - Trùng danh sách đen 100%): Khách hàng trùng khớp danh sách đen trừng phạt hoặc danh sách truy nã quốc tế. Hệ thống tự động dừng quy trình mở tài khoản ngay lập tức, ghi nhận log kiểm toán chi tiết và hiển thị thông báo lỗi kỹ thuật chung chung ra ứng dụng di động để bảo mật nghiệp vụ.

---

## 7. DANH SÁCH USE CASE

Dưới đây là các Use Case chính đặc tả hoạt động cốt lõi của hệ thống eKYC tự động hóa hoàn toàn tại ABC Bank:

*   **Use Case 1: Xác thực tài liệu định danh bằng CCCD gắn chip qua NFC (UC01)**
    *   *Tác nhân chính (Primary Actor):* Khách hàng (Customer)
    *   *Tiền điều kiện (Pre-conditions):*
        *   Khách hàng đã cài đặt ứng dụng ABC Bank Mobile App trên điện thoại thông minh hỗ trợ kết nối NFC.
        *   Khách hàng đã thực hiện xác thực thành công số điện thoại qua OTP.
        *   Khách hàng có sẵn thẻ CCCD gắn chip vật lý còn hiệu lực.
    *   *Luồng sự kiện chính (Main Flow):*
        *   1. Khách hàng lựa chọn đăng ký mở tài khoản trực tuyến qua CCCD gắn chip trên ứng dụng.
        *   2. Ứng dụng hiển thị màn hình hướng dẫn chụp ảnh và quét chip NFC.
        *   3. Khách hàng sử dụng camera trước/sau để chụp ảnh mặt trước và mặt sau của thẻ CCCD gắn chip.
        *   4. Ứng dụng tự động kiểm tra chất lượng hình ảnh (độ sáng, độ nét, không mất góc) và trích xuất thông tin ban đầu bằng OCR.
        *   5. Ứng dụng hiển thị thông báo yêu cầu áp thẻ CCCD gắn chip vào mặt lưng thiết bị di động để quét NFC.
        *   6. Khách hàng áp thẻ và giữ nguyên vị trí thẻ trong suốt quá trình truyền nhận dữ liệu.
        *   7. SDK thiết lập kết nối PACE mã hóa với chip bảo mật trên thẻ và đọc thông tin cá nhân mã hóa cùng ảnh chân dung gốc chất lượng cao.
        *   8. Hệ thống gửi thông tin nhân thân đã giải mã cùng chữ ký số của chip lên cổng xác thực Bộ Công An để kiểm chứng.
        *   9. Cổng Bộ Công An thực hiện đối chéo và phản hồi xác nhận dữ liệu thẻ là chính xác và hợp lệ (thẻ thật, không bị thu hồi).
        *   10. Hệ thống lưu trữ thông tin nhân thân đã xác thực và hiển thị lên màn hình ứng dụng để khách hàng rà soát lại thông tin.
    *   *Hậu điều kiện (Post-conditions):* Thông tin cá nhân đã xác thực của khách hàng cùng ảnh chân dung gốc trích xuất từ chip được ghi nhận thành công trên hệ thống, làm cơ sở cho bước xác thực sinh trắc học tiếp theo.

*   **Use Case 2: Xác thực sinh trắc học khuôn mặt và Liveness Check (UC02)**
    *   *Tác nhân chính (Primary Actor):* Khách hàng (Customer)
    *   *Tiền điều kiện (Pre-conditions):*
        *   Khách hàng đã hoàn thành Use Case xác thực tài liệu định danh (UC01) thành công.
        *   Thiết bị di động của khách hàng có camera trước hoạt động bình thường.
    *   *Luồng sự kiện chính (Main Flow):*
        *   1. Ứng dụng di động hiển thị thông báo yêu cầu thực hiện quét khuôn mặt để xác thực sinh trắc học.
        *   2. Khách hàng điều chỉnh vị trí camera trước đưa khuôn mặt nằm trọn trong khung hình elip hướng dẫn.
        *   3. Hệ thống kích hoạt camera và tự động thu thập luồng hình ảnh khuôn mặt của khách hàng.
        *   4. Liveness Engine phân tích cấu trúc 3D, kết cấu da và chuyển động để thực hiện kiểm tra Liveness thụ động, xác nhận là thực thể sống.
        *   5. Hệ thống trích xuất đặc trưng sinh trắc học khuôn mặt từ hình ảnh trực tiếp.
        *   6. Face Matching Engine tiến hành so khớp vector đặc trưng khuôn mặt trực tiếp với vector ảnh chân dung gốc trích xuất từ chip NFC.
        *   7. Hệ thống đối chiếu điểm số trùng khớp (Matching Score) trả về đạt trên ngưỡng phê duyệt tự động (>= 85%).
        *   8. Hệ thống lưu kết quả đối sánh sinh trắc học thành công và tự động chuyển tiếp khách hàng sang màn hình điều khoản ký hợp đồng điện tử.
    *   *Hậu điều kiện (Post-conditions):* Sinh trắc học của khách hàng được xác minh trùng khớp hoàn toàn với hồ sơ nhân thân, trạng thái xác thực khuôn mặt chuyển sang "PASSED".

*   **Use Case 3: Tự động khởi tạo CIF và Tài khoản trên Core Banking (UC03)**
    *   *Tác nhân chính (Primary Actor):* API Gateway / Hệ thống Core Banking
    *   *Tiền điều kiện (Pre-conditions):*
        *   Phiên giao dịch eKYC của khách hàng đã hoàn thành và đạt trạng thái được phê duyệt tự động hoàn toàn ("APPROVED" từ hệ thống AI và FDS).
        *   Khách hàng đã xác nhận đồng ý ký số hợp đồng mở tài khoản điện tử.
    *   *Luồng sự kiện chính (Main Flow):*
        *   1. API Gateway đóng gói toàn bộ hồ sơ dữ liệu eKYC của khách hàng (gồm dữ liệu nhân thân từ chip NFC, ảnh sinh trắc học, kết quả kiểm tra FDS/AML và hợp đồng điện tử đã ký).
        *   2. API Gateway gửi yêu cầu tạo khách hàng mới (CIF) đến Core Banking thông qua ESB, đính kèm mã định danh giao dịch eKYC duy nhất (Idempotency Key).
        *   3. Core Banking tiếp nhận yêu cầu, kiểm tra tính duy nhất của mã giao dịch và số CCCD định danh để đảm bảo không bị tạo trùng lặp.
        *   4. Core Banking thực hiện khởi tạo hồ sơ CIF mới cho khách hàng với các thông tin cá nhân đồng bộ trực tiếp từ kết quả eKYC.
        *   5. Core Banking tự động mở tài khoản thanh toán thanh khoản liên kết với CIF vừa khởi tạo.
        *   6. Core Banking gửi phản hồi thông báo tạo CIF và tài khoản thành công về API Gateway kèm theo mã CIF và số tài khoản mới.
        *   7. Hệ thống tự động kích hoạt tài khoản E-Banking và phát hành thông tin tài khoản, mật khẩu đăng nhập lần đầu và tài liệu hợp đồng điện tử cho khách hàng qua SMS và Email.
    *   *Hậu điều kiện (Post-conditions):* Khách hàng đã được khởi tạo thông tin CIF và tài khoản thanh toán hoạt động chính thức trên Core Banking, sẵn sàng thực hiện các giao dịch trực tuyến trên ứng dụng.

