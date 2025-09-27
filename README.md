# 🍪 LAP 6 - Cookie Session Authentication

---

## 📝 CÂU A

### ▶️ Run Project
![Run Project](images/image1.png)

---

## 📝 CÂU B

### 🔹 Đăng ký tài khoản mới
![Code Register In Project](images/image1.png)

### 🔹 Sử dụng Postman để test đăng ký
![Postman Test Register](images/image3.png)

### 🔹 Kiểm tra tài khoản mới trong database
![Check User In DB](images/image4.png)

---

## 📝 CÂU C

### 🔹 Truy cập vào URI `/auth/profile` khi **chưa đăng nhập**
![Code Profile In Project](images/image6.png)

**Kiểm tra bằng Postman:**
![Using Postman And Test](images/image7.png)

👉 Kết quả:  
Bạn **không có thẩm quyền** vì chưa đăng nhập, không có thông tin đăng nhập trong DB và chưa có `ssid` được gửi từ client lên server thông qua cookie.

---

### 🔹 Tiến hành đăng nhập
![Code Login In Project](images/image8.png)

**Kết quả:**
- Trả về tin nhắn thành công  
- Cookie `connect.sid` do **express-session** tự động tạo và gửi về client  

![Using Postman And Test](images/image9.png)  
![Using Postman And Test](images/image10.png)

**Kiểm tra database collection `sessions`:**
![Check Session In DB](images/image11.png)

---

## 📝 CÂU D

### 🔹 Truy cập lại `/auth/profile` sau khi đăng nhập
![Using Postman And Test](images/image12.png)

👉 **Kết quả:**  
Người dùng đã đăng nhập, thông tin được lưu trong MongoDB nhờ thư viện `express-session` và xác thực qua `ssid`.

---

## 📝 CÂU E

### 🔹 Thử đăng xuất
![Code Logout In Project](images/image13.png)

**Test logout với Postman:**
![Using Postman And Test](images/image14.png)

- Cookie ở client tự động bị xóa ✅  
- Thông tin session trong DB cũng bị xóa ✅  

![Using Postman And Test](images/image15.png)  
![Using Postman And Test](images/image.png)

---
