# SOFTWARE REQUIREMENTS SPECIFICATION (SRS)
**Project Name:** Hotel Management System (Smart Hotel)
**Document Version:** 1.0

---

## 1. Introduction
Tài liệu Đặc tả Yêu cầu Phần mềm (SRS) này cung cấp một cái nhìn tổng quan toàn diện về Hệ thống Quản lý Khách sạn & Resort (Hotel Management System). Mục đích của tài liệu là định nghĩa rõ ràng các yêu cầu chức năng, phi chức năng, quy trình nghiệp vụ và cấu trúc dữ liệu của hệ thống, làm cơ sở vững chắc cho đội ngũ thiết kế, lập trình và kiểm thử trong quá trình triển khai dự án.

## 2. Project Overview
Hệ thống Quản lý Khách sạn & Resort là một nền tảng số hóa toàn diện được thiết kế để thay thế các quy trình thủ công truyền thống. Hệ thống hỗ trợ quản lý mọi hoạt động cốt lõi của khách sạn, từ khi khách hàng thực hiện tìm kiếm và đặt phòng, tiến hành thủ tục nhận phòng (Check-in), sử dụng các dịch vụ tiện ích, cho đến khi trả phòng (Check-out) và thanh toán. Giải pháp này cũng hỗ trợ việc quản lý tập trung cho các chuỗi khách sạn có nhiều chi nhánh.

## 3. Business Objectives
Việc triển khai hệ thống hướng tới các mục tiêu chiến lược sau:
* **Tự động hóa và chuẩn hóa quy trình:** Số hóa vòng đời lưu trú của khách hàng nhằm giảm thiểu các công việc giấy tờ và sai sót từ con người.
* **Tối ưu hóa công suất phòng (Occupancy Rate):** Quản lý tình trạng phòng theo thời gian thực để khai thác tối đa nguồn lực, tránh tình trạng overbooking.
* **Nâng cao trải nghiệm khách hàng (Guest Experience):** Rút ngắn thời gian chờ đợi tại quầy lễ tân và cá nhân hóa dịch vụ dựa trên lịch sử lưu trú.
* **Tăng trưởng doanh thu và Tối ưu chi phí:** Thúc đẩy việc bán chéo (cross-sell) dịch vụ (nhà hàng, spa) và giảm thiểu thất thoát doanh thu nhờ tính năng theo dõi chi phí chặt chẽ.
* **Cung cấp dữ liệu quản trị (Data-driven):** Hỗ trợ Ban giám đốc ra quyết định thông qua hệ thống báo cáo trực quan tức thời.

## 4. Project Scope
**Trong phạm vi (In-Scope):**
* Quản lý Lễ tân và Đặt phòng (Reservation & Front Desk).
* Quản lý Buồng phòng và Trạng thái vệ sinh (Housekeeping).
* Quản lý Dịch vụ phát sinh và Minibar (POS & Services).
* Quản lý Thu ngân, Hóa đơn và Thanh toán đa phương thức (Billing & Payments).
* Quản lý Hồ sơ khách hàng cơ bản (CRM).
* Hệ thống Báo cáo Thống kê Doanh thu và Công suất phòng (Dashboard & Reporting).

**Ngoài phạm vi (Out-of-Scope) trong Giai đoạn 1:**
* Tích hợp phần mềm Kế toán chuyên sâu (sẽ triển khai thông qua API xuất dữ liệu ở giai đoạn sau).
* Phân hệ Quản trị Nhân sự (HRM) và tính lương phức tạp.
* Hệ thống AI tự động điều chỉnh giá phòng (Dynamic Pricing).

## 5. Actors
Hệ thống được vận hành bởi 3 nhóm đối tượng người dùng nội bộ và giao tiếp với 1 hệ thống bên ngoài:
1. **Lễ tân (Receptionist):** Người trực tiếp tiếp đón khách, xử lý nghiệp vụ nhận/trả phòng, tính tiền và chăm sóc khách hàng.
2. **Nhân viên Buồng phòng (Housekeeper):** Người đảm nhận việc làm sạch, kiểm tra tình trạng phòng và cập nhật lên hệ thống.
3. **Quản lý / Giám đốc (Hotel Manager):** Người giám sát tổng thể, thiết lập danh mục, giá phòng và xem báo cáo tài chính.
4. **Cổng Thanh Toán (Payment Gateway):** Hệ thống bên ngoài (External Actor) xử lý các giao dịch quẹt thẻ và chuyển khoản trực tuyến.

