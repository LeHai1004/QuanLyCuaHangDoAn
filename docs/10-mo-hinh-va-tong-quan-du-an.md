# Tổng quan dự án và tư liệu xây dựng mô hình

Tài liệu này mô tả hệ thống theo mã nguồn và tài liệu hiện có, đồng thời cung cấp các sơ đồ Mermaid làm khung để xây dựng mô hình trong báo cáo. Có thể sao chép các khối Mermaid vào trình soạn thảo hỗ trợ Mermaid hoặc dùng chúng làm bản nháp để vẽ lại bằng công cụ UML.

> **Phạm vi:** Đây là ứng dụng Windows WinForms, không phải website và không có API. Các sơ đồ mô tả thiết kế hiện tại; những mục trong tiến độ còn chờ chạy thử/review được ghi rõ, không xem là đã xác nhận vận hành đầy đủ.

## 1. Thông tin chung

| Thuộc tính | Mô tả |
|---|---|
| Tên đề tài | Quản lý cửa hàng đồ ăn |
| Bối cảnh | Đồ án môn Công nghệ XML, lớp 126CNX02 |
| Người dùng phần mềm | Admin, Thu ngân, nhân viên Bếp |
| Người liên quan nhưng không đăng nhập | Khách hàng |
| Nền tảng | Windows Forms (WinForms), C# |
| Runtime | .NET Framework 4.8 |
| Lưu trữ nghiệp vụ | SQL Server, cơ sở dữ liệu `QLCuaHangDoAn` |
| Công nghệ XML | XML để trao đổi/hiển thị dữ liệu, XSD để kiểm tra cấu trúc, XSLT để tạo HTML hóa đơn |
| Giao tiếp | Ứng dụng kết nối SQL Server trực tiếp bằng ADO.NET; không dùng web/API |
| Nhóm | Hải, Quốc, Duy |

Mục tiêu là hỗ trợ quản lý danh mục và món, bàn, gọi món, xử lý bếp, thanh toán, khách hàng thành viên, nguyên liệu, nhập hàng và thống kê. Các nghiệp vụ chính được lưu trong SQL Server; một số luồng đọc/ghi thêm các tệp XML trong thư mục `Data` cạnh chương trình.

## 2. Bối cảnh hệ thống

### Tác nhân và phạm vi tương tác

| Tác nhân | Tương tác với hệ thống |
|---|---|
| Admin | Quản lý nhân viên, danh mục, món, bàn, khách hàng, nguyên liệu, nhà cung cấp, công thức, phiếu nhập; xem báo cáo; nhập/xuất XML |
| Thu ngân | Xem/chọn bàn, tạo hóa đơn, thêm món, gửi món xuống bếp, tìm khách hàng, thanh toán, xem/in hóa đơn |
| Nhân viên Bếp | Xem các món cần chế biến và chuyển trạng thái `Chờ` → `Đang làm` → `Xong` |
| Khách hàng | Không thao tác trực tiếp trên phần mềm; thông tin khách được gắn với hóa đơn để áp dụng hạng và tích điểm |
| SQL Server | Lưu dữ liệu nghiệp vụ quan hệ và phục vụ truy vấn/cập nhật từ ứng dụng |
| XML/XSD/XSLT | XML làm dữ liệu trao đổi/tạo hóa đơn; XSD kiểm tra một số dữ liệu thực đơn; XSLT biến dữ liệu hóa đơn thành HTML để in |

### Sơ đồ ngữ cảnh

```mermaid
flowchart LR
    Admin[Admin]
    Cashier[Thu ngân]
    Kitchen[Nhân viên Bếp]
    Customer[Khách hàng<br/>không đăng nhập]
    App[Ứng dụng WinForms<br/>Quản lý cửa hàng đồ ăn]
    DB[(SQL Server<br/>QLCuaHangDoAn)]
    XML[XML trong thư mục Data]
    XSD[XSD]
    XSLT[XSLT]
    Browser[Trình duyệt / in hóa đơn]

    Admin -->|Quản trị, báo cáo, nhập/xuất XML| App
    Cashier -->|Bàn, gọi món, thanh toán| App
    Kitchen -->|Cập nhật trạng thái chế biến| App
    Customer -.->|Thông tin, số điện thoại, hạng thành viên| App
    App <-->|ADO.NET, SQL trực tiếp| DB
    App <-->|Đọc/ghi và đồng bộ| XML
    App -->|Kiểm tra XML thực đơn| XSD
    App -->|Dữ liệu hóa đơn XML| XSLT
    XSLT -->|HTML| Browser
```

