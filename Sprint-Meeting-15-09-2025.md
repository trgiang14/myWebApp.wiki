# User Story 7: Database Model
## Miêu tả:
Database model (Mô hình cơ sở dữ liệu) là một khung cấu trúc hoặc phong cách được sử dụng để tổ chức, lưu trữ và quản lý dữ liệu trong một hệ thống cơ sở dữ liệu. Nó định nghĩa cách dữ liệu được biểu diễn, cách các thực thể (đối tượng) khác nhau được liên kết với nhau, các quy tắc ràng buộc và cách truy cập dữ liệu.

### Các thành phần chính của một database model bao gồm:

1.  **Thực thể:** Đối tượng cần lưu trữ (ví dụ: Sách, Khách hàng).
2.  **Thuộc tính:** Đặc điểm mô tả thực thể (ví dụ: Tên sách, Địa chỉ).
3.  **Khóa:** Dùng để xác định duy nhất thực thể (Khóa chính) hoặc thiết lập liên kết giữa thực thể (Khóa ngoại).
4.  **Mối quan hệ:** Cách các thực thể liên kết với nhau (ví dụ: Khách hàng đặt hàng).
5.  **Quy tắc ràng buộc:** Các quy định đảm bảo dữ liệu chính xác và nhất quán (ví dụ: không được trùng lặp, kiểu dữ liệu).

## Code emxample:
use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    public $fillable =[
        'bookID',
        'bookName',
        'NXB',
    ];
}

## Nhận xét:

# User Story 8: Migration
Migration (di chuyển, chuyển đổi) là quá trình chuyển dữ liệu, hệ thống, hoặc nền tảng từ nơi này sang nơi khác — thường với mục tiêu nâng cấp, tối ưu, hoặc thay đổi công nghệ.
### Mục đích chính của migration:

1.  **Áp dụng thay đổi cấu trúc:** Tạo bảng mới, thêm/xóa/cập nhật cột, tạo/chỉnh sửa ràng buộc, index, v.v.
2.  **Cập nhật dữ liệu:** Chuyển đổi giá trị dữ liệu cũ sang định dạng mới, di chuyển dữ liệu giữa các bảng.
3.  **Đảm bảo tính nhất quán:** Đảm bảo rằng cơ sở dữ liệu của tất cả các môi trường (phát triển, kiểm thử, sản xuất) đều ở trạng thái mong muốn và đồng bộ với mã nguồn.
4.  **Quản lý thay đổi:** Theo dõi lịch sử các thay đổi đã được áp dụng cho cơ sở dữ liệu.


### Quá trình migration điển hình:

1.  Nhà phát triển tạo một file migration mới mô tả các thay đổi cần thực hiện (ví dụ: thêm một cột mới).
2.  File migration này được kiểm tra và commit vào hệ thống quản lý phiên bản (như Git).
3.  Khi ứng dụng được triển khai (deploy) lên một môi trường mới, công cụ migration sẽ kiểm tra xem file đó đã được áp dụng chưa.
4.  Nếu chưa, công cụ sẽ thực thi các lệnh trong file migration để thay đổi cơ sở dữ liệu.
5.  Công cụ ghi lại rằng migration đó đã được áp dụng (thường vào một bảng đặc biệt trong cơ sở dữ liệu).

## Code exapmle
`php artisan make:migration create_books_table`

```<?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    /**
     * Run the migrations.
     */
    public function up(): void
    {
        Schema::create('books', function (Blueprint $table) {
            $table->id();
            $table->timestamps();
            $table->string('bookID');
            $table->string('bookName');
            $table->string('NXB');
        });
    }

    /**
     * Reverse the migrations.
     */
    public function down(): void
    {
        Schema::dropIfExists('books');
    }
};
```
User Story 9: ORM
**ORM** là viết tắt của **Object-Relational Mapping** (Đối tượng-Quan hệ Mapping).

Đây là một kỹ thuật trong lập trình dùng để **thao tác với cơ sở dữ liệu quan hệ (RDBMS)** bằng cách sử dụng **đối tượng hướng đối tượng (OOP)**, thay vì viết trực tiếp các câu lệnh SQL.

**Mục tiêu chính của ORM:**

