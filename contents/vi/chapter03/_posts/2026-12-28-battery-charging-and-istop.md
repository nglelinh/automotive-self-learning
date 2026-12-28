---
layout: post
title: "Hệ thống điện 12V, Ắc quy Varta Q85 EFB & i-Stop"
short_title: "03.1. Điện 12V, EFB & i-Stop"
subtitle: "Hiểu vì sao xe có i-Stop cần ắc quy EFB, cách đọc điện áp nghỉ và kiểm tra máy phát điện"
lesson_order: 1
global_order: 5
week: "Tuần 5"
duration: "3 giờ"
level: "Cơ bản – Trung cấp"
lang: vi
permalink: /vi/chapter03/battery-charging-and-istop/
pair: /en/chapter03/battery-charging-and-istop/
chapter: '03'
order: 1
categories:
- chapter03
lesson_type: required
---

## Tình huống thực tế

Mỗi khi dừng đèn đỏ, tính năng i-Stop tự tắt động cơ nhưng điều hòa, đèn chiếu sáng, camera hành trình và màn hình giải trí vẫn chạy liên tục nhờ ắc quy — sau đó chỉ trong tích tắc máy lại phải đề nổ lần nữa.

**Câu hỏi:** Nếu thay tạm một bình ắc quy nước/khô thông thường cùng kích thước thay vì bình chuẩn **EFB Q85**, xe có đề nổ được lúc mới lắp không, và chuyện gì sẽ xảy ra sau vài tháng?

## Hình ảnh thực tế & Giải thích nhanh

Ắc quy khởi động thường (SLI) giỏi cung cấp dòng đề rất lớn trong 1–2 giây rồi được máy phát sạc đầy lại ngay. Nó **không chịu tốt các chu kỳ xả sâu lặp đi lặp lại** (micro-cycling).

Ắc quy **EFB (như Varta Silver Dynamic EFB Q85 / 115D23L 70Ah)** được thiết kế bản cực dày hơn và có lớp màng polyester giữ vật liệu hoạt tính không bong rụng khi sạc/xả liên tục. Ngoài ra, trên cọc âm của CX-5 có gắn **cảm biến dòng điện (Battery Current Sensor)** giúp ECU ước lượng trạng thái sạc (`SOC`) để quyết định có kích hoạt i-Stop hay không.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-battery-check.jpg" alt="Kỹ thuật viên đo điện áp ắc quy 12V ô tô" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Đo kiểm điện áp ắc quy 12V bằng đồng hồ vạn năng để đánh giá trạng thái sạc (SOC) và hệ thống sạc máy phát. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Auto_mechanic_checking_old_car_battery_voltage.jpg" target="_blank" rel="noopener">Shixart1985 · CC BY 2.0</a>)</figcaption>
</figure>

## Các bộ phận & Cách hoạt động

**Bảng điện áp chẩn đoán ắc quy 12V bằng multimeter:**

| Trạng thái đo (tham khảo) | Điện áp DC | Diễn giải kỹ thuật |
| :--- | :---: | :--- |
| Nghỉ qua đêm (tắt máy ≥ 8 giờ) | khoảng 12.6–12.7 V | Đầy sạc (SOC ≈ 100%) |
| Nghỉ qua đêm | khoảng 12.2–12.4 V | Trung bình / nên theo dõi hoặc sạc bổ sung |
| Nghỉ qua đêm | dưới 12.0 V | Yếu rõ hoặc xả sâu kéo dài |
| Ngay lúc đề máy (min voltage) | ≥ 9.6 V (lý tưởng > 10.2 V) | Khởi động khỏe; dưới 9.6 V cần test CCA |
| Đang nổ máy (bật đèn/điều hòa) | khoảng 13.5–14.5 V | Máy phát đang sạc ổn định |

## Dấu hiệu nhận biết & Lưu ý chăm sóc

Trên ảnh thực tế khoang máy bên lái ([Lab 1 – `fig05`]({{ site.baseurl }}/vi/chapter05/lab-cx5-engine-bay-inspection/#fig05)):

- **Kiểm tra ngày lắp & mắt thần (`S.O.C Indicator`):** Bình Varta Silver Dynamic EFB Q85 được ghi ngày thay `21-11-26` (21/11/2026) — rất thuận tiện để theo dõi tuổi thọ 2.5–4 năm.
- **Lưu ý sau khi thay bình ắc quy mới trên Mazda:** Cần chạy đúng quy trình reset `BATT_DAY` / khởi tạo lại cảm biến dòng (`i-Stop initialization`) nếu đèn i-Stop nhấp nháy vàng để xe cập nhật đúng dung lượng bình mới.
- **Hộp cầu chì & rơ-le (`fig05`, số 3):** Luôn đọc sơ đồ in mặt dưới nắp hộp cầu chì trước khi rút bất kỳ cầu chì nào; thay đúng trị số ampe (không thay lớn hơn).

<div class="content-box summary-box" markdown="1">
**Điểm cần nhớ**

- Xe có i-Stop cần bình chuẩn **EFB** (như Varta Q85 70Ah) để chịu chu kỳ sạc/xả lặp lại liên tục.
- Điện áp không tải chỉ là điều kiện cần; hãy kết hợp đo sụt áp lúc đề và kiểm tra nội trở/CCA khi bình trên 2 năm tuổi.
- Theo dõi chặt độ sạch cọc bình, mắt thần và hộp cầu chì khoang máy khi bảo dưỡng 6 tháng/lần.
</div>
