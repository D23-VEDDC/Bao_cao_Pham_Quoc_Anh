# VEDC — Hệ thống kiểm tra chất lượng PCB bằng Thị Giác Máy Tính và Đo Dòng Điện

## 📌 Giới thiệu

VEDC là dự án xây dựng một **trạm kiểm tra chất lượng PCB bán tự động**, kết hợp giữa xử lý ảnh bằng AI và đo lường dòng điện. Hệ thống được thiết kế để hỗ trợ kiểm tra bo mạch theo một quy trình thống nhất: Đưa PCB đến đúng vị trí, kiểm tra ngoại quan, đo dòng điện đối với những PCB đạt yêu cầu và hiển thị kết quả cho người vận hành.

Trong dự án, **STM32F103C8** đảm nhiệm việc điều khiển phần cứng và quản lý trình tự hoạt động. **ESP32-S3** phụ trách tiếp nhận hình ảnh từ camera USB, xử lý ảnh, chạy mô hình AI và cung cấp giao diện Web để theo dõi kết quả. Hai bộ xử lý giao tiếp với nhau thông qua UART.

Một PCB đi qua hệ thống theo trình tự: **băng chuyền đưa PCB đến vị trí kiểm tra → cảm biến phát hiện PCB và dừng motor → camera chụp ảnh, AI kiểm tra ngoại quan → PCB đạt yêu cầu được cấp nguồn để đo dòng điện → kết quả hiển thị trên TFT và Web UI → băng chuyền chuyển sang PCB tiếp theo**. Nếu PCB không đạt ở bước ngoại quan, hệ thống ghi nhận lỗi và bỏ qua bước cấp nguồn đo dòng.

## 🎯 Mục tiêu

Dự án hướng đến việc xây dựng một hệ thống có thể kết hợp kiểm tra ngoại quan và kiểm tra điện trong cùng một quy trình, giảm thao tác thủ công và giúp người vận hành dễ dàng theo dõi kết quả.

Các mục tiêu chính gồm:

- **Tự động định vị PCB:** Sử dụng cảm biến LDR kết hợp tia Laser để phát hiện PCB đi đến vị trí kiểm tra và điều khiển băng chuyền dừng đúng thời điểm.
- **Kiểm tra lỗi ngoại quan bằng AI:** Sử dụng camera USB để thu nhận hình ảnh, sau đó ESP32-S3 xử lý và so sánh đặc trưng ảnh với dữ liệu PCB mẫu đạt chuẩn.
- **Kiểm tra dòng điện:** Chỉ thực hiện cấp nguồn và đo dòng đối với PCB đã vượt qua bước kiểm tra ngoại quan. `Imax` và `Iavg` được đánh giá theo giá trị trung bình và độ lệch chuẩn (σ).
- **Học mẫu chuẩn trực tiếp trên thiết bị:** Lấy 5 ảnh và 5 mẫu dòng điện từ PCB đạt chuẩn để tạo Memory Bank và xác định ngưỡng kiểm tra cho điều kiện vận hành hiện tại.
- **Hiển thị và giám sát:** Trình bày trạng thái hoạt động, kết quả PASS/FAIL, hình ảnh PCB và các vùng bất thường trên màn hình TFT và giao diện Web.
- **Phân chia nhiệm vụ giữa hai bộ xử lý:** STM32F103C8 tập trung điều khiển thiết bị; ESP32-S3 tập trung xử lý camera, AI, lưu dữ liệu học và cung cấp Web UI.

## 📂 Cấu trúc thư mục

```text
project/
├── README.md
├── STM32F102C8T6/                 # Tên thư mục theo template cũ; target cấu hình là STM32F103C8
│   ├── MDK/
│   │   ├── ok.uvprojx
│   │   └── my_lib/                # Các module điều khiển và xử lý của STM32
│   └── USER/
│       └── main.c
├── ESP32S3_CAM/                   # Firmware ESP32-S3, phát triển với ESP-IDF
│   ├── main/                      # main.c, vedc_controller.c và model TFLite
│   ├── components/                # Các component sử dụng trong project
│   └── web/                       # Giao diện Web
└── PCB_Train_1_Colab.ipynb        # Notebook huấn luyện và xuất model AI
```

