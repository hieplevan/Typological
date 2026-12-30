# tiny-aya-base: pilot (chạy 2026-12-29)

**Phạm vi:** 24 ngôn ngữ đích, 50 câu FLORES đo BPC (bit/byte UTF-8), 30 câu dịch, seed 42.
Pool 16 adapter = 10 donor + 6 adapter của ngôn ngữ đích. **Không so ngang trực tiếp với `Qwen_2.5_3B`** (160 tiếng, pool 17/31).

| File | Nội dung |
|---|---|
| `notebooks/pilot_all_h_tiny_aya.ipynb` | Lần chạy đánh giá thật, đủ output |
| `notebooks/h_train_31_adapters_tiny_aya.ipynb` | Code train adapter. Không lưu output đầy đủ của lần train |
| `results/` | CSV, hình, `run_meta.json`, `sheet_ket_qua.csv`; file `*_w05.csv` là ma trận nguồn đơn w=0.5 (phân tích thăm dò) |

**Giới hạn:** chưa có pool 31. Kết quả chưa được phân tích.
Mã H trong tên file là mã cũ (H1–H5), không phải H1–H4 của kế hoạch viết lại ngày 30/12.
