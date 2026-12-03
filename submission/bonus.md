# Bài tập về nhà 2

Tôi thay điểm bất định bằng âm của độ sáng V trung bình mỗi khung, nên phần xếp hạng ưu tiên ảnh tối hơn. Hai cách cùng có 27 suất, 30% mẫu nền ngẫu nhiên, seed 0 và trần 4 khung mỗi phiên.

| Hàng chờ | Khung | Phiên | Khung thuộc phiên tối | Phiên tối | Nhiều nhất mỗi phiên |
|---|---|---|---|---|---|
| K · bất định M0 | 27 | 13 | 8 | 4 | 4 |
| Ưu tiên độ tối | 27 | 12 | 21 | 7 | 4 |

Hàng chờ theo độ sáng bao phủ 7 phiên tối, so với 4 phiên tối của K. Cách chọn này dành nhiều suất hơn cho khung rất tối, kể cả khung có thể chỉ chứa nền. Kết quả đo độ phủ lấy từ ảnh và mã phiên. Muốn so tác động lên recall cần gán nhãn hàng chờ thử nghiệm và đánh giá một A/B khác theo cùng giao thức.