Thư mục `STM32F102C8T6/` giữ tên từ template cũ; project cấu hình target **STM32F103C8**.

Một số tệp quan trọng trong mã nguồn:

- [`STM32F102C8T6/USER/main.c`](STM32F102C8T6/USER/main.c): Chương trình chính của STM32.
- [`learn_flow.c`](STM32F102C8T6/MDK/my_lib/learn_flow.c): Xử lý quy trình lấy mẫu PCB chuẩn.
- [`check_flow.c`](STM32F102C8T6/MDK/my_lib/check_flow.c): Xử lý quy trình kiểm tra PCB.
- [`ESP32S3_CAM/main/main.c`](ESP32S3_CAM/main/main.c): Chương trình chính của ESP32-S3.
- [`vedc_controller.c`](ESP32S3_CAM/main/vedc_controller.c): Điều phối các chức năng xử lý trên ESP32-S3.
- [`PCB_Train_1_Colab.ipynb`](PCB_Train_1_Colab.ipynb): Notebook huấn luyện và xuất mô hình AI.

## ⚙️ Yêu cầu hệ thống

### Phần cứng

- STM32F103C8.
- ESP32-S3, cấu hình board có flash 16 MB và PSRAM Octal 8 MB.
- Camera USB chuẩn UVC, hỗ trợ định dạng MJPEG ở độ phân giải 640×480.
- Băng chuyền sử dụng động cơ DC và module điều khiển L298N.
- Cảm biến LDR kết hợp tia Laser để phát hiện vị trí PCB.
- Cảm biến dòng INA219 để đo dòng điện.
- Màn hình TFT ST7735.
- RELAY đóng/ngắt nguồn cấp cho PCB.
- Các nút nhấn và LED trạng thái phục vụ thao tác vận hành.

### Phần mềm và công cụ

- **Keil µVision:** Biên dịch và nạp firmware cho STM32F103C8.
- **ESP-IDF:** Build và nạp firmware cho ESP32-S3.
- **Google Colab:** Chạy notebook huấn luyện và xuất mô hình AI khi cần cập nhật model nền.
- **Python và các thư viện được khai báo trong notebook:** Phục vụ quá trình chuẩn bị dữ liệu, huấn luyện và đánh giá mô hình.
- **ST-Link:** Nạp chương trình cho STM32 qua giao tiếp SWD.
- **Cổng Serial:** Theo dõi log và trạng thái khởi tạo của ESP32-S3.

## 🧠 Kiến trúc hệ thống và quy trình hoạt động

VEDC được chia thành ba khối chính: Khối huấn luyện mô hình, khối điều khiển phần cứng và khối xử lý ảnh/AI. Việc phân chia này giúp mỗi bộ phận đảm nhiệm một nhiệm vụ rõ ràng và trao đổi dữ liệu thông qua các giao tiếp đã xác định.

```mermaid

flowchart LR
    subgraph TRAIN["HUẤN LUYỆN AI - OFFLINE"]
        A["Google Colab<br/>PCB Dataset + MobileNetV2<br/>Embedding 32D"]
        A -->|"Xuất TFLite"| M["Model .tflite"]
    end

    subgraph VEDC["HỆ THỐNG VEDC - ON DEVICE"]
        direction LR

        subgraph STM["ĐIỀU KHIỂN - STM32F103C8"]
            B["BUTTON • LDR • INA219"]
            S["STM32F103C8<br/>Điều phối Learn / Check"]
            H["MOTOR / L298N<br/>RELAY • TFT • LED"]
            B --> S --> H
        end

        subgraph ESP["THỊ GIÁC MÁY & AI - ESP32-S3"]
            C["Camera USB UVC<br/>MJPEG 640×480"]
            E["ESP32-S3<br/>Xử lý ảnh + TFLite"]
            K["Memory Bank<br/>Ngưỡng ngoại quan"]
            W["Wi-Fi AP + Web UI<br/>Camera • Kết quả"]
            C --> E
            E <--> K
            E --> W
        end

        S <-->|"UART 115200<br/>Lệnh • Dữ liệu dòng<br/>ACK • PASS / FAIL"| E
        M -.->|"Tích hợp firmware"| E
    end

```

