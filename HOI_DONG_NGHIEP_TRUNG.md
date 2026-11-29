# innorev_debug_up2 — Tóm tắt logic & câu hỏi cho đồng nghiệp Trung Quốc

> Phần **tiếng Việt** để mình hiểu, phần **中文** có thể copy gửi thẳng cho đồng nghiệp.

---

## 1. Dự án này làm gì? (Tóm tắt)

Đây là **chương trình debug (调试软件) cho đồ gá / máy test Blemish** (kiểm tra vết bẩn/điểm lỗi camera), chạy bằng PyQt5 trên **Linux** (cổng `/dev/ttyUSB*`), dựa trên framework nội bộ `InnorevFramework` (v2.0.0.4 — **không có trong thư mục này**).

### Luồng khởi động
1. [DemoStart.py](DemoStart.py) đọc [configs/debug.yml](configs/debug.yml) → load class `interface.tk4udfpswtcombointerface.Tk4wtcombointerface` và form `InterfaceForm` của framework → mở `MainView`.
2. `Tk4wtcombointerface.init()`:
   - Quét các cổng COM, tìm **board IO** có `ReadSN == '0001'` → lưu vào `io1_port`.
   - Tìm **bộ điều khiển đèn Sinolight** → lưu vào `sinolight_port`.
   - Chạy 2 thread nền: **nút Reset** (`_reset_`) và **giám sát an toàn** (`_checksafe_sensor_threading`).

### Phần cứng (theo [configs/IOConfig_1](configs/IOConfig_1))
| Loại | Thiết bị |
|---|---|
| Input | E-stop (1), Start (2), Stop (3), Reset (4), cửa trước (5), cảm biến có DUT trái/phải (6,7), cảm biến DUT bị vênh trước/sau (8,9), vị trí nạp liệu (10), xi lanh nâng lên/xuống (11,12), vị trí test (13), cửa hông (14), báo lỗi driver (15) |
| Output | Đèn nút Start/Stop/Reset (1-3), đèn tháp đỏ/xanh dương/xanh lá (4-6), còi (7), xi lanh nâng (8,9), van thổi khí (10), motor bước băng tải ON/chiều (11,12) |
| Đèn | Sinolight: kênh 2 = đèn trên (giá trị 150), kênh 1 = đèn dưới (160), 5100K |

Quy ước: hầu hết **0 = ON / có tín hiệu**, 1 = OFF (riêng E-stop thì 1 = bị nhấn).

### Các hàm chính
- `cam_belt_test_position` / `cam_belt_home_position`: băng tải chạy tới vị trí test / vị trí nạp liệu, chờ cảm biến 13 / 10 (timeout 10s).
- `cam_cylinder_up` / `cam_cylinder_down`: xi lanh nâng lên / hạ xuống, chờ cảm biến 11 / 12 (timeout 5s).
- `cam_top/bottom_light_5100k_turnon/off`: bật/tắt đèn trên/dưới.
- `reset`: hạ xi lanh → băng tải về home.
- `get_dut_exist(1|2)`, `get_correlation_exist`, `open/close_air_blowing`.
- Mỗi hàm có `@funcrunandlog` → ghi thời gian chạy vào `innorevlog/YYYY_MM_DD.csv`.

### Luồng lão hóa `_loop_flow` (老化测试)
`reset` → băng tải tới vị trí test → xi lanh lên → bật đèn trên → đọc độ sáng → tắt → bật đèn dưới → đọc → tắt → `reset`. Giá trị đèn ghi vào `YYYYMMDD_blemish_light_recode.txt`.

### Log ngày 2026-11-18
Chạy từ 08:29 đến 16:32, **1042 chu kỳ, không lỗi nào**. Thời gian TB: băng tải ~5s, xi lanh lên ~0.9s, xuống ~0.4s, đèn ~0.05s.

---

## 2. Từ vựng chuyên ngành (中文 ↔ Tiếng Việt)

