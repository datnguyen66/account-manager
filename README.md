# Quản lý số dư · Mr Hoàng

Trang web theo dõi **số dư tài khoản giao dịch theo ngày**, so sánh kết quả thực tế với hai kịch bản mục tiêu (KB1 và KB2). Số liệu được đọc trực tiếp từ **Google Sheets**: chỉ cần cập nhật sheet, rồi tải lại trang là thấy số mới. Không phải sửa code.

🔗 **Xem trực tuyến:** https://datnguyen66.github.io/account-manager/

---

## Các trang

Website gồm 5 trang dạng trình chiếu và chuyển trang bằng hiệu ứng mượt.

| # | Trang | Nội dung |
|---|-------|----------|
| 1 | **Số dư tài khoản** | Tổng quan: vốn gốc, số dư hiện tại, lãi/lỗ thuần, ROI, TB %/ngày, lãi kép tích lũy |
| 2 | **Lãi/Lỗ thuần & % tăng trưởng theo tuần** | Đồng hồ tăng trưởng của từng tuần so với mục tiêu KB1, số dư cuối tuần, chênh lệch và lãi/lỗ từng ngày |
| 3 | **Bảng theo dõi kết quả thực tế theo ngày (có nạp / rút vốn)** | Nhật ký từng ngày, nhóm theo tuần, có lọc theo tuần, ẩn ngày trống và đánh dấu ngày mới nhất. Có thể chuyển sang chế độ **Bảng gốc** giống hệt Google Sheet (trên máy tính) |
| 4 | **Số dư cuối ngày thực tế** | Biểu đồ số dư cuối ngày và vốn đầu ngày. Có 6 kiểu biểu đồ: đường, cột, vùng, bậc thang, radar, cột + đường |
| 5 | **Lộ trình mục tiêu theo tuần** | Biểu đồ mục tiêu KB1, KB2 so với số dư thực tế cuối mỗi tuần |

### Điều khiển

| Thao tác | Máy tính | Điện thoại |
|----------|----------|------------|
| Chuyển trang | Lăn chuột, phím `↑` `↓`, `PageUp` `PageDown`, `Space` | Vuốt lên / xuống |
| Đổi tuần (trang 2) | Phím `←` `→` hoặc nút ‹ › | Nút ‹ › hoặc ô chọn tuần |
| Đi thẳng tới một trang | Bấm chấm tròn bên phải | Chạm chấm tròn bên phải |
| Đổi giao diện sáng / tối | Nút ◐ góc trên phải | Nút ◐ góc trên phải |

> Ở trang 3, khi đang cuộn danh sách, trang **không tự nhảy** sang trang khác. Muốn chuyển trang, hãy để danh sách dừng ở đầu hoặc cuối, rồi vuốt hoặc lăn thêm **một lần nữa**.

### Giao diện điện thoại

Trang được tối ưu cho iPhone (thử ở kích thước iPhone 14) và Android:
- Bảng theo ngày chuyển thành các **thẻ**. Số dư cuối ngày được hiển thị to, các ô chi tiết đều có nhãn.
- Phần tóm tắt thành các thẻ **vuốt ngang**. Thanh lọc tuần dính ở đầu màn hình.
- Hỗ trợ vùng "tai thỏ" và thanh Home của iPhone (`safe-area-inset`).

---

## Nguồn dữ liệu: Google Sheets

Cấu hình nằm ở đầu thẻ `<script>` trong `index.html`:

```js
const SHEET_ID = '1Nrre8lCKbUwBOduv5HEvj-4H-zkS12RD'; // ID của file Google Sheets
const GID      = '1488626001';                        // ID của tab (sheet) cần đọc
const PUB_CSV  = '';                                  // (khuyên dùng) link CSV "Publish to web"
```

