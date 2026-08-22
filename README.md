<div align="center">

# 💤 UNIAFKZONE
### *Next-Generation AFK Zone, Dynamic HUD & Automated Rewards Engine*

[![Minecraft](https://img.shields.io/badge/Minecraft-1.21.4%2B-55FF55?style=for-the-badge&logo=minecraft&logoColor=white)](https://papermc.io)
[![Engine](https://img.shields.io/badge/Engine-Paper%20%7C%20Purpur%20%7C%20Leaf-00F5D4?style=for-the-badge)](https://papermc.io)
[![Performance](https://img.shields.io/badge/Performance-Ultra--Light%20%7C%20Zero--Lag-FFA502?style=for-the-badge)](https://github.com)
[![Java](https://img.shields.io/badge/Java-21%2B-blueviolet?style=for-the-badge&logo=openjdk&logoColor=white)](https://www.oracle.com/java/)

<br/>

**UniAFKZone** là giải pháp quản lý khu vực treo máy (AFK Pool / AFK Zone) cao cấp dành cho máy chủ Minecraft hiện đại.  
Được thiết kế nhằm **tối ưu tỷ lệ giữ chân người chơi (Player Retention)**, plugin mang đến giao diện hiển thị tiến trình thời gian thực (Real-time HUD) sống động cùng hệ thống phần thưởng tự động linh hoạt.

[Tính Năng](#-tính-năng-nổi-bật) • [Cấu Hình Mẫu](#-cấu-hình-mẫu-configyml) • [Lệnh & Quyền](#-lệnh--quyền-hạn) • [Cài Đặt Nhanh](#-cài-đặt-trong-30-giây)

---

</div>

## ⚡ Điểm Khác Biệt Của UniAFKZone

```yaml
  📐 3D Bounding Box     ── Xác định vùng treo máy chuẩn xác qua 2 tọa độ góc (x, y, z).
  📊 Dynamic HUD Title   ── Hiển thị Title & Subtitle mượt mà kèm thanh Progress Bar & %.
  🎁 Đa Dạng Phần Thưởng ── Thực thi lệnh Console trao Tiền, Points, Key Crate, Vật phẩm.
  🍃 Siêu Nhẹ & Tối Ưu   ── Tự động hủy đếm khi người chơi bước ra ngoài, 0% lãng phí RAM.
  🎨 Mã Màu HEX RGB      ── Hỗ trợ chuẩn màu hiện đại 16 triệu màu (&#RRGGBB).
```

---

## 💎 Hệ Thống Tính Năng Chi Tiết

### 1. 📐 Thiết Lập Khu Vực Không Gian 3D (3D Bounding Box)
* Quản lý vùng AFK dạng khối hộp chữ nhật dựa trên 2 tọa độ góc đối diện (`first` & `second`).
* Tự động phát hiện khi người chơi **bước vào** (bắt đầu tích lũy thời gian) và **bước ra** (tự động reset đếm về 0 để chống gian lận).

---

### 2. 📊 Giao Diện Tiến Trình Thời Gian Thực (Dynamic HUD)
* Người chơi đứng trong khu vực sẽ liên tục nhìn thấy **Title & Subtitle** đếm ngược:
  * ⏳ **`%time_left%`**: Thời gian đếm lùi chuẩn định dạng phút:giây (`mm:ss`).
  * 📈 **`%percent%`**: Phần trăm hoàn thành chu kỳ treo máy (`0%` ➔ `100%`).
  * 🟩 **`%bar%`**: Thanh tiến trình đồ họa trực quan (tùy chỉnh ký tự, độ dài, màu sắc kích hoạt/chờ).

---

### 3. 🎁 Cơ Chế Trả Thưởng Tự Động & Âm Thanh Vinh Danh
* Sau khi tích lũy đủ thời gian yêu cầu (mặc định 15 phút / 900 giây):
  * Tự động chạy danh sách lệnh Console linh hoạt (`Eco`, `PlayerPoints`, `Crates`, `Items`...).
  * Phát âm thanh nâng cấp cấp độ (`ENTITY_PLAYER_LEVELUP`) rực rỡ.
  * Tự động reset chu kỳ để người chơi tiếp tục tích lũy nhận mốc tiếp theo.

---

## ⚙️ Cấu Hình Mẫu (`config.yml`)

```yaml
# ==========================================================
#                     UniAFKZone Config
# ==========================================================

afk-zone:
  enabled: true
  world: "world"               # Thế giới chứa khu vực AFK
  
  # Tọa độ giới hạn vùng AFK (Bounding Box)
  first:
    x: -946.0
    y: 81.0
    z: -345.0
  second:
    x: -934.0
    y: 99.0
    z: -329.0
  
  time: 900                    # Thời gian yêu cầu để nhận quà (giây)
  
  display:
    title: "&#5FE2C5&lAFK"
    subtitle: "&8[&#DFCFF6%time_left%&8] &8[&#5FE2C5%bar%&8] &f%percent%%"
    bar:
      size: 20
      active-char: "|"
      inactive-char: "|"
      active-color: "&#5FE2C5"
      inactive-color: "&7"
      
  reward:
    commands:
      - "eco give %player% 800"
      - "p give %player% 2"
      - "crate key give %player% afk 1"
    message: "&8[&eAFK&8] &aBạn đã nhận quà thưởng treo máy!"
    sound: "ENTITY_PLAYER_LEVELUP"

messages:
  prefix: "&8[&bUniAFK&8] "
  no-permission: "&7Không có quyền thực hiện lệnh này."
  reload: "&aTải lại thành công!"
  usage: "&fCách dùng: &7/uniafkzone reload"
```

---

## 🎮 Lệnh & Quyền Hạn

| Lệnh | Quyền Hạn | Mô Tả |
| :--- | :--- | :--- |
| `/uniafkzone reload` | `uniafkzone.admin` *(Mặc định: OP)* | Nạp lại toàn bộ tệp cấu hình tức thì |

---

## 🚀 Cài Đặt Trong 30 Giây

1. Thả `UniAFKZone.jar` vào thư mục `/plugins/` của máy chủ.
2. Khởi động lại server (Hỗ trợ **Paper/Purpur/Leaf 1.21.4+**, **Java 21+**).
3. Đứng tại 2 góc đối diện của hồ/phòng AFK ➔ Ghi nhận tọa độ vào `config.yml` ➔ Gõ `/uniafkzone reload` để kích hoạt ngay!

---

<div align="center">

**UniAFKZone — Giữ Chân Người Chơi & Tăng Trưởng Chỉ Số Trực Tuyến Đột Phá!**

*Được phát triển bởi **hienleeone** cho hệ thống UniSky Network.*

</div>