| 中文 | Pinyin | Tiếng Việt |
|---|---|---|
| 治具 | zhìjù | Đồ gá |
| 调试 | tiáoshì | Debug / chỉnh máy |
| 老化测试 | lǎohuà cèshì | Test lão hóa (chạy lặp) |
| 复位 | fùwèi | Reset về gốc |
| 原点位 | yuándiǎn wèi | Vị trí gốc (home) |
| 工作位 / 测试位 | gōngzuò wèi / cèshì wèi | Vị trí làm việc / test |
| 上料位 | shàngliào wèi | Vị trí nạp liệu |
| 顶升气缸 | dǐngshēng qìgāng | Xi lanh nâng |
| 伸出 / 缩回 | shēnchū / suōhuí | Đẩy ra / thu về |
| 皮带步进马达 | pídài bùjìn mǎdá | Motor bước băng tải |
| 感应器 / 传感器 | gǎnyìngqì / chuángǎnqì | Cảm biến |
| 接近开关 | jiējìn kāiguān | Cảm biến tiệm cận |
| 对射感应器 | duìshè gǎnyìngqì | Cảm biến quang thu-phát |
| 反射 | fǎnshè | Cảm biến phản xạ |
| 翘起检测 | qiàoqǐ jiǎncè | Phát hiện vênh / cong |
| 安全光栅 | ānquán guāngshān | Màn chắn sáng an toàn |
| 急停 | jítíng | Dừng khẩn cấp (E-stop) |
| 门磁 | méncí | Cảm biến từ cửa |
| 驱动器报警 | qūdòngqì bàojǐng | Báo lỗi driver |
| 三色灯 | sānsè dēng | Đèn tháp 3 màu |
| 蜂鸣器 | fēngmíngqì | Còi |
| 电磁阀 / 吹气 | diàncífá / chuīqì | Van điện từ / thổi khí |
| 光源控制器 | guāngyuán kòngzhìqì | Bộ điều khiển nguồn sáng |
| 亮度 / 通道 | liàngdù / tōngdào | Độ sáng / kênh |
| 色温 | sèwēn | Nhiệt độ màu (5100K) |
| 板卡 / 串口 | bǎnkǎ / chuànkǒu | Board / cổng COM |
| 超时 | chāoshí | Timeout |
| 配置文件 | pèizhì wénjiàn | File cấu hình |
| 脏污检测 (Blemish) | zāngwū jiǎncè | Kiểm tra vết bẩn |

---

## 3. Câu hỏi gửi đồng nghiệp

### A. Tổng quan & môi trường

**Q1. Tài liệu & framework**
- VN: Source `InnorevFramework` ở đâu, version nào? Lớp `IOController.read_input / write_output` trả về gì?
- 中文：请问 `InnorevFramework`（版本 2.0.0.4）的源码在哪里可以拿到？`IOController` 的 `read_input()` 和 `write_output()` 返回值分别是什么格式？

**Q2. Flow test chính thức**
- VN: `app.yaml` khai báo `interface.MuSampl2Flow.MutSample2Flow` nhưng file này không có trong thư mục. Bản này chỉ để debug hay còn phần flow test riêng?
- 中文：`app.yaml` 里配置的 `test_flow_type: interface.MuSampl2Flow.MutSample2Flow` 在当前目录里没有找到。这个工程只是调试软件吗？正式测试流程的代码在哪里？

**Q3. Đường dẫn cài đặt**
- VN: `wt.sh` dùng `/home/innorev/innorev_debug_up2/`, còn file `.desktop` dùng `/home/dms-lh/innorev_debug/`. Trên máy thật đường dẫn nào đúng?
- 中文：`wt.sh` 里的路径是 `/home/innorev/innorev_debug_up2/`，但 `Innorev_debug.desktop` 里是 `/home/dms-lh/innorev_debug/`。实际机台上用的是哪个路径？

