# thietkeweb

# BÀI TẬP LỚN: KẾT NỐI CSDL VÀ THỰC HIỆN CRUD API QUẢN LÝ SINH VIÊN

Hệ thống điều hướng dữ liệu (Backend API) quản lý thông tin sinh viên và người hướng dẫn khoa học, được phát triển trên môi trường **Node.js** sử dụng **Express Framework** và lưu trữ đồng bộ dữ liệu trực tuyến tại **Cloud Database MySQL (Aiven)**.

## 👥 1. Thông Tin Thành Viên & Dự Án
* **Họ và tên:** [Điền Họ và Tên của Bạn vào đây]
* **Mã số sinh viên (MSV):** [Điền Mã số sinh viên của Bạn]
* **Lớp:** [Điền Tên Lớp học phần]
* **Tên Repository (Kho mã nguồn):** `thietkeweb`
* **Môi trường triển khai:** GitHub Codespaces & Cloud Aiven MySQL

---

## 🛠️ 2. Công Nghệ và Thư Viện Sử Dụng
* **Ngôn ngữ nền tảng:** JavaScript (Node.js runtime)
* **Web Framework:** Express.js (Hỗ trợ cấu trúc định tuyến API)
* **Database Driver:** `mysql2` (Hỗ trợ kết nối Pool truyền tải dữ liệu bất đồng bộ `async/await`)
* **Hệ quản trị CSDL:** MySQL 8.4 hosted trên nền tảng đám mây Cloud Aiven
* **Công cụ thử nghiệm hệ thống:** Postman (Hỗ trợ cấu hình Body JSON và kiểm thử các phương thức HTTP Request)

---

## 📡 3. Danh Sách Các Đường Dẫn API (Endpoints) Xử Lý Đối Tượng Student

Hệ thống xây dựng hoàn chỉnh 4 chức năng cốt lõi thuộc nhóm thao tác dữ liệu **CRUD** tác động trực tiếp lên bảng `STUDENT`:

### 📥 3.1. Chức năng Lấy danh sách (READ)
* **Phương thức (Method):** `GET`
* **Đường dẫn (URL):** `/api/students`
* **Dữ liệu trả về:** Chuỗi mảng định dạng JSON chứa dữ liệu thô bao gồm: `SID`, `SNAME`, `EMAIL`, `Tutor_Id`.
* **Trạng thái phản hồi thành công:** `200 OK`

### 📤 3.2. Chức năng Thêm mới (CREATE)
* **Phương thức (Method):** `POST`
* **Đường dẫn (URL):** `/api/students`
* **Định dạng cấu hình Postman:** Chọn tab `Body` -> tích chọn `raw` -> chọn định dạng `JSON`
* **Cấu trúc Body dữ liệu mẫu:**
```json
{
  "SID": "2026",
  "SNAME": "Nguyen Van Lai",
  "EMAIL": "lai@gmail.com",
  "Tutor_Id": "1000"
}
### 📤 3.3. Chức năng Cập nhật (UPDATE)
* **Phương thức (Method): PUT

* **Đường dẫn (URL): /api/students/:sid (Ví dụ cụ thể: /api/students/2026)

* **Định dạng cấu hình Postman: Chọn tab Body -> tích chọn raw -> chọn định dạng JSON

* **Cấu trúc Body dữ liệu mẫu:

JSON
{
  "SNAME": "Nguyen Van Lai Chinh Sua",
  "EMAIL": "lai_sua@gmail.com",
  "Tutor_Id": "1000"
}
```Trạng thái phản hồi thành công: 200 OK

### 📤3.4. Chức năng Xóa vĩnh viễn (DELETE)
* **Phương thức (Method): DELETE

* **Đường dẫn (URL): /api/students/:sid (Ví dụ cụ thể: /api/students/2026)

* **Cấu hình trên Postman: Không truyền dữ liệu Body (none).

```Trạng thái phản hồi thành công: 200 OK