## 3. Kiến trúc và thành phần

Ứng dụng được tổ chức theo hướng WinForms nhiều màn hình, với các lớp dùng chung hỗ trợ phiên đăng nhập, tài khoản, giao diện, XML và nghiệp vụ kho/khách hàng. Các form truy cập SQL Server trực tiếp hoặc thông qua lớp nghiệp vụ; hiện không có tầng Web/API riêng.

```mermaid
flowchart TB
    subgraph UI["Tầng giao diện - GUI"]
        Main["frmMain<br/>điều hướng và kiểm tra quyền"]
        Home["ucTrangChu<br/>thông tin nhanh"]
        Auth["frmDangNhap<br/>frmDoiMatKhau<br/>frmNhanVien"]
        Sales["frmBan<br/>frmOrder<br/>frmThanhToan<br/>frmHoaDon"]
        Kitchen["frmBep"]
        Admin["frmDanhMuc<br/>frmMonAn<br/>frmKhachHang<br/>frmThongKe"]
        Inventory["frmNguyenLieu<br/>frmNhaCungCap<br/>frmCongThuc<br/>frmPhieuNhap"]
        XmlUI["frmNhapXml"]
    end

    subgraph Logic["Lớp dùng chung / nghiệp vụ"]
        Account["TaiKhoan<br/>băm mật khẩu, đăng nhập, đổi mật khẩu"]
        Session["PhienDangNhap<br/>mã NV, tên NV, chức vụ"]
        Stock["Kho<br/>kiểm tra và trừ nguyên liệu"]
        Loyalty["KhachHang<br/>mức giảm và cộng điểm"]
        XmlHelper["FileXml<br/>SQL/XML, XSD, XSLT"]
        UIHelper["GiaoDien<br/>thành phần giao diện dùng chung"]
    end

    DB[(SQL Server<br/>12 bảng)]
    XML[(XML runtime<br/>Data/*.xml)]
    Schemas[XSD]
    Transform[XSLT]
    HTML[HTML hóa đơn]

    UI --> Logic
    UI -->|ADO.NET trực tiếp tại một số form| DB
    Account --> DB
    Stock --> DB
    Loyalty --> DB
    XmlHelper <--> DB
    XmlHelper <--> XML
    XmlHelper --> Schemas
    XmlHelper --> Transform
    Transform --> HTML
```

### Vai trò của các thành phần

| Thành phần | Trách nhiệm |
|---|---|
| `Program` | Khởi tạo WinForms; mở đăng nhập rồi mở màn hình chính; sau đăng xuất quay lại đăng nhập |
| `frmMain` | Hiển thị menu theo chức vụ, mở các form nghiệp vụ, kiểm tra quyền khi chọn chức năng |
| `ucTrangChu` | Màn hình tổng quan; hiển thị thông tin nhanh và tự làm mới định kỳ |
| `TaiKhoan` | Băm mật khẩu SHA-256 theo quy ước, xác thực tài khoản, đổi mật khẩu |
| `PhienDangNhap` | Lưu trạng thái nhân viên đang đăng nhập trong tiến trình hiện tại |
| `FileXml` | Đọc XML thành bảng dữ liệu; xuất dữ liệu SQL ra XML; đồng bộ XML vào SQL; kiểm tra XSD; chuyển XML thành HTML qua XSLT |
| `KhachHang` | Tra phần trăm giảm theo hạng, cộng điểm và cập nhật hạng |
| `Kho` | Kiểm tra nguyên liệu đủ cho số lượng món, trả danh sách cảnh báo, trừ kho khi thanh toán và cập nhật trạng thái bán |
| `GiaoDien` | Các thành phần giao diện dùng chung như tiêu đề, nút, định dạng bảng và tiền |
| SQL Server | Lưu dữ liệu chính về bán hàng, nhân viên, khách hàng và kho |
| XML/XSD/XSLT | Tạo luồng dữ liệu XML theo yêu cầu môn học, xác thực thực đơn và kết xuất hóa đơn |

### Tổ chức mã nguồn

```text
QuanLyCuaHangDoAn/
  Program.cs
  Class/
    FileXml.cs
    GiaoDien.cs
    KhoKhachHang.cs
    PhienDangNhap.cs
    TaiKhoan.cs
  GUI/
    frmDangNhap, frmMain, frmDoiMatKhau, frmNhanVien
    frmBan, frmOrder, frmThanhToan, frmHoaDon, frmBep
    frmDanhMuc, frmMonAn, frmKhachHang, frmThongKe
    frmNguyenLieu, frmNhaCungCap, frmCongThuc, frmPhieuNhap, frmNhapXml
  Database/
    QLCHang.sql
    Dulieumau.sql
  Data/
    DanhMuc.xsd
    MonAn.xsd
    *.xml sinh khi chạy
  Xslt/
    HoaDon.xslt
```

