# Phân tích và thiết kế: cước taxi Vinasun

## 1. Input / Output

| Chức năng | Dữ liệu nhập (kiểu) | Kết quả in ra khi hợp lệ | Thông báo trong các bẫy |
|---|---|---|---|
| 1. Xem bảng cước | Lựa chọn `1` | `Bậc <k> (đến <km>): <đơn giá>đ/km` cho loại xe đang chọn | — |
| 2. Chọn loại xe | `2` → loại xe (str: `4`/`7`) | `Đang tính cho xe <4/7> chỗ` | `Lỗi: Loại xe phải là 4 hoặc 7` |
| 3. Tính cước một chuyến | `3` → quãng đường (str) | `<km> \| bậc <b> \| <cước>` (vd `12.5 km \| bậc 3 \| 188.200đ`) | `Lỗi: Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân` |
| 4. Tính cước nhiều chuyến | `4` → chuỗi `12.5; 0.8; 31` | In từng chuyến như chức năng 3, rồi `Tổng <n> chuyến: <cước>` | `Lỗi: Chuyến thứ <k>: <lỗi>`; `Lỗi: Chưa nhập chuyến nào` |
| 5. Thoát | `5` | `Tạm biệt!` | — |
| Lựa chọn khác | str | — | `Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5.` |

**Các bẫy:**
- **Bẫy 1 — Đúng ngưỡng:** 1 km, 10 km, 30 km thuộc bậc dưới (1.0 → bậc 1; 10.0 → bậc 2, 154.200đ; 30.0 → bậc 3); 10.1 km mới sang bậc 3 (155.560đ với xe 4 chỗ).
- **Bẫy 2 — Quãng đường sai:** `0`, `0.0`, `1000`, `12.55`, `1,5`, `-3`, `x`, `""`, `5.`, `.5` → báo lỗi, không tính.
- **Bẫy 3 — Cước lũy tiến:** mỗi bậc chỉ tính phần quãng đường nằm trong bậc đó nhân đơn giá của bậc, không nhân cả chuyến với đơn giá bậc cuối.
- **Bẫy 4 — Một chuyến sai trong danh sách:** báo đúng thứ tự chuyến sai (`Chuyến thứ 2: ...`), không in tổng.
- **Bẫy 5 — Đối soát cuối ngày:** 100.000 chuyến trong 2 giây; `tier_of` không dùng `if`, `for`, `while`.

## 2. Luồng chương trình và menu phụ

```
main():
  car = "4"  (bắt đầu với xe 4 chỗ)
  lặp:
    show_menu(car)
    choice = input("Chọn chức năng (1-5): ")
    1: show_table(car)
    2: text = input("Loại xe (4/7): ")
       thử: car = check_car(text); in "Đang tính cho <NAMES[car]>"
       lỗi ValueError: in "Lỗi: <thông báo>"
    3: text = input("Quãng đường (km): ")
       thử: tenths = parse_km(text)
            in "<show_km> | bậc <tier_of+1> | <money(fare)>"
       lỗi ValueError: in "Lỗi: <thông báo>"
    4: text = input("Các quãng đường (cách nhau bởi ;): ")
       thử: rows = many_trips(car, text)
       lỗi ValueError: in "Lỗi: <thông báo>"
       ngược lại: in từng dòng "<km> | bậc <b> | <cước>"; tính tổng; in "Tổng <n> chuyến: <money>"
    5: in "Tạm biệt!"; dừng
    ngược lại: in "Lựa chọn không hợp lệ, vui lòng nhập số từ 1 đến 5."
```

Luồng nghiệp vụ:
- `check_car(text)`: bỏ khoảng trắng; phải là `"4"` hoặc `"7"`, ngược lại `ValueError("Loại xe phải là 4 hoặc 7")`.
- `parse_km(text)`: chuẩn hóa chuỗi, kiểm tra tối đa 1 chữ số thập phân, đổi sang số nguyên tenths (×10), kiểm tra 1..9999; sai → `ValueError("Quãng đường phải từ 0.1 đến 999.9 km, tối đa một chữ số thập phân")`.
- `tier_of(tenths)`: `bisect_left(LIMITS, tenths)` — trả 0..3.
- `fare(car, tenths)`: cộng dồn cước từng bậc (xem mục 4).
- `many_trips(car, text)`: tách theo `;`, bỏ phần rỗng; rỗng hết → `ValueError("Chưa nhập chuyến nào")`; từng chuyến parse_km/ tier_of / fare; lỗi ở chuyến k → `ValueError("Chuyến thứ k: <lỗi>")`.

## 3. bisect_left hay bisect_right: bảng bậc

