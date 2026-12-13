# Phân tích và thiết kế: kiểm tra thẻ định dạng

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `check_tags` | `text: str` | `None` nếu mọi thẻ mở, đóng đúng cặp và đúng thứ tự lồng (không phân biệt hoa thường) | - Lồng sai thứ tự (Bẫy 1): `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8`<br>- Thẻ đóng không có thẻ mở (Bẫy 2): `Thẻ </u> ở vị trí 12 không có thẻ mở`<br>- Thẻ chưa đóng (Bẫy 3): `Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` hoặc `Thẻ <i> ở vị trí 8 chưa đóng`<br>- Thẻ tự đóng/hoa thường (Bẫy 4) & lồng sâu 20.000 thẻ (Bẫy 5): trả `None` an toàn |
| `review_message` | `text: str` | `Hợp lệ (<số thẻ> thẻ).` (đếm mọi thẻ tách được kể cả thẻ tự đóng) | - Hợp lệ có 0 thẻ hoặc thẻ tự đóng/hoa thường (Bẫy 4): `Hợp lệ (0 thẻ).` hoặc `Hợp lệ (2 thẻ).`<br>- Có lỗi ở bất kỳ bẫy nào: `Từ chối: <dòng lỗi từ check_tags>` |

## 2. Ngăn xếp lưu gì; chạy tay

Ngăn xếp lưu mỗi thẻ mở chưa đóng dưới dạng bộ `(ten_thuong, pos)` với `ten_thuong` là tên thẻ viết thường (`lower()`) và `pos` là vị trí dấu `<` trong `text` (riêng thẻ tự đóng `<ten/>` không đẩy vào ngăn xếp).

Chạy tay trên `<b>Giảm <i>50%</b></i>`:

| Thẻ (vị trí) | Ngăn xếp sau thẻ |
|---|---|
| `<b>` (0) | `[('b', 0)]` |
| `<i>` (8) | `[('b', 0), ('i', 8)]` |
| `</b>` (14) | Đỉnh ngăn xếp là `('i', 8) != 'b'`, dừng và trả về lỗi: `Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |

## 3. Ba kiểu sai và ba thông báo

Giống kiểm tra dấu ngoặc ở Lesson 02 nhưng áp dụng cho thẻ mở/đóng theo tên (không phân biệt hoa thường): gặp thẻ đóng không khớp đỉnh ngăn xếp tương ứng ngoặc đóng sai loại/thứ tự (`Thẻ <đóng> ở vị trí <p> không khớp với <mở> ở vị trí <q>`); gặp thẻ đóng khi ngăn xếp rỗng tương ứng ngoặc đóng thừa (`Thẻ <đóng> ở vị trí <p> không có thẻ mở`); duyệt hết chuỗi mà ngăn xếp còn thẻ mở tương ứng ngoặc mở chưa đóng (`Thẻ <mở> ở vị trí <q> chưa đóng`).

## 4. Thẻ chưa đóng: báo thẻ nào

Khi kết thúc duyệt mà ngăn xếp vẫn còn thẻ mở, đỉnh ngăn xếp (phần tử push vào sau cùng theo nguyên tắc LIFO) chính là thẻ mở muộn nhất chưa được đóng — tức là phạm vi lồng trong cùng gần điểm kết thúc nhất (hoặc bị ngắt ngang trước khi thẻ mở ngoài cùng kịp đóng). Báo thẻ mở sau cùng giúp người bán sửa đúng điểm đứt gãy gần nhất thay vì chỉ điểm thẻ mở sớm ở tận đầu mô tả.

Cách đếm tổng số thẻ mở và số thẻ đóng của từng tên rồi so sánh bằng nhau sẽ sai trên mô tả `<b>Giảm <i>50%</b></i>`: mỗi tên `b` và `i` đều có 1 thẻ mở và 1 thẻ đóng (số lượng bằng nhau), nhưng thứ tự lồng chéo nhau (`<b>...<i>...</b>...</i>`) là sai định dạng.

Nếu sau này cho phép thuộc tính trong thẻ (ví dụ `<a href=...>`): cần cập nhật phần tách/nhận diện tên thẻ và thuộc tính (ở `find_tags` hoặc bước phân tích thẻ) để lấy đúng tên thẻ cốt lõi, còn logic ngăn xếp LIFO kiểm tra khớp tên thẻ, vị trí lỗi và định dạng thông báo vẫn giữ nguyên.

## 5. Bộ dữ liệu thử

| Mô tả | Kết quả mong đợi | Kết quả chạy thật |
|---|---|---|
| `<b>Tai nghe</b> <i>chống ồn</i><br/>Pin <b>30 giờ</b>` | `Hợp lệ (7 thẻ).` | `Hợp lệ (7 thẻ).` |
| `<b>Giảm <i>50%</b></i>` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` | `Từ chối: Thẻ </b> ở vị trí 14 không khớp với <i> ở vị trí 8` |
| `Giá < 100k, </u>bảo hành 12 tháng` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` | `Từ chối: Thẻ </u> ở vị trí 12 không có thẻ mở` |
| `<ul><li>Màu đen<li>Màu trắng</ul>` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` | `Từ chối: Thẻ </ul> ở vị trí 28 không khớp với <li> ở vị trí 15` |
| `<B>Hàng chính hãng</b>` | `Hợp lệ (2 thẻ).` | `Hợp lệ (2 thẻ).` |
| `<b>` lặp 20.000 lần + `x` + `</b>` lặp 20.000 lần | `Hợp lệ (40000 thẻ).` | `Hợp lệ (40000 thẻ).` |

## 6. Độ phức tạp

Với `n` là độ dài mô tả và `t` là số thẻ tách được: `find_tags` quét qua chuỗi độ dài `n` nên thời gian là `O(n)` (và tối đa `O(t)` thẻ); vòng lặp kiểm tra ngăn xếp duyệt qua `t` thẻ với mỗi lần `append`/`pop` tốn `O(1)`, nên thời gian tổng thể của `check_tags` là `O(n + t)` (hay `O(n)` trong chuỗi độ dài `n`, và `O(t)` trên danh sách `t` thẻ). Bộ nhớ phụ của ngăn xếp trong trường hợp xấu nhất khi toàn bộ `t` thẻ đều là thẻ mở lồng nhau là `O(t)`.