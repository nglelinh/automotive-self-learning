---
layout: post
title: "Lab 1: Khảo sát & Vệ sinh khoang động cơ Mazda CX-5 (7 ảnh thực tế)"
short_title: "05.1. Lab 1 · Khoang máy CX-5"
subtitle: "Bản đồ 7 góc chụp khoang máy có đánh dấu số hiệu, hiệu đính kỹ thuật & quy trình vệ sinh khô 5 bước"
lesson_order: 1
global_order: 9
week: "Tuần 10"
duration: "3 giờ"
level: "Thực hành"
lang: vi
permalink: /vi/chapter05/lab-cx5-engine-bay-inspection/
pair: /en/chapter05/lab-cx5-engine-bay-inspection/
chapter: '05'
order: 1
categories:
- chapter05
lesson_type: required
---

<div class="textbook-objectives" markdown="1">
**Mục tiêu thực hành**

- Nhận diện trực tiếp và đọc đúng chức năng của toàn bộ 9 cụm thiết bị chính trong khoang động cơ Mazda CX-5 Skyactiv-G thông qua 7 góc chụp thực tế (đã đánh dấu & ảnh gốc đối chiếu).
- Đánh giá hiện trạng khô ráo, sạch bụi và nhận ra 2 hiệu đính kỹ thuật quan trọng (hướng LHD và cụm Denso HPFP).
- Hoàn tất quy trình **vệ sinh khoang máy khô 5 bước** an toàn, không dùng tia nước áp lực cao.
</div>

## Bài toán mở đầu

Khoang động cơ thực tế trong bộ ảnh dưới đây còn rất khô ráo, không thấm dầu ở nắp giàn cò và bình ắc quy Varta Q85 EFB mới thay ngày `21-11-26`. Tuy nhiên, bụi khô và vết ẩm cũ vẫn bám rải rác quanh hộp lọc gió, ống ruột gà và các khe giắc cắm.

**Câu hỏi:** Nên chọn phương án xịt nước áp lực cao hay vệ sinh khô từng vùng để vừa sạch đẹp, bền cao su, vừa bảo toàn tuyệt đối hộp cầu chì, ECU và cảm biến MAF?

## Trực giác và Khám phá

Để tự kiểm tra tự tin mà không bị rối giữa hàng chục đường ống, hãy chia khoang máy (`fig10`) thành 3 vùng cố định tính từ góc nhìn người lái (LHD): **Cụm trung tâm** (động cơ + cổ nạp + két nước), **Cánh trái xe / bên lái** (nhìn đứng trước xe nằm bên phải ảnh: bình dầu phanh, ắc quy, ECU, lọc gió, hộp cầu chì), và **Cánh phải xe / bên phụ** (bên trái ảnh: nước rửa kính, ABS/DSC, chân máy thủy lực, máy phát điện).

<div class="textbook-correction" markdown="1">
**Hiệu đính kỹ thuật đã kiểm chứng trên ảnh gốc**

- **Trái/Phải chuẩn LHD:** Quy ước đúng theo ghế người lái (trong các bản ghi chú nhanh trước đây có sự hoán đổi bên lái/bên phụ ở `fig01`, `fig05`, `fig06`, `fig07` và `fig10`).
- **HPFP vs bơm chân không:** Ở `fig01` số 3 là **bơm xăng cao áp GDI (Denso HPFP)** — kiểm chứng rõ chữ `DENSO` ở góc trên bên trái ảnh gốc `fig08`, kèm khớp nối nhanh nhiên liệu màu xanh lá.
</div>

## Bộ 7 ảnh khoang động cơ đã đánh dấu & Bảng chú thích

Nhấn vào từng ảnh để phóng to; mở mục `<details>` dưới mỗi ảnh để xem lại ảnh gốc chưa đánh dấu và tự luyện nhận diện.

