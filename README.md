# ASUS adol Redol — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-3-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **ASUS adol Redol** (Laptop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **ASUS adol Redol ADOL I403FA VivoBook 14 X403FA F403 K403** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-adol-Redol-Hackintosh-EFI/releases/download/latest/ASUS-adol-Redol-ADOL-I403FA-VivoBook-14-X403FA-F403-K403-EFI.7z) · [Details](https://ocboot.com/asus-adol-redol-i403fa-vivobook-14-x403fa-f403-k403-efi/) |
| **ASUS adol Redol I421FL ADOL14FLC** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-adol-Redol-Hackintosh-EFI/releases/download/latest/ASUS-adol-Redol-I421FL-ADOL14FLC-EFI.7z) · [Details](https://ocboot.com/asus-adol-redol-i421fl-adol14flc-efi/) |
| **ASUS adol Redol REDOLBOOK14FP VivoBook 14 X413FA K413FA S14 S433** | - | - | macOS | [Download 7z](https://github.com/ocboot/ASUS-adol-Redol-Hackintosh-EFI/releases/download/latest/ASUS-adol-Redol-REDOLBOOK14FP-VivoBook-14-X413FA-K413FA-S14-S433-EFI.7z) · [Details](https://ocboot.com/asus-vivobook-14-x413fa-s433-efi/) |

## Model Notes & BIOS Settings

### ASUS adol Redol ADOL I403FA VivoBook 14 X403FA F403 K403

Universal EFI for 8th-gen models: ASUS adol 14 2019 (ADOL-I403FA), ASUS VivoBook 14 X403FA, VivoBook F403/K403.

Known Issues:
- Webcam does not work;
- Replacing the battery with a non-OEM unit may cause the battery indicator to disappear (works normally with the original battery).

### ASUS adol Redol REDOLBOOK14FP VivoBook 14 X413FA K413FA S14 S433

ASUS RedolBook laptop (i5-10210U) running macOS Sonoma 14.

Universal EFI for RedolBook 14 (adol Redol REDOLBOOK14FP), VivoBook 14 X413FA, K413FA, S14, and S433 with Comet Lake CPUs. Notes: Not compatible with Ice Lake models.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/ASUS-adol-Redol-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
