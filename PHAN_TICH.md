# PHÂN TÍCH LỖI – GIAO DỊCH LỚN NHẤT THÁNG

## 1. Phân tích trường hợp cơ sở

Hàm cũ chỉ kiểm tra danh sách có đúng 1 phần tử, không kiểm tra danh sách rỗng.

Khi gọi `largest([])`, chương trình truy cập `transactions[0]` nên gây lỗi `IndexError`.

Cách sửa:
- Danh sách rỗng: trả về `None`.
- Danh sách có 1 phần tử: trả về chính phần tử đó.

## 2. Cây lời gọi đệ quy

### Với list tăng dần [1, 2, 3]

```text
largest([1, 2, 3])
├── largest([2, 3])
│   ├── largest([3])
│   └── largest([3])
└── largest([2, 3])
    ├── largest([3])
    └── largest([3])
```

Tổng số lời gọi: 7.

### Với list giảm dần [3, 2, 1]

```text
largest([3, 2, 1])
└── largest([2, 1])
    └── largest([1])
```

Tổng số lời gọi: 3.

Giải thích: Với list tăng dần, phần tử đầu luôn nhỏ hơn phần tử lớn nhất còn lại. Điều kiện sai nên hàm phải gọi đệ quy lần thứ hai.

Với list giảm dần, phần tử đầu luôn lớn hơn phần còn lại nên chỉ gọi đệ quy một lần.

## 3. Đếm số lời gọi đệ quy

Với list tăng dần, mỗi tầng tạo ra hai lời gọi đệ quy.

| Độ dài list | Số lời gọi |
|---|---:|
| 10 | 1.023 |
| 15 | 32.767 |
| 20 | 1.048.575 |

Công thức: T(n) = 2T(n-1) + 1.

Số lời gọi tăng theo cấp số mũ O(2ⁿ), khiến chương trình chạy chậm khi danh sách tăng dần.

## 4. Sửa phần ghép kết quả

Hàm cũ gọi `largest(transactions[1:])` hai lần.

Cách sửa: Gọi đệ quy một lần, lưu kết quả vào biến `rest_largest`, sau đó sử dụng lại để so sánh.

Sau khi sửa, mỗi tầng chỉ gọi một lần.

- Số lời gọi: n (với danh sách không rỗng).
- Độ phức tạp thời gian nếu tính cả thao tác cắt list: O(n²).
- Nếu không tính chi phí cắt list: O(n).

## 5. Phân tích thao tác cắt list

Mỗi lần gọi `transactions[1:]` tạo một list mới và sao chép các phần tử còn lại.

Với list dài n, số phần tử được sao chép là:

(n-1) + (n-2) + ... + 1 + 0

= n(n-1)/2.

Độ phức tạp: O(n²).

Với vài trăm giao dịch, lượng dữ liệu sao chép vẫn nhỏ và chương trình chạy nhanh. Tuy nhiên, nếu dữ liệu tăng lớn, có thể tối ưu bằng cách sử dụng chỉ số thay vì cắt list.

## 6. Các bộ dữ liệu kiểm thử

| Dữ liệu đầu vào | Kết quả mong đợi |
|---|---:|
| [] | None |
| [75000] | 75000 |
| [10000, 20000, 30000] | 30000 |
| [50000, 90000, 90000, 20000] | 90000 |

## 7. Kết luận

Nguyên nhân chính là thiếu trường hợp cơ sở cho danh sách rỗng và gọi đệ quy hai lần trong cùng một tầng.

Sau khi sửa:
- Xử lý được danh sách rỗng.
- Chỉ gọi đệ quy một lần mỗi tầng.
- Không thay đổi danh sách đầu vào.
- Chương trình xử lý tốt danh sách tăng dần và giảm dần.