Các file `.xml` là dữ liệu runtime, không phải toàn bộ đều được lưu sẵn trong repository. Hiện có XSD viết tay cho `DanhMuc` và `MonAn`; XSLT hóa đơn nằm trong `Xslt/HoaDon.xslt`.

## 4. Người dùng, quyền và chức năng

### Ma trận chức năng theo vai trò

| Nhóm chức năng | Admin | Thu ngân | Bếp |
|---|:---:|:---:|:---:|
| Đổi mật khẩu, đăng xuất | Có | Có | Có |
| Quản lý nhân viên | Có | — | — |
| Danh mục, món ăn, bàn | Có | Bàn phục vụ/gọi món | — |
| Gọi món, hóa đơn, khách hàng | Có | Có | — |
| Màn hình bếp | Có thể mở | — | Có |
| Nguyên liệu, nhà cung cấp, công thức, phiếu nhập | Có | — | — |
| Thống kê, nhập/xuất XML | Có | — | — |

`frmMain` ẩn các mục không được phép và kiểm tra lại quyền trong mã xử lý sự kiện. Một số form nghiệp vụ cũng tự kiểm tra phiên đăng nhập/chức vụ khi tải hoặc thực hiện thao tác.

### Các màn hình

| Màn hình | Mục đích chính |
|---|---|
| `frmDangNhap` | Nhập tên đăng nhập và mật khẩu |
| `frmMain`, `ucTrangChu` | Điều hướng theo vai trò, hiển thị người dùng và tổng quan |
| `frmDoiMatKhau`, `frmNhanVien` | Đổi mật khẩu; quản lý tài khoản và nhân viên |
| `frmDanhMuc`, `frmMonAn` | CRUD danh mục và món |
| `frmBan` | Sơ đồ/trạng thái bàn; Admin có thao tác quản lý bàn |
| `frmOrder` | Chọn bàn, lọc thực đơn, chọn số lượng, lập hóa đơn, gửi bếp |
| `frmBep` | Theo dõi đơn đang phục vụ và chuyển trạng thái chế biến |
| `frmThanhToan` | Tìm khách bằng số điện thoại, tính giảm giá và hoàn tất thanh toán |
| `frmHoaDon` | Lọc lịch sử hóa đơn, xem chi tiết, in hóa đơn đã thanh toán |
| `frmKhachHang` | Quản lý thông tin, điểm và hạng khách hàng |
| `frmNguyenLieu` | Quản lý tồn kho và mức cảnh báo |
| `frmNhaCungCap` | Quản lý nhà cung cấp |
| `frmCongThuc` | Khai báo định lượng nguyên liệu của từng món |
| `frmPhieuNhap` | Lập phiếu nhập, tăng tồn kho, xem lịch sử nhập |
| `frmThongKe` | Doanh thu theo ngày và nhóm món bán chạy |
| `frmNhapXml` | Xuất thực đơn ra XML hoặc nhập XML, kiểm tra XSD |

## 5. Mô hình dữ liệu

### Quy ước

- Cơ sở dữ liệu: `QLCuaHangDoAn`, tạo bởi `Database/QLCHang.sql`.
- Script hiện định nghĩa **12 bảng**, khóa chính và khóa ngoại; `Database/Dulieumau.sql` nạp dữ liệu mẫu.
- Mã dữ liệu dùng tiền tố và ba chữ số: `DM`, `MA`, `BA`, `NV`, `KH`, `HD`, `NL`, `NCC`, `PN`.
- Tiền trong bảng là số nguyên theo đơn vị đồng, ngoại trừ số lượng nguyên liệu/công thức có phần thập phân.
- `ChiTietHoaDon` có khóa chính ghép `(MaHD, MaMon)`; `ChiTietPhieuNhap` có khóa chính ghép `(MaPN, MaNL)`; `CongThuc` có khóa chính ghép `(MaMon, MaNL)`.

### Danh mục thực thể

