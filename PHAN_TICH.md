# Phân tích lỗi xếp giá vé bằng Merge sort

## 1. Cây chia của mã hiện tại

```text
[290, 250, 310, 250, 275, 330, 265]  mid=3  bỏ 250
├── trái [290, 250, 310]            mid=1  bỏ 250
│   ├── trái [290]                 cơ sở
│   └── phải [310]                 cơ sở
└── phải [275, 330, 265]            mid=1  bỏ 330
    ├── trái [275]                 cơ sở
    └── phải [265]                 cơ sở
```

## 2. Lỗi làm mất phần tử

Dòng `right = merge_sort(a[mid + 1:])` bỏ qua chính phần tử có chỉ số `mid`. Nửa trái `a[:mid]` cũng kết thúc trước chỉ số này. Việc chia thiếu phần tử trái với bước B3 và khiến kết quả còn `[265, 275, 290, 310]`. List một phần tử trả về ngay ở trường hợp cơ sở, trước khi chia.

## 3. Lỗi với tuyến chưa mở bán

| Lần gọi | len(a) | mid | Nửa trái | Nửa phải theo lát cắt |
|---:|---:|---:|---|---|
| 1 | 0 | 0 | `[]` | `[]` |
| 2 | 0 | 0 | `[]` | `[]` |
| 3 | 0 | 0 | `[]` | `[]` |

Điều kiện cơ sở bỏ sót list rỗng. Lời gọi nửa trái nhận lại list rỗng và không tiến về cơ sở. Python gọi nửa trái trước nên trong tình huống này chưa gọi nửa phải và chưa đến bước trộn. Hai câu hỏi có câu trả lời “không” là “cơ sở đúng?” và “mỗi lời gọi tiến về cơ sở?”.

## 4. Đầu vào khác gây lỗi đệ quy

Với `[310, 250]`, `mid = 1`. Nửa trái `[310]` trả về ngay. Nửa phải `a[2:]` rỗng và gây cùng lỗi đệ quy. List dài hơn cũng gặp lỗi nếu cây chia của nó sinh ra một list hai phần tử.

## 5. Cây chia và các lần trộn sau khi sửa

```text
[290, 250, 310, 250, 275, 330, 265]  mid=3
├── trái [290, 250, 310]            mid=1
│   ├── trái [290]                 cơ sở
│   └── phải [250, 310]             mid=1
│       ├── trái [250]             cơ sở
│       └── phải [310]             cơ sở
└── phải [250, 275, 330, 265]       mid=2
    ├── trái [250, 275]            mid=1
    │   ├── trái [250]             cơ sở
    │   └── phải [275]             cơ sở
    └── phải [330, 265]            mid=1
        ├── trái [330]             cơ sở
        └── phải [265]             cơ sở
```

| Trái đã xếp | Phải đã xếp | Sau khi trộn | Số lần so giá |
|---|---|---|---:|
| `[250]` | `[310]` | `[250, 310]` | 1 |
| `[290]` | `[250, 310]` | `[250, 290, 310]` | 2 |
| `[250]` | `[275]` | `[250, 275]` | 1 |
| `[330]` | `[265]` | `[265, 330]` | 1 |
| `[250, 275]` | `[265, 330]` | `[250, 265, 275, 330]` | 3 |
| `[250, 290, 310]` | `[250, 265, 275, 330]` | `[250, 250, 265, 275, 290, 310, 330]` | 6 |

Tổng cộng **14 phép so sánh giá**. Khi một nửa đã hết, hàm nối các giá còn lại mà không cần so sánh thêm.

## 6. Vì sao trả a[:]

Cắt `a[:]` tạo list mới ngay cả với list rỗng hoặc có một phần tử. Nếu trả thẳng `a`, việc sửa kết quả cũng làm thay đổi đầu vào.

```python
a = [300]
same_list = a
new_list = a[:]
new_list.append(400)
assert a == [300]
same_list.append(500)
assert a == [300, 500]
```

## 7. Độ sâu đệ quy

Nhánh dài nhất liên tục đi vào nửa có `ceil(n / 2)` phần tử. Với `n ≥ 1`, số lần đi xuống là `ceil(log2(n))`. Số khung gọi `merge_sort` đồng thời tính cả gốc lớn hơn số này một đơn vị.

| Số giá | Số lần đi xuống | Số khung gọi tính cả gốc |
|---:|---:|---:|
| 7 | 3 | 4 |
| 4.000 | 12 | 13 |

## 8. Bộ dữ liệu thử

| Dữ liệu | Kết quả mong đợi | Kết quả thực tế |
|---|---|---|
| `[]` | `[]` | `[]` |
| `[300]` | `[300]` | `[300]` |
| `[310, 250]` | `[250, 310]` | `[250, 310]` |
| `[290, 250, 250, 265]` | `[250, 250, 265, 290]` | `[250, 250, 265, 290]` |

Cả bốn lần chạy trả list mới và giữ nguyên đầu vào. Demo in đủ 7 chuyến, giá thấp nhất 250 và list rỗng khi chưa mở bán. Bộ kiểm thử đi kèm đạt **5/5**.
