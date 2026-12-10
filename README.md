🛒 OGANI WEBSITE

Website thương mại điện tử bán thực phẩm và nông sản trực tuyến được phát triển nhằm hỗ trợ người dùng tìm kiếm, đặt hàng và quản lý đơn hàng một cách thuận tiện. OGANI là một dự án website bán hàng trực tuyến được xây dựng theo mô hình thương mại điện tử. Hệ thống cung cấp các chức năng cơ bản như:

- Quản lý sản phẩm
- Quản lý danh mục sản phẩm
- Tìm kiếm sản phẩm
- Quản lý giỏ hàng
- Đặt hàng trực tuyến
- Quản lý tài khoản người dùng
- Trang quản trị dành cho quản trị viên

Dự án được phát triển nhằm mục đích học tập, nghiên cứu và thực hành xây dựng hệ thống bán hàng bằng Spring Boot và Angular.

⚙️ Hướng dẫn cài đặt và chạy dự án
1. Cấu hình cơ sở dữ liệu
Mở file:
application.properties

Cập nhật các thông tin kết nối cơ sở dữ liệu:
spring.datasource.username=DB_USERNAME
spring.datasource.password=DB_PASSWORD
spring.datasource.url=jdbc:DB_TYPE://DB_HOST/DB_NAME
server.port=PORT

Trong đó:
Thuộc tính	Mô tả
DB_USERNAME	Tên đăng nhập cơ sở dữ liệu
DB_PASSWORD	Mật khẩu cơ sở dữ liệu
DB_TYPE	Loại cơ sở dữ liệu (MySQL, PostgreSQL,...)
DB_HOST	Địa chỉ máy chủ cơ sở dữ liệu
DB_NAME	Tên cơ sở dữ liệu
PORT	Cổng chạy ứng dụng

2. Khởi tạo cơ sở dữ liệu
Import file:
oganisql.sql
vào hệ quản trị cơ sở dữ liệu để tạo cấu trúc bảng và dữ liệu mẫu.

3. Chạy ứng dụng
Có thể chạy dự án theo một trong hai cách sau:

Cách 1: Chạy từ IDE
Mở project bằng IntelliJ IDEA hoặc Eclipse, sau đó chạy class:
DemoApplication

Cách 2: Chạy bằng Maven
Thực hiện lệnh:
mvn spring-boot:run

🔑 Tài khoản mặc định
Sau khi import dữ liệu mẫu, có thể đăng nhập bằng tài khoản quản trị sau:

Quản trị viên (Admin)
Email: admin@gmail.com
Mật khẩu: 123456

🛠 Công nghệ sử dụng

Dự án được xây dựng bằng các công nghệ sau:

Backend
- Java
- Spring Boot
- Spring Security
- Spring Data JPA
- Maven

Frontend
- Angular
- PrimeNG
- HTML/CSS
- TypeScript

Database
- MySQL
