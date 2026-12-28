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

<div class="textbook-objectives" markdown="1">
**Mục tiêu học tập**

- Giải thích sự khác biệt giữa ắc quy chì–axit thường (SLI) và ắc quy EFB (Enhanced Flooded Battery) trên xe trang bị i-Stop.
- Biết cách dùng đồng hồ vạn năng để kiểm tra sức khỏe ắc quy lúc nghỉ (OCV), sụt áp lúc đề và điện áp sạc từ máy phát điện.
- Xác định vị trí bình Varta Silver Dynamic EFB Q85 (`70Ah`), cảm biến dòng điện trên cọc âm, hộp cầu chì và hộp PCM/ECU (`fig05`).
</div>

## Bài toán mở đầu

Mỗi khi dừng đèn đỏ, tính năng i-Stop tự tắt động cơ nhưng điều hòa, đèn chiếu sáng, camera hành trình và màn hình giải trí vẫn chạy liên tục nhờ ắc quy — sau đó chỉ trong tích tắc máy lại phải đề nổ lần nữa.

**Câu hỏi:** Nếu thay tạm một bình ắc quy nước/khô thông thường cùng kích thước thay vì bình chuẩn **EFB Q85**, xe có đề nổ được lúc mới lắp không, và chuyện gì sẽ xảy ra sau vài tháng?

## Trực giác và Khám phá

Ắc quy khởi động thường (SLI) giỏi cung cấp dòng đề rất lớn trong 1–2 giây rồi được máy phát sạc đầy lại ngay. Nó **không chịu tốt các chu kỳ xả sâu lặp đi lặp lại** (micro-cycling).

Ắc quy **EFB (như Varta Silver Dynamic EFB Q85 / 115D23L 70Ah)** được thiết kế bản cực dày hơn và có lớp màng polyester giữ vật liệu hoạt tính không bong rụng khi sạc/xả liên tục. Ngoài ra, trên cọc âm của CX-5 có gắn **cảm biến dòng điện (Battery Current Sensor)** giúp ECU ước lượng trạng thái sạc (`SOC`) để quyết định có kích hoạt i-Stop hay không.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-battery-check.jpg" alt="Kỹ thuật viên đo điện áp ắc quy 12V ô tô" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Đo kiểm điện áp ắc quy 12V bằng đồng hồ vạn năng để đánh giá trạng thái sạc (SOC) và hệ thống sạc máy phát. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Auto_mechanic_checking_old_car_battery_voltage.jpg" target="_blank" rel="noopener">Shixart1985 · CC BY 2.0</a>)</figcaption>
</figure>

## Định nghĩa và Kết quả chính

<div class="textbook-definition" markdown="1">
**Định nghĩa 1 (Bảng điện áp chẩn đoán ắc quy 12V bằng multimeter):**

| Trạng thái đo (tham khảo) | Điện áp DC | Diễn giải kỹ thuật |
| :--- | :---: | :--- |
| Nghỉ qua đêm (tắt máy $\ge 8$ giờ) | khoảng $12.6$–$12.7\ \text{V}$ | Đầy sạc (SOC $\approx 100\%$) |
| Nghỉ qua đêm | khoảng $12.2$–$12.4\ \text{V}$ | Trung bình / nên theo dõi hoặc sạc bổ sung |
| Nghỉ qua đêm | dưới $12.0\ \text{V}$ | Yếu rõ hoặc xả sâu kéo dài |
| Ngay lúc đề máy (min voltage) | $\ge 9.6\ \text{V}$ (lý tưởng $> 10.2\ \text{V}$) | Khởi động khỏe; dưới $9.6\ \text{V}$ cần test CCA |
| Đang nổ máy (bật đèn/điều hòa) | khoảng $13.5$–$14.5\ \text{V}$ | Máy phát đang sạc ổn định |
</div>

## Ví dụ minh họa và Tính toán

<div class="textbook-example" markdown="1">
**Ví dụ 1 (Năng lượng sử dụng khi dừng đèn đỏ i-Stop):** Giả sử xe dừng đèn đỏ $t = 60\ \text{s}$ và hệ thống phụ tải (quạt gió, đèn pha LED, màn hình, ECU) tiêu thụ trung bình $I = 25\ \text{A}$ ở điện áp $V = 12.2\ \text{V}$. Tính dung lượng điện tích (Ah) và năng lượng (Wh) rút khỏi bình Varta Q85 70Ah trong một lần dừng.

**Lời giải:**

$$
\Delta Q = I \cdot t = 25\ \text{A} \times \frac{60}{3600}\ \text{h} \approx 0.417\ \text{Ah}
$$

$$
E = V \cdot \Delta Q = 12.2 \times 0.417 \approx 5.08\ \text{Wh}
$$

Mỗi lần dừng chỉ tốn khoảng $0.6\%$ dung lượng danh định $70\ \text{Ah}$, nhưng nếu kẹt xe dừng 30 nhịp liên tiếp cộng thêm dòng đề lớn hàng chục lần mỗi ngày, bản cực bình thường sẽ nhanh chóng bị sulfat hóa và suy giảm nội trở (CCA).
</div>

## Ứng dụng

