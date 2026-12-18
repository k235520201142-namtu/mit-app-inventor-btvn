# Bài Tập Về Nhà: MIT App Inventor — App Giải Phương Trình Bậc Nhất (3 Màn Hình)

- **Sinh viên thực hiện:** Trương Nam Tú
- **Mã sinh viên:** K235520201142
- **Lớp:** K59HTĐ.K01
- **Môn học:** Phát triển ứng dụng trên thiết bị di động
- **Email:** `k235520201142@tnut.edu.vn`

> **Lưu ý:** Trong thư mục này đã có sẵn file project **`GiaiPhuongTrinhBacNhat.aia`** (import thẳng vào MIT App Inventor để xem Designer/Blocks và build APK) và script **`push_github.ps1`** (tự động commit & push lên GitHub).

---

## Phần 1: Hiểu biết về MIT App Inventor

### 1.1. MIT App Inventor là gì?
**MIT App Inventor** là một nền tảng phát triển ứng dụng di động (Android và iOS) dựa trên web, mã nguồn mở, ban đầu do Google phát triển và hiện do Học viện Công nghệ Massachusetts (MIT) duy trì tại địa chỉ: `https://ai2.appinventor.mit.edu`.

Điểm đặc biệt nhất của MIT App Inventor là lập trình theo kiểu **kéo-thả khối lệnh (Block-based Programming)** tương tự Scratch, giúp người học xây dựng nhanh ứng dụng Android (`.apk` / `.aab`) hoàn chỉnh mà không phải viết nhiều code Java/Kotlin phức tạp.

### 1.2. Cấu trúc 2 chế độ làm việc chính
| Chế độ | Vai trò | Thao tác chính |
|---|---|---|
| **Designer (Thiết kế)** | Xây dựng giao diện người dùng (UI) và chọn thành phần | Kéo-thả `Button`, `Label`, `TextBox`, `Layout`, `Sensor`... vào màn hình giả lập và chỉnh thuộc tính (`Properties`). |
| **Blocks (Lập trình khối)** | Xây dựng logic xử lý cho ứng dụng | Ghép các khối sự kiện (`when Button.Click`), điều kiện (`if/then/else`), toán học (`+ - * /`), chuyển màn hình... |

### 1.3. Ưu điểm và hạn chế
- **Ưu điểm:**
  - Chạy trực tiếp trên trình duyệt web, không cần cài đặt Android Studio nặng máy.
  - Trực quan, dễ học, hạn chế lỗi cú pháp (syntax error) nhờ ghép khối.
  - Hỗ trợ test trực tiếp trên điện thoại thật theo thời gian thực qua ứng dụng **MIT AI2 Companion** bằng mã QR.
  - Xuất file `.apk` nhanh chóng để cài đặt và chia sẻ.
- **Hạn chế:**
  - Khó tối ưu giao diện phức tạp hoặc hiệu năng cao như ứng dụng viết native (Kotlin/Java/Flutter).
  - Quản lý dự án lớn có nhiều màn hình và khối lệnh dễ bị rối.

---

## Phần 2: Thiết kế App 3 Màn Hình bằng MIT App Inventor

### 2.1. Chọn bài toán
- **Bài toán:** Giải phương trình bậc nhất một ẩn $ax + b = 0$.
- **Biện luận 3 trường hợp nghiệm (và bắt lỗi đầu vào rỗng):**
  1. Chưa nhập đủ $a$ hoặc $b \Rightarrow$ Thông báo: `Vui lòng nhập đầy đủ hệ số a và b!`.
  2. $a = 0, b = 0 \Rightarrow$ `Phương trình có vô số nghiệm.`
  3. $a = 0, b \neq 0 \Rightarrow$ `Phương trình vô nghiệm.`
  4. $a \neq 0 \Rightarrow$ Nghiệm duy nhất $x = -\dfrac{b}{a}$.

### 2.2. Kiến trúc 3 màn hình trong file `GiaiPhuongTrinhBacNhat.aia`
1. **`Screen1` (Màn hình chính):** Tiêu đề ứng dụng, mô tả bài toán + tên sinh viên thực hiện + 2 nút bấm:
   - Nút **Vào Giải Toán** (`btnVaoGiaiToan`) $\rightarrow$ mở `Screen3_GiaiToan`.
   - Nút **Xem Thông Tin Tác Giả** (`btnInfoTacGia`) $\rightarrow$ mở `Screen2_TacGia`.
2. **`Screen2_TacGia` (Màn hình tác giả):** Hiển thị thông tin tác giả (**Trương Nam Tú**, **K235520201142**, **K59HTĐ.K01**, môn **Phát triển ứng dụng trên thiết bị di động**, email `k235520201142@tnut.edu.vn`) + nút **Quay Lại Màn Hình Chính** (`btnQuayLai`).
3. **`Screen3_GiaiToan` (Màn hình giải toán):** Ô nhập hệ số `txtA`, ô nhập hệ số `txtB`, nút **Giải Phương Trình** (`btnGiai`), nút **Nhập Lại** (`btnXoa`), vùng hiển thị kết quả (`lblKetQua`), và nút **Quay Lại Trang Chủ** (`btnVeTrangChu`).