`LIMITS = [10, 100, 300]` (theo đơn vị 0,1 km). Quy tắc "đến 10 km gồm 10 km": ngưỡng thuộc **bậc dưới** → phải dùng **bisect_left**.

| km | tenths | bisect_left | bậc (left, 1-based) | bisect_right | bậc (right, 1-based) |
|---|---|---|---|---|---|
| 1.0 | 10 | 0 | Bậc 1 ✓ | 1 | Bậc 2 ✗ |
| 1.1 | 11 | 1 | Bậc 2 ✓ | 1 | Bậc 2 |
| 10.0 | 100 | 1 | Bậc 2 ✓ | 2 | Bậc 3 ✗ |
| 10.1 | 101 | 2 | Bậc 3 ✓ | 2 | Bậc 3 |
| 30.0 | 300 | 2 | Bậc 3 ✓ | 3 | Bậc 4 ✗ |
| 30.1 | 301 | 3 | Bậc 4 ✓ | 3 | Bậc 4 |

- `bisect_left` trả vị trí chèn đầu tiên: số ngưỡng nhỏ hơn hẳn `tenths` → đúng với quy tắc "đến" (bằng ngưỡng vẫn ở bậc dưới).
- `bisect_right` tính cả ngưỡng bằng `tenths` → 1 km, 10 km, 30 km bị đẩy sang bậc trên (sai, đây là lỗi của chuỗi `if … elif` dùng dấu `<`).

## 4. Cước lũy tiến: giải thuật, chạy tay 12.5 km

**Giải thuật từng bước:**
- B1: `rates = RATES[car]`; `total = 0`; `low = 0`.
- B2: với từng bậc `k` từ 0 đến 3: `high = LIMITS[k]` nếu k < len(LIMITS), ngược lại `high = tenths`.
- B3: nếu `tenths > low`: phần quãng đường trong bậc = `min(tenths, high) - low`; cộng `(phần) * rates[k] // 10` vào `total` (đơn vị 0,1 km nên chia 10).
- B4: `low = high`; sang bậc kế tiếp.
- B5: trả `total`.

**Chạy tay chuyến 12.5 km (tenths = 125, xe 4 chỗ, RATES = [12000, 15800, 13600, 11000], LIMITS = [10, 100, 300]):**

| Bậc | Đoạn (tenths) | Phần trong bậc (0,1 km) | Đơn giá (đ/km) | Cước |
|---|---|---|---|---|
| 1 | 0 → 10 (0–1 km) | 10 (1 km) | 12000 | 10 × 12000 // 10 = 12.000đ |
| 2 | 10 → 100 (1–10 km) | 90 (9 km) | 15800 | 90 × 15800 // 10 = 142.200đ |
| 3 | 100 → 125 (10–12.5 km) | 25 (2.5 km) | 13600 | 25 × 13600 // 10 = 34.000đ |
| 4 | > 300 (> 30 km) | 0 | 11000 | 0 |
| **Tổng** | | | | **188.200đ** |

`tier_of(125) = bisect_left([10, 100, 300], 125) = 2` → bậc 3 (1-based) → in `12.5 km | bậc 3 | 188.200đ`.

**Vì sao lưu theo 0,1 km thay vì số thực:** số thực (float) có sai số biểu diễn nhị phân (0.1 + 0.2 ≠ 0.3), cộng/nhân nhiều lần dễ lệch khi so sánh ngưỡng và làm tròn tiền; lưu số nguyên tenths thì mọi phép tính chính xác tuyệt đối, tiền là số nguyên đồng.

## 5. Thêm bậc mới; Big-O

**Khi thêm một bậc mới vào bảng cước:**
- Chỉ cần sửa dữ liệu: thêm ngưỡng vào `LIMITS` và thêm đơn giá tương ứng cho từng loại xe trong `RATES`.
- `tier_of` dùng `bisect_left(LIMITS, tenths)` nên tự động đúng theo danh sách ngưỡng mới; `fare` lặp theo `len(rates)` nên tự tính bậc mới; `show_table` in theo LIMITS/RATES. Không phải sửa logic.
- So với chuỗi `if … elif`: phải sửa cả chuỗi điều kiện (thêm nhánh, sửa dấu so sánh) và đơn giá ở nhiều chỗ, dễ sai (như lỗi đúng 10 km bị tính sang bậc 3).

**Big-O tra bậc:** `bisect_left` trên danh sách k ngưỡng → **O(log k)** (với `LIMITS` 3 phần tử là tối đa 2 phép so sánh, hằng số). `fare` duyệt qua các bậc → O(k). `parse_km` O(độ dài chuỗi). `many_trips` với n chuyến → O(n × k) (k = 4 hằng số → O(n)).
