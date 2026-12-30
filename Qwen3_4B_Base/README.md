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