| Bảng | Khóa chính | Thuộc tính đáng chú ý | Vai trò |
|---|---|---|---|
| `DanhMuc` | `MaDM` | `TenDM` | Nhóm món ăn |
| `MonAn` | `MaMon` | `TenMon`, `MaDM`, `DonGia`, `DVT`, `TrangThai` | Món bán; thuộc một danh mục |
| `Ban` | `MaBan` | `TenBan`, `SoGhe`, `TrangThai` | Bàn phục vụ |
| `NhanVien` | `MaNV` | `TenNV`, `SDT`, `ChucVu`, `TenDN`, `MatKhau` | Nhân viên và thông tin xác thực |
| `KhachHang` | `MaKH` | `TenKH`, `SDT`, `DiemTichLuy`, `Hang` | Khách thành viên |
| `HoaDon` | `MaHD` | `MaBan`, `MaNV`, `MaKH` nullable, `NgayLap`, `TrangThai`, `PhanTramGiam`, `TongTien` | Phiên bán hàng của một bàn |
| `ChiTietHoaDon` | `(MaHD, MaMon)` | `SoLuong`, `DonGia`, `TrangThaiBep` | Các món trên hóa đơn; lưu giá bán tại thời điểm gọi |
| `NguyenLieu` | `MaNL` | `TenNL`, `DVT`, `TonKho`, `DinhMuc` | Tồn kho và ngưỡng cảnh báo |
| `CongThuc` | `(MaMon, MaNL)` | `SoLuong` | Lượng nguyên liệu cần cho một đơn vị món |
| `NhaCungCap` | `MaNCC` | `TenNCC`, `SDT`, `DiaChi` | Nhà cung cấp |
| `PhieuNhap` | `MaPN` | `MaNCC`, `MaNV`, `NgayNhap` | Phiếu nhập từ một nhà cung cấp |
| `ChiTietPhieuNhap` | `(MaPN, MaNL)` | `SoLuong`, `DonGia` | Nguyên liệu và đơn giá nhập trên phiếu |

### Sơ đồ ERD

```mermaid
erDiagram
    DANHMUC ||--o{ MONAN : "phân loại"
    BAN ||--o{ HOADON : "phát sinh"
    NHANVIEN ||--o{ HOADON : "lập"
    KHACHHANG o|--o{ HOADON : "được gắn với"
    HOADON ||--o{ CHITIETHOADON : "gồm"
    MONAN ||--o{ CHITIETHOADON : "được gọi"
    MONAN ||--o{ CONGTHUC : "định lượng"
    NGUYENLIEU ||--o{ CONGTHUC : "được sử dụng"
    NHACUNGCAP ||--o{ PHIEUNHAP : "cung cấp"
    NHANVIEN ||--o{ PHIEUNHAP : "lập"
    PHIEUNHAP ||--o{ CHITIETPHIEUNHAP : "gồm"
    NGUYENLIEU ||--o{ CHITIETPHIEUNHAP : "được nhập"

    DANHMUC {
        nvarchar MaDM PK
        nvarchar TenDM
    }
    MONAN {
        nvarchar MaMon PK
        nvarchar TenMon
        nvarchar MaDM FK
        decimal DonGia
        nvarchar DVT
        nvarchar TrangThai
    }
    BAN {
        nvarchar MaBan PK
        nvarchar TenBan
        int SoGhe
        nvarchar TrangThai
    }
    NHANVIEN {
        nvarchar MaNV PK
        nvarchar TenNV
        varchar SDT
        nvarchar ChucVu
        varchar TenDN UK
        varchar MatKhau
    }
    KHACHHANG {
        nvarchar MaKH PK
        nvarchar TenKH
        varchar SDT UK
        int DiemTichLuy
        nvarchar Hang
    }
    HOADON {
        nvarchar MaHD PK
        nvarchar MaBan FK
        nvarchar MaNV FK
        nvarchar MaKH FK
        datetime NgayLap
        nvarchar TrangThai
        decimal PhanTramGiam
        decimal TongTien
    }
    CHITIETHOADON {
        nvarchar MaHD PK, FK
        nvarchar MaMon PK, FK
        int SoLuong
        decimal DonGia
        nvarchar TrangThaiBep
    }
    NGUYENLIEU {
        nvarchar MaNL PK
        nvarchar TenNL
        nvarchar DVT
        decimal TonKho
        decimal DinhMuc
    }
    CONGTHUC {
        nvarchar MaMon PK, FK
        nvarchar MaNL PK, FK
        decimal SoLuong
    }
    NHACUNGCAP {
        nvarchar MaNCC PK
        nvarchar TenNCC
        varchar SDT
        nvarchar DiaChi
    }
    PHIEUNHAP {
        nvarchar MaPN PK
        nvarchar MaNCC FK
        nvarchar MaNV FK
        datetime NgayNhap
    }
    CHITIETPHIEUNHAP {
        nvarchar MaPN PK, FK
        nvarchar MaNL PK, FK
        decimal SoLuong
        decimal DonGia
    }
```

