# Lab 15: Phân tích Dòng lệnh (`cmdline` & `pstree`) — MemLabs Lab 3

Kho lưu trữ tổng hợp toàn bộ bằng chứng kỹ thuật, log phân tích Volatility 3 và tang vật đã trích xuất phục vụ báo cáo nhóm **Lab 15 (DFIR)**.

## 1. Thông tin Chứng cứ & Toàn vẹn Dữ liệu
* **Bộ dữ liệu:** MemLabs Lab 3 (*The Evil's Den*) — `MemoryDump_Lab3.raw` (1,048,510,464 bytes)
* **Hệ điều hành mục tiêu:** Windows 7 SP1 x86 (`7601.19135`) — `SystemTime`: `2018-09-30 09:47:54 UTC`
* **Công cụ phân tích:** Volatility 3 Framework `2.28.2`, `steghide 0.5.1`, Python `3.13`
* **MD5 gói nén (`MemLabs-Lab3.7z`):** `c41a03bc57b6965ce3f9dbc9df19ba10`
* **MD5 tệp RAM gốc:** `ce4e7adc4efbf719888d2c87256d1da3`
* **SHA-256 trước & sau điều tra:** `a43797b924f7de2629dc466f61e3c7edff1484e9ad6ac702bddd4c9d5f4be1e5` (Khớp 100%)
* *(Tệp nén gốc `MemLabs-Lab3.7z` dung lượng 242 MB được đính kèm tại mục **Releases** của repository này).*

## 2. Tóm tắt Kết quả Điều tra
1. **Cây tiến trình (`windows.pstree`) & Dòng lệnh (`windows.cmdline`):**
   * Tiến trình `explorer.exe` (`PID 5300`) khởi tạo hai tiến trình `notepad.exe` mở trực tiếp kịch bản `C:\Users\hello\Desktop\evilscript.py` (`PID 3736`) và dữ liệu mã hóa `C:\Users\hello\Desktop\vip.txt` (`PID 3432`).
   * Ghi nhận `msiexec.exe` (`PID 1016`) cài đặt `python-2.7.15.msi` lúc `09:39:03 UTC` trước khi thực thi mã độc, và `DumpIt.exe` (`PID 4116`) là nhiễu thu thập chứng cứ lúc `09:45:43 UTC`.
2. **Trích xuất & Giải mã (`windows.filescan` + `windows.dumpfiles` + `steghide`):**
   * Tệp gốc `evilscript.py.py` (kỹ thuật trùng phần mở rộng) mã hóa dữ liệu bằng **XOR khóa `3`** rồi **Base64** thành `am1gd2V4M20wXGs3b2U=` trong `vip.txt`.
   * Giải mã ngược thu được nửa đầu mật khẩu: **`inctf{0n3_h4lf`**.
   * Dùng chuỗi trên làm passphrase giải mã tệp ảnh `suspision1.jpeg` qua `steghide` thu được `secret_text.txt`: **`_1s_n0t_3n0ugh}`**.
   * **Thông điệp khôi phục hoàn chỉnh:** `inctf{0n3_h4lf_1s_n0t_3n0ugh}`

## 3. Cấu trúc Thư mục & Phân công Nhóm
* `01-evidence-integrity/`: Mã băm SHA-256 đối chiếu tính toàn vẹn.
* `02-volatility-logs/`: Kết quả xuất thô của `pstree`, `cmdline` và `filescan`.
* `03-extracted-artifacts/`: Mã nguồn `evilscript.py.py`, `vip.txt`, ảnh `suspision1.jpeg` và `secret_text.txt`.
* `04-screenshots/`: 7 ảnh chụp màn hình bằng chứng từng bước.
* `05-report-and-slides/`: Nơi tổng hợp Phiếu Lab (PDF tối đa 4 trang) và Slide thuyết trình.
