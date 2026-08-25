# Quy Trình Phân Tích Dữ Liệu Ứng Dụng - Nhóm 3

## I. Data Cleaning (Làm sạch dữ liệu)
- **Data Consolidation**: Nạp và kiểm tra cấu trúc dữ liệu ban đầu gồm 920 dòng và 14 cột.
- **Data Cleaning**: 
  - Xử lý giá trị thiếu (Missing values) bằng Mean/Median đối với biến liên tục và Mode đối với biến phân loại, rời rạc dựa trên độ lệch (skewness).
  - Xử lý Outliers: Giữ lại các giá trị ngoại lai hợp lệ về mặt sinh học, đồng thời thay thế các giá trị vô lý (ví dụ 0 mmHg, 0 mg/dL) bằng Median.
  - Mã hóa biến phân loại (Encoding) bằng các kỹ thuật Label Encoding, Mapping và Frequency Encoding.
- **Data Transformation**: Áp dụng Min-Max Scaling (chỉ dành cho tập dữ liệu classification) và làm tròn các cột giá trị số.
- **Data Verification**: Đảm bảo không còn lỗi trống hay dữ liệu trùng lặp để sẵn sàng cho các bước tiếp theo.

## II. Exploratory Data Analysis (EDA - Phân tích khám phá)
- Phân tích phân phối đơn biến để quan sát xu hướng và ngoại lai của các đặc trưng như độ tuổi, huyết áp, cholesterol.
- Sử dụng Boxplot và Barplot để so sánh sự khác biệt giữa nhóm có bệnh và không có bệnh.
- Sử dụng Correlation heatmap và Pairplot để tìm hiểu mối quan hệ tương quan giữa các yếu tố sinh lý.
- Rút ra insight: Nhịp tim tối đa, độ chênh lệch ST (oldpeak), tuổi và tình trạng đau ngực là các yếu tố giúp phân biệt bệnh mạnh mẽ nhất.

## III. Thống kê suy diễn
- **T-test**: Kiểm định sự khác biệt có ý nghĩa thống kê về nhịp tim tối đa (thalach) giữa hai nhóm bệnh và không bệnh.
- **Chi-squared**: Khẳng định có sự phụ thuộc giữa biến giới tính và tình trạng mắc bệnh tim.
- **Logistic Regression (Backward Elimination)**: Sàng lọc, loại bỏ dần các biến không cần thiết và giữ lại 8 biến độc lập có ý nghĩa thống kê cao nhất.

## IV. Phân lớp (Classification)
- Xây dựng 4 mô hình: Logistic Regression, Decision Tree, Random Forest và Support Vector Machine (SVM).
- Dữ liệu được chia Train/Test theo tỉ lệ 80/20 kết hợp với kỹ thuật stratify để cân bằng nhãn.
- Đánh giá mô hình dựa trên Confusion Matrix, ROC Curve và Classification Report.
- Trích xuất Feature Importance để phân tích mức độ ảnh hưởng của từng đặc trưng tới kết quả dự đoán.

## V. Đánh giá mô hình
- Sử dụng phương pháp K-Fold Cross-Validation với K=5 để đánh giá độ ổn định.
- Đánh giá thông qua các tiêu chí: Accuracy, Precision, Recall, F1-Score và AUC.
- **Kết luận lựa chọn**: Logistic Regression là mô hình hiệu quả, cân bằng nhất và dễ giải thích. Thuật toán SVM phù hợp với hệ thống ưu tiên tỷ lệ Recall cao nhằm mục đích không bỏ sót bệnh nhân.

## VI. Bonus (Mở rộng)
- **Xử lý mất cân bằng dữ liệu**: Áp dụng thuật toán SMOTE để oversampling nhưng nhận thấy không mang lại cải thiện đáng kể so với mô hình gốc.
- **Feature Selection**: Dùng phương pháp Recursive Feature Elimination (RFE) để so sánh lựa chọn biến với phương pháp Backward Elimination.
- **GridSearchCV**: Thực hiện tối ưu hóa siêu tham số một cách tự động cho các thuật toán Decision Tree, Random Forest và SVM để tìm ra bộ cấu hình tốt nhất.
