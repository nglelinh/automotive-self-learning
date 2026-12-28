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

## Tình huống thực tế

Khi mở nắp ca-pô một chiếc Mazda CX-5, bạn thấy luồng không khí từ bên trái xe (bên lái) đi qua một chiếc hộp nhựa vuông, ngang qua một cảm biến nhỏ có 2 con vít, chui vào ống cao su ruột gà rồi mới rẽ vào thân máy. Nếu ống cao su ruột gà bị rách một khe hở nhỏ **sau cảm biến MAF**, động cơ sẽ phản ứng ra sao?

**Câu hỏi:** Tại sao khe hở nhỏ nằm *trước* cảm biến MAF ít gây lỗi hơn rất nhiều so với khe hở nằm *sau* cảm biến MAF?

## Hình ảnh thực tế & Giải thích nhanh

Máy tính động cơ (`PCM/ECU`) giống như một bếp trưởng điều chỉnh tỷ lệ hòa khí lý tưởng (tỷ lệ khối lượng không khí trên nhiên liệu khoảng 14.7 : 1 đối với xăng tiêu chuẩn). Cảm biến **MAF (Mass Air Flow)** là chiếc cân duy nhất đo xem có bao nhiêu gam không khí đi vào bếp mỗi giây (\dot{m}_air, đơn vị g/s).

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

## Các bộ phận & Cách hoạt động

**Vì sao tỷ số nén cao lại tiết kiệm xăng?**

Động cơ nén hỗn hợp không khí và xăng càng chặt trước khi bugi đánh lửa thì khi cháy sinh ra càng nhiều lực đẩy piston, tức cùng một lượng xăng xe đi được xa hơn. Tuy nhiên, nén quá chặt cũng dễ khiến xăng tự bốc cháy sớm (gây tiếng gõ máy/kích nổ) nếu khí thải nóng còn sót lại — đó là lý do Skyactiv-G dùng cổ xả 4-2-1 để thoát khí nóng nhanh hơn.

**Cấu trúc đường nạp & đánh lửa trên Mazda CX-5:**

- **Hộp lọc gió động cơ:** Chứa phần tử lọc giấy xếp nếp; tháo nhanh bằng 2 lẫy cài kim loại.
- **Cảm biến MAF (`PE01`):** Đo khối lượng không khí nạp theo nguyên lý dây/màng nóng (hot-wire). Rất nhạy với dầu thừa và bụi bám.
- **Ống ruột gà (air intake bellows):** Cho phép động cơ dao động tự do trên chân máy thủy lực mà không kéo gãy hộp lọc gió cố định trên khung xe.
- **Bướm ga điện tử (Electronic Throttle Body):** Điều chỉnh tiết diện đường khí theo tín hiệu từ bàn đạp ga và ECU.
- **Cổ góp hút 4 nhánh & 4 bô-bin độc lập (Coil-on-Plug):** Phân phối khí vào 4 xi-lanh và nâng điện áp 12V lên hàng chục kV cấp cho bugi.

## Dấu hiệu nhận biết & Lưu ý chăm sóc

Khi đối chiếu trực tiếp trên khoang máy (xem [Lab 1 – `fig08` và `fig09`]({{ site.baseurl }}/vi/chapter05/lab-cx5-engine-bay-inspection/#fig08)):

- **Lọc gió sạch giúp MAF bền:** Mỗi tháng kiểm tra lọc gió; thổi bụi ngược chiều đi của gió (từ mặt sạch ra mặt bẩn).
- **Vệ sinh MAF đúng hóa chất:** Chỉ xịt bằng chai **MAF Sensor Cleaner** bay hơi nhanh, tuyệt đối không dùng RP7, xăng thơm hay tăm bông quệt trực tiếp lên phần tử cảm biến.
- **Không tự đẩy cánh bướm ga điện tử bằng tay** khi xe chưa ngắt cọc âm, tránh lệch mô-tơ bước dẫn đến lỗi òa ga cầm chừng.

<div class="content-box summary-box" markdown="1">
**Điểm cần nhớ**

- Tỷ số nén cao giúp Skyactiv-G nâng hiệu suất nhiệt \eta_Otto, đi kèm thiết kế cổ xả chống kích nổ và cách nhiệt tốt.
- Mọi khe hở khí *sau* cảm biến MAF đều gây sai lệch tỷ lệ hòa khí.
- Bảo vệ cảm biến MAF bằng lọc gió sạch và hóa chất chuyên dụng là thói quen tiết kiệm và hiệu quả nhất ở nhóm động cơ xăng.
</div>