### 1. Google Colab — Huấn luyện mô hình trước khi triển khai

Notebook [`PCB_Train_1_Colab.ipynb`](PCB_Train_1_Colab.ipynb) đảm nhiệm việc chuẩn bị dữ liệu PCB, tạo các patch ảnh và huấn luyện MobileNetV2 để trích xuất vector đặc trưng embedding 32 chiều. Sau khi huấn luyện và đánh giá, mô hình được xuất sang định dạng TensorFlow Lite để tích hợp vào firmware ESP32-S3.

Model được firmware sử dụng là [`pcb_embedding_64_i8in_f32out.tflite`](ESP32S3_CAM/main/pcb_embedding_64_i8in_f32out.tflite), với đầu vào là patch RGB kích thước `64×64×3`, kiểu dữ liệu `int8`, và đầu ra là embedding 32 chiều kiểu `float32`. Quá trình huấn luyện trên Colab chỉ cần thực hiện khi muốn tạo hoặc cập nhật mô hình nền; không cần chạy lại mỗi lần khởi động thiết bị hoặc mỗi lần thực hiện Learn.

### 2. STM32F103C8 — Điều khiển phần cứng và điều phối quy trình

STM32F103C8 là bộ điều khiển trung tâm của trạm VEDC. Vi điều khiển tiếp nhận tín hiệu từ BUTTON và cảm biến LDR, điều khiển tốc độ/chiều quay MOTOR thông qua L298N, đóng ngắt RELAY cấp nguồn cho PCB, đọc dữ liệu INA219 và cập nhật trạng thái lên màn hình TFT.

Ngoài việc điều khiển phần cứng, STM32 còn quản lý trình tự Learn và Check. Khi cần xử lý ảnh hoặc đánh giá dữ liệu, STM32 gửi lệnh đến ESP32-S3 qua UART và chờ phản hồi tương ứng trước khi chuyển sang bước tiếp theo.

### 3. ESP32-S3 — Xử lý camera, AI và lưu dữ liệu chuẩn

ESP32-S3 tiếp nhận hình ảnh từ camera USB UVC dưới dạng MJPEG ở độ phân giải `640×480`. Firmware tìm vùng PCB trong ảnh, căn chỉnh thành ảnh RGB kích thước `640×448`, sau đó chia ảnh thành lưới `13×9`, tương ứng 117 patch. Mỗi patch có kích thước `64×64` và bước trượt 48 pixel.

Các patch được đưa lần lượt qua mô hình TFLite để trích xuất embedding. Trong chế độ Learn, ESP32-S3 sử dụng đặc trưng từ 5 ảnh PCB chuẩn để xây dựng Coreset Memory Bank và tính ngưỡng đánh giá ngoại quan. Trong chế độ Check, hệ thống so sánh điểm bất thường của từng patch với ngưỡng đã lưu để xác định vùng có khả năng lỗi.

### 4. Web UI — Theo dõi quá trình kiểm tra

ESP32-S3 tạo Wi-Fi Access Point và cung cấp giao diện Web tại địa chỉ mặc định `http://192.168.4.1`. Người vận hành có thể quan sát trạng thái Learn/Check, hình ảnh camera trực tiếp, ảnh PCB sau khi chuẩn hóa và các vị trí patch bị đánh dấu bất thường.

Web UI được sử dụng với mục đích quan sát và giám sát. Các thao tác chính như bắt đầu Learn, chụp mẫu, đo dòng và kiểm tra PCB vẫn được khởi phát thông qua các nút nhấn kết nối với STM32.

### Phân biệt hai bước huấn luyện và Learn

Trong VEDC có hai công đoạn dễ nhầm lẫn nhưng có chức năng khác nhau:

