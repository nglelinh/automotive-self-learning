---
layout: post
title: "Chẩn đoán OBD-II, Mạng CAN Bus & Phân tích Live Data"
short_title: "03.2. OBD-II & CAN Bus"
subtitle: "Từ gói tin nhị phân trên mạng CAN đến đọc mã lỗi DTC và tinh chỉnh nhiên liệu STFT/LTFT"
lesson_order: 2
global_order: 6
week: "Tuần 6"
duration: "3 giờ"
level: "Trung cấp"
lang: vi
permalink: /vi/chapter03/obd2-can-bus-diagnostics/
pair: /en/chapter03/obd2-can-bus-diagnostics/
chapter: '03'
order: 2
categories:
- chapter03
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Mục tiêu học tập**

- Hiểu kiến trúc cơ bản của mạng CAN Bus (cặp dây xoắn vi sai `CAN_H` / `CAN_L`) và cổng chẩn đoán OBD-II 16 chân.
- Biết cách giải mã cấu trúc mã lỗi DTC 5 ký tự (ví dụ `P0171`, `C0035`, `U0100`).
- Phân tích được bộ dữ liệu sống `STFT`, `LTFT`, `MAF`, `ECT` để khoanh vùng bệnh trước khi đưa xe vào gara.
</div>

## Bài toán mở đầu

Với người quen hệ thống phân tán và observability, ô tô hiện đại thực chất là một mạng gồm hàng chục node điều khiển (`PCM`, `ABS/DSC`, `TCM`, `BCM`, cụm đồng hồ) giao tiếp liên tục qua bus dùng chung. Cổng OBD-II dưới vô-lăng chính là endpoint debug của chiếc xe.

**Câu hỏi:** Khi đèn Check Engine sáng với mã lỗi `P0171` (System Too Lean Bank 1), ta có nên vội thay ngay cảm biến oxy (O2 sensor) chỉ vì thấy nó báo "nghèo xăng" không?

## Trực giác và Khám phá

**Cảm biến oxy thường chỉ là người đưa tin, không phải thủ phạm!** Để phân biệt lỗi cảm biến hay lỗi cơ khí thực sự (như rò gió sau cảm biến MAF, lọc gió bẩn hay bơm xăng yếu), ta phải đọc **Fuel Trim** (`STFT` + `LTFT`) ở hai chế độ: **nổ không tải (idle)** và **đạp giữ tua 2500 rpm**.

- Nếu rò gió sau MAF: ở idle chân không lớn nên khí lọt mạnh làm tổng `STFT + LTFT` dương rất cao (vd. $+18\%$); lên tua 2500 rpm lượng gió chính tăng mạnh khiến tỷ lệ khí lọt giảm xuống, Fuel Trim trở về gần $0\%$.
- Nếu bơm xăng yếu hoặc MAF đọc thiếu: ở tua cao/tải nặng nhu cầu xăng lớn nên Fuel Trim lại **tăng dương mạnh hơn**.

<figure class="lab-figure" style="margin:1.25rem 0;text-align:center;">
<img src="{{ site.baseurl }}/assets/images/topics/ch03-obd2-connector.jpg" alt="Cổng chẩn đoán OBD-II 16 chân trên xe ô tô" style="max-width:100%;height:auto;display:block;margin:0 auto;">
<figcaption style="font-size:0.88rem;color:#555;margin-top:0.4rem;">Cổng chẩn đoán OBD-II 16 chân (female connector) thường nằm dưới bảng táp-lô phía bên ghế lái. (Ảnh: <a href="https://commons.wikimedia.org/wiki/File:2016-07_ODB-II_connector_01.JPG" target="_blank" rel="noopener">0x010C · CC BY-SA 4.0</a>)</figcaption>
</figure>

## Định nghĩa và Kết quả chính

<div class="textbook-definition" markdown="1">
**Định nghĩa 1 (Giải mã chuẩn DTC 5 ký tự):**

- Ký tự 1 (Hệ thống): `P` = Powertrain (động cơ/hộp số), `B` = Body (thân vỏ/túi khí), `C` = Chassis (phanh ABS/treo), `U` = Network (mất giao tiếp CAN).
- Ký tự 2: `0` = mã chuẩn quốc tế SAE/ISO; `1` = mã riêng của hãng (manufacturer-specific).
- Ký tự 3–5: phân nhóm chi tiết (nhiên liệu, đánh lửa, khí thải, cảm biến tốc độ bánh xe...).
</div>

<div class="textbook-definition" markdown="1">
**Định nghĩa 2 (Tín hiệu vi sai CAN Bus):** Mạng tốc độ cao (500 kbps thường gặp trên HS-CAN) truyền bit bằng **hiệu điện thế** $V_{\text{diff}} = V_{\text{CAN\_H}} - V_{\text{CAN\_L}}$. Khi rảnh (recessive `1`), cả hai dây xấp xỉ $2.5\ \text{V}$ ($V_{\text{diff}} \approx 0\ \text{V}$). Khi truyền bit trội (dominant `0`), `CAN_H` lên $\approx 3.5\ \text{V}$ và `CAN_L` xuống $\approx 1.5\ \text{V}$ ($V_{\text{diff}} \approx 2.0\ \text{V}$), giúp chống nhiễu điện từ trong khoang máy cực tốt.
</div>

## Ví dụ minh họa và Tính toán