### <a id="fig01"></a>Ảnh 01 · Vách ngăn phía bên lái (Bình dầu phanh & Bơm xăng cao áp GDI)

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig01-firewall-hpfp-brake.jpg" alt="Ảnh 1 đánh dấu bình dầu phanh DOT 3, ắc quy Varta, bơm xăng cao áp HPFP và cách nhiệt vách ngăn CX-5">
  <figcaption>Ảnh 01 · Vách ngăn phía bên lái (Bình dầu phanh & Bơm xăng cao áp GDI) — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig01-firewall-hpfp-brake.jpg" alt="Ảnh gốc: Ảnh 1 đánh dấu bình dầu phanh DOT 3, ắc quy Varta, bơm xăng cao áp HPFP và cách nhiệt vách ngăn CX-5">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vai trò & Lưu ý bảo dưỡng tại nhà |
| :---: | :--- | :--- |
| **1** | **Bình chứa dầu phanh DOT 3** *(Brake Fluid Reservoir)* | Soi mực dầu giữa `MIN` và `MAX` qua thân nhựa mờ; không để dầu nhỏ lên sơn xe. |
| **2** | **Ắc quy 12V & nắp cọc dương `+`** *(Varta Silver Dynamic EFB)* | Nguồn nuôi xe & i-Stop; bọc kín nilon khi vệ sinh có dùng dung dịch lỏng. |
| **3** | **Cụm bơm xăng cao áp GDI (HPFP)** *(kèm giắc điều áp xám)* | Hiệu đính kỹ thuật: đây là cụm bơm cao áp Denso (không phải bơm chân không phanh); chỉ kiểm tra rò rỉ trực quan. |
| **4** | **Đường ống nhiên liệu & khớp nối nhanh xanh lá** | Giữ áp suất dư sau khi tắt máy; tuyệt đối không tự bấm tháo khi chưa xả áp chuẩn. |
| **5** | **Tấm cách nhiệt vách khoang máy** *(Firewall Heat Shield)* | Tấm nhôm dập nổi chống nhiệt bức xạ vào cabin; chỉ quét bụi khô nhẹ. |

### <a id="fig05"></a>Ảnh 05 · Khoang động cơ phía bên trái xe / bên lái

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig05-driver-side-battery-fuse-ecu.jpg" alt="Ảnh 5 đánh dấu ắc quy Varta EFB Q85, hộp cầu chì, ECU, hộp lọc gió, cảm biến MAF và bát bèo trái CX-5">
  <figcaption>Ảnh 05 · Khoang động cơ phía bên trái xe / bên lái — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig05-driver-side-battery-fuse-ecu.jpg" alt="Ảnh gốc: Ảnh 5 đánh dấu ắc quy Varta EFB Q85, hộp cầu chì, ECU, hộp lọc gió, cảm biến MAF và bát bèo trái CX-5">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vai trò & Lưu ý bảo dưỡng tại nhà |
| :---: | :--- | :--- |
| **1** | **Bình chứa dầu phanh DOT 3** | Kiểm tra mỗi 2 tuần; xem xét xả thay khi dầu sẫm màu hoặc ẩm > 3%. |
| **2** | **Ắc quy Varta Silver Dynamic EFB Q85 (70Ah)** | Trên vỏ ghi rõ ngày lắp `21-11-26`; theo dõi mắt thần (`S.O.C Indicator`) & độ chặt ốc cọc. |
| **3** | **Hộp cầu chì & rơ-le khoang động cơ** | Bọc nilon kín tuyệt đối khi vệ sinh; tra sơ đồ mặt dưới nắp trước khi kiểm tra cầu chì. |
| **4** | **Hộp điều khiển động cơ PCM/ECU** | "Bộ não" điều khiển phun xăng, đánh lửa & hộp số; không xịt nước trực tiếp. |
| **5** | **Hộp lọc gió động cơ** *(Air Cleaner Box)* | Mở 2 lẫy kim loại để lấy tấm lọc ra thổi bụi nhẹ hàng tháng. |
| **6** | **Cảm biến lưu lượng khí nạp MAF (`PE01`)** | Chỉ vệ sinh bằng chai **MAF Sensor Cleaner** chuyên dụng mỗi 10k–20k km. |
| **7** | **Bát bèo / Ụ giảm xóc trước bên trái (bên lái)** | Kiểm tra cao su không nứt, 3 ốc bắt chắc chắn, không đọng nước rỉ sét. |