**Lưu ý khi vẽ lại ERD:** `HoaDon.MaKH` cho phép NULL nên hóa đơn có thể là khách lẻ. Một bàn có thể có nhiều hóa đơn qua thời gian; script không định nghĩa ràng buộc duy nhất cho hóa đơn đang phục vụ. Số lượng tồn đầu kỳ trong dữ liệu mẫu là giá trị khởi tạo, không được suy ra từ các phiếu nhập lịch sử.

## 6. Quy tắc nghiệp vụ cốt lõi

### Trạng thái chuẩn

| Đối tượng | Giá trị |
|---|---|
| Bàn | `Trống`, `Có khách` |
| Hóa đơn | `Đang phục vụ`, `Đã thanh toán` |
| Chi tiết hóa đơn / bếp | `Chờ`, `Đang làm`, `Xong` |
| Món ăn | `Còn bán`, `Hết` |
| Chức vụ nhân viên | `Admin`, `ThuNgan`, `Bep` |
| Hạng khách hàng | `Thường`, `Bạc`, `Vàng` |

### Bán hàng, giảm giá và tích điểm

1. Thu ngân chọn bàn và tạo hóa đơn gắn với bàn, nhân viên đăng nhập; bàn chuyển sang `Có khách`.
2. Thu ngân chọn món và số lượng. Món có trạng thái `Hết` hoặc không đủ nguyên liệu theo định lượng không được gọi.
3. Các chi tiết chưa gửi bếp mang trạng thái `Chờ`; bếp xử lý lần lượt `Chờ` → `Đang làm` → `Xong`.
4. Khi thanh toán, có thể tìm khách hàng bằng số điện thoại. Khách lẻ không có mã khách và không được giảm theo hạng.
5. Hạng được xác định từ điểm hiện có trước khi cộng điểm hóa đơn: `Thường` 0%, `Bạc` 5% từ 100 điểm, `Vàng` 10% từ 300 điểm.
6. Tổng tiền sau giảm được làm tròn đến đồng; hóa đơn lưu phần trăm giảm và tổng tiền đã thanh toán.
7. Mỗi 10.000 đồng chi tiêu được cộng 1 điểm (phần lẻ dưới 10.000 đồng không tạo điểm nguyên); sau cộng điểm hệ thống xét lại hạng.
8. Khi hoàn tất thanh toán, bàn được trả về `Trống` và nghiệp vụ kho trừ nguyên liệu theo công thức của các món.

### Kho và nhập hàng

- `CongThuc.SoLuong` là lượng nguyên liệu cần cho một đơn vị món; nhu cầu cho số món gọi được tính bằng định lượng nhân số lượng.
- `Kho.DuNguyenLieu(maMon, soLuong)` kiểm tra lượng nguyên liệu cần dùng so với tồn kho hiện tại.
- Tồn kho nhỏ hơn hoặc bằng định mức (`TonKho <= DinhMuc`) được đưa vào danh sách cảnh báo.
- Khi trừ kho, trạng thái món được xét lại dựa trên khả năng đáp ứng định lượng nguyên liệu.
- Lập phiếu nhập gồm nhà cung cấp, nhân viên lập và các dòng nguyên liệu/số lượng/đơn giá. Lưu phiếu làm tăng tồn kho; mã món liên quan có thể được xét mở bán lại nếu nguyên liệu đã đủ.

### Đăng nhập và mật khẩu

- Nhân viên đăng nhập bằng `TenDN` và mật khẩu.
- Mật khẩu lưu dưới dạng SHA-256 của chuỗi `TenDN:matKhauGoc`, mã hóa UTF-8, chuỗi hex thường 64 ký tự.
- Phiên làm việc giữ mã nhân viên, tên nhân viên và chức vụ trong `PhienDangNhap`.
- Tài khoản mẫu có trong script dữ liệu: `admin`, `thungan1`, `bep1`; mật khẩu gốc được quy ước là `123456`.

## 7. Luồng nghiệp vụ để dựng sơ đồ hoạt động

### Luồng gọi món đến thanh toán

