# 🚚 Delivery Center Performance Analytics Dashboard

Một dashboard tương tác được thiết kế để phân tích hiệu suất vận hành và tình trạng đơn hàng của trung tâm dịch vụ giao hàng tại Brazil trong giai đoạn Quý 1 năm 2021. Báo cáo này giúp các nhà quản lý điều phối logistics, quản lý kho bãi (Hub) và ban lãnh đạo có cái nhìn toàn cảnh về bức tranh vận chuyển, từ đó đưa ra các quyết định chiến lược nhằm tối ưu hóa chi phí, cải thiện tốc độ giao hàng và nâng cao hiệu năng của lực lượng tài xế.

## 📈 Dashboard Preview

![Dashboard Preview](https://github.com/ngocnhinhi2045/Delivery_Center_DWH_and_Dashboard/blob/main/assets/Dashboard.png)

## 📊 Key Features

* **Tổng quan vận hành (Operational Overview):** Theo dõi tức thời các chỉ số cốt lõi (KPIs) như tổng số đơn hàng, tỷ lệ hoàn tất đơn, thời gian giao hàng trung bình và khoảng cách di chuyển.
* **Biến động theo thời gian (Time-series Analysis):** Phân tích xu hướng tăng trưởng của khối lượng đơn hàng qua từng tháng để nhận diện các thời điểm bùng phát nhu cầu.
* **Phân tích Nhân sự Giao hàng (Driver & Fleet Analytics):** Đánh giá và so sánh hiệu năng giữa lực lượng tài xế tự do (Freelance) và lực lượng từ các đối tác vận chuyển (Logistic Operator), phân tách chi tiết theo loại phương tiện (Motoboy vs. Biker).
* **Phân tích Địa lý & Hub (Geographic & Hub Analytics):** Khám phá sự chênh lệch về doanh thu và chất lượng dịch vụ (tỷ lệ giao đúng hạn) giữa các thành phố trọng điểm (São Paulo, Rio de Janeiro, Porto Alegre, Curitiba).
* **Bộ lọc tương tác đa chiều:** Cho phép người dùng trực tiếp rọi (drill-down) và lọc chéo dữ liệu linh hoạt theo Khung thời gian, Khu vực, Trạng thái đơn và Loại hình tài xế.

## 🧠 Data Insights

Dashboard hỗ trợ người dùng khám phá ra các Insight giá trị về vận hành logistics:

* **Tác động ngoại cảnh đến bùng nổ nhu cầu:** Hệ thống ghi nhận sự tăng trưởng đột biến về lượng đơn hàng, vọt từ 75.000 đơn (Tháng 1) lên hơn 112.000 đơn (Tháng 3/2021). Sự gia tăng này phản ánh rõ nét tác động của các biện pháp giãn cách xã hội do đại dịch COVID-19, khi các dịch vụ ăn uống tại chỗ đóng cửa và giao hàng trở thành kênh phân phối thiết yếu.
* **Sự đánh đổi giữa Quy mô và Chất lượng Dịch vụ (Theo khu vực):** São Paulo (SP) là thị trường vàng khi dẫn đầu tuyệt đối với doanh thu gần 12.4 triệu và khối lượng đơn hàng khổng lồ (hơn 166.000 đơn). Tuy nhiên, áp lực vận hành khiến SP có tỷ lệ giao hàng đúng hạn (transit_time < 30 phút) thấp nhất hệ thống (chỉ 77.51%). Ngược lại, các Hub nhỏ hơn như Curitiba (PR) hay Porto Alegre (RS) lại duy trì được quy trình điều phối cực kỳ xuất sắc với tỷ lệ đúng hạn lần lượt đạt 89.37% và 87.18%.
* **Nghịch lý năng lực của lực lượng Freelance:** Mặc dù lực lượng từ các đối tác vận tải (Logistic Operator) được tổ chức có hệ thống và 100% sử dụng xe máy, nhóm tài xế tự do (Freelance - kết hợp cả Motoboy và Biker) lại cho thấy sự vượt trội đáng kinh ngạc. Không chỉ gánh vác phần lớn khối lượng vận chuyển (hơn 253.000 đơn), nhóm Freelance còn đạt tỷ lệ hoàn thành đơn hàng nhỉnh hơn (99.63% so với 99.33% của Logistic Operator).
* **Hiệu suất vận hành chung:** Bất chấp khối lượng đơn hàng lớn (tổng cộng 369.000 đơn), toàn hệ thống vẫn duy trì được tỷ lệ hoàn tất đơn ở mức rất cao (95.4%). Khoảng cách giao hàng trung bình được giữ ở mức tối ưu là 2.82 km, với thời gian hoàn thành trung bình đạt 46.52 phút cho mỗi đơn.
