# Báo cáo Day 14 — Phạm Anh Tuấn — 2A202603232

- Mã học viên dùng với `--student`: `2A202603232`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

- Tham số tôi nghĩ giảm công sửa nhiều nhất: `score_thr` (kết hợp `min_points` ở mức vừa phải).
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Quan sát 3 ảnh BEV và camera trong `d14_2A202603232/png_A/` (`s02f45`, `s03f12`, `s05f04`), cấu hình gốc (`score_thr=0.1`, `min_points=0`) sinh ra rất nhiều box thừa (tổng 95 box trên 3 frame: 46 + 22 + 27). Phần lớn box thừa là cụm điểm ở bụi cây, dải hoa, hàng rào và tường công trình bị nhận nhầm thành Car, Cyclist hoặc Pedestrian (rõ nhất ở `s02f45` với 46 box và `s05f04` dọc dải phân cách). Việc nâng `score_thr` (khoảng 0.3–0.4) sẽ lọc mạnh các dự đoán độ tin cậy thấp này; tuy nhiên không nên tăng quá cao vì theo công thức `0.3·xóa + 1.0·thêm + 0.5·sửa`, làm sót 1 vật thể thật (1.0) đắt hơn gấp 3 lần giữ nhầm 1 box thừa (0.3).

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | | | | |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out: ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603232/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm/tăng ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603232/frames_B.txt --config d14_2A202603232/best_config.json --gt d14_2A202603232/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- ...