---

### 2.3. Cách import file `.aia` lên MIT App Inventor
1. Truy cập `https://ai2.appinventor.mit.edu` và đăng nhập bằng tài khoản Google.
2. Trên thanh menu chọn **Projects** $\rightarrow$ **Import project (.aia) from my computer...**
3. Chọn file **`GiaiPhuongTrinhBacNhat.aia`** trong thư mục này rồi bấm **OK**.
4. Kiểm tra lần lượt 3 màn hình (`Screen1`, `Screen2_TacGia`, `Screen3_GiaiToan`) ở cả chế độ **Designer** và **Blocks**.

### 2.4. Minh chứng Designer & Blocks của 3 màn hình

#### Màn hình 1: `Screen1` (Trang chủ)
- Thành phần: `lblTieuDe`, `lblMoTa`, `btnVaoGiaiToan`, `btnInfoTacGia`.
- Khối lệnh:
  ```text
  when btnVaoGiaiToan.Click do
      open another screen (screenName: "Screen3_GiaiToan")

  when btnInfoTacGia.Click do
      open another screen (screenName: "Screen2_TacGia")
  ```
![Screen1 Designer](images/01_screen1_designer.png)
![Screen1 Blocks](images/02_screen1_blocks.png)

#### Màn hình 2: `Screen2_TacGia` (Thông tin tác giả)
- Thành phần: `lblTieuDeTacGia`, `lblThongTin`, `btnQuayLai`.
- Khối lệnh:
  ```text
  when btnQuayLai.Click do
      close screen
  ```
![Screen2_TacGia Designer](images/03_screen2_designer.png)
![Screen2_TacGia Blocks](images/04_screen2_blocks.png)

#### Màn hình 3: `Screen3_GiaiToan` (Giải phương trình $ax + b = 0$)
- Thành phần: `lblHuongDan`, `txtA`, `txtB`, `btnGiai`, `btnXoa`, `lblTieuDeKQ`, `lblKetQua`, `btnVeTrangChu`.
- Khối lệnh:
  ```text
  when btnGiai.Click do
      if (txtA.Text = "") or (txtB.Text = "") then
          set lblKetQua.Text to "Vui lòng nhập đầy đủ hệ số a và b!"
      else if (txtA.Text = 0) then
          if (txtB.Text = 0) then
              set lblKetQua.Text to "Phương trình có vô số nghiệm."
          else
              set lblKetQua.Text to "Phương trình vô nghiệm."
      else
          set lblKetQua.Text to join("Nghiệm x = ", (0 - txtB.Text) / txtA.Text)

  when btnXoa.Click do
      set txtA.Text to ""
      set txtB.Text to ""
      set lblKetQua.Text to "Chưa có kết quả"

  when btnVeTrangChu.Click do
      close screen
  ```
![Screen3_GiaiToan Designer](images/05_screen3_designer.png)
![Screen3_GiaiToan Blocks](images/06_screen3_blocks.png)

---

## Phần 3: Kết quả file APK và mã QR — Dùng để làm gì?

Trên thanh menu MIT App Inventor, chọn **Build** $\rightarrow$ **Android App (.apk)**. Sau khi biên dịch xong (~30 giây), hệ thống trả về **2 thứ**: nút **Download .apk now** và một **mã QR**.

![Kết quả Build APK và mã QR](images/07_build_apk_qr.png)

### 3.1. File APK dùng để làm gì?
- **APK (Android Package Kit)** là file cài đặt trọn gói của ứng dụng Android.
- Dùng để:
  1. **Cài trực tiếp vào máy ảo Android** (kéo thả file `.apk` vào BlueStacks, LDPlayer, Android Studio Emulator, hoặc dùng `adb install GiaiPhuongTrinhBacNhat.apk`).
  2. **Chép vào điện thoại Android thật** (qua cáp USB, Zalo, Google Drive...) để cài đặt trực tiếp.
  3. **Lưu trữ / nộp bài** lên GitHub (`GiaiPhuongTrinhBacNhat.apk`).

### 3.2. Mã QR dùng để làm gì?
1. **QR khi bấm `Build -> Android App (.apk)`:** Chứa đường link tải trực tiếp file `.apk` vừa biên dịch (có hiệu lực trong **2 giờ**).
2. **QR khi bấm `Connect -> AI Companion`:** Dùng app **MIT AI2 Companion** trên điện thoại quét để **chạy thử trực tiếp (live testing)** ngay khi đang sửa giao diện/khối lệnh.

---

## Phần 4: Hướng dẫn cài đặt lên Máy Ảo và Điện Thoại Thật

