# Nhom1 — Huấn luyện mô hình KNN và K-Means

Dự án thực hành các thuật toán học máy **K-Means (Phân cụm không giám sát)** và **KNN** bằng Python trên Jupyter Notebook.

---

## 1. Cấu trúc thư mục

```text
Nhom1/
├── .gitignore                                          # Loại trừ file tạm, .venv và Jupyter checkpoints
├── requirements.txt                                    # Danh sách thư viện Python cần cài đặt
├── KMEANS_01_ChatLuongKhongKhi.csv                     # Bộ dữ liệu chất lượng không khí (420 mẫu, 4 thuộc tính)
├── KMEANS_01_ChatLuongKhongKhi.ipynb                   # Jupyter Notebook thực hành phân cụm K-Means (10 mục)
├── Huấn luyện KMEANS - Yêu cầu nội dung thực hiện.docx # Tài liệu yêu cầu bài thực hành K-Means
├── Huấn luyện KNN - Yêu cầu nội dung thực hiện.docx    # Tài liệu yêu cầu bài thực hành KNN
└── README.md                                           # Hướng dẫn cài đặt và chạy chương trình
```

---

## 2. Yêu cầu hệ thống

- **Python:** phiên bản **3.9 trở lên** (khuyến nghị Python 3.10 – 3.14).
  - Kiểm tra Python đã cài đặt:
    ```bash
    python --version
    ```
  - Nếu chưa có Python, tải tại: https://www.python.org/downloads/ (trên Windows, nhớ tick chọn **"Add python.exe to PATH"** khi cài đặt).
- **Git** (nếu clone dự án từ GitHub): https://git-scm.com/downloads
- **Công cụ chạy Notebook** (chọn 1 trong 2):
  - **VS Code** (khuyến nghị) kèm 2 extension: `Python` và `Jupyter`.
  - Hoặc **Jupyter Notebook / JupyterLab** chạy trực tiếp trên trình duyệt.

---

## 3. Hướng dẫn cài đặt

### Bước 1: Tải mã nguồn về máy

Mở Terminal / PowerShell tại thư mục bạn muốn lưu dự án và chạy:

```bash
git clone https://github.com/T1sc0tt/Nhom1.git
cd Nhom1
```

*(Nếu đã tải file ZIP từ GitHub thì giải nén và mở Terminal ngay trong thư mục `Nhom1`.)*

### Bước 2: Tạo và kích hoạt môi trường ảo (khuyến nghị)

Việc tạo môi trường ảo giúp tránh xung đột phiên bản thư viện với các dự án khác.

- **Trên Windows (PowerShell):**
  ```powershell
  python -m venv .venv
  .\.venv\Scripts\Activate.ps1
  ```
  > **Lưu ý:** Nếu PowerShell báo lỗi *running scripts is disabled on this system*, chạy lệnh sau một lần rồi kích hoạt lại:
  > ```powershell
  > Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
  > ```

- **Trên Windows (Command Prompt - CMD):**
  ```cmd
  python -m venv .venv
  .venv\Scripts\activate.bat
  ```

- **Trên macOS / Linux:**
  ```bash
  python3 -m venv .venv
  source .venv/bin/activate
  ```

### Bước 3: Cài đặt các thư viện cần thiết

Cập nhật `pip` và cài đặt toàn bộ thư viện từ file `requirements.txt`:

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Kiểm tra nhanh các thư viện đã cài thành công:

```bash
python -c "import numpy, pandas, matplotlib, seaborn, sklearn, ipykernel; print('Cài đặt thành công!')"
```

---

## 4. Hướng dẫn chạy chương trình

### Cách 1: Chạy trên VS Code (Khuyến nghị)

1. Mở thư mục `Nhom1` trong **VS Code** (`File` → `Open Folder...` → chọn `Nhom1`).
2. Cài đặt 2 extension từ Marketplace (nếu chưa có):
   - **Python** (Microsoft)
   - **Jupyter** (Microsoft)
3. Mở file `KMEANS_01_ChatLuongKhongKhi.ipynb`.
4. Ở góc trên bên phải của file notebook, nhấn **Select Kernel** → **Python Environments...** → chọn môi trường `.venv` (hoặc Python đã cài `ipykernel` ở Bước 3).
5. Chạy chương trình:
   - Nhấn **Run All** trên thanh công cụ để chạy toàn bộ 10 mục từ trên xuống dưới.
   - Hoặc nhấn nút **▶ (Execute Cell)** / phím tắt `Shift + Enter` ở từng cell để chạy riêng lẻ từng mục.

