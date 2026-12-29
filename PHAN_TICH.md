# Phân tích lỗi: đối soát hai khoản đặt cọc

## 1. Chạy tay mã hiện tại (khoản chuyển 700)

Danh sách `amounts = [900, 350, 1250, 600, 350, 800]`, khởi tạo `seen = []`, `steps = 0`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? |
|---|---|---|---|---|
| 0 | 900 | `[900]` | -200 | `False` |
| 1 | 350 | `[900, 350]` | 350 | `True` (`seen.index(350) = 1`) -> trả `((1, 1), 2)` |

Mã hiện tại dừng ở `j = 1` và ghép đơn `1` với chính nó: `((1, 1), 2)`.

## 2. Lỗi ghép một đơn với chính nó

- Dòng gây lỗi là `seen.append(amounts[j])` (dòng 8) đặt **trước** `need = transfer - amounts[j]` và `if need in seen:`.
- Lỗi trái với **B4 và B5 của giải thuật** (*"B4 `need` có trong `seen` thì trả `(seen[need], j)`; B5 chưa có thì ghi khoản đang xét vào `seen`"* — phải **tra trước, ghi sau**). Do đã thêm `amounts[j]` vào `seen` trước khi tra nên khi `transfer == 2 * amounts[j]`, hàm tự tìm thấy chính phần tử đang xét.
- Khoản `1500` và `1600` không lộ ra lỗi vì không có đơn nào nằm trước cặp khớp có số tiền bằng đúng một nửa khoản chuyển (`1500 / 2 = 750` không có trong sổ; `1600 / 2 = 800` nằm ở chỉ số `5`, sau khi cặp `(1, 2)` đã được trả về ở `j = 2`).

## 3. Vì sao một vòng lặp mà vẫn O(n²)

- Ở mã hiện tại, vì `seen` là **list** và `seen.append(amounts[j])` chạy trước `need in seen`, với `n = 60.000` khoản không có cặp nào khớp, độ dài của `seen` lần lượt là `1, 2, ..., 60.000`.
- Tổng số phép so trong các lần `need in seen` là:
  $$1 + 2 + \dots + 60.000 = \frac{60.000 \times 60.001}{2} = 1.800.030.000$$
  (xấp xỉ **1,8 tỷ phép so**; nếu đặt `append` sau khi tra thì là $\frac{60.000 \times 59.999}{2} = 1.799.970.000$, vẫn xấp xỉ 1,8 tỷ).
- Dù code chỉ có một vòng `for`, phép `need in seen` trên list phải dò tuyến tính từ đầu đến cuối `seen` (`O(j)` mỗi vòng), khiến tổng độ phức tạp là **`O(n²)`** (chưa kể `seen.index(need)` khi tìm thấy cũng tốn `O(n)`).

## 4. Ghi gì vào từ điển

- Phải ghi `seen[amounts[j]] = j` (ánh xạ **số tiền -> vị trí gốc trong sổ**) chứ không chỉ lưu mỗi số tiền (như `set`).
- Lý do: đầu ra cần trả cặp chỉ số `(i, j)` để kế toán đánh dấu đúng hai dòng đơn đã thu trong `amounts`. Nếu chỉ lưu số tiền thì không lấy lại được vị trí `i` của đơn đã gặp trước đó.

## 5. Chạy tay sau khi sửa (khoản chuyển 700)

Khởi tạo `seen = {}`, `steps = 0`.

| j | amounts[j] | seen lúc tra | need | Có trong seen? | steps |
|---|---|---|---|---|---|
| 0 | 900 | `{}` | -200 | `False` -> ghi `seen[900] = 0` | 1 |
| 1 | 350 | `{900: 0}` | 350 | `False` -> ghi `seen[350] = 1` | 2 |
| 2 | 1250 | `{900: 0, 350: 1}` | -550 | `False` -> ghi `seen[1250] = 2` | 3 |
| 3 | 600 | `{900: 0, 350: 1, 1250: 2}` | 100 | `False` -> ghi `seen[600] = 3` | 4 |
| 4 | 350 | `{900: 0, 350: 1, 1250: 2, 600: 3}` | 350 | `True` (`seen[350] = 1`) -> trả `((1, 4), 5)` | 5 |

Hàm dừng ở **`j = 4`** và trả về **`((1, 4), 5)`** (`Chuyển khoản 700: đơn 1 và 4 (350 + 350), xét 5 khoản`).

## 6. Sổ có nhiều đơn cùng số tiền

- Khi `j = 4`, `seen[350]` đang là **`1`** (vị trí của đơn `350` đầu tiên).
- Nếu sổ có **ba đơn `350`** (ví dụ `[900, 350, 1250, 600, 350, 800, 350]`), hàm vẫn trả về cặp **`(1, 4)`** vì ngay khi duyệt đến đơn `350` thứ hai ở `j = 4`, `need = 350` đã có trong `seen` nên hàm trả kết quả luôn, không đi tới đơn thứ ba.

## 7. Độ phức tạp, so với hai con trỏ

- **Thời gian:** trung bình **`O(n)`** vì chỉ duyệt một lượt và mỗi thao tác tra/ghi trên `dict` (`need in seen`, `seen[need]`, `seen[amounts[j]] = j`) trung bình tốn `O(1)`.
- **Bộ nhớ phụ:** **`O(n)`** để lưu từ điển `seen`.
- **Vì sao không xếp sổ rồi dùng hai con trỏ:** kỹ thuật hai con trỏ đòi hỏi list đã xếp tăng dần. Sổ đặt cọc ghi theo thời gian nên chưa xếp, và kế toán cần đúng **vị trí gốc** để đánh dấu đơn đã thu; xếp lại `amounts` vừa tốn `O(n log n)` vừa làm mất vị trí gốc của từng đơn.

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả sau khi sửa |
|---|---|---|
| Sổ rỗng: `find_two_deposits([], 1500)` | `(None, 0)` | `(None, 0)` |
| Một đơn: `find_two_deposits([900], 1800)` | `(None, 1)` | `(None, 1)` |
| Hai đơn cùng số tiền: `find_two_deposits([350, 350], 700)` | `((0, 1), 2)` | `((0, 1), 2)` |
| Khoản chuyển bằng hai lần một đơn duy nhất: `find_two_deposits(AMOUNTS, 1800)` | `(None, 6)` | `(None, 6)` |
| Không có cặp: `find_two_deposits(AMOUNTS, 9999)` | `(None, 6)` | `(None, 6)` |