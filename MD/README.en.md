> 🌐 **Language / Ngôn ngữ:** **🇬🇧 English** *([Root README](../README.md))* | **[🇻🇳 Tiếng Việt](README.vi.md)**

# UniCam — Built-in Webcam Enabler for 10th-Gen Intel Laptops on macOS (OpenCore)

**UniCam** turns on the built-in webcam on thin-and-light **10th-Gen Intel (Ice Lake)** Hackintosh laptops where macOS normally says *"There is no connected camera"*.

- **Nothing installed into macOS:** You only place **2 files** into your **OpenCore `EFI` folder** (`UniCam.kext` + a small `SSDT-CAM` file for your laptop). No apps, no background services, and no coding required.
- **Works like a real Mac webcam:** Works out of the box in **Photo Booth, FaceTime, Zoom, Google Meet, Microsoft Teams, QuickTime Player, Safari, and Chrome**, automatically turns the **white camera privacy light (LED)** on/off, and automatically recovers after **Sleep / Wake**.
- **Works across macOS 13 → 26:** One single `UniCam.kext` download works on **macOS 13 Ventura, 14 Sonoma, 15 Sequoia, and 26 Tahoe** (with Intel firmware already packed inside).
- **Tested & Verified:** Confirmed 100% working on **Dell XPS 13 7390 2-in-1** (`macOS 26.7.2 Tahoe`, OpenCore `1.0.9`), with built-in drivers ready to test on other Intel 10th-Gen Ice Lake (`8086:8a19`) laptops (such as Surface Pro 7 / Surface Book 3 front camera, Lenovo Yoga C940-14IIL, HP Spectre x360 13-aw0xxx, and Dell Latitude 9410 / 9510 2-in-1).

---

## 1. Before You Start: Does My Laptop Need UniCam? (30-Second Check)

### Why some laptops need UniCam (and most don't)
- Most laptops connect their webcam internally like a regular USB device — those already work on macOS (or only need USB port mapping) and **do not need UniCam**.
- Certain ultra-thin **10th-Gen Intel Ice Lake** laptops connect the camera sensor directly to an Intel camera chip called **Intel IPU4P (`8086:8a19`)**, which macOS cannot see without UniCam.

### Quick Hardware Check
- **On macOS:** Open **Terminal** (`Cmd + Space` → type `Terminal` → press `Enter`), paste this command, and press `Enter`:
  ```bash
  ioreg -l | grep -i 8a19
  ```
  - **If text containing `8a19` appears:** Your laptop has Intel IPU4P — continue to **Section 2**!
  - **If nothing appears:** Your laptop does not have Intel IPU4P and does not need UniCam (see Section 4.3).
- **On Windows (if dual-booting):** Open **Device Manager → System devices** and check for an Intel camera/IPU device whose Hardware ID contains `PCI\VEN_8086&DEV_8A19`.

### What You Need Ready
- **macOS 13 Ventura, 14 Sonoma, 15 Sequoia, or 26 Tahoe** *(macOS 12 Monterey and older are not supported)*.
- **OpenCore Bootloader** (`0.9.5+`; `1.0.2+` recommended for Sequoia/Tahoe; tested on `1.0.9`).
- **`Lilu.kext`** (`1.6.7+`; `1.7.0+` for Sequoia/Tahoe) and **`VoodooI2C.kext`** (`2.8+`; `2.9+` for Sequoia/Tahoe) already in your `EFI/OC/Kexts/` folder *(most Hackintosh laptops already have both installed for the trackpad/touchscreen)*.
- **BIOS Camera Setting:** Restart into your laptop's BIOS setup and make sure *Camera / Integrated Webcam* is **Enabled (ON)**.

---

## 2. Step-by-Step Installation Guide (No Coding Required)