**Q4. File readme & errorinfor**
- VN: `readme` và `errorinfor` mô tả xi lanh tịnh tiến, kẹp DUT, TypeC, USB AOW, 4 slot… nhưng code hiện tại không có. Có phải copy từ dự án khác (UDFPS combo)? Có bản tài liệu đúng cho máy Blemish không?
- 中文：`readme` 和 `errorinfor` 里写的平移气缸、夹紧气缸、TypeC、USB AOW、4 个槽位等接口，在现在的代码里都没有。这是从别的项目（UDFPS Combo）复制过来的吗？有没有这台 Blemish 机台对应的接口说明和错误码文档？

### B. Logic an toàn

**Q5. Cảm biến an toàn**
- VN: `safe_sensor` đang map vào input 15 "báo lỗi driver", không phải màn chắn sáng. Máy có màn chắn sáng không? Cửa trước (5) và cửa hông (14) đọc config nhưng không dùng — có cần thêm khóa liên động cửa không?
- 中文：代码里 `safe_sensor` 对应的是 15 号输入「驱动器报警信号」，不是安全光栅。请问这台机有安全光栅吗？前门门磁（5号）和侧门门磁（14号）已经在配置里了，但代码没有使用，是否需要加门禁联锁？

**Q6. Thread nút Reset**
- VN: Trong `_reset_`, code đọc `read_input(self.reset_button)` — `reset_button` là **output 3**, nên thực tế đang đọc **input 3 (nút Stop)**. Đây là cố ý hay bug?
- 中文：`_reset_` 线程里用了 `self.innorev1.read_input(self.reset_button)`，但 `reset_button` 是输出口 3，这样实际读到的是输入 3（停止按钮）。这是故意的还是 bug？复位的正确触发条件是什么？

**Q7. Mức logic**
- VN: E-stop là 1 = kích hoạt, các cảm biến khác 0 = kích hoạt. Đúng theo phần cứng không (E-stop là tiếp điểm thường đóng)?
- 中文：急停是 1 表示触发，其他感应器都是 0 表示触发。请确认一下硬件接线是不是这样（急停是常闭点）？

**Q8. Khi an toàn bị kích hoạt**
- VN: Thread an toàn chỉ bật đèn đỏ + còi và set `_loop=False`, không dừng motor/xi lanh ngay. Có cần dừng phần cứng ngay lập tức không?
- 中文：安全线程触发时只是亮红灯、响蜂鸣器、把 `_loop` 设为 False，并没有马上停止皮带马达和气缸。是否需要立刻停止所有运动？还是由硬件回路保护？

### C. Chuyển động

**Q9. Chiều motor băng tải**
- VN: Về home: ON=0, chiều=1. Tới test: ON=0, chiều=0. Timeout 10s, thực tế chạy ~5s. Có cần chỉnh tốc độ/timeout không? Tốc độ motor chỉnh ở đâu (driver)?
- 中文：皮带步进马达回原点是方向=1，去测试位是方向=0，超时 10 秒，实际大约 5 秒。速度是在驱动器上调的吗？超时时间需要调整吗？

**Q10. Thổi khí**
- VN: `open/close_air_blowing` không được dùng trong luồng nào. Khi nào cần thổi khí (trước khi chụp ảnh?)
- 中文：吹气电磁阀 `open_air_blowing / close_air_blowing` 在流程里没有调用。请问什么时候需要吹气？是拍照前吹灰尘吗？

**Q11. Cảm biến vênh DUT**
- VN: `get_correlation_exist` chỉ dùng trong `check_safe_sensor`. Nếu DUT bị vênh thì máy phải xử lý thế nào?
- 中文：DUT 翘起检测（8、9 号对射）只在 `check_safe_sensor` 里用到。如果检测到 DUT 翘起，机台应该怎么处理？报警停机还是退料？

### D. Đèn Blemish

