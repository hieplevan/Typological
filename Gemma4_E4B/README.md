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

## H3, H4, C0.1 đo bổ sung (30/12)

Mã H ở mục này là của kế hoạch viết lại ngày 30/12. Luật: `docs/h3_h4_c01_spec.md`. File: `results/h3_4_c01_per_lang.csv`, `results/h3_4_c01_summary.csv`. Code: cell cuối notebook pilot (thêm sau lần chạy, nên không kèm output).

Pilot: 24 ngôn ngữ đích, 10 nguồn, 50 câu, BPC theo byte; hiệu BPC âm nghĩa là vế đầu tốt hơn. CI 90% bootstrap theo cụm chữ viết. δ = 0.005 (đề xuất).

Merge: ΔW = Σ wᵢ·ΔWᵢ (trung bình có trọng số của nhiều LoRA). Best single: một adapter tốt nhất, chọn trên dev.

| Phép so | Gemma-4 E4B |
|---|---|
| C0.1 URIEL − Uniform | +0.0015 [-0.0001; +0.0028] |
| C0.1 URIEL − Random | -0.0031 [-0.0039; -0.0007] |
| H3 Top-5 − Uniform (all) | +0.0019 [-0.0002; +0.0028] |
| H3 Top-5 − Uniform (all), cùng ‖ΔW‖ | -0.0137 [-0.0170; -0.0045] |
| H3 Top-5 − Random top-5, cùng ‖ΔW‖ | -0.0027 [-0.0035; -0.0006] |
| H4 Merge top-5 − Best single (w=1) | -0.0279 [-0.0338; -0.0142] |
| H4 Merge top-5 − Best single, cùng ‖ΔW‖ (báo thêm) | +0.0456 [+0.0199; +0.0560] |

Nhãn (đã chốt 2026-12-30): **H3 Chưa kết luận** (chênh gốc nhỏ hơn δ, không có gì để giải thích) · **H4 Bác bỏ ở w=1** (sau Norm Matching (cùng ‖ΔW‖) thì đảo chiều).
