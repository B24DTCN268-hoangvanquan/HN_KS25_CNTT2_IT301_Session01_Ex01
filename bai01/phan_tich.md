1. Các giá trị của i với danh sách 4 đơn; đơn không bao giờ được xét
- Với `today` có `4` đơn (`len(orders) = 4`), điều kiện `i < 3` cho `i` chạy các giá trị `0, 1, 2`.
- Đơn ở chỉ số `3` (`DH1004`) không bao giờ được xét.

2. Bảng chạy tay lần tra DH0903

| Lượt | i | checked | Đơn đang xét | Ghi chú |
| :--- | :--- | :--- | :--- | :--- |
| 1 | `0` | `1` | `DH1001` (`Đang giao`) | Không khớp `DH0903`, `i` tăng thành `1` |
| 2 | `1` | `1` | `DH0902` (`Đã hủy`) | Gặp `continue` -> bỏ qua `i += 1`, `i` giữ nguyên `1` |
| 3 | `1` | `1` | `DH0902` (`Đã hủy`) | `i` không đổi (`1`), vòng lặp lặp lại vô hạn |

Vì sao vòng lặp không dừng: Từ lượt 2 trở đi `i` luôn bằng `1` do lệnh `continue` bỏ qua `i += 1`, nên điều kiện `1 < 2` mãi đúng.

3. Dòng lệnh bỏ qua i += 1 và cách viết lại thân vòng lặp
- Dòng `continue` làm bỏ qua `i += 1`.
- Viết lại thân vòng lặp:
  
  while i < len(orders):
      checked += 1
      if orders[i]["status"] != "Đã hủy" and orders[i]["code"] == code:
          return i, checked
      i += 1