| Công đoạn | Thực hiện ở đâu | Kết quả tạo ra | Thời điểm thực hiện |
| --- | --- | --- | --- |
| Huấn luyện mô hình Embedding | Google Colab | Checkpoint và file model `.tflite` | Khi xây dựng hoặc cập nhật mô hình nền |
| Learn trên thiết bị | STM32 điều phối, ESP32-S3 xử lý | Memory Bank, ngưỡng ngoại quan và thống kê dòng điện được lưu trên ESP32-S3 | Khi cần lấy mẫu chuẩn cho PCB và điều kiện chụp đang sử dụng |

**Model TFLite** là mô hình trích xuất đặc trưng đã được tích hợp vào firmware. Chức năng **Learn không huấn luyện lại MobileNetV2**; thay vào đó, hệ thống thu thập dữ liệu từ PCB đạt chuẩn tại máy để tạo dữ liệu tham chiếu và xác định các ngưỡng phục vụ quá trình kiểm tra.

## 🔌 Phần cứng và đấu nối

### STM32F103C8

| Chân STM32 | Thiết bị/tín hiệu | Chức năng |
| --- | --- | --- |
| PB0 | Nút Learn | Bắt đầu chế độ lấy mẫu PCB chuẩn |
| PB1 | Nút Capture | Chụp từng ảnh mẫu trong quá trình Learn |
| PA1 | Nút Measure | Thực hiện đo từng mẫu dòng chuẩn trong Learn |
| PA2 | Nút Train | Yêu cầu ESP32-S3 tạo Memory Bank và các ngưỡng |
| PA3 | Nút Check | Bắt đầu chế độ kiểm tra PCB |
| PA4 | Nút Visual | Yêu cầu kiểm tra ngoại quan PCB đang dừng tại vị trí chụp |
| PA5 | Nút Power | Thực hiện đo dòng đối với PCB đã đạt ngoại quan |
| PA0 | LDR module, chân DO | Phát hiện PCB che tia laser; có tia = `0`, che = `1` |
| PA11 / PA12 | L298N IN1 / IN2 | Điều khiển chiều chạy băng chuyền |
| PA15 | L298N ENA | Điều khiển PWM TIM2_CH1 remap; cần tháo jumper ENA trên module L298N |
| PC14 | RELAY cấp nguồn PCB | Active low: `0` = bật, `1` = tắt |
| PB6 / PB7 | INA219 SCL / SDA | Giao tiếp I²C để đo dòng điện |
| PB10 / PB11 / PB12 | TFT ST7735 DC / RST / CS | Các tín hiệu điều khiển màn hình |
| PB13 / PB15 | TFT ST7735 SCK / MOSI | Giao tiếp SPI2 để hiển thị |
| PA6 / PA8 / PA7 | LED đỏ / vàng / xanh | Hiển thị trạng thái nguồn, Learn và Check |

### Liên kết STM32F103C8 ↔ ESP32-S3

Hai vi điều khiển trao đổi lệnh điều khiển, dữ liệu đo dòng và kết quả kiểm tra thông qua UART.

| STM32 USART1 | ESP32-S3 UART1 | Kết nối |
| --- | --- | --- |
| PA9 TX | GPIO18 RX | TX nối chéo RX |
| PA10 RX | GPIO17 TX | RX nối chéo TX |
| GND | GND | Nối chung MASS |

UART được cấu hình ở tốc độ **115200 baud, 8N1**. Ngoài kết nối UART, ESP32-S3 cần kết nối với camera USB UVC hỗ trợ MJPEG `640×480`. Firmware hiện được cấu hình cho board ESP32-S3 có **flash 16 MB và PSRAM Octal 8 MB**.

## 🚀 Trình tự vận hành

### 1. Khởi động hệ thống

Khi cấp nguồn, ESP32-S3 khởi tạo UART trước, sau đó lần lượt khởi tạo USB Host/UVC, Wi-Fi Access Point, Web UI, bộ xử lý patch ảnh, TFLite Micro và Memory Bank. Nếu flash đang có dữ liệu Learn hợp lệ, ESP32-S3 sẽ thử khôi phục để tiếp tục sử dụng.

