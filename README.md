# TicketRush - Nền tảng tạo sự kiện và đặt vé online

## Các thành viên và đóng góp
23021740 - Triều: Backend <br>
Tân: Admin <br>
Nhân: Customer

## Giới thiệu chung


## Tính năng chính


## Công nghệ sử dụng


## Hướng dẫn chạy
### 1. Chạy backend:
+ Tải postgres -> Mở pgAdmin4, mở cột trái đến khi hiển thị connected server. Nếu là lần đầu mở lên, tạo dtb 'ems' chạy schema.sql và sửa application.properties theo username, password như khi bạn cài postgres (không được gõ thừa blank đằng sau chuỗi kí tự). 
+ Nếu muốn gửi OTP qua Resend: copy `TicketRush-backend/.env.example` thành `TicketRush-backend/.env`, đặt `RESEND_API_KEY` bằng API key của Resend và chỉnh `MAIL_FROM`. Khi chưa có `RESEND_API_KEY`, backend sẽ log OTP trong terminal để dev local.
+ Chạy terminal:
cd TicketRush-backend 
.\mvnw.cmd spring-boot:run

### 2. Chạy frontend:
Admin: cd TicketRush-admin => npm run dev => Mở http://localhost:5174/ <br>
Customer: cd TicketRush-frontend => npm install => npm run dev => Mở http://localhost:5173/ <br>
(Bạn không nên mở 2 link trên trong cùng 1 tài khoản chrome, và nên đăng xuất sau khi sử dụng) <br>

# Ảnh giao diện và ghi chú khác
Để chạy **backend TicketRush** trên Ubuntu, làm đúng thứ tự này.

## 1) Bật PostgreSQL trước

```bash
sudo systemctl start postgresql
sudo systemctl status postgresql
```

Thoát màn hình status bằng phím:

```text
q
```

Kiểm tra database dự án còn vào được không:

```bash
psql -h localhost -p 5432 -U cvntrieu -d ems
```

Nếu vào được `ems=>`, gõ:

```sql
\q
```

## 2) Kiểm tra Java 21

Project backend của bạn trước đó compile theo Java 21, nên kiểm tra:

```bash
java -version
javac -version
echo $JAVA_HOME
```

Kết quả nên là Java 21. Nếu `JAVA_HOME` chưa đúng, set lại:

```bash
export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH
```

## 3) Kiểm tra file cấu hình database

Mở file:

```bash
code ~/code/TicketRush/TicketRush-backend/src/main/resources/application.properties
```

Đảm bảo các dòng database đang đúng:

```properties
spring.datasource.url=jdbc:postgresql://localhost:5432/ems
spring.datasource.username=cvntrieu
spring.datasource.password=MAT_KHAU_CUA_BAN
```

Không cần đổi base URL trong file này. API contract của dự án quy định backend dev chạy dưới base URL:

```text
http://localhost:8080/api/v1
```

và các request cần đăng nhập dùng JWT Bearer Token. 

## 4) Chạy backend

Mở terminal mới, chạy:

```bash
cd ~/code/TicketRush/TicketRush-backend
chmod +x ./mvnw
./mvnw spring-boot:run
```

Trên Ubuntu/Linux dùng:

```bash
./mvnw spring-boot:run
```

Không dùng lệnh Windows:

```bat
.\mvnw.cmd spring-boot:run
```

Maven Wrapper chính thức dùng `./mvnw` trên Unix/Linux và `mvnw.cmd` trên Windows; nó giúp project tự dùng đúng Maven version cần thiết. ([Apache Maven][1]) Spring Boot Maven Plugin cũng hỗ trợ goal `spring-boot:run` để chạy ứng dụng từ command line. ([Home][2])

## 5) Nhận biết backend chạy thành công

Trong terminal backend, tìm các dòng kiểu:

```text
Tomcat started on port 8080
Started TicketRushBackendApplication
```

Khi thấy các dòng này, **đừng đóng terminal đó**. Backend đang chạy trong terminal này.

## 6) Test backend

Test public API:

```bash
curl -i http://localhost:8080/api/v1/events
```

Hoặc test bằng Postman:

```text
GET http://localhost:8080/api/v1/events
```

Không test bằng:

```text
http://localhost:8080/auth/me
```

vì đúng URL phải có prefix:

```text
http://localhost:8080/api/v1/auth/me
```

Trong log trước đó, backend báo lỗi vì request đi vào `/auth/me`, tức là thiếu `/api/v1`. 

## 7) Lệnh chạy nhanh cho lần sau

Sau khi mọi thứ đã setup xong, mỗi lần muốn chạy backend chỉ cần:

```bash
sudo systemctl start postgresql

export JAVA_HOME=/usr/lib/jvm/java-21-openjdk-amd64
export PATH=$JAVA_HOME/bin:$PATH

cd ~/code/TicketRush/TicketRush-backend
./mvnw spring-boot:run
```

Sau đó mở frontend/admin hoặc Postman test API ở:

```text
http://localhost:8080/api/v1
```

[1]: https://maven.apache.org/tools/wrapper/?utm_source=chatgpt.com "Apache Maven Wrapper"
[2]: https://docs.spring.io/spring-boot/maven-plugin/run.html?utm_source=chatgpt.com "Running your Application with Maven :: Spring Boot"