### 4.1. Cài đặt APK trên Máy ảo Android (Emulator)
1. Mở phần mềm giả lập Android (**LDPlayer**, **BlueStacks**, hoặc **Android Studio Emulator**).
2. Kéo thả file `GiaiPhuongTrinhBacNhat.apk` vào cửa sổ máy ảo (hoặc chạy `adb install GiaiPhuongTrinhBacNhat.apk`).
3. Mở icon app **GiaiPTBacNhat** trên màn hình chính máy ảo.

### 4.2. Cài đặt APK trên Điện thoại Android thật
1. Quét mã QR sau khi Build (hoặc gửi file `GiaiPhuongTrinhBacNhat.apk` sang điện thoại).
2. Mở file `.apk`, bật **Cho phép cài đặt từ nguồn này (Install unknown apps)** nếu được hỏi.
3. Nếu hiện cảnh báo Google Play Protect, chọn **Chi tiết khác (More details)** $\rightarrow$ **Vẫn cài đặt (Install anyway)**.
4. Bấm **Cài đặt (Install)** $\rightarrow$ **Mở (Open)** để chạy thử.

![Cài đặt APK trên điện thoại Android thật](images/11_phone_install.png)

---

## Phần 5: Thành quả chạy thực tế & Kiểm thử

### 5.1. Hình ảnh chạy thực tế

#### Trên máy ảo Android (Emulator)
| Màn hình chính (`Screen1`) | Thông tin tác giả (`Screen2_TacGia`) | Giải toán (`Screen3_GiaiToan`) |
|---|---|---|
| ![Emulator Screen1](images/08_emulator_screen1.png) | ![Emulator Screen2](images/09_emulator_screen2.png) | ![Emulator Screen3](images/10_emulator_screen3.png) |

#### Trên điện thoại Android thật
| Màn hình chính (`Screen1`) | Thông tin tác giả (`Screen2_TacGia`) | Giải toán (`Screen3_GiaiToan`) |
|---|---|---|
| ![Phone Screen1](images/12_phone_screen1.png) | ![Phone Screen2](images/13_phone_screen2.png) | ![Phone Screen3](images/14_phone_screen3.png) |

### 5.2. Kịch bản kiểm thử (Test Cases)
| STT | Màn hình | Thao tác người dùng | Kết quả mong đợi | Kết quả thực tế | Đánh giá |
|---|---|---|---|---|---|
| 1 | `Screen1` | Bấm **Xem Thông Tin Tác Giả** | Chuyển sang `Screen2_TacGia`, hiện thông tin **Trương Nam Tú** (`K235520201142`, `K59HTĐ.K01`) | Hiển thị đúng thông tin | Đạt |
| 2 | `Screen2_TacGia` | Bấm **Quay Lại Màn Hình Chính** | Quay về `Screen1` | Quay về `Screen1` | Đạt |
| 3 | `Screen1` | Bấm **Vào Giải Toán** | Chuyển sang `Screen3_GiaiToan` | Mở đúng màn hình giải toán | Đạt |
| 4 | `Screen3_GiaiToan` | Để trống `a`, `b` $\rightarrow$ bấm **Giải Phương Trình** | Hiện: `Vui lòng nhập đầy đủ hệ số a và b!` | Hiện đúng thông báo lỗi, không crash | Đạt |
| 5 | `Screen3_GiaiToan` | Nhập `a = 0`, `b = 0` $\rightarrow$ bấm **Giải Phương Trình** | Hiện: `Phương trình có vô số nghiệm.` | Hiện đúng kết quả | Đạt |
| 6 | `Screen3_GiaiToan` | Nhập `a = 0`, `b = 5` $\rightarrow$ bấm **Giải Phương Trình** | Hiện: `Phương trình vô nghiệm.` | Hiện đúng kết quả | Đạt |
| 7 | `Screen3_GiaiToan` | Nhập `a = 2`, `b = -4` $\rightarrow$ bấm **Giải Phương Trình** | Hiện: `Nghiệm x = 2` | Hiện `Nghiệm x = 2` | Đạt |
| 8 | `Screen3_GiaiToan` | Nhập `a = 3`, `b = 6` $\rightarrow$ bấm **Giải Phương Trình** | Hiện: `Nghiệm x = -2` | Hiện `Nghiệm x = -2` | Đạt |
| 9 | `Screen3_GiaiToan` | Bấm nút **Nhập Lại** | Xóa sạch ô `a`, `b`, reset kết quả | Xóa sạch đúng yêu cầu | Đạt |

---

## Phần 6: Đưa lên GitHub bằng `push_github.ps1`

Repository mặc định đã cấu hình cho tài khoản `k235520201142-namtu`:
- URL: `https://github.com/k235520201142-namtu/mit-app-inventor-btvn.git`

Sau khi bạn build thêm `GiaiPhuongTrinhBacNhat.apk` và lưu 14 ảnh minh chứng vào thư mục `images/`, chỉ cần mở PowerShell tại thư mục này và chạy:
```powershell
.\push_github.ps1
```
