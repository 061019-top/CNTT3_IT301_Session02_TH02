# Phân tích và thiết kế: kho sách Fahasa

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| **1. Xem kho sách** | Không cần nhập thêm (`books`: `list`) | Từng dòng `<stt>. <mã> \| <tên> \| tồn <số> \| <giá>` và dòng `Tổng: <a> đầu sách, <b> cuốn, trị giá <c>` | Kho rỗng (`books = []`): in `Kho sách đang trống.` |
| **2. Nhập sách** | `code` (`str`); nếu đã có: `qty_text` (`str`); nếu mới: `title` (`str`), `price_text` (`str`), `qty_text` (`str`) | Mã đã có: `Mã đã có: <tên> (tồn <số>).` rồi `Đã cộng thêm sách. Tồn mới: <mới>.`<br>Mã mới: `Đã thêm sách mới <MÃ>. Kho có <n> đầu sách.` | - Mã trống: `Lỗi: Mã sách không được để trống`<br>- Tên trống: `Lỗi: Tên sách không được để trống`<br>- Giá bán sai (`0`, `-99000`, `2.5`, `abc`, rỗng): `Lỗi: Giá bán phải là số nguyên dương`<br>- Số lượng sai (`0`, `-2`, `2.5`, `abc`, rỗng): `Lỗi: Số lượng phải là số nguyên dương` |
| **3. Bán sách** | `code` (`str`), `qty_text` (`str`) | `Đã bán. <tên sách> còn <số> cuốn.` (bán đúng bằng số tồn thì còn `0 cuốn`) | - Mã không có: `Lỗi: Mã sách <MÃ> không có trong kho`<br>- Số lượng sai: `Lỗi: Số lượng phải là số nguyên dương`<br>- Bán quá tồn: `Lỗi: Không đủ sách: còn <n> cuốn` |
| **4. Top 3 tồn nhiều nhất** | Không cần nhập thêm (`books`: `list`) | `Top 3 sách tồn nhiều nhất:` kèm tối đa 3 dòng `<stt>. <mã> \| <tên> \| tồn <số> \| <giá>` (tồn bằng nhau giữ nguyên thứ tự trong kho) | Kho rỗng (`books = []`): in `Kho sách đang trống.` |
| **Menu** | `choice` (`str`, kỳ vọng `"1"`–`"5"`) | Gọi chức năng 1–4 tương ứng; chọn `"5"` in `Đã đóng sổ kho. Hẹn gặp lại!` và thoát | Nhập `"x"`, `"7"`, `""`...: in `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` và hỏi lại |

## 2. Luồng chương trình

```text
HÀM main():
    books <- make_books()
    LẶP VÔ HẠN:
        In menu chính (1-5)
        choice <- strip(input("Chọn chức năng (1-5): "))
        NẾU choice == "1":
            Nếu books rỗng -> In "Kho sách đang trống."
            Ngược lại -> In từng đầu sách (1..n) và dòng "Tổng: <a> đầu sách, <b> cuốn, trị giá <c>"
        NGƯỢC LẠI NẾU choice == "2":
            code <- input("Mã sách: ")
            book <- find_book(books, code)
            NẾU book != None:
                In "Mã đã có: <tên> (tồn <số>)."
                qty_text <- input("Số lượng nhập thêm: ")
                Thử add_stock(book, qty_text) -> In "Đã cộng thêm sách. Tồn mới: <mới>."
                Bắt ValueError -> In "Lỗi: <thông báo>"
            NGƯỢC LẠI:
                Nhập title, price_text, qty_text
                Thử add_book(books, code, title, price_text, qty_text)
                    -> In "Đã thêm sách mới <MÃ>. Kho có <n> đầu sách."
                Bắt ValueError -> In "Lỗi: <thông báo>"
        NGƯỢC LẠI NẾU choice == "3":
            Nhập code, qty_text
            Thử sell_book(books, code, qty_text) -> In "Đã bán. <tên> còn <số> cuốn."
            Bắt ValueError -> In "Lỗi: <thông báo>"
        NGƯỢC LẠI NẾU choice == "4":
            Nếu books rỗng -> In "Kho sách đang trống."
            Ngược lại -> In "Top 3 sách tồn nhiều nhất:" và danh sách top_stock(books, 3)
        NGƯỢC LẠI NẾU choice == "5":
            In "Đã đóng sổ kho. Hẹn gặp lại!"
            THOÁT VÒNG LẶP
        NGƯỢC LẠI:
            In "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

## 3. Top 3 và thứ tự của kho; bộ nhớ phụ

- **Vì sao không sắp xếp thẳng trên danh sách `books`:**
  - Danh sách `books` lưu các đầu sách theo thứ tự nhập vào kho (khi thêm sách mới sẽ nối vào cuối danh sách). Nếu dùng `books.sort(...)` trực tiếp trên `books`, thứ tự gốc của kho sẽ bị thay đổi sau mỗi lần xem Top 3, làm sai lệch hiển thị ở chức năng Xem kho sách và phá vỡ quy ước giữ nguyên thứ tự đối với các đầu sách có số tồn bằng nhau ở lần tra cứu sau.
- **Bộ nhớ phụ theo $n$ (số đầu sách):**
  - Hàm `top_stock(books, k)` sử dụng `sorted(books, key=lambda book: book[2], reverse=True)[:k]`.
  - `sorted()` tạo một danh sách mới kích thước $n$ chứa tham chiếu tới các đầu sách (và thuật toán Timsort dùng vùng đệm tạm tối đa $\approx n/2$ tham chiếu khi trộn), sau đó cắt lấy $k$ phần tử đầu (`[:3]`).
  - Do đó, lượng **bộ nhớ phụ tốn thêm là $O(n)$**. *(Với quy mô lớn hơn cần tối ưu bộ nhớ xuống $O(k) = O(1)$, có thể duyệt tuyến tính giữ lại đúng $k = 3$ phần tử lớn nhất thay vì sắp xếp toàn bộ $n$ phần tử).*

## 4. Big-O

| Chức năng | Big-O thời gian | Lý do |
|---|---|---|
| **1. Xem kho sách** | $O(n)$ | Duyệt toàn bộ $n$ đầu sách để in danh sách và tính tổng số cuốn, tổng giá trị tồn kho trong `stock_summary`. |
| **2. Nhập sách** | $O(n)$ | Phải duyệt tối đa $n$ đầu sách trong `find_book` để kiểm tra mã đã tồn tại chưa; thao tác cộng dồn hoặc `append` vào cuối danh sách mất $O(1)$. |
| **3. Bán sách** | $O(n)$ | Phải tìm đầu sách theo mã qua `find_book` (tối đa $n$ bước so sánh), sau đó kiểm tra và cập nhật số lượng tồn trong $O(1)$. |
| **4. Top 3 sách tồn nhiều nhất** | $O(n \log n)$ | Sắp xếp bản sao danh sách $n$ đầu sách bằng `sorted()` (Timsort mất $O(n \log n)$ trong trường hợp trung bình/xấu nhất), rồi lấy 3 phần tử đầu trong $O(1)$. |
