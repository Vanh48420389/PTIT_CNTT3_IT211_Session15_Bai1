### 1. Nguyên nhân gốc rễ
Trong cấu hình hiện tại của dự án **SmartRetail Hub**, hệ thống đang sử dụng đoạn mã:
```java
.authorizeHttpRequests(authorize -> authorize
    .requestMatchers("/").permitAll()
    .anyRequest().authenticated()
)
Tài khoản mang vai trò USER (không phải ADMIN) vẫn có thể truy cập trái phép vào đường dẫn quản trị /admin/orders sau khi đăng nhập vì hai lý do cốt lõi sau:

Sự nhầm lẫn giữa Xác thực (Authentication) và Phân quyền (Authorization): * Hàm .authenticated() chỉ thực hiện nhiệm vụ xác thực danh tính. Nghĩa là hệ thống chỉ kiểm tra xem người dùng đã đăng nhập thành công hay chưa.

Nó hoàn toàn không kiểm tra hoặc phân biệt xem người dùng đó đang nắm giữ quyền hạn (Authority) hoặc vai trò (Role) cụ thể nào trong hệ thống.

Cơ chế bắt request bao quát của .anyRequest():

Khi tài khoản user gửi yêu cầu truy cập tới đường dẫn /admin/orders, Spring Security sẽ đối chiếu thứ tự các quy tắc từ trên xuống dưới.

Đường dẫn này không khớp với trang chủ / (được .permitAll()), do đó nó tự động bị đẩy xuống điều kiện cuối cùng là .anyRequest().authenticated().

Vì tài khoản user đã đăng nhập thành công trước đó, điều kiện .authenticated() trả về true. Hệ thống lập tức cho phép truy cập mà không hề có rào cản nào kiểm tra vai trò ADMIN.