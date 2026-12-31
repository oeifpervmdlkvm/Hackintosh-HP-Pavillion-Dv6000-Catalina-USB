# HP Pavilion dv6000 / dv6-6000 Hackintosh Full USB Package (macOS Catalina)

Ready-to-use **OpenCore EFI + Full macOS Catalina Installer** for the **HP Pavilion dv6000 / dv6-6000** series (2nd Gen Intel Core i7 / Sandy Bridge). 

I created this repository after struggling to get macOS booting properly on this laptop, so anyone with the same hardware can quickly build a working installer without the headache. Both the **OpenCore bootloader** and the **full macOS Catalina USB files** are included—just download the package, copy the files onto your USB drive, and boot.

> ⬇️ **Direct Download:** **[Download Full USB Package (`EFI-Backup.zip`)](https://archive.org/download/efi-backup/EFI-Backup.zip)** *(hosted on Internet Archive)*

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
- **macOS Version:** macOS Catalina `10.15.x` *(included in download package)*
- **Recommended SMBIOS:** `MacBookPro8,1` or `MacBookPro8,2`

---

## ✅ What Works, ❌ What Doesn't & ❓ Untested

### Working
- [x] **OpenCore USB Boot & Full macOS Catalina Installer**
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

No `macrecovery` commands needed—the macOS Catalina installer files are already included in the download package!

1. **Download the Full USB Package:**
   - Click here to download: **[EFI-Backup.zip (Internet Archive)](https://archive.org/download/efi-backup/EFI-Backup.zip)**
2. **Format Your USB Drive (16GB or larger):**
   - **On Windows:** Use [Rufus](https://rufus.ie) to format your USB drive to the right format (**`FAT32`** or **`exFAT`**, *Non bootable*, *GPT* or *MBR*). *(Note: If any single file inside the extracted archive is larger than 4GB, format the USB drive as **`exFAT`** instead of FAT32.)*
   - **On macOS:** Open **Disk Utility**, click **View > Show All Devices**, select your USB drive, and erase it as **MS-DOS (FAT)** or **ExFAT** with **GUID Partition Map**.
3. **Copy the Files to Your USB Drive:**
   - Extract `EFI-Backup.zip` and copy the **`EFI`** folder and the macOS Catalina installer files directly onto the root of your USB drive.
4. **Generate SMBIOS Serials or Edit Kexts (Recommended):**
   - The easiest tool to generate new SMBIOS serials or edit kexts and `config.plist` is [OCAuxiliaryTools (OCAT)](https://github.com).
   - Open `EFI/OC/config.plist` in **OCAuxiliaryTools**, generate a fresh **Serial Number**, **MLB**, and **SmUUID** for `MacBookPro8,1` (or `MacBookPro8,2`) so your Apple ID / iServices work without conflicts, and click **Save**.
5. **Boot & Install:**
   - Plug the USB drive into the laptop and power it on.
   - **Repeatedly press `Esc`** until the **HP Startup Menu** appears, then press **`F9`** *(Boot Device Options)* as listed on the menu and select your USB drive.
   - *(Tip: On your first boot in the OpenCore menu, press **Spacebar** if needed and run **Reset NVRAM** so the installer loads in English right away.)*
   - In the OpenCore boot picker, select **Install macOS Catalina** and follow the on-screen installer.

---

## 📁 Repository Contents

- `EFI/` — OpenCore bootloader (`BOOT` and `OC` folders with `config.plist`, ACPI patches, Drivers, and Kexts including Wi-Fi)
- **[EFI-Backup.zip](https://archive.org/download/efi-backup/EFI-Backup.zip)** — Complete USB package containing both `EFI` and the macOS Catalina installer files

---

## 🤝 Contributing

If you manage to get the **USB ports**, **HDMI**, **VGA**, or **Bluetooth** working on this exact HP Pavilion model, feel free to submit a Pull Request or open an Issue so we can improve the EFI for everyone!

## 🙏 Credits

- [Dortania OpenCore Install Guide](https://github.io)
- [Acidanthera](https://github.com) for OpenCore and core kexts
- [OCAuxiliaryTools (OCAT)](https://github.com) for easy OpenCore `config.plist` and kext management
- [Rufus](https://rufus.ie) for easy USB formatting
