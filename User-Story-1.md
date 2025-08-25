# PHP Programing
## 1.1 Giới thiệu PHP
### PHP là gì?

PHP (viết tắt của "PHP: Hypertext Preprocessor") là một ngôn ngữ lập trình kịch bản mã nguồn mở, chạy ở phía máy chủ (server-side), được thiết kế chủ yếu để phát triển các ứng dụng web động.

### Lịch sử phát triển
* 1994: PHP được phát triển bởi Rasmus Lerdorf.
* 1995: Phiên bản PHP đầu tiên được phát hành.
* 1997 - nay: Trải qua nhiều phiên bản cải tiến (PHP 3, PHP 4, PHP 5, PHP 7, PHP 8).
PHP hiện là một trong những ngôn ngữ lập trình web phổ biến nhất, hỗ trợ hàng triệu website trên toàn cầu.

### Ưu điểm của PHP

* Mã nguồn mở và miễn phí.
* Dễ học, cú pháp gần gũi với C/JavaScript.
* Tích hợp tốt với HTML.
* Hỗ trợ nhiều hệ quản trị cơ sở dữ liệu (MySQL, PostgreSQL, SQLite,...).
* Có cộng đồng hỗ trợ rộng lớn.
* Nhiều framework mạnh mẽ như Laravel, Symfony, CodeIgniter.

## 1.2 Cú pháp PHP
### Cấu trúc cơ bản
Mã PHP được viết bên trong thẻ <?php ... ?>:
<?php
echo "Hello, world!";
?>
### Biến
Khai báo biến với ký hiệu $:
$name = "John";
$age = 25;

### Kiểu dữ liệu cơ bản
String: Chuỗi
Integer: Số nguyên
Float: Số thực
Boolean: true / false
Array: Mảng
Object: Đối tượng
NULL: Giá trị rỗng
Toán tử
Số học: +, -, *, /, %
So sánh: ==, !=, >, <, >=, <=, ===
Logic: &&, ||, !

## 1.3 Cấu trúc điều khiển
### Câu lệnh điều kiện

if ($age >= 18) {
    echo "You are an adult.";
} else {
    echo "You are underage.";
}

### Switch-case
`$day = "Monday";
switch ($day) {

    case "Monday":

        echo "Start of the week";

        break;

    case "Friday":

        echo "Almost weekend!";

        break;

    default:

        echo "Another day";

}`

### Vòng lặp
For loop
for ($i = 0; $i < 5; $i++) {
    echo $i;
}

While loop
$i = 0;
while ($i < 5) {
    echo $i;
    $i++;
}

Do-while loop
$i = 0;
do {
    echo $i;
    $i++;
} while ($i < 5);

Foreach loop (cho mảng)
$fruits = ["apple", "banana", "orange"];
foreach ($fruits as $fruit) {
    echo $fruit;
}

## 1.4 Hàm
### Định nghĩa hàm
function greet($name) {
    return "Hello, " . $name;
}

### Gọi hàm
echo greet("Alice"); // Output: Hello, Alice

### Biến toàn cục và cục bộ
$name = "PHP";

function showName() {
    global $name;
    echo $name;
}

### Hàm tích hợp sẵn (built-in)
strlen(): Độ dài chuỗi
strtolower(), strtoupper(): Chuyển đổi chữ thường / hoa
array_push(), array_pop(): Làm việc với mảng
date(): Hiển thị thời gian
isset(), empty(): Kiểm tra biến

## 1.5 Vai trò của PHP trong phát triển ứng dụng web
### PHP trong kiến trúc web
PHP là phần "xử lý logic" trong mô hình phát triển web:
Frontend (client-side): HTML, CSS, JavaScript
Backend (server-side): PHP xử lý dữ liệu, truy vấn database, gửi phản hồi lại trình duyệt

### Kết nối với cơ sở dữ liệu
PHP thường được sử dụng để giao tiếp với CSDL như MySQL:

$conn = mysqli_connect("localhost", "root", "", "my_database");

if (!$conn) {

    die("Connection failed: " . mysqli_connect_error());
}


### Tạo website động
Hiển thị nội dung theo người dùng (ví dụ: trang cá nhân).

Xử lý biểu mẫu liên hệ, đăng nhập, giỏ hàng...

Điều khiển nội dung động (dynamic content) từ cơ sở dữ liệu về View hoặc từ View về Model(cơ sở dữ liệu)

Xử lý các nghiệp vụ phát triển phần mềm:

> Ví dụ:

>    Xác thực, định danh về phân quyền người dùng (login, register).

>    CRUD

>    Phân tích xử lý nghiệp vụ doanh nghiệp (business logic)

Gửi/nhận dữ liệu thông qua API.

PHP và MVC Frameworks

PHP hỗ trợ các mô hình tổ chức mã hiện đại như MVC (Model-View-Controller).

### Một số framework nổi bật:

Laravel – mạnh mẽ, dễ mở rộng.

CodeIgniter – nhẹ, dễ học.

Symfony – linh hoạt và chuyên nghiệp.