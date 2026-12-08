# ThinkPad X1 Carbon Gen 9 · OpenCore for macOS Tahoe

[Tiếng Việt](README.md) · English

An OpenCore EFI for the Lenovo ThinkPad X1 Carbon Gen 9 with an Intel Core i7-1185G7. The default configuration pairs the Synaptics I²C HID trackpad driver with tuned input filtering from the ThinkPad T14 project. An optional RMI configuration is included for comparison.

**Before booting**, generate your own SMBIOS identifiers and add them to the configuration you plan to use. All five public configuration files ship with the personal identifiers cleared.

## Reference hardware

| Component | Details |
|---|---|
| CPU and integrated graphics | Intel Core i7-1185G7, Tiger Lake, 4 cores / 8 threads, Intel Iris Xe |
| Internal display | eDP. The OpenCore picker uses the highest available resolution and 2× UI scaling. |
| Trackpad | Synaptics SYNA8008, vendor/product ID `06CB:CE58`, ACPI device `TPD0`, compatible ID `PNP0C50` |
| Firmware dependency | The touchpad ACPI patch targets the X1G9 BIOS 1.78 DSDT. Check the table signature and length on other firmware versions. |
| Target OS and SMBIOS | macOS Tahoe (Darwin 25.x), `MacBookPro16,2` |
| Unverified hardware details | RAM capacity, SSD model, exact Wi-Fi card and panel part number |

## What has been tested

| Component | Evidence and limitations |
|---|---|
| CPU power management | IORegistry showed an active `X86PlatformPlugin` on Tahoe. The CPUFriend profile is experimental. Battery life, temperatures and performance still need a controlled comparison. |
| Trackpad | The reference machine identified the Synaptics device with VoodooI2CHID. RMI4 also attached in polling mode. The tester reported working two-finger scrolling and gestures under RMI, with better horizontal tracking after the X/Y correction. Test the default HID + Tuned combination on your own machine. |
| Graphics | The EFI includes custom WhateverXe eDP handling and a WebGL fix checked at the binary level. Safari WebGL 2, external displays and display wake still need hardware verification with this release. |
| Wireless | The Tahoe configuration includes Intel Wi-Fi and Bluetooth drivers. Test reconnection after sleep, AirDrop in both directions and Instant Hotspot with your card, macOS build and Apple devices. |
| Audio and battery | AppleALC, SimpleHDA, TGLDmic, VirtualSMC, SMCBatteryManager, ECEnabler and ReYogaSMC are configured. Verify speakers, headphone jack, microphone and battery reporting on your unit. |
| USB and sleep | USBToolBox uses UTBDefault. A machine-specific UTBMap is still needed. Full port coverage, docks, Thunderbolt and overnight sleep remain unverified. |

## Machine-specific changes

- **Boot picker.** OpenCanopy uses the GoldenGate theme, external picker mode and `PickerAttributes = 145`. Syrah and Chardonnay are also included. With `Timeout = 0`, the picker waits for a selection.
- **Trackpad controller.** The original VoodooI2C 2.9.1 build includes Tiger Lake-LP and Tiger Lake-H controller matches. `SSDT-X1TPD` works with the targeted `TPD0._CRS` to `XCRS` rename. The EFI enables polling with `-vi2c-force-polling`.
- **Touch filtering.** Tahoe loads one copy of VoodooInput-Tuned 1.1.7 from the T14 fork. The default `vismooth=8` filters small finger movements, and `-vipalm` preserves palm handling. Run `sysctl debug.vi_smooth debug.vi_palm` after boot. The expected values are 8 and 1.
- **Optional RMI driver.** VoodooRMI 1.4.3 and RMII2C are included. The RMI Tuned configuration swaps the reported physical width and height for SYNA8008. The default HID configuration disables this RMI-specific patch.
- **CPU tuning.** CPUFriend 1.3.0 uses a provider derived from the reference machine's Tahoe power profile for MacBookPro16,2. Both frequency vectors use EPP `0x40` and PerfBias `0x05`, compared with the original `0x80` and `0x07`. The profile retains its original low-frequency, thermal and sleep settings. The EFI also includes SSDT-PLUG and Ice Lake CPUID emulation.
- **Graphics and backlight.** The custom WhateverXe 0.8.7 build retains the X1G9-specific changes. Its WebGL fix adds the Metal driver's `CS` library to the WebKit GPU policy. SSDT-PNLF uses `\_SB.PC00.GFX0` for backlight control. The eDP boot arguments handle link training and wake. This download contains the EFI only. Consult WhateverXe's documentation for the matching macOS graphics package.
- **Wireless versions.** Tahoe uses ForbiddenItlwm 0.7.0-beta.3, BTLEAdvFixup 0.9.12, IntelBluetoothFirmware and BlueToolFixup. Some kexts have separate Sequoia entries selected by kernel version. The tuned input plugin is enabled only on Darwin 25.

