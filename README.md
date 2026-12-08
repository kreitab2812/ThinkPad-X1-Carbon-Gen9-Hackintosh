# ThinkPad X1 Carbon Gen 9 · macOS Tahoe · OpenCore

Tiếng Việt · [English](README_en.md)

EFI cộng đồng cho Lenovo ThinkPad X1 Carbon Gen 9 dùng Intel Core i7-1185G7. Cấu hình mặc định dùng trackpad Synaptics qua I²C HID, bộ lọc VoodooInput từ ThinkPad T14 và OpenCanopy GoldenGate. Repo cung cấp thư mục EFI để thử qua USB. Người dùng cần điền định danh SMBIOS riêng trước khi boot.

## Máy tham chiếu

| Thành phần | Cấu hình |
|---|---|
| CPU / iGPU | Intel Core i7-1185G7, Tiger Lake, 4 nhân / 8 luồng, Iris Xe |
| Màn hình trong | eDP, picker dùng độ phân giải tối đa và HiDPI 2× |
| Trackpad | Synaptics SYNA8008, VID:PID 06CB:CE58, ACPI TPD0, chuẩn PNP0C50 |
| Firmware | Bản vá touchpad viết cho DSDT BIOS 1.78 của X1G9 |
| Hệ điều hành mục tiêu | macOS Tahoe, Darwin 25.x |
| SMBIOS | MacBookPro16,2 |
| RAM, SSD, model card Wi-Fi, mã panel | Chưa xác minh cho bản công bố |

## Những gì đã kiểm tra

| Hạng mục | Trạng thái và phạm vi |
|---|---|
| CPU | IORegistry trên Tahoe đã ghi nhận X86PlatformPlugin hoạt động. Profile CPUFriend bên dưới là cấu hình thử. Chưa có số đo đối chứng về thời lượng pin, nhiệt độ hoặc hiệu năng. |
| Trackpad | IORegistry đã nhận đúng thiết bị với VoodooI2CHID. Nhánh RMI cũng đã nhận RMI4 ở chế độ polling trên máy thật. Người thử xác nhận cuộn hai ngón và cử chỉ hoạt động trên RMI, rê ngang cải thiện sau bản vá X/Y. Tổ hợp HID + Tuned mặc định cần kiểm tra lại trên máy người tải. |
| Đồ họa | WhateverXe tùy biến có cấu hình eDP và sửa WebGL. Bản vá đã được kiểm tra trên tệp. Chưa có kết quả xác nhận Safari WebGL 2, màn hình ngoài hoặc đánh thức màn hình cho bản đóng gói này. |
| Wi-Fi / Bluetooth | Đã cấu hình driver Intel cho Tahoe. Cần thử kết nối lại sau sleep, AirDrop hai chiều và Instant Hotspot với card, phiên bản macOS và thiết bị Apple thực tế. |
| Âm thanh / pin | AppleALC, SimpleHDA, TGLDmic, VirtualSMC, SMCBatteryManager, ECEnabler và ReYogaSMC có trong cấu hình. Cần kiểm tra loa, jack, mic và báo pin trên từng máy. |
| USB / sleep | Dùng USBToolBox + UTBDefault; chưa có bản đồ cổng UTBMap riêng. Chưa xác nhận toàn bộ cổng, dock, Thunderbolt hoặc sleep qua đêm. |

## Các thay đổi riêng

- **Khởi động.** OpenCanopy dùng chế độ External, PickerAttributes 145, theme GoldenGate. Có thêm Syrah và Chardonnay. Timeout bằng 0 để người dùng tự chọn mục boot.
- **Trackpad.** Firmware giữ VoodooI2C 2.9.1 có nhận diện Tiger Lake-LP và Tiger Lake-H. SSDT-X1TPD hoạt động cùng bản đổi tên TPD0._CRS thành XCRS; bản vá kiểm tra cả chữ ký và kích thước DSDT. Boot-arg `-vi2c-force-polling` bật polling. BIOS khác cần đối chiếu DSDT trước khi áp dụng.
- **Bộ lọc chuyển động.** Chỉ VoodooInput-Tuned 1.1.7 của fork T14 được nạp trên Tahoe. `vismooth=8` làm mượt chuyển động nhỏ; `-vipalm` giữ xử lý tiếp xúc lòng bàn tay. Đọc giá trị sau boot bằng `sysctl debug.vi_smooth debug.vi_palm` (mong đợi 8 và 1).
- **RMI tùy chọn.** VoodooRMI 1.4.3 và RMII2C vẫn nằm trong EFI. Cấu hình RMI Tuned bật bản vá riêng cho SYNA8008 để đảo hai kích thước vật lý X/Y. Bản vá này tắt ở chế độ HID mặc định.
- **CPU.** CPUFriend 1.3.0 dùng provider tạo từ profile MacBookPro16,2 trên Tahoe. Hai vector đổi EPP từ 0x80 lên mức ưu tiên hiệu năng 0x40 và PerfBias từ 0x07 sang 0x05; các phần LFM, nhiệt và ngủ/thức giữ theo profile nguồn. SSDT-PLUG và CPUID spoof Ice Lake đi kèm EFI.
- **iGPU.** WhateverXe 0.8.7 custom giữ phần xử lý dành cho X1G9. Bản sửa WebGL cho phép thư viện CS của Metal driver trong phạm vi chính sách WebKit GPU. SSDT-PNLF sử dụng `\_SB.PC00.GFX0` cho đèn nền. Các cờ eDP riêng xử lý link training và wake. Gói chỉ gồm EFI; phần WhateverXe Graphics cài trong macOS cần chọn theo tài liệu dự án.
- **Không dây.** Tahoe dùng ForbiddenItlwm 0.7.0-beta.3 và BTLEAdvFixup 0.9.12, kèm IntelBluetoothFirmware và BlueToolFixup. Một số kext có biến thể Sequoia theo MinKernel/MaxKernel. Bản phát hành này tập trung vào Tahoe; plugin input Tuned chỉ bật trên Darwin 25.