## 6. Core Modules
1. **Module Lễ tân & Đặt phòng (Front Desk & Reservation Module):** Xử lý đặt phòng, Check-in, Check-out, quản lý thông tin khách lưu trú và lập hóa đơn thanh toán.
2. **Module Quản lý Buồng phòng (Housekeeping Module):** Phân công và theo dõi tiến độ dọn dẹp, đồng bộ trạng thái phòng với bộ phận Lễ tân.
3. **Module Báo cáo & Thống kê (Reporting Module):** Cung cấp các biểu đồ tài chính, báo cáo hoạt động kinh doanh dành cho cấp quản lý.

## 7. Functional Requirements

| Nhóm Nghiệp vụ | Mã ID | Tên chức năng | Mô tả chức năng | Actor |
| :--- | :--- | :--- | :--- | :--- |
| **Quản lý phòng** | FR-RM-01 | Quản lý danh mục phòng | Thêm, sửa, xóa thông tin phòng (số phòng, loại, sức chứa). | Quản lý |
| | FR-RM-02 | Cấu hình giá phòng | Thiết lập và điều chỉnh giá theo ngày thường, lễ, mùa. | Quản lý |
| | FR-RM-03 | Xem sơ đồ phòng | Hiển thị sơ đồ lưới trạng thái phòng theo thời gian thực. | Lễ tân, Quản lý |
| **Đặt phòng** | FR-BK-01 | Tạo mới Đặt phòng | Ghi nhận ngày đến/đi, loại phòng, thông tin người đặt. | Lễ tân |
| | FR-BK-02 | Quản lý Đặt phòng | Cập nhật, thay đổi lịch trình hoặc hủy bỏ đơn đặt phòng. | Lễ tân |
| | FR-BK-03 | Cảnh báo Overbooking | Hệ thống chặn hoặc cảnh báo khi đặt vượt quá số phòng trống. | Lễ tân |
| **Lễ tân** | FR-FO-01 | Check-in | Gán phòng cho khách, quét/nhập thông tin định danh. | Lễ tân |
| | FR-FO-02 | Check-out | Cập nhật trạng thái khách thành "Đã trả phòng", phòng sang "Chờ dọn". | Lễ tân |
| **Thanh toán** | FR-PM-01 | Ghi nhận dịch vụ | Thêm chi phí nhà hàng, minibar, giặt ủi vào hồ sơ phòng. | Lễ tân, Buồng phòng |
| | FR-PM-02 | Thanh toán & Xuất hóa đơn| Tổng hợp chi phí, áp dụng mã giảm giá, ghi nhận thanh toán. | Lễ tân |
| **Buồng phòng** | FR-HK-01 | Trạng thái buồng phòng | Thay đổi trạng thái: Chờ dọn -> Đang dọn -> Đã sạch. | Buồng phòng |
| | FR-HK-02 | Báo cáo Minibar & Thất lạc| Ghi nhận đồ uống khách dùng và báo cáo tài sản thất lạc. | Buồng phòng |
| **Khách hàng** | FR-CM-01 | Quản lý hồ sơ Khách | Lưu trữ thông tin cá nhân và lịch sử lưu trú (CRM cơ bản). | Lễ tân, Quản lý |
| **Nhân viên** | FR-HR-01 | Phân quyền tài khoản | Tạo tài khoản, khóa và cấp quyền truy cập theo vai trò. | Quản lý |
| **Báo cáo** | FR-RP-01 | Báo cáo Doanh thu | Biểu đồ doanh thu theo ngày/tháng, phân tách theo nguồn thu. | Quản lý |
| | FR-RP-02 | Báo cáo Công suất phòng | Hiển thị tỉ lệ lấp đầy phòng (Occupancy Rate) hiện tại và dự kiến. | Quản lý |

## 8. Non-functional Requirements

| Nhóm | Mã NFR | Tiêu chí | Giải thích |
| :--- | :--- | :--- | :--- |
| **Performance** | NFR-PER-01 | Response Time | Phản hồi tác vụ cơ bản dưới 2 giây. Báo cáo phức tạp dưới 10 giây. |
| | NFR-PER-02 | Concurrency | Xử lý ổn định 500 phiên đăng nhập đồng thời. |
| **Security** | NFR-SEC-01 | Data Encryption | Mã hóa truyền tải SSL/TLS. Mật khẩu phải được băm (hash) an toàn. |
| | NFR-SEC-02 | PCI-DSS | Tuân thủ tiêu chuẩn thẻ thanh toán bảo mật quốc tế. |
| **Reliability** | NFR-REL-01 | Data Integrity | Hoàn tác (rollback) giao dịch khi có sự cố ngắt kết nối hoặc mất điện đột ngột. |
| **Availability**| NFR-AVA-01 | Uptime | Hệ thống đạt thời gian hoạt động 99.9%, hỗ trợ kinh doanh 24/7. |
| **Scalability** | NFR-SCA-01 | Horizontal Scaling | Kiến trúc có thể thêm chi nhánh khách sạn mới mà không làm thay đổi hệ thống lõi. |
| **Maintainability**| NFR-MNT-01| Zero Downtime Update | Cập nhật hệ thống vào ban đêm với thời gian gián đoạn tối thiểu. |
| **Backup** | NFR-BKP-01 | RPO & RTO | Điểm phục hồi dữ liệu tối đa 24 giờ. Thời gian phục hồi sau sự cố tối đa 4 giờ. |
| **Audit Log** | NFR-AUD-01 | Tracing | Ghi vết mọi hành động nhạy cảm (đổi giá, xóa hóa đơn, đăng nhập) vào nhật ký hệ thống. |

