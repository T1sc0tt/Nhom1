# Nhóm 1 — Huấn luyện và Đánh giá Mô hình Học máy bằng K-Means và KNN

Dự án bài tập nhóm học phần **Học máy (Machine Learning)** — Trường **Đại học Kinh tế – Kỹ thuật Công nghiệp (UNETI)**, thực hiện nghiên cứu thực nghiệm hai thuật toán nền tảng **K-Means (Phân cụm không giám sát)** và **K-Nearest Neighbors – KNN (Phân loại có giám sát)** bằng Python trên Jupyter Notebook.

---

## 1. Thông tin nhóm thực hiện

- **Đơn vị:** Bộ Công Thương — Trường Đại học Kinh tế – Kỹ thuật Công nghiệp
- **Học phần:** Học máy (Machine Learning)
- **Giảng viên hướng dẫn:** Vũ Tuấn Anh
- **Nhóm thực hiện:** Nhóm 1
  1. Phùng Văn An
  2. Nguyễn Hà Duy Anh
  3. Nguyễn Thị Hồng Anh
  4. Nguyễn Trọng Đức Anh
  5. Phạm Văn Trường Anh
- **Kho mã nguồn:** https://github.com/T1sc0tt/Nhom1

---

## 2. Tổng quan dự án và kết quả chính

Dự án gồm 2 bài toán thực nghiệm độc lập kèm báo cáo tổng hợp chuẩn học thuật:

| Hạng mục | Bài toán 1: Phân cụm K-Means | Bài toán 2: Phân loại KNN |
| :--- | :--- | :--- |
| **Bộ dữ liệu** | `KMEANS_01_ChatLuongKhongKhi.csv` (420 mẫu × 4 biến) | `KNN_01_DanhGiaCanHo.csv` (450 mẫu × 4 biến + nhãn `Target`) |
| **Thuộc tính** | `PM25_ug_m3`, `PM10_ug_m3`, `NO2_ppb`, `AQI` | `Area_Square_Meters`, `Distance_To_Center_Km`, `Building_Age_Years`, `Nearby_Amenities_Count` |
| **Mục tiêu** | Phân cụm trạng thái chất lượng không khí | Phân hạng căn hộ vào 3 lớp cân bằng (`Economy`, `Standard`, `Premium` — 150 mẫu/lớp) |
| **Tiền xử lý** | Kiểm tra Missing/Dup (`0`), IQR Capping (`7` outliers), `StandardScaler` | Làm sạch (`450` mẫu hợp lệ), chia `70% / 15% / 15%` (`stratify=y`), `StandardScaler` fit trên Train |
| **Tham số tối ưu** | $K = 3$ cụm (`init='k-means++'`, `n_init=10`) | $K = 13$ láng giềng (`metric='minkowski'`, `p=2`, `weights='uniform'`) |
| **Kết quả nổi bật** | `WCSS = 230.01`, `Silhouette = 0.6076`, `DBI = 0.5552`, `CHI = 1314.42`, `PCA 2D = 93.41%` phương sai, `ARI(Scratch vs Sklearn) = 1.0000` | `Validation Accuracy = 65.7%`, `Test Accuracy = 45.6%` (`31/68` đúng, `Macro F1 = 0.42`), phân tích rõ chồng lấn lớp `Standard` (`Recall = 0.13`) |

---

## 3. Cấu trúc thư mục

```text
Nhom1/
├── BaoCao_Nhom1.docx                                   # Báo cáo Word hoàn chỉnh (Mục lục & Danh mục tự động)
├── KMEANS_01_ChatLuongKhongKhi.csv                     # Dữ liệu chất lượng không khí (420 mẫu, 4 thuộc tính)
├── KMEANS_01_ChatLuongKhongKhi.ipynb                   # Notebook phân cụm K-Means (đầy đủ 10 mục + 12 biểu đồ)
├── KNN_01_DanhGiaCanHo.csv                             # Dữ liệu đánh giá phân hạng căn hộ (450 mẫu, 3 lớp)
├── KNN_01_DanhGiaCanHo.ipynb                           # Notebook phân loại KNN (EDA, chọn K, Confusion Matrix + 8 biểu đồ)
├── Huấn luyện KMEANS - Yêu cầu nội dung thực hiện.docx # Tài liệu yêu cầu bài thực hành K-Means
├── Huấn luyện KNN - Yêu cầu nội dung thực hiện.docx    # Tài liệu yêu cầu bài thực hành KNN
├── requirements.txt                                    # Danh sách thư viện Python cần cài đặt
├── .gitignore                                          # Loại trừ .venv, cache và Jupyter checkpoints
└── README.md                                           # Tài liệu tổng quan và hướng dẫn cài đặt
```