**Q12. Giá trị độ sáng**
- VN: Đèn trên kênh 2 = 150, đèn dưới kênh 1 = 160. Thang giá trị là bao nhiêu (0-255?). Ai quyết định giá trị này, có spec không?
- 中文：上光源通道 2 亮度 150，下光源通道 1 亮度 160。亮度范围是 0–255 吗？这个数值是怎么定的？有没有规格要求（spec）？

**Q13. Đọc độ sáng**
- VN: `cam_get_light_brightness` đọc lại giá trị cài đặt từ controller, không phải đo độ rọi thực tế. Có cần đo bằng thiết bị (CL-200…) không?
- 中文：`cam_get_light_brightness` 读回来的是光源控制器的设定值，不是实际照度。是否需要用照度计（比如 CL-200）来做实际亮度校验？

**Q14. `cam_blemish_setfrequency`**
- VN: Hàm set tần số này dùng khi nào? Giá trị bao nhiêu?
- 中文：`cam_blemish_setfrequency` 这个设置频率的函数什么时候用？应该设置多少？

### E. Test lão hóa & log

**Q15. Tiêu chuẩn pass**
- VN: Ngày 18/11 chạy 1042 chu kỳ (08:29–16:32), không lỗi. Cần chạy bao nhiêu chu kỳ / bao lâu thì đạt? Có chỉ tiêu thời gian chu kỳ không?
- 中文：11 月 18 日老化测试跑了 1042 次（08:29–16:32），没有失败。请问老化测试要求跑多少次或多长时间才算通过？节拍时间（CT）有要求吗？

**Q16. Bug kiểm tra `reset()`**
- VN: Trong `_loop_flow`, `status = self.reset()` trả về tuple `(ret, msg)` nên `status is False` không bao giờ đúng → reset lỗi vẫn chạy tiếp. Có cần sửa không?
- 中文：`_loop_flow` 里 `status = self.reset()` 返回的是元组 `(ret, msg)`，所以 `status is False` 永远不成立，复位失败后流程还会继续跑。需要我修改吗？

**Q17. Xử lý exception**
- VN: Code chỉ bắt `SystemError`; lỗi khác (vd. mất kết nối serial) không được ghi log. Có muốn bắt `Exception` rộng hơn không?
- 中文：代码里只捕获了 `SystemError`，其他异常（比如串口断开）不会写日志。要不要改成捕获所有 `Exception`？

### F. Khác

**Q18.** VN: "UP2" trong tên dự án nghĩa là gì (máy 2 slot? phiên bản 2?)
中文：项目名里的「UP2」是什么意思？是两穴（两个槽位）还是第二版？

**Q19.** VN: Nếu sửa code thì có quy trình review / ai duyệt trước khi lên máy?
中文：如果我要改代码，有没有评审流程？上机前需要谁确认？

---

## 4. Câu giao tiếp hữu ích

| Tiếng Việt | 中文 |
|---|---|
| Xin chào, cho mình hỏi một chút về máy Blemish | 你好，想请教一下 Blemish 机台的问题 |
| Bạn có thời gian không? | 你现在方便吗？ |
| Mình chưa hiểu chỗ này, bạn giải thích giúp được không? | 这个地方我不太明白，可以帮我解释一下吗？ |
| Đây là bug hay cố ý? | 这是 bug 还是故意这样设计的？ |
| Có tài liệu nào không? | 有相关文档吗？ |
| Bạn gửi giúp mình file được không? | 可以把文件发给我吗？ |
| Mình sửa xong rồi, bạn kiểm tra giúp | 我改好了，麻烦你帮我确认一下 |
| Máy báo lỗi, đèn đỏ sáng và còi kêu | 机台报警了，红灯亮，蜂鸣器在响 |
| Cảm biến không nhận | 感应器没有感应到 |
| Xi lanh không về vị trí gốc | 气缸没有回到原点 |
| Không kết nối được board IO | IO 板卡连接不上 |
| Cảm ơn nhiều! | 非常感谢！ |