### <a id="fig06"></a>Ảnh 06 · Thân động cơ Skyactiv-G nhìn chéo từ bên phụ

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig06-engine-diagonal-coils-mount.jpg" alt="Ảnh 6 đánh dấu 4 bô-bin, nắp nhớt, que thăm nhớt vàng, cổ góp hút, chân máy thủy lực, ống A/C và máy phát điện CX-5">
  <figcaption>Ảnh 06 · Thân động cơ Skyactiv-G nhìn chéo từ bên phụ — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig06-engine-diagonal-coils-mount.jpg" alt="Ảnh gốc: Ảnh 6 đánh dấu 4 bô-bin, nắp nhớt, que thăm nhớt vàng, cổ góp hút, chân máy thủy lực, ống A/C và máy phát điện CX-5">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vai trò & Lưu ý bảo dưỡng tại nhà |
| :---: | :--- | :--- |
| **1** | **4 Bô-bin đánh lửa trên nắp giàn cò** | Cấp điện áp cao cho 4 bugi; tránh để hóa chất/nước đọng vào hố bugi. |
| **2** | **Nắp châm nhớt động cơ** | Đảm bảo vặn chặt khít sau mỗi lần châm nhớt; kiểm tra gioăng nắp không chai cứng. |
| **3** | **Que thăm nhớt động cơ (tay cầm vàng)** | Rút, lau sạch, cắm hết cỡ rồi rút kiểm tra sau khi máy nghỉ 5–10 phút. |
| **4** | **Cổ góp hút khí nạp 4 nhánh** | Vệ sinh khô bằng cọ mềm và khăn microfiber ẩm. |
| **5** | **Chân máy thủy lực bên phải (bên phụ, mã đúc `KD45`)** | Đỡ động cơ & dập rung; soi xem có vệt dầu xì ra dưới bệ cao su không. |
| **6** | **Đường ống dẫn gas điều hòa A/C** | Kiểm tra lớp cao su bên ngoài không nứt hoặc ố dầu lạnh quanh đầu ép nhôm. |
| **7** | **Máy phát điện & dây curoa tổng** | Quan sát dây curoa có nứt rãnh hay phát tiếng rít lúc đề nguội hay không. |

### <a id="fig07"></a>Ảnh 07 · Khoang động cơ phía bên phải xe / bên phụ

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig07-passenger-side-abs-washer.jpg" alt="Ảnh 7 đánh dấu nắp xanh nước rửa kính, cụm bơm phanh ABS/DSC, chân máy thủy lực, máy phát điện và ống A/C CX-5">
  <figcaption>Ảnh 07 · Khoang động cơ phía bên phải xe / bên phụ — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig07-passenger-side-abs-washer.jpg" alt="Ảnh gốc: Ảnh 7 đánh dấu nắp xanh nước rửa kính, cụm bơm phanh ABS/DSC, chân máy thủy lực, máy phát điện và ống A/C CX-5">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vai trò & Lưu ý bảo dưỡng tại nhà |
| :---: | :--- | :--- |
| **1** | **Nắp xanh & cổ châm bình nước rửa kính** | Châm dung dịch rửa kính chuyên dụng; tránh dùng nước máy/xà phòng rửa bát. |
| **2** | **Cụm bơm & van thủy lực phanh ABS/DSC** | Không xịt nước áp lực mạnh vào hộp mạch điện đen gắn bên hông khối nhôm. |
| **3** | **Chân máy thủy lực bên phải (bên phụ)** | Bộ phận giảm rung động cơ chính trên khoang máy; kiểm tra định kỳ khi xe trên 80k km. |
| **4** | **Máy phát điện (Alternator)** | Phần lõi thép stator hơi sẫm màu bề mặt là oxy hóa tự nhiên; che chắn khi vệ sinh khoang. |
| **5** | **Ống cao su dẫn gas điều hòa A/C** | Đường ống dẫn môi chất lạnh; chỉ lau nhẹ bề mặt bằng khăn ẩm + dưỡng cao su mỏng. |