STM32F103C8 khởi tạo các ngoại vi, màn hình TFT và chuyển sang trạng thái chờ thao tác. Hệ thống chỉ thực hiện các bước chụp ảnh và xử lý AI sau khi ESP32-S3 xác nhận các thành phần cần thiết đã sẵn sàng.

### 2. Learn — Lấy mẫu PCB đạt chuẩn

Chế độ Learn dùng để thu thập dữ liệu tham chiếu từ PCB đạt chuẩn trong điều kiện lắp đặt và chiếu sáng hiện tại.

1. Đặt PCB chuẩn vào vị trí kiểm tra, căn chỉnh camera phù hợp và nhấn **PB0**. STM32 gửi lệnh `LEARN_START` đến ESP32-S3. Sau khi nhận được xác nhận, ESP32-S3 bắt đầu một phiên Learn mới.
2. Nhấn **PB1** để thu thập từng ảnh mẫu, tổng cộng 5 ảnh. Với mỗi lần chụp, ESP32-S3 lấy frame từ camera, nhận diện và căn chỉnh PCB, chia ảnh thành các patch rồi trích xuất embedding. STM32 chỉ chuyển sang mẫu tiếp theo sau khi nhận `CAPTURE_ACK`.
3. Nhấn **PA1** để đo từng mẫu dòng, tổng cộng 5 mẫu. STM32 bật RELAY cấp nguồn, chờ hệ thống ổn định, đọc INA219 trong khoảng thời gian đo **500 ms**, sau đó tắt RELAY và gửi hai giá trị `Imax`, `Iavg` đến ESP32-S3. ESP32-S3 lưu dữ liệu và phản hồi `POWER_ACK`.
4. Sau khi đã có đủ 5 ảnh và 5 mẫu dòng, nhấn **PA2**. ESP32-S3 tạo Coreset Memory Bank, tính ngưỡng ngoại quan, giá trị trung bình và độ lệch chuẩn (σ) của `Imax` và `Iavg`, sau đó lưu dữ liệu Learn vào flash và phản hồi `TRAIN_DONE`. Màn hình TFT hiển thị số patch, kích thước Memory Bank và các ngưỡng đã tạo.

Trong trường hợp INA219 gặp lỗi I²C, màn hình yêu cầu người vận hành thực hiện lại thao tác đo. Nếu quá trình chụp ảnh, trích xuất đặc trưng hoặc tạo Memory Bank thất bại, ESP32-S3 gửi mã lỗi để STM32 hiển thị trạng thái tương ứng. Có thể nhấn **PB0** để bắt đầu lại phiên Learn.

### 3. Check — Kiểm tra PCB

Sau khi hoàn tất Learn, hệ thống có thể chuyển sang chế độ Check để kiểm tra lần lượt các PCB trên băng chuyền.

1. Nhấn **PA3** để bắt đầu phiên Check. STM32 gửi `CHECK_START` và chờ ESP32-S3 xác nhận. Khi nhận được ACK, băng chuyền bắt đầu chạy. Trong cấu hình firmware STM32 (`hw_config.h`), PWM mục tiêu được cấu hình ở **83%**, tần số khoảng **20 kHz** và tăng dần theo bước **1% mỗi 20 ms**.
2. Khi PCB đi đến vị trí kiểm tra, LDR tại PA0 phát hiện tia laser bị che liên tục trong **2 ms**. STM32 dừng motor để giữ PCB tại vị trí chụp. Hệ thống chỉ nhận PCB mới sau khi tia laser thông ổn định trong **300 ms**, nhằm hạn chế việc nhận diện lặp lại PCB cũ.
3. Nhấn **PA4** để yêu cầu kiểm tra ngoại quan. STM32 gửi lệnh `VISUAL_CHECK`; ESP32-S3 chụp ảnh, chuẩn hóa ảnh, chạy mô hình TFLite trên 117 patch và so sánh điểm bất thường với ngưỡng được tạo trong Learn. Nếu kết quả ngoại quan là **FAIL**, hệ thống lưu kết quả, bỏ qua bước đo dòng, gửi `CHECK_NEXT` và chuyển băng chuyền sang PCB tiếp theo.
4. Nếu kết quả ngoại quan là **PASS**, nhấn **PA5** để thực hiện kiểm tra dòng. STM32 bật RELAY, đọc `Imax` và `Iavg` từ INA219 rồi tắt RELAY. ESP32-S3 so sánh các giá trị đo với giá trị trung bình và độ lệch chuẩn (σ) đã lưu trong Learn và trả về `POWER_RESULT` PASS/FAIL. STM32 có ngưỡng bảo vệ quá dòng **1000 mA**; nếu vượt ngưỡng, hệ thống đánh dấu lỗi và ngắt RELAY.
5. Sau khi hoàn tất bước kiểm tra (đo dòng với PCB PASS hoặc bỏ qua đo dòng với PCB FAIL), STM32 gửi `CHECK_NEXT`. Băng chuyền chạy lại và hệ thống tiếp tục chờ cảm biến phát hiện PCB mới.

