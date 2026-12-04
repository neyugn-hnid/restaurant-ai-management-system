# Restaurant AI Management System

Hệ thống quản lý nhà hàng gồm website cho khách và giao diện vận hành nội bộ. Backend cung cấp REST API bằng ASP.NET Core, lưu dữ liệu bằng SQLite, hỗ trợ cập nhật trực tiếp qua SignalR và gợi ý món/bàn bằng AI.

## Chức năng

- Xem thực đơn, đăng ký/đăng nhập và đặt món trực tuyến.
- Đặt bàn theo sơ đồ nhà hàng và quản lý yêu cầu đặt chỗ.
- Quản lý bàn, món ăn, danh mục, đơn hàng, khách hàng và tài khoản nhân viên.
- Dashboard và báo cáo doanh thu, món bán chạy, trạng thái đơn.
- Cập nhật bàn, đặt chỗ và đơn hàng theo thời gian thực qua SignalR.
- Gợi ý món ăn và bàn phù hợp bằng DeepSeek; tự chuyển sang gợi ý theo dữ liệu có sẵn khi chưa cấu hình API key hoặc dịch vụ AI gặp lỗi.

## Công nghệ

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** .NET 8, ASP.NET Core Web API, Entity Framework Core
- **Cơ sở dữ liệu:** SQLite
- **Realtime:** SignalR
- **AI tùy chọn:** DeepSeek API

## Yêu cầu

- .NET 8 SDK
- Python 3 hoặc tiện ích Live Server để phục vụ frontend tĩnh
- API key DeepSeek nếu muốn dùng gợi ý bằng mô hình ngôn ngữ (không bắt buộc)

## Chạy trên máy cá nhân

### 1. Khởi động backend

Mở terminal tại thư mục dự án:

```bash
cd server/server
dotnet restore
dotnet run --launch-profile http
```

Backend chạy tại `http://localhost:7071`; Swagger ở `http://localhost:7071/swagger`.

Khi khởi động lần đầu, ứng dụng tự tạo `restaurant.db` trong thư mục chạy backend và thêm dữ liệu mẫu. Nếu đã có tài khoản trong cơ sở dữ liệu, ứng dụng sẽ không thêm lại các tài khoản mẫu.

### 2. Khởi động frontend

Mở terminal khác:

```bash
cd frontend
python3 -m http.server 5500 --bind 127.0.0.1
```

Mở `http://127.0.0.1:5500`. Frontend nhận diện địa chỉ localhost và gọi API tại `http://localhost:7071/api`.

Nếu API chạy ở địa chỉ khác, cập nhật `API_BASE_URL` trong `frontend/js/config.js` hoặc đặt giá trị `api_base_url` trong `localStorage` của trình duyệt. SignalR hub dùng đường dẫn `/hubs/realtime` trên cùng máy chủ API.

## Tài khoản mẫu

Khi cơ sở dữ liệu chưa có tài khoản, bộ khởi tạo tạo các tài khoản phát triển sau:

| Vai trò | Tên đăng nhập | Mật khẩu |
| --- | --- | --- |
| Admin | `admin` | `admin123` |
| Manager | `manager` | `manager123` |
| Staff | `staff01` | `staff123` |

Các tài khoản này chỉ dành cho môi trường phát triển. Đổi mật khẩu và khóa JWT trước khi triển khai môi trường có dữ liệu thật.

## Cấu hình AI

Không cần API key để chạy ứng dụng; khi chưa có key, API gợi ý dùng thuật toán heuristic. Để bật DeepSeek, đặt biến môi trường trước khi chạy backend:

```bash
export DEEPSEEK_API_KEY="YOUR_DEEPSEEK_API_KEY"
```

Có thể thay đổi URL và model trong cấu hình `DeepSeek` ở `server/server/appsettings.json` hoặc cấu hình môi trường của nơi triển khai. Không lưu API key thật vào Git.

## Các trang frontend

- `index.html`: trang giới thiệu nhà hàng
- `customer-menu.html`: thực đơn dành cho khách
- `restaurant-map.html`: sơ đồ và đặt bàn
- `customer-order.html`: đặt món
- `dashboard.html`: trang tổng quan vận hành
- `orders.html`, `tables.html`, `table-management.html`: quản lý đơn và bàn
- `menu.html`, `categories.html`: quản lý món ăn và danh mục
- `customers.html`, `accounts.html`: quản lý khách hàng và tài khoản
- `analytics.html`, `settings.html`: thống kê và cài đặt

## Cấu trúc thư mục

```text
frontend/                  Các trang HTML, CSS và JavaScript
  db/                      Script dữ liệu SQL đi kèm
server/server/             ASP.NET Core Web API
  Controllers/             REST API
  Data/                    DbContext và khởi tạo dữ liệu mẫu
  Hubs/                    SignalR hub
  Services/                AI và cập nhật trạng thái realtime
  Modal/                   Các entity và enum
  Dockerfile               Cấu hình build backend bằng Docker
server/server.sln          Solution .NET
```

