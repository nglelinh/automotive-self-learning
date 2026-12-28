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

<div class="textbook-objectives" markdown="1">
**Mục tiêu học tập**

- Thiết lập được lịch trình bảo dưỡng dài hạn cho mốc **85.000–100.000 km** dựa trên hiện trạng thực tế xe.
- Phân định rạch ròi hạng mục nào **nên tự làm tại nhà (DIY)** và hạng mục nào **nên giao cho gara/hãng có cầu nâng và máy chuyên dụng**.
- Áp dụng tệp `automotive_lab/maintenance_log_template.csv` như một cơ sở dữ liệu theo dõi tuổi thọ phụ tùng xe.
</div>

## Bài toán mở đầu

Giữ một chiếc xe bền bỉ sau mốc 85.000 km không có nghĩa là thay càng nhiều phụ tùng càng tốt, cũng không phải đợi hỏng mới sửa. Chìa khóa là **dữ liệu theo dõi đúng hạn** và biết chọn đúng việc tự làm so với việc thuê thợ chuyên nghiệp.

**Câu hỏi:** Khi nhận một báo giá bảo dưỡng mốc lớn từ gara gồm 10 hạng mục, làm sao để ưu tiên rõ nhóm **An toàn / Cấp bách**, nhóm **Theo dõi / Chủ động làm sau**, và nhóm **Có thể tự vệ sinh ở nhà**?

## Trực giác và Khám phá

Tư duy kỹ thuật giúp chia việc theo **Chi phí sai số (Cost of Failure)** và **Yêu cầu thiết bị chuyên dụng**:

- Rủi ro thấp, dễ đảo ngược, không cần cầu nâng (lọc gió, nước rửa kính, vệ sinh khoang khô, đo ắc quy, log OBD-II, kiểm tra áp suất lốp) $\to$ **DIY tại nhà**.
- Liên quan an toàn trực tiếp, xả khí hệ thống áp suất cao hoặc cần căn chỉnh chính xác (thay dầu phanh xả gió 4 bánh, thay má phanh sau EPB nếu chưa quen, chỉnh góc đặt bánh xe, thay dầu hộp số tự động ATF, kiểm tra bugi/dây curoa, xử lý gầm sâu) $\to$ **Gara uy tín / Hãng**.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch06-engine-bay-skyactiv.jpg" alt="Khoang động cơ Mazda Skyactiv-G" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Tổng quan khoang động cơ Mazda Skyactiv-G để đối chiếu các hạng mục kiểm tra định kỳ (lọc gió, dầu phanh, ắc quy, nước làm mát). (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:2015_Mazda_MX-5_ND_2.0_SKYACTIV-G_160_i-ELOOP_Motorraum.jpg" target="_blank" rel="noopener">Kickaffe (Mario von Berg) · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Định nghĩa và Kết quả chính

<div class="textbook-definition" markdown="1">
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
</div>

## Ví dụ minh họa và Tính toán

<div class="textbook-example" markdown="1">
**Ví dụ 1 (Ước lượng kế hoạch chi tiêu bảo dưỡng theo km):** Giả sử xe đi trung bình $15000\ \text{km/năm}$, bạn đang ở mốc $85200\ \text{km}$ vào cuối tháng 12/2026. Hãy tính thời điểm dự kiến chạm mốc $100000\ \text{km}$ và mốc cần kiểm tra ắc quy định kỳ 2 năm sau ngày lắp `21-11-26`.

**Lời giải:**

Số km còn lại đến mốc `100.000 km`:

$$
\Delta s = 100000 - 85200 = 14800\ \text{km} \implies t \approx \frac{14800}{15000} \approx 0.99\ \text{năm}
$$

Như vậy khoảng **tháng 12/2027** xe sẽ chạm mốc `100.000 km` (rất phù hợp để lên kế hoạch kiểm tra tổng thể bugi, dây curoa, lọc gió, nước làm mát, dầu phanh và kiểm tra kỹ cao su càng dưới/lòng dè hốc bánh). Bình ắc quy Varta Q85 sẽ chạm mốc kiểm tra CCA chuyên sâu khoảng **tháng 11/2028**.
</div>

