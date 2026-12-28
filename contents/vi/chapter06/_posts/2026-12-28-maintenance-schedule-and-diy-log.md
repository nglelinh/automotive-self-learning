---
layout: post
title: "Lịch bảo dưỡng 85.000–100.000 km & Nhật ký xe DIY"
short_title: "06. Lịch 85k+ km & Nhật ký DIY"
subtitle: "Ma trận quyết định Tự làm (DIY) vs Vào gara, checklist mốc lớn và quản lý dữ liệu bảo dưỡng"
lesson_order: 1
global_order: 11
week: "Tuần 12"
duration: "2.5 giờ"
level: "Tổng kết"
lang: vi
permalink: /vi/chapter06/maintenance-schedule-and-diy-log/
pair: /en/chapter06/maintenance-schedule-and-diy-log/
chapter: '06'
order: 1
categories:
- chapter06
lesson_type: required
---

## Tình huống thực tế

Giữ một chiếc xe bền bỉ sau mốc 85.000 km không có nghĩa là thay càng nhiều phụ tùng càng tốt, cũng không phải đợi hỏng mới sửa. Chìa khóa là **dữ liệu theo dõi đúng hạn** và biết chọn đúng việc tự làm so với việc thuê thợ chuyên nghiệp.

**Câu hỏi:** Khi nhận một báo giá bảo dưỡng mốc lớn từ gara gồm 10 hạng mục, làm sao để ưu tiên rõ nhóm **An toàn / Cấp bách**, nhóm **Theo dõi / Chủ động làm sau**, và nhóm **Có thể tự vệ sinh ở nhà**?

## Hình ảnh thực tế & Giải thích nhanh

Tư duy kỹ thuật giúp chia việc theo **Chi phí sai số (Cost of Failure)** và **Yêu cầu thiết bị chuyên dụng**:

- Rủi ro thấp, dễ đảo ngược, không cần cầu nâng (lọc gió, nước rửa kính, vệ sinh khoang khô, đo ắc quy, log OBD-II, kiểm tra áp suất lốp) → **DIY tại nhà**.
- Liên quan an toàn trực tiếp, xả khí hệ thống áp suất cao hoặc cần căn chỉnh chính xác (thay dầu phanh xả gió 4 bánh, thay má phanh sau EPB nếu chưa quen, chỉnh góc đặt bánh xe, thay dầu hộp số tự động ATF, kiểm tra bugi/dây curoa, xử lý gầm sâu) → **Gara uy tín / Hãng**.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch06-engine-bay-skyactiv.jpg" alt="Khoang động cơ Mazda Skyactiv-G" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Tổng quan khoang động cơ Mazda Skyactiv-G để đối chiếu các hạng mục kiểm tra định kỳ (lọc gió, dầu phanh, ắc quy, nước làm mát). (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:2015_Mazda_MX-5_ND_2.0_SKYACTIV-G_160_i-ELOOP_Motorraum.jpg" target="_blank" rel="noopener">Kickaffe (Mario von Berg) · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Các bộ phận & Cách hoạt động

**Bảng 1 — Ma trận tự làm (DIY) vs Gara cho Mazda CX-5 (85.000–100.000 km)**

| Hạng mục | Chu kỳ tham khảo | Nơi thực hiện | Ghi chú mốc xe hiện tại |
| :--- | :---: | :---: | :--- |
| Nhớt máy + lọc nhớt | 5.000–10.000 km / 6–12 tháng | Gara (hoặc DIY nếu có cầu/mễ) | Tự kiểm tra que thăm mỗi 2 tuần |
| Lọc gió động cơ & điều hòa | Kiểm tra mỗi tháng / thay 15k–20k km | **DIY** | Rất dễ làm, tiết kiệm & kiểm soát chất lượng |
| Cảm biến MAF (`PE01`) | Vệ sinh 10k–20k km | **DIY** | Dùng đúng `MAF Sensor Cleaner` |
| Ắc quy Varta Q85 EFB | Kiểm tra 6 tháng / tuổi thọ ~2.5–4 năm | **DIY theo dõi** | Đã thay mới ngày `21-11-26` |
| Cao su tăm-bông giảm xóc sau | Soi định kỳ mỗi 10k km | Gara thay | Đã thay mới ở mốc ~`85.000 km` |
| Dầu phanh DOT 3 | Mỗi 2–3 năm hoặc độ ẩm > 3% | Gara | Tự soi mực & màu trong bình `fig01` |
| Bugi iridium & Dây curoa tổng | Kiểm tra 80k–100k km | Gara | Tham khảo lịch sử đã thay chưa |
| Dầu hộp số tự động (ATF) | Cân nhắc kiểm tra/thay 60k–80k–100k km | Gara chuyên | Dùng đúng chuẩn dầu Mazda ATF FZ |
| Nước làm mát (FL22) | Kiểm tra mức định kỳ; thay mốc lớn | Gara | Đọc sổ tay bảo dưỡng hãng |
| Vệ sinh khoang khô & rửa gầm 40° | Mỗi 3–6 tháng | **DIY** | Làm đúng theo Lab 1 & Lab 2 |

## Dấu hiệu nhận biết & Lưu ý chăm sóc

Sử dụng tệp [`automotive_lab/maintenance_log_template.csv`]({{ site.baseurl }}/automotive_lab/maintenance_log_template.csv) kết hợp [`automotive_lab/checklist_cx5_2018.md`]({{ site.baseurl }}/automotive_lab/checklist_cx5_2018.md) để lưu lịch sử xe bằng Git ngay trong repo này. Lợi ích lớn nhất: mỗi khi có báo giá sửa chữa từ gara, bạn có thể `grep` hoặc mở file CSV kiểm tra chính xác phụ tùng đó mới thay bao nhiêu km và còn bảo hành hay không.

<div class="content-box summary-box" markdown="1">
**Điểm cần nhớ**

- Quản lý xe mốc 85.000–100.000 km dựa trên dữ liệu (`CSV`), phân loại rõ **DIY vs Gara** và ưu tiên an toàn trước thẩm mỹ.
- Kết hợp 12 tuần lý thuyết với bộ ảnh đối chứng Lab 1–2 giúp bạn chủ động đọc hiểu xe và làm việc hiệu quả hơn với gara.
</div>
