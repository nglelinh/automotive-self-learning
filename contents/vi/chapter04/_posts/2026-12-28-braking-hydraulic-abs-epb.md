---
layout: post
title: "Phanh thủy lực, Cụm điều khiển ABS/DSC & Phanh tay điện tử EPB"
short_title: "04.1. Phanh, ABS/DSC & EPB"
subtitle: "Định luật Pascal, phân biệt bình dầu bên lái và cụm ABS bên phụ, lưu ý bảo dưỡng heo dầu sau"
lesson_order: 1
global_order: 7
week: "Tuần 7"
duration: "3 giờ"
level: "Trung cấp"
lang: vi
permalink: /vi/chapter04/braking-hydraulic-abs-epb/
pair: /en/chapter04/braking-hydraulic-abs-epb/
chapter: '04'
order: 1
categories:
- chapter04
lesson_type: required
---

## Tình huống thực tế

Chân bạn chỉ nhấn một lực tương đối nhẹ lên bàn đạp phanh nhưng có thể kẹp chặt 4 đĩa thép để ghìm chiếc xe nặng hơn 1.5 tấn dừng lại êm ái. Nếu mở nắp ca-pô CX-5 (`fig10`), bạn lại thấy **bình dầu phanh nằm bên lái** còn **khối nhôm nhiều ống thép ABS/DSC lại nằm tít bên phụ** (`fig07`, số 2).

**Câu hỏi:** Hai cụm đó liên kết với nhau bằng gì, và vì sao tuyệt đối không được ép piston heo dầu phanh sau bằng kẹp chữ C khi thay má phanh nếu chưa kích hoạt chế độ bảo trì EPB?

## Hình ảnh thực tế & Giải thích nhanh

Chất lỏng không chịu nén truyền áp suất đều theo mọi hướng (định luật Pascal). Xy-lanh tổng dưới bình dầu phanh bên lái nhận lực từ chân đạp + bầu trợ lực chân không (tận dụng chân không cổ nạp), đẩy dầu qua các đường ống thép mảnh chạy dọc vách ngăn sang **cụm bơm/van điện từ ABS/DSC** bên phụ (`fig07`, số 2). Từ cụm ABS/DSC, dầu mới phân chia độc lập ra 4 ống phanh tới từng bánh xe (`fig02`, số 6; `fig04`, số 4).

Nhờ hệ thống van độc lập này, khi một bánh sắp khóa cứng lúc phanh gấp (cảm biến ABS đọc tốc độ bánh rơi về 0), cụm ABS sẽ nhấp nhả áp suất riêng bánh đó hàng chục lần mỗi giây để bạn vẫn đánh lái tránh chướng ngại vật được.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch04-disc-brake.jpg" alt="Cụm phanh đĩa và heo phanh ô tô" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Cụm phanh đĩa ô tô gồm đĩa phanh (rotor), heo phanh (caliper) và má phanh ép trực tiếp tạo lực ma sát. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:Disk_brake_dsc03682.jpg" target="_blank" rel="noopener">Wikimedia Commons · CC BY-SA 3.0</a>)</figcaption>
</figure>

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch04-abs-hcu.jpg" alt="Cụm bơm thủy lực ABS trên ô tô" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Cụm thủy lực ABS/DSC (Hydraulic Control Unit) với các ống dầu phanh kim loại chia tới từng bánh xe. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:ABS_HCU_April_2018.jpg" target="_blank" rel="noopener">Samf4u · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Các bộ phận & Cách hoạt động

**Khuếch đại lực thủy lực Pascal:**

Nếu xy-lanh tổng có đường kính d_1 (diện tích A_1) nhận lực F_1, và piston heo dầu có đường kính d_2 (diện tích A_2), áp suất dầu là không đổi (bỏ qua tổn thất):

<div class="content-box note-box" markdown="1">
**Lưu ý phanh tay điện tử (EPB) ở bánh sau**

- Các đời Mazda CX-5 từ thế hệ KF (2018) sử dụng mô-tơ điện gắn liền trên heo dầu phanh sau (`fig02`, số 6).
- Khi thay má phanh sau, **bắt buộc phải đưa xe về Maintenance Mode** (tổ hợp thao tác nút EPB + chân ga theo quy trình Mazda, hoặc qua máy chẩn đoán OBD-II) để mô-tơ tự thu trục vít về trong rồi mới đẩy piston lại. Cố dùng kẹp ép trực tiếp sẽ làm vỡ trục vít và hỏng mô-tơ EPB.
</div>

## Dấu hiệu nhận biết & Lưu ý chăm sóc

- **Kiểm tra an toàn khi rửa gầm (`fig02` & `fig04`):** Không xịt vòi áp lực cao sát vào giắc điện mô-tơ EPB phía sau heo phanh hoặc ống dầu phanh cao su mềm.
- **Kiểm tra trực quan ống dầu phanh mềm (`fig02`, số 6):** Soi xem cao su có phồng rộp, nứt nẻ hay ẩm ướt dấu dầu quanh đầu nối ốc xả gió (bleeder screw) hay không.

<div class="content-box summary-box" markdown="1">
**Điểm cần nhớ**

- Định luật Pascal biến lực chân phanh nhỏ thành lực kẹp hàng nghìn Newton ở đĩa phanh.
- Bình dầu phanh DOT 3 (bên lái) và khối ABS/DSC (bên phụ) kết nối qua đường ống thép kín.
- Phanh sau tích hợp EPB luôn đòi hỏi chuyển về Maintenance Mode trước khi ép piston thay má phanh.
</div>