- **SHEET_ID** là đoạn mã trong link sheet: `docs.google.com/spreadsheets/d/`**`SHEET_ID`**`/edit`
- **GID** là số sau `#gid=` trên thanh địa chỉ khi đang mở đúng tab.
- **PUB_CSV**: vào *Tệp → Chia sẻ → Công bố lên web*, chọn đúng tab và định dạng **CSV**, rồi dán link vào đây. Cách này ổn định nhất.

Để trang đọc được sheet, cần làm **một trong hai cách**:
1. Chia sẻ sheet ở chế độ **"Bất kỳ ai có đường liên kết đều có thể xem"**, hoặc
2. **Công bố lên web** dưới dạng CSV và điền link vào `PUB_CSV`.

Mỗi lần mở trang, website thử lần lượt các nguồn (Publish CSV → Export CSV → gviz) và dùng nguồn trả về nhiều ngày dữ liệu nhất. Dòng trạng thái ở cuối màn hình cho biết kết quả:
- 🟢 `Đã cập nhật hh:mm dd/mm/yyyy · N ngày · nguồn …`: đọc sheet thành công.
- 🔴 `Không đọc được sheet … – dùng dữ liệu dự phòng`: không truy cập được sheet. Khi đó trang hiển thị dữ liệu mẫu có sẵn trong hàm `fallback()`.

### Cấu trúc sheet cần giữ

Website nhận dạng dữ liệu theo vị trí và từ khóa, nên khi chỉnh sheet hãy giữ bố cục sau:

| Vị trí | Nội dung |
|--------|----------|
| Dòng 1, cột A | Tiêu đề bảng |
| Dòng 2, cột A | Dòng mô tả / hướng dẫn |
| Dòng có chữ **"THÔNG SỐ ĐẦU VÀO"** ở cột A | 4 dòng ngay bên dưới là thông số: nhãn ở cột A, giá trị ở cột C (Vốn gốc ban đầu, Mục tiêu Kịch bản 1 (%/tuần), Mục tiêu Kịch bản 2 (%/tuần), Số ngày giao dịch / tuần) |
| Dòng tiêu đề cột | Cột A = **"Ngày"**, cột B chứa chữ **"Tuần"** |
| Các dòng ngày | Cột A là ngày dạng `dd/mm/yyyy` |
| Dòng có chữ **"TỔNG CỘNG"** ở cột A | Dòng tổng. Tối đa 5 dòng chỉ số bên dưới (ROI Thuần, TB % / Ngày, Mức cố định / Ngày, Lãi kép tích lũy…) |

Các cột của dòng ngày (A → K):

| Cột | Ý nghĩa |
|-----|---------|
| A | Ngày |
| B | Tuần (vd. `Tuần 1`) |
| C | Vốn đầu ngày |
| D | Nạp / Rút (+/-) trong ngày |
| E | Tổng vốn tính lãi trong ngày |
| F | **Số dư cuối ngày thực tế (6H sáng)**: ô bạn nhập hằng ngày |
| G | Lãi/Lỗ giao dịch thuần thực tế |
| H | % Tăng trưởng thuần thực tế |
| I | $$$ theo ngày |
| J | Mục tiêu KB1 (ghi ở dòng đầu tuần hoặc một dòng bất kỳ trong tuần) |
| K | Chênh lệch vs Mục tiêu KB1 |

Ngày nào cột **F** còn trống được coi là *"Chờ cập nhật"*. Ngày cuối cùng có số ở cột F được đánh dấu **MỚI NHẤT**.

Số có thể viết theo kiểu Việt Nam (`5.385,00`) hoặc kiểu Mỹ (`5,385.00`). Website tự nhận dạng cả hai.

---

## Cập nhật số liệu hằng ngày

1. Mở Google Sheet và nhập **Số dư cuối ngày** (cột F), cùng **Nạp/Rút** (cột D) nếu có.
2. Mở hoặc tải lại website. Số liệu mới hiện ngay, không cần sửa code hay push lại.

---

## Sửa code & đưa lên mạng

### Sửa trong GitHub Codespaces

1. Mở repo trên GitHub, chọn **Code → Codespaces** và mở codespace.
2. Sửa `index.html`, rồi bấm `Ctrl + S` để lưu.
3. Mở Terminal và chạy:

