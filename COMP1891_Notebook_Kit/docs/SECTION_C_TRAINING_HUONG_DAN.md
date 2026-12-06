# Section C — Hướng dẫn training mô hình CNN (COMP1891)

## Điểm mới
Bản trước dùng **DeepFace pretrained**. Bản cập nhật `03_Section_C_Facial_Expressions.ipynb` nay huấn luyện **CNN mới** bằng ảnh FER2013 có nhãn, sau đó đánh giá và thử nghiệm upload ảnh. Bản DeepFace cũ được giữ trong `07_Section_C_Pretrained_DeepFace_OPTIONAL.ipynb` để so sánh, không tính là training mới.

## Dataset
- Nguồn: https://www.kaggle.com/datasets/msambare/fer2013
- Kaggle chứa ảnh thực, **không được đóng gói trong ZIP** này; notebook có cell tải tự động bằng `kagglehub` trong môi trường có Internet.
- Nếu Kaggle yêu cầu đăng nhập hoặc chấp thuận điều khoản: tải từ trang Kaggle rồi đổi `DATA_SOURCE='upload_zip'` (Google Colab) hoặc `DATA_SOURCE='local'` (đã giải nén).
- 7 lớp gốc: angry, disgust, fear, happy, neutral, sad, surprise. Chỉ giữ 6 lớp phù hợp coursework; loại `disgust`, chuyển `fear` thành Frightful, `surprise` thành Surprised.
- Mặc định giới hạn `MAX_TRAIN_PER_CLASS=1000` và `MAX_TEST_PER_CLASS=250` để chạy nhanh. Đổi về None để thử toàn bộ dữ liệu. Thời gian phụ thuộc GPU/CPU.
- Tập Employees (46 ảnh) là dữ liệu riêng của đề trên Moodle; **chưa được cung cấp** trong cuộc trò chuyện, cần upload theo hướng dẫn notebook.
- `Expressions` là 6 ảnh tham chiếu tự chọn; **không thể dùng 6 ảnh để train CNN đủ tin cậy**. Notebook cung cấp so sánh cosine embedding theo 6 reference (phương pháp minh họa) bên cạnh kết quả CNN.

## Thứ tự chạy trên Colab
1. Mở `03_Section_C_Facial_Expressions.ipynb` trong Google Colab, chọn GPU nếu có.
2. Chạy C0 để kiểm tra môi trường.
3. Chạy C1 để Kaggle tải FER2013. Nếu thất bại, dùng `DATA_SOURCE='upload_zip'`.
4. Chạy C2 để kiểm tra class distribution và phân tập train/validation/test.
5. Chạy C3 để huấn luyện mô hình CNN 6 lớp và lưu `.pt`.
6. Chạy C4 để in Accuracy/Macro F1 và confusion matrix trên test (chỉ chạy sau training).
7. Đổi `UPLOAD_SINGLE_PHOTOS=True` trong C5, upload JPG/PNG rồi chạy thử nhận diện.
8. Đổi `UPLOAD_EXPRESSIONS=True` và `UPLOAD_EMPLOYEES=True` trong C6 khi đã có ảnh hợp lệ.
9. Nếu có nhãn chuẩn độc lập cho Employees, nộp `employee_labels.csv` để đo đúng/sai và trường hợp nhầm Neutral (C7).
10. Đổi `EXPORT_RESULTS_ZIP=True` để xuất model và kết quả.

## Phân biệt tính chất mô hình
- **Face detection:** Haar Cascade xác định vị trí vùng mặt.
- **Facial expression classification:** CNN huấn luyện mới dự đoán lớp biểu cảm từ vùng mặt xám 48×48.
- **Prototype matching:** So sánh đặc trưng CNN của một ảnh Employees với 6 ảnh tham chiếu Expressions. Phương pháp này có tính minh họa do mỗi lớp chỉ có một ảnh.
- Không dùng biểu cảm để suy ra tình trạng sức khỏe tâm thần hoặc năng suất lao động.

## Tệp đầu ra sau khi chạy
- `expression_cnn_6classes.pt` — trọng số đã học.
- `C_metrics.json`, `C_train_validation_test_counts.csv`.
- `C_training_history.csv`, `C_training_curves.png`, `C_confusion_matrix.png`.
- `C_uploaded_photo_predictions.csv`, `C_employee_predictions.csv` nếu cung cấp ảnh.

## Lưu ý đánh giá
Không có ảnh FER2013 được phân phối trong ZIP vì bộ dữ liệu thuộc nguồn bên thứ ba và cần người dùng tải trực tiếp. Không có metrics hoặc weights được bịa sẵn: thực nghiệm chỉ sinh đầu ra khi người học chạy notebook trên dataset thật.
