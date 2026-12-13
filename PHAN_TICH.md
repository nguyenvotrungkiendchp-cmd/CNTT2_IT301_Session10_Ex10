# phân tích và thiết kế kiểm tra thẻ định dạng
## 1 input / output
| hàm | đầu vào (kiểu dữ liệu) | trả về khi hợp lệ | trả về trong các bẫy |
| `check_tags` | `text` (`str`) | `None` | bẫy 1 trả về `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` bẫy 2 trả về `Thẻ </u> ở vị trí 12 không có thẻ mở` bẫy 3 trả về `Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` hoặc `Thẻ <i> ở vị trí 8 chưa đóng` bẫy 4 và bẫy 5 trả về `None` |
| `review_message` | `text` (`str`) | `Hợp lệ (k thẻ).` với `k` là tổng số thẻ kể cả thẻ tự đóng | bẫy 1 đến 3 trả về `Từ chối: ` ghép với dòng lỗi của `check_tags` bẫy 4 và bẫy 5 trả về `Hợp lệ (k thẻ).` |
## 2 ngăn xếp lưu gì và chạy tay
ngăn xếp lưu cặp `(vị trí; tên thẻ chữ thường)` của từng thẻ mở để khi gặp lỗi không khớp hoặc chưa đóng thì in ra đúng vị trí và tên thẻ mở bằng chữ thường
chạy tay chuỗi `<b>Giảm <i>50%</b></i>`
| thẻ (vị trí) | ngăn xếp sau thẻ |
| `<b>` (0) | `[(0; 'b')]` |
| `<i>` (8) | `[(0; 'b'); (8; 'i')]` |
| `</b>` (14) | lấy `(8; 'i')` ra thấy `'b'` khác `'i'` nên báo lỗi `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` và dừng ngay |
## 3 ba kiểu sai và ba thông báo
so với kiểm tra dấu ngoặc ở lesson 02 thì ba kiểu sai tương ứng như sau
- đóng không khớp mở giống `([)]` tương ứng với `Thẻ <đóng> ở vị trí x không khớp với <mở> ở vị trí y`
- gặp thẻ đóng khi ngăn xếp rỗng giống `())` tương ứng với `Thẻ <đóng> ở vị trí x không có thẻ mở`
- duyệt hết chuỗi mà ngăn xếp vẫn còn phần tử giống `((` tương ứng với `Thẻ <mở> ở vị trí y chưa đóng`
## 4 thẻ chưa đóng báo thẻ nào
khi còn nhiều thẻ chưa đóng thì nên báo thẻ mở sau cùng nằm trên đỉnh ngăn xếp vì đó là thẻ nằm trong cùng gần chỗ kết thúc nhất nên người bán phải đóng thẻ đó trước rồi mới đóng tiếp các thẻ mở bên ngoài theo đúng thứ tự
## 5 phản biện cách đếm số thẻ
cách chỉ đếm số thẻ mở và số thẻ đóng theo từng tên sẽ sai với mô tả `<b><i></b></i>` hoặc `</b><b>` vì số lượng mở và đóng của mỗi thẻ đều bằng nhau nhưng chúng lồng sai thứ tự hoặc đóng trước khi mở
## 6 mở rộng khi cho phép thuộc tính trong thẻ
nếu sau này cho phép thuộc tính như `<a href=...>` thì phải sửa hàm `find_tags` để nhận dạng thẻ có thuộc tính và tách riêng tên thẻ trước khoảng trắng đầu tiên còn phần logic ngăn xếp trong `check_tags` và `review_message` thì giữ nguyên
## 7 bộ dữ liệu thử
| mô tả | kết quả mong đợi | kết quả chạy thật |
| `<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>` | `Hợp lệ (7 thẻ).` | `Hợp lệ (7 thẻ).` |
| `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `Giá < 100k, </u>bảo hành 12 tháng` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `<b>Hàng <i>mới` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` | `Từ chối: Thẻ <i> ở vị trí 8 chưa đóng` |
| `<B>Hàng chính hãng</b><br/>` | `Hợp lệ (3 thẻ).` | `Hợp lệ (3 thẻ).` |
| `"<b>" * 20000 + "x" + "</b>" * 20000` | `Hợp lệ (40000 thẻ).` | `Hợp lệ (40000 thẻ).` |
## 8 độ phức tạp
- thời gian `O(n + t)` với `n` là độ dài mô tả và `t` là số thẻ vì `find_tags` duyệt qua `n` ký tự một lần mất `O(n)` và vòng lặp kiểm tra duyệt qua `t` thẻ với mỗi thao tác đẩy và lấy ngăn xếp mất `O(1)`
- bộ nhớ phụ `O(t)` để lưu danh sách thẻ từ `find_tags` và ngăn xếp chứa tối đa `t` thẻ mở khi lồng sâu