### <a id="fig08"></a>Ảnh 08 · Cụm đường nạp khí & Bướm ga điện tử (thấy rõ nhãn Denso HPFP góc trên trái)

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig08-intake-maf-throttle-body.jpg" alt="Ảnh 8 đánh dấu hộp lọc gió, cảm biến MAF PE01, ống cao su ruột gà, bướm ga điện tử, ECU, ắc quy và hộp cầu chì CX-5">
  <figcaption>Ảnh 08 · Cụm đường nạp khí & Bướm ga điện tử (thấy rõ nhãn Denso HPFP góc trên trái) — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig08-intake-maf-throttle-body.jpg" alt="Ảnh gốc: Ảnh 8 đánh dấu hộp lọc gió, cảm biến MAF PE01, ống cao su ruột gà, bướm ga điện tử, ECU, ắc quy và hộp cầu chì CX-5">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vai trò & Lưu ý bảo dưỡng tại nhà |
| :---: | :--- | :--- |
| **1** | **Hộp lọc gió động cơ** | Lau sạch bên trong đáy hộp bằng khăn ẩm khi thay tấm lọc gió mới. |
| **2** | **Cảm biến lưu lượng khí nạp MAF (`PE01`)** | Tháo 2 vít cẩn thận khi vệ sinh; tuyệt đối không chạm tay hoặc tăm bông vào dây cảm biến. |
| **3** | **Ống cao su ruột gà dẫn khí nạp** | Kiểm tra các nếp gấp không bị nứt lọt khí sau MAF; dưỡng cao su mỏng tránh chai cứng. |
| **4** | **Cụm bướm ga điện tử** *(Electronic Throttle Body)* | Không tự dùng tay đẩy cánh bướm khi chưa ngắt cọc âm ắc quy để tránh lệch mô-tơ bước. |
| **5** | **Hộp điều khiển động cơ PCM/ECU** | Che kín trước khi xịt bất kỳ hóa chất tẩy rửa nào. |
| **6** | **Bình ắc quy 12V Varta EFB** | Giữ bề mặt nắp khô ráo, sạch bụi để hạn chế dòng rò bề mặt. |
| **7** | **Hộp cầu chì khoang động cơ** | Kiểm tra ngàm gài nắp kín sau mỗi lần thao tác. |

### <a id="fig09"></a>Ảnh 09 · Góc nhìn thẳng từ trên xuống khối động cơ Skyactiv-G

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig09-engine-top-down-overview.jpg" alt="Ảnh 9 đánh dấu góc nhìn thẳng từ trên xuống khối động cơ Skyactiv-G và cổ góp nạp 4 nhánh">
  <figcaption>Ảnh 09 · Góc nhìn thẳng từ trên xuống khối động cơ Skyactiv-G — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig09-engine-top-down-overview.jpg" alt="Ảnh gốc: Ảnh 9 đánh dấu góc nhìn thẳng từ trên xuống khối động cơ Skyactiv-G và cổ góp nạp 4 nhánh">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vai trò & Lưu ý bảo dưỡng tại nhà |
| :---: | :--- | :--- |
| **1** | **4 Bô-bin đánh lửa** | Theo dõi giắc điện nhựa giòn theo tuổi xe; không giật mạnh vào bó dây khi rút. |
| **2** | **Que thăm nhớt động cơ** | Kiểm tra định kỳ mỗi 2 tuần hoặc trước chuyến đi xa. |
| **3** | **Nắp châm nhớt động cơ** | Quan sát mặt trong nắp xem có cặn bùn hay bọt trắng bất thường không. |
| **4** | **Cổ góp hút khí nạp 4 nhánh** | Đảm bảo các ống chân không lân cận gắn chặt, không sứt đầu cắm. |
| **5** | **Cụm bướm ga điện tử & đai siết cổ nạp** | Kiểm tra cổ dê (hose clamp) siết vừa chặt sau mỗi lần tháo ống ruột gà. |
| **6** | **Tấm cách nhiệt cổ xả & kẹp cảm biến** | Giữ nguyên trạng, không tì đè làm móp hoặc gãy kẹp dây cảm biến oxy xanh. |

### <a id="fig10"></a>Ảnh 10 · Bản đồ tổng thể toàn khoang động cơ (đứng trước xe nhìn vào)

