# Phân tích và thiết kế: đơn thuốc An Khang

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
| --- | --- | --- | --- |
| 1. Tạo đơn | `phone_text` (`str`), `items_text` (`str`) | `Đã tạo đơn DTxxxx.` | Sai SĐT: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. Bẫy 1 (thuốc lặp khác hoa/thường): `Lỗi: Thuốc lặp trong đơn: <MÃ>`. Bẫy 2 (thiếu `x`, số lượng `0`/`11`, mã quá ngắn/dài, ký tự lạ, phần rỗng giữa hai dấu phẩy): `Lỗi: Dòng thuốc sai dạng: <phần sai>`. Bẫy 3: đơn lỗi không tăng bộ đếm `next`. |
| 2.1. Tra cứu — Danh sách đơn | `phone_text` (`str`), chọn phụ `1` | `Các đơn: DTxxxx, ...` (theo thứ tự tạo) | Sai SĐT: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. Khách chưa có đơn hoặc đã hủy hết (Bẫy 4): `Lỗi: Khách <số> chưa có đơn`. Bẫy 5: tra bằng dict `by_phone`, không duyệt toàn bộ đơn. |
| 2.2. Tra cứu — Thuốc mua nhiều nhất | `phone_text` (`str`), chọn phụ `2` | `Mua nhiều nhất: <MÃ> (<tổng>)` (bằng nhau lấy thuốc xuất hiện trước) | Sai SĐT: `Lỗi: Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0`. Khách chưa có đơn hoặc đã hủy hết (Bẫy 4): `Lỗi: Khách <số> chưa có đơn`. |
| 2 (menu phụ sai) | `phone_text` (`str`), chọn phụ khác `1`/`2` | — | `Lựa chọn không hợp lệ.` |
| 3. Hủy đơn | `order_text` (`str`, không phân biệt hoa/thường, bỏ khoảng trắng đầu/cuối) | `Đã hủy đơn của khách <số>.` | Bẫy 4 (đơn không tồn tại hoặc đã hủy lại): `Lỗi: Không có đơn <MÃ>`. |
| 4. Thoát | Chọn `4` | `Đang lưu <số đơn> đơn. Tạm biệt!` và kết thúc vòng lặp | — |
| Menu chính sai | Giá trị khác `1`–`4` | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.` |

## 2. Luồng chương trình

### Hàm nghiệp vụ (`don_thuoc.py`)
- **`_normalize_phone(phone_text)`**:
  1. Bỏ mọi khoảng trắng: `phone = "".join(phone_text.split())`.
  2. Nếu không đủ 10 chữ số ASCII hoặc không bắt đầu bằng `0`, ném `ValueError("Số điện thoại phải gồm 10 chữ số, bắt đầu bằng 0")`.
  3. Trả về `phone`.
- **`parse_items(text)`**:
  1. Khởi tạo `items = []` và `seen_codes = set()`.
  2. Tách `text` theo dấu `,`; với từng phần đã `.strip()`:
     - Kiểm tra mẫu `([A-Za-z0-9]{2,8})\s+[xX](\d+)` bằng `fullmatch` và `1 <= quantity <= 10`. Sai thì ném `ValueError("Dòng thuốc sai dạng: <phần sai>")`.
     - Đổi mã sang chữ hoa `code`; nếu `code in seen_codes`, ném `ValueError("Thuốc lặp trong đơn: <MÃ>")`.
     - Thêm `code` vào `seen_codes` và thêm `(code, quantity)` vào `items`.
  3. Trả về `items`.
- **`add_order(book, phone_text, items_text)`**:
  1. Gọi `_normalize_phone` và `parse_items` trước.
  2. Khi cả hai hợp lệ mới tạo `order_id = f"DT{book['next']:04d}"` và tăng `book["next"]`.
  3. Lưu `book["orders"][order_id] = {"phone": phone, "items": items}`.
  4. Dùng `book["by_phone"].setdefault(phone, []).append(order_id)`.
  5. Trả về `order_id`.
- **`orders_of(book, phone_text)`**:
  1. Chuẩn hóa SĐT bằng `_normalize_phone`.
  2. Tra trực tiếp `book["by_phone"].get(phone)`; nếu không có hoặc rỗng, ném `ValueError("Khách <số> chưa có đơn")`.
  3. Trả về bản sao `list(order_ids)`.
- **`top_medicine(book, phone_text)`**:
  1. Lấy danh sách mã đơn bằng `orders_of(book, phone_text)`.
  2. Cộng dồn số lượng từng mã thuốc vào dict `totals` theo thứ tự xuất hiện qua các đơn của khách.
  3. Trả về cặp `(mã, tổng)` lớn nhất bằng `max(totals.items(), key=...)` (khi bằng nhau `max` giữ phần tử gặp trước).
- **`cancel_order(book, order_text)`**:
  1. Chuẩn hóa `order_id = order_text.strip().upper()`.
  2. Nếu `order_id` không có trong `book["orders"]`, ném `ValueError("Không có đơn <MÃ>")`.
  3. Xóa đơn khỏi `book["orders"]`, xóa `order_id` khỏi `book["by_phone"][phone]`.
  4. Nếu danh sách đơn của khách rỗng thì xóa khóa `phone` khỏi `book["by_phone"]`.
  5. Trả về `phone`.

### Vòng lặp menu (`main.py`)
1. Khởi tạo `book = make_book()`.
2. Lặp vô hạn:
   - In menu chính bằng `show_menu()`.
   - Đọc `choice = input("Chọn chức năng (1-4): ").strip()`.
   - Trong khối `try`:
     - `1`: nhập SĐT, thuốc -> gọi `add_order` -> in `Đã tạo đơn <MÃ>.`.
     - `2`: nhập SĐT, in menu phụ, đọc `sub_choice` -> gọi `orders_of` (`1`) hoặc `top_medicine` (`2`), khác thì báo `Lựa chọn không hợp lệ.`.
     - `3`: nhập mã đơn -> gọi `cancel_order` -> in `Đã hủy đơn của khách <SĐT>.`.
     - `4`: in `Đang lưu <len(orders)> đơn. Tạm biệt!` và thoát vòng lặp.
     - Khác: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 4.`.
   - Bắt `ValueError as error`: in `Lỗi: <error>` và quay lại menu.

