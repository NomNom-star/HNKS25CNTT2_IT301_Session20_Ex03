# Phân tích và thiết kế: lọc sản phẩm theo giá Nguyễn Kim

## 1. Input / Output

Dữ liệu danh mục (`catalog`) là `list` các bộ `(giá, mã, tên)` với `giá: int` trong `[0, 200.000.000]`, `mã: str` có dạng `NK` kèm 4 chữ số, `tên: str` dài `1..40` ký tự; luôn được sắp tăng dần theo `(giá, mã)`. Tập `codes: set[str]` lưu các mã hiện có để kiểm tra trùng nhanh. Giá nhập từ người dùng là chuỗi (`str`), cho phép khoảng trắng đầu/cuối và dấu chấm ngăn cách hàng nghìn (ví dụ `" 3.990.000 "`), được `check_price` chuẩn hóa thành `int`.

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem danh mục** | Lựa chọn `"1"` (`str`) | Từng dòng `i. <mã> \| <tên> \| <giá>` (đánh số từ 1) và cuối danh sách là `Có <n> sản phẩm` | Danh mục rỗng: `Có 0 sản phẩm`. Danh mục lớn (Bẫy 5): duyệt in O(n), không làm chậm truy vấn lọc/gợi ý |
| **2.1 Lọc trong khoảng `[từ, đến]`** | Lựa chọn `"2"`, cách lọc `"1"`, `Giá từ` (`str` → `int`), `Giá đến` (`str` → `int`) | Các sản phẩm có `low <= giá <= high` (list mới, giữ thứ tự danh mục), kết thúc bằng `Có <k> sản phẩm` | **Bẫy 1 (đúng bằng hai đầu):** `3.990.000` đến `8.990.000` trả đủ 5 sản phẩm (gồm cả `NK1002`, `NK1005`, `NK1004`, `NK1008`). **Bẫy 2 (khoảng ngược):** `low > high` → `Lỗi: Khoảng giá không hợp lệ: <từ> - <đến>` (vd `9.000.000đ - 3.000.000đ`). **Bẫy 2 (khoảng rỗng):** không có sản phẩm hoặc danh mục rỗng → `Có 0 sản phẩm`. Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`. **Bẫy 5:** `bisect_left` + lát cắt, không vòng lặp |
| **2.2 Lọc dưới mức giá (`< price`)** | Lựa chọn `"2"`, cách lọc `"2"`, `Mức giá` (`str` → `int`) | Các sản phẩm có `giá < price` (không lấy sản phẩm đúng bằng `price`), kết thúc bằng `Có <k> sản phẩm` | `price = 0`, nhỏ hơn mọi giá, hoặc danh mục rỗng → `Có 0 sản phẩm`. Giá đúng bằng `3.990.000` chỉ trả `NK1007` (`Có 1 sản phẩm`). Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| **2.3 Lọc từ mức giá trở lên (`>= price`)** | Lựa chọn `"2"`, cách lọc `"3"`, `Mức giá` (`str` → `int`) | Các sản phẩm có `giá >= price` (lấy cả sản phẩm đúng bằng `price`), kết thúc bằng `Có <k> sản phẩm` | `price` lớn hơn mọi giá hoặc danh mục rỗng → `Có 0 sản phẩm`. Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000` |
| **2.4 Quay lại / nhập sai menu lọc** | Lựa chọn `"2"`, cách lọc `"4"` hoặc chuỗi khác (`str`) | `"4"`: quay về menu chính, không in dữ liệu lọc | Khác `"1"`..`"4"`: `Lỗi: Lựa chọn lọc phải từ 1 đến 4`, sau đó quay về menu chính |
| **3. Gợi ý theo ngân sách** | Lựa chọn `"3"`, `Ngân sách` (`str` → `int`) | 2 dòng:<br>`Vừa túi tiền nhất: <mã> \| <tên> \| <giá>` (đắt nhất có `giá <= budget`)<br>`Rẻ nhất vượt ngân sách: <mã> \| <tên> \| <giá>` (rẻ nhất có `giá > budget`) | **Bẫy 3 (ngân sách hai đầu):**<br>- Nhỏ hơn mọi giá → `Vừa túi tiền nhất: không có`; dòng sau là `catalog[0]`<br>- Lớn hơn hoặc bằng mọi giá → dòng đầu là `catalog[-1]`; `Rẻ nhất vượt ngân sách: không có`<br>- Danh mục rỗng → cả hai dòng đều `không có`<br>Ngân sách đúng bằng giá (vd `8.990.000`): vẫn tính `NK1008` vừa túi tiền nhất và `NK1003` rẻ nhất vượt ngân sách. Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`. **Bẫy 5:** chỉ 1 lần `bisect_left`, không vòng lặp |
| **4. Thêm sản phẩm** | Lựa chọn `"4"`, `Giá sản phẩm` (`str`), `Mã sản phẩm` (`str`), `Tên sản phẩm` (`str`) | Chèn bộ `(giá, MÃ, tên_đã_trim)` đúng vị trí theo `(giá, mã)`, cập nhật `codes`, in `Đã thêm <mã> ở vị trí <i>` (`i` tính từ 1) | **Bẫy 4 (cùng giá):** `NK1009` giá `3.990.000` chèn sau `NK1002`, `NK1005` (index `3` → in `vị trí 4`). Chuẩn hóa mã in hoa và strip tên (`"nk1009"` → `"NK1009"`, `" Quạt điều hòa "` → `"Quạt điều hòa"`).<br>Dữ liệu sai thì **không thêm** vào `catalog`/`codes` và báo:<br>- Giá sai: `Lỗi: Giá phải là số nguyên từ 0 đến 200000000`<br>- Mã sai định dạng: `Lỗi: Mã sản phẩm phải có dạng NK và 4 chữ số`<br>- Mã trùng: `Lỗi: Mã sản phẩm đã có: <MÃ>`<br>- Tên ngoài `1..40` ký tự: `Lỗi: Tên sản phẩm phải có từ 1 đến 40 ký tự` |
| **5. Thoát** | Lựa chọn `"5"` (`str`) | `Danh mục có <n> sản phẩm. Tạm biệt!` rồi kết thúc vòng lặp | `<n>` phản ánh đúng số lượng hiện tại sau các lần thêm hợp lệ (không tính lần lỗi) |
| **Menu chính không hợp lệ** | Chuỗi khác `"1"`..`"5"` (`str`) | *(không có)* | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` rồi in lại menu chính |