```mermaid
flowchart TD
    Start([Bắt đầu]) --> Login[Nhân viên đăng nhập]
    Login --> Role{Vai trò Thu ngân/Admin?}
    Role -- Không --> Deny[Từ chối chức năng]
    Role -- Có --> SelectTable[Chọn bàn]
    SelectTable --> TableFree{Bàn trống?}
    TableFree -- Có --> CreateInvoice[Tạo hóa đơn và đánh dấu bàn Có khách]
    TableFree -- Không --> OpenInvoice[Mở hóa đơn đang phục vụ của bàn]
    CreateInvoice --> SelectFood
    OpenInvoice --> SelectFood[Chọn danh mục, món và số lượng]
    SelectFood --> StockCheck{Món còn bán và đủ nguyên liệu?}
    StockCheck -- Không --> ShowUnavailable[Thông báo món không khả dụng]
    ShowUnavailable --> SelectFood
    StockCheck -- Có --> AddDetail[Thêm/cập nhật dòng chi tiết]
    AddDetail --> SendKitchen[Gửi các món mới xuống bếp<br/>trạng thái Chờ]
    SendKitchen --> KitchenWork[Bếp cập nhật Đang làm rồi Xong]
    KitchenWork --> Pay{Thu ngân thanh toán?}
    Pay -- Chưa --> SelectFood
    Pay -- Có --> FindCustomer[Tìm khách theo số điện thoại<br/>hoặc chọn khách lẻ]
    FindCustomer --> Discount[Tính giảm theo hạng hiện có]
    Discount --> Complete[Chốt tổng tiền và trạng thái Đã thanh toán]
    Complete --> RestoreTable[Đưa bàn về Trống]
    RestoreTable --> AddPoints[Cộng điểm và xét hạng mới nếu có khách]
    AddPoints --> DeductStock[Trừ nguyên liệu theo công thức]
    DeductStock --> InvoicePrint{In hóa đơn?}
    InvoicePrint -- Có --> Print[XML hóa đơn → XSLT → HTML → trình duyệt]
    InvoicePrint -- Không --> End([Kết thúc])
    Print --> End
```

### Luồng bếp

```mermaid
stateDiagram-v2
    [*] --> Cho: Thu ngân gửi món
    Cho --> DangLam: Bếp nhận làm
    DangLam --> Xong: Bếp hoàn tất
    Xong --> [*]: Món được phục vụ / kết thúc hiển thị
```

Màn hình bếp tự làm mới theo chu kỳ 4 giây. Theo tiến độ dự án, cột `Xong` giữ các món hoàn tất gần đây trong một khoảng thời gian ngắn; cần xác nhận hành vi này khi chạy ứng dụng.

### Luồng nhập XML thực đơn

```mermaid
flowchart LR
    Source[File XML thực đơn] --> Validate[Đọc XML và kiểm tra XSD]
    Schema[XSD DanhMuc / MonAn] --> Validate
    Validate -->|Không hợp lệ| Error[Hiển thị lỗi, gồm vị trí dòng/cột nếu có]
    Validate -->|Hợp lệ| CheckRef[Kiểm tra mã danh mục tham chiếu]
    CheckRef -->|Không hợp lệ| Error
    CheckRef -->|Hợp lệ| Import[Đưa dữ liệu vào SQL Server]
    DB[(SQL Server)] --> Export[Truy vấn món và danh mục]
    Export --> XmlOut[XML thực đơn]
```

Khi đọc XML ngoài, cấu hình bộ đọc chặn DTD và tắt XML resolver. Chỉ XML `DanhMuc` và `MonAn` có XSD viết tay trong thư mục dự án hiện tại.

### Luồng tạo hóa đơn in

```mermaid
sequenceDiagram
    actor NV as Thu ngân/Admin
    participant Form as frmHoaDon
    participant DB as SQL Server
    participant FX as FileXml
    participant XSLT as HoaDon.xslt
    participant Browser as Trình duyệt

    NV->>Form: Chọn hóa đơn đã thanh toán và bấm In
    Form->>DB: Tải/cập nhật dữ liệu hóa đơn, bàn, nhân viên, khách, chi tiết, món
    DB-->>Form: Trả dữ liệu liên quan
    Form->>Form: Tạo XML hóa đơn có tên món, bàn, nhân viên, tổng tiền
    Form->>FX: XuatHtml(XML, HoaDon.xslt, maHD)
    FX->>XSLT: Biến đổi XML thành HTML
    XSLT-->>FX: Nội dung HTML
    FX-->>Form: Lưu HTML vào Data
    Form->>Form: Xóa XML tạm
    Form->>Browser: Mở HTML để xem/in
```

