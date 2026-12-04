# 🐧 Arch Linux Xfce4 Auto Install Script

> Script tự động cài đặt **Xfce4 Desktop** + **LightDM** + **OpenSSH** trên Arch Linux.

[![Arch Linux](https://img.shields.io/badge/Arch_Linux-1793D1?style=for-the-badge&logo=arch-linux&logoColor=white)](https://archlinux.org/)
[![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnu-bash&logoColor=white)](https://www.gnu.org/software/bash/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](https://opensource.org/licenses/MIT)
[![GitHub stars](https://img.shields.io/github/stars/DKhoa25/arch-xfce-installer?style=for-the-badge&color=yellow)](https://github.com/DKhoa25/arch-xfce-installer/stargazers)

---

## 📋 Mục lục

- [✨ Tính năng](#-tính-năng)
- [📋 Yêu cầu](#-yêu-cầu)
- [🚀 Cài đặt nhanh](#-cài-đặt-nhanh)
- [📖 Tạo script thủ công](#-tạo-script-thủ-công)
- [🔧 Cấu hình sau cài đặt](#-cấu-hình-sau-cài-đặt)
- [❗ Xử lý lỗi thường gặp](#-xử-lý-lỗi-thường-gặp)
- [🛠️ Tùy chỉnh script](#️-tùy-chỉnh-script)
- [❓ Hỏi đáp](#-hỏi-đáp)
- [☕ Ủng hộ tác giả (Donate)](#-ủng-hộ-tác-giả-donate)
- [🤝 Đóng góp](#-đóng-góp)
- [📄 Giấy phép](#-giấy-phép)

---

## ✨ Tính năng

| Tính năng | Mô tả |
| :--- | :--- |
| 🚀 **Xfce4** | Môi trường desktop nhẹ, nhanh và ổn định |
| 🔌 **xfce4-goodies** | Plugin và công cụ mở rộng |
| 🖥️ **LightDM** | Màn hình đăng nhập đồ họa (chỉ Xfce4) |
| 🔒 **OpenSSH** | Kết nối từ xa, tự động khởi động |
| ⚡ **Tự động hóa** | Cài đặt với 1 script duy nhất |
| 🎨 **Tùy chỉnh sẵn** | Cấu hình LightDM tối ưu cho Xfce4 |

---

## 📋 Yêu cầu

- <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/archlinux/archlinux-original.svg" width="16" height="16"/> **Arch Linux** (hoặc các bản phân phối dựa trên Arch)
- 🌐 **Kết nối Internet** (để tải các gói từ kho)
- 🔑 **Quyền sudo** (hoặc tài khoản root)
- 💾 **Dung lượng trống**: ~2GB

---

## 🚀 Cài đặt nhanh

```bash
# Bước 1: Tải script
curl -O https://raw.githubusercontent.com/DKhoa25/arch-xfce-installer/main/xfce.sh

# Bước 2: Cấp quyền thực thi
chmod +x xfce.sh

# Bước 3: Chạy script
./xfce.sh

# Bước 4: Khởi động lại hệ thống
sudo reboot
```

---

## 📖 Tạo script thủ công

Nếu không thể tải trực tiếp bằng `curl`, bạn có thể tạo file thủ công:

```bash
nano xfce.sh
```

Dán nội dung script vào, lưu lại (`Ctrl + O` -> `Enter` -> `Ctrl + X`), sau đó cấp quyền và chạy:

```bash
chmod +x xfce.sh && ./xfce.sh
```

---

## 🔧 Cấu hình sau cài đặt

### 1. Kiểm tra trạng thái dịch vụ
```bash
# Kiểm tra LightDM
systemctl status lightdm

# Kiểm tra OpenSSH
systemctl status sshd
```

### 2. Cài đặt thêm font chữ & bộ gõ tiếng Việt (Tùy chọn)
```bash
sudo pacman -S noto-fonts noto-fonts-cjk noto-fonts-emoji fcitx5-im fcitx5-unikey
```

---

## ❗ Xử lý lỗi thường gặp

- **Lỗi không khởi động được màn hình đăng nhập (LightDM):**
  Kiểm tra driver đồ họa (Intel/AMD/NVIDIA) đã được cài đặt chưa, sau đó khởi động lại dịch vụ:
  ```bash
  sudo systemctl restart lightdm
  ```
- **Lỗi `pacman: command not found` hoặc khóa database:**
  Xóa file lock nếu bị kẹt tiến trình cập nhật trước đó:
  ```bash
  sudo rm -f /var/lib/pacman/db.lck
  sudo pacman -Syu
  ```

---

## 🛠️ Tùy chỉnh script

Bạn có thể chỉnh sửa trực tiếp file `xfce.sh` trước khi chạy để thêm các phần mềm cá nhân (ví dụ: trình duyệt web, trình quản lý file, công cụ lập trình):

```bash
# Ví dụ thêm Firefox và Neofetch vào danh sách cài đặt trong script
sudo pacman -S --noconfirm firefox neofetch
```

---

## ❓ Hỏi đáp

- **Script này có chạy được trên Archinstall (bản cài tối giản) không?**  
  Có. Script được thiết kế tối ưu để chạy ngay sau khi cài đặt Arch Linux base xong.
- **Tôi có thể dùng Desktop Environment khác ngoài Xfce4 không?**  
  Script này tập trung tối ưu riêng cho Xfce4 + LightDM để đảm bảo hiệu năng nhẹ nhất.

---

## ☕ Ủng hộ tác giả (Donate)

Nếu bạn thấy script này hữu ích, tiết kiệm thời gian và muốn mời tác giả một ly cà phê, bạn có thể ủng hộ qua các kênh dưới đây:

1. **Quét mã QR (MoMo / Ngân hàng):**  
   <br>
   <img width="220" alt="Mã QR Donate" src="https://github.com/user-attachments/assets/e185e4f4-5a3d-4cf1-aff7-491c049d78cc" />

2. **PayPal:** [paypal.me/DKhoa78](https://paypal.me/DKhoa78)

---

## 🤝 Đóng góp

Mọi đóng góp, báo lỗi hoặc đề xuất tính năng mới đều được hoan nghênh!

1. Fork dự án này
2. Tạo nhánh tính năng mới (`git checkout -b feature/TinhNangMoi`)
3. Commit thay đổi của bạn (`git commit -m 'Thêm tính năng mới'`)
4. Push lên nhánh (`git push origin feature/TinhNangMoi`)
5. Tạo một **Pull Request**

### 📞 Liên hệ
- **Tác giả:** Khoa Phan (DKhoa78)
- **GitHub:** [@DKhoa25](https://github.com/DKhoa25)
- **Telegram:** [@DKhoa78](https://t.me/DKhoa78)

---

## 📄 Giấy phép

Dự án được phân phối dưới giấy phép **MIT License**. Xem chi tiết tại file [LICENSE](LICENSE).

<div align="center">
  <sub>Built with ❤️ by <a href="https://github.com/DKhoa25">DKhoa25</a></sub>
</div>
