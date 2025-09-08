---

## User Story: Route


### Title:

Hiểu và sử dụng Route trong Laravel để định tuyến yêu cầu HTTP đến controller hoặc callback phù hợp

### Mô tả:

Là một lập trình viên sử dụng Laravel, tôi muốn hiểu cách Route hoạt động để có thể định tuyến các yêu cầu HTTP (GET, POST, PUT, DELETE) đến controller hoặc function phù hợp, nhằm xây dựng ứng dụng web hoạt động hiệu quả và có cấu trúc rõ ràng.

### Acceptance Criteria:

* Có thể tạo Route nhận yêu cầu HTTP và trả về kết quả phù hợp.
* Route có thể trả về view, dữ liệu hoặc gọi controller.
* Biết cách đặt tên Route để dễ dàng sử dụng trong code.
* Hiểu các phương thức HTTP khác nhau và sử dụng đúng ngữ cảnh.

---

## Route trong Laravel là gì?

* **Route** trong Laravel dùng để định tuyến URL (đường dẫn web) đến các logic xử lý (controller hoặc closure function).
* Laravel cung cấp một hệ thống định tuyến rất mạnh mẽ và linh hoạt để xử lý các request HTTP.
* Routes được khai báo trong file `routes/web.php` (cho web) hoặc `routes/api.php` (cho API).

---

## Code bài tập giữa kỳ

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