## 3. Hai dict sau từng thao tác

| Thao tác | `next` | `orders` | `by_phone` |
| --- | --- | --- | --- |
| Ban đầu (`make_book()`) | `4` | `{"DT0001": {"phone": "0912345678", "items": [("PARA", 2), ("VITC", 1)]}, "DT0002": {"phone": "0987654321", "items": [("AMOX", 1)]}, "DT0003": {"phone": "0912345678", "items": [("VITC", 3)]}}` | `{"0912345678": ["DT0001", "DT0003"], "0987654321": ["DT0002"]}` |
| Lượt 1: Chọn `2`, SĐT `0912345678`, phụ `1` (chỉ đọc) | `4` | Không đổi | Không đổi |
| Lượt 2: Chọn `2`, SĐT `0912345678`, phụ `2` (chỉ đọc) | `4` | Không đổi | Không đổi |
| Lượt 3: Chọn `1`, SĐT `0987654321`, `PARA x1, VITC x2, para x3` (lỗi lặp thuốc) | `4` | Không đổi | Không đổi |
| Lượt 4: Chọn `1`, SĐT `0987654321`, `AMOX 2` (lỗi sai dạng) | `4` | Không đổi | Không đổi |
| *(Minh họa thêm)* Chọn `1`, SĐT `0987 654 321`, `AMOX x2` | `5` | Thêm `"DT0004": {"phone": "0987654321", "items": [("AMOX", 2)]}` | `{"0912345678": ["DT0001", "DT0003"], "0987654321": ["DT0002", "DT0004"]}` |
| *(Minh họa thêm)* Chọn `3`, mã `dt0001` | `5` | Xóa `"DT0001"` (còn `DT0002`, `DT0003`, `DT0004`) | `{"0912345678": ["DT0003"], "0987654321": ["DT0002", "DT0004"]}` |

## 4. Thời điểm tạo mã đơn; Big-O tra theo khách

- **Vì sao tạo mã đơn sau khi kiểm tra xong dữ liệu:**
  - Nếu cấp mã và tăng `book["next"]` trước khi kiểm tra, mỗi đơn lỗi (sai SĐT, dòng thuốc sai dạng, thuốc lặp) sẽ làm nhảy mã đơn (ví dụ từ `DT0003` nhảy lên `DT0005`), phá vỡ tính liên tục của mã đơn `DTxxxx`.
  - Việc kiểm tra hết dữ liệu trước rồi mới cấp mã và ghi vào `orders`, `by_phone` đảm bảo tính toàn vẹn dữ liệu: đơn lỗi không để lại trạng thái ghi dở dang trong sổ.

- **Big-O của tra đơn theo khách so với duyệt list toàn bộ đơn:**
  - Với `dict` `by_phone` (ánh xạ `phone -> list mã đơn`): tra khóa là **O(1)** trung bình (và **O(k)** nếu sao chép danh sách *k* đơn riêng của khách đó), không phụ thuộc tổng số đơn *n* của cả chuỗi nhà thuốc.
  - Với `list` toàn bộ đơn: mỗi lần tra phải duyệt qua cả *n* đơn để lọc theo SĐT, tốn **O(n)**.
  - Với quy mô *n* = 30.000 đơn và *m* = 3.000 lần tra (Bẫy 5): dùng `dict` tốn **O(m)** (trung bình ~3.000 phép tra khóa + sao chép đúng 30.000 mã đơn của 3.000 khách), trong khi duyệt `list` tốn **O(m · n)** (~90.000.000 lần so sánh).
