> 🌐 **Ngôn ngữ / Language:** **[🇬🇧 English](../README.md)** *([`MD/README.en.md`](README.en.md))* | **🇻🇳 Tiếng Việt**

# UniCam — Bật Webcam Tích Hợp Cho Laptop Intel Gen 10 Trên macOS (OpenCore)

**UniCam** giúp bật lại webcam tích hợp trên các dòng laptop mỏng nhẹ chạy chip **Intel thế hệ 10 (Ice Lake)** khi cài Hackintosh macOS — trường hợp mà macOS thường báo *"Không tìm thấy camera được kết nối"*.

- **Không cài bất cứ gì vào macOS:** Bạn chỉ cần chép **2 file** vào phân vùng **OpenCore `EFI`** (`UniCam.kext` + 1 file nhỏ `SSDT-CAM` cho dòng máy của bạn). Không app chạy nền, không LaunchDaemon, không cần biết lập trình.
- **Hoạt động như webcam Mac thật:** Dùng thẳng trong **Photo Booth, FaceTime, Zoom, Google Meet, Microsoft Teams, QuickTime Player, Safari, Chrome**; tự động bật/tắt **đèn trắng báo camera (Privacy LED)** và tự chạy lại bình thường sau khi **Sleep / Wake** (gập mở máy).
- **1 bản duy nhất cho macOS 13 → 26:** Tải đúng 1 file `UniCam.kext` dùng chung cho **macOS 13 Ventura, 14 Sonoma, 15 Sequoia và 26 Tahoe** (firmware Intel đã được đóng gói sẵn bên trong).
- **Đã kiểm chứng thực tế:** Chạy mượt 100% trên **Dell XPS 13 7390 2-in-1** (`macOS 26.7.2 Tahoe`, OpenCore `1.0.9`), đồng thời tích hợp sẵn driver để người dùng có máy thật cùng thử nghiệm trên các laptop Intel Gen 10 Ice Lake (`8086:8a19`) khác (như camera trước Surface Pro 7 / Surface Book 3, Lenovo Yoga C940-14IIL, HP Spectre x360 13-aw0xxx, Dell Latitude 9410 / 9510 2-in-1).

---

## 1. Kiểm Tra Nhanh Trong 30 Giây: Máy Bạn Có Cần UniCam Không?

### Vì sao có máy cần UniCam (còn đa số máy khác thì không)
- Phần lớn laptop nối webcam bên trong qua chuẩn USB thông thường — những máy này đã nhận sẵn webcam trên macOS (hoặc chỉ cần map cổng USB) nên **không cần UniCam**.
- Một số dòng laptop siêu mỏng **Intel Gen 10 Ice Lake** nối thẳng cảm biến camera vào chip xử lý **Intel IPU4P (`8086:8a19`)**, nên macOS không thể tự nhận ra nếu thiếu UniCam.

### Cách kiểm tra máy bạn có Intel IPU4P hay không
- **Trên macOS:** Mở **Terminal** (`Cmd + Space` → gõ `Terminal` → nhấn `Enter`), dán dòng lệnh sau rồi nhấn `Enter`:
  ```bash
  ioreg -l | grep -i 8a19
  ```
  - **Nếu có dòng chữ chứa `8a19` hiện ra:** Máy bạn đúng là Intel IPU4P — hãy xem tiếp **Mục 2**!
  - **Nếu không hiện gì cả:** Máy bạn không dùng Intel IPU4P và không cần cài UniCam (xem thêm Mục 4.3).
- **Trên Windows (nếu máy cài song song):** Mở **Device Manager → System devices**, kiểm tra xem có thiết bị Intel camera/IPU nào mang Hardware ID chứa `PCI\VEN_8086&DEV_8A19` không.

### Bạn cần chuẩn bị sẵn những gì
- **macOS 13 Ventura, 14 Sonoma, 15 Sequoia hoặc 26 Tahoe** *(macOS 12 Monterey trở xuống không hỗ trợ)*.
- **OpenCore Bootloader** (`0.9.5+`; khuyên dùng `1.0.2+` cho Sequoia/Tahoe; đã test trên `1.0.9`).
- **`Lilu.kext`** (`1.6.7+`; `1.7.0+` cho Sequoia/Tahoe) và **`VoodooI2C.kext`** (`2.8+`; `2.9+` cho Sequoia/Tahoe) đang có sẵn trong `EFI/OC/Kexts/` *(hầu hết máy Hackintosh đã cài sẵn 2 kext này để chạy trackpad/cảm ứng)*.
- **Trong BIOS:** Vào BIOS của laptop và chắc chắn mục *Camera / Integrated Webcam* đang **Enabled (Bật)**.

