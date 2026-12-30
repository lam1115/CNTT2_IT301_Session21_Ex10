# Phân tích và thiết kế: ghép hai phòng vừa đúng ngân sách cho đoàn

## 1. Input / Output

| Hàm                               | Đầu vào (kiểu dữ liệu)                                                      | Trả về khi hợp lệ                                                                                                                      | Trả về trong các bẫy                                                                                                                                                                                                                                                 |
| --------------------------------- | --------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sort_rooms(rooms)`               | `rooms: list[tuple[str, int]]` (danh sách phòng theo thứ tự tầng)           | `list[tuple[str, int]]` mới xếp tăng dần theo `(giá, mã phòng)`.                                                                       | **Bẫy 2**: tạo list mới bằng `sorted()`, list `rooms` gốc giữ nguyên thứ tự.<br>**Bẫy 3**: cùng giá xếp tăng dần theo mã phòng (`("A", 500)` trước `("B", 500)`).                                                                                                    |
| `find_pair(sorted_rooms, budget)` | `sorted_rooms: list[tuple[str, int]]` (đã xếp tăng theo giá), `budget: int` | `((lo, hi), steps)` với `lo < hi` và `sorted_rooms[lo][1] + sorted_rooms[hi][1] == budget`.                                            | **Bẫy 1**: chỉ chính xác khi đầu vào đã xếp tăng theo giá.<br>**Bẫy 3**: `lo < hi` bảo đảm không ghép một phòng với chính nó; hai phòng khác mã cùng giá vẫn ghép được.<br>**Bẫy 4**: không có cặp hoặc `len <= 1` trả `(None, steps)` với `steps <= max(0, n - 1)`. |
| `pair_rooms(rooms, budget)`       | `rooms: list[tuple[str, int]]`, `budget: int`                               | Chuỗi `"Ngân sách <budget>: <mã1> (<giá1>) + <mã2> (<giá2>), <steps> bước"` (phòng rẻ hơn đứng trước; bằng giá thì mã nhỏ đứng trước). | **Bẫy 2**: không sửa `rooms`.<br>**Bẫy 3**: một phòng trả `"không ghép được, 0 bước"`; hai phòng cùng giá in mã nhỏ trước.<br>**Bẫy 4**: không có cặp hoặc list rỗng trả `"Ngân sách <budget>: không ghép được, <steps> bước"`.                                      |
| `pair_many(rooms, budgets)`       | `rooms: list[tuple[str, int]]`, `budgets: list[int]`                        | `list[str]` gồm các dòng kết quả tương ứng từng ngân sách trong `budgets`.                                                             | **Bẫy 2 & Bẫy 5**: gọi `sort_rooms(rooms)` đúng **1 lần**; `20.000` phòng với `100` ngân sách hoàn thành trong `< 2` giây.                                                                                                                                           |

## 2. Giải thuật find_pair và lưu đồ

### Giải thuật từng bước

- **B1:** Khởi tạo hai con trỏ `lo = 0`, `hi = len(sorted_rooms) - 1` và biến đếm `steps = 0`.
- **B2:** Lặp trong khi `lo < hi`:
  - Tính `total = sorted_rooms[lo][1] + sorted_rooms[hi][1]` và tăng `steps += 1`.
  - Nếu `total == budget`: trả về `((lo, hi), steps)`.
  - Nếu `total < budget`: dịch con trỏ trái sang phải `lo += 1`.
  - Ngược lại (`total > budget`): dịch con trỏ phải sang trái `hi -= 1`.
- **B3:** Khi `lo >= hi` (vòng lặp kết thúc không tìm thấy cặp), trả về `(None, steps)`.

### Lưu đồ `find_pair(sorted_rooms, budget)`

```mermaid
flowchart TD
    A(["Bắt đầu find_pair(sorted_rooms, budget)"]) --> B["lo = 0, hi = len(sorted_rooms) - 1, steps = 0"]
    B --> C{"lo < hi?"}
    C -- "Sai" --> D(["Trả về (None, steps)"])
    C -- "Đúng" --> E["total = sorted_rooms[lo][1] + sorted_rooms[hi][1]<br/>steps += 1"]
    E --> F{"total == budget?"}
    F -- "Đúng" --> G(["Trả về ((lo, hi), steps)"])
    F -- "Sai" --> H{"total < budget?"}
    H -- "Đúng" --> I["lo += 1"]
    H -- "Sai" --> J["hi -= 1"]
    I --> C
    J --> C