Trên ảnh thực tế khoang máy bên lái ([Lab 1 – `fig05`]({{ site.baseurl }}/vi/chapter05/lab-cx5-engine-bay-inspection/#fig05)):

- **Kiểm tra ngày lắp & mắt thần (`S.O.C Indicator`):** Bình Varta Silver Dynamic EFB Q85 được ghi ngày thay `21-11-26` (21/11/2026) — rất thuận tiện để theo dõi tuổi thọ 2.5–4 năm.
- **Lưu ý sau khi thay bình ắc quy mới trên Mazda:** Cần chạy đúng quy trình reset `BATT_DAY` / khởi tạo lại cảm biến dòng (`i-Stop initialization`) nếu đèn i-Stop nhấp nháy vàng để xe cập nhật đúng dung lượng bình mới.
- **Hộp cầu chì & rơ-le (`fig05`, số 3):** Luôn đọc sơ đồ in mặt dưới nắp hộp cầu chì trước khi rút bất kỳ cầu chì nào; thay đúng trị số ampe (không thay lớn hơn).

## Bài tập và mở rộng

### Bậc 1: Tính toán cơ bản
Nếu camera hành trình chế độ đỗ xe (parking mode) tiêu thụ dòng rò $I = 0.25\ \text{A}$, sau $t = 24$ giờ đậu xe thì tổng điện lượng bị tiêu thụ là bao nhiêu Ah (chiếm bao nhiêu % bình $70\ \text{Ah}$)?

<details markdown="1">
<summary>Xem đáp án</summary>
$\Delta Q = 0.25 \times 24 = 6.0\ \text{Ah}$, chiếm $6.0/70 \approx 8.6\%$ dung lượng danh định (chưa tính hiệu suất xả thực tế). Nếu để xe 4–5 ngày liên tiếp không chạy, lượng điện hao hụt sẽ khá lớn.
</details>

### Bậc 2: Hiểu khái niệm
Mắt thần (`S.O.C Indicator`) trên nắp ắc quy chỉ đo được tình trạng của **một ngăn (cell)** hay cả 6 ngăn bên trong bình?

<details markdown="1">
<summary>Xem đáp án</summary>
Mắt thần chỉ phản ánh tỷ trọng dung dịch điện phân của **1 ngăn đơn lẻ** nơi gắn ống thủy tinh. Vì vậy mắt thần vẫn có thể báo xanh ngay cả khi một ngăn khác bị chập hoặc suy giảm CCA — muốn chắc chắn vẫn phải đo tải hoặc dùng máy test CCA.
</details>

### Bậc 3: Phân tích và Chứng minh
Vì sao một ắc quy có điện áp nghỉ vẫn đạt $12.4\ \text{V}$ nhưng vẫn đề máy rất yếu hoặc mất i-Stop?

<details markdown="1">
<summary>Xem đáp án</summary>
Khi bản cực lão hóa/sulfat hóa, **nội trở $R_{\text{int}}$** của bình tăng cao. Lúc đo không tải bằng đồng hồ (dòng gần bằng $0$), điện áp vẫn tiệm cận sức điện động $E$. Nhưng khi đề máy với dòng $I \approx 250$–$400\ \text{A}$, độ sụt áp $I \cdot R_{\text{int}}$ tăng vọt khiến điện áp đầu cọc sụp mạnh xuống dưới ngưỡng nuôi ECU và mô-tơ đề.
</details>

### Bậc 4: So sánh và Tư duy phản biện
So sánh giải pháp dùng bình **Varta Q85 EFB 70Ah** với việc nâng cấp lên bình AGM hoặc chọn bình GS thường.

<details markdown="1">
<summary>Xem đáp án</summary>
Bình thường (non-EFB) rẻ hơn nhưng tuổi thọ tụt nhanh và hay báo lỗi i-Stop trên xe Mazda. Bình AGM chịu xả sâu tốt hơn nữa nhưng chi phí cao và vốn nhạy cảm hơn với nhiệt độ cao trong khoang máy (nhiều hãng khuyên chỉ lắp AGM ở cốp/ghế sau hoặc nơi thoáng mát). Vì vậy **EFB Q85** là lựa chọn cân bằng chuẩn OEM tối ưu cho khoang máy CX-5.
</details>

### Bậc 5: Khám phá mở rộng
Dùng đồng hồ vạn năng đo và ghi lại 3 giá trị thực tế trên xe của bạn: (1) điện áp nghỉ trước khi nổ máy buổi sáng, (2) điện áp sụt thấp nhất lúc bấm nút Start, (3) điện áp sạc khi bật đèn pha + điều hòa.

<div class="content-box summary-box textbook-block" markdown="1">
**Tóm tắt**

- Xe có i-Stop cần bình chuẩn **EFB** (như Varta Q85 70Ah) để chịu chu kỳ sạc/xả lặp lại liên tục.
- Điện áp không tải chỉ là điều kiện cần; hãy kết hợp đo sụt áp lúc đề và kiểm tra nội trở/CCA khi bình trên 2 năm tuổi.
- Theo dõi chặt độ sạch cọc bình, mắt thần và hộp cầu chì khoang máy khi bảo dưỡng 6 tháng/lần.
</div>
