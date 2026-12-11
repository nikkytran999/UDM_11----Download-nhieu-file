# UDM_11 – Download nhiều file (Multi-File Drag & Drop Downloader)

Ứng dụng Desktop theo mô hình Client–Server, cho phép người dùng xem danh sách file đang chia sẻ trên Server và **kéo – thả một hoặc nhiều file** vào khu vực Download để tải về qua TCP. Hỗ trợ hàng đợi, tải song song đa luồng, hiển thị tiến trình và tốc độ riêng cho từng file mà không làm treo giao diện.

## Công nghệ
- **Mã đề tài:** UDM_11
- **Học phần:** Lập trình Ứng dụng Mạng
- **Ngôn ngữ:** C++17 / C++20
- **Giao diện:** Qt 6 Widgets
- **Giao thức:** TCP, 2 kênh kết nối (Control Channel và Data Channels)

## Video demo

> 🔗 _Cập nhật link video (Public/Unlisted) tại đây_

## Thành viên nhóm 7

| STT | MSSV | Họ và tên | Vai trò / Phần phụ trách |
|-----|------|-----------|--------------------------|
| 1 | 077207011297 | Nguyễn Thanh Dũng | Nhóm trưởng/TV1 |
| 2 | 079206010102 | Huỳnh Gia Đức Huy | TV2 |
| 3 | 074206000503 | Đỗ Đình Tuyển | TV3 |
| 4 | 001206002164 | Nguyễn Văn Hiến | TV4 |

## Kiến trúc

Hệ thống tách thành **2 loại kết nối TCP** để luồng dữ liệu file lớn không làm nghẽn các lệnh điều khiển:

- **Control Connection (mặc định port 8080):** mỗi Client giữ 1 kết nối lâu dài để bắt tay, lấy danh sách file (`REQ_LIST`) và kiểm tra trạng thái kết nối.
- **Data Connections (mặc định port 8081):** mỗi file được tải trên một kết nối TCP riêng, do một Worker Thread phía Client mở. Tối đa **3 kết nối dữ liệu đồng thời** trên mỗi Client. Lỗi ở một file chỉ đóng socket của file đó, không ảnh hưởng các file khác.

```mermaid
flowchart LR
    subgraph Client["CLIENT (C++ / Qt 6)"]
        UI["UI Thread<br/>Server File List | Download Queue"]
        W1["Worker 1"]
        W2["Worker 2"]
        W3["Worker 3"]
    end
    subgraph Server["SERVER (C++17)"]
        CL["Control Listener :8080<br/>Quét SHARED_DIR, trả JSON"]
        DL["Data Listener :8081<br/>Gửi file theo khối 64 KB"]
    end
    UI <-- "REQ_LIST / RESP_LIST" --> CL
    W1 <-- "Data socket #1" --> DL
    W2 <-- "Data socket #2" --> DL
    W3 <-- "Data socket #3" --> DL
```

## Giao thức tầng ứng dụng

Mỗi bản tin gồm **header 5 byte** và phần payload:

```
[1 byte: MessageType] [4 byte: PayloadLength (uint32, Network Byte Order)] [N byte: Payload]
```

| Mã | Tên | Chiều | Payload | Ý nghĩa |
|----|-----|-------|---------|---------|
| `0x01` | `REQ_LIST` | Client → Server | Rỗng | Yêu cầu danh sách file trong thư mục chia sẻ |
| `0x02` | `RESP_LIST` | Server → Client | JSON UTF-8 | Mảng `{name, size, last_modified}` |
| `0x03` | `REQ_DOWNLOAD` | Client → Server | Tên file (UTF-8) | Gửi trên Data Socket vừa mở |
| `0x04` | `RESP_FILE_INFO` | Server → Client | 1B Status + 8B Size | `0x00` = OK kèm kích thước; `0x01` = lỗi kèm thông báo |
| `0x05` | `DATA_CHUNK` | Server → Client | Nhị phân ≤ 64 KB | Nội dung file, gửi lần lượt đến hết |
| `0x06` | `CANCEL_TRANSFER` | Client → Server | Rỗng | Hủy tải giữa chừng, Server đóng Data Socket |

## Chức năng chính

- Kết nối tới Server với IP/port nhập trên giao diện, đèn trạng thái Connected / Disconnected.
- Hiển thị danh sách file trên Server (tên, kích thước, thời gian cập nhật), nút **Refresh**.
- Chọn nhiều file (Ctrl/Shift) và **kéo thả** sang khu vực Download.
- Tải song song tối đa 3 file, các file còn lại tự xếp hàng và chạy tiếp khi có luồng trống.
- Mỗi file hiển thị: dung lượng đã nhận / tổng, thanh tiến trình %, tốc độ tức thời (cập nhật mỗi 500 ms), trạng thái (Queued, Downloading, Completed, Failed/Canceled) và nút **Hủy** riêng.
- Xử lý file trùng tên theo lựa chọn: **Tự động đổi tên** (mặc định, ví dụ `report (1).pdf`), **Ghi đè**, hoặc **Bỏ qua**.
- Ghi dữ liệu vào file tạm `.part`, chỉ đổi thành tên chính thức khi nhận **đủ số byte**; hủy hoặc lỗi thì xóa file tạm.
- Server chặn **Path Traversal** (ví dụ `../../secret.txt`): đường dẫn phải nằm trong `SHARED_DIR`, vi phạm thì trả lỗi và ghi log cảnh báo.
- Mọi socket có timeout nhận (10 giây); Server hoặc mạng ngắt đột ngột thì Client báo mất kết nối, dọn file tạm, không crash.
- Server ghi log có timestamp: kết nối, ngắt kết nối, tải file, hủy, lỗi.

