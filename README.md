# Lab 15: Phân tích Cây tiến trình và Dòng lệnh (`pstree` & `cmdline`) — MemLabs Lab 3

Kho lưu trữ tổng hợp mã băm toàn vẹn, log phân tích Volatility 3 và các hiện vật trích xuất phục vụ báo cáo nhóm **Lab 15** (Bộ dữ liệu *MemLabs Lab 3 – The Evil's Den*).

## 1. Thông tin Chứng cứ & Toàn vẹn Dữ liệu
* **Bộ dữ liệu:** MemLabs Lab 3 (*The Evil's Den*) — `MemoryDump_Lab3.raw` (`1.048.510.464` byte)
* **Hệ điều hành mục tiêu:** Windows 7 SP1 x86 (`7601.19135`, PAE) — `SystemTime`: `2018-09-30 09:47:54 UTC`
* **Công cụ & môi trường phân tích:** Kali Linux, Volatility 3 Framework `2.28.2` (Python `3.13` venv), `steghide 0.6.0`
* **MD5 gói nén (`MemLabs-Lab3.7z`):** `c41a03bc57b6965ce3f9dbc9df19ba10`
* **MD5 ảnh RAM gốc (`MemoryDump_Lab3.raw`):** `ce4e7adc4efbf719888d2c87256d1da3`
* **SHA-256 ảnh RAM gốc (trước & sau phân tích):** `a43797b924f7de2629dc466f61e3c7edff1484e9ad6ac702bddd4c9d5f4be1e5`
* **Lưu trữ gói dữ liệu gốc:** Tệp nén `MemLabs-Lab3.7z` (`253.763.080` byte) được đính kèm riêng tại mục **Releases (`v1.0`)** của repository này do vượt giới hạn dung lượng tệp trực tiếp của GitHub.

## 2. Tóm tắt Kết quả Điều tra (Trong phạm vi chứng cứ)
1. **Phân tích cây tiến trình (`windows.pstree`) & tham số dòng lệnh (`windows.cmdline`):**
   * Tiến trình giao diện `explorer.exe` (`PID 5300`, tạo lúc `09:28:36 UTC`) có tiến trình con `DumpIt.exe` (`PID 4116`, `09:45:43 UTC` — công cụ thu thập RAM) và hai tiến trình `notepad.exe`:
     * `PID 3736` (`09:47:49 UTC`): `"C:\Windows\system32\NOTEPAD.EXE" C:\Users\hello\Desktop\evilscript.py`
     * `PID 3432` (`09:47:50 UTC`): `"C:\Windows\system32\NOTEPAD.EXE" C:\Users\hello\Desktop\vip.txt`
   * Hồ sơ ghi nhận sự hiện diện của tiến trình `msiexec.exe /V` (`PID 1016`, `09:39:03 UTC`) và đối tượng tệp `\Users\hello\Downloads\python-2.7.15.msi` (`0x3e1f52f0` trong `filescan`), nhưng các log hiện có chưa đủ căn cứ để kết luận việc cài đặt Python hay thời điểm thực thi script trên máy nguồn.
2. **Trích xuất, khôi phục & kiểm chứng hiện vật (`windows.filescan`, `windows.dumpfiles`, `steghide`):**
   * Quét bộ nhớ ghi nhận ba đối tượng tệp liên quan: `evilscript.py.py` (`0x3de1b5f0` — ghi nhận khác biệt tên gọi so với `evilscript.py` trong `cmdline`), `vip.txt` (`0x3e727e50`) và `suspision1.jpeg` (`0x4f34148`).
   * Mã nguồn trích xuất thực hiện phép biến đổi **XOR với khóa `3`** sau đó mã hóa **Base64** thành chuỗi `am1gd2V4M20wXGs3b2U=` trong `vip.txt`. Giải mã ngược thu được nửa đầu thông điệp: **`inctf{0n3_h4lf`**.
   * Sử dụng chuỗi trên làm passphrase trích xuất dữ liệu nhúng (`secret text`) từ `suspision1.jpeg` bằng `steghide` thu được tệp `16` byte (`b'_1s_n0t_3n0ugh}\n'`, SHA-256: `e8a675d96100c8da6e39a338f60405f45ca99c35e7eab19950f6301afbbd0c1d`).
   * **Thông điệp hoàn chỉnh (sau khi loại byte `LF` cuối khi ghép):** `inctf{0n3_h4lf_1s_n0t_3n0ugh}`

## 3. Cấu trúc Tệp thực tế trong Repository
```text
DFIR-Lab15-MemLabs3/
├── .gitignore
├── README.md
├── 01-evidence-integrity/
│   └── initial_hashes.sha256
├── 02-volatility-logs/
│   ├── cmdline.txt
│   ├── filescan_hits.txt
│   └── pstree.txt
└── 03-extracted-artifacts/
    ├── evilscript.py.py
    ├── secret_text.txt
    ├── steghide_verification.log
    ├── suspision1.jpeg
    └── vip.txt
