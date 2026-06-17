Phần 1. Phân tích logic
1. CSRF là gì?

CSRF = Cross Site Request Forgery

Giả sử:

Website ngân hàng
↓
bank.com

Người dùng đã login:

JSESSIONID=abc123

Cookie được browser lưu lại.

Người dùng mở thêm:

evil.com

Trang độc hại này chứa:

<form action="https://bank.com/transfer" method="POST">
    <input type="hidden" name="amount" value="1000000">
</form>

<script>
document.forms[0].submit();
</script>

Browser sẽ tự gửi:

POST /transfer

Cookie:
JSESSIONID=abc123

Ngân hàng nhìn thấy:

Cookie hợp lệ
=> tưởng người dùng thật
=> chuyển tiền

=> Bị tấn công CSRF.

2. Spring chống CSRF như thế nào?

Spring tạo thêm:

CSRF Token

Ví dụ:

a8f4b5c6d7

Form phải gửi:

<input type="hidden"
name="_csrf"
value="a8f4b5c6d7">

Request:

POST /transfer

Cookie: JSESSIONID=abc123
_csrf=a8f4b5c6d7

Spring kiểm tra:

Session có token?
Request có token?
Có trùng nhau không?

Nếu sai:

403 Forbidden
3. Vì sao REST API ít bị CSRF?

Ví dụ Mobile App:

Authorization: Bearer eyJhbGc...

Request:

POST /api/orders

Authorization: Bearer xxxxxx

Không dùng:

Cookie
Session
JSESSIONID

Kẻ tấn công có thể ép browser gửi cookie.

Nhưng:

Không thể tự sinh Bearer Token hợp lệ

nên:

CSRF gần như không còn ý nghĩa

Đó là lý do đa số REST API:

.csrf(csrf -> csrf.disable())
4. Vì sao không được disable CSRF bừa bãi?

Giả sử website MVC:

amazon.com

vẫn dùng:

Session
Cookie
Form Login

Nếu:

.csrf(csrf -> csrf.disable())

thì:

Mọi POST
PUT
DELETE

đều không được bảo vệ.

Người dùng chỉ cần mở:

evil.com

là có thể:

Đổi mật khẩu
Chuyển tiền
Xóa dữ liệu
Mua hàng

=> Lỗ hổng bảo mật nghiêm trọng.

Kết luận
Web truyền thống
Cookie
Session
Form Login

 Nên bật CSRF.

REST API + JWT
Bearer Token
Stateless

 Thường disable CSRF.