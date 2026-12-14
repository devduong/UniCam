# `acpi/` — Laptop Camera Wiring File (`SSDT-CAM`) Setup

Every laptop model connects its camera power switch, clock, and privacy light to different motherboard pins. This folder gives you the small **`SSDT-CAM-<YourLaptop>.aml`** file that tells `UniCam.kext` your laptop's exact camera wiring.

> [!IMPORTANT]
> **Pick ONLY ONE option below** *(do not do all three)*, then copy the resulting `.aml` file into `EFI/OC/ACPI/` alongside `UniCam.kext` in `EFI/OC/Kexts/`.

---

## Option 1 — Dell XPS 13 7390 2-in-1 *(Ready-Made — No Tool Needed)*

- Copy **[`boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml`](boards/dell-xps-7390-2in1/SSDT-CAM-Dell7390.aml)** straight into `EFI/OC/ACPI/` and enable it in `config.plist → ACPI → Add`.
- **No probing or extra tools needed.** *(Or run [`UniCam-SSDT.command`](UniCam-SSDT.command) → choose **`[3]`** to copy it to `acpi/output/SSDT-CAM-Dell7390.aml`.)*

---

## Option 2 — Automatic Menu Wizard (`UniCam-SSDT.command`) *(Recommended for Other 10th-Gen Intel Laptops, No Coding)*

1. **One-time setup:** Download **[`MaciASL.app`](https://github.com/acidanthera/MaciASL/releases)**, unzip it, and move it into **`/Applications`** *(or run `brew install acpica`)* so the menu tool can save `.aml` files automatically.
2. **Open the wizard:** **Right-click** **[`UniCam-SSDT.command`](UniCam-SSDT.command)** in Finder → click **Open** → click **Open** *(this bypasses macOS's "unidentified developer" warning)*.

### If you do NOT know your laptop's camera wiring yet *(2-step auto-detection)*
1. **Run 1 (read BIOS wiring):** Choose **`[1]`** and press `Enter` (accept the auto-detected defaults). Finder will reveal **`acpi/output/SSDT-CAM-DUMP.aml`**. Copy it into `EFI/OC/ACPI/`, enable it in `config.plist → ACPI → Add`, and **Restart** your Mac.
2. **Run 2 (create your laptop's `.aml` file):** After restarting, open `UniCam-SSDT.command` again and choose **`[2]`**. The wizard reads your live BIOS camera data, asks you to pick your camera sensor from a numbered list, and saves **`acpi/output/SSDT-CAM-<YourLaptop>.aml`**.
3. **Turn off the temporary dump file:** Copy **`acpi/output/SSDT-CAM-<YourLaptop>.aml`** into `EFI/OC/ACPI/`. In `config.plist → ACPI → Add`, **disable (`Enabled = False`) or remove `SSDT-CAM-DUMP.aml`**, enable **`SSDT-CAM-<YourLaptop>.aml`**, and **Restart**.

### If you ALREADY know your camera wiring
- Choose **`[4]`** in `UniCam-SSDT.command` to enter your parameters directly and generate **`acpi/output/SSDT-CAM-<YourLaptop>.aml`** right away.

---

## Option 3 — Optional: Manual Editing *(For Experienced `MaciASL` or Terminal Users)*

### A. Edit a template in `MaciASL.app`
1. Open [`templates/SSDT-CAM-Static.dsl`](templates/SSDT-CAM-Static.dsl) *(fixed addresses)* or [`templates/SSDT-CAM-IntelGNVS.dsl`](templates/SSDT-CAM-IntelGNVS.dsl) *(reads BIOS GNVS variables)* in `MaciASL.app`.
2. Update `Scope (\_SB.PCI0.I2Cx)` *(or `PC00`)*, `I2cSerialBusV2`, `_DSM` (`unicam-sensor-hid`, `unicam-sensor-compat`, `unicam-csi-port`, `unicam-csi-lanes`, `unicam-mclk-hz`), and your board's GPIO DW0 / `TPS68470` PMIC registers.
3. Click **File → Save As → File Format: ACPI Machine Language Binary (`.aml`)** and save as `SSDT-CAM-<YourLaptop>.aml`.

### B. Generate via Terminal CLI
```bash
# 1. Decode live pinout after booting with SSDT-CAM-DUMP.aml
python3 acpi/scripts/parse_cam_dump.py --json acpi/boards/<board-dir>/pinout_decoded.json

# 2. Generate and compile SSDT-CAM-<Board>.aml (add --pmic-type tps68470 for TI PMIC boards)
python3 acpi/scripts/gen_board_ssdt.py acpi/boards/<board-dir>/pinout_decoded.json \
  -o acpi/boards/<board-dir>/SSDT-CAM-<Board>.dsl \
  --board-id "<vendor>,<board-name>" \
  --board-slug "<Board>" \
  --sensor-hid "OVTI01A0" \
  --sensor-compat "ovti,ov01a10" \
  --compile
```

- **[`SSDT-CAM-DUMP.aml`](SSDT-CAM-DUMP.aml)** & **[`SSDT-CAM-DUMP.dsl`](SSDT-CAM-DUMP.dsl)** — Diagnostic SSDT that reads BIOS camera pinout data into macOS `IORegistry`.
- **[`scripts/`](scripts/unicam_ssdt_wizard.py)** — Python backend powering `UniCam-SSDT.command`.
