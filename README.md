# Sales Management System Analysis (SQL)

## Project Overview
Dự án này xây dựng và phân tích cơ sở dữ liệu cho hệ thống Quản lý Bán hàng (Sales Management System). Mục tiêu là quản lý dữ liệu khách hàng, nhân viên, sản phẩm và hóa đơn, đồng thời thực hiện các truy vấn để đưa ra báo cáo kinh doanh.

## Tech Stack
- **Database:** SQL Server
- **Language:** T-SQL
- **Skills:** Database Design, Normalization (3NF), Data Querying.

## Database Schema
Hệ thống bao gồm các bảng chính được liên kết chặt chẽ (Primary Key & Foreign Key):
- **KHACHHANG:** Thông tin khách hàng (Họ tên, Địa chỉ, Doanh số...).
- **NHANVIEN:** Đội ngũ nhân viên bán hàng.
- **SANPHAM:** Danh mục sản phẩm (Bút, Tập, Sổ tay...) và Nước sản xuất.
- **HOADON & CTHD:** Ghi nhận giao dịch chi tiết và trị giá hóa đơn.

## Key Features & Queries
Dựa trên mã nguồn `CSDL_KT_D04.sql`, dự án thực hiện các tác vụ:

1. **Data Definition (DDL):**
   - Tạo bảng và thiết lập ràng buộc toàn vẹn (Constraints).
   - Thiết lập mối quan hệ giữa `HOADON` và `KHACHHANG`/`NHANVIEN`.

2. **Business Insights (Queries):**
   - **Product Filtering:** Lọc danh sách sản phẩm theo đơn vị tính ("cây", "quyển") hoặc xuất xứ ("Trung Quốc") với khung giá 30.000 - 40.000 VNĐ.
   - **Sales Analysis:** Truy xuất hóa đơn bán ra trong các ngày lễ (1/1/2007) hoặc theo tháng cụ thể.
   - **Revenue Report:** Sắp xếp hóa đơn theo thời gian và trị giá giảm dần để theo dõi các giao dịch giá trị cao (`ORDER BY NGHD ASC, TRIGIA DESC`).

3. **Database Theory:**
   - Áp dụng kỹ thuật chuẩn hóa dữ liệu (Normalization) để đạt dạng chuẩn 3NF, đảm bảo không trùng lặp và nhất quán dữ liệu.

##  Contact
- **Author:** Tran Thi Truc Xinh
- **LinkedIn:** www.linkedin.com/in/tran-thi-truc-xinh-972072279
