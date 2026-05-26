<div align="center">

<img src="https://img.shields.io/badge/OpenCore-1.0.x-4B9CD3?style=for-the-badge&logo=apple&logoColor=white" />
<img src="https://img.shields.io/badge/macOS-Sequoia_15-000000?style=for-the-badge&logo=apple&logoColor=white" />
<img src="https://img.shields.io/badge/macOS-Monterey_12-000000?style=for-the-badge&logo=apple&logoColor=white" />
<img src="https://img.shields.io/badge/ThinkPad-T14s_Gen_1-E2231A?style=for-the-badge&logo=lenovo&logoColor=white" />

# 🍎 Lenovo ThinkPad T14s Gen 1 — Hackintosh EFI

**A complete, stable OpenCore EFI for running macOS on the ThinkPad T14s Gen 1.**  
Dual-boot ready (macOS + Windows) with high hardware compatibility out of the box.


</div>

---

## 💻 Hardware Specifications

| Component | Details |
|-----------|---------|
| **Model** | Lenovo ThinkPad T14s Gen 1 (Intel) |
| **CPU** | Intel Core i7-10610U @ 1.80GHz |
| **GPU** | Intel UHD Graphics 620 |
| **RAM** | 16 GB |
| **Storage** | 256 GB SSD (128 GB allocated to macOS) |
| **Display** | 14" Full HD IPS (1920×1080) |
| **Audio** | Realtek ALC257 (ALC3287) |
| **Wi-Fi / BT** | Intel Wi-Fi 6 AX201 802.11ax + Bluetooth 5.2 (soldered) |
| **Camera** | 720p IR Camera |
| **SD Card** | MicroSD Card Reader |

---

## ✅ What Works

| Feature | Status |
|---------|--------|
| Intel UHD 620 — Full QE/CI hardware acceleration | ✅ |
| Internal speakers & 3.5mm combo jack | ✅ |
| Wi-Fi & Bluetooth (via Intel kexts) | ✅ |
| Trackpad with native macOS gestures | ✅ |
| Keyboard (including Fn keys) | ✅ |
| macOS–Windows Dual Boot | ✅ |

## ❌ What Doesn't Work

| Feature | Reason |
|---------|--------|
| Internal Microphone | Uses Intel SST over I2S — no macOS driver exists |

> **Microphone workaround:** USB microphones, Bluetooth headsets, or a wired headset via the 3.5mm jack all work for audio input.

## ⚠️ Untested

USB ports and other I/O have **not been fully mapped** due to lack of compatible hardware for testing.  
If a port doesn't work for you, please **open an issue** or **submit a pull request** with the correct USB map.

---

## ⚙️ Pre-Installation Requirements

### 1 — Generate Your Own SMBIOS

> This EFI ships without a valid serial number. You **must** generate your own before use.

Use **[GenSMBIOS](https://github.com/corpnewt/GenSMBIOS)** to create unique machine identifiers.  
This is required for iMessage, FaceTime, iCloud, and other Apple services to work correctly.

The recommended SMBIOS for this CPU is **`MacBookPro16,3`** or **`MacBookAir9,1`**.

### 2 — Boot Arguments

| Argument | Purpose |
|----------|---------|
| `alcid=86` | Optimal audio layout for Realtek ALC257 on Lenovo hardware |
| `alcid=11` | Alternative layout if `86` doesn't produce audio |
| `-igfxblt` / `igfxonln=1` | Use if you encounter a black screen after waking from sleep (panel-dependent) |

---

## 🙏 Credits & Acknowledgements

This EFI wouldn't exist without the incredible open-source Hackintosh community.

| Project / Person | Contribution |
|------------------|-------------|
| **[Acidanthera](https://github.com/acidanthera)** | OpenCore bootloader, Lilu, WhateverGreen, AppleALC, VoodooPS2, BrcmPatchRAM |
| **[Dortania](https://dortania.github.io/OpenCore-Install-Guide/)** | The definitive OpenCore Install Guide |
| **[OpenIntelWireless](https://github.com/OpenIntelWireless)** | IntelBluetoothFirmware, IntelBTPatcher, itlwm / AirportItlwm |
| **[RehabMan](https://github.com/RehabMan)** | Foundational laptop Hackintosh patches and guides |
| **[CorpNewt](https://github.com/corpnewt)** | GenSMBIOS, ProperTree, SSDTTime — essential tooling |
| **[5T33Z0](https://github.com/5T33Z0)** | ThinkPad OpenCore configs and optimisation research |
| **[BlueToolFixup](https://github.com/acidanthera/BrcmPatchRAM)** | Required for Bluetooth on macOS 12+ |
| **The r/hackintosh community** | Ongoing troubleshooting, research, and support |

---

## 📄 License

This repository is provided for **educational and research purposes only**.  
All third-party kexts and tools retain their respective licenses.  
macOS is a trademark of Apple Inc.

