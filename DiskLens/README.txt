# DiskLens

โปรแกรมวิเคราะห์พื้นที่ดิสก์ ดูขนาดโฟลเดอร์ ไดรฟ์ และไดรฟ์เครือข่าย ค้นหาไฟล์ หาไฟล์ซ้ำ
สถิติชนิดและขนาดไฟล์ พร้อมส่งออกรายงาน (TXT, CSV, HTML, XML)

A modern disk space analyzer: folder sizes, local / mapped / network drives (UNC paths),
file search with filters, duplicate finder (CRC32), file type and file size statistics,
reports in TXT, CSV, HTML and XML. Thai and English, dark and light themes, Prompt font.

ติดตามคลิปสอนไอทีได้ที่ช่อง YouTube **BUGpairoj** — https://www.youtube.com/c/BUGpairoj

## Supported systems / ระบบที่รองรับ

| System | Package |
|---|---|
| Windows 7 SP1 64-bit, 8, 8.1, 10, 11 | `DiskLens-<version>-x64-setup.exe` or the portable `.zip` |
| Windows Server 2008 R2 SP1, 2012 (R2), 2016, 2019, 2022, 2025 | same as above |
| Linux x86_64 / arm64 (Ubuntu 22.04+, Debian 12+, Fedora, openSUSE...) | `.deb`, `.rpm` or `.tar.gz` (`./install.sh`) |
| macOS 10.13+ (Apple silicon and Intel) | `.dmg` (drag to Applications) or `.pkg` |

## Network drives / ไดรฟ์เครือข่าย

- Windows: the **Network Drives** page maps a share (`\\server\share`) to a drive letter, with
  optional user name and password and "reconnect at sign-in", lists connected drives and lets
  you disconnect them. Any `\\server\share\folder` path can also be scanned directly.
- macOS: mounted shares under `/Volumes` appear on the Drives page; connect with Finder
  (Go > Connect to Server, `smb://server/share`) first.
- Linux: mounted CIFS/NFS/SSHFS shares appear on the Drives page; `smb://` shares opened in the
  file manager appear under `/run/user/<id>/gvfs`.

## Building / การสร้างไฟล์ติดตั้ง

- Windows: `packaging\windows\build-windows.ps1` (needs the nightly GNU Rust toolchain with
  `rust-src`, and Inno Setup 6.3+ for the installer).
- Linux: `bash packaging/linux/build-linux.sh`
- macOS: `bash packaging/macos/build-macos.sh`
- All three at once on GitHub: `.github/workflows/build.yml` (Actions > Installers > Run workflow).

Development run: `cargo run`. Screenshot of a page without showing a window in front:
`disklens --screenshot shot.png --page folders --scan "C:\Windows"`.

## Credits

- Font: Prompt by Cadson Demak, SIL Open Font License 1.1 (`assets/fonts/OFL.txt`).
- Built with Rust and egui.