## 9. User Stories

**Dành cho Lễ tân (Receptionist):**
* **US-REC-01:** Là một Lễ tân, tôi muốn xem sơ đồ trạng thái phòng thời gian thực, để tư vấn và xếp phòng chính xác, tránh overbooking.
* **US-REC-02:** Là một Lễ tân, tôi muốn tạo mới booking có đủ thông tin, để chuẩn bị đón tiếp khách chu đáo.
* **US-REC-03:** Là một Lễ tân, tôi muốn thực hiện Check-in nhanh gọn, để rút ngắn thời gian khách đợi tại quầy.
* **US-REC-04:** Là một Lễ tân, tôi muốn hệ thống tổng hợp mọi chi phí vào hóa đơn khi Check-out, để thu tiền chính xác không bị sót dịch vụ.

**Dành cho Nhân viên Buồng phòng (Housekeeper):**
* **US-HKP-01:** Là Nhân viên Buồng phòng, tôi muốn xem danh sách phòng cần dọn trên di động, để biết ưu tiên phòng nào trước (VD: phòng khách sắp đến).
* **US-HKP-02:** Là Nhân viên Buồng phòng, tôi muốn đổi trạng thái "Đã sạch" ngay sau khi dọn xong, để Lễ tân lập tức biết và giao phòng cho khách.
* **US-HKP-03:** Là Nhân viên Buồng phòng, tôi muốn ghi nhận đồ dùng Minibar, để Lễ tân tự động cộng tiền vào hóa đơn.

**Dành cho Quản lý (Manager):**
* **US-MNG-01:** Là một Quản lý, tôi muốn xem biểu đồ doanh thu theo thời gian, để nắm được sức khỏe tài chính của khách sạn.
* **US-MNG-02:** Là một Quản lý, tôi muốn theo dõi báo cáo công suất phòng, để quyết định điều chỉnh giá hoặc chạy khuyến mãi.
* **US-MNG-03:** Là một Quản lý, tôi muốn thay đổi giá phòng linh hoạt, để tối đa hóa lợi nhuận trong mùa cao điểm.

## 10. Use Case Diagram

```mermaid
flowchart LR
    %% Định nghĩa Actors
    Receptionist([Lễ tân])
    Housekeeper([Nhân viên Buồng phòng])
    Manager([Quản lý / Giám đốc])
    PaymentGateway([<< Actor Bên ngoài >>\nCổng Thanh Toán])

    %% System Boundary
    subgraph SystemBoundary [Hệ thống Quản lý Khách sạn & Resort]
        direction TB
        UC_Login(Đăng nhập Hệ thống)
        UC_SearchBooking(Tìm kiếm Đặt phòng)
        
        UC1(Quản lý Đặt phòng)
        UC2(Thực hiện Check-in)
        UC3(Thực hiện Check-out)
        UC4(Thanh toán & Xuất hóa đơn)
        UC_Discount(Áp dụng Mã giảm giá)
        UC5(Quản lý Hồ sơ Khách)
        UC6(Xem Sơ đồ trạng thái phòng)
        
        UC7(Xem danh sách phòng dọn dẹp)
        UC8(Cập nhật trạng thái phòng)
        UC9(Báo cáo Minibar & Thất lạc)
        
        UC10(Quản lý Danh mục Phòng)
        UC11(Cấu hình Giá phòng)
        UC12(Quản lý Tài khoản Nhân viên)
        UC13(Xem Báo cáo Thống kê)

        UC2 -. "<< include >>" .-> UC_SearchBooking
        UC3 -. "<< include >>" .-> UC_SearchBooking
        UC_Discount -. "<< extend >>" .-> UC4
    end

    Receptionist --- UC_Login
    Housekeeper --- UC_Login
    Manager --- UC_Login

    Receptionist --- UC1
    Receptionist --- UC2
    Receptionist --- UC3
    Receptionist --- UC4
    Receptionist --- UC5
    Receptionist --- UC6

    Housekeeper --- UC7
    Housekeeper --- UC8
    Housekeeper --- UC9

    Manager --- UC6
    Manager --- UC10
    Manager --- UC11
    Manager --- UC12
    Manager --- UC13

    UC4 --- PaymentGateway

    classDef actorStyle fill:#f9f9f9,stroke:#333,stroke-width:2px,color:#000;
    classDef extActorStyle fill:#ffe0b2,stroke:#ff9800,stroke-width:2px,color:#000;
    classDef usecaseStyle fill:#e1f5fe,stroke:#03a9f4,stroke-width:2px,color:#000;
    classDef extIncludeStyle fill:#e8f5e9,stroke:#4caf50,stroke-width:1px,stroke-dasharray: 5 5,color:#000;
    classDef systemStyle fill:#ffffff,stroke:#999,stroke-width:2px,stroke-dasharray: 5 5;
    
    class Receptionist,Housekeeper,Manager actorStyle;
    class PaymentGateway extActorStyle;
    class UC_Login,UC1,UC2,UC3,UC4,UC5,UC6,UC7,UC8,UC9,UC10,UC11,UC12,UC13 usecaseStyle;
    class UC_SearchBooking,UC_Discount extIncludeStyle;
    class SystemBoundary systemStyle;
```

