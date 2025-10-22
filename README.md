# 🗓️ Hệ Thống Báo Cáo Tuần Nội Bộ

## 📖 Giới thiệu

**Hệ thống Báo Cáo Tuần** được xây dựng bằng **ASP.NET MVC (Razor View)**, phục vụ cho việc **lập kế hoạch và báo cáo công việc hàng tuần** trong nội bộ công ty.  
Ứng dụng được thiết kế để nhân viên có thể báo cáo cho cấp trên, cấp trên tổng hợp, duyệt và xuất báo cáo, với luồng xử lý rõ ràng, thân thiện trên cả **desktop** và **mobile**.

---

## ⚙️ Công nghệ sử dụng

- **Ngôn ngữ:** C# (.NET 6 / .NET 7)
- **Framework:** ASP.NET Core MVC (Razor View)
- **Cơ sở dữ liệu:** SQL Server (EF Core)
- **Front-end:** Bootstrap 5, Razor Helper, Layout Responsive
- **Kiến trúc:** MVC (Model - View - Controller)
- **Version Control:** Git + GitHub

---

## 🧩 Chức năng chính

### 👨‍💼 1. Dành cho nhân viên
- Lập kế hoạch và báo cáo tuần cho cấp trên (Trưởng phòng, Giám đốc).
- Chọn **tuần báo cáo** (ví dụ: `Y25W02` → 06/01/2025 - 12/01/2025).
- Tự động hiển thị **từ ngày - đến ngày** theo tuần được chọn.
- Thêm, xóa, chỉnh sửa **nhiều dòng nhiệm vụ** trong một báo cáo.
- Giao diện tối ưu cho cả **mobile** và **desktop**:
  - Mobile: form gọn, dễ nhập liệu.
  - Desktop: hiển thị dạng bảng, thuận tiện xem và chỉnh sửa.

### 🏢 2. Dành cho quản lý (Trưởng phòng / Giám đốc)
- Xem toàn bộ báo cáo trong phòng ban hoặc toàn công ty.
- Duyệt, ghi chú, hoặc trả về báo cáo.
- Xuất báo cáo ra **PDF / Excel**.
- Theo dõi trạng thái báo cáo: đã gửi, đã duyệt, chưa duyệt.

### 🧑‍💻 3. Dành cho Admin
- Quản lý tài khoản và phân quyền người dùng.
- Cấu hình danh sách phòng ban và mối quan hệ báo cáo.
- Quản lý toàn bộ lịch sử báo cáo tuần.


## lệnh
Publish cmd or console vscode: dotnet publish -c Release -o ./publish

Cloudflared: C:\Users\IT2.cloudflared>cloudflared tunnel run QuanLy

Publish: cd "C:\tdat\CODE\báo cáo tuần\chốt 3\QuanLy\publish"

dotnet QuanLy.dll
---

## 📁 Cấu trúc dự án

```bash
├── Controllers/
│   ├── BaoCaoTuanController.cs       # Xử lý tạo, chỉnh sửa, xem báo cáo tuần
│   ├── TaiKhoanController.cs         # Quản lý người dùng và phân quyền
│
├── Models/
│   ├── BaoCaoTuan.cs                 # Model chính của báo cáo tuần
│   ├── NoiDungBaoCao.cs              # Chi tiết từng dòng công việc
│   ├── BaoCaoTuanViewModel.cs        # ViewModel dùng cho tạo & chỉnh sửa
│
├── Views/
│   ├── BaoCaoTuan/
│   │   ├── Tao.cshtml                # Giao diện tạo báo cáo (desktop + mobile)
│   │   ├── Edit.cshtml               # Giao diện chỉnh sửa báo cáo
│   │   ├── Xem.cshtml                # Xem lại báo cáo đã gửi
│
├── wwwroot/
│   ├── css/                          # CSS tuỳ chỉnh
│   ├── js/                           # Script bổ trợ (nếu có)
│
└── README.md

🧠 Luồng xử lý
Nhân viên → Trưởng phòng → Giám đốc → Admin


Nhân viên lập và gửi báo cáo tuần.

Trưởng phòng duyệt, tổng hợp và gửi tiếp cho Giám đốc.

Giám đốc duyệt, phản hồi hoặc yêu cầu chỉnh sửa.

Admin theo dõi, kiểm soát toàn bộ hệ thống.

📱 Giao diện

Desktop: hiển thị dạng bảng, có thêm/xóa dòng động.

Mobile: hiển thị dạng thẻ (card), thân thiện với cảm ứng.

Các trường như “Mã phòng ban”, “Người nhận”, “Tuần báo cáo” sẽ bị khóa (readonly) khi chỉnh sửa để đảm bảo dữ liệu chính xác.

🚀 Cách khởi chạy
1️⃣ Cấu hình kết nối database

Mở file appsettings.json và cập nhật:

"ConnectionStrings": {
  "DefaultConnection": "Server=.;Database=BaoCaoTuanDB;Trusted_Connection=True;"
}

2️⃣ Chạy migration để tạo database
dotnet ef database update

3️⃣ Chạy ứng dụng
dotnet run


Truy cập tại:

http://localhost:5000

💡 Ghi chú kỹ thuật

Tuần báo cáo (Y25Wxx) tự động xác định ngày bắt đầu và kết thúc.

Tất cả thao tác thêm/xóa dòng đều server-side, không dùng JavaScript.

Dữ liệu nhập trước không bị mất khi thêm dòng mới.

Hệ thống tự kiểm tra trùng tuần và hiển thị cảnh báo nếu đã tồn tại báo cáo cho tuần đó.

🧰 Dành cho developer
Yêu cầu

.NET SDK 6.0 hoặc cao hơn

SQL Server

Visual Studio 2022 / VS Code

Git

Cài đặt
git clone https://github.com/<ten-org>/<ten-repo>.git
cd <ten-repo>
dotnet restore
dotnet ef database update
dotnet run

Quy tắc commit
Loại	Mục đích
feat:	Thêm tính năng mới
fix:	Sửa lỗi
refactor:	Cải tiến code
docs:	Cập nhật tài liệu
chore:	Cấu hình, dọn dẹp

Ví dụ:

feat: thêm chức năng tự động tính ngày theo tuần
fix: giữ nguyên dữ liệu khi thêm dòng mới trong Edit

🔒 Bảo mật

Phân quyền theo vai trò: Nhân viên / Trưởng phòng / Giám đốc / Admin

Mỗi người chỉ thấy dữ liệu thuộc phạm vi quyền hạn.

Không chia sẻ dữ liệu ra ngoài hệ thống nội bộ.

👨‍💻 Tác giả

Phát triển: Bộ phận IT nội bộ
Hỗ trợ kỹ thuật: ChatGPT (GPT-5)
Ngôn ngữ: Tiếng Việt
Phiên bản: 2025
