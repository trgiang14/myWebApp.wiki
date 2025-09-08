
---

## User Story: Controller

### Acceptance Criteria:

* Có thể tạo Controller để xử lý yêu cầu từ client.
* Controller gọi Model để lấy dữ liệu và trả về View cho người dùng.
* Hiểu rõ vai trò của Controller trong luồng xử lý request.
* Biết cách viết các phương thức trong Controller xử lý các hành động (action).

---

## Controller là gì?

* Controller là thành phần trung gian trong kiến trúc MVC, chịu trách nhiệm nhận yêu cầu từ người dùng (request), xử lý logic nghiệp vụ, tương tác với Model lấy dữ liệu, rồi trả kết quả (thường là View) về client.
* Controller giúp tách biệt rõ ràng phần xử lý logic, tạo điều kiện cho việc bảo trì, mở rộng ứng dụng dễ dàng hơn.
* Trong các framework phổ biến như Laravel, ASP.NET, Spring, Controller được định nghĩa dưới dạng các lớp (class) có các phương thức xử lý các action.

---

## Code Controller trong Laravel 
Các bước sử dụng:
Các bước sử dụng Controller:

* Tạo Controller: Sử dụng lệnh Artisan.

php artisan make:controller PostController


* Controller là một Class.
* Phương thức hoạt động trong Controller để miêu tả, xử lý các vận hành và logic đưa ra.
* Xây dựng ứng dụng quản lý bài viết (posts), Controller xử lý các hành động như danh sách bài viết, tạo mới, lưu bài viết.

```php
// app/Http/Controllers/PostController.php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\Request;

class PostController extends Controller
{
    // Hiển thị danh sách bài viết
    public function index()
    {
        $posts = Post::all();  // Lấy tất cả bài viết từ Model
        return view('posts.index', compact('posts'));  // Trả về view với dữ liệu
    }

    // Hiển thị form tạo bài viết mới
    public function create()
    {
        return view('posts.create');
    }

    // Xử lý lưu bài viết mới
    public function store(Request $request)
    {
        $request->validate([
            'title' => 'required',
            'content' => 'required',
        ]);

        Post::create($request->all());  // Tạo bài viết mới trong DB

        return redirect()->route('posts.index')->with('success', 'Bài viết đã được tạo thành công.');
    }
}
```

---

## Nhận xét

* Controller giúp tách logic xử lý ra khỏi view, làm cho code sạch và dễ bảo trì.
* Controller liên kết giữa Model (dữ liệu) và View (giao diện).
* Việc validate dữ liệu cũng có thể thực hiện ở Controller giúp đảm bảo dữ liệu đầu vào.
* Các phương thức trong Controller tương ứng với các hành động (action) của người dùng.
* Laravel cho phép định tuyến request trực tiếp đến Controller, giúp tổ chức code rõ ràng.

---

## Ảnh minh họa


---
