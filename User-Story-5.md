---

## User Story: Route

### Khái niệm:

Route(tuyến đường) là cơ chế xác định đường đi của một request từ trình duyệt đến phần xử lý trong ứng dụng. Khu người dùng gõ một URL(ví dụ: http://example.com/home), Laravel sẽ dựa vào Route để quyết định nên trả về nội dung gì.

Chức năng chính:

* Mapping (ánh xạ) giữa URL và logic xử lý (Closure, Controller, View).
* Giúp tổ chức code gọn gàng, dễ bảo trì.
* Hỗ trợ nhiều phương thức HTTP: GET, POST, PUT, DELETE,…

---
## Code bài tập giữa kỳ
Route trong ứng dụng Web
* Thiết lập đường dẫn để bộ điều khiển (Controller) đưa dữ liệu (Model) ra bộ hiển thị (View)
* Thiết lập đường dẫn để yêu cầu từ bộ hiển thị View (với tương tác người dùng) để thực hiện các yêu cầu gửi tới bộ điều khiển, nhận và gửi các dữ liệu và hoặc thực hiện các logic của doanh nghiệp.



```php
// routes/web.php

use Illuminate\Support\Facades\Route;

// Route trả về một view
Route::get('/', function () {
    return view('welcome');
});

// Route trả về chuỗi đơn giản
Route::get('/hello', function () {
    return 'Hello, Laravel Route!';
});

// Route với tham số động
Route::get('/user/{id}', function ($id) {
    return "User ID is: " . $id;
});

// Route gọi controller
Route::get('/posts', [App\Http\Controllers\PostController::class, 'index'])->name('posts.index');

// Route POST xử lý form submit
Route::post('/posts', [App\Http\Controllers\PostController::class, 'store'])->name('posts.store');
```

---

## Nhận xét

* Route rất quan trọng trong việc xây dựng ứng dụng Laravel vì nó định nghĩa luồng đi của các request.
* Laravel hỗ trợ nhiều loại route: GET, POST, PUT, DELETE, PATCH,... phù hợp cho các thao tác CRUD.
* Việc sử dụng tên route (`->name()`) giúp dễ dàng gọi route trong view hoặc redirect.
* Route có thể nhận tham số để xử lý các URL động rất tiện lợi.
* Controller giúp tách biệt logic xử lý và định tuyến, làm code dễ quản lý hơn.

---

## Ảnh chụp màn hình minh họa

---
