# 🚚 Delivery Center Data Warehouse & Performance Analytics

![Pentaho](https://img.shields.io/badge/Pentaho-2A353D?style=for-the-badge&logo=hitachi&logoColor=white)
![Snowflake](https://img.shields.io/badge/Snowflake-29B5E8?style=for-the-badge&logo=snowflake&logoColor=white)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)

## 📌 Giới thiệu dự án
Dự án ứng dụng kiến thức Kho dữ liệu (Data Warehouse) và Khai phá dữ liệu để giải quyết bài toán thực tế trong lĩnh vực Logistics. Mục tiêu của dự án là xây dựng một hệ thống dữ liệu tập trung, hỗ trợ phân tích và theo dõi hiệu suất vận hành, tình trạng đơn hàng và doanh thu của một trung tâm giao hàng.

**Thành viên thực hiện - Nhóm 6:**
* Đặng Ngọc Nhi
* Hà Thị Kiều Oanh
* Phạm Minh Phương
* Nguyễn Thị Anh Thảo
* *Lớp:* MIS3009_49K29.2 - Trường Đại học Kinh tế, Đại học Đà Nẵng (DUE)

## 🛠️ Kiến trúc hệ thống (Data Architecture)
Hệ thống được thiết kế theo luồng xử lý dữ liệu chuẩn (ETL Pipeline):
1. **Extract & Transform (Pentaho Data Integration):** Trích xuất dữ liệu từ các hệ thống nguồn (bán hàng, nhân sự, vận chuyển), thực hiện làm sạch, chuyển đổi và chuẩn hóa cấu trúc dữ liệu.
2. **Load (Snowflake):** Tải dữ liệu đã xử lý lên nền tảng Cloud Data Warehouse (Snowflake) theo mô hình đa chiều (Star Schema / Snowflake Schema) tối ưu cho truy vấn phân tích.
3. **Visualize (Power BI):** Kết nối trực tiếp vào Data Warehouse để trực quan hóa các chỉ số hiệu suất trọng yếu (KPIs).

## 🗄️ Nguồn dữ liệu
Nguồn dữ liệu sử dụng trong dự án phản ánh tổng quan hoạt động giao nhận hàng hóa tại các trung tâm dịch vụ giao hàng Brazil. Bộ dữ liệu bao gồm 7 bảng chính:
* **Channels:** Thể hiện các kênh bán hàng khác nhau (sàn thương mại điện tử, kênh bán hàng của doanh nghiệp) qua đó đơn hàng được tạo.
* **Deliveries:** Ghi lại thông tin vận chuyển của mỗi đơn hàng, bao gồm khoảng cách, trạng thái và tài xế thực hiện.
* **Hubs:** Các trung tâm phân phối đơn hàng – nơi tiếp nhận và điều phối giao hàng.
* **Payments:** Dữ liệu thanh toán bao gồm phương thức, trạng thái và giá trị thanh toán của từng đơn hàng.
* **Drivers:** Thông tin về tài chuyên giao hàng, phương tiện sử dụng và loại hình hoạt động.
* **Stores:** Thể hiện thông tin cửa hàng – nơi xuất phát của hàng hóa, bao gồm vị trí, mặt hàng và giá sản phẩm.
* **Orders:** Thông tin về đơn hàng, trạng thái xử lý, phí giao hàng.

## 🔄 Quy trình thực hiện
**Sơ đồ luồng công việc (Workflow):**
![Workflow](assets/WorkFlow.png)

**Lược đồ ERD:**
![ERD](assets/ERD.png)

## ⚙️ Quy trình ETL chi tiết

### 1. Bảng Dim_Hubs
![Dim_Hub_ETL](assets/Dim_Hub_ETL.png)
* **Extract:** Trích xuất dữ liệu từ file `hub.csv`
* **Transform:**
  * Chuyển đổi kiểu dữ liệu phù hợp.
  * Chuẩn hóa dữ liệu trong cột `hub_state`.
  * Loại bỏ các bản ghi trùng lặp theo `hub_name`.
  * Sắp xếp thứ tự các cột tăng dần theo `hub_id`.
* **Load:** Dữ liệu được nạp vào bảng `Dim_Hubs` trên Snowflake với các cột: `hub_id`, `hub_name`, `hub_state`, `hub_city`, `hub_latitude`, `hub_longtitude`.

### 2. Bảng Dim_Stores
![Dim_Stores_ETL](assets/Dim_Stores_ETL.png)
* **Extract:** Trích xuất từ file `store.csv`
* **Transform:**
  * Loại bỏ các cửa hàng có tên trùng lặp.
  * Chọn kiểu dữ liệu phù hợp cho từng cột.
  * Chuẩn hóa dữ liệu.
  * Look up dữ liệu từ bảng `Dim_Hubs` dựa vào cột `hub_id`.
  * Sắp xếp thứ tự các cột tăng dần theo `store_id`.
* **Load:** Nạp vào bảng `Dim_Stores` trên Snowflake với các thuộc tính: `store_id`, `hub_id`, `store_name`, `store_segment`, `store_plan_price`, `store_latitude`, `store_longtitude`.

### 3. Bảng Dim_Drivers
![Dim_Drivers_ETL](assets/Dim_Drivers_ETL.png)
* **Extract:** Trích xuất dữ liệu từ file `drive.csv`
* **Transform:**
  * Loại bỏ các bản ghi trùng lặp theo `driver_id`.
  * Chuyển đổi kiểu dữ liệu phù hợp.
  * Sắp xếp thứ tự các cột tăng dần theo `driver_id`.
* **Load:** Dữ liệu được nạp vào bảng `Dim_Drivers` trên Snowflake với các cột: `driver_id`, `driver_modal`, `driver_type`.

### 4. Bảng Dim_Deliveries
![Dim_Deliveries_ETL](assets/Dim_Deliveries_ETL.png)
* **Extract:** Trích xuất từ file `delivery.csv`
* **Transform:**
  * Chọn kiểu dữ liệu phù hợp cho từng cột.
  * Chuẩn hóa dữ liệu.
  * Sắp xếp thứ tự các cột tăng dần theo `delivery_order_id`.
  * Look up dữ liệu từ bảng `Dim_Drivers` dựa vào cột `driver_id`.
* **Load:** Nạp vào bảng `Dim_Deliveries` trên Snowflake với các thuộc tính: `delivery_order_id`, `driver_id`, `delivery_status`, `delivery_distance_meter`.

### 5. Bảng Dim_Channels
![Dim_Channels_ETL](assets/Dim_Channels_ETL.png)
* **Extract:** Trích xuất dữ liệu từ file `channel.csv`
* **Transform:**
  * Loại bỏ các bản ghi trùng lặp theo `channel_name`.
  * Chuyển đổi kiểu dữ liệu phù hợp.
  * Sắp xếp thứ tự các cột tăng dần theo `channel_id`.
* **Load:** Dữ liệu được nạp vào bảng `Dim_Channels` trên Snowflake với các cột: `channel_id`, `channel_name`, `channel_type`.

### 6. Bảng Dim_Payments
![Dim_Payments_ETL](assets/Dim_Payments_ETL.png)
* **Extract:** Trích xuất dữ liệu từ file `payment.csv`
* **Transform:**
  * Loại bỏ các bản ghi trùng lặp theo `payment_order_id`.
  * Chuyển đổi kiểu dữ liệu phù hợp.
  * Sắp xếp thứ tự các cột tăng dần theo `payment_order_id`.
* **Load:** Dữ liệu được nạp vào bảng `Dim_Payments` trên Snowflake với các cột: `payment_order_id`, `payment_amount`, `payment_fee`, `payment_method`, `payment_status`.

### 7. Bảng Fact_Orders
![Fact_Orders_ETL](assets/Fact_Orders_ETL.png)

**Tính toán các cột thời gian (order_cycle_time, order_prod_time, order_idle_time, order_deli_time):**
* **Extract:** Trích xuất dữ liệu từ file `order.csv`
* **Transform:**
  * Dùng Modified Javascript Values tạo một cột mới có tên là `keep` (Y/N), với `N` là bản ghi có các mốc thời gian bị null (trong `order_moment_created`, `order_moment_accepted`, `order_moment_ready`, `order_moment_collected`, `order_moment_in_expedition`, `order_moment_delivering`, `order_moment_finished`) và ngược lại.
  * Lọc các bản ghi bằng Filter Java, chỉ giữ lại các bản ghi không có giá trị null.
  * Tính toán các cột mốc thời gian mới. Do kết quả trả về đơn vị millisecond nên được chuyển đổi sang phút (minute).
  * Chọn các cột cần thiết để đưa vào `Fact_Orders`.

**Xây dựng bảng Fact_Orders:**
* **Extract:** Trích xuất dữ liệu từ file `order.csv`.
* **Transform:**
  * Chọn các cột cần thiết và chuyển đổi thành kiểu dữ liệu phù hợp.
  * Lookup các cột `order_cycle_time`, `order_prod_time`, `order_idle_time`, `order_deli_time` vừa tính toán từ bước Select Value.
  * Tạo các kết nối đến các bảng chiều (Dimension tables) trên Snowflake.
  * Lookup dữ liệu từ các bảng `Dim_Stores`, `Dim_Deliveries`, `Dim_Payments`, `Dim_Channels` thông qua các cột ID tương ứng.
* **Load:** Nạp dữ liệu lên bảng `Fact_Orders` trên Snowflake với đầy đủ các cột IDs, trạng thái, chi phí và các mốc thời gian.

## 📊 Phân tích hiệu suất (Power BI Dashboards)
Báo cáo Power BI cung cấp cái nhìn toàn cảnh về trung tâm giao hàng với các nhóm tính năng chính:
* **Theo dõi đơn hàng (Order Tracking):** Tỉ lệ giao hàng thành công, trễ hẹn, hoàn trả theo từng khu vực và khoảng thời gian.
* **Hiệu suất nhân sự (Rider Performance):** Đánh giá tốc độ và năng suất giao hàng của từng nhân viên.
* **Phân tích tài chính (Revenue & Costs):** Tính toán doanh thu từ phí vận chuyển, đối soát chi phí vận hành.

![Dashboard Preview](assets/Dashboard.png)

## 📂 Cấu trúc thư mục (Repository Structure)
```text
├── etl_pentaho/               # Chứa các luồng transformation (.ktr) 
├── dashboard/                 
│   └── Delivery_Center.pbix   # File báo cáo Power BI
├── assets/                    # Hình ảnh minh họa
└── README.md