<figure class="lab-figure">
  <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/annotated/fig10-engine-bay-full-overview.jpg" alt="Ảnh 10 đánh dấu tổng thể toàn bộ khoang động cơ Mazda CX-5 Skyactiv-G">
  <figcaption>Ảnh 10 · Bản đồ tổng thể toàn khoang động cơ (đứng trước xe nhìn vào) — bản đã đánh dấu số hiệu (nhấn vào ảnh để phóng to).</figcaption>
  <div class="lab-figure-orig">
    <details markdown="1">
      <summary>Xem ảnh gốc chưa đánh dấu để đối chiếu</summary>
      <img src="{{ site.baseurl }}/assets/images/labs/cx5-2018/original/fig10-engine-bay-full-overview.jpg" alt="Ảnh gốc: Ảnh 10 đánh dấu tổng thể toàn bộ khoang động cơ Mazda CX-5 Skyactiv-G">
    </details>
  </div>
</figure>

| Số | Bộ phận | Vị trí theo xe (LHD) |
| :---: | :--- | :--- |
| **1** | **Khối động cơ Skyactiv-G & cổ góp nạp** | Trung tâm (lệch nhẹ sang phải xe / bên trái ảnh) |
| **2** | **Nắp két nước làm mát áp suất cao** | Trước máy — *tuyệt đối không mở khi động cơ nóng* |
| **3** | **Hộp lọc gió động cơ & cảm biến MAF** | Trước – bên lái (góc dưới bên phải ảnh) |
| **4** | **Hộp cầu chì & rơ-le khoang động cơ** | Bên lái (giữa bên phải ảnh) |
| **5** | **Bình ắc quy Varta Q85 EFB 12V** | Sau hộp lọc gió – bên lái |
| **6** | **Bình chứa dầu phanh DOT 3** | Sát vách ngăn – bên lái (ngay trước cột lái) |
| **7** | **Tấm cách nhiệt cổ xả** | Sau khối động cơ (giữa sát vách ngăn) |
| **8** | **Nắp bình nước rửa kính & cụm ABS/DSC** | Bên phụ (góc dưới bên trái ảnh) |
| **9** | **Bát bèo / Ụ giảm xóc trước bên phải (phụ)** | Góc trên bên trái ảnh |


## Quy trình 5 bước tự vệ sinh khoang máy khô tại nhà

<div class="textbook-example" markdown="1">
**Thực hành từng bước (Thời lượng khoảng 35–45 phút):**

1. **Bước 1 — Chờ nguội hoàn toàn:** Tắt máy ít nhất 45–60 phút để cổ xả, nắp máy và két nước nguội hẳn.
2. **Bước 2 — Che chắn điện tử:** Dùng túi nilon bọc kín hộp cầu chì (`fig05`, số 3), PCM/ECU (`fig05`, số 4), cọc dương ắc quy (`fig01`, số 2), máy phát (`fig06`, số 7) và hộp lọc gió.
3. **Bước 3 — Quét bụi khô & đánh sạch cục bộ:** Dùng cọ lông mềm quét bụi trên nắp giàn cò, cổ góp 4 nhánh, máng thoát nước chân kính. Xịt nhẹ dung dịch gốc nước trung tính (Sonax Engine Cleaner / Liqui Moly Motorraum-Reiniger hoặc tương đương) lên từng mảng nhỏ rồi dùng cọ đánh tan bụi.
4. **Bước 4 — Lau sạch & thổi khô:** Dùng khăn microfiber ẩm lau sạch bọt/hóa chất, lau lại bằng khăn khô sạch. Bỏ nilon, dùng máy thổi bụi cầm tay (hoặc sấy mát) làm khô khe giắc cắm.
5. **Bước 5 — Dưỡng nhựa/cao su & kiểm tra nổ máy:** Xịt dung dịch dưỡng nhựa/cao su lên khăn rồi lau đều lên ống ruột gà (`fig08`, số 3), nắp hộp lọc gió và nắp hộp cầu chì. Đề máy chạy không tải 5–10 phút kiểm tra táp-lô không có đèn báo lỗi.
</div>

