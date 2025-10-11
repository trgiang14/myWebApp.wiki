## User Story 13: Restful API Request **GET**

### Mô tả:
 Người dùng hoặc hệ thống client gửi yêu cầu GET đến máy chủ để lấy dữ liệu hiện có (ví dụ: danh sách sách, người dùng, sản phẩm…). API GET không làm thay đổi dữ liệu trên máy chủ mà chỉ đọc và trả về dữ liệu ở định dạng JSON. Kết quả trả về phụ thuộc vào endpoint – có thể là một danh sách hoặc một đối tượng cụ thể.

### Code (Laravel / PHP)

**routes/api.php**

```php
use App\Http\Controllers\BookController;

Route::get('/books', [BookController::class, 'index']);
```

**app/Http/Controllers/BookController.php**

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Book;

class BookController extends Controller
{
    /**
     * Lấy danh sách tất cả sách
     */
    public function index(Request $request)
    {
        $books = Book::all();
        // trả về JSON
        return response()->json([
            'success' => true,
            'data' => $books
        ], 200);
    }
}
```

**app/Models/Book.php**

```php
namespace App\Models;

use Illuminate\Database\Eloquent\Model;

class Book extends Model
{
    protected $fillable = [
        'bookName', 'bookCode', 'bookAuthor'
    ];
}
```

### Demo

Sử dụng Postman hoặc Thunder Client:

* Request:

  * Method: `GET`
  * URL: `http://your-domain.com/api/books`
* Response mẫu (status 200):

  ```json
  {
    "success": true,
    "data": [
      {
        "id": 1,
        "bookName": "Lập trình Laravel",
        "bookCode": "LARA001",
        "bookAuthor": "Nguyễn A",
        "created_at": "2025-10-01T10:00:00",
        "updated_at": "2025-10-01T10:00:00"
      },
      {
        "id": 2,
        "bookName": "PHP nâng cao",
        "bookCode": "PHP002",
        "bookAuthor": "Trần B",
        "created_at": "2025-10-02T11:00:00",
        "updated_at": "2025-10-02T11:00:00"
      }
    ]
  }
  ```

---

## User Story 14: Restful API Request **POST**

### Mô tả
: Người dùng hoặc hệ thống client gửi yêu cầu POST đến máy chủ để tạo mới dữ liệu (ví dụ: thêm sách mới, đăng ký tài khoản, thêm đơn hàng…). Yêu cầu này thường đi kèm body chứa dữ liệu đầu vào ở dạng JSON hoặc form-data. Sau khi xử lý và lưu trữ thành công, API trả về đối tượng vừa được tạo cùng mã trạng thái 201 (Created) hoặc thông báo lỗi nếu dữ liệu không hợp lệ.

### Code (Laravel / PHP)

**routes/api.php**

```php
use App\Http\Controllers\BookController;

Route::post('/books', [BookController::class, 'store']);
```

**app/Http/Controllers/BookController.php** (tiếp phần mới)

```php
namespace App\Http\Controllers;

use Illuminate\Http\Request;
use App\Models\Book;
use Illuminate\Support\Facades\Validator;

class BookController extends Controller
{
    // ... phần index đã có ở User Story 13

    /**
     * Tạo sách mới
     */
    public function store(Request $request)
    {
        // validate dữ liệu
        $validator = Validator::make($request->all(), [
            'bookName' => 'required|string|max:255',
            'bookCode' => 'required|string|max:50|unique:books,bookCode',
            'bookAuthor' => 'required|string|max:255'
        ]);

        if ($validator->fails()) {
            return response()->json([
                'success' => false,
                'errors' => $validator->errors()
            ], 400);
        }

        // tạo bản ghi
        $book = Book::create([
            'bookName' => $request->bookName,
            'bookCode' => $request->bookCode,
            'bookAuthor' => $request->bookAuthor
        ]);

        // trả về thông tin đã tạo
        return response()->json([
            'success' => true,
            'data' => $book
        ], 201);
    }
}
```

### Demo

Sử dụng Postman hoặc Thunder Client:

* Request:

  * Method: `POST`
  * URL: `http://your-domain.com/api/books`
  * Header: `Content-Type: application/json`
  * Body (raw JSON):

    ```json
    {
      "bookName": "JavaScript cơ bản",
      "bookCode": "JS001",
      "bookAuthor": "Lê C"
    }
    ```

* Response mẫu (status 201):

  ```json
  {
    "success": true,
    "data": {
      "id": 3,
      "bookName": "JavaScript cơ bản",
      "bookCode": "JS001",
      "bookAuthor": "Lê C",
      "created_at": "2025-10-11T14:30:00",
      "updated_at": "2025-10-11T14:30:00"
    }
  }
  ```

* Nếu gửi thiếu trường `bookAuthor`, ví dụ:

  ```json
  {
    "bookName": "HTML cơ bản",
    "bookCode": "HTML001"
  }
  ```

  => Response status 400:

  ```json
  {
    "success": false,
    "errors": {
      "bookAuthor": [
        "The bookAuthor field is required."
      ]
    }
  }
  ```
