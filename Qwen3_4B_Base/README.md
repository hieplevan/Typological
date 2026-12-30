# Qwen3-4B-Base: pilot (chạy 2026-12-28)

**Phạm vi:** 24 ngôn ngữ đích, 50 câu FLORES đo BPC (bit/byte UTF-8), 30 câu dịch, seed 42.
Pool 16 adapter = 10 donor + 6 adapter của ngôn ngữ đích. **Không so ngang trực tiếp với `Qwen_2.5_3B`** (160 tiếng, pool 17/31).

| Thư mục (cùng tên với Qwen_2.5_3B) | Mã trong Sheet |
|---|---|
| 01_Giai_Doan_1_Hien_Tuong | C0 (TC1, TC2, TC3), P0 |
| H1_Trong_So_URIEL_va_NLU_NLG | H1, và H3 (dịch hai chiều) |
| H3_Khong_Gian_SVD_va_SDR | H2 |
| H5_Rao_Can_Chu_Viet_BPE | H4.1, H4.2 |
| H7_Tai_Nguyen_va_Mo_Rong | H4.1 (hồi quy có biến tài nguyên) |
| H6_Bien_Do_Norm_va_Huong | H5 |

Không có `H2_Tranh_Chap_Neuron_MLP` và `H4_Dut_Gay_6_Tang_Cuoi_CKA` vì pilot không chạy.

**Notebook:** `notebooks/pilot-all-h_qwen3-4b.ipynb` là lần chạy thật, đủ output. Notebook trong từng thư mục H được
**trích** từ nó (cell cấu hình và thư viện chung + cell của phần đó, giữ output); chưa chạy thử riêng.

**Giới hạn đã biết:** bản dịch cắt ở 96 token (ảnh hưởng H3); chuyển tự H4.2 mới có 3/11 tiếng Ấn;
chưa có pool 31. `sheet_ket_qua.csv` và `run_meta.json` nằm ở `results/`.

## H3, H4, C0.1 đo bổ sung (30/12)

Mã H ở mục này là của kế hoạch viết lại ngày 30/12. Luật: `docs/h3_h4_c01_spec.md`. File: `results/h3_4_c01_per_lang.csv`, `results/h3_4_c01_summary.csv`. Code: cell cuối notebook pilot (thêm sau lần chạy, nên không kèm output).

Pilot: 24 ngôn ngữ đích, 10 nguồn, 50 câu, BPC theo byte; hiệu BPC âm nghĩa là vế đầu tốt hơn. CI 90% bootstrap theo cụm chữ viết. δ = 0.005 (đề xuất).

Merge: ΔW = Σ wᵢ·ΔWᵢ (trung bình có trọng số của nhiều LoRA). Best single: một adapter tốt nhất, chọn trên dev.

| Phép so | Qwen3-4B |
|---|---|
| C0.1 URIEL − Uniform | -0.0001 [-0.0012; +0.0012] |
| C0.1 URIEL − Random | -0.0042 [-0.0053; -0.0007] |
| H3 Top-5 − Uniform (all) | +0.0002 [-0.0008; +0.0011] |
| H3 Top-5 − Uniform (all), cùng ‖ΔW‖ | -0.0045 [-0.0065; -0.0037] |
| H3 Top-5 − Random top-5, cùng ‖ΔW‖ | -0.0038 [-0.0047; -0.0012] |
| H4 Merge top-5 − Best single (w=1) | -0.0064 [-0.0078; -0.0027] |
| H4 Merge top-5 − Best single, cùng ‖ΔW‖ (báo thêm) | +0.0193 [+0.0154; +0.0220] |

Nhãn (đã chốt 2026-12-30): **H3 Chưa kết luận** (chênh gốc nhỏ hơn δ, không có gì để giải thích) · **H4 Bác bỏ ở w=1** (sau Norm Matching (cùng ‖ΔW‖) thì đảo chiều).
