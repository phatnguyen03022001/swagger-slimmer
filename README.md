# ⚡ PN Swagger Slimmer
> **NestJS to Postman Specialist** – Công cụ tối ưu hóa quy trình làm việc, chuyển đổi Swagger JSON thành Postman Collection tinh gọn và chuyên nghiệp chỉ trong 1 giây.

[![GitHub Repo](https://img.shields.io/badge/GitHub-Repo-181717?style=for-the-badge&logo=github)](https://github.com/phatnguyen03022001/SwaggerSlimmer)
[![Next.js](https://img.shields.io/badge/Next.js-14-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-Support-E0234E?style=for-the-badge&logo=nestjs)](https://nestjs.com/)
[![Author](https://img.shields.io/badge/Author-Phat_Nguyen-oklch(0.705_0.213_47.604)?style=for-the-badge)](mailto:phatnguyen03022001@gmail.com)

---

## 🎨 Tổng quan về dự án
**Swagger Slimmer** giải quyết bài toán "rác dữ liệu" khi import Swagger trực tiếp vào Postman. Thay vì một danh sách API hỗn loạn, công cụ này tái cấu trúc dữ liệu theo **Module-based**, tự động trích xuất mẫu JSON từ DTO và làm sạch các field không cần thiết.

### 🌟 Tính năng nổi bật
- **Proxy-fetch:** Vượt rào cản CORS để fetch trực tiếp từ các server deploy (Render, Railway, Vercel).
- **Module Classification:** Tự động phân nhóm API dựa trên `Tags` trong NestJS.
- **Smart Body Generator:** Tự động tạo Request Body mẫu từ Schema Components/DTO.
- **Optimized UI:** Giao diện Deep Dark Studio với hệ màu Stone & Burnt Orange cao cấp.
- **One-click Workflow:** Copy, Download và Reset cực nhanh.

---

## 🛠 Tech Stack
- **Core:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS + OKLCH Color Space (Modern Design)
- **Processing:** Open API 3.0 Specification
- **Backend Bridge:** Next.js Route Handlers (API Proxy để fix lỗi Failed to fetch)

---

## 🚀 Bắt đầu ngay

### 1. Clone Project
```bash
git clone [https://github.com/phatnguyen03022001/SwaggerSlimmer.git](https://github.com/phatnguyen03022001/SwaggerSlimmer.git)
cd SwaggerSlimmer