# Lenovo Qitian — OpenCore Hackintosh EFI

[![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-blue.svg)](https://github.com/acidanthera/OpenCorePkg) [![Platform](https://img.shields.io/badge/Platform-Intel-lightgrey.svg)](https://ocboot.com) [![Models](https://img.shields.io/badge/Models-5-green.svg)](https://ocboot.com)

<!-- Optional: place banner.webp in this _github/ folder and uncomment the line below -->
<!-- ![Banner](./banner.webp) -->

Tested OpenCore **1.0.8** EFI configurations for **Lenovo Qitian** (Desktop, Intel).
All configurations are maintained and updated at **[ocboot.com](https://ocboot.com)**.

## Supported Models

| Model | CPU | GPU | Verified macOS | Download |
|---|---|---|---|---|
| **Lenovo Qitian B4550** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Qitian-Hackintosh-EFI/releases/download/latest/Lenovo-Qitian-B4550-EFI.7z) · [Details](https://ocboot.com/lenovo-qitian-b4550-efi/) |
| **Lenovo Qitian M420** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Qitian-Hackintosh-EFI/releases/download/latest/Lenovo-Qitian-M420-EFI.7z) · [Details](https://ocboot.com/lenovo-qitian-m420-efi/) |
| **Lenovo QiTian M435** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Qitian-Hackintosh-EFI/releases/download/latest/Lenovo-QiTian-M435-EFI.7z) · [Details](https://ocboot.com/lenovo-qitian-m435-efi/) |
| **Lenovo Qitian M437** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Qitian-Hackintosh-EFI/releases/download/latest/Lenovo-Qitian-M437-EFI.7z) · [Details](https://ocboot.com/lenovo-qitian-m437-efi/) |
| **Lenovo Qitian M4500** | - | - | macOS | [Download 7z](https://github.com/ocboot/Lenovo-Qitian-Hackintosh-EFI/releases/download/latest/Lenovo-Qitian-M4500-EFI.7z) · [Details](https://ocboot.com/lenovo-qitian-m4500-efi/) |

## Model Notes & BIOS Settings

### Lenovo Qitian B4550

EFI for Lenovo Qitian B4550 Desktop (i3-4170).

### Lenovo Qitian M420

Straightforward 8th Gen Lenovo OEM desktop Hackintosh with UHD 630 iGPU, installed using a direct HDMI cable (VGA is not supported). Everything works well.

### Lenovo Qitian M437

In BIOS -> Devices -> Display, set Primary Video to IGD and iGPU memory (DVMT Pre-Allocated) to 128MB.

Only HDMI output is supported. Configured for iGPU-only boot with no wireless card (uses wired Ethernet).

### Lenovo Qitian M4500

EFI for Lenovo Qitian M4500 Desktop (i3-4160) running macOS Big Sur.

Since iGPU and dGPU cannot be enabled simultaneously on this system, this config is dGPU-only.

---

## Usage

1. Download the `.7z` archive for your exact model from the **[Releases](https://github.com/ocboot/Lenovo-Qitian-Hackintosh-EFI/releases)** page.
2. Generate your own unique SMBIOS (`PlatformInfo -> Generic`) using GenSMBIOS before booting (serial numbers are intentionally cleared).
3. Refer to the model-specific notes above for BIOS configuration.

Maintained by **[OCBoot](https://ocboot.com)**.
