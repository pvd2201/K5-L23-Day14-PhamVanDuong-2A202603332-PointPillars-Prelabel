# Báo cáo Day 14 — Phạm Văn Dương — 2A202603332

- Mã học viên dùng với `--student`: `2A202603332`
- `seed_tag` trong `frames_A.txt`: `82ac3100fd`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

-Tham số tôi nghĩ giảm công sửa nhiều nhất: score_thr (tăng ngưỡng confidence).

-Vì: Qua quan sát ảnh BEV của tập A, tôi nhận thấy mô hình PointPillars dự đoán thừa khá nhiều bounding box, tức là có những box không tương ứng với đối tượng thực tế. Điều này làm tăng số lượng box cần xóa thủ công. Vì vậy, tôi dự đoán tăng score_thr sẽ loại bỏ một số dự đoán có độ tin cậy thấp, từ đó giảm số box thừa và giảm chi phí chỉnh sửa nhãn.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 54 | 5 | 6 | 24.2 |
| `best_config.json` | 12 | 7 | 6 | 13.6 |

- Tham số đã đổi trong `best_config.json`: `score_thr` 0.1 → 0.5 (`min_points` giữ 0; với `score_thr=0.5`, `min_points` 0/5/10 cho cùng chi phí 13.6)
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra):

  ```
  s01f28: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.5 (tốt nhất có thể 5.5)
  s03f46: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 5.8 (tốt nhất có thể 5.8)
  s04f29: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.3 (tốt nhất có thể 2.3)
  ```
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: 

Cấu hình score_thr = 0.5 cho kết quả khá ổn định trên cả 3 frame. Khi lần lượt bỏ một frame ra để kiểm tra, hai frame còn lại vẫn chọn cấu hình này và vẫn cho chi phí sửa thấp nhất trên frame bị bỏ ra.

Tôi chọn cấu hình này vì chi phí sửa giảm (từ 24.2 xuống 13.6 so với cấu hình gốc). Ngoài ra, thay đổi min_points từ 0 lên 5 hoặc 10 không làm chi phí thay đổi, nên tôi giữ min_points = 0.

Tuy nhiên, thử nghiệm mới chỉ thực hiện trên 3 frame và cũng chưa thử score_thr >= 0.6 nên chưa biết được cấu hình nào ổn định thực sự.

## 3. Trước/sau (bước 8)

![so sánh](../../d14_2A202603332/compare/s03f46.jpg)

- `scripts/pp_compare.py` báo giảm 44% công sửa trên tập A (24.2 → 13.6; s01f28 9.4 → 5.5, s03f46 10.7 → 5.8, s04f29 4.1 → 2.3).

- **Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa:**

  Dự đoán ở mục 1 đúng. Sau khi tăng `score_thr` từ 0.1 lên 0.5, số box thừa cần xóa giảm từ 54 xuống 12 (giảm 42 box). Tuy nhiên, số box bị sót tăng từ 5 lên 7, tức là cần bổ sung thêm 2 box. Số box cần sửa vẫn giữ nguyên là 6.

  Mặc dù phải thêm 2 box, nhưng chi phí tiết kiệm được từ việc xóa 42 box thừa lớn hơn nhiều. Cụ thể, giảm 42 box xóa giúp tiết kiệm 12.6 điểm chi phí, trong khi thêm 2 box chỉ làm tăng 2 điểm. Vì vậy, tổng chi phí vẫn giảm 10.6 điểm, từ 24.2 xuống 13.6.

  Số box cần sửa không thay đổi vì `score_thr` chỉ quyết định giữ hay loại bỏ box, chứ không cải thiện độ chính xác của vị trí và kích thước box.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_2A202603332/frames_B.txt --config d14_2A202603332/best_config.json --gt d14_2A202603332/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 53 | 8 | 14 | 30.9 |

Tổng 12 frame: `ref_B.json` có 122 box (Car 108, Cyclist 7, Pedestrian 3, Truck 3, Bus 2), `pred_B.json` có 167 box, khớp 114. Chi tiết theo lớp (trong 50 m):

| Lớp | Xóa | Thêm | Sửa |
|---|---:|---:|---:|
| Car | 36 | 1 | 9 (+1 Car → Truck) |
| Cyclist | 15 | 2 | 2 (+1 Cyclist → Pedestrian) |
| Pedestrian | 2 | 1 | 1 |
| Truck | – | 2 | – |
| Bus | – | 2 | – |

- Loại box tốn công sửa nhất ở tập B: Car. Car phải xóa 36 box (36 × 0.3 = 10.8), sửa 10 box gồm 1 box đổi lớp sang Truck (10 × 0.5 = 5.0) và thêm 1 box (1.0), tổng khoảng 16.8 trên 30.9, hơn một nửa chi phí. Phần lớn là box Car thừa model đoán ra. Ngoài ra, model KITTI không có lớp Truck và Bus nên 4 box Truck/Bus phải thêm hoàn toàn bằng tay (4 × 1.0 = 4.0).

## 5. Giới hạn

 Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật):

- Số lượng dữ liệu dùng để tune chỉ có 3 frame, nên kết quả có thể chưa đại diện cho toàn bộ dữ liệu LiDAR.

- score_thr = 0.5 là giá trị cao nhất trong các mức đã thử. Tôi chưa biết nếu tăng lên cao hơn thì kết quả có tiếp tục tốt hơn hay không.

- Model được huấn luyện trên KITTI nên chưa phù hợp hoàn toàn với dữ liệu VF. Model không có lớp Truck/Bus và chỉ tập trung quan sát phía trước, trong khi dữ liệu VF có nhiều hướng quan sát khác nhau.

- Chi phí chỉnh sửa được tính bằng công thức, chưa phản ánh chính xác thời gian thực tế mà tôi bỏ ra để sửa nhãn.

- Nhãn tham chiếu do một mình tôi thực hiện nên có thể vẫn còn sai sót hoặc chưa thật sự khách quan.
