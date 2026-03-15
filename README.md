# ĐỀ 11: Phân tích tai nạn giao thông

## Cấu trúc

- `Accident_Information.csv` – thông tin vụ tai nạn (địa điểm, thời tiết, đường xá, mức độ nghiêm trọng…)
- `Vehicle_Information.csv` – thông tin xe liên quan (nối theo Accident_Index)
- `phantich_tai_nan_giaothong.ipynb` – notebook thực hiện toàn bộ phân tích
- `requirements.txt` – thư viện Python

## Chạy

1. Cài thư viện: `pip install -r requirements.txt`
2. Mở Jupyter: `jupyter notebook phantich_tai_nan_giaothong.ipynb` hoặc mở file `.ipynb` trong VS Code/Cursor và chạy từng cell.

Trong notebook có biến `SAMPLE_ROWS = 200_000` để giới hạn dòng (chạy nhanh). Đặt `SAMPLE_ROWS = None` để dùng toàn bộ dữ liệu.

## Nội dung phân tích

| Phần | Nội dung |
|------|----------|
| 1. Tiền xử lý | Load 2 CSV, thay "NA" / "Data missing..." bằng NaN, điền missing (mode cho categorical, median cho số). |
| 2. Luật kết hợp | Apriori trên giỏ (Weather, Road_Surface, Road_Type, Accident_Severity), lọc luật có hệ quả là mức độ nghiêm trọng, xuất file Excel. |
| 3. Phân cụm | K-means (k=3) trên đặc trưng số + mã hóa thời tiết/đường/ánh sáng, so sánh với nhãn thật. |
| 4. Phân lớp | Random Forest dự đoán Accident_Severity từ thời tiết, đường, ánh sáng, số xe, số nạn nhân, tốc độ; báo cáo classification + confusion matrix. |
| 5. Hồi quy | Hồi quy tuyến tính: dự báo số vụ theo TimeIndex + AreaCode; vẽ chuỗi theo tháng (thực vs dự báo). |
| 6. OLAP | Pivot theo Local_Authority × Year × Weather; tổng hợp theo thời gian (năm, tháng, ngày trong tuần) và theo khu vực × thời tiết; biểu đồ top khu vực và theo thời tiết. |

Kết quả luật kết hợp được lưu tại `luat_ket_hop_tai_nan.xlsx` (sau khi chạy cell tương ứng).
