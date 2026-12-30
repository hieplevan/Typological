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

## H3, H4, C0.1 đo bổ sung (30/12)

Mã H ở mục này là của kế hoạch viết lại ngày 30/12. Luật: `docs/h3_h4_c01_spec.md`. File: `results/h3_4_c01_per_lang.csv`, `results/h3_4_c01_summary.csv`. Code: cell cuối notebook pilot (thêm sau lần chạy, nên không kèm output).

Pilot: 24 ngôn ngữ đích, 10 nguồn, 50 câu, BPC theo byte; hiệu BPC âm nghĩa là vế đầu tốt hơn. CI 90% bootstrap theo cụm chữ viết. δ = 0.005 (đề xuất).

Merge: ΔW = Σ wᵢ·ΔWᵢ (trung bình có trọng số của nhiều LoRA). Best single: một adapter tốt nhất, chọn trên dev.

| Phép so | tiny-aya |
|---|---|
| C0.1 URIEL − Uniform | -0.0022 [-0.0033; +0.0008] |
| C0.1 URIEL − Random | -0.0058 [-0.0080; -0.0007] |
| H3 Top-5 − Uniform (all) | -0.0014 [-0.0022; +0.0008] |
| H3 Top-5 − Uniform (all), cùng ‖ΔW‖ | -0.0132 [-0.0163; -0.0050] |
| H3 Top-5 − Random top-5, cùng ‖ΔW‖ | -0.0054 [-0.0073; -0.0010] |
| H4 Merge top-5 − Best single (w=1) | -0.0128 [-0.0150; -0.0064] |
| H4 Merge top-5 − Best single, cùng ‖ΔW‖ (báo thêm) | +0.0663 [+0.0305; +0.0812] |

Nhãn (đã chốt 2026-12-30): **H3 Chưa kết luận** (chênh gốc nhỏ hơn δ, không có gì để giải thích) · **H4 Bác bỏ ở w=1** (sau Norm Matching (cùng ‖ΔW‖) thì đảo chiều).