## 2. Luồng chương trình và menu phụ

```text
main():
    catalog <- make_catalog()                         // đã xếp theo (giá, mã)
    codes   <- {code for _, code, _ in catalog}       // tập mã hiện có

    lặp vô hạn:
        show_menu()
        choice <- input("Chọn chức năng (1-5): ").strip()

        nếu choice == "1":
            show_rows(catalog)
        ngược lại nếu choice == "2":
            filter_menu(catalog)
        ngược lại nếu choice == "3":
            thử:
                budget <- check_price(input("Ngân sách: "))
                best_fit, next_up <- suggest(catalog, budget)
                in "Vừa túi tiền nhất: " + format_product(best_fit)
                in "Rẻ nhất vượt ngân sách: " + format_product(next_up)
            bắt ValueError as error:
                in "Lỗi: " + error
        ngược lại nếu choice == "4":
            thử:
                price_text <- input("Giá sản phẩm: ")
                code       <- input("Mã sản phẩm (NKxxxx): ")
                name       <- input("Tên sản phẩm: ")
                product, insert_pos <- add_product(catalog, codes, price_text, code, name)
                in "Đã thêm " + product[1] + " ở vị trí " + (insert_pos + 1)
            bắt ValueError as error:
                in "Lỗi: " + error
        ngược lại nếu choice == "5":
            in "Danh mục có " + len(catalog) + " sản phẩm. Tạm biệt!"
            dừng vòng lặp
        ngược lại:
            in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."

filter_menu(catalog):
    in menu phụ (1. Trong khoảng giá, 2. Dưới mức giá, 3. Từ mức giá trở lên, 4. Quay lại)
    filter_choice <- input("Chọn cách lọc (1-4): ").strip()

    thử:
        nếu filter_choice == "1":
            low  <- check_price(input("Giá từ: "))
            high <- check_price(input("Giá đến: "))
            show_rows(in_range(catalog, low, high))
        ngược lại nếu filter_choice == "2":
            max_price <- check_price(input("Mức giá: "))
            show_rows(below(catalog, max_price))
        ngược lại nếu filter_choice == "3":
            min_price <- check_price(input("Mức giá: "))
            show_rows(at_least(catalog, min_price))
        ngược lại nếu filter_choice == "4":
            trả về
        ngược lại:
            in "Lỗi: Lựa chọn lọc phải từ 1 đến 4"
    bắt ValueError as error:
        in "Lỗi: " + error
```

