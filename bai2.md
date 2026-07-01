# BÀI TẬP 02: Xây dựng tài liệu Đặc tả phần mềm (SRS) cho tính năng eKYC (SS12)

## PHẦN 1: CHUỖI PROMPT ĐÃ SỬ DỤNG (TƯƠNG ĐƯƠNG FILE 01)

### Lượt Prompt duy nhất (Mega-Prompt) thiết kế SRS
```text
[Vai trò] Hãy đóng vai trò là một Senior Business Analyst và System Architect.
[Bối cảnh] Dựa trên kết quả phân tích nghiệp vụ hệ thống mở tài khoản eKYC của ABC Bank ở Bài 01 (bao gồm luồng cơ bản: Đăng ký SĐT -> OCR CCCD -> Liveness Check -> Đối chiếu -> Cấp tài khoản tự động), Ban Giám đốc đã chốt Scope. 
[Nhiệm vụ] Hãy viết tài liệu Đặc tả Phần mềm (Software Requirements Specification - SRS) chính thức theo chuẩn IEEE để bàn giao cho đội ngũ Development và QA.
[Cấu trúc yêu cầu] Tài liệu phải tuân thủ nghiêm ngặt 5 phần sau:
- Phần 1: Introduction (Purpose, Scope, Definitions/Acronyms như eKYC, OCR, Liveness Check, CIF).
- Phần 2: Overall Description (Product Perspective, User Classes, Constraints về luật bảo vệ dữ liệu và công nghệ).
- Phần 3: Specific Functional Requirements (Chi tiết các module: Đăng ký tài khoản, Upload & Đọc CCCD, Xác thực khuôn mặt, Kích hoạt tài khoản).
- Phần 4: Non-Functional Requirements (Security, Performance, Availability).
- Phần 5: Visual Diagram (Sinh mã `mermaid` chuẩn cú pháp biểu đồ Use Case mô tả tương tác giữa Customer, eKYC System và Core Banking).
[Định dạng] Trình bày chuyên nghiệp, sử dụng Markdown chuẩn.
```

---

## PHẦN 2: TÀI LIỆU SRS HOÀN CHỈNH (TƯƠNG ĐƯƠNG FILE 02)

# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
**Project:** ABC Bank eKYC Onboarding System
**Version:** 1.0

### 1. Introduction (Giới thiệu chung)
#### 1.1 Purpose (Mục đích)
Tài liệu này cung cấp đặc tả chi tiết về các yêu cầu phần mềm cho hệ thống "Mở tài khoản trực tuyến qua eKYC" của ABC Bank. Tài liệu phục vụ làm cơ sở kỹ thuật và nghiệp vụ cho đội ngũ Development, QA và Quản lý dự án trong suốt quá trình phát triển và kiểm thử.

#### 1.2 Scope (Phạm vi)
Hệ thống cho phép khách hàng mới đăng ký mở tài khoản ngân hàng từ xa thông qua ứng dụng di động ABC Bank mà không cần đến quầy giao dịch. Phạm vi bao gồm: Đăng ký thông tin, trích xuất dữ liệu từ giấy tờ tùy thân (OCR), nhận diện khuôn mặt sinh trắc học (Liveness), và tự động tạo thông tin khách hàng (CIF) trên Core Banking.

#### 1.3 Definitions and Acronyms (Thuật ngữ và viết tắt)
*   **eKYC (Electronic Know Your Customer):** Quy trình nhận biết và định danh khách hàng điện tử.
*   **OCR (Optical Character Recognition):** Công nghệ nhận dạng ký tự quang học để trích xuất text từ ảnh chụp giấy tờ (CCCD).
*   **Liveness Check:** Công nghệ chống giả mạo sinh trắc học, đảm bảo thực thể trước camera là người thật.
*   **CIF (Customer Information File):** Mã hồ sơ thông tin khách hàng duy nhất trên hệ thống Core Banking.

### 2. Overall Description (Mô tả tổng quan)
#### 2.1 Product Perspective (Góc nhìn sản phẩm)
Đây là một module mới tích hợp trực tiếp vào Mobile App hiện hữu của ABC Bank. Hệ thống giao tiếp với các Third-party AI Service (cung cấp module OCR/Liveness) và kết nối trực tiếp với hệ thống Core Banking nội bộ thông qua API Gateway.

#### 2.2 User Classes and Characteristics (Đặc điểm người dùng)
*   **Customer (Khách hàng):** Công dân Việt Nam đủ 18 tuổi trở lên, sử dụng smartphone có kết nối internet, có nhu cầu mở tài khoản nhanh chóng mà không cần ra quầy.
*   **BO / Teller (Giao dịch viên - Exception Flow):** Xử lý thủ công các hồ sơ bị cảnh báo gian lận hoặc độ chính xác Face Matching nằm ở ngưỡng nghi ngờ (80-89%).

#### 2.3 Constraints (Ràng buộc hệ thống)
*   **Pháp lý:** Phải tuân thủ tuyệt đối Nghị định 13/2023/NĐ-CP về Bảo vệ dữ liệu cá nhân (PDPD).
*   **Công nghệ:** Phụ thuộc vào chất lượng camera của thiết bị khách hàng và sự ổn định của kết nối mạng (3G/4G/Wifi).

