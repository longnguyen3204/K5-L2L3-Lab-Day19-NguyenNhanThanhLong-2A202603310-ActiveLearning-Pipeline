# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** yolo26n.pt.
- **Bộ test:** 30 ảnh; 70 car, 6 truck, 9 pedestrian (85 box).
- **Chọn 20 ảnh vòng 0:** dùng python tools/al.py init --seed 42; công cụ trải ảnh qua các đoạn ghi và tránh chọn hai ảnh trong cùng đoạn cách nhau dưới 3 giây. Không ghi nhận đổi danh sách sau khi tạo.
- **Quy ước tự thêm:** N/A; áp dụng guideline trong docs/GUIDELINE.md.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.686 | 0.745 | 0.859 | 0.798 | 0.904 | 0.425 | 0.729 |
| round0 | 20 | 0.864 | 0.823 | 0.929 | 0.873 | 0.943 | 0.786 | 0.865 |
| round1 | 35 | 0.882 | 0.816 | 0.941 | 0.874 | 0.942 | 0.917 | 0.789 |
| round2 | 50 | 0.874 | 0.818 | 0.953 | 0.880 | 0.976 | 0.810 | 0.836 |

**AP50** đo chất lượng phát hiện ở IoU 0,50; **mAP50** là trung bình AP50 của các lớp có nhãn trong test.

## 3. Từng vòng active learning

| Vòng | Ảnh đã duyệt / ảnh được chọn | Box giữ / chỉnh / đổi lớp / thêm / xóa | ID bất định tiêu biểu và lý do |
|---|---:|---|---|
| round1 | 15/15 | 36 / 15 / 1 / 9 / 12 | d19_085.jpg — bất định 0.8955; 10 box dự đoán ở confidence ≥0.5. |
| round2 | 15/15 | 27 / 11 / 1 / 6 / 3 | d19_217.jpg — bất định 0.9351; 10 box dự đoán ở confidence ≥0.5. |

Đã train đến round2. selections/round3.txt có danh sách ảnh nhưng vòng 3 chưa được gán nhãn/train, nên không đưa vào kết quả.

## 4. Phân tích

- **So với baseline COCO:** mAP50 tăng từ 0.686 lên 0.874 ở round2 (+0.188). AP50 car tăng 0.904 → 0.976; truck 0.425 → 0.810; pedestrian 0.729 → 0.836.
- **Cải thiện:** truck tăng nhiều nhất so với baseline (+0.385), nhưng chỉ có 6 box test nên chỉ số nhạy với từng ví dụ. Car đạt AP50 cao nhất ở round2. Pedestrian vẫn có recall 0.667 và 3 FN; đây là lớp yếu hơn về khả năng tìm đủ đối tượng. Round2 giảm mAP50 0.008 so với round1, dù F1 tăng nhẹ 0.006.
- **Lỗi theo ID ảnh (round2, confidence ≥0,25 và IoU <0,50):** FN `truck` tại `d19_070.jpg`; giả thuyết: xe truck bị che khuất một phần hoặc hình dáng xe chuyên dụng khác các ví dụ model học được. FP `car` tại `d19_070.jpg` (confidence 0,49; box dự đoán xấp xỉ x=327–480, y=124–197); giả thuyết: model nhầm xe pickup/xe chuyên dụng với car hoặc box bị lệch. Cần xem preview để xác nhận nguyên nhân hình ảnh. Tổng metrics round2: FN car/truck/pedestrian = 0/1/3; FP = 13/3/2.
- **Ảnh model chọn so với round0:** round0 lấy 20 ảnh trải đều theo đoạn ghi bằng seed 42; round1/2 chọn tối đa 15 ảnh có điểm bất định cao, đồng thời lọc ảnh quá gần nhau hoặc gần trùng hình. Đây là hai cách chọn khác nhau, không phải phép so sánh ngẫu nhiên có kiểm soát.

## 5. Giới hạn

- Test chỉ có 30 ảnh từ ba đoạn ghi, nên chưa đại diện đầy đủ cho điều kiện đường, ánh sáng, mật độ giao thông và các biến thể xe/người. Chỉ số có thể thay đổi đáng kể khi gặp dữ liệu khác; đây là đánh giá trên test cố định của bài lab.
- Dừng ở round2 vì đây là vòng cuối đã train và nhập kết quả hiện có; round3 chưa hoàn thành. Nếu có thêm hai giờ, tiếp tục gán nhãn 15 ảnh trong selections/round3.txt, train round3 với cùng cấu hình, rồi so sánh trên cùng test và kiểm tra thủ công các FN/FP theo ID ảnh.