Nếu PCB tiếp theo đến trong lúc hệ thống đang chờ ACK, tác vụ đọc LDR vẫn có thể dừng MOTOR để giữ PCB tại vị trí kiểm tra. Khi xảy ra lỗi giao tiếp hoặc lỗi xử lý trong chế độ Check, STM32 dừng MOTOR, tắt RELAY và hiển thị lỗi trên TFT. Nhấn **PA3** để bắt đầu lại phiên Check.

**Lưu ý khi kiểm tra ảnh:** Camera cần quan sát được đầy đủ bốn cạnh của PCB. Thuật toán hiện tại tìm PCB dựa trên vùng màu xanh và yêu cầu frame đầu vào có độ phân giải `640×480`. Nếu không xác định được vùng PCB trong ảnh, ESP32-S3 sẽ trả về lỗi thay vì đưa ra kết luận PASS/FAIL.

## 🔄 Giao thức UART

Giao tiếp giữa STM32F103C8 và ESP32-S3 sử dụng frame có cấu trúc:

```text
0xAA | LEN | CMD | DATA | CRC8 | 0x55
```

Trong đó:

- `0xAA`: Byte bắt đầu frame.
- `LEN`: Số lượng byte trong trường DATA.
- `CMD`: Mã lệnh hoặc mã phản hồi.
- `DATA`: Dữ liệu đi kèm lệnh.
- `CRC8`: Mã kiểm tra lỗi, sử dụng đa thức `0x07`, tính trên các trường `LEN + CMD + DATA`.
- `0x55`: Byte kết thúc frame.

Các lệnh chính được sử dụng trong quá trình Learn và Check:

| STM32 → ESP32-S3 | Phản hồi từ ESP32-S3 | Chức năng |
| --- | --- | --- |
| `0x10 LEARN_START` | `0xFF ACK` | Bắt đầu phiên Learn |
| `0x11 CAPTURE_SAMPLE` | `0x91 CAPTURE_ACK` | Yêu cầu chụp một trong 5 ảnh PCB chuẩn |
| `0x12 POWER_SAMPLE[Imax,Iavg]` | `0x92 POWER_ACK` | Gửi một trong 5 mẫu dòng điện chuẩn |
| `0x13 TRAIN_START` | `0x93 TRAIN_DONE` | Yêu cầu tạo Memory Bank và các ngưỡng |
| `0x20 CHECK_START` | `0xFF ACK` | Bắt đầu phiên Check |
| `0x21 VISUAL_CHECK` | `0xA1 VISUAL_RESULT` | Yêu cầu kiểm tra ngoại quan PCB |
| `0x22 POWER_CHECK[Imax,Iavg]` | `0xA2 POWER_RESULT` | Gửi dữ liệu đo dòng để đánh giá |
| `0x23 CHECK_NEXT` | `0xFF ACK` | Hoàn tất PCB hiện tại và chuyển sang PCB tiếp theo |

Khi không thể xử lý lệnh, ESP32-S3 sử dụng mã `0x94 CMD_ERROR` để thông báo lỗi. Nếu STM32 chưa nhận được phản hồi, firmware có cơ chế gửi lại request theo chu kỳ. ESP32-S3 lưu phản hồi của transaction vừa xử lý để tránh việc một request bị gửi lặp làm chụp ảnh, tạo Memory Bank hoặc tăng số thứ tự PCB nhiều lần.