### Step 1: Download Ready-to-Use `UniCam.kext`
1. Open the **[UniCam Releases page](https://github.com/devduong/UniCam/releases)**.
2. Download **`UniCam-1.0.1-RELEASE.zip`** (or **`UniCam.kext.zip`**) from the latest release and double-click to unzip it.
3. Keep the **`UniCam.kext`** folder handy *(the Intel camera firmware is already packed inside — no Xcode or extra downloads needed)*.

---

### Step 2: Get the `SSDT-CAM` File for Your Laptop

Every laptop model wires its camera power switch and privacy light to different motherboard pins; this tiny `.aml` file tells UniCam your laptop's exact wiring.

> [!IMPORTANT]
> **Follow ONLY Case A OR Case B below** *(do not do both)*:

#### Case A — Dell XPS 13 7390 2-in-1 *(Ready-made — takes 10 seconds)*
- Use **`SSDT-CAM-Dell7390.aml`** from the `.zip` you downloaded on **[Releases](https://github.com/devduong/UniCam/releases)** (also available at [`acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml`](../acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml)).
- Go straight to **Step 3**!

#### Case B — Other Intel 10th-Gen (`8086:8a19`) Laptops *(Automatic Menu Tool — no coding)*
1. Download this repository (**Code → Download ZIP** on GitHub) and unzip it.
2. Download **[`MaciASL.app`](https://github.com/acidanthera/MaciASL/releases)**, unzip it, and move **`MaciASL.app`** into your **`/Applications`** folder *(the menu tool uses MaciASL automatically behind the scenes to save `.aml` files)*.
3. Open the **[`acpi/`](../acpi/README.md)** folder, **right-click** [`UniCam-SSDT.command`](../acpi/UniCam-SSDT.command) → click **Open** → click **Open** *(right-clicking bypasses macOS's "unidentified developer" popup)*.
4. In the numbered Terminal menu, complete the **2-step auto-detection**:
   - **First run (read camera wiring from BIOS):** Type **`1`** and press `Enter` (press `Enter` at the prompts to accept the auto-detected defaults). Finder will highlight **`acpi/output/SSDT-CAM-DUMP.aml`**. Copy `SSDT-CAM-DUMP.aml` into `EFI/OC/ACPI/`, enable it in `config.plist`, and **Restart** your Mac.
   - **Second run (create your laptop's final file):** After restarting, open `UniCam-SSDT.command` again, type **`2`** and press `Enter`, and pick your camera sensor model from the numbered list. Finder will highlight your finished **`acpi/output/SSDT-CAM-<YourLaptop>.aml`**!
   - **Cleanup:** Make sure to **disable (`Enabled = False`) or remove `SSDT-CAM-DUMP.aml`** in `config.plist` — keep only `SSDT-CAM-<YourLaptop>.aml` enabled!
   - *(Tip: Option **`[4]`** lets you type known wiring values directly if you already have them.)*

---

### Step 3: Put the 2 Files Into Your OpenCore `EFI` & Restart

1. **Mount your OpenCore `EFI` partition** (using OpenCore Auxiliary Tools, MountEFI, or ProperTree) and copy the 2 files so your folder looks like this:
   ```text
   EFI/
   └── OC/
       ├── ACPI/
       │   └── SSDT-CAM-<YourLaptop>.aml     <-- Put your laptop's .aml file here
       ├── Kexts/
       │   ├── Lilu.kext                     <-- #1 in config.plist
       │   ├── VoodooI2C.kext                <-- #2..#4 (includes Services & GPIO plugins)
       │   └── UniCam.kext                   <-- #5 (MUST be loaded AFTER VoodooI2C.kext)
       └── config.plist
   ```
2. **Register the 2 files in `EFI/OC/config.plist`:**
   - **Easiest method (ProperTree):** Open `config.plist` in **ProperTree**, press **`Cmd + R`** (*File → OC Snapshot*) and select your `EFI/OC` folder — ProperTree automatically adds the SSDT and puts every kext in the right order! Press **`Cmd + S`** to save.
   - **Manual check (OpenCore Auxiliary Tools / ProperTree):** Verify these two sections:
     - **`ACPI → Add`**: `SSDT-CAM-<YourLaptop>.aml` is **`Enabled = True`** *(and `SSDT-CAM-DUMP.aml` is disabled or removed)*.
     - **`Kernel → Add`**: Ensure these 5 entries are **`Enabled = True`** in **this exact top-to-bottom order**:
       1. `Lilu.kext`
       2. `VoodooI2CServices.kext` *(inside `VoodooI2C.kext`)*
       3. `VoodooGPIO.kext` *(inside `VoodooI2C.kext`)*
       4. `VoodooI2C.kext`
       5. **`UniCam.kext`** *(must be placed **AFTER** `VoodooI2C.kext`!)*
3. **Recommended safety step before ejecting your `EFI` partition** *(stops macOS Spotlight from accidentally corrupting kext files on FAT32 drives)*:
   ```bash
   touch "/Volumes/EFI/.metadata_never_index" && dot_clean -m "/Volumes/EFI"
   ```
   *(If your mounted EFI drive has another name in Finder, such as `NO NAME`, replace `/Volumes/EFI` with `/Volumes/NO NAME`.)*
4. **Restart your Mac** and open **Photo Booth**, **FaceTime**, or **Zoom**! Select **"Integrated Webcam HD"** — live video will appear and the white camera privacy LED will turn on while the camera is active.

---

## 3. Troubleshooting & Common Questions (FAQ)

### 1. Photo Booth says *"There is no connected camera"*
- **Check BIOS:** Confirm the built-in camera is **Enabled** in your laptop BIOS.
- **Check kext load order in `config.plist`:** `Lilu.kext` → `VoodooI2CServices.kext` → `VoodooGPIO.kext` → `VoodooI2C.kext` → `UniCam.kext` must all be `Enabled = True` in that exact order.
- **Check macOS version:** UniCam requires **macOS 13 Ventura or newer**. If you are testing an unreleased/beta macOS newer than macOS 26 Tahoe, add **`-unicambeta`** to your OpenCore `boot-args`.
- **Testing a laptop from Section 4.2?** Add **`-unicamdbg`** to OpenCore `boot-args` so diagnostic logging and fallback mode stay active while configuring your `SSDT-CAM`.

### 2. The camera opens or the white LED lights up, but the picture is black or shows color bars
- Make sure **`SSDT-CAM-DUMP.aml` is disabled or deleted** in `config.plist`, and only `SSDT-CAM-<YourLaptop>.aml` is enabled.
- Check UniCam's health in **Terminal**:
  ```bash
  ioreg -r -n UniCamBridgeService -d 1 | grep -E "UniCamStatus|UniCamEmbeddedFwValid"
  ```
  - `"UniCamStatus" = "ready"` and `"UniCamEmbeddedFwValid" = Yes` means the driver and embedded firmware loaded cleanly.
  - If you see `"degraded_corrupt_fw"`, macOS Spotlight or an incomplete copy damaged `UniCam.kext` on your FAT32 EFI drive — copy a fresh `UniCam.kext` to `EFI/OC/Kexts/` and run the `.metadata_never_index` + `dot_clean -m` command from Step 3.

### 3. macOS refuses to open `UniCam-SSDT.command` or `Build-UniCam.command` (*"unidentified developer"*)
- **Right-click** (or Control-click) the `.command` file → click **Open** → click **Open**.
- Or open **System Settings → Privacy & Security**, scroll down, and click **Open Anyway**.

### 4. How do I temporarily turn off UniCam at boot without deleting files?
- At the OpenCore boot picker or in `config.plist` → `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`, add **`-unicamoff`**.

---

## 4. Supported Laptops & Compatibility

### 4.1. Verified Working on Real Hardware

| Laptop Model | CPU / Camera Chip | Power & Sensor | Status & Ready-Made File |
| :--- | :--- | :--- | :--- |
| **Dell XPS 13 7390 2-in-1** *(2-in-1 convertible model)* | 10th-Gen Intel Ice Lake<br>**IPU4P `8086:8a19`** | Discrete GPIO + Privacy LED + **OmniVision `OV01A10`** (`OVTI01A0`, `1280x800`) | **Verified Working** (Photo Booth + Privacy LED + Sleep/Wake on macOS 26.7.2 Tahoe, OpenCore `1.0.9`). Use [`SSDT-CAM-Dell7390.aml`](../acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml). |

### 4.2. Built-In Support — Waiting for Community Testers (`8086:8a19`)

UniCam already includes drivers for both power designs (Discrete GPIO and TI `TPS68470` PMIC), both MIPI PHY types, and 6 OmniVision sensors. Community testers with these **Intel IPU4P (`8086:8a19`)** laptops are welcome to try Step 1 & Step 2 and report back:

| Hardware Combination (`8086:8a19`) | Example Laptops | Built-In Sensor / Power Driver | What Needs Confirmation |
| :--- | :--- | :--- | :--- |
| **IPU4P + `TPS68470` PMIC + `OV5693`** | **Microsoft Surface Pro 7** *(front camera)*, **Surface Book 3** *(13.5" / 15" Ice Lake)* | [`Tps68470PowerHal`](../kexts/UniCam/src/Core/BoardHal/Tps68470PowerHal.cpp) + [`OV5693Driver`](../kexts/UniCam/src/Core/Sensors/OV5693Driver.cpp) (`INT33BE`)<br>*(Rear `OV8865` & IR `OV7251` not yet supported)* | PMIC I2C bus/address, reset/power pins, and MIPI port/lanes. |
| **IPU4P + GPIO / `TPS68470` + `OV01A10` / `OV01A1B`** | **Dell XPS / Latitude Ice Lake 2-in-1** variants, **HP / Lenovo Ice Lake-U** HD MIPI trims | [`OV01A10Driver`](../kexts/UniCam/src/Core/Sensors/OV01A10Driver.cpp) (`OVTI01A0` / `OVTI01AB`) | Board pinout via `UniCam-SSDT.command`, rotation (`0`/`180`), and MIPI port. |
| **IPU4P + GPIO / `TPS68470` + `OV2740` / `OV02C10`** | Non-USB MIPI SKUs of **Lenovo Yoga C940-14IIL**, **HP Spectre x360 13-aw0xxx**, **Dell Latitude 9410 / 9510 2-in-1** | [`OV2740Driver`](../kexts/UniCam/src/Core/Sensors/OV2740Driver.cpp) (`INT3474`/`OVTI2740`) + [`OV02C10Driver`](../kexts/UniCam/src/Core/Sensors/OV02C10Driver.cpp) (`OVTI02C1`) | Link frequency (`360`/`180` vs `400 MHz`), lane count (`1` vs `2`), and color balance. |
| **IPU4P + GPIO / `TPS68470` + `OV5675`** | Ultraportable Ice Lake laptops with 5MP `OV5675` (`OVTI5675` / `INT3476`) | [`OV5675Driver`](../kexts/UniCam/src/Core/Sensors/OV5675Driver.cpp) | `0x5675` I2C detection, `450 MHz` PHY sync, and Bayer color balance. |

> [!TIP]
> **Testing one of the Section 4.2 laptops?**
> 1. Confirm `ioreg -l | grep -i 8a19` prints a match.
> 2. Follow **Step 1 & Step 2** above and add **`-unicamdbg`** to OpenCore `boot-args` *(also add **`-unicambeta`** if testing on `Darwin >= 26`)*.
> 3. If video does not appear right away, run the built-in macOS diagnostic commands below and open a GitHub Issue attaching `acpi/output/pinout_decoded.json`:
>    ```bash
>    ioreg -r -n UniCamBridgeService -d 4 && log show --last 5m --predicate 'eventMessage CONTAINS[c] "UniCam"'
>    ```

### 4.3. Laptops That Do Not Need or Cannot Use UniCam
- **Standard USB Webcams *(UniCam not needed)*:** Most Intel laptops — including the **non-2-in-1 clamshell Dell XPS 13 7390**, **10th-Gen Comet Lake**, and any laptop whose webcam is on internal USB (`XHC`) — already work natively or with `USBMap`.
- **Older 7th–9th Gen Intel `IPU3`** *(e.g. Surface Go 1/2/3, Dell Latitude 5285 / 7212; PCI ID `8086:1919` / `8086:5919`)*: Not supported yet.
- **Newer 11th–14th Gen Intel `IPU6`** *(e.g. Dell XPS 13 9310/9315/9320, Surface Pro 7+/8/9; PCI ID `8086:9a19` / `8086:465d` / `8086:a75d`)*: Not supported.
- **macOS 12 Monterey and older:** Not supported (requires macOS 13 Ventura or newer).

---

## 5. Optional: Building from Source, Boot Flags & Developer Guide

Regular users do not need anything in this section.

### 5.1. Build `UniCam.kext` from Source in 1 Click
If you prefer compiling `UniCam.kext` yourself instead of downloading from Releases:
1. Open the **[`kexts/`](../kexts/README.md)** folder and **right-click** [`Build-UniCam.command`](../kexts/Build-UniCam.command) → **Open** → **Open**.
2. If Apple's compiler tools are missing, a popup will offer to install *Xcode Command Line Tools* — click **Install**, wait for it to finish, then run `Build-UniCam.command` again.
3. The script automatically downloads and verifies the official Intel/Microsoft firmware (`42.18362.3.16827`), packs it inside the kext, compiles `UniCam.kext`, and opens **`kexts/UniCam/build/UniCam.kext`** in Finder.

### 5.2. OpenCore `boot-args` Reference
Add flags under `config.plist` → `NVRAM → Add → 7C436110-AB2A-4BBB-A880-FE41995C9F82 → boot-args`:

| Boot Argument | Behavior | When to Use |
| :--- | :--- | :--- |
| *(none — default)* | Activates only when Ice Lake `IPU4P (8086:8a19)` + `SSDT-CAM` + a supported sensor are present on macOS 13–26; stays dormant otherwise. | Daily driver / normal use. |
| **`-unicamdbg`** | Enables verbose `UniCam` kernel logs and diagnostic fallback UVC on `IPU4P` boards during SSDT bring-up. | Testing new laptops (Section 4.2) or debugging black screen. |
| **`-unicamtest`** | Forces Virtual UVC (`Integrated Webcam HD`) to attach with a color-bar test pattern even without `IPU4P` or `SSDT-CAM` hardware. | Testing `UVCAssistant` / apps without camera hardware. |
| **`-unicambeta`** | Allows loading on untested future/beta macOS kernels (`Darwin >= 26`). | Testing macOS betas newer than macOS 26 Tahoe. |
| **`-unicamoff`** | Disables all `UniCam` kext services in `probe()`/`start()`. | Emergency safe-boot bypass in OpenCore. |

### 5.3. Tested Versions, Developer Extension Points & Folder Layout
- **Live-Verified Stack:** OpenCore `1.0.9` *(minimum `0.9.5`, `1.0.2+` for Sequoia/Tahoe)*, `Lilu.kext` `1.7.2` *(`>= 1.6.7`, `1.7.0+` for 15/26)*, `VoodooI2C.kext` `2.9.1` *(+ `VoodooI2CServices.kext` `1.0`, `VoodooGPIO.kext` `1.1`)*, `UniCam.kext` `1.0.1` *(macOS 13.0+ KPI)*.
- **Developer Extension Entry Points:**
  - **Add a MIPI Sensor:** Subclass [`ISensorDriver.hpp`](../kexts/UniCam/src/Core/Sensors/ISensorDriver.hpp), register `_HID`/`compat` in [`SensorRegistry.cpp`](../kexts/UniCam/src/Core/Sensors/SensorRegistry.cpp), and add the source file to [`kexts/UniCam/Makefile`](../kexts/UniCam/Makefile).
  - **Add an I2C Power PMIC:** Implement [`IBoardPowerHal.hpp`](../kexts/UniCam/src/Core/BoardHal/IBoardPowerHal.hpp) (reference: [`Tps68470PowerHal.cpp`](../kexts/UniCam/src/Core/BoardHal/Tps68470PowerHal.cpp)).
  - **Add a New IPU Generation (`IPU3`/`IPU6`):** Implement [`IIpuIsysHal.hpp`](../kexts/UniCam/src/IPU/Hal/IIpuIsysHal.hpp) and add PCI IDs in [`Info.plist`](../kexts/UniCam/Info.plist).

```bash
# Full build & integrity verification (Dell 7390 ACPI + UniCam.kext)
make clean && make verify

# Inspect loaded IORegistry services & kernel debug logs (-unicamdbg)
ioreg -r -n UniCamBridgeService -d 4
log show --last 5m --predicate 'eventMessage CONTAINS[c] "UniCam"'
```

- **[`kexts/`](../kexts/README.md)** — Standalone `UniCam.kext` source, `Build-UniCam.command`, firmware scripts, and sensor profiles.
- **[`acpi/`](../acpi/README.md)** — Standalone `UniCam-SSDT.command` wizard, `SSDT-CAM-DUMP.aml`, [`templates/`](../acpi/templates/SSDT-CAM-Static.dsl), and [`boards/`](../acpi/boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.dsl).
- **[`MD/`](README.vi.md)** — Multi-language documentation ([`README.en.md`](README.en.md), [`README.vi.md`](README.vi.md)).
- **[`Makefile`](../Makefile)** — Top-level build and verification targets (`make clean && make verify`).