Nguyên tắc thiết kế:
- Toàn bộ hàm nghiệp vụ nằm trong `loc_gia.py`, không gọi `input()` hay `print()`, báo lỗi bằng `ValueError`.
- Mọi thao tác trong `main.py` đều bọc `try ... except ValueError` nên chương trình không bao giờ dừng đột ngột vì dữ liệu sai.
- Mỗi lần vào menu phụ lọc giá thực hiện một lựa chọn (hoặc báo lỗi/quay lại) rồi trở về menu chính, khớp kịch bản giao diện của đề.

## 3. Mốc tìm cho bisect; bảng vị trí trên dữ liệu mẫu

### 3.1. Mốc tìm của từng truy vấn

| Hàm | Lệnh `bisect_left` | Kết quả trả về |
|---|---|---|
| `in_range(catalog, low, high)` | `start = bisect_left(catalog, (low,))`<br>`end = bisect_left(catalog, (high + 1,))` | `catalog[start:end]` (kiểm tra `low > high` trước khi tìm) |
| `below(catalog, price)` | `end = bisect_left(catalog, (price,))` | `catalog[:end]` |
| `at_least(catalog, price)` | `start = bisect_left(catalog, (price,))` | `catalog[start:]` |
| `suggest(catalog, budget)` | `pos = bisect_left(catalog, (budget + 1,))` | `(catalog[pos - 1] if pos > 0 else None, catalog[pos] if pos < len(catalog) else None)` |
| `add_product(...)` | `insert_pos = bisect_left(catalog, (price, normalized_code, clean_name))` | `catalog.insert(insert_pos, product)`, `codes.add(normalized_code)`, trả `(product, insert_pos)` |

### 3.2. Vì sao bộ `(giá,)` đứng trước mọi sản phẩm cùng giá?

Trong Python, hai tuple được so sánh từ điển từng phần tử từ trái sang phải:
1. Nếu `p < giá`: phần tử đầu nhỏ hơn nên `(p, mã, tên) < (giá,)`.
2. Nếu `p == giá`: phần tử đầu bằng nhau, Python so đến độ dài tuple. Vì `(giá,)` là tiền tố ngắn hơn `(giá, mã, tên)` (`len = 1 < 3`), ta luôn có **`(giá,) < (giá, mã, tên)`** với mọi `mã`, `tên`.
3. Nếu `p > giá`: `(p, mã, tên) > (giá,)`.

Do đó, `bisect_left(catalog, (giá,))` luôn trả về chỉ số **đầu tiên** của sản phẩm có giá `>= giá`, tức là đứng ngay **trước** toàn bộ nhóm sản phẩm có giá đúng bằng `giá` (và ngay sau mọi sản phẩm rẻ hơn `giá`).

### 3.3. Dữ liệu mẫu và bảng vị trí các mốc

Dữ liệu `make_catalog()` (8 phần tử, chỉ số `0..7`):

| Chỉ số | Giá | Mã | Tên |
|---:|---:|---|---|
| `0` | `2.490.000` | `NK1007` | Nồi chiên không dầu |
| `1` | `3.990.000` | `NK1002` | Máy lọc không khí |
| `2` | `3.990.000` | `NK1005` | Lò vi sóng |
| `3` | `6.490.000` | `NK1001` | Máy giặt 8kg |
| `4` | `8.990.000` | `NK1004` | Tủ lạnh 300L |
| `5` | `8.990.000` | `NK1008` | Điều hòa 1HP |
| `6` | `12.990.000` | `NK1003` | Tivi 55 inch |
| `7` | `24.990.000` | `NK1006` | Laptop văn phòng |

Bảng vị trí trả về từ `bisect_left(catalog, (mốc,))`:

| Mốc giá | Vị trí `bisect_left(catalog, (mốc,))` | Đứng giữa | Ý nghĩa khi cắt lát |
|---:|---:|---|---|
| `3.990.000` | `1` | sau `NK1007` (0), trước `NK1002` (1) | Bắt đầu nhóm giá `>= 3.990.000`; `below(3.990.000)` lấy `[:1]` (1 SP) |
| `4.000.000` | `3` | sau `NK1005` (2), trước `NK1001` (3) | Sau toàn bộ nhóm giá `3.990.000`; cùng vị trí với mốc `3.990.001` |
| `8.990.000` | `4` | sau `NK1001` (3), trước `NK1004` (4) | Bắt đầu nhóm giá `>= 8.990.000` (trước cả `NK1004` và `NK1008`) |
| `9.000.000` | `6` | sau `NK1008` (5), trước `NK1003` (6) | Sau toàn bộ nhóm giá `8.990.000`; cùng vị trí với mốc `8.990.001` |

