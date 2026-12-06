<p align="center">
  <img src="https://raw.githubusercontent.com/Kryvanta/.github/main/profile/banner.svg" alt="Kryvanta" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/iOS-iDesk-0A84FF?style=for-the-badge&logo=apple&logoColor=white" alt="iDesk">
  <img src="https://img.shields.io/badge/Android-Olyvexis-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Olyvexis">
  <img src="https://img.shields.io/badge/USB_Mirror-Mirrovex-F97316?style=for-the-badge&logo=apple&logoColor=white" alt="Mirrovex">
  <img src="https://img.shields.io/badge/Virtual_Mac-Trilith-6366F1?style=for-the-badge&logo=android&logoColor=white" alt="Trilith">
  <img src="https://img.shields.io/badge/Linux-Lunixis-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Lunixis">
  <img src="https://img.shields.io/badge/Windows-Virexon-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Virexon">
  <img src="https://img.shields.io/badge/License-AGPL--3.0-8B5CF6?style=for-the-badge" alt="AGPL-3.0">
</p>

**Open-source system tools for iPhone and Android.** Kryvanta builds desktop environments, low-latency USB screen mirroring, Linux/Windows compatibility layers, and system virtualization tools for mobile devices.

[Tiếng Việt](#tiếng-việt)

## Projects

| Project | Platform | Latest | What it does |
| --- | --- | --- | --- |
| [**iDesk**](https://github.com/Kryvanta/iDesk) | iPhone / iPad (iOS 17+) | `v0.7.1` | Desktop mode on HDMI, AirPlay or a laptop browser (Laptop Mode 2.0 with H.264 60 fps VideoToolbox streaming, QR code, Bonjour, file drop, and clipboard sync), SFTP remote file manager, saved workspace layouts, SSH profiles, and iOS apps from IPA files. |
| [**Olyvexis**](https://github.com/Kryvanta/Olyvexis) | Android 11+ | `v0.3.1` | Desktop mode with 4 virtual workspaces, saved presets, per-app DPI, and Web Client 2.0 (QR code, mDNS, file drop, and two-way clipboard sync) over USB-C / HDMI or Wi-Fi. Uses [Shizuku](https://shizuku.rikka.app/). |
| [**Mirrovex**](https://github.com/Kryvanta/Mirrovex) | Windows / macOS + iPhone (iOS 27+) / Android | `v0.3.1` | Mirror and control iPhone (60 fps USB) and Android Engine 2.0 (`app_process` 60 fps H.264, 5-finger multi-touch, foldable rotation, wireless ADB), PNG/MP4 capture, ADS scaling, and Kryvanta USB Link to Olyvexis. |
| [**Trilith**](https://github.com/Kryvanta/Trilith) | Android 10+ (ARM64) | `v0.2.1` | Run macOS Sequoia on Android using an ARM64 JIT, Vulkan shader translation (`libair2spv.so`), AAudio sound, `http://10.0.2.4/` WebDAV file sharing & clipboard bridge, performance profiles, and 48 C thermal guard. |
| [**Lunixis**](https://github.com/Kryvanta/Lunixis) | Android 10+ (ARM64) | `v0.1.0` | Run Ubuntu and Alpine Linux on Android via PRoot or Root Chroot with an embedded Xlorie X11 server, XFCE4 desktop, Turnip + Zink GPU acceleration, multi-tab PTY terminal, PulseAudio TCP sound, external displays, and 1-tap Shizuku Phantom Process Killer protection. |
| [**Virexon**](https://github.com/Kryvanta/Virexon) | Android 8.0+ (ARM64) | `v0.1.2` | Run Windows apps and 3D games (Proton ARM64EC + Mesa Turnip + DXVK) plus hybrid Root/Non-Root Windows 10/11 ARM64 VMs powered by QEMU AArch64 (`KVM` / `TCG`), EDK2 UEFI, RFB/VNC viewer, qcow2 snapshots, and external displays. |

## Ecosystem Workflows

- **Mirrovex + Olyvexis (Kryvanta Link)**: plug an Android phone via USB and launch Olyvexis Web Client directly at `http://127.0.0.1:8765` from Mirrovex Settings.
- **iDesk & Olyvexis Laptop Mode 2.0**: scan a QR code or pick the device via Bonjour / mDNS in a browser to mirror the phone desktop, drag-and-drop files, and sync clipboard text.
- **Diagnostics across apps**: one-tap diagnostic reports in iDesk, Mirrovex, and Trilith include runtime versions, GPU/decoder info, and logs for fast issue reporting.

| iDesk | Olyvexis |
| --- | --- |
| ![iDesk desktop mode on iOS](https://raw.githubusercontent.com/Kryvanta/iDesk/main/docs/screenshots/desktop-browser.jpg) | ![Olyvexis desktop mode on Android](https://raw.githubusercontent.com/Kryvanta/Olyvexis/main/docs/screenshots/desktop.jpg) |
| **Mirrovex** | **Trilith** |
| ![Mirrovex USB mirroring and key editor](https://raw.githubusercontent.com/Kryvanta/Mirrovex/main/docs/screenshots/key-editor.jpg) | ![Trilith macOS Sequoia on Android](https://raw.githubusercontent.com/Kryvanta/Trilith/main/docs/screenshots/macos-desktop.jpg) |

## Principles

- **Open source**: every repository is licensed under [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html).
- **No root, no jailbreak**: designed around standard device interfaces without modifying the host OS.
- **Lean**: focused codebases where no feature stays unless it is used.

Bug reports and ideas are welcome as issues in each repository.

---

## Tiếng Việt

**Bộ công cụ hệ thống mã nguồn mở cho iPhone và Android.** Kryvanta phát triển môi trường desktop, phản chiếu màn hình độ trễ thấp qua USB, lớp tương thích Linux/Windows và công cụ ảo hóa hệ thống trên thiết bị di động.

| Dự án | Nền tảng | Mới nhất | Chức năng |
| --- | --- | --- | --- |
| [**iDesk**](https://github.com/Kryvanta/iDesk) | iPhone / iPad (iOS 17+) | `v0.7.1` | Chế độ desktop qua HDMI, AirPlay hoặc trình duyệt laptop (Laptop Mode 2.0 truyền H.264 60 fps phần cứng, mã QR, Bonjour, kéo thả tệp và đồng bộ clipboard), trình quản lý tệp SFTP, lưu bố cục workspace, lưu SSH host và chạy app iOS từ IPA. |
| [**Olyvexis**](https://github.com/Kryvanta/Olyvexis) | Android 11+ | `v0.3.1` | Chế độ desktop với 4 workspace ảo, preset bố cục, DPI riêng từng app và Web Client 2.0 (mã QR, mDNS, kéo thả tệp, clipboard hai chiều) qua USB-C / HDMI hoặc Wi-Fi. Dùng [Shizuku](https://shizuku.rikka.app/). |
| [**Mirrovex**](https://github.com/Kryvanta/Mirrovex) | Windows / macOS + iPhone (iOS 27+) / Android | `v0.3.1` | Phản chiếu và điều khiển iPhone (USB 60 fps) lẫn Android Engine 2.0 (`app_process` H.264 60 fps, đa điểm 5 ngón, hỗ trợ máy gập, ADB Wi-Fi), chụp PNG / quay MP4, ADS scale và Liên kết USB tới Olyvexis. |
| [**Trilith**](https://github.com/Kryvanta/Trilith) | Android 10+ (ARM64) | `v0.2.1` | Chạy macOS Sequoia trên Android bằng JIT ARM64, dịch shader Vulkan (`libair2spv.so`), âm thanh AAudio, chia sẻ tệp WebDAV `http://10.0.2.4/` và clipboard hai chiều, cấu hình hiệu năng cùng bảo vệ quá nhiệt 48 C. |
| [**Lunixis**](https://github.com/Kryvanta/Lunixis) | Android 10+ (ARM64) | `v0.1.0` | Chạy Ubuntu và Alpine Linux trên Android qua PRoot hoặc Chroot với Xlorie X11 tích hợp, desktop XFCE4, tăng tốc GPU Turnip + Zink, terminal PTY đa tab, âm thanh PulseAudio TCP, xuất màn hình ngoài và tắt Phantom Process Killer bằng Shizuku/Root. |
| [**Virexon**](https://github.com/Kryvanta/Virexon) | Android 8.0+ (ARM64) | `v0.1.2` | Chạy ứng dụng/game Windows (Proton ARM64EC + Mesa Turnip + DXVK) và máy ảo Windows 10/11 ARM64 Hybrid Root/Non-Root với QEMU AArch64 (`KVM` / `TCG`), EDK2 UEFI, viewer RFB/VNC, snapshot `qcow2` và xuất màn hình ngoài. |

## Liên kết hệ sinh thái

- **Mirrovex + Olyvexis (Kryvanta Link)**: cắm Android qua cáp USB và mở thẳng Olyvexis Web Client tại `http://127.0.0.1:8765` ngay trong Cài đặt của Mirrovex.
- **iDesk & Olyvexis Laptop Mode 2.0**: quét mã QR hoặc tìm qua Bonjour / mDNS trên trình duyệt để điều khiển desktop điện thoại, kéo thả tệp và đồng bộ clipboard.
- **Chẩn đoán đồng bộ**: các ứng dụng đều có nút sao chép thông tin chẩn đoán kèm cấu hình thiết bị, GPU và nhật ký để gửi báo lỗi nhanh.

Tất cả dự án đều phát hành theo giấy phép [AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), không cần root hay jailbreak. Góp ý và báo lỗi qua mục Issues của từng kho mã nguồn.