### Cách 2: Chạy bằng Jupyter Notebook trên trình duyệt

1. Mở Terminal / PowerShell trong thư mục `Nhom1` (đã kích hoạt `.venv` nếu có).
2. Khởi chạy Jupyter Notebook:
   ```bash
   jupyter notebook
   ```
3. Trình duyệt sẽ tự động mở giao diện Jupyter. Nhấn chọn file `KMEANS_01_ChatLuongKhongKhi.ipynb`.
4. Chọn **Kernel → Restart & Run All** để chạy toàn bộ, hoặc nhấn `Shift + Enter` để chạy từng cell.

---

## 5. Nội dung các mục trong `KMEANS_01_ChatLuongKhongKhi.ipynb`

> **Lưu ý khi chạy từng mục riêng lẻ:** Hãy chạy **Mục 0** (nạp thư viện & đọc dữ liệu) và **Mục 3** (làm sạch & chuẩn hóa dữ liệu) trước, sau đó bạn có thể chạy bất kỳ mục nào từ Mục 4 đến Mục 10 độc lập mà không bị lỗi thiếu biến.

| Phần | Mục | Nội dung chính |
| :--- | :---: | :--- |
| **Thiết lập** | **0** | Import thư viện, cấu hình biểu đồ và đọc `KMEANS_01_ChatLuongKhongKhi.csv` |
| **Phần I: EDA & Tiền xử lý** | **1** | Thống kê mô tả (Mean, Median, Std, Min, Max, IQR, Histogram, Boxplot) |
| | **2** | Phân tích tương quan (Pairplot, Ma trận Pearson, Heatmap) |
| | **3** | Làm sạch (Missing, Duplicates, Outliers bằng IQR/Z-score) và Chuẩn hóa (`StandardScaler` / `MinMaxScaler`) |
| **Phần II: Mô hình** | **4** | Cài đặt thuật toán K-Means từ đầu bằng NumPy (`KMeansScratch`) và đồ thị hội tụ WCSS |
| | **5** | So sánh `KMeansScratch` với `sklearn.cluster.KMeans` (Centroids, số điểm, WCSS, ARI) |
| **Phần III: Đánh giá** | **6** | Đánh giá chất lượng phân cụm qua WCSS, Silhouette Score, Davies-Bouldin (DBI), Calinski-Harabasz (CHI) |
| | **7** | Trực quan hóa cụm (Scatter Plot 2D, PCA 2D), thống kê số lượng, Cluster Profiling & đặt tên cụm |
| | **8** | Chọn số cụm $K$ tối ưu (Elbow Method + Silhouette Plot) và kiểm tra độ ổn định qua nhiều `random_state` |
| **Phần IV: Ứng dụng** | **9** | Phân cụm 5 mẫu dữ liệu mới bằng `predict()`, tính khoảng cách Euclidean đến tâm cụm & giải thích thực tế |
| | **10** | Khảo sát tác động của siêu tham số (`n_clusters`, `n_init`, `init`, `max_iter`, `tol`) |

---

## 6. Khắc phục lỗi thường gặp

- **`Running cells requires the ipykernel package`:**
  Chạy lại lệnh cài đặt `ipykernel` đúng vào môi trường Python đang chọn làm Kernel:
  ```bash
  python -m pip install -U ipykernel
  ```
- **`FileNotFoundError: KMEANS_01_ChatLuongKhongKhi.csv`:**
  Đảm bảo file `KMEANS_01_ChatLuongKhongKhi.csv` nằm cùng thư mục với file `KMEANS_01_ChatLuongKhongKhi.ipynb` và bạn mở VS Code / Jupyter ngay tại thư mục `Nhom1`.
- **`NameError: name '...' is not defined`:**
  Xảy ra khi chạy cell ở phía dưới trước khi chạy các cell khởi tạo dữ liệu. Hãy chạy lại **Mục 0** và **Mục 3** (hoặc chọn **Run All**).
- **Lệnh `python` báo lỗi trên Windows (mở Microsoft Store):**
  Thử thay `python` bằng `py` (ví dụ `py -m pip install ...`), hoặc tắt App Execution Aliases cho `python.exe` trong *Windows Settings → Apps → Advanced app settings → App execution aliases*.