```

## 3. Chạy tay ngân sách 1310

Danh sách kịch bản sau khi gọi `sort_rooms(rooms)` (`7` phòng, chỉ số `0..6`):
`[("P102", 450), ("P305", 520), ("P204", 610), ("P101", 700), ("P407", 780), ("P306", 890), ("P203", 950)]`

| Bước | `lo`        | `hi`        | Tổng (`sorted_rooms[lo][1] + sorted_rooms[hi][1]`) | So với ngân sách `1310` | Dịch                  |
| ---- | ----------- | ----------- | -------------------------------------------------- | ----------------------- | --------------------- |
| 1    | `0` (`450`) | `6` (`950`) | `450 + 950 = 1400`                                 | `1400 > 1310`           | `hi -= 1` -> `hi = 5` |
| 2    | `0` (`450`) | `5` (`890`) | `450 + 890 = 1340`                                 | `1340 > 1310`           | `hi -= 1` -> `hi = 4` |
| 3    | `0` (`450`) | `4` (`780`) | `450 + 780 = 1230`                                 | `1230 < 1310`           | `lo += 1` -> `lo = 1` |
| 4    | `1` (`520`) | `4` (`780`) | `520 + 780 = 1300`                                 | `1300 < 1310`           | `lo += 1` -> `lo = 2` |
| 5    | `2` (`610`) | `4` (`780`) | `610 + 780 = 1390`                                 | `1390 > 1310`           | `hi -= 1` -> `hi = 3` |
| 6    | `2` (`610`) | `3` (`700`) | `610 + 700 = 1310`                                 | `1310 == 1310`          | Trả về `((2, 3), 6)`  |

Kết quả dòng in: `Ngân sách 1310: P204 (610) + P101 (700), 6 bước`.

## 4. Vì sao bỏ được một đầu; ví dụ chưa xếp cho kết quả sai

- **Vì sao tổng lớn hơn ngân sách thì bỏ được phòng đắt nhất còn lại (`hi`):**
  Tại mỗi bước xét đoạn `[lo, hi]`, danh sách đã xếp tăng dần nên `sorted_rooms[lo]` là phòng **rẻ nhất** trong đoạn còn lại; mọi phòng khác ở vị trí `k` (`lo < k < hi`) đều có giá `>= sorted_rooms[lo][1]`. Nếu ghép `sorted_rooms[hi]` với phòng rẻ nhất `sorted_rooms[lo]` mà tổng đã lớn hơn `budget`, thì ghép `sorted_rooms[hi]` với bất kỳ phòng nào trong `(lo, hi)` cũng cho tổng `>= sorted_rooms[lo][1] + sorted_rooms[hi][1] > budget`. Do đó phòng ở `hi` chắc chắn không thể thuộc bất kỳ cặp hợp lệ nào còn lại và được loại bỏ an toàn bằng `hi -= 1`.
- **Câu trong lập luận phụ thuộc vào dữ liệu đã xếp:**
  Khẳng định _"phòng ở `lo` là phòng rẻ nhất trong đoạn `[lo, hi]`"_ (và tương ứng _"phòng ở `hi` là phòng đắt nhất trong đoạn `[lo, hi]`"_) chỉ đúng khi danh sách đã sắp xếp tăng dần theo giá.
- **Ví dụ 3 phòng chưa xếp cho kết quả sai:**
  Cho `rooms = [("P1", 900), ("P2", 400), ("P3", 700)]` và `budget = 1100` (cặp đúng là `P2 (400) + P3 (700) = 1100`):
  - Bước 1: `lo = 0` (`900`), `hi = 2` (`700`), tổng `1600 > 1100` -> dịch `hi` về `1` (loại `700` vì tưởng `900` là rẻ nhất).
  - Bước 2: `lo = 0` (`900`), `hi = 1` (`400`), tổng `1300 > 1100` -> dịch `hi` về `0`.
  - Vòng lặp dừng khi `lo == hi == 0` và trả về `None` (bỏ sót cặp hợp lệ `P2 + P3`).

## 5. Bộ dữ liệu thử

| Đầu vào                                                                         | Kết quả mong đợi                                                                                                                                                                               | Kết quả chạy thật                                                                                                                      |
| ------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `pair_many(ROOMS, [1310, 1400, 1040, 2000])` _(Bẫy 1, Bẫy 4)_                   | `['Ngân sách 1310: P204 (610) + P101 (700), 6 bước', 'Ngân sách 1400: P102 (450) + P203 (950), 1 bước', 'Ngân sách 1040: không ghép được, 6 bước', 'Ngân sách 2000: không ghép được, 6 bước']` | Khớp hoàn toàn (`test_kich_ban_cua_de` ĐẠT)                                                                                            |
| `sort_rooms(ROOMS)` và kiểm tra `ROOMS` sau `pair_rooms`, `pair_many` _(Bẫy 2)_ | `ROOMS` giữ nguyên thứ tự gốc `P101`..`P407`; `sort_rooms([("B", 500), ("A", 500)])` ra `[("A", 500), ("B", 500)]`                                                                             | Khớp (`test_xep_khong_doi_list_goc` ĐẠT)                                                                                               |
| `pair_rooms([("P501", 700)], 1400)` _(Bẫy 3 — một phòng)_                       | `"Ngân sách 1400: không ghép được, 0 bước"`                                                                                                                                                    | `"Ngân sách 1400: không ghép được, 0 bước"`                                                                                            |
| `pair_rooms([("P502", 700), ("P501", 700)], 1400)` _(Bẫy 3 — cùng giá)_         | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"`                                                                                                                                            | `"Ngân sách 1400: P501 (700) + P502 (700), 1 bước"`                                                                                    |
| `pair_rooms([], 1400)` _(Bẫy 4 — rỗng)_                                         | `"Ngân sách 1400: không ghép được, 0 bước"`                                                                                                                                                    | `"Ngân sách 1400: không ghép được, 0 bước"` (`test_rong_mot_phong_va_cung_gia` ĐẠT)                                                    |
| `20.000` phòng, `100` ngân sách trong `pair_many` _(Bẫy 5)_                     | Hoàn thành `< 2` giây, gọi `sort_rooms` đúng `1` lần                                                                                                                                           | `6/6` test `pytest -q` hoàn thành trong `0.22s` (`test_pair_many_chi_xep_mot_lan` & `test_20000_phong_100_ngan_sach_trong_2_giay` ĐẠT) |

