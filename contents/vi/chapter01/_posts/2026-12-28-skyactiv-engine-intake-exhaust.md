---
layout: post
title: "Động cơ Skyactiv-G, Đường nạp khí & Hệ thống xả"
short_title: "01.1. Skyactiv-G & Nạp–Xả"
subtitle: "Từ chu trình Otto, tỷ số nén cao đến đường đi thực tế của không khí qua MAF và bướm ga"
lesson_order: 1
global_order: 2
week: "Tuần 2"
duration: "3 giờ"
level: "Cơ bản – Trung cấp"
lang: vi
permalink: /vi/chapter01/skyactiv-engine-intake-exhaust/
pair: /en/chapter01/skyactiv-engine-intake-exhaust/
chapter: '01'
order: 1
categories:
- chapter01
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Mục tiêu học tập**

- Trình bày được mối liên hệ giữa tỷ số nén $r$, hiệu suất nhiệt lý thuyết $\eta_{\text{Otto}}$ và đặc điểm nổi bật của động cơ Skyactiv-G hút khí tự nhiên.
- Lần theo đúng chuỗi đường nạp khí trên CX-5: hộp lọc gió $\to$ cảm biến MAF (`PE01`) $\to$ ống cao su ruột gà $\to$ bướm ga điện tử $\to$ cổ góp hút 4 nhánh.
- Hiểu vai trò của 4 bô-bin đánh lửa, cảm biến oxy, tấm cách nhiệt cổ xả và bầu giảm thanh sau.
</div>

## Bài toán mở đầu

Khi mở nắp ca-pô một chiếc Mazda CX-5, bạn thấy luồng không khí từ bên trái xe (bên lái) đi qua một chiếc hộp nhựa vuông, ngang qua một cảm biến nhỏ có 2 con vít, chui vào ống cao su ruột gà rồi mới rẽ vào thân máy. Nếu ống cao su ruột gà bị rách một khe hở nhỏ **sau cảm biến MAF**, động cơ sẽ phản ứng ra sao?

**Câu hỏi:** Tại sao khe hở nhỏ nằm *trước* cảm biến MAF ít gây lỗi hơn rất nhiều so với khe hở nằm *sau* cảm biến MAF?

## Trực giác và Khám phá

Máy tính động cơ (`PCM/ECU`) giống như một bếp trưởng điều chỉnh tỷ lệ hòa khí lý tưởng (tỷ lệ khối lượng không khí trên nhiên liệu khoảng $14.7 : 1$ đối với xăng tiêu chuẩn). Cảm biến **MAF (Mass Air Flow)** là chiếc cân duy nhất đo xem có bao nhiêu gam không khí đi vào bếp mỗi giây ($\dot{m}_{\text{air}}$, đơn vị g/s).

- Nếu ống rò nằm **trước MAF**: không khí vẫn phải đi qua cân trước khi vào buồng đốt (chỉ mất khả năng lọc bụi).
- Nếu ống rò nằm **sau MAF** (*unmeasured air / vacuum leak*): một phần khí chui lén qua vết rách vào xi-lanh mà không hề được cân. Hậu quả là hỗn hợp bị nghèo xăng (lean), xe rung giật, tăng `STFT`/`LTFT` dương và có thể báo đèn Check Engine (`P0171`).

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-skyactiv-engine.jpg" alt="Động cơ Mazda Skyactiv-G 2.5L thực tế" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Động cơ Mazda Skyactiv-G 2.5L trưng bày mặt cắt: đường nạp, nắp quy-lát và cụm dẫn động phụ. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Geneva_MotorShow_2013_-_Mazda_Skyactiv-G2.5L_engine.jpg" target="_blank" rel="noopener">Clément Bucco-Lechat · CC BY-SA 3.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-throttle-body.jpg" alt="Cụm bướm ga ô tô thực tế" style="max-height:460px;width:auto;margin:0 auto;display:block;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Cụm bướm ga (throttle body) điều tiết lưu lượng khí nạp vào cổ góp hút theo tín hiệu bàn đạp ga và ECU. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Throttle_Body.jpg" target="_blank" rel="noopener">Musay16 · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Định nghĩa và Kết quả chính

<div class="textbook-theorem" markdown="1">
**Kết quả 1 (Hiệu suất nhiệt chu trình Otto lý tưởng):** Với tỷ số nén $r = V_{\max}/V_{\min}$ và hệ số đoạn nhiệt $\gamma = c_p / c_v \approx 1.4$ (không khí), hiệu suất nhiệt lý thuyết là:

$$
\eta_{\text{Otto}} = 1 - \frac{1}{r^{\gamma - 1}}
$$

Tăng tỷ số nén giúp sinh nhiều công cơ học hơn trên cùng một lượng nhiệt đốt cháy, nhưng đồng thời tăng nguy cơ kích nổ (knock) nếu khí thải nóng bị sót lại trong xi-lanh.
</div>

<div class="textbook-definition" markdown="1">
**Định nghĩa 1 (Cấu trúc đường nạp & đánh lửa trên Mazda CX-5):**

- **Hộp lọc gió động cơ:** Chứa phần tử lọc giấy xếp nếp; tháo nhanh bằng 2 lẫy cài kim loại.
- **Cảm biến MAF (`PE01`):** Đo khối lượng không khí nạp theo nguyên lý dây/màng nóng (hot-wire). Rất nhạy với dầu thừa và bụi bám.
- **Ống ruột gà (air intake bellows):** Cho phép động cơ dao động tự do trên chân máy thủy lực mà không kéo gãy hộp lọc gió cố định trên khung xe.
- **Bướm ga điện tử (Electronic Throttle Body):** Điều chỉnh tiết diện đường khí theo tín hiệu từ bàn đạp ga và ECU.
- **Cổ góp hút 4 nhánh & 4 bô-bin độc lập (Coil-on-Plug):** Phân phối khí vào 4 xi-lanh và nâng điện áp 12V lên hàng chục kV cấp cho bugi.
</div>

