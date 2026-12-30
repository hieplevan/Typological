# h3_h4_c01: đo bổ sung H3, H4, C0.1 (luật viết trước khi chạy cell này)

Đã thấy kết quả pilot cũ; luật dưới đây viết trước khi có số của cell mới. δ = 0.005 BPC (đề xuất; BPC pilot tính theo byte).
Đơn vị: ngôn ngữ đích. CI 90% bootstrap theo cụm chữ viết. Weight đều cho mọi top-k (không lẫn cách chia weight). Người dùng chốt nhãn.

- **C0.1** (mọi đích có dữ liệu FLORES; bundle pilot hiện chỉ có 24, muốn hơn phải build với `FULL_DATA=True`): `TIPA − Uniform` và `TIPA − Random` (trung bình 10 lần bốc 5 nguồn).
  Ủng hộ: cận dưới CI > −δ ở cả hai. Bác bỏ: cận trên CI < −δ ở cả hai. Còn lại: Chưa kết luận.
- **H3** (24 đích): top-5 URIEL và Uniform (mọi nguồn), ở norm gốc và ở cùng norm (= norm TIPA); 10 top-5 ngẫu nhiên cùng norm.
  `gap = Top5 − Uniform`. Nếu |mean gap gốc| < δ: Chưa kết luận (không có chênh lệch để giải thích).
  `D = s·gap_cùng_norm − 0.5·s·gap_gốc`, s = dấu của mean gap gốc.
  Ủng hộ: |gap cùng norm| < 0.5·|gap gốc|, tức cận trên CI(D) < 0 **và** cận trên CI(−s·gap_cùng_norm − 0.5·s·gap_gốc) < 0
  (sửa sau review, trước khi chạy: chênh lệch đảo dấu không được tính là "mất"). Bác bỏ: cận dưới CI(D) > 0 **và** cận trên CI(Top5@norm − Random@norm) < 0. Còn lại: Chưa kết luận.
- **H4** (24 đích): chấm từng nguồn đơn trên **dev**, chọn nguồn đơn tốt nhất và top-5; đo trên **devtest**.
  `D = BPC(gộp top-5) − BPC(nguồn đơn tốt nhất)`. Ủng hộ: cận dưới CI > 0 và mean ≥ δ. Bác bỏ: cận trên CI < δ. Còn lại: Chưa kết luận.
  Báo thêm, không gán nhãn: top-2, và top-5 chỉnh cùng norm với nguồn đơn.

Đầu ra: `h3_4_c01_per_lang.csv`, `h3_4_c01_summary.csv`.
