# Phân tích lỗi: số dư tiết kiệm online

## 1. Chạy tay balance_after(10000000, 6, 3)

| Tầng (years) | Giá trị trả về | Lãi được tính trên |
|---|---|---|
| 1 | 10600000 | `principal` (10.000.000) |
| 2 | 11200000 | `principal` (10.000.000) |
| 3 | 11800000 | `principal` (10.000.000) |

Vì sao năm 1 vẫn đúng: Vì ở năm 1, số dư đầu năm chính bằng số tiền gửi ban đầu (`principal`), nên tính lãi trên `principal` cho kết quả giống với lãi kép.

## 2. Phần ghép đúng

Ở năm thứ `years`, lãi phải được tính trên số dư cuối năm `years - 1` (tức là `prev = balance_after(principal, rate, years - 1)`), rồi cộng vào `prev`:

```python
prev = balance_after(principal, rate, years - 1)
return prev + prev * rate // 100
```

Kiểm tra lại với 3 năm (`principal = 10000000, rate = 6`):
- Năm 0: `10000000`
- Năm 1: `10000000 + 10000000 * 6 // 100 = 10600000`
- Năm 2: `10600000 + 10600000 * 6 // 100 = 11236000`
- Năm 3: `11236000 + 11236000 * 6 // 100 = 11910160`

## 3. years = 0 và cơ sở đúng

Với `years = 0`, mã hiện tại không khớp `years == 1`, nên đi vào nhánh đệ quy gọi `balance_after(principal, rate, -1)`, rồi `-2`, `-3`... mãi về phía số âm cho tới khi gặp `RecursionError`.

Sửa trường hợp cơ sở thành `years == 0` (đầu vào hợp lệ nhỏ nhất):

```python
if years == 0:
    return principal
```

## 4. Chạy tay history(10000000, 6, 2)

- `history(10000000, 6, 0)` trả về `[10000000]`.
- `history(10000000, 6, 1)` gọi `[10000000].append(...)`: phương thức `list.append()` sửa list tại chỗ và **trả về `None`**, nên tầng `years = 1` trả về `None`.
- `history(10000000, 6, 2)` gọi `None.append(...)`, gây ra `AttributeError: 'NoneType' object has no attribute 'append'` tại tầng `years = 2`.

## 5. history sau khi sửa; số lời gọi

Sửa `history` bằng cách lưu kết quả đệ quy vào biến `res`, thêm phần tử mới vào `res` rồi `return res`:

```python
def history(principal, rate, years):
    if years == 0:
        return [principal]
    res = history(principal, rate, years - 1)
    prev = res[-1]
    res.append(prev + prev * rate // 100)
    return res
```

Nếu ở mỗi tầng lại gọi `balance_after(principal, rate, years)`, thì với `years = n`, `history` gọi đệ quy `n` lần, và mỗi tầng `k` (từ `1` đến `n`) lại gọi `balance_after` mất `k + 1` lời gọi, tổng cộng tốn `O(n^2)` lời gọi (cụ thể: `n + 1 + n(n + 3)/2` lời gọi).

Cách chỉ cần `n` lời gọi đệ quy (tổng `n + 1` lần gọi hàm `history` tính cả `years = 0`): tận dụng luôn số dư cuối năm trước đã có ở cuối list `res[-1]` để tính số dư năm hiện tại như đoạn mã trên, không cần gọi lại `balance_after`.

## 6. Làm tròn từng năm và làm tròn ở cuối

Quy định của ngân hàng là chốt lãi và làm tròn xuống tới đồng ngay cuối mỗi năm rồi mới nhập gốc cho năm tiếp theo. Nếu tính bằng số thực hoặc cộng dồn phần lẻ rồi mới làm tròn ở cuối thì phần lẻ bị bỏ đi ở các năm trước vẫn tiếp tục sinh lãi, dẫn đến sai số (cao hơn thực tế).

Ví dụ bộ `(999, 7, 2)`:

| Số tiền | Lãi suất | Số năm | Làm tròn từng năm | Làm tròn ở cuối |
|---|---|---|---|---|
| 999 | 7% | 2 | 1142 | 1143 |

- Làm tròn từng năm: Năm 1 được `999 + 999 * 7 // 100 = 999 + 69 = 1068`; Năm 2 được `1068 + 1068 * 7 // 100 = 1068 + 74 = 1142`.
- Làm tròn ở cuối: `999 * (1.07 ** 2) = 1143.7551` -> làm tròn xuống được `1143`.