---

## 2. Hướng Dẫn Cài Đặt Từng Bước (Không Cần Biết Lập Trình)

### Bước 1: Tải file `UniCam.kext` đã đóng gói sẵn
1. Mở trang **[UniCam Releases](https://github.com/devduong/UniCam/releases)**.
2. Tải file **`UniCam-1.0.1-RELEASE.zip`** (hoặc **`UniCam.kext.zip`**) ở bản phát hành mới nhất và nhấp đúp để giải nén.
3. Giữ lại thư mục **`UniCam.kext`** *(firmware camera của Intel đã được gói sẵn bên trong — không cần cài Xcode hay tải thêm gì khác)*.

---

### Bước 2: Lấy file `SSDT-CAM` riêng cho dòng máy của bạn

Mỗi dòng laptop nối công tắc nguồn camera và đèn LED báo quay vào những chân mạch khác nhau; file `.aml` nhỏ này báo cho UniCam biết đúng sơ đồ chân của máy bạn.

> [!IMPORTANT]
> **Chỉ làm ĐÚNG 1 trong 2 trường hợp dưới đây** *(không làm cả hai)*:

#### Trường hợp A — Bạn dùng Dell XPS 13 7390 2-in-1 *(Có sẵn — mất 10 giây)*
- Lấy ngay file **`SSDT-CAM-Dell7390.aml`** nằm trong file `.zip` vừa tải ở trang **[Releases](https://github.com/devduong/UniCam/releases)** (hoặc lấy tại [`acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml`](../acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml)).
- Chuyển thẳng sang **Bước 3**!

#### Trường hợp B — Laptop Intel Gen 10 (`8086:8a19`) khác *(Dùng công cụ chọn menu — không cần viết code)*
1. Tải toàn bộ mã nguồn dự án trên GitHub (**Code → Download ZIP**) rồi giải nén.
2. Tải **[`MaciASL.app`](https://github.com/acidanthera/MaciASL/releases)**, giải nén và kéo **`MaciASL.app`** vào thư mục **`/Applications`** *(công cụ sẽ tự dùng MaciASL ở chế độ nền để lưu file `.aml`)*.
3. Mở thư mục **[`acpi/`](../acpi/README.md)**, **nhấp chuột phải** vào [`UniCam-SSDT.command`](../acpi/UniCam-SSDT.command) → chọn **Open** → bấm **Open** *(nhấp chuột phải để vượt qua cảnh báo bảo mật của macOS)*.
4. Trên menu đánh số trong cửa sổ Terminal, thực hiện **2 lượt tự động dò chân**:
   - **Lượt 1 (đọc sơ đồ chân từ BIOS):** Gõ **`1`** rồi nhấn `Enter` (cứ nhấn `Enter` ở các câu hỏi để chọn giá trị máy tự nhận). Finder sẽ mở sẵn file **`acpi/output/SSDT-CAM-DUMP.aml`**. Chép file này vào `EFI/OC/ACPI/`, bật trong `config.plist`, rồi **Khởi động lại (Restart)** máy.
   - **Lượt 2 (tạo file hoàn chỉnh cho máy bạn):** Sau khi máy khởi động lại, mở lại `UniCam-SSDT.command`, gõ **`2`** rồi nhấn `Enter`, sau đó chọn đúng mã cảm biến camera trong danh sách. Finder sẽ mở sẵn file thành phẩm **`acpi/output/SSDT-CAM-<TenMay>.aml`**!
   - **Dọn gọn sau khi xong:** Nhớ **tắt (`Enabled = False`) hoặc xóa `SSDT-CAM-DUMP.aml`** trong `config.plist` — chỉ giữ lại `SSDT-CAM-<TenMay>.aml`!
   - *(Mẹo: Mục **`[4]`** cho phép tự nhập thông số nếu bạn đã biết sẵn sơ đồ chân.)*

---

### Bước 3: Chép 2 file vào OpenCore `EFI` và Khởi động lại

1. **Mount phân vùng `EFI` OpenCore** của bạn (bằng OpenCore Auxiliary Tools, MountEFI hoặc ProperTree) rồi chép 2 file vào đúng vị trí như sơ đồ sau:
   ```text
   EFI/
   └── OC/
       ├── ACPI/
       │   └── SSDT-CAM-<TenMay>.aml         <-- Bỏ file .aml của máy bạn vào đây
       ├── Kexts/
       │   ├── Lilu.kext                     <-- Số 1 trong config.plist
       │   ├── VoodooI2C.kext                <-- Số 2..4 (gồm plugin Services & GPIO)
       │   └── UniCam.kext                   <-- Số 5 (BẮT BUỘC đứng SAU VoodooI2C.kext)
       └── config.plist
   ```
2. **Khai báo 2 file trong `EFI/OC/config.plist`:**
   - **Cách nhanh và dễ nhất (ProperTree):** Mở `config.plist` bằng **ProperTree**, nhấn **`Cmd + R`** (*File → OC Snapshot*) rồi chọn thư mục `EFI/OC` — ProperTree tự động thêm file SSDT và xếp đúng thứ tự mọi kext! Nhấn **`Cmd + S`** để lưu.
   - **Nếu kiểm tra thủ công (OpenCore Auxiliary Tools / ProperTree):** Kiểm tra 2 mục sau:
     - **`ACPI → Add`**: `SSDT-CAM-<TenMay>.aml` đang **`Enabled = True`** *(và `SSDT-CAM-DUMP.aml` đã tắt hoặc xóa)*.
     - **`Kernel → Add`**: Bảo đảm 5 mục sau đều **`Enabled = True`** theo **đúng thứ tự từ trên xuống dưới**:
       1. `Lilu.kext`
       2. `VoodooI2CServices.kext` *(nằm bên trong `VoodooI2C.kext`)*
       3. `VoodooGPIO.kext` *(nằm bên trong `VoodooI2C.kext`)*
       4. `VoodooI2C.kext`
       5. **`UniCam.kext`** *(bắt buộc xếp **SAU** `VoodooI2C.kext`!)*
3. **Bước an toàn nên chạy trước khi đẩy/rút ổ `EFI`** *(ngăn macOS Spotlight ghi đè làm hỏng file kext trên phân vùng FAT32)*:
   ```bash
   touch "/Volumes/EFI/.metadata_never_index" && dot_clean -m "/Volumes/EFI"
   ```
   *(Nếu phân vùng EFI trong Finder hiện tên khác như `NO NAME`, hãy đổi `/Volumes/EFI` thành `/Volumes/NO NAME`.)*
4. **Khởi động lại (Restart) máy** rồi mở **Photo Booth**, **FaceTime** hoặc **Zoom**! Chọn camera **"Integrated Webcam HD"** — hình ảnh trực tiếp sẽ hiện lên và đèn trắng báo camera sẽ tự sáng khi đang quay.

---

## 3. Xử Lý Sự Cố & Câu Hỏi Thường Gặp (FAQ)

### 1. Photo Booth báo *"There is no connected camera"* (Không có camera nào được kết nối)
- **Kiểm tra BIOS:** Đảm bảo mục camera tích hợp đang **Enabled (Bật)** trong BIOS.
- **Kiểm tra thứ tự kext trong `config.plist`:** Phải đúng thứ tự `Lilu.kext` → `VoodooI2CServices.kext` → `VoodooGPIO.kext` → `VoodooI2C.kext` → `UniCam.kext` và tất cả đều `Enabled = True`.
- **Kiểm tra phiên bản macOS:** UniCam cần **macOS 13 Ventura trở lên**. Nếu bạn đang test bản macOS beta/mới hơn macOS 26 Tahoe, hãy thêm **`-unicambeta`** vào `boot-args`.
- **Đang thử nghiệm laptop thuộc Mục 4.2?** Hãy thêm **`-unicamdbg`** vào `boot-args` để bật nhật ký chẩn đoán và chế độ dự phòng khi tinh chỉnh `SSDT-CAM`.

### 2. Camera có nhận hoặc đèn trắng có sáng, nhưng màn hình đen hoặc hiện bảng sọc màu
- Kiểm tra lại `config.plist` chắc chắn bạn đã **tắt hoặc xóa `SSDT-CAM-DUMP.aml`**, chỉ bật `SSDT-CAM-<TenMay>.aml`.
- Kiểm tra tình trạng UniCam bằng **Terminal**:
  ```bash
  ioreg -r -n UniCamBridgeService -d 1 | grep -E "UniCamStatus|UniCamEmbeddedFwValid"
  ```
  - Nếu hiện `"UniCamStatus" = "ready"` và `"UniCamEmbeddedFwValid" = Yes` nghĩa là driver và firmware đã nạp sạch sẽ.
  - Nếu thấy `"degraded_corrupt_fw"`, file `UniCam.kext` trên phân vùng FAT32 EFI đã bị Spotlight hoặc quá trình chép làm hỏng — hãy chép lại bản `UniCam.kext` mới vào `EFI/OC/Kexts/` và chạy lại lệnh `.metadata_never_index` + `dot_clean -m` ở Bước 3.

### 3. macOS chặn không cho mở `UniCam-SSDT.command` hoặc `Build-UniCam.command` (*"nhà phát triển không xác định"*)
- **Nhấp chuột phải** (hoặc giữ `Control` + click) vào file `.command` → chọn **Open** → bấm **Open**.
- Hoặc mở **System Settings → Privacy & Security**, kéo xuống dưới và bấm **Open Anyway**.

### 4. Cách tắt tạm UniCam khi khởi động mà không cần xóa file khỏi EFI
- Tại màn hình chọn boot của OpenCore hoặc trong `config.plist` → `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`, thêm cờ **`-unicamoff`**.

---

## 4. Danh Sách Laptop Hỗ Trợ & Tương Thích

### 4.1. Đã Kiểm Chứng Hoạt Động Thực Tế

| Dòng Máy | CPU / Chip Camera | Mạch Nguồn & Cảm Biến | Trạng Thái & File Có Sẵn |
| :--- | :--- | :--- | :--- |
| **Dell XPS 13 7390 2-in-1** *(bản xoay gập 2-in-1)* | Intel Gen 10 Ice Lake<br>**IPU4P `8086:8a19`** | Discrete GPIO + Privacy LED + **OmniVision `OV01A10`** (`OVTI01A0`, `1280x800`) | **Đã chạy thực tế** (Photo Booth + Privacy LED + Sleep/Wake trên macOS 26.7.2 Tahoe, OpenCore `1.0.9`). Dùng ngay [`SSDT-CAM-Dell7390.aml`](../acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml). |

### 4.2. Đã Tích Hợp Sẵn — Chờ Cộng Đồng Có Máy Thật Xác Nhận (`8086:8a19`)

UniCam đã tích hợp sẵn driver cho cả 2 kiểu mạch nguồn (Discrete GPIO và TI `TPS68470` PMIC), cả 2 chuẩn MIPI PHY và 6 cảm biến OmniVision. Nếu bạn có các laptop **Intel IPU4P (`8086:8a19`)** dưới đây, rất hoan nghênh bạn thử Bước 1 & Bước 2 và phản hồi kết quả:

| Tổ Hợp Phần Cứng (`8086:8a19`) | Ví Dụ Dòng Laptop | Driver Đã Có Sẵn | Điểm Cần Xác Nhận Trên Máy Thật |
| :--- | :--- | :--- | :--- |
| **IPU4P + `TPS68470` PMIC + `OV5693`** | **Microsoft Surface Pro 7** *(camera trước)*, **Surface Book 3** *(13.5" / 15" Ice Lake)* | [`Tps68470PowerHal`](../kexts/UniCam/src/Core/BoardHal/Tps68470PowerHal.cpp) + [`OV5693Driver`](../kexts/UniCam/src/Core/Sensors/OV5693Driver.cpp) (`INT33BE`)<br>*(Camera sau `OV8865` & IR `OV7251` chưa hỗ trợ)* | Bus/địa chỉ I2C của PMIC, chân reset/nguồn, cổng và số làn MIPI. |
| **IPU4P + GPIO / `TPS68470` + `OV01A10` / `OV01A1B`** | Các biến thể **Dell XPS / Latitude Ice Lake 2-in-1**, **HP / Lenovo Ice Lake-U** bản camera HD MIPI | [`OV01A10Driver`](../kexts/UniCam/src/Core/Sensors/OV01A10Driver.cpp) (`OVTI01A0` / `OVTI01AB`) | Sơ đồ chân từ `UniCam-SSDT.command`, góc xoay `0`/`180` và cổng MIPI. |
| **IPU4P + GPIO / `TPS68470` + `OV2740` / `OV02C10`** | Cấu hình MIPI (không phải USB) trên **Lenovo Yoga C940-14IIL**, **HP Spectre x360 13-aw0xxx**, **Dell Latitude 9410 / 9510 2-in-1** | [`OV2740Driver`](../kexts/UniCam/src/Core/Sensors/OV2740Driver.cpp) (`INT3474`/`OVTI2740`) + [`OV02C10Driver`](../kexts/UniCam/src/Core/Sensors/OV02C10Driver.cpp) (`OVTI02C1`) | Tần số link (`360`/`180` hay `400 MHz`), số làn (`1` hay `2`) và cân bằng màu. |
| **IPU4P + GPIO / `TPS68470` + `OV5675`** | Laptop mỏng nhẹ Ice Lake dùng cảm biến 5MP `OV5675` (`OVTI5675` / `INT3476`) | [`OV5675Driver`](../kexts/UniCam/src/Core/Sensors/OV5675Driver.cpp) | Khả năng nhận ID `0x5675` qua I2C, đồng bộ PHY `450 MHz` và màu Bayer. |

> [!TIP]
> **Bạn muốn thử nghiệm một trong các máy ở Mục 4.2?**
> 1. Kiểm tra `ioreg -l | grep -i 8a19` có ra kết quả hay không.
> 2. Làm theo **Bước 1 & Bước 2** ở trên và thêm **`-unicamdbg`** vào `boot-args` *(thêm cả **`-unicambeta`** nếu chạy trên `Darwin >= 26`)*.
> 3. Nếu hình chưa lên ngay, mở Terminal chạy 2 lệnh sẵn có của macOS dưới đây rồi gửi kèm file `acpi/output/pinout_decoded.json` lên GitHub Issue:
>    ```bash
>    ioreg -r -n UniCamBridgeService -d 4 && log show --last 5m --predicate 'eventMessage CONTAINS[c] "UniCam"'
>    ```

### 4.3. Các Dòng Máy Không Cần Hoặc Chưa Hỗ Trợ
- **Webcam USB thông thường *(không cần UniCam)*:** Đa số laptop Intel — bao gồm **Dell XPS 13 7390 bản thường (không phải 2-in-1)**, các máy **Gen 10 Comet Lake**, và mọi máy có webcam gắn qua USB nội bộ (`XHC`) — đã chạy sẵn hoặc chỉ cần `USBMap`.
- **Intel `IPU3` (Gen 7–9)** *(vd: Surface Go 1/2/3, Dell Latitude 5285 / 7212; PCI ID `8086:1919` / `8086:5919`)*: Chưa hỗ trợ.
- **Intel `IPU6` (Gen 11–14)** *(vd: Dell XPS 13 9310/9315/9320, Surface Pro 7+/8/9; PCI ID `8086:9a19` / `8086:465d` / `8086:a75d`)*: Chưa hỗ trợ.
- **macOS 12 Monterey trở xuống:** Không hỗ trợ (yêu cầu macOS 13 Ventura trở lên).

---

## 5. Tùy Chọn Nâng Cao: Tự Biên Dịch, Cờ Boot & Hướng Dẫn Cho Lập Trình Viên

Người dùng thông thường **không cần** làm bất kỳ mục nào trong phần này.

### 5.1. Tự Biên Dịch `UniCam.kext` Bằng 1 Click
Nếu muốn tự biên dịch `UniCam.kext` từ mã nguồn thay vì tải sẵn ở Releases:
1. Mở thư mục **[`kexts/`](../kexts/README.md)**, **nhấp chuột phải** vào [`Build-UniCam.command`](../kexts/Build-UniCam.command) → chọn **Open** → bấm **Open**.
2. Nếu máy chưa có bộ biên dịch của Apple, cửa sổ cài *Xcode Command Line Tools* sẽ tự bật lên — bấm **Install**, đợi cài xong rồi chạy lại `Build-UniCam.command`.
3. Script sẽ tự tải và kiểm tra SHA-256 firmware chính thức của Intel/Microsoft (`42.18362.3.16827`), gói vào trong kext, biên dịch và mở sẵn **`kexts/UniCam/build/UniCam.kext`** trong Finder.

### 5.2. Bảng Cờ `boot-args` Của OpenCore
Thêm vào `config.plist` → `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`:

| Cờ `boot-args` | Tác Dụng | Khi Nào Dùng |
| :--- | :--- | :--- |
| *(trống — mặc định)* | Chỉ bật khi máy có đủ Ice Lake `IPU4P (8086:8a19)` + `SSDT-CAM` + cảm biến hỗ trợ trên macOS 13–26; tự nằm yên nếu không khớp. | Dùng hằng ngày ổn định. |
| **`-unicamdbg`** | Bật log kernel chi tiết và giữ UVC dự phòng trên máy `IPU4P` khi dò SSDT. | Test máy mới (Mục 4.2) hoặc chẩn đoán màn hình đen. |
| **`-unicamtest`** | Ép bật Virtual UVC (`Integrated Webcam HD` xuất bảng sọc màu) kể cả khi không có phần cứng `IPU4P` hay `SSDT-CAM`. | Test tầng `UVCAssistant` / app gọi camera. |
| **`-unicambeta`** | Cho phép nạp kext trên các bản macOS mới/beta chưa kiểm chứng (`Darwin >= 26`). | Thử nghiệm macOS mới hơn macOS 26 Tahoe. |
| **`-unicamoff`** | Tắt hoàn toàn mọi dịch vụ của `UniCam.kext` ngay lúc `probe()`/`start()`. | Công tắc tắt khẩn cấp khi boot gặp sự cố. |

### 5.3. Phiên Bản Đã Kiểm Chứng, Điểm Mở Rộng Code & Cấu Trúc Thư Mục
- **Bộ phiên bản đã chạy thực tế:** OpenCore `1.0.9` *(tối thiểu `0.9.5`, `1.0.2+` cho Sequoia/Tahoe)*, `Lilu.kext` `1.7.2` *(`>= 1.6.7`, `1.7.0+` cho 15/26)*, `VoodooI2C.kext` `2.9.1` *(+ `VoodooI2CServices.kext` `1.0`, `VoodooGPIO.kext` `1.1`)*, `UniCam.kext` `1.0.1` *(KPI macOS 13.0+)*.
- **Mở rộng mã nguồn cho lập trình viên:**
  - **Thêm cảm biến MIPI mới:** Kế thừa [`ISensorDriver.hpp`](../kexts/UniCam/src/Core/Sensors/ISensorDriver.hpp), đăng ký `_HID`/`compat` trong [`SensorRegistry.cpp`](../kexts/UniCam/src/Core/Sensors/SensorRegistry.cpp) và thêm vào [`kexts/UniCam/Makefile`](../kexts/UniCam/Makefile).
  - **Thêm PMIC nguồn I2C:** Triển khai [`IBoardPowerHal.hpp`](../kexts/UniCam/src/Core/BoardHal/IBoardPowerHal.hpp) (tham khảo [`Tps68470PowerHal.cpp`](../kexts/UniCam/src/Core/BoardHal/Tps68470PowerHal.cpp)).
  - **Thêm thế hệ IPU (`IPU3`/`IPU6`):** Triển khai [`IIpuIsysHal.hpp`](../kexts/UniCam/src/IPU/Hal/IIpuIsysHal.hpp) và thêm PCI ID vào [`Info.plist`](../kexts/UniCam/Info.plist).

```bash
# Biên dịch toàn bộ & kiểm tra tính toàn vẹn (ACPI Dell 7390 + UniCam.kext)
make clean && make verify

# Xem trạng thái dịch vụ IORegistry & log debug (-unicamdbg)
ioreg -r -n UniCamBridgeService -d 4
log show --last 5m --predicate 'eventMessage CONTAINS[c] "UniCam"'
```

- **[`kexts/`](../kexts/README.md)** — Mã nguồn `UniCam.kext`, `Build-UniCam.command`, script firmware và hồ sơ cảm biến.
- **[`acpi/`](../acpi/README.md)** — Công cụ `UniCam-SSDT.command`, `SSDT-CAM-DUMP.aml`, [`templates/`](../acpi/templates/SSDT-CAM-Static.dsl) và [`boards/`](../acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.dsl).
- **[`MD/`](README.en.md)** — Tài liệu đa ngôn ngữ ([`README.en.md`](README.en.md), [`README.vi.md`](README.vi.md)).
- **[`Makefile`](../Makefile)** — Các lệnh biên dịch và kiểm tra ở thư mục gốc (`make clean && make verify`).