## 8. Dữ liệu XML và kết nối SQL

### Hai chiều dữ liệu

```mermaid
flowchart LR
    DB[(SQL Server)]
    Helper[FileXml]
    XML[Data/*.xml]
    UI[Form nghiệp vụ]
    XSD[XSD]
    XSLT[XSLT]

    DB -->|SELECT cố định trong mã| Helper
    Helper -->|TaoXml| XML
    XML -->|HienThi| Helper
    Helper -->|DataTable| UI
    UI -->|ghi nghiệp vụ| DB
    UI -->|nhập XML| Helper
    Helper -->|KiemTraXsd| XSD
    Helper -->|CapNhatDb: thêm/sửa/xóa theo khóa| DB
    UI -->|tạo XML dữ liệu in| XML
    XML --> XSLT
```

- SQL Server là nơi lưu dữ liệu nghiệp vụ; một số màn hình dùng XML làm bản đọc/tra cứu trung gian, một số nghiệp vụ cập nhật DB trực tiếp.
- `FileXml.TaoXml` xuất kết quả truy vấn cố định ra tệp XML và chỉ tạo XSD tự động nếu tệp XSD chưa tồn tại.
- `FileXml.CapNhatDb` đồng bộ một bảng XML vào SQL theo khóa chính: thêm dòng mới, sửa dòng khác biệt, xóa dòng không còn trong XML. Khi đồng bộ cần theo thứ tự bảng cha trước bảng con để không vi phạm khóa ngoại.
- `frmNhapXml` tập trung vào nhập/xuất thực đơn; quy trình nhập có kiểm tra XSD và tham chiếu danh mục.
- `frmHoaDon` tạo XML hóa đơn riêng phục vụ in, dùng XSLT sinh HTML. XML tạm được xóa sau khi biến đổi; HTML để mở bằng trình duyệt.
- Kết nối SQL Server cấu hình ở `App.config` và dùng Windows Authentication (`Integrated Security=True`).

## 9. Gợi ý các mô hình đưa vào báo cáo

Các sơ đồ sau thể hiện những góc nhìn bổ sung nhau; không cần đưa tất cả nếu báo cáo có giới hạn:

1. **Sơ đồ ngữ cảnh (Context diagram):** tác nhân, ứng dụng WinForms, SQL Server, XML/XSD/XSLT — dùng mục 2.
2. **Sơ đồ Use Case:** Admin, Thu ngân, Bếp; nhóm chức năng trong ma trận mục 4. Khách hàng là thực thể/tác nhân nghiệp vụ bên ngoài, không phải người dùng đăng nhập.
3. **ERD:** 12 bảng và quan hệ khóa ngoại — dùng mục 5. Nên giữ khóa ghép ở ba bảng `ChiTietHoaDon`, `CongThuc`, `ChiTietPhieuNhap`.
4. **Sơ đồ thành phần (Component):** UI, các lớp nghiệp vụ/dùng chung, SQL Server, XML/XSD/XSLT — dùng mục 3.
5. **Sơ đồ hoạt động (Activity):** luồng gọi món/thanh toán — dùng mục 7; có thể tách riêng nhánh kiểm tra kho và nhánh tích điểm.
6. **Sơ đồ trạng thái (State):** vòng đời trạng thái bếp; có thể bổ sung trạng thái bàn và hóa đơn từ bảng chuẩn ở mục 6.
7. **Sơ đồ tuần tự (Sequence):** luồng in hóa đơn hoặc luồng thanh toán; sequence in hóa đơn có sẵn ở mục 7.
8. **Sơ đồ triển khai (Deployment):** máy Windows chạy ứng dụng WinForms kết nối SQL Server; thư mục cục bộ chứa XML/XSD/XSLT và HTML hóa đơn. Không vẽ Web Server/API vì dự án không có các thành phần đó.

### Khung Use Case dạng Mermaid