## Giới hạn và ngoài phạm vi

- Tối đa **3 file tải đồng thời** trên mỗi Client (`MAX_CONCURRENT_DOWNLOADS = 3`).
- **Không** hỗ trợ Tạm dừng / Tiếp tục (Pause/Resume) và không khôi phục phiên tải sau khi tắt ứng dụng (thuộc phạm vi đề tài UDM_13).
- Server chỉ liệt kê file ở cấp đầu của `SHARED_DIR`; bỏ qua thư mục con và file ẩn.

## Yêu cầu môi trường

- Trình biên dịch hỗ trợ **C++17** trở lên (MSVC 2019+, MinGW-w64, GCC 9+ hoặc Clang 10+)
- **Qt 6** (module Widgets) – chỉ cần cho Client
- **CMake** 3.16+ (hoặc mở bằng Qt Creator)
- Windows (Winsock2) hoặc Linux (POSIX socket)

## Cấu hình

IP, port và các tham số khác được đọc từ file cấu hình, **không hard-code** trong mã nguồn.

`Code/Server/server_config.ini`

```ini
CONTROL_PORT=8080
DATA_PORT=8081
SHARED_DIR=./shared
SOCKET_TIMEOUT_SEC=10
```

`Code/Client/client_config.ini`

```ini
SERVER_IP=127.0.0.1
CONTROL_PORT=8080
DATA_PORT=8081
MAX_CONCURRENT_DOWNLOADS=3
SAVE_DIR=./downloads
SOCKET_TIMEOUT_SEC=10
```

Khi chạy trên hai máy khác nhau, sửa `SERVER_IP` thành IP LAN của máy Server và mở port 8080, 8081 trên tường lửa.

## Build và chạy

### Server

```bash
cd Code/Server
cmake -B build
cmake --build build --config Release
./build/Server            # Windows: build\Release\Server.exe
```

Đặt các file cần chia sẻ vào thư mục `SHARED_DIR` trước khi chạy.

### Client

```bash
cd Code/Client
cmake -B build -DCMAKE_PREFIX_PATH=<đường-dẫn-Qt6>
cmake --build build --config Release
./build/Client            # Windows: build\Release\Client.exe
```

Hoặc mở `Code/Client/CMakeLists.txt` bằng **Qt Creator** rồi bấm Run.

### Sử dụng

1. Chạy Server trước, sau đó chạy Client (hai tiến trình riêng, có thể trên hai máy).
2. Kiểm tra IP/port trên Client, bấm **Kết nối**; danh sách file hiện ở bảng bên trái.
3. Chọn thư mục lưu và chế độ xử lý trùng tên.
4. Chọn một hoặc nhiều file, kéo sang khu vực Download bên phải và thả chuột.
5. Theo dõi tiến trình, bấm **Hủy** nếu muốn dừng một file.

## Kiểm thử

Chi tiết test case, log và ảnh bằng chứng nằm trong thư mục [`Extra/`](Extra/).

| Mã | Nhóm | Kịch bản | Kết quả kỳ vọng |
|----|------|----------|-----------------|
| TC-01 | Functional | Kéo thả 1 file | Tải đủ 100%, đổi `.part` thành tên gốc, nội dung khớp file gốc |
| TC-02 | Functional | Kéo thả 6 file | 3 file tải song song, 3 file xếp hàng và tự chạy tiếp |
| TC-03 | Functional | Tải file trùng tên với 3 chế độ | Đổi tên / ghi đè / bỏ qua đúng lựa chọn |
| TC-04 | Fault Isolation | Hủy 1 trong 3 file đang tải | Chỉ file đó dừng và xóa `.part`, 2 file kia hoàn tất |
| TC-05 | Invalid Data | Gửi `REQ_DOWNLOAD` với `../../secret.txt` | Server từ chối, trả Status `0x01`, ghi log cảnh báo |
| TC-06 | Disconnect | Tắt Server khi đang tải | Client không treo/crash, dọn `.part`, báo mất kết nối |
| TC-07 | Performance (nhẹ) | 1 Client tải 20 file × 1 MB | Đo MB/s, độ trễ, CPU/RAM; tỷ lệ lỗi 0% |
| TC-08 | Stress (nặng) | 3 Client, mỗi Client tải 3 file × 200 MB | Server ổn định với 9 luồng dữ liệu; tỷ lệ lỗi 0% |

## Cấu trúc repository

```
├── Code/
│   ├── Shared/        # Protocol.h, SocketUtils (sendAll/recvAll), ConfigParser
│   ├── Server/        # main.cpp, FileServer, Logger, server_config.ini
│   └── Client/        # main.cpp, MainWindow, DropZoneWidget, DownloadWorker, client_config.ini
├── DOCX/              # Báo cáo dự án
├── PPTX/              # Slide thuyết trình
├── Extra/             # Test case, log hiệu năng, ảnh chụp màn hình
├── .gitignore
└── README.md
```