### 3. Specific Functional Requirements (Yêu cầu chức năng chi tiết)
#### 3.1 Module: Đăng ký tài khoản (Account Registration)
*   **REQ-F01.1:** Hệ thống yêu cầu người dùng nhập số điện thoại chưa từng đăng ký và gửi mã OTP qua SMS.
*   **REQ-F01.2:** Mã OTP có hiệu lực trong 60 giây. Khóa luồng đăng ký tạm thời sau 5 lần nhập sai liên tiếp.

#### 3.2 Module: Upload & Đọc CCCD (OCR)
*   **REQ-F02.1:** Cung cấp giao diện Camera với khung hướng dẫn (Overlay guide) để chụp mặt trước và mặt sau CCCD gắn chip.
*   **REQ-F02.2:** Hệ thống tự động đẩy ảnh lên AI Engine, bóc tách và tự động điền các trường: Họ tên, Số CCCD, Ngày sinh, Giới tính, Quê quán.
*   **REQ-F02.3:** Báo lỗi và yêu cầu chụp lại nếu ảnh bị lóa, mờ, mất góc hoặc hệ thống phát hiện đây là giấy tờ giả (chụp lại từ màn hình thiết bị khác).

#### 3.3 Module: Xác thực khuôn mặt (Face Liveness & Matching)
*   **REQ-F03.1:** Yêu cầu người dùng thực hiện các hành động ngẫu nhiên (chớp mắt, quay trái, mỉm cười) trong 3-5 giây để quay video kiểm tra Liveness.
*   **REQ-F03.2:** Hệ thống trích xuất frame ảnh tốt nhất từ video để so sánh với ảnh chân dung cắt ra từ CCCD. Tỷ lệ trùng khớp (Matching Score) để pass tự động phải đạt `>= 90%`.

#### 3.4 Module: Kích hoạt tài khoản (Account Activation)
*   **REQ-F04.1:** Gửi toàn bộ gói dữ liệu đã xác thực thành công về Core Banking để sinh mã CIF và Số tài khoản mới.
*   **REQ-F04.2:** Tự động gửi SMS và Email thông báo Số tài khoản, Mật khẩu đăng nhập tạm thời cho khách hàng.

### 4. Non-Functional Requirements (Yêu cầu phi chức năng)
#### 4.1 Security (Bảo mật)
*   Dữ liệu nhạy cảm (Ảnh CCCD, Video khuôn mặt) phải được mã hóa chuẩn AES-256 ở trạng thái nghỉ và truyền tải qua TLS 1.3.
*   Tuyệt đối không lưu trữ bất kỳ hình ảnh CCCD nào ở bộ nhớ đệm (Cache) trên thiết bị di động của khách hàng.

#### 4.2 Performance (Hiệu năng)
*   Thời gian xử lý trích xuất OCR trả về kết quả `< 2000ms` (2 giây).
*   Tổng thời gian toàn bộ luồng eKYC tự động (từ lúc gửi ảnh đến khi có kết quả đối chiếu) `< 5000ms`.

#### 4.3 Availability (Tính sẵn sàng)
*   Hệ thống eKYC và API Gateway phải đạt độ khả dụng `99.9%`, cho phép khách hàng mở tài khoản 24/7 (bao gồm Lễ, Tết).

### 5. Visual Diagram (Sơ đồ trực quan)

```mermaid
flowchart TD
    %% Định nghĩa các Actor
    Cust((Khách hàng))
    Core((Core Banking))
    AI((AI eKYC Engine))
    
    %% Định nghĩa System Boundary
    subgraph ABC Bank eKYC System
        UC1(Đăng ký SĐT & OTP)
        UC2(Chụp & Đọc OCR CCCD)
        UC3(Xác thực khuôn mặt Liveness)
        UC4(Đối chiếu Face Match)
        UC5(Khởi tạo CIF & Số TK)
    end
    
    %% Luồng tương tác của Actor với Use Cases
    Cust --> UC1
    Cust --> UC2
    Cust --> UC3
    
    %% Tương tác với Third-party AI
    UC2 -- Gửi ảnh CCCD --> AI
    UC3 -- Gửi Video khuôn mặt --> AI
    UC4 -- Lấy điểm Matching Score --> AI
    
    %% Logic include
    UC4 -.->|include nếu Match >= 90%| UC5
    
    %% Tương tác với Core Banking
    UC5 -- Gọi API tạo TK --> Core
```
*(Ghi chú: Sinh viên copy đoạn mã mermaid trên paste vào công cụ `mermaid.live` hoặc plugin hỗ trợ trên VSCode/Notion để kết xuất (render) thành hình ảnh sơ đồ Use Case, sau đó lưu vào file DOCX/PDF khi nộp bài).*

---

## PHẦN 3: HƯỚNG DẪN NỘP ẢNH CHỤP MÀN HÌNH (FILE 03)
Sinh viên sử dụng đoạn Mega-Prompt ở **Phần 1**, dán vào ChatGPT / Gemini / Antigravity để chạy thực tế. Sau đó, chụp toàn màn hình đoạn văn bản AI phản hồi để chứng minh luồng làm việc.