```mermaid
flowchart LR
    Admin[Admin]
    Cashier[Thu ngân]
    Kitchen[Nhân viên Bếp]
    Customer[Khách hàng<br/>không đăng nhập]

    subgraph System["Quản lý cửa hàng đồ ăn"]
        UCAuth((Đăng nhập / đổi mật khẩu))
        UCManage((Quản lý danh mục và nhân viên))
        UCMenu((Quản lý món và bàn))
        UCStock((Quản lý nguyên liệu, công thức, nhập hàng))
        UCReport((Xem thống kê))
        UCXml((Nhập / xuất XML))
        UCOrder((Gọi món theo bàn))
        UCPay((Thanh toán và in hóa đơn))
        UCKitchen((Cập nhật trạng thái chế biến))
        UCLoyalty((Áp dụng hạng và tích điểm))
    end

    Admin --> UCAuth
    Admin --> UCManage
    Admin --> UCMenu
    Admin --> UCStock
    Admin --> UCReport
    Admin --> UCXml
    Admin --> UCOrder
    Admin --> UCPay
    Admin --> UCKitchen
    Cashier --> UCAuth
    Cashier --> UCOrder
    Cashier --> UCPay
    Cashier --> UCLoyalty
    Kitchen --> UCAuth
    Kitchen --> UCKitchen
    Customer -.-> UCLoyalty
```

## 10. Công nghệ, giao diện và quy ước quan trọng

- WinForms C# trên .NET Framework 4.8; project kiểu MSBuild cổ điển (`.csproj`).
- Dùng `System.Data.SqlClient`/ADO.NET và SQL Server; tham số hóa truy vấn nhận dữ liệu người dùng bằng `SqlParameter`.
- Giao diện tiếng Việt; quy ước tên mã không dấu; tiền hiển thị dạng `55.000 đ`.
- Admin dùng bảng quản lý; Thu ngân và Bếp dùng bố cục trực quan theo bàn, thẻ món và cột trạng thái.
- Giao diện dùng thành phần chung trong `Class/GiaoDien.cs`.
- Không có kiến trúc web, dịch vụ REST, API bên ngoài hoặc ứng dụng khách hàng.
- Script tạo CSDL `QLCHang.sql` có thao tác xóa và tạo lại database nếu chạy lại; chỉ chạy trong môi trường phát triển được phép vì dữ liệu cũ sẽ bị xóa.

## 11. Trạng thái dự án và giới hạn diễn giải

`docs/07-tien-do.md` ghi nhận nhiều module đã có mã nguồn, nhưng một số tác vụ vẫn ở trạng thái chờ review hoặc chờ chạy thử với SQL Server/tích hợp. Vì vậy:

- Nội dung mô tả kiến trúc và dữ liệu được đối chiếu với mã nguồn, script SQL và tài liệu trong repository.
- Các tính năng được liệt kê là phạm vi/chức năng dự kiến của ứng dụng; chưa đồng nghĩa mọi luồng đã được kiểm thử trên máy chạy thật.
- Trước khi đưa vào báo cáo cuối, nên chạy các luồng đăng nhập, gọi món, bếp, thanh toán, trừ kho, nhập hàng, thống kê và nhập XML trên môi trường SQL Server của nhóm.
- Các sơ đồ Mermaid là bản nháp mô hình, cần nhóm rà lại theo phiên bản code được demo và yêu cầu cụ thể của giảng viên.

## 12. Tài liệu và mã nguồn tham chiếu

- Yêu cầu và quy trình: `docs/01-yeu-cau.md`
- Thiết kế CSDL: `docs/03-thiet-ke-csdl.md`
- Thiết kế giao diện: `docs/04-thiet-ke-giao-dien.md`
- Quy ước code: `docs/05-quy-uoc-code.md`
- Tiến độ: `docs/07-tien-do.md`
- Quyết định: `docs/08-quyet-dinh.md`
- Tạo CSDL và khóa/quan hệ: `QuanLyCuaHangDoAn/Database/QLCHang.sql`
- Dữ liệu mẫu: `QuanLyCuaHangDoAn/Database/Dulieumau.sql`
- Điều hướng/quyền: `QuanLyCuaHangDoAn/GUI/frmMain.cs`
- Xử lý XML/XSD/XSLT: `QuanLyCuaHangDoAn/Class/FileXml.cs`
- Nghiệp vụ kho/khách: `QuanLyCuaHangDoAn/Class/KhoKhachHang.cs`
- Luồng gọi món: `QuanLyCuaHangDoAn/GUI/frmOrder.cs`
- Luồng thanh toán: `QuanLyCuaHangDoAn/GUI/frmThanhToan.cs`
- Lịch sử và in hóa đơn: `QuanLyCuaHangDoAn/GUI/frmHoaDon.cs`
- Màn hình bếp: `QuanLyCuaHangDoAn/GUI/frmBep.cs`
- Nhập/xuất thực đơn XML: `QuanLyCuaHangDoAn/GUI/frmNhapXml.cs`
- In hóa đơn: `QuanLyCuaHangDoAn/Xslt/HoaDon.xslt`