## 6. Độ phức tạp

Gọi `n = len(rooms)` là số phòng trống và `q = len(budgets)` là số yêu cầu ngân sách:

- **`pair_many(rooms, budgets)`:**
  - Sắp xếp bản sao danh sách phòng đúng một lần: `O(n log n)` thời gian, `O(n)` bộ nhớ phụ.
  - Với mỗi trong `q` ngân sách, chạy hai con trỏ `find_pair` tối đa `n - 1` bước: `O(q * n)` thời gian, `O(1)` bộ nhớ phụ thêm (ngoài `O(q)` cho list chuỗi kết quả).
  - **Tổng độ phức tạp của `pair_many`:** **`O(n log n + q * n)`** thời gian và **`O(n + q)`** bộ nhớ phụ.
- **So với cách xếp lại trong từng yêu cầu:**
  - Nếu mỗi ngân sách đều gọi `sort_rooms(rooms)` lại từ đầu, thời gian trở thành **`O(q * (n log n + n)) = O(q * n log n)`** (với `n = 20.000, q = 100` phải sắp xếp lại 2 triệu lượt phần tử không cần thiết).
- **So với cách vét cạn (duyệt mọi cặp `(i, j)`):**
  - Vét cạn kiểm tra toàn bộ `n(n - 1) / 2` cặp cho mỗi ngân sách, tốn **`O(q * n^2)`** thời gian (với `n = 20.000, q = 100` lên tới `~20` tỷ phép cộng, không thể xong trong vài giây).