<div class="textbook-example" markdown="1">
**Ví dụ 1 (Đọc nhanh giá trị byte thô từ PID OBD-II):** Với đầu đọc ELM327 gửi lệnh Mode `01` PID `0C` (Engine RPM), xe trả về 2 byte `0A F0` (hệ hex). Công thức chuẩn SAE J1979 là:

$$
\text{RPM} = \frac{256 A + B}{4}
$$

Hãy tính vòng tua động cơ tương ứng.

**Lời giải:**

Ta có `A = 0x0A = 10` và `B = 0xF0 = 240`. Thay vào công thức:

$$
\text{RPM} = \frac{256 \times 10 + 240}{4} = \frac{2800}{4} = 700\ \text{rpm}
$$

Đây chính là tốc độ cầm chừng điển hình khi động cơ Skyactiv-G đã nóng máy ổn định.
</div>

## Ứng dụng

Tham khảo bảng đầy đủ tại `automotive_lab/obd2_quick_reference.md`. Khi sắm máy chẩn đoán OBD-II cho Mazda CX-5 tại nhà:

- Nếu chỉ đọc lỗi động cơ + Live Data cơ bản: một đầu chuyển **ELM327 / OBDLink** chất lượng tốt kết hợp app di động là đủ (tránh bản clone giá quá rẻ vì thiếu ổn định trên bus HS/MS-CAN).
- Nếu muốn đọc sâu cả module `ABS/DSC`, `EPB` (đưa về chế độ bảo trì khi thay má phanh sau), hoặc `BSM`: chọn đầu đọc hỗ trợ **HS/MS-CAN** (tương thích FORScan trên Mazda/Ford).

## Bài tập và mở rộng

### Bậc 1: Tính toán cơ bản
Từ PID `01 05` (Coolant Temperature), công thức là $T = A - 40$ (°C). Nếu byte trả về là `0x83`, nhiệt độ nước làm mát đang là bao nhiêu độ C?

<details markdown="1">
<summary>Xem đáp án</summary>
`0x83 = 131`. Vậy $T = 131 - 40 = 91\,^\circ\text{C}$ — hoàn toàn trong vùng nhiệt độ làm việc tối ưu.
</details>

### Bậc 2: Hiểu khái niệm
Nêu khác biệt giữa **Stored DTC** (mã lỗi đang lưu), **Pending DTC** (mã lỗi chờ) và **Freeze Frame** (dữ liệu đóng băng).

<details markdown="1">
<summary>Xem đáp án</summary>
Pending DTC xuất hiện khi lỗi mới xảy ra 1 chu kỳ chạy (chưa đủ điều kiện bật đèn Check Engine); Stored DTC được xác nhận sau đủ chu kỳ lỗi; Freeze Frame chụp lại snapshot toàn bộ thông số (`RPM`, `Load`, `ECT`, `STFT`, `LTFT`, tốc độ xe) đúng tích tắc lỗi phát sinh để hỗ trợ truy vết.
</details>

### Bậc 3: Phân tích và Chứng minh
Hai điện trở đầu cuối (termination resistors) $120\,\Omega$ ở hai đầu đường bus HS-CAN mắc song song cho giá trị điện trở đo giữa chân `6` (`CAN_H`) và chân `14` (`CAN_L`) khi ngắt ắc quy bằng bao nhiêu? Nếu đo ra $120\,\Omega$ thay vì giá trị đó thì điều gì đang xảy ra?

<details markdown="1">
<summary>Xem đáp án</summary>
Hai điện trở $120\,\Omega$ song song cho:

$$
R_{\text{eq}} = \frac{120 \times 120}{120 + 120} = 60\,\Omega
$$

Nếu đo ra $\approx 120\,\Omega$, có nghĩa là đường bus đang bị đứt mạch hoặc mất kết nối tới một trong hai ECU mang điện trở đầu cuối.
</details>

### Bậc 4: So sánh và Tư duy phản biện
Vì sao việc **xóa mã lỗi (Clear DTC)** trước khi chụp lại Freeze Frame và ghi log Live Data lại là sai lầm phổ biến nhất của người mới dùng máy đọc lỗi?

<details markdown="1">
<summary>Xem đáp án</summary>
Xóa mã lỗi đồng thời xóa sạch **Freeze Frame** và **Long-Term Fuel Trim (`LTFT`)** cùng trạng thái Readiness Monitors (cần thiết cho đăng kiểm/kiểm tra khí thải), khiến kỹ thuật viên mất toàn bộ dấu vết lúc lỗi xuất hiện và phải mất hàng chục km chạy lại mới tái lập được triệu chứng.
</details>

### Bậc 5: Khám phá mở rộng
Dùng đầu đọc OBD-II ghi lại một mẫu log nền (baseline) lúc máy đã đạt $90\,^\circ\text{C}$ gồm 5 thông số: `ECT`, `RPM`, `MAF (g/s)`, `STFT`, `LTFT` và `Voltage`. Lưu giá trị chuẩn đó vào file nhật ký để sau này có mốc so sánh khi xe phát sinh lỗi.

<div class="content-box summary-box textbook-block" markdown="1">
**Tóm tắt**

- CAN Bus dùng truyền vi sai 2 dây giúp miễn nhiễm nhiễu mạnh trong môi trường ô tô.
- `STFT` và `LTFT` kết hợp so sánh giữa idle và 2500 rpm giúp phân biệt nhanh hở gió nạp với lỗi cung cấp xăng.
- Luôn lưu Freeze Frame trước khi xóa mã lỗi để giữ nguyên dấu vết chẩn đoán.
</div>
