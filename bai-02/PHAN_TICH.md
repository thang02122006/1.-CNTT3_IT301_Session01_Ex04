# Phân tích lỗi: báo cáo bảng giá

## 1. Dòng lệnh làm đổi thứ tự niêm yết; cách sửa; bộ nhớ phụ

- Dòng lệnh làm đổi thứ tự niêm yết trong top_prices là prices.sort(reverse=True) (dòng 7 trong mã gốc), vì phương thức list.sort() sắp xếp tại chỗ (in-place) trực tiếp lên danh sách prices.
- Bộ nhớ phụ sau khi sửa là O(n), vì sorted(prices, reverse=True) tạo một danh sách mới gồm đủ n phần tử ngoài dữ liệu đầu vào (và lát cắt ranked[:k] dài tối đa k <= n).

Cách sửa bằng sorted() để tạo bản sao đã sắp xếp, giữ nguyên thứ tự của prices:

    def top_prices(prices, k):
        ranked = sorted(prices, reverse=True)
        return ranked[:k]

## 2. Chuyện gì xảy ra với ranked = prices.sort(reverse=True)

- Chương trình sẽ báo lỗi TypeError: 'NoneType' object is not subscriptable ở dòng return ranked[:k], đồng thời danh sách gốc prices vẫn bị đảo thứ tự.
- Vì sao: list.sort() sắp xếp trực tiếp lên prices và luôn trả về None. Vì vậy ranked nhận giá trị None, và Python không cho phép cắt lát None[:k].

## 3. Bản sao trong average_price

- Với gian hàng 100.000 sản phẩm, dòng copy = prices[:] tạo thêm một danh sách mới gồm 100.000 phần tử.
- Hàm không cần bản sao này, vì average_price chỉ đọc lần lượt từng giá trị trong prices để tính tổng mà không thay đổi nội dung danh sách.
- Bộ nhớ phụ:
  - Trước khi sửa: O(n) (do tạo danh sách copy có n phần tử).
  - Sau khi sửa: O(1) (chỉ dùng vài biến đơn total, p, không tạo thêm danh sách mới).

## 4. ZeroDivisionError và cách sửa

- Khi gọi average_price([]), danh sách rỗng nên len(copy) (hoặc len(prices)) bằng 0. Biểu thức total / len(copy) thực hiện phép chia cho 0, gây lỗi ZeroDivisionError: division by zero.

Cách sửa: kiểm tra danh sách rỗng ngay đầu hàm và trả về None trước khi tính tổng và chia:

    def average_price(prices):
        if not prices:
            return None
        total = 0
        for p in prices:
            total += p
        return total / len(prices)

## 5. discounted = prices có tạo list mới không; lệnh làm giảm giá niêm yết

- Không. Sau lệnh discounted = prices, discounted và prices không phải hai list khác nhau mà là hai tên cùng trỏ tới một đối tượng list duy nhất trong bộ nhớ.
- Lệnh làm giá niêm yết bị giảm là dòng gán trong vòng lặp: discounted[i] = discounted[i] * (100 - percent) // 100. Vì discounted và prices là cùng một list, sửa phần tử qua discounted[i] cũng làm thay đổi trực tiếp prices[i].

## 6. Cách viết cheapest_after_discount với bộ nhớ phụ O(1)

Cách viết lại không sửa prices và chỉ dùng bộ nhớ phụ O(1):

    def cheapest_after_discount(prices, percent):
        if not prices:
            return None
        cheapest = min(prices)
        return cheapest * (100 - percent) // 100

- Vì sao không cần tạo list giá sau giảm:
  - Hàm chỉ cần trả về một số duy nhất (mức giá thấp nhất sau khi giảm), không cần lưu toàn bộ danh sách giá sau giảm của các sản phẩm.
  - Mọi sản phẩm đều giảm cùng một tỉ lệ percent% (0 <= percent <= 100), nên sản phẩm có giá niêm yết nhỏ nhất cũng có giá sau giảm nhỏ nhất. Ta chỉ cần tìm min(prices) bằng một lần duyệt với bộ nhớ phụ O(1) rồi tính giá sau giảm một lần duy nhất.

## 7. Bảng độ phức tạp sau khi sửa

| Hàm | Thời gian | Bộ nhớ phụ |
|---|---|---|
| top_prices | O(n log n) | O(n) |
| average_price | O(n) | O(1) |
| cheapest_after_discount | O(n) | O(1) |
