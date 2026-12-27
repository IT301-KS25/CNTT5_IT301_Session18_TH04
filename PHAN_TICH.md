# Phân tích và thiết kế: Viettel Post Manifest CLI

## 1. Input / Output

| Chức năng | Input | Output |
|---|---|---|
| 1. Xem bưu cục | không | mỗi bưu cục: số thứ tự, tên, số bưu phẩm |
| 2. Nhận bưu phẩm | số bưu cục, mã, giờ | thêm vào cuối bưu cục và báo đã nhận, hoặc báo lỗi |
| 3. Bảng kê chung | danh sách các bưu cục | các dòng giờ, mã; tổng bưu phẩm và số phép so sánh |
| 4. Khung giờ | giờ bắt đầu, giờ kết thúc | các bưu phẩm trong khung (tính hai đầu), hoặc câu báo không có |
| 5. Thoát | không | kết thúc chương trình |

| Bẫy | Input | Output |
|---|---|---|
| 1. Cùng giờ | VP1001 và VP1002 cùng 07:10 | VP1001 trước |
| 2. Rỗng / một bưu cục | [] hoặc toàn bưu cục rỗng; một bưu cục | ([], 0); list mới, 0 phép so sánh |
| 3. Không sửa dữ liệu | in bảng kê | list của từng bưu cục giữ nguyên |
| 4. Nhiều lỗi cùng lúc | bưu cục, mã, giờ đều sai | chỉ báo lỗi bưu cục |
| 5. Dữ liệu lớn | 20 bưu cục, 40.000 bưu phẩm | xong trong 3 giây, không dùng sort/sorted |

## 2. Luồng chương trình

1. Tạo dữ liệu bằng make_offices().
2. Lặp: in menu, đọc lựa chọn.
3. Gọi hàm nghiệp vụ tương ứng và in kết quả.
4. Gặp ValueError thì in "Lỗi: ..." rồi quay lại menu.
5. Chọn 5 thì thoát.

Thứ tự kiểm tra khi nhận bưu phẩm: số bưu cục, dạng mã, mã trùng, dạng giờ, giờ so với bưu phẩm cuối.

## 3. Giải thuật merge_all

1. result = [], total = 0.
2. Với từng bưu cục theo thứ tự: trộn result (bên trái) với list bưu cục (bên phải).
3. Khi trộn: còn phần tử ở cả hai bên thì so sánh giờ ở hai đầu, total tăng 1; giờ trái <= giờ phải thì lấy trái, ngược lại lấy phải.
4. Một bên hết thì chép phần còn lại của bên kia.
5. Trả (result, total).

```mermaid
flowchart TD
    A([Bắt đầu]) --> B[result = rỗng, total = 0]
    B --> C{Còn bưu cục?}
    C -- Không --> Z([Trả result, total])
    C -- Có --> D[left = result, right = list bưu cục, new = rỗng]
    D --> E{left và right đều còn?}
    E -- Có --> F[total = total + 1]
    F --> G{giờ left <= giờ right?}
    G -- Đúng --> H[Lấy đầu left vào new]
    G -- Sai --> I[Lấy đầu right vào new]
    H --> E
    I --> E
    E -- Không --> J[Chép phần còn lại vào new]
    J --> K[result = new]
    K --> C
```

### Chạy tay trên dữ liệu mẫu

| Bưu cục trộn | Kết quả sau khi trộn (giờ, 4 số cuối mã) | So sánh thêm | Tổng |
|---|---|---|---|
| Cầu Giấy | 07:10 1001, 08:40 1004, 10:05 1007 | 0 | 0 |
| Hà Đông | 07:10 1001, 07:10 1002, 08:40 1004, 09:00 1005, 10:05 1007 | 4 | 4 |
| Long Biên | 06:55 1003, 07:10 1001, 07:10 1002, 08:40 1004, 08:40 1006, 09:00 1005, 10:05 1007, 11:30 1008 | 7 | 11 |

## 4. Vì sao đúng quy định cùng giờ

Bưu cục đứng trước đã được trộn vào result trước, nên khi trộn bưu cục sau, chúng nằm ở bên left. Điều kiện <= lấy left khi cùng giờ, vì vậy bưu cục đứng trước đi trước. Nếu dùng < thì bên right sẽ được lấy trước, sai quy định. Các bưu phẩm cùng giờ trong một bưu cục cũng giữ nguyên thứ tự.

## 5. Chi phí

Sau khi trộn bưu cục thứ i, result có i·m phần tử, tất cả đều vừa được chép. Tổng số phần tử được chép:

m + 2m + ... + km = m·k(k+1)/2, cỡ k²·m/2.

Cách tốn ít hơn: trộn theo từng cặp bưu cục liền kề (1 với 2, 3 với 4, ...), rồi trộn các kết quả theo cặp đến khi còn một list. Mỗi vòng chép tối đa k·m phần tử, có khoảng log2(k) vòng, nên tổng cỡ k·m·log2(k). Giữ đúng thứ tự trái, phải thì quy định cùng giờ vẫn đúng.

Với k = 20, m = 2000: trộn lần lượt chép 420.000 phần tử, trộn theo cặp chép không quá 200.000.