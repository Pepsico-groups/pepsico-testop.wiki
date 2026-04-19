# 💬 [Thảo luận #1] Tổng kết yêu cầu, Chốt phạm vi Phase 1 & Kế hoạch triển khai


---

## 1. 📌 Thông tin chung
* **Chủ đề:** Chốt phạm vi dự án (Scope), thống nhất công nghệ (Baseline) và phân chia giai đoạn (Phases).
* **Mục tiêu:** Đảm bảo toàn bộ team nắm rõ những gì cần làm trong Phase 1 và các giới hạn kỹ thuật hiện tại.
* **Tài liệu tham khảo:** [Link tới Phiên thảo luận #1]

## 2. ✅ Checklist hoàn thành
*Đánh dấu khi các thành viên đã xác nhận hoặc task đã được thực hiện xong trong phiên này:*

- [ ] 100% thành viên team vote đồng ý với Tech Stack (Baseline).
- [ ] Chốt danh sách API bên thứ 3 sẽ sử dụng.
- [ ] Đã tạo xong các issue/task trên GitHub Projects cho Phase 1.
- [ ] Xác nhận người phụ trách (Assignee) cho từng module.

---

## 3. 🎯 Kết quả thảo luận cuối cùng

### 3.1. Phạm vi Phase 1 (Scope)
Trong giai đoạn đầu, để đảm bảo tiến độ và tính khả thi, chúng ta sẽ tập trung xây dựng **Core CRM (Hệ thống lõi)**:
* Quản lý thông tin khách hàng cơ bản (Thêm, sửa, xóa, phân loại).
* Ghi nhận và theo dõi lịch sử giao dịch.
* Hệ thống phân quyền cơ bản (Admin, Quản lý, Nhân viên Sales).

### 3.2. Baseline (Kiến trúc & Công nghệ)
* **Frontend:** ReactJS / TailwindCSS (Đảm bảo tiêu chí UI/UX trực quan, dễ mở rộng).
* **Backend:** Node.js (Express) / Python (FastAPI - hỗ trợ tốt nếu sau này tích hợp AI).
* **Database:** PostgreSQL (Lưu trữ dữ liệu có cấu trúc, quan hệ chặt chẽ).
* **Quản lý source code & CI/CD:** GitHub Actions.

### 3.3. Các yêu cầu (FR & NFR)
**Yêu cầu chức năng (Functional Requirements - FR):**
* Chức năng đăng nhập/đăng xuất an toàn.
* CRUD (Tạo, Đọc, Cập nhật, Xóa) dữ liệu khách hàng.
* Dashboard hiển thị thống kê tổng quan (số lượng khách, doanh thu cơ bản).

**Yêu cầu phi chức năng (Non-Functional Requirements - NFR):**
* **Bảo mật:** Mật khẩu phải được mã hóa (Hash), sử dụng JWT cho phiên đăng nhập.
* **Hiệu năng:** Thời gian tải trang dưới 2 giây cho các thao tác cơ bản.
* **Tính tương thích:** Giao diện Responsive, hiển thị tốt trên cả PC và Tablet.

### 3.4. Các ràng buộc (Constraints)
* **Thời gian:** Phase 1 phải hoàn thành và release bản demo nghiệm thu vào ngày `[Điền ngày cụ thể]`.
* **Kỹ thuật:** Hiện tại chỉ sử dụng các dịch vụ Cloud miễn phí (Free Tier) để host database và backend trong quá trình phát triển.

### 3.5. Tính năng Phase 2 (Future Scope)
*Những tính năng nâng cao này sẽ được chuyển sang Phase 2 sau khi Phase 1 chạy ổn định:*
* **Chăm sóc khách hàng tự động:** Tích hợp API gửi Email (SendGrid/Nodemailer) và SMS nhắc nhở.
* **Chatbot:** Tích hợp hệ thống Chatbot hỗ trợ trả lời tự động trên giao diện.
* **AI Dự đoán:** Tích hợp AI để phân tích dữ liệu mua hàng, dự đoán KPI và gợi ý chiến lược.

---