## Ví dụ minh họa và Tính toán

<div class="textbook-example" markdown="1">
**Ví dụ 1 (So sánh hiệu suất lý thuyết giữa $r = 10$ và $r = 13$):** Với $\gamma = 1.4$, hãy tính phần trăm chênh lệch hiệu suất lý thuyết khi nâng tỷ số nén từ động cơ xăng thông thường ($r = 10$) lên mức cao như Skyactiv-G ($r = 13$, tùy thị trường còn có bản $14:1$).

**Lời giải:**

$$
\eta_{10} = 1 - \frac{1}{10^{0.4}} \approx 1 - \frac{1}{2.512} \approx 60.2\%
$$

$$
\eta_{13} = 1 - \frac{1}{13^{0.4}} \approx 1 - \frac{1}{2.792} \approx 64.2\%
$$

Hiệu suất chu trình lý tưởng tăng khoảng $+4.0$ điểm phần trăm (giảm khoảng $6$–$7\%$ lượng nhiên liệu tương đối trên cùng công cơ học, trước khi trừ ma sát và tổn thất nhiệt thực tế).
</div>

## Ứng dụng

Khi đối chiếu trực tiếp trên khoang máy (xem [Lab 1 – `fig08` và `fig09`]({{ site.baseurl }}/vi/chapter05/lab-cx5-engine-bay-inspection/#fig08)):

- **Lọc gió sạch giúp MAF bền:** Mỗi tháng kiểm tra lọc gió; thổi bụi ngược chiều đi của gió (từ mặt sạch ra mặt bẩn).
- **Vệ sinh MAF đúng hóa chất:** Chỉ xịt bằng chai **MAF Sensor Cleaner** bay hơi nhanh, tuyệt đối không dùng RP7, xăng thơm hay tăm bông quệt trực tiếp lên phần tử cảm biến.
- **Không tự đẩy cánh bướm ga điện tử bằng tay** khi xe chưa ngắt cọc âm, tránh lệch mô-tơ bước dẫn đến lỗi òa ga cầm chừng.

## Bài tập và mở rộng

### Bậc 1: Tính toán cơ bản
Tính hiệu suất chu trình Otto lý tưởng cho $r = 14$ với $\gamma = 1.4$.

<details markdown="1">
<summary>Xem đáp án</summary>
$\eta_{14} = 1 - 14^{-0.4} \approx 1 - 0.348 \approx 65.2\%$.
</details>

### Bậc 2: Hiểu khái niệm
Ống thông hơi cacte (crankcase breather hose) gắn vào ống cao su ruột gà sau cảm biến MAF có tác dụng gì?

<details markdown="1">
<summary>Xem đáp án</summary>
Nó dẫn hơi dầu/khí sót từ nắp giàn cò quay trở lại buồng đốt để đốt cháy sạch thay vì xả thẳng ra môi trường, đồng thời là một trong những nguyên nhân lâu ngày làm bám lớp màng dầu mỏng lên mặt bướm ga điện tử.
</details>

### Bậc 3: Phân tích và Chứng minh
Vì sao Mazda thiết kế cổ góp xả dạng dài (4-2-1) đi kèm tấm cách nhiệt nhôm dày ở phía sau khoang động cơ (`fig10`, số 7)?

<details markdown="1">
<summary>Xem đáp án</summary>
Đường xả dài (4-2-1) giảm hiện tượng sóng áp suất khí thải của xi-lanh vừa xả dội ngược sang xi-lanh khác đang mở xu-páp, nhờ đó giảm khí nóng sót lại trong buồng đốt và cho phép nâng tỷ số nén mà ít bị kích nổ hơn. Tấm nhôm dập nổi ngăn bức xạ nhiệt từ cụm cổ xả nóng truyền vào vách ngăn khoang lái và các ống cao su lân cận.
</details>

### Bậc 4: So sánh và Tư duy phản biện
So sánh ưu và nhược điểm khi thay lọc gió động cơ giấy OEM bằng lọc gió thể thao tẩm dầu (oiled cotton filter) trên xe đi phố hàng ngày.

<details markdown="1">
<summary>Xem đáp án</summary>
Lọc tẩm dầu có thể giặt tái sử dụng và giảm nhẹ trở lực khí ở tua cao, nhưng nếu tẩm quá tay lượng dầu dư sẽ bay theo luồng khí bám vào dây nóng của cảm biến MAF gây sai số đọc và kéo giảm độ bền. Với xe chạy phố bền bỉ, lọc giấy OEM chuẩn vẫn là lựa chọn ổn định và an toàn nhất cho MAF.
</details>

### Bậc 5: Khám phá mở rộng
Mở nắp ca-pô khi xe nguội, dùng ngón tay lần theo luồng khí từ miệng hút trước đầu xe đến tận cổ góp nhựa 4 nhánh; kiểm tra các nếp gấp của ống cao su ruột gà xem có vết nứt chân chim nào không.

<div class="content-box summary-box textbook-block" markdown="1">
**Tóm tắt**

- Tỷ số nén cao giúp Skyactiv-G nâng hiệu suất nhiệt $\eta_{\text{Otto}}$, đi kèm thiết kế cổ xả chống kích nổ và cách nhiệt tốt.
- Mọi khe hở khí *sau* cảm biến MAF đều gây sai lệch tỷ lệ hòa khí.
- Bảo vệ cảm biến MAF bằng lọc gió sạch và hóa chất chuyên dụng là thói quen tiết kiệm và hiệu quả nhất ở nhóm động cơ xăng.
</div>
