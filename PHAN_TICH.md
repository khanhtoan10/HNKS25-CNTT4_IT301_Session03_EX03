Phân tích lỗi: trò chơi "Mã may mắn"

## 1. Chạy tay reverse_code("ABC")

Mã hiện tại, đi xuống:

reverse_code("ABC") gọi tiếp reverse_code("BC").
reverse_code("BC") gọi tiếp reverse_code("C").
reverse_code("C") gọi tiếp reverse_code("").
reverse_code(""): gặp cơ sở, trả về "".

Quay lên:

reverse_code("C") trả về "C" + "" = "C".
reverse_code("BC") trả về "B" + "C" = "BC".
reverse_code("ABC") trả về "A" + "BC" = "ABC".

Kết quả không đổi vì phần ghép đặt ký tự đầu code[0] ở đầu kết quả, tức vẫn đứng đúng chỗ cũ, nên chuỗi sau khi ghép giống hệt chuỗi ban đầu.

Cách sửa phần ghép: đảo phần còn lại code[1:] rồi đặt ký tự đầu vào cuối:

python
return reverse_code(code[1:]) + code[0]

Chạy lại: reverse_code("C") = "C", reverse_code("BC") = "C" + "B" = "CB", reverse_code("ABC") = "CB" + "A" = "CBA".

## 2. Chạy tay is_symmetric("7887")

Mã hiện tại:

Lời gọi 1: chuỗi "7887". Độ dài 4, khác 1; ký tự đầu 7 bằng ký tự cuối 7 nên gọi tiếp với code[1:-1].
Lời gọi 2: chuỗi "88". Độ dài 2, khác 1; 8 bằng 8 nên gọi tiếp với code[1:-1].
Lời gọi 3: chuỗi "". Độ dài 0, khác 1 nên không gặp cơ sở; chạy tới code[0] trên chuỗi rỗng và gây IndexError.

Lời gọi gây IndexError là lời gọi 3 với chuỗi rỗng, ở dòng if code[0] != code[-1]:. Chuỗi độ dài chẵn rút dần về chuỗi rỗng, mà cơ sở hiện tại len(code) == 1 chỉ bắt chuỗi một ký tự, không bắt chuỗi rỗng.

## 3. Vì sao "121" vẫn đúng; mã độ dài lẻ thử thêm

is_symmetric("121"): lời gọi 1 chuỗi "121" có 1 bằng 1 nên gọi tiếp "2"; lời gọi 2 chuỗi "2" có độ dài 1 nên gặp cơ sở và trả về True. Chuỗi độ dài lẻ rút dần về đúng một ký tự, và cơ sở hiện tại chính là một ký tự, nên không bao giờ chạm chuỗi rỗng.

Thử thêm mã độ dài lẻ không đối xứng "12341": lời gọi 1 có 1 bằng 1 nên gọi tiếp "234"; lời gọi 2 có 2 khác 4 nên trả về False. Mã hiện tại cho False, đúng như mong đợi và không lỗi.

## 4. Cơ sở mới; kiểm tra với "", "11", "12"

Cơ sở mới bao phủ cả chuỗi rỗng và chuỗi một ký tự:

python
if len(code) <= 1:
return True

Kiểm tra:

"": độ dài 0 nên trả về True ngay (đúng, mã rỗng là đối xứng).
"11": ký tự đầu bằng ký tự cuối, gọi tiếp với "", trả về True (đúng).
"12": 1 khác 2 nên trả về False (đúng). 5. Ba câu hỏi kiểm tra sau khi sửa

reverse_code:

Cơ sở đúng: chuỗi rỗng trả về chuỗi rỗng, đảo chuỗi rỗng vẫn là rỗng.
Phần ghép đúng: đảo phần còn lại code[1:] rồi đặt ký tự đầu code[0] vào cuối.
Có tiến về cơ sở: mỗi lần code[1:] ngắn đi 1 ký tự, cuối cùng về chuỗi rỗng.

is_symmetric:

Cơ sở đúng: chuỗi rỗng và chuỗi một ký tự đều là đối xứng nên trả về True.
Phần ghép đúng: nếu ký tự đầu khác ký tự cuối thì False; nếu bằng nhau thì kết quả bằng kết quả của phần giữa code[1:-1].
Có tiến về cơ sở: mỗi lần code[1:-1] ngắn đi 2 ký tự. Chuỗi lẻ về một ký tự, chuỗi chẵn về chuỗi rỗng, cả hai đều được cơ sở bắt. 6. Số lời gọi với mã dài k ký tự; mã 5.000 ký tự
reverse_code: ngắn đi 1 ký tự mỗi lần nên có k lời gọi đệ quy, tổng cộng k + 1 lời gọi tính cả lời gọi đầu. Thời gian O(k).
is_symmetric: ngắn đi 2 ký tự mỗi lần nên tối đa khoảng k / 2 lời gọi đệ quy (mã đối xứng là trường hợp xấu nhất; gặp hai ký tự khác nhau thì dừng sớm). Thời gian O(k).

Với mã 5.000 ký tự: reverse_code cần 5.001 lời gọi lồng nhau và is_symmetric (mã đối xứng) cần khoảng 2.501 lời gọi lồng nhau. Python mặc định cho phép khoảng 1.000 lời gọi lồng nhau nên cả hai đều báo RecursionError (đã thử chạy với chuỗi 5.000 ký tự). Mã giao dịch của đề chỉ dài 1 đến 20 ký tự nên không gặp vấn đề, nhưng nếu phải xử lý chuỗi dài hơn nhiều thì nên dùng vòng lặp.

## 7. Bộ dữ liệu thử cho is_symmetric

Mã đối xứng độ dài lẻ "12321": mong đợi True. Sau khi sửa: True.
Mã đối xứng độ dài chẵn "7887": mong đợi True. Sau khi sửa: True (mã hiện tại báo IndexError).
Mã không đối xứng chỉ khác ở giữa "123421" (hai đầu bằng nhau, cặp giữa 3 khác 4): mong đợi False. Sau khi sửa: False.
Mã rỗng "": mong đợi True. Sau khi sửa: True (mã hiện tại báo IndexError).
