# Nhom1 — Thực hành KNN và K-Means

Dự án tập hợp yêu cầu thực hành học máy với hai thuật toán: **K-Nearest Neighbors (KNN)** cho bài toán phân loại và **K-Means** cho bài toán phân cụm. Tài liệu hướng dẫn các bước từ khám phá, tiền xử lý dữ liệu đến xây dựng, đánh giá và phân tích mô hình.

## Tài liệu

| Tệp | Nội dung |
|---|---|
| `Huấn luyện KNN - Yêu cầu nội dung thực hiện.docx` | Thực hành phân loại bằng KNN: EDA, xử lý dữ liệu và chuẩn hóa, cài đặt KNN từ đầu, so sánh với Scikit-learn, đánh giá mô hình, chọn K, dự đoán dữ liệu mới và tinh chỉnh siêu tham số. |
| `Huấn luyện KMEANS - Yêu cầu nội dung thực hiện.docx` | Thực hành phân cụm bằng K-Means: EDA, xử lý dữ liệu và chuẩn hóa, cài đặt thuật toán từ đầu, so sánh với Scikit-learn, đánh giá và trực quan hóa cụm, chọn K, phân cụm dữ liệu mới và tinh chỉnh siêu tham số. |

## Nội dung thực hành

### KNN — Phân loại

- Khảo sát đặc trưng đầu vào và phân bố nhãn; kiểm tra dữ liệu thiếu, trùng lặp, ngoại lệ và chuẩn hóa dữ liệu.
- Cài đặt khoảng cách Euclidean/Manhattan và dự đoán bằng bỏ phiếu đa số hoặc bỏ phiếu có trọng số.
- Đối chiếu kết quả với `KNeighborsClassifier`.
- Đánh giá bằng Accuracy, Precision, Recall, F1-score và ma trận nhầm lẫn; phân tích các trường hợp phân loại sai.
- Chọn số láng giềng phù hợp qua tập validation hoặc cross-validation; thử nghiệm dự đoán mẫu mới và tinh chỉnh siêu tham số.

### K-Means — Phân cụm

- Khảo sát đặc trưng, mối tương quan, ngoại lệ và chuẩn hóa dữ liệu.
- Tự cài đặt khởi tạo tâm cụm, gán cụm, cập nhật tâm và tính WCSS.
- Đối chiếu với `KMeans` của Scikit-learn.
- Đánh giá bằng WCSS, Silhouette Score, Davies–Bouldin Index và Calinski–Harabasz Index.
- Trực quan hóa và mô tả các cụm; chọn K bằng Elbow Method kết hợp Silhouette Score; kiểm tra độ ổn định và dự đoán cụm cho dữ liệu mới.

## Cách sử dụng

Mở tài liệu Word tương ứng để xem đầy đủ yêu cầu và thực hiện từng nội dung trên bộ dữ liệu được giao. KNN cần dữ liệu có **nhãn** để huấn luyện và đánh giá; K-Means là phương pháp **không giám sát**, không yêu cầu nhãn khi phân cụm. Cần chuẩn hóa đặc trưng trước khi dùng các thuật toán dựa trên khoảng cách.

Các tệp trong repository hiện là tài liệu yêu cầu thực hành; mã nguồn, bộ dữ liệu và kết quả chạy cần được bổ sung riêng khi triển khai bài tập.
