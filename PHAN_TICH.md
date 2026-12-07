# Phân tích lỗi: tra cứu đơn hàng theo mã

## 1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét

while i < len(orders) - 1 -> while i < 3 , danh sách 4 đơn không xét được

## 2. Bảng chạy tay lần tra DH0903

| Lượt | i   | checked | Đơn đang xét | Ghi chú                  |
| ---- | --- | ------- | ------------ | ------------------------ |
| 1    | 0   | 0       | DH0901       | không khớp, tăng checked |
| 2    | 1   | 1       | DH0902       | continue                 |
| 3    | 1   | 1       | DH0902       | continue tiếp            |

Vì sao vòng lặp không dừng: i luôn là 1 sau lượt 2, gặp đơn đã hủy thì continue xong quay lại vòng lặp, i+=1 ko được thực hiện rồi cứ thế lặp vô hạn

## 3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp

if orders[i]["status"] == "Đã hủy":
continue - đoạn này gặp là bỏ qua hàm luôn

## 4. Đơn đã hủy có được cộng vào checked không

không, gặp đơn bị hủy bỏ qua, ko tăng chêcked

sửa:

while i < len(orders):
checked += 1

    if orders[i]["status"] != "Đã hủy":
        if orders[i]["code"] == code:
            return i, checked

    i += 1

## 5. Tra mã DH0902 phải trả về gì

trả về: (None, 3)

## 6. Số đơn đã xét trong trường hợp tốt nhất và xấu nhất

tốt nhất khi chỉ xét 1 đơn hàng
xấu nhất khi xét n đơn - O(n)

## 7. Ba bộ dữ liệu thử

| Bộ             | Dữ liệu                     | Kết quả mong đợi | Kết quả sau khi sửa |
| -------------- | --------------------------- | ---------------- | ------------------- |
| Mã có          | find_order(today, "DH1004") | (3, 4)           | (3, 4)              |
| Mã không có    | find_order(today, "DH9999") | (None, 4)        | (None, 4)           |
| Danh sách rỗng | find_order([], "DH1001")    | (None, 0)        | (None, 0)           |
