# Prompt sinh mã nguồn API Spring Boot

Bạn là **Senior Backend Developer** có hơn 10 năm kinh nghiệm với **Java 17, Spring Boot, Spring Data JPA, RESTful API** và kiến trúc 3 lớp.

Hãy dựa trên tài liệu SRS của hệ thống **ABC Bank eKYC** để sinh mã nguồn cho chức năng:

**Đăng ký mở tài khoản cơ bản**

## Mô tả chức năng

API cho phép khách hàng đăng ký mở tài khoản ngân hàng trực tuyến.

### Request Input

* fullName
* phone
* email
* citizenId

### Response Output

* accountId
* accountNumber
* status

Trong đó status gồm:

* PENDING
* ACTIVE

Khi đăng ký thành công, tài khoản mới có trạng thái mặc định là **PENDING**.

## Yêu cầu kỹ thuật

Sử dụng:

* Java 17
* Spring Boot
* Spring Web
* Spring Data JPA
* Validation
* MySQL hoặc H2 Database
* Lombok nếu cần

## Yêu cầu sinh code

Hãy sinh đầy đủ mã nguồn theo mô hình MVC 3 lớp gồm:

1. Entity:

   * Account

2. Enum:

   * AccountStatus

3. DTO:

   * RegisterAccountRequest
   * RegisterAccountResponse

4. Repository:

   * AccountRepository

5. Service:

   * AccountService
   * AccountServiceImpl

6. Controller:

   * AccountController

7. Validation:

   * Custom annotation kiểm tra citizenId đúng 12 chữ số
   * CitizenIdValidator

8. Exception:

   * GlobalExceptionHandler
   * BusinessException nếu cần

## Yêu cầu validation

Áp dụng Data Validation:

* fullName: không được để trống
* phone: không được để trống
* email: không được để trống và đúng định dạng email
* citizenId: không được để trống
* citizenId: phải gồm đúng 12 chữ số
* email không được trùng
* citizenId không được trùng

## API Endpoint

POST /api/accounts/register

## Yêu cầu chất lượng code

* Có JavaDoc cho class và method.
* Có comment tiếng Việt ở các đoạn logic xử lý quan trọng.
* Code rõ ràng, dễ đọc, dễ mở rộng.
* Tuân thủ mô hình Controller - Service - Repository.
* Không viết toàn bộ logic trong Controller.
* Service chịu trách nhiệm xử lý nghiệp vụ.
* Repository chịu trách nhiệm thao tác database.

## Bonus

Sinh thêm sơ đồ Architecture Diagram bằng Mermaid mô tả luồng:

Client → Controller → Service → Repository → Database

## Định dạng kết quả

Trình bày mã nguồn theo từng file rõ ràng.

Thứ tự trả lời:

1. Cấu trúc thư mục project.
2. Code từng class.
3. File application.properties.
4. Mermaid Architecture Diagram.

Không bỏ sót class nào.
Không giải thích lan man ngoài nội dung yêu cầu.