## Ứng dụng

Sử dụng tệp [`automotive_lab/maintenance_log_template.csv`]({{ site.baseurl }}/automotive_lab/maintenance_log_template.csv) kết hợp [`automotive_lab/checklist_cx5_2018.md`]({{ site.baseurl }}/automotive_lab/checklist_cx5_2018.md) để lưu lịch sử xe bằng Git ngay trong repo này. Lợi ích lớn nhất: mỗi khi có báo giá sửa chữa từ gara, bạn có thể `grep` hoặc mở file CSV kiểm tra chính xác phụ tùng đó mới thay bao nhiêu km và còn bảo hành hay không.

## Bài tập và mở rộng

### Bậc 1: Tính toán cơ bản
Nếu xe chạy `18.000 km/năm`, mất khoảng bao nhiêu tháng để đi từ `85.200 km` đến mốc `100.000 km`?

<details markdown="1">
<summary>Xem đáp án</summary>
Tốc độ là $1500\ \text{km/tháng}$. Vậy $14800 / 1500 \approx 9.9$ tháng (khoảng 10 tháng).
</details>

### Bậc 2: Hiểu khái niệm
Nêu 3 thông tin tối thiểu phải ghi cho mỗi dòng trong nhật ký bảo dưỡng xe (`CSV`).

<details markdown="1">
<summary>Xem đáp án</summary>
Ngày thực hiện (`date`), số công-tơ-mét (`odometer_km`) và mã/loại vật tư hoặc công việc cụ thể (`parts_or_fluid`, `action_done`). Thêm chi phí và đơn vị thực hiện giúp theo dõi tài chính và bảo hành dễ dàng.
</details>

### Bậc 3: Phân tích và Chứng minh
Vì sao việc thay dầu hộp số tự động đúng loại chuẩn hãng (như Mazda ATF FZ) quan trọng hơn việc chọn nhớt máy "gần giống thông số"?

<details markdown="1">
<summary>Xem đáp án</summary>
Dầu hộp số tự động không chỉ bôi trơn mà còn là **môi chất thủy lực** truyền lực và điều tiết ma sát lá côn ướt trong van thân hộp số (valve body). Hệ số ma sát sai lệch hoặc độ nhớt không tương thích dễ gây giật số, trượt côn và hỏng sớm bộ biến mô/solenoid.
</details>

### Bậc 4: So sánh và Tư duy phản biện
Phân tích chiến lược thay thế **phòng ngừa định kỳ** (preventive) so với **theo dõi tình trạng thực tế** (condition-based) đối với cao su lòng dè hốc bánh bị rách nhẹ so với dây curoa tổng bị nứt sâu.

<details markdown="1">
<summary>Xem đáp án</summary>
Tấm ốp lòng dè hốc bánh có chi phí sai số thấp — nếu rách nhẹ vẫn có thể theo dõi hoặc gia cố/thay sau (condition-based). Ngược lại, dây curoa tổng đứt giữa đường làm mất sạc ắc quy, mất bơm nước (nếu cùng dẫn động) và nằm đường nguy hiểm, nên phải thay **phòng ngừa** ngay khi thấy dấu hiệu nứt rãnh hoặc tới hạn km.
</details>

### Bậc 5: Khám phá mở rộng
Cập nhật 3 dòng dữ liệu mới nhất vào `automotive_lab/maintenance_log_template.csv` (lần thay nhớt gần nhất, tình trạng 4 lốp Toyo/lốp hiện tại, và baseline log OBD-II của Tuần 6), sau đó `git commit` ngay trong repo của bạn.

<div class="content-box summary-box textbook-block" markdown="1">
**Tóm tắt**

- Quản lý xe mốc 85.000–100.000 km dựa trên dữ liệu (`CSV`), phân loại rõ **DIY vs Gara** và ưu tiên an toàn trước thẩm mỹ.
- Kết hợp 12 tuần lý thuyết với bộ ảnh đối chứng Lab 1–2 giúp bạn chủ động đọc hiểu xe và làm việc hiệu quả hơn với gara.
</div>
