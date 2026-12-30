# Gemma-4-E4B: pilot (chạy 2026-12-29, sau khi sửa lỗi BOS)

**Phạm vi:** 24 ngôn ngữ đích, 50 câu FLORES đo BPC (bit/byte UTF-8), 30 câu dịch (tối đa 256 token), seed 42.
Pool 16 adapter = 10 donor + 6 adapter của ngôn ngữ đích. **Không so ngang trực tiếp với `Qwen_2.5_3B`** (160 tiếng, pool 17/31).

| File | Nội dung |
|---|---|
| `notebooks/pilot-all-h-gemma4.ipynb` | Lần chạy đánh giá thật, đủ output |
| `notebooks/h_train_adapters_gemma4_da_sua_BOS.ipynb` | Code train đã sửa BOS. Chưa có output của lần train lại |
| `notebooks/h_train_16_adapters_gemma4_ban_cu_chua_co_BOS.ipynb` | Lần train cũ (22/12), thiếu BOS. **Không phải** nguồn của số trong `results/` |
| `results/` | CSV, hình, `run_meta.json`, `sheet_ket_qua.csv` |

**Giới hạn:** chưa có pool 31; chuyển tự mới có 3/11 tiếng Ấn; chưa có ma trận nguồn đơn w=0.5.
Mã H trong tên file là mã cũ (H1–H5), không phải H1–H4 của kế hoạch viết lại ngày 30/12.