## Cài thử và tạo định danh riêng

1. Giữ một USB hoặc EFI đang boot tốt. Tải ZIP ở mục Releases, giải nén và chép thư mục EFI vào gốc phân vùng EFI trên một USB thử. Đường dẫn cần có là `EFI/BOOT/BOOTx64.efi` và `EFI/OC/config.plist`.
2. Chọn cấu hình. Mặc định là `config.plist` (HID + Tuned). Muốn dùng RMI + Tuned, sao chép `config-RMI-Tuned.plist` thành `config.plist`. Các tệp `config-*.plist` khác là mốc khôi phục lịch sử; chúng có thể dùng phiên bản cấu hình CPU hoặc trackpad khác.
3. Dùng GenSMBIOS tạo bộ định danh của riêng máy cho **MacBookPro16,2**. Mở plist đã chọn bằng ProperTree, điền bảng dưới trong `PlatformInfo → Generic`. Mọi plist công khai đều để trống các giá trị cá nhân. Khi dùng một plist dự phòng, điền lại cùng bộ định danh riêng của máy trước khi boot.

   | Khóa | Giá trị cần điền |
   |---|---|
   | SystemSerialNumber | Serial cho model đã tạo |
   | MLB | Board Serial tương ứng |
   | SystemUUID | SmUUID tương ứng |
   | ROM | Dữ liệu 6 byte ổn định, riêng cho máy theo hướng dẫn OpenCore; dùng kiểu Data |

4. Kiểm tra config với ocvalidate đúng phiên bản OpenCore nếu có. Boot từ USB, thử bàn phím, trackpad và cuộn, Wi-Fi, âm thanh, màn hình sau sleep trước khi cân nhắc dùng trên ổ trong. Bản công khai chưa được boot thử sau khi cá nhân hóa cho máy người tải.
5. Trên cấu hình mặc định, chạy `ioreg -r -c VoodooI2CHIDDevice -d 1 -w0` để kiểm tra thiết bị HID. Trên RMI, dùng `ioreg -r -c RMII2C -d 1 -w0`. Nếu gặp lỗi, quay về USB hoặc EFI đã biết hoạt động.

Cấu hình tham chiếu dùng SecureBootModel Disabled và giá trị SIP tùy chỉnh. Người dùng nên xem lại các mục này cùng boot-args trước khi sử dụng. Chỉ chia sẻ bản mẫu đã làm sạch; giữ riêng bản EFI đã cá nhân hóa, log hệ thống và bản dump NVRAM.

## Nguồn và ghi công

- [Acidanthera / OpenCorePkg](https://github.com/acidanthera/OpenCorePkg), [OcBinaryData](https://github.com/acidanthera/OcBinaryData), [CPUFriend](https://github.com/acidanthera/CPUFriend), [CPUFriendFriend](https://github.com/corpnewt/CPUFriendFriend)
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C), [VoodooRMI](https://github.com/VoodooSMBus/VoodooRMI), [VoodooInput](https://github.com/acidanthera/VoodooInput), [fork T14 của chxnathanaels](https://github.com/chxnathanaels/VoodooI2C-Tuned). Chưa xác minh commit nguồn của tệp VoodooI2C trong EFI gốc.
- [WhateverXe](https://github.com/b00t0x/WhateverXe), [fork qqaoshi888](https://github.com/qqaoshi888/WhateverXe), [WebGL issue 276](https://github.com/b00t0x/WhateverXe/issues/276)
- [ForbiddenItlwm và BTLEAdvFixup](https://github.com/retropineaple/ForbiddenItlwm), [IntelBluetoothFirmware](https://github.com/OpenIntelWireless/IntelBluetoothFirmware)
- [EFI X1G9 của MaoRM93](https://github.com/MaoRM93/ThinkPad-X1Carbon-Gen9-2021-HackintoshEFI) cung cấp bộ tài nguyên picker tham khảo. Profile CPU tham khảo thiết lập Dell Latitude 5320 và dùng plist nguồn của X1G9.
- [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS), [ProperTree](https://github.com/corpnewt/ProperTree), [hướng dẫn định danh OpenCore](https://dortania.github.io/OpenCore-Post-Install/universal/iservices.html)

Các thành phần bên thứ ba có tác giả và giấy phép riêng. Tên dự án và phiên bản giúp đối chiếu nguồn; một số kext trong EFI là bản custom.