## Try it from USB

1. Keep a known-working EFI available. Extract the release and copy the `EFI` directory to the root of the USB drive's EFI System Partition. Check for `EFI/BOOT/BOOTx64.efi` and `EFI/OC/config.plist`.
2. Select a trackpad configuration. The supplied `config.plist` uses HID + Tuned. To try RMI + Tuned, copy `EFI/OC/config-RMI-Tuned.plist` over `EFI/OC/config.plist`. The other backup plists are historical snapshots and may use earlier CPU or trackpad settings.
3. Generate a new **MacBookPro16,2** identity with GenSMBIOS. Open the selected plist in ProperTree and fill in the four fields below under `PlatformInfo → Generic`. If you later switch to a backup plist, apply the same private identity to it before booting.

   | Field | Value for your machine |
   |---|---|
   | `SystemSerialNumber` | Generated system serial |
   | `MLB` | Corresponding board serial |
   | `SystemUUID` | Corresponding SmUUID |
   | `ROM` | A stable, machine-specific six-byte value entered as Data |

4. If available, run the version of `ocvalidate` that matches your OpenCore build. Boot from USB and test the keyboard, trackpad, scrolling, Wi-Fi, audio and display wake before installing on the internal drive. The sanitized release needs a boot test with your own identifiers.
5. For the default HID profile, check attachment with `ioreg -r -c VoodooI2CHIDDevice -d 1 -w0`. For RMI, use `ioreg -r -c RMII2C -d 1 -w0`. If boot or input fails, return to your known-working EFI.

The reference configuration disables SecureBootModel and sets a custom SIP value. Review these settings and the boot arguments before use. Publish only sanitized templates. Keep personalized EFI copies, system logs and NVRAM dumps private.

## Credits and references

- Bootloader, picker resources and CPU tools: [OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), [OcBinaryData](https://github.com/acidanthera/OcBinaryData), [CPUFriend](https://github.com/acidanthera/CPUFriend), [CPUFriendFriend](https://github.com/corpnewt/CPUFriendFriend)
- Trackpad: [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), [VoodooRMI](https://github.com/VoodooSMBus/VoodooRMI), [VoodooInput](https://github.com/acidanthera/VoodooInput), [chxnathanaels' T14 fork](https://github.com/chxnathanaels/VoodooI2C-Tuned). The exact source commit of the reference EFI's VoodooI2C binary remains unverified.
- Graphics: [WhateverXe](https://github.com/b00t0x/WhateverXe), [qqaoshi888's fork](https://github.com/qqaoshi888/WhateverXe), [WebGL issue 276](https://github.com/b00t0x/WhateverXe/issues/276)
- Wireless: [ForbiddenItlwm and BTLEAdvFixup](https://github.com/retropineaple/ForbiddenItlwm), [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)
- Reference configurations: [MaoRM93's X1G9 EFI](https://github.com/MaoRM93/ThinkPad-X1Carbon-Gen9-2021-HackintoshEFI) supplied the picker resources. The CPU tuning values were informed by a Dell Latitude 5320 configuration and applied to the X1G9's own Tahoe profile.
- Personalization: [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), [ProperTree](https://github.com/corpnewt/ProperTree), [OpenCore identity setup](https://dortania.github.io/OpenCore-Post-Install/universal/iservices.html)

Third-party components retain their respective authorship and licenses. Several bundled kexts are custom builds.
