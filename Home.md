# 🎼 Concert Master Wiki

## 📌 Giới thiệu
**Concert Master** là hệ thống quản lý toàn bộ **Dự án & Đội ngũ** của **Nhạc viện TP HCM**, giúp tổ chức và theo dõi các hoạt động nghệ thuật một cách hiệu quả.

---

## 🚀 Chức năng chính
### 🎭 Quản lý Hoạt động
- Tạo và quản lý lịch biểu cho các buổi biểu diễn, tập luyện.
- Theo dõi tiến độ các chương trình nghệ thuật.
- Tự động gửi thông báo nhắc lịch.

### 🎟️ Quản lý Vé
- Phân loại vé theo loại sự kiện.
- Theo dõi số lượng vé đã bán và còn lại.
- Xuất vé điện tử với mã QR.

### 🎻 Quản lý Nhạc cụ & Thiết bị
- Kiểm kê và theo dõi tình trạng nhạc cụ, âm thanh, ánh sáng.
- Đặt lịch sử dụng cho từng buổi biểu diễn.

### 👥 Quản lý Thành viên
- Phân quyền cho từng vai trò (Nghệ sĩ, Quản lý, Kỹ thuật viên...).
- Lưu trữ thông tin nghệ sĩ, nhóm nhạc.
- Quản lý hợp đồng & lịch làm việc.

---

## 🔧 Công nghệ sử dụng
### **🌐 Web App**
- **Frontend:** ReactJS, HTML5, CSS3
- **Backend:** Java Spring Boot
- **Database:** MySQL

### **📱 Mobile App**
- **Framework:** Flutter

---

## 🏗️ Kiến trúc hệ thống
```
[User] -> [Frontend] -> [Backend API] -> [Database]
```
- Ứng dụng có mô hình **Client-Server**.
- API RESTful kết nối giữa Frontend và Backend.
- Dữ liệu lưu trữ trên MySQL với các bảng chính:
  - **Users** (Người dùng)
  - **Events** (Sự kiện)
  - **Tickets** (Vé)
  - **Instruments** (Nhạc cụ)
  - **Teams** (Đội ngũ nghệ sĩ)

---

## 📜 Hướng dẫn sử dụng
### 📥 Cài đặt & Chạy dự án
#### 1️⃣ **Web App**
```sh
# Clone repo
git clone https://github.com/your-repo/concert-master.git
cd concert-master/web

# Cài đặt dependencies
npm install

# Chạy ứng dụng
npm start
```

#### 2️⃣ **Backend**
```sh
cd concert-master/backend
mvn spring-boot:run
```

#### 3️⃣ **Mobile App**
```sh
cd concert-master/mobile
flutter run
```

---

## 📢 Đóng góp
- Fork repo và tạo **Pull Request** với mô tả rõ ràng.
- Tuân thủ tiêu chuẩn code và tài liệu API.
- Báo lỗi hoặc đề xuất tính năng qua **Issues**.

🔗 [[GitHub Repository](https://github.com/your-repo/concert-master)](https://github.com/your-repo/concert-master)