*   **Giảm thiểu hoặc loại bỏ việc viết SQL thủ công:** Thay vì viết các truy vấn INSERT, SELECT, UPDATE, DELETE bằng SQL, lập trình viên thao tác với các đối tượng và phương thức trong code của mình.
*   **Giúp liền mạch giữa code ứng dụng (OOP) và cơ sở dữ liệu (Relational):** ORM đóng vai trò cầu nối, chuyển đổi giữa thế giới đối tượng (objects, classes) và thế giới quan hệ (tables, rows, columns).
*   **Tăng năng suất phát triển:** Lập trình viên có thể tập trung vào logic ứng dụng thay vì phải lo lắng quá nhiều về chi tiết cú pháp SQL.
*   **Tăng tính nhất quán và bảo trì:** Thay đổi cấu trúc cơ sở dữ liệu (ví dụ: thêm cột) thường có thể thực hiện thông qua việc thay đổi cấu hình hoặc code ORM, giúp đồng bộ hóa giữa code và database.
*   **Dễ dàng di chuyển giữa các hệ quản trị cơ sở dữ liệu (DBMS):** ORM thường xử lý các khác biệt nhỏ giữa SQL của MySQL, PostgreSQL, SQLite, SQL Server,... giúp ứng dụng có thể dễ dàng chuyển đổi DBMS.

**Cách ORM hoạt động:**

1.  **Định nghĩa Mô hình (Model):** Lập trình viên tạo ra các lớp (classes) trong code, thường tương ứng 1-1 với các bảng (tables) trong cơ sở dữ liệu. Các thuộc tính (properties) của lớp tương ứng với các cột (columns) trong bảng. Một đối tượng (instance) của lớp tương ứng với một hàng (row) trong bảng.
2.  **Tạo ánh xạ (Mapping):** ORM tự động hoặc thông qua cấu hình, ánh xạ các lớp và thuộc tính trong code sang các bảng và cột trong cơ sở dữ liệu.
3.  **Thao tác đối tượng:** Lập trình viên tạo, đọc, cập nhật, xóa các đối tượng của lớp mô hình. ORM sẽ tự động dịch các thao tác này thành các câu lệnh SQL phù hợp và thực thi trên cơ sở dữ liệu.
    *   Tạo đối tượng mới -> INSERT SQL
    *   Lấy đối tượng dựa trên ID -> SELECT SQL
    *   Gán giá trị mới cho thuộc tính đối tượng -> UPDATE SQL (thường tự động khi lưu lại)
    *   Xóa đối tượng -> DELETE SQL

## Thực hiện:

### **Bước 1: `key:generate`**

*   **Mục đích:** Tạo một khóa bí mật (secret key) ngẫu nhiên cho ứng dụng Laravel. Khóa này được sử dụng để mã hóa cookie, tạo token xác thực, v.v. Việc thay đổi khóa này sẽ làm mọi cookie đã lưu trữ trở nên vô hiệu.
*   **Cách thực hiện:**
    Mở terminal/CMD, cd vào thư mục dự án Laravel của bạn, sau đó chạy lệnh:
    ```bash
    php artisan key:generate
    ```
*   **Kết quả:** Lệnh này sẽ tạo ra một chuỗi khóa ngẫu nhiên và tự động đặt vào biến môi trường `APP_KEY` trong file `.env`. Bạn sẽ thấy thông báo "Application key set successfully.".

### **Bước 2: `migrate`**

*   **Mục đích:** Áp dụng các file migration (đã được tạo trước đó) để tạo hoặc thay đổi cấu trúc bảng trong cơ sở dữ liệu. Đây là nơi bạn định nghĩa các bảng, cột, ràng buộc, v.v.
*   **Cách thực hiện:**
    Vẫn trong terminal/CMD của dự án, chạy lệnh:
    ```bash
    php artisan migrate
    ```

### **Bước 3: `db:seed`**

*   **Mục đích:** Chạy các fileSeeder để chèn dữ liệu mẫu (hoặc dữ liệu ban đầu) vào các bảng trong cơ sở dữ liệu. Seeder thường được dùng để tạo dữ liệu thử nghiệm hoặc các bản ghi cần thiết khi cài đặt ứng dụng.
*   **Cách thực hiện:**
        ```bash
        php artisan db:seed
        ```

**Tóm tắt lệnh:**

```bash
# 1. Tạo/Thiết lập khóa ứng dụng
php artisan key:generate

# 2. Áp dụng các file migration để tạo cấu trúc CSDL
php artisan migrate

# 3. Chạy các file Seeder để thêm dữ liệu mẫu
php artisan db:seed
# Hoặc chạy một Seeder cụ thể:
# php artisan db:seed --class=NameOfYourSeeder
```
## Review
### Read Controller Example
```
public function book(){
        //Read in CRUD
        $books = Book::All();

        return view('books', compact('books'));
    }
```

## View
```
<div>

    {{ $books }}
    <p>===========================================</p>

    @foreach($books as $book)
        <div class="row">
            {{$book->bookID}}
        </div>
        <div class="row">
            {{$book->bookName}}
        </div>
        <div class="row">
            {{$book->NXB}}
        </div>
    @endforeach
</div>
```
## Screenshot