## 11. Entity Relationship Diagram (ERD)

```mermaid
erDiagram
    ROOM_TYPES ||--|{ ROOMS : "phân loại"
    GUESTS ||--o{ BOOKINGS : "thực hiện"
    USERS ||--o{ BOOKINGS : "tạo/quản lý"
    
    BOOKINGS ||--|{ BOOKING_DETAILS : "bao gồm"
    ROOMS ||--o{ BOOKING_DETAILS : "được phân bổ trong"
    
    BOOKINGS ||--|| INVOICES : "sinh ra"
    INVOICES ||--o{ INVOICE_DETAILS : "bao gồm chi phí"
    SERVICES ||--o{ INVOICE_DETAILS : "được tính trong"
    
    INVOICES ||--o{ PAYMENTS : "được thanh toán qua"

    USERS {
        string UserID PK
        string Username
        string PasswordHash
        string FullName
        string Phone
        string Email
        string Role
        string Status
    }

    GUESTS {
        string GuestID PK
        string FullName
        string IdentityNumber
        string Phone
        string Email
    }

    ROOM_TYPES {
        string TypeID PK
        string TypeName
        float BasePrice
        int Capacity
    }

    ROOMS {
        string RoomID PK
        string RoomNumber
        string TypeID FK
        string Status
    }

    BOOKINGS {
        string BookingID PK
        string GuestID FK
        string UserID FK
        datetime CheckInDate
        datetime CheckOutDate
        float Deposit
        string Status
        string Notes
    }

    BOOKING_DETAILS {
        string BookingDetailID PK
        string BookingID FK
        string RoomID FK
        float PriceAtBooking
    }

    SERVICES {
        string ServiceID PK
        string ServiceName
        string Category
        float Price
    }

    INVOICES {
        string InvoiceID PK
        string BookingID FK
        float TotalAmount
        string Status
    }
    
    PAYMENTS {
        string PaymentID PK
        string InvoiceID FK
        float Amount
        string PaymentMethod
        datetime TransactionDate
    }

    INVOICE_DETAILS {
        string DetailID PK
        string InvoiceID FK
        string ServiceID FK
        int Quantity
        float SubTotal
    }
```

## 12. Assumptions
* Nhân viên vận hành tại các cơ sở khách sạn đã có kỹ năng thao tác máy tính cơ bản.
* Hạ tầng mạng Internet nội bộ và băng thông rộng được cung cấp ổn định tại tất cả các điểm giao dịch.
* Các API do bên thứ 3 cung cấp (Cổng thanh toán, Ngân hàng) phản hồi đúng tài liệu đặc tả của họ và luôn sẵn sàng.

## 13. Future Enhancements
Để hoàn thiện vòng sinh thái công nghệ của chuỗi khách sạn trong giai đoạn sau, hệ thống đề xuất các lộ trình nâng cấp (Phase 2):
* **Hỗ trợ Dynamic Pricing:** Áp dụng Machine Learning để phân tích xu hướng thị trường và tự động đề xuất giá phòng theo giờ nhằm tối đa hóa biên lợi nhuận.
* **Tích hợp Channel Manager:** Đồng bộ hai chiều trạng thái phòng tự động với các đại lý du lịch trực tuyến (OTA như Agoda, Booking.com, Traveloka).
* **Ứng dụng Mobile Guest App:** Cung cấp ứng dụng cho phép khách hàng tự Check-in trực tuyến, dùng điện thoại làm chìa khóa mở cửa phòng (Digital Key) và gọi dịch vụ buồng phòng thông qua App.
* **Kết nối IoT Core:** Tích hợp với hệ thống điện tử của phòng để tự động tắt điều hòa, đèn chiếu sáng khi khách ra khỏi phòng nhằm tiết kiệm năng lượng.
