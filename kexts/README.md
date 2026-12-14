# `kexts/` — `UniCam.kext` Driver & 1-Click Builder

> [!TIP]
> **Just want to install UniCam without building anything?**
> Download the ready-to-use **`UniCam.kext`** directly from **[GitHub Releases](https://github.com/devduong/UniCam/releases)** — the Intel camera firmware is already packed inside, and one single download works on **macOS 13 Ventura → macOS 26 Tahoe**.

---

## Optional: Build `UniCam.kext` Yourself in 1 Click (No Coding Needed)

If you want to compile `UniCam.kext` fresh from source:

1. **Right-click** **[`Build-UniCam.command`](Build-UniCam.command)** in Finder → click **Open** → click **Open** *(this bypasses macOS's "unidentified developer" warning)*.
2. If Apple's compiler tools are missing, a popup will offer to install *Xcode Command Line Tools* — click **Install**, wait for it to finish, then open `Build-UniCam.command` again.
3. The script automatically downloads and verifies the official Intel/Microsoft firmware, packs it inside the kext, compiles **`UniCam.kext`**, and highlights **`kexts/UniCam/build/UniCam.kext`** in Finder!

*(Developers using Terminal can also run `make -C UniCam verify`.)*

---

## How to Put `UniCam.kext` Into OpenCore `EFI`

1. Copy **`UniCam.kext`** into **`EFI/OC/Kexts/`** and your laptop's **`SSDT-CAM-<YourLaptop>.aml`** (from [`../acpi/`](../acpi/README.md)) into **`EFI/OC/ACPI/`**.
2. Open `EFI/OC/config.plist` in **ProperTree** (press **`Cmd + R`** *OC Snapshot* → **`Cmd + S`**) or OpenCore Auxiliary Tools, and make sure `Kernel → Add` enables these kexts in **this exact top-to-bottom order**:
   1. `Lilu.kext` *(`>= 1.6.7`; `>= 1.7.0` for macOS 15/26; tested `1.7.2`)*
   2. `VoodooI2CServices.kext` *(inside `VoodooI2C.kext`)*
   3. `VoodooGPIO.kext` *(inside `VoodooI2C.kext`)*
   4. `VoodooI2C.kext` *(`>= 2.8`; `>= 2.9` for macOS 15/26; tested `2.9.1`)*
   5. **`UniCam.kext`** (`1.0.1`) — **MUST come AFTER `VoodooI2C.kext`**
3. **Supported macOS:** **macOS 13.0 Ventura → macOS 26 Tahoe** (`x86_64`). Add `-unicambeta` to `boot-args` for unreleased/beta macOS (`Darwin >= 26`), `-unicamdbg` for verbose diagnostics, `-unicamtest` for color-bar testing without camera hardware, or `-unicamoff` to disable UniCam at boot.

---

## Developer Reference: Inside [`UniCam/`](UniCam)

- [`UniCam/Info.plist`](UniCam/Info.plist) — IOKit personalities matching `UNIC0001` (I2C sensor), `UNIC0002` (`TPS68470` PMIC), `IPU0` (`0x8a198086`), `UniCamBridgeService`, and `VoodooI2C` dependencies.
- [`UniCam/Makefile`](UniCam/Makefile) — Standalone kext Makefile that downloads firmware automatically if absent.
- [`UniCam/firmware/`](UniCam/firmware/README.md) — Expected `SHA256SUMS.txt` and firmware staging folder (`cpd_component_signed.bin`).
- [`UniCam/profiles/sensors/`](UniCam/profiles/sensors/ov01a10.json) — Sensor calibration/register profiles (`ov01a10.json`, `ov2740.json`, `ov02c10.json`, `ov5693.json`, `ov5675.json`).
- [`UniCam/scripts/`](UniCam/scripts/extract_ipu_fw.sh) — Firmware download and embedding scripts.
- [`UniCam/include/`](UniCam/include/UniCamCoreABI.h) & `UniCam/src/`:
  - `src/Core/` — ACPI/GPIO/Clock HAL (`Discrete GPIO` + `TI TPS68470` I2C PMIC), `VoodooI2C` transport, and sensor drivers (`OV01A10`, `OV01A1B`, `OV2740`, `OV02C10`, `OV5693`, `OV5675`).
  - `src/IPU/` — IPU4P Buttress, MMU, SysCom, CSI-2 PHY, and integer `Q10` SoftISP & 3A (`AE/AWB`) supporting up to `1936x1096`.
  - `src/UVC/` — Virtual Built-in UVC 1.1 device (`0x0C45:0x6723` `"Integrated Webcam HD"`).
