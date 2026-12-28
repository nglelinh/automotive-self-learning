---
layout: post
title: "Hệ thống nhiên liệu phun xăng trực tiếp (GDI) & Bơm cao áp HPFP"
short_title: "01.2. Phun trực tiếp GDI & HPFP"
subtitle: "Nhận diện bơm xăng cao áp Denso phía sau thân máy và nguyên tắc an toàn áp suất dư"
lesson_order: 2
global_order: 3
week: "Tuần 3"
duration: "2.5 giờ"
level: "Trung cấp"
lang: vi
permalink: /vi/chapter01/fuel-system-hpfp-gdi/
pair: /en/chapter01/fuel-system-hpfp-gdi/
chapter: '01'
order: 2
categories:
- chapter01
lesson_type: required
---

## Tình huống thực tế

Khi nhìn sát vách ngăn khoang động cơ bên lái của chiếc CX-5 (`fig01`, số 3), bạn thấy một cụm kim loại có bọc xốp cách âm, giắc điện màu xám phía trên và một ống nhiên liệu có lẫy khóa màu xanh lá bên dưới. Khi máy nổ không tải, đứng gần đó bạn sẽ nghe tiếng "tách tách" đều đặn khá rõ.

**Câu hỏi:** Tiếng "tách tách" nhỏ đó thường đến từ đâu — và tại sao tuyệt đối không được bấm tháo lẫy màu xanh lá chỉ để "ngó thử bên trong"?

## Hình ảnh thực tế & Giải thích nhanh

Động cơ phun xăng trực tiếp (GDI) bơm xăng **thẳng vào buồng đốt** ở cuối kỳ nén, khi áp suất không khí trong xi-lanh đã rất cao. Muốn thắng được áp suất đó và xé tia xăng thành sương siêu mịn, bơm xăng điện dưới bình (áp thấp khoảng 3–4 bar) là không đủ.

Vì vậy, ở cuối trục cam phía bên lái, hãng bố trí thêm một **bơm piston cao áp dẫn động cơ khí (HPFP — High-Pressure Fuel Pump)** của Denso để nén xăng lên hàng chục đến hàng trăm bar. Tiếng "tách tách" bạn nghe chính là van điều khiển lưu lượng (spill valve) đóng mở theo từng nhịp cam — hoàn toàn bình thường trên động cơ GDI.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-fuel-rail.jpg" alt="Thanh chia xăng và kim phun nhiên liệu động cơ xăng" style="max-height:460px;width:auto;margin:0 auto;display:block;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Thanh chia xăng (fuel rail) và cụm kim phun nhiên liệu gắn trên động cơ xăng. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Multi-point_Gasoline_fuel_injection_rail.jpg" target="_blank" rel="noopener">Flickr user storem · CC BY-SA 2.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch01-common-rail-injector.jpg" alt="Kim phun nhiên liệu cao áp Bosch" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Kim phun nhiên liệu cao áp (common-rail / phun trực tiếp) — tham khảo cấu tạo thân thép, đầu phun lỗ nhỏ và giắc điện điều khiển. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Bosch_common_rail_injector_(cropped).JPG" target="_blank" rel="noopener">Panoha · CC BY-SA 3.0</a>)</figcaption>
</figure>

## Các bộ phận & Cách hoạt động

**Hai tầng áp suất của hệ thống GDI:**

- **Đường áp thấp (Low-Pressure Side):** Từ bình xăng dưới ghế sau lên khoang máy qua ống mềm có **khớp nối nhanh màu xanh lá** (`fig01`, số 4).
- **Bơm cao áp (HPFP):** Nén xăng bằng cam cơ khí và điều tiết bằng van điện từ giắc xám (`fig01`, số 3) trước khi đi qua ống thép cứng vào thanh rail và kim phun trong buồng đốt.

<div class="content-box note-box" markdown="1">
**Cảnh báo áp suất dư GDI**

- Ngay cả sau khi tắt máy, cả đường ống thấp áp và thanh rail cao áp vẫn giữ áp suất dư đủ để phun sương xăng vào mặt hoặc gây cháy nếu gần nguồn nhiệt.
- Quy trình kỹ thuật chuẩn luôn yêu cầu **rút cầu chì/rơ-le bơm xăng, nổ máy cho tự tắt hoặc xả áp đúng hướng dẫn hãng** trước khi tháo bất kỳ khớp nối nhiên liệu nào. Với người tự học tại nhà, **chỉ kiểm tra trực quan (mùi xăng, độ ẩm rò rỉ), không tháo khớp xanh lá**.
</div>

## Dấu hiệu nhận biết & Lưu ý chăm sóc

- **Vì sao xe GDI dễ tích muội trên xu-páp nạp sau 80.000–100.000 km?** Do xăng không còn phun rửa lên mặt lưng xu-páp nạp như PFI, trong khi hơi dầu từ hệ thống thông hơi cacte (PCV) vẫn đi qua đó. Dấu hiệu thường gặp là hơi hụt ga nhẹ khi máy nguội hoặc rung nhẹ lúc dừng đèn đỏ.
- **Cách chăm sóc thực tế tại nhà:** Đổ xăng ở trạm uy tín (RON 95 đúng khuyến nghị tỷ số nén cao), thay nhớt đúng hạn để giảm bay hơi dầu cacte, và cân nhắc kiểm tra vệ sinh họng nạp / bắn trấu xu-páp tại gara chuyên ở các mốc lớn (80.000–120.000 km) nếu có dấu hiệu đóng muội rõ.

<div class="content-box summary-box" markdown="1">
**Điểm cần nhớ**

- Cụm `fig01` (số 3) trên Mazda CX-5 là **bơm xăng cao áp GDI (Denso HPFP)**, phát tiếng gõ nhẹ đặc trưng khi hoạt động.
- Đường nhiên liệu có khớp xanh lá và thanh rail cao áp luôn yêu cầu an toàn xả áp; tại nhà chỉ kiểm tra rò rỉ trực quan.
- Kết hợp xăng RON 95 sạch và thay nhớt đúng kỳ giúp hạn chế hơi dầu tích muội trên động cơ GDI.
</div>