## Ứng dụng

Sau khi hoàn thành Lab 1, lưu bộ ảnh `fig01, fig05–fig10` làm **mốc baseline (mốc đối chứng)**. Mỗi 6 tháng chụp lại đúng góc `fig10` và `fig06` để so sánh sớm các dấu hiệu mới xuất hiện như thấm dầu mép nắp giàn cò, nứt ống ruột gà hoặc xì dầu chân máy thủy lực (`KD45`).

## Bài tập và mở rộng

### Bậc 1: Tính toán cơ bản
Nếu xe chạy trung bình $1200\ \text{km/tháng}$, sau bao nhiêu tháng kể từ mốc `85.000 km` thì đến chu kỳ khuyến nghị tiếp theo để vệ sinh cảm biến MAF (mỗi `15.000 km`)?

<details markdown="1">
<summary>Xem đáp án</summary>
$15000 / 1200 = 12.5$ tháng (khoảng 1 năm, ở mốc ~`100.000 km`).
</details>

### Bậc 2: Hiểu khái niệm
Nêu tên 3 bộ phận trên `fig05` bắt buộc phải bọc nilon kín nếu có dùng hóa chất dạng xịt ẩm.

<details markdown="1">
<summary>Xem đáp án</summary>
Hộp cầu chì & rơ-le (số 3), hộp điều khiển PCM/ECU (số 4) và cảm biến MAF `PE01` (số 6) / cọc dương ắc quy.
</details>

### Bậc 3: Phân tích và Chứng minh
Dựa vào `fig01` và `fig08`, giải thích hai bằng chứng thị giác giúp khẳng định cụm số 3 ở `fig01` là bơm xăng cao áp GDI (HPFP) chứ không phải bơm chân không trợ lực phanh.

<details markdown="1">
<summary>Xem đáp án</summary>
Thứ nhất, ngay bên cạnh thân bơm có **đường ống nhiên liệu gắn khớp nối nhanh màu xanh lá** (`fig01`, số 4) kèm van điện từ điều tiết lưu lượng giắc xám trên đỉnh. Thứ hai, trên ảnh gốc `fig08` (góc trên bên trái) thấy rõ nhãn hãng **Denso** đúc/khắc trên vỏ bơm cùng khối xốp cách âm giảm tiếng "tách tách" đặc trưng của HPFP.
</details>

### Bậc 4: So sánh và Tư duy phản biện
Đánh giá ưu điểm của việc lưu cả **ảnh gốc** và **ảnh đánh dấu số** trong repo học tập thay vì chỉ giữ lại ảnh đã vẽ vòng tròn đỏ.

<details markdown="1">
<summary>Xem đáp án</summary>
Vòng tròn đỏ và đường dẫn đôi khi che mất chi tiết rất nhỏ (như chữ `DENSO` hoặc vết nứt chân chim trên ống cao su/dây điện). Giữ ảnh gốc đi kèm trong thẻ `<details>` giúp người học vừa kiểm chứng chéo dữ liệu gốc (single source of truth), vừa có thể tự kiểm tra trí nhớ mà không bị gợi ý trước.
</details>

### Bậc 5: Khám phá mở rộng
Mở thẻ `<details>` của `fig10`, tự chỉ lại vị trí 9 cụm thiết bị mà không nhìn bảng chú thích. Ghi nhận vào `automotive_lab/checklist_cx5_2018.md` bất kỳ vết bụi/vệt khô mới nào quanh nắp két nước làm mát.

<div class="content-box summary-box textbook-block" markdown="1">
**Tóm tắt**

- Khoang động cơ CX-5 hiện tại khô ráo, sạch đẹp; bình ắc quy Varta Q85 EFB (`21-11-26`) đúng chuẩn i-Stop.
- Quy ước chuẩn LHD: bên lái chứa phanh/ắc quy/ECU/lọc gió/cầu chì; bên phụ chứa rửa kính/ABS/chân máy/máy phát.
- Ưu tiên vệ sinh khô bằng cọ mềm + hóa chất gốc nước trung tính + khăn microfiber ẩm để giữ an toàn tuyệt đối cho điện tử.
</div>
