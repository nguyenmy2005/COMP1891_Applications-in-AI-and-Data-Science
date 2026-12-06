# Hướng dẫn sử dụng bộ notebook COMP1891

## Tệp quan trọng

- `notebooks/01_Section_A_Data_Analysis.ipynb`: A1–A3. Tự đọc `Property.csv`, thống kê, xử lý lỗi dữ liệu, bảng before/after, biểu đồ.
- `notebooks/02_Section_B_Machine_Learning.ipynb`: B1–B4. Linear Regression, kNN, SVM, K-means, PCA, t-SNE.
- `notebooks/03_Section_C_Facial_Expressions.ipynb`: C1 hướng dẫn phương pháp; C2 chạy mô hình nhận diện biểu cảm, upload thử ảnh và xử lý nhiều ảnh; C2 extension hướng dẫn viết.
- `notebooks/04_Section_D_AI_Ethics.ipynb`: khung nghiên cứu LSEPI.
- `notebooks/05_Section_E_Conclusion_Reflection.ipynb`: khung viết kết luận và phản ánh.
- `notebooks/00_Combined_Coursework.ipynb`: notebook gộp dùng cho **hình thức nộp cuối cùng yêu cầu một `.ipynb` duy nhất**.
- `data/Property.csv`: bộ dữ liệu gốc đã đính kèm trong yêu cầu.

## Cách chạy trên máy tính

1. Giải nén ZIP; mở thư mục `COMP1891_Notebook_Kit` trong VS Code/JupyterLab.
2. Cài thư viện: `python -m pip install -r requirements.txt`.
3. Mở notebook, chọn kernel Python, chạy các cell theo thứ tự từ đầu đến cuối.
4. Bảng và hình sinh ra trong `outputs/`.

## Cách chạy trên Google Colab

1. Mở Google Colab → File → Upload notebook → chọn notebook cần dùng.
2. Section A/B: Chạy cell đầu tiên và upload `Property.csv` khi được yêu cầu (Colab không tự truy cập các file kèm ZIP trên máy).
3. Section C: Chạy cell setup và installation. Để **tự upload và thử một ảnh**, đổi `RUN_UPLOAD_TEST = False` thành `True`, chạy cell, chọn file PNG/JPG, sau đó chạy cell `C2d — LIVE TEST`. Mô hình pretrained được tải qua mạng ở lần dùng đầu tiên.
4. Nếu muốn thử toàn bộ ảnh, đổi `RUN_UPLOAD_EMPLOYEES = True` để upload ZIP ảnh Employees. Tương tự `RUN_UPLOAD_EXPRESSIONS = True` để upload 6 ảnh tham chiếu, đặt tên Surprised/Angry/Happy/Sad/Frightful/Neutral. Sau khi upload, đổi biến về `False` và chạy các cell còn lại.
5. Section C nhận diện khuôn mặt từ ảnh. Nếu không phát hiện khuôn mặt, cell ghi nhận lỗi chứ không coi đó là Neutral.

## Dữ liệu ảnh còn thiếu

File coursework quy định có thư mục `Employees` với 46 ảnh PNG, nhưng **không có thư mục này trong các file đã tải lên**. Bộ notebook không tự tạo hoặc sử dụng ảnh nhân viên giả. Thư mục `data/Employees/` và `data/Expressions/` là nơi nạp ảnh do người dùng cung cấp. Template `data/employee_labels_template.csv` chỉ có header; phải có ground-truth nhãn thực tế mới tính được accuracy/false-neutral.

## Kiểm tra đã thực hiện

- Notebook A và B: đã chạy đầy đủ, không lỗi, trên `Property.csv` gốc.
- Notebook C: đã kiểm tra cú pháp và đường đi qua các bước bằng backend giả lập phục vụ unit test. **Chưa xác minh suy luận thật của DeepFace** vì chưa có ảnh Employees và trọng số mô hình tải từ Internet.
- Không có số liệu đánh giá nhận diện biểu cảm được tự bịa.

## Lưu ý học thuật

- Bài phải được thực hiện cá nhân, đánh dấu ẩn danh; không để tên/mã sinh viên trong tài liệu nộp.
- Báo cáo PDF khoảng 3.000 từ; nộp một notebook IPYNB và mọi tệp dữ liệu trong ZIP cùng báo cáo.
- Kết luận trong báo cáo phải trích xuất từ các cell đã chạy.
- `Rating` mất cân bằng rất mạnh, nên phải giải thích hạn chế trong phân loại.
- Biểu cảm khuôn mặt **không phải** thước đo trực tiếp của căng thẳng, sức khỏe tâm thần hay năng suất lao động.
