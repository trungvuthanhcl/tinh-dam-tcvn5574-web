# Tính Toán Khả Năng Chịu Lực Dầm BTCT — TCVN 5574:2018

Ứng dụng web tính toán và kiểm tra khả năng chịu lực dầm bê tông cốt thép theo tiêu chuẩn quốc gia **TCVN 5574:2018** (*Thiết kế kết cấu bê tông và bê tông cốt thép*), chạy hoàn toàn trên trình duyệt.

## Tính năng chính
- **Vật liệu theo TCVN 5574:2018 (Bảng 7, 10, 13):** Bê tông nặng `B15–B60` (có hệ số điều kiện làm việc $\gamma_b$), cốt thép dọc và cốt đai `CB240-T`, `CB300-T`, `CB300-V`, `CB400-V`, `CB500-V` (tải trọng ngắn hạn / dài hạn).
- **Kiểm tra khả năng chịu uốn $M_{ult}$ (Mục 8.1.2):** Hỗ trợ tiết diện chữ nhật và chữ T (cánh trong vùng nén), cốt thép đơn và cốt thép kép (tối đa 2 lớp mỗi miền), kiểm tra $\xi \le \xi_R$ và hàm lượng $\mu \ge \mu_{\min}$.
- **Kiểm tra khả năng chịu cắt $Q_{ult}$ (Mục 8.1.3):** Kiểm tra điều kiện nén vỡ dải bê tông $Q \le 0.3 R_b b h_0$, tối ưu hình chiếu vết nứt nghiêng $c \in [h_0, 2h_0]$ để xác định $Q_{ult} = \min(Q_{b,\max}, Q_b + Q_{sw})$, kiểm tra $q_{sw} \ge 0.25 R_{bt} b$ và bước cốt đai cấu tạo (Mục 10.3.4).
- **Chế độ thiết kế cốt thép:** Tự động tính $A_{s,\text{yc}}$, $A'_{s,\text{yc}}$, đề xuất các phương án bố trí thanh thép và bước cốt đai, hỗ trợ áp dụng 1 chạm sang chế độ Kiểm tra.
- **Trực quan hóa SVG thời gian thực:** Vẽ mặt cắt ngang dầm tỷ lệ thực, vùng nén $x$, biểu đồ ứng suất quy đổi và đồ thị đường cong chịu cắt $Q(c) = Q_b(c) + Q_{sw}(c)$.
- **Xuất thuyết minh PDF (A4), lưu/mở tệp JSON** và hỗ trợ nhúng `<iframe>` (`?embed=1` hoặc `?embed=compact`).

## Triển khai trên GitHub Pages
1. Bật **Settings → Pages → Build and deployment → Source: Deploy from a branch (`main` / `/root`)**.
2. Truy cập ứng dụng tại `https://<username>.github.io/<repo-name>/`.
