# Báo cáo Day 14 — Phạm Anh Tuấn — 2A202603232

- Mã học viên dùng với `--student`: `2A202603232`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (kết hợp `min_points` ở mức vừa phải).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV và camera trong `d14_2A202603232/png_A/` (`s02f45`, `s03f12`, `s05f04`), cấu hình gốc (`score_thr=0.1`, `min_points=0`) sinh ra rất nhiều box thừa (tổng 95 box trên 3 frame: 46 + 22 + 27). Phần lớn box thừa là cụm điểm ở bụi cây, dải hoa, hàng rào và tường công trình bị nhận nhầm thành Car, Cyclist hoặc Pedestrian (rõ nhất ở `s02f45` với 46 box và `s05f04` dọc dải phân cách). Việc nâng `score_thr` (khoảng 0.3–0.4) sẽ lọc mạnh các dự đoán độ tin cậy thấp này; tuy nhiên không nên tăng quá cao vì theo công thức `0.3·xóa + 1.0·thêm + 0.5·sửa`, làm sót 1 vật thể thật (1.0) đắt hơn gấp 3 lần giữ nhầm 1 box thừa (0.3).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 60 | 4 | 3 | 23.5 |
| `best_config.json` | 25 | 6 | 2 | 14.5 |

- Tham số đã đổi trong `best_config.json`: `score_thr: 0.1 -> 0.4` (`min_points` giữ `0`; hai cấu hình `score_thr=0.4, min_points=0` và `score_thr=0.4, min_points=5` đều cho chi phí `14.5`).
- Kết quả leave-one-out:
  - `s02f45: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 6.5 (tốt nhất có thể 3.8)`
  - `s03f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 6.8 (tốt nhất có thể 3.4)`
  - `s05f04: cấu hình chọn {'score_thr': '0.4', 'min_points': '0'} → 4.6 (tốt nhất có thể 4.4)`
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: Chưa hoàn toàn ổn định trên cả 3 frame. Khi bỏ `s03f12`, hai frame còn lại (`s02f45` và `s05f04`) chọn `score_thr=0.5`, nhưng áp cấu hình này lên `s03f12` làm chi phí tăng vọt từ `3.4` lên `6.8` do làm rơi các xe thật có độ tin cậy `0.41–0.49`. Ngược lại, `score_thr=0.4` được chọn trên 2/3 lượt leave-one-out và cân bằng tốt hơn giữa giảm box thừa ở `s02f45` (`13.8 -> 6.5`) và giữ lại xe thật ở `s03f12` (`4.9 -> 3.4`), nên tôi vẫn chọn `score_thr=0.4` thay vì `0.5`.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603232/compare/s02f45.jpg)

- `scripts/pp_compare.py` báo giảm **38%** công sửa trên tập A (từ `23.5` xuống `14.5`; từng frame: `s02f45` `13.8 -> 6.5`, `s03f12` `4.9 -> 3.4`, `s05f04` `4.8 -> 4.6`).
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: Dự đoán **đúng** cả về tham số (`score_thr`) lẫn cơ chế đánh đổi. Nâng `score_thr` từ `0.1` lên `0.4` giúp giảm số box phải xóa từ `60` xuống `25` (tiết kiệm `35 × 0.3 = 10.5` điểm), đồng thời chỉ làm tăng số box bị sót thêm `2` hộp (`4 -> 6`, tốn thêm `2.0` điểm) và giảm số hộp cần sửa từ `3` xuống `2`. Nếu đẩy tiếp lên `0.5`, số hộp cần thêm vọt lên `11`, làm tổng chi phí tăng lại lên `15.0`.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603232/frames_B.txt --config d14_2A202603232/best_config.json --gt d14_2A202603232/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 85 | 6 | 2 | 32.5 |

- Loại box tốn công sửa nhất ở tập B: **Box thừa cần xóa** chiếm phần chi phí lớn nhất (`85 × 0.3 = 25.5`, tương đương `78.5%` tổng chi phí `32.5`), chủ yếu là dự đoán giả trên bụi cây, dải phân cách, tường công trình, xe máy dựng không người lái và 5 hộp nhận nhầm chính xe thu dữ liệu. Nhóm tốn công thứ hai là **box bị sót cần thêm** (`6 × 1.0 = 6.0`), gồm xe buýt đỏ cạnh xe ở `s02f00`, xe tải hộp/van bị lệch vị trí ở `s01f04`/`s01f46`, người đi bộ qua đường ở `s03f21` và xe máy có người lái phía sau ở `s04f20`/`s04f40`. Nhóm **cần sửa** (`2 × 0.5 = 1.0`) chủ yếu là đổi lớp `Car -> Truck` và chỉnh kích thước cho xe van chở hàng (`s01f46`, `s03f03`).

## 5. Giới hạn

- **Tập tune rất nhỏ (chỉ 3 frame)**: Cấu hình tối ưu nhạy với phân bố cảnh từng frame (kết quả leave-one-out dao động giữa `score_thr=0.4` và `0.5` tùy frame bị bỏ ra).
- **Lệch miền dữ liệu và bộ lớp của model KITTI**: Model pre-trained trên KITTI 64 tia không có lớp `Truck`/`Bus`, hay bỏ sót `Pedestrian`/`Cyclist` (như xe buýt ở `s02f00`, người đi bộ ở `s03f21`, xe máy ở `s04f20`/`s04f40`) và sinh nhiều báo động giả trên bụi cây/hàng rào trong cảnh đô thị VF.
- **Công thức chi phí là chỉ số quy ước, chưa phải thời gian thao tác thật**: Trọng số `0.3 / 1.0 / 0.5` giúp so sánh tương đối giữa các cấu hình trên cùng thước đo, chưa phản ánh trực tiếp số giây hay số click chuột khi người gán nhãn chỉnh cuboid trên CVAT.