## 🛠️ Build, nạp và quan sát

### STM32F103C8

1. Mở Project [`STM32F102C8T6/MDK/ok.uvprojx`](STM32F102C8T6/MDK/ok.uvprojx) bằng **Keil µVision**.
2. Chọn target STM32F103C8 và thực hiện Build. Kiểm tra các cảnh báo hoặc lỗi biên dịch trước khi nạp chương trình.
3. Kết nối ST-Link với STM32 qua giao tiếp SWD và nạp firmware.
4. Trước khi nạp, kiểm tra cấu hình trong [`MDK/my_lib/hw_config.h`](STM32F102C8T6/MDK/my_lib/hw_config.h).

### ESP32-S3

Project sử dụng ESP-IDF và cấu hình hướng đến board ESP32-S3 N16R8, gồm flash 16 MB và PSRAM Octal 8 MB.

Mở thư mục [`ESP32S3_CAM/`](ESP32S3_CAM/) trong môi trường ESP-IDF đã cài đặt, sau đó chạy các lệnh:

```bash
idf.py set-target esp32s3
idf.py build
idf.py -p <PORT> flash monitor
```

Thay `<PORT>` bằng cổng serial của board, ví dụ `COM5` trên Windows. Nếu lệnh `set-target` tạo lại cấu hình project, cần kiểm tra lại dung lượng flash 16 MB, cấu hình PSRAM Octal, bảng phân vùng `partitions.csv` và các thiết lập trong `sdkconfig.defaults` trước khi nạp.

File model `.tflite` được khai báo trong `main/CMakeLists.txt` và được nhúng vào binary trong quá trình build. Sau khi nạp firmware, kết nối camera với cổng USB Host của ESP32-S3. Trong log khởi động cần kiểm tra camera UVC đã hoạt động ở chế độ MJPEG `640×480` và các module AI đã khởi tạo thành công.

ESP32-S3 phát Wi-Fi Access Point với tên mặc định **`VEDC_ESP32`**. Có thể thay đổi tên và mật khẩu trong `sdkconfig` hoặc thông qua `idf.py menuconfig`. Kết nối vào Access Point để kiểm tra đường truyền tới Web UI. Các thao tác điều khiển quy trình được thực hiện bằng BUTTON trên STM32.

### Notebook Google Colab

Notebook [`PCB_Train_1_Colab.ipynb`](PCB_Train_1_Colab.ipynb) trên Google Colab khi cần huấn luyện hoặc xuất lại mô hình AI. Notebook sử dụng Kaggle Secret `KAGGLE_API_TOKEN` để tải dữ liệu PCB từ Kaggle, chia dữ liệu theo `board_id`, tạo patch/ảnh phục vụ bài toán kiểm tra chất lượng, sau đó huấn luyện MobileNetV2 với classification loss và triplet loss.

Sau khi huấn luyện, notebook đánh giá embedding, lưu checkpoint và xuất các biến thể TensorFlow Lite. Firmware ESP32-S3 trong repository sử dụng biến thể **`64_i8in_f32out`**, tương ứng file `pcb_embedding_64_i8in_f32out.tflite`.

## 📊 Kết quả bước đầu

Notebook đã tạo được checkpoint và xuất các biến thể model TFLite để phục vụ triển khai trên ESP32-S3. Trong lần đánh giá được ghi nhận, mô hình phân loại **7 lớp đạt accuracy 79,31% trên 493 patch validation**. Bên cạnh đó, phép đánh giá điểm bất thường dựa trên embedding đạt **PR-AUC 0,9936**.

Tập validation của lần đánh giá này được xây dựng từ dữ liệu Kaggle, gồm **24 patch bình thường và 469 patch lỗi**. Vì vậy, các chỉ số trên phản ánh kết quả đánh giá mô hình trên tập patch đã chuẩn bị, **không đồng nghĩa với tỷ lệ PASS/FAIL của toàn bộ hệ thống khi kiểm tra PCB thực tế**.

