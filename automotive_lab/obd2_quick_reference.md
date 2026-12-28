# OBD-II Quick Reference (Skyactiv-G Case Study)

Bảng tham khảo nhanh các PID chuẩn OBD-II (Mode `01`) khi theo dõi sức khỏe động cơ Mazda CX-5 tại nhà:

| PID | Tên thông số | Đơn vị | Giá trị tham khảo (nổ không tải nóng máy) | Ý nghĩa chẩn đoán nhanh |
| :--- | :--- | :--- | :--- | :--- |
| `01 05` | Coolant Temp (ECT) | độ C | khoảng 85–95 °C | Kẹt mở van hằng nhiệt nếu quá thấp; nguy cơ quá nhiệt nếu trên 105 °C |
| `01 06` | Short Term Fuel Trim (STFT) | % | khoảng -5% đến +5% | Hiệu chỉnh xăng tức thời; dương cao gợi ý hở gió hoặc thiếu áp nhiên liệu |
| `01 07` | Long Term Fuel Trim (LTFT) | % | khoảng -8% đến +8% | Bù trừ dài hạn; kết hợp STFT giúp đánh giá bẩn MAF hoặc lọt gió cổ nạp |
| `01 0C` | Engine RPM | rpm | khoảng 600–750 rpm | Ổn định sau khi máy nóng; rung mạnh cần kiểm tra chân máy / bô-bin / bugi |
| `01 10` | MAF Air Flow Rate | g/s | khoảng 2.0–3.5 g/s (2.0L) | Kiểm tra cảm biến MAF bẩn hoặc rách ống ruột gà sau MAF |
| `01 11` | Throttle Position | % | tăng mượt theo chân ga | Đánh giá độ bám muội bướm ga điện tử |
| `01 42` | Control Module Voltage | V | 13.5–14.5 V (khi nổ máy) | Đánh giá máy phát điện và tình trạng sạc ắc quy EFB |
| `01 23` | Fuel Rail Gauge Pressure | kPa | cao áp biến thiên (GDI) | Đánh giá sơ bộ bơm xăng cao áp HPFP (so sánh giá trị yêu cầu và thực tế) |

*Lưu ý: Giá trị cụ thể có thể thay đổi theo dung tích động cơ (2.0L hay 2.5L), tải điều hòa A/C và trạng thái làm nóng máy.*