```bash
git add .
git commit -m "Mô tả thay đổi"
git push
```

### Bật GitHub Pages (chỉ làm một lần)

1. Vào repo và chọn **Settings → Pages**.
2. Ở **Source**, chọn **Deploy from a branch**.
3. Chọn nhánh **main**, thư mục **/(root)**, rồi bấm **Save**.
4. Sau 1–2 phút, trang có tại `https://datnguyen66.github.io/account-manager/`.

Từ đó, mỗi lần `git push`, trang tự cập nhật sau khoảng 1 phút.

> Nếu điện thoại vẫn hiện bản cũ, hãy kéo xuống để tải lại hoặc đóng hẳn tab trình duyệt rồi mở lại, vì Safari hay giữ bản cũ trong bộ nhớ.

### Xem thử trên máy

Chỉ cần mở `index.html` bằng trình duyệt. Nếu trình duyệt chặn đọc sheet khi mở file trực tiếp, hãy chạy một server nhỏ:

```bash
python3 -m http.server 8000
# rồi mở http://localhost:8000
```

---

## Công nghệ

- **HTML + CSS + JavaScript thuần**, gói trong một file `index.html`, không cần build.
- [GSAP 3](https://gsap.com/) cho hiệu ứng chuyển trang, đồng hồ và các phần tử xuất hiện.
- [Chart.js 4](https://www.chartjs.org/) cho biểu đồ ở trang 4 và 5.
- Google Sheets (CSV) làm nguồn dữ liệu.
- Giao diện sáng / tối tự theo cài đặt máy, có thể đổi bằng nút ◐.

## Cấu trúc thư mục

```
account-manager/
├── index.html   # Toàn bộ website: giao diện, kiểu dáng, đọc dữ liệu, biểu đồ
└── README.md    # Tài liệu này
```

### Các phần chính trong `index.html`

| Phần (tìm theo chú thích) | Chức năng |
|---------------------------|-----------|
| `CẤU HÌNH` | `SHEET_ID`, `GID`, `PUB_CSV` |
| `DỮ LIỆU DỰ PHÒNG` | Dữ liệu mẫu khi không đọc được sheet |
| `ĐỌC GOOGLE SHEETS` | Tải CSV, đọc số và ngày, nhận dạng cấu trúc sheet |
| `ĐỒNG HỒ` | Đồng hồ tăng trưởng theo tuần (trang 2) |
| `NHẬT KÝ DẠNG THẺ` | Bảng theo ngày dạng thẻ (trang 3) |
| `BẢNG: HEADER / THÂN BẢNG / FOOTER` | Chế độ "Bảng gốc" (trang 3) |
| `BIỂU ĐỒ` | Biểu đồ trang 4 và 5 |
| `SLIDESHOW + GSAP` | Chuyển trang, cuộn, vuốt, phím tắt, chống trôi trang |

---

## Xử lý sự cố

| Hiện tượng | Cách xử lý |
|------------|------------|
| Dòng trạng thái báo đỏ *"Không đọc được sheet"* | Kiểm tra quyền chia sẻ sheet (bất kỳ ai có link đều xem được), kiểm tra `SHEET_ID` / `GID`, hoặc dùng `PUB_CSV` |
| Số liệu không đổi sau khi sửa sheet | Tải lại trang. Nếu dùng "Công bố lên web", Google có thể mất vài phút để cập nhật |
| Thiếu ngày hoặc sai cột | Kiểm tra cột A là ngày `dd/mm/yyyy` và thứ tự cột A → K đúng như bảng ở trên |
| Đổi tên tiêu đề "THÔNG SỐ ĐẦU VÀO" / "TỔNG CỘNG" làm mất dữ liệu | Giữ nguyên các từ khóa này trong cột A |
| Push xong nhưng web chưa đổi | Đợi 1–2 phút, xem tab **Actions** của repo, rồi tải lại trang |