Mục tiêu tiếp theo của VEDC là hoàn thiện chu trình vận hành có thể lặp lại: Người vận hành lấy mẫu PCB chuẩn bằng chức năng Learn, băng chuyền lần lượt đưa PCB vào vị trí kiểm tra, hệ thống đánh giá bất thường ngoại quan và sai lệch dòng điện, sau đó hiển thị kết quả để người vận hành kiểm tra và điều chỉnh ngưỡng khi cần.

Các chỉ tiêu cần tiếp tục đo đạc trên thiết bị thực tế gồm tỷ lệ báo lỗi sai, tỷ lệ bỏ sót lỗi, thời gian xử lý cho mỗi PCB và độ ổn định của hệ thống khi vận hành liên tục nhiều PCB.

## ⚠️ Lưu ý

- Thực hiện Learn lại khi thay đổi loại PCB, vị trí Camera hoặc điều kiện chiếu sáng đáng kể.
- Các ngưỡng ngoại quan và dòng điện cần được xác nhận trên phần cứng thực tế trước khi áp dụng.
- Accuracy và PR-AUC là kết quả validation trên dữ liệu Kaggle, không đại diện cho tỷ lệ PASS/FAIL của toàn trạm.
- Xác nhận ngưỡng bảo vệ quá dòng `1000 mA` phù hợp với nguồn cấp và PCB thử nghiệm.

## 🧪 Ứng dụng

VEDC được định hướng phục vụ các bài toán kiểm tra chất lượng PCB ở quy mô thử nghiệm và nghiên cứu, trong đó cần kết hợp đánh giá ngoại quan với kiểm tra một số thông số điện sau khi cấp nguồn.

Một số hướng ứng dụng của hệ thống:

- Hỗ trợ phát hiện các vùng bất thường trên bề mặt PCB bằng phương pháp thị giác máy.
- Kiểm tra dòng điện tiêu thụ của PCB sau khi vượt qua bước đánh giá ngoại quan.
- Theo dõi trạng thái kiểm tra theo từng bo mạch thông qua màn hình TFT và giao diện Web.
- Làm nền tảng thử nghiệm cho các hệ thống kiểm tra chất lượng PCB có sử dụng Embedded AI và IoT.

## 🔥 Hướng phát triển

Trong các giai đoạn tiếp theo, dự án có thể được mở rộng theo những hướng sau:

- **Cải thiện mô hình AI:** Bổ sung dữ liệu PCB thực tế, đa dạng lỗi và điều kiện ánh sáng; đánh giá lại khả năng phát hiện lỗi trên dữ liệu thu thập từ camera của hệ thống.
- **Tối ưu tốc độ xử lý:** Giảm thời gian tiền xử lý và suy luận trên ESP32-S3 để cải thiện thời gian kiểm tra cho mỗi PCB.
- **Nâng cao cơ cấu băng chuyền:** Cải thiện khả năng định vị, căn chỉnh và giữ PCB ổn định tại vị trí chụp.
- **Mở rộng giám sát Web:** Bổ sung lịch sử kiểm tra, thống kê PASS/FAIL và thông tin chi tiết theo từng PCB.
- **Đánh giá vận hành thực tế:** Đo tỷ lệ báo sai, bỏ sót lỗi, thời gian chu trình và độ ổn định khi chạy liên tục để hiệu chỉnh ngưỡng phù hợp.

## 👨‍💻 Công nghệ sử dụng

- **Vi điều khiển:** STM32F103C8, ESP32-S3.
- **Firmware STM32:** C, Keil µVision.
- **Firmware ESP32-S3:** ESP-IDF, C/C++.
- **Thị giác máy và AI:** Camera USB UVC, MobileNetV2, TensorFlow Lite Micro, Embedding và Coreset Memory Bank.
- **Huấn luyện mô hình:** Python, Google Colab, Kaggle.
- **Giao tiếp:** UART, I2C, SPI, USB UVC, Wi-Fi.
- **Thiết bị ngoại vi:** L298N, INA219, LDR, RELAY, TFT ST7735, LED và BUTTON.
- **Giao diện giám sát:** Web UI chạy trên ESP32-S3.
