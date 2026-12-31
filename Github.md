# HP Pavilion dv6000 / dv6-6000 Hackintosh USB Files (macOS Catalina)

Ready-to-use **OpenCore EFI + macOS Catalina Recovery Image** for the **HP Pavilion dv6000 / dv6-6000** series (2nd Gen Intel Core i7 / Sandy Bridge). 

I created this repository after struggling to get macOS booting properly on this laptop, so anyone with the same hardware can quickly build a working installer without the headache. Both the **OpenCore bootloader** and the **macOS Catalina recovery files** are included—just copy them onto your USB drive and boot.

> ⚠️ **Hardware Check:** HP released several models under the Pavilion dv6000 / dv6-6000 naming lineup. Make sure your laptop has a **2nd Gen Intel Core i7 (Sandy Bridge)** with **Intel HD Graphics 3000** before using these files.

---

## 💻 Hardware Specifications

| Component | Details |
| :--- | :--- |
| **Laptop Model** | HP Pavilion dv6000 / dv6-6000 Series (Sandy Bridge) |
| **CPU** | Intel Core i7 (2nd Gen / Sandy Bridge) |
| **Graphics (GPU)** | Intel HD Graphics 3000 (Internal display working) |
| **RAM** | 8GB DDR3 |
| **Storage** | ~600GB HDD / SSD |
| **Wi-Fi** | Working (Kexts included in EFI) |
| **Bluetooth** | Not supported / Not working |
| **USB Ports** | Not working in macOS (all ports) |
| **External Displays** | HDMI not working / VGA untested |

---

## 🛠️ Bootloader & macOS Version

- **Bootloader:** OpenCore *(included)*
- **macOS Version:** macOS Catalina `10.15.x` *(recovery image included)*
- **Recommended SMBIOS:** `MacBookPro8,1` or `MacBookPro8,2`

---

## ✅ What Works, ❌ What Doesn't & ❓ Untested

### Working
- [x] **OpenCore USB Boot & macOS Catalina Installer**
- [x] **Internal Display & Graphics Acceleration** (Intel HD Graphics 3000)
- [x] **Wi-Fi** (Required kexts already included in `EFI/OC/Kexts`)
- [x] **Built-in Keyboard & Trackpad**
- [x] **Internal Storage (~600GB drive)**

### Not Working / Known Issues
- [ ] **All USB Ports:** None of the USB ports work once booted into macOS (they only work in the BIOS/OpenCore boot menu to run the installer). Because Wi-Fi, the keyboard, and the trackpad all work, you can transfer files over Wi-Fi (AirDrop, cloud storage, or local network sharing).
- [ ] **HDMI Output:** External display over HDMI does not work.
- [ ] **Bluetooth:** Not supported with the stock wireless card.

### Untested
- [ ] **VGA Output:** Not yet tested.

---

## ⚙️ BIOS Settings

Before booting from your USB drive, enter the HP BIOS and verify these settings:

1. Power on the laptop and **repeatedly press `Esc`** until the **HP Startup Menu** pops up on screen.
2. Press **`F10`** *(BIOS Setup)* as shown on the menu.
3. **Load Setup Defaults** first.
4. **SATA Device Mode:** `AHCI` *(required so the macOS installer can detect your drive)*.
5. **Virtualization Technology (VT-x):** `Enabled`.
6. **Boot Options / Boot Order:** Set **USB Hard Drive / USB Flash** as the first boot option.
7. Press **`F10`** to save changes and exit.

---

## 🚀 How to Create the Bootable USB

No `macrecovery` commands needed—the macOS Catalina recovery image is already included in this repository!

1. **Format Your USB Drive (8GB or larger):**
   - **On Windows:** Use [Rufus](https://rufus.ie/en/) to format your USB drive to the right format (**`FAT32`**, *Non bootable*, *GPT* or *MBR*).
   - **On macOS:** Open **Disk Utility**, click **View > Show All Devices**, select your USB drive, and erase it as **MS-DOS (FAT)** with **GUID Partition Map** (or Master Boot Record).
2. **Download & Copy the Files:**
   - Download this repository (click **Code > Download ZIP** and extract it, or download the ZIP from the **Releases** page).
   - Copy both the **`EFI`** folder and the **`com.apple.recovery.boot`** folder directly onto the root of your USB drive.
3. **Generate SMBIOS Serials or Edit Kexts (Recommended):**
   - The easiest tool to generate new SMBIOS serials or edit kexts and `config.plist` is [OCAuxiliaryTools (OCAT)](https://github.com/ic005k/OCAuxiliaryTools).
   - Open `EFI/OC/config.plist` in **OCAuxiliaryTools**, generate a fresh **Serial Number**, **MLB**, and **SmUUID** for `MacBookPro8,1` (or `MacBookPro8,2`) so your Apple ID / iServices work without conflicts, and click **Save**.
4. **Boot & Install:**
   - Plug the USB drive into the laptop and power it on.
   - **Repeatedly press `Esc`** until the **HP Startup Menu** appears, then press **`F9`** *(Boot Device Options)* as listed on the menu and select your USB drive.
   - In the OpenCore boot picker, select **Install macOS Catalina** (or the Recovery dmg entry) and follow the on-screen installer. *(Make sure you are connected to Wi-Fi during installation so macOS can download the full system files.)*

---

## 📁 Repository Contents

- `EFI/` — OpenCore bootloader (`BOOT` and `OC` folders with `config.plist`, ACPI patches, Drivers, and Kexts including Wi-Fi)
- `com.apple.recovery.boot/` — macOS Catalina recovery image (`BaseSystem.dmg` & `BaseSystem.chunklist`)

---

## 🤝 Contributing

If you manage to get the **USB ports**, **HDMI**, **VGA**, or **Bluetooth** working on this exact HP Pavilion model, feel free to submit a Pull Request or open an Issue so we can improve the EFI for everyone!

## 🙏 Credits

- [Dortania OpenCore Install Guide](https://github.io)
- [Acidanthera](https://github.com) for OpenCore and core kexts
- [OCAuxiliaryTools (OCAT)](https://github.com/ic005k/OCAuxiliaryTools) for easy OpenCore `config.plist` and kext management
- [Rufus](https://rufus.ie/en/) for easy USB formatting