---

## 4. Yêu cầu hệ thống & Hướng dẫn cài đặt

### Yêu cầu hệ thống
- **Python:** phiên bản **3.9 trở lên** (khuyến nghị Python 3.10 – 3.14).
- **Git:** để tải mã nguồn từ GitHub.
- **Công cụ chạy Notebook:** **VS Code** (cài 2 extension `Python` và `Jupyter`) hoặc **Jupyter Notebook / JupyterLab**.

### Bước 1: Clone kho mã nguồn

```bash
git clone https://github.com/T1sc0tt/Nhom1.git
cd Nhom1
```

### Bước 2: Tạo và kích hoạt môi trường ảo (khuyến nghị)

- **Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  ```
  > Nếu PowerShell chặn chạy script, chạy lệnh sau một lần rồi kích hoạt lại:
  > ```powershell
  > Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
  > ```

- **Windows (Command Prompt — CMD):**
  ```cmd
  python -m venv .venv
  .venv\Scripts\activate.bat
  ```

- **macOS / Linux:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

### Bước 3: Cài đặt các thư viện cần thiết

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Kiểm tra nhanh môi trường sau khi cài đặt:

```bash
python -c "import numpy, pandas, matplotlib, seaborn, sklearn, ipykernel; print('Cài đặt thành công!')"
```

---

## 5. Hướng dẫn chạy chương trình

### Cách 1: Chạy trên VS Code (Khuyến nghị)

1. Mở thư mục `Nhom1` trong **VS Code** (`File → Open Folder... → Nhom1`).
2. Cài đặt 2 extension **Python** và **Jupyter** của Microsoft (nếu chưa có).
3. Mở file notebook cần chạy:
   - `KMEANS_01_ChatLuongKhongKhi.ipynb` *(Phân cụm K-Means)*
   - `KNN_01_DanhGiaCanHo.ipynb` *(Phân loại KNN)*
4. Nhấn **Select Kernel** ở góc trên bên phải → chọn môi trường `.venv` (hoặc Python đã cài `ipykernel`).
5. Nhấn **Run All** để chạy toàn bộ, hoặc nhấn **▶** (`Shift + Enter`) để chạy từng mục riêng lẻ.

### Cách 2: Chạy bằng Jupyter Notebook trên trình duyệt

```bash
jupyter notebook
```

Chọn file `KMEANS_01_ChatLuongKhongKhi.ipynb` hoặc `KNN_01_DanhGiaCanHo.ipynb` trên giao diện trình duyệt, sau đó chọn **Kernel → Restart & Run All** hoặc nhấn `Shift + Enter` cho từng cell.

---

## 6. Nội dung chi tiết hai Notebook thực hành

### 6.1. `KMEANS_01_ChatLuongKhongKhi.ipynb` (Phân cụm K-Means — 10 mục)

> **Lưu ý khi chạy từng mục riêng lẻ:** Chạy **Mục 0** (nạp thư viện & dữ liệu) và **Mục 3** (làm sạch & chuẩn hóa) trước; sau đó có thể chạy độc lập bất kỳ mục nào từ Mục 4 đến Mục 10.

| Phần | Mục | Nội dung chính |
| :--- | :---: | :--- |
| **Thiết lập** | **0** | Import thư viện, hàm hỗ trợ dùng chung và đọc `KMEANS_01_ChatLuongKhongKhi.csv` |
| **Phần I: EDA & Tiền xử lý** | **1** | Thống kê mô tả (Mean, Median, Std, Min, Q1, Q3, Max, Range, Skewness), Histogram (+ KDE), Boxplot |
| | **2** | Phân tích tương quan: Pairplot tán xạ, Ma trận Pearson ($r \approx 0.85 - 0.87$), Heatmap |
| | **3** | Kiểm tra Missing/Duplicates, phát hiện Outliers (IQR/Z-score), xử lý IQR Capping, chuẩn hóa `StandardScaler` & `MinMaxScaler` |
| **Phần II: Mô hình** | **4** | Cài đặt K-Means từ đầu bằng NumPy (`KMeansScratch`) và vẽ đồ thị hội tụ WCSS |
| | **5** | So sánh `KMeansScratch` với `sklearn.cluster.KMeans` (Centroids, số điểm mỗi cụm, WCSS, `ARI = 1.0000`) |
| **Phần III: Đánh giá** | **6** | Tính và vẽ 4 chỉ số WCSS, Silhouette Score, Davies-Bouldin (DBI), Calinski-Harabasz (CHI) cho $K = 2 \dots 10$ |
| | **7** | Trực quan hóa Scatter 2D & PCA 2D (`93.41%` phương sai), Cluster Profiling & đặt tên 3 cụm (*Tốt – Trung bình – Ô nhiễm cao*) |
| | **8** | Chọn $K$ tối ưu bằng Elbow Method + Silhouette Plot ($K = 2 \dots 5$) và kiểm chứng độ ổn định trên 10 `random_state` |
| **Phần IV: Ứng dụng** | **9** | Phân cụm 5 mẫu quan trắc mới bằng `predict()`, đối chiếu khoảng cách Euclidean & trực quan hóa trên PCA 2D |
| | **10** | Thực nghiệm tác động của các siêu tham số (`n_clusters`, `n_init`, `init`, `max_iter`, `tol`) |

### 6.2. `KNN_01_DanhGiaCanHo.ipynb` (Phân loại KNN — Đánh giá căn hộ)

| Bước | Nội dung chính |
| :---: | :--- |
| **1** | Nạp dữ liệu `KNN_01_DanhGiaCanHo.csv` (450 mẫu × 5 cột), kiểm tra Missing/Duplicates (`0`) |
| **2** | Thống kê mô tả 4 đặc trưng, phân bố 3 lớp Target (`150/150/150`), vẽ Histogram, Boxplot và biểu đồ cột lớp |
| **3** | Vẽ Scatter Plot cho 6 cặp thuộc tính theo lớp, tính ma trận tương quan Pearson ($r \in [0.119, 0.237]$) và vẽ Heatmap |
| **4** | Làm sạch, chia dữ liệu phân tầng **Train 70% (315) / Validation 15% (67) / Test 15% (68)** và chuẩn hóa `StandardScaler` (fit chỉ trên Train) |
| **5** | Thử nghiệm $K = 1 \dots 20$ trên tập Validation, vẽ đường Validation Accuracy & Error Rate → chọn $K = 13$ (`65.7%`) |
| **6** | Đánh giá cuối cùng trên tập Test (`45.6%`), in Classification Report, vẽ Heatmap Confusion Matrix, liệt kê và trực quan hóa `37` mẫu phân loại sai |

---

## 7. Báo cáo tổng hợp (`BaoCao_Nhom1.docx`)

Tệp `BaoCao_Nhom1.docx` trình bày đầy đủ cơ sở lý thuyết, quy trình thực nghiệm, bảng số liệu, `20` biểu đồ trích xuất trực tiếp từ hai notebook và phân tích kết quả cho cả K-Means và KNN theo chuẩn báo cáo đại học.

- **Mục lục & Danh mục tự động:** Giữ `Ctrl + Click` vào bất kỳ mục nào trong **Mục Lục**, **Danh mục các Bảng biểu** hoặc **Danh mục các Hình vẽ** để nhảy trực tiếp đến vị trí tương ứng.
- **Cập nhật số trang khi chỉnh sửa:** Chuột phải vào vùng Mục lục/Danh mục trong Microsoft Word → **Update Field** → **Update entire table**.

---

## 8. Khắc phục lỗi thường gặp

- **`Running cells requires the ipykernel package`:**
  Cài bổ sung `ipykernel` vào đúng môi trường Python đang chọn làm Kernel:
  ```bash
  python -m pip install -U ipykernel
  ```
- **`FileNotFoundError` khi đọc file `.csv`:**
  Đảm bảo mở VS Code / Jupyter đúng tại thư mục gốc `Nhom1` (chứa cả `.ipynb` và `.csv`).
- **`NameError: name '...' is not defined`:**
  Xảy ra nếu chạy các cell phía dưới trước khi khởi tạo dữ liệu. Hãy chạy lại **Mục 0** và **Mục 3** (hoặc chọn **Run All**).
- **Lệnh `python` mở Microsoft Store trên Windows:**
  Dùng `py` thay cho `python` (ví dụ `py -m pip install -r requirements.txt`), hoặc tắt alias tại *Windows Settings → Apps → Advanced app settings → App execution aliases*.