Ví dụ áp dụng:
- `in_range(c, 3990000, 8990000)`: `start = bisect_left(c, (3990000,)) = 1`, `end = bisect_left(c, (8990001,)) = 6` → `c[1:6]` gồm 5 sản phẩm (`NK1002`, `NK1005`, `NK1001`, `NK1004`, `NK1008`).
- `suggest(c, 8990000)`: `pos = bisect_left(c, (8990001,)) = 6` → `best = c[5]` (`NK1008`), `nxt = c[6]` (`NK1003`).
- `suggest(c, 9000000)`: `pos = bisect_left(c, (9000001,)) = 6` → `best = c[5]` (`NK1008`), `nxt = c[6]` (`NK1003`).

## 4. Mốc "giá đến + 1"

Vì giá sản phẩm luôn là **số nguyên**, điều kiện:

$$\text{giá} \le \text{high} \iff \text{giá} < \text{high} + 1$$

Do đó, `bisect_left(catalog, (high + 1,))` tìm chỉ số đầu tiên có `giá >= high + 1` (tức `giá > high`). Mọi phần tử nằm bên trái chỉ số này đều có `giá <= high`, bao gồm **đầy đủ** các sản phẩm có giá đúng bằng `high`. Điều này đúng cho cả `in_range` (cận phải) lẫn `suggest` (ranh giới giữa "vừa túi tiền nhất" và "rẻ nhất vượt ngân sách").

**Vì sao `bisect_right(catalog, (high,))` bị sai?**

`bisect_right(a, x)` trả về chỉ số đầu tiên `i` sao cho `x < a[i]`. Như đã phân tích ở mục 3.2, với mọi sản phẩm có giá đúng bằng `high`, tuple `(high,)` ngắn hơn nên luôn thỏa:

```python
(high,) < (high, code, name)  # luôn là True
```

Vì vậy `bisect_right` dừng lại **ngay trước** sản phẩm đầu tiên có giá `high`, trả cùng kết quả với `bisect_left(catalog, (high,))` và làm rơi toàn bộ các sản phẩm đúng bằng giá trần:
- Với `high = 8.990.000`: `bisect_right(c, (8990000,))` trả `4` thay vì `6` → `c[1:4]` bị mất cả `NK1004` và `NK1008` (chỉ còn 3/5 sản phẩm).
- Với `low = high = 2.490.000`: cả `bisect_left(c, (2490000,))` lẫn `bisect_right(c, (2490000,))` đều trả `0` → `c[0:0]` trả rỗng `[]` thay vì `[NK1007]`.

## 5. Big-O

Gọi `n = len(catalog)` là số sản phẩm trong danh mục và `k` là số sản phẩm thỏa điều kiện lọc.

| Thao tác | Độ phức tạp thời gian | Độ phức tạp bộ nhớ phụ | Giải thích |
|---|---|---|---|
| `suggest(catalog, budget)` | `O(log n)` | `O(1)` | 1 lần `bisect_left` (~17 phép so sánh với `n = 100.000`) và 2 phép truy cập theo chỉ số |
| `in_range(catalog, low, high)` | `O(log n + k)` | `O(k)` | 2 lần `bisect_left` (`O(log n)`) + lát cắt tạo `list` mới sao chép `k` tham chiếu (xấu nhất `k = n` là `O(n)`) |
| `below(catalog, price)` | `O(log n + k)` | `O(k)` | 1 lần `bisect_left` (`O(log n)`) + lát cắt `catalog[:end]` sao chép `k` tham chiếu |
| `at_least(catalog, price)` | `O(log n + k)` | `O(k)` | 1 lần `bisect_left` (`O(log n)`) + lát cắt `catalog[start:]` sao chép `k` tham chiếu |
| `add_product(...)` | `O(n)` | `O(1)` (khấu hao) | Kiểm tra hợp lệ `O(1)` (kiểm tra trùng bằng `set` `codes` là `O(1)` trung bình; độ dài mã cố định 6, tên ≤ 40) + `bisect_left` `O(log n)` + `catalog.insert(pos, product)` phải dịch chuyển tối đa `n` phần tử bên phải là `O(n)` + `codes.add` `O(1)` trung bình |
| `show_rows(rows)` | `O(k)` | `O(1)` | Duyệt in từng dòng trong `k` sản phẩm kết quả |
