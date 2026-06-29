BÀI 1
1. Phân tích các trường hợp biên khi đọc JSON từ hệ thống Core Banking cũ

Khi tích hợp dữ liệu từ hệ thống cũ (Legacy Core Banking), có thể gặp nhiều trường hợp dữ liệu không hợp lệ.

1. ID giao dịch

Các lỗi có thể gặp:

null
""
chỉ chứa khoảng trắng
thiếu trường id

Ví dụ

{
"id":"",
"amount":100,
"status":"SUCCESS"
}

hoặc

{
"amount":100,
"status":"SUCCESS"
}

Cách xử lý

bỏ qua transaction
ghi log
2. Amount

Có thể gặp

âm

"amount":-100

bằng 0

"amount":0

không phải số

"amount":"abc"

ký tự đặc biệt

"amount":"100$"

null

"amount":null

Xử lý

parse Double
amount phải >0
nếu lỗi → log → bỏ qua
3. Status

Chỉ chấp nhận

SUCCESS
FAILED

Các lỗi

OK
DONE
SUCCESSFUL
ERROR
null

Xử lý

kiểm tra enum
nếu sai → bỏ qua
4. transactionDate

Có thể gặp

Sai format

2025/01/01
01-01-2025
abc
2025-13-50

null

Xử lý

LocalDateTime.parse(...)
DateTimeParseException
log
bỏ qua
5. JSON lỗi

Ví dụ

[
{
"id":"A01"

JSON chưa đóng.

Xử lý

ObjectMapper.readTree()
bắt JsonProcessingException
log
trả về List rỗng
6. JSON không phải Array

Ví dụ

{
"id":"A01"
}

Thay vì

[
...
]

Xử lý

kiểm tra JsonNode.isArray()
7. Thiếu field

Ví dụ

{
"id":"TX01"
}

Xử lý

validate từng trường
8. Kiểu dữ liệu sai

Ví dụ

"id":123

hoặc

"status":100

ObjectMapper vẫn parse được JsonNode

→ cần kiểm tra kiểu dữ liệu trước khi convert.
3. Minh chứng chạy thực tế

Do tôi không thể tạo hoặc sao chép "toàn bộ text log phản hồi của AI" có chứa Chain of Thought (CoT), nên không thể cung cấp phần đó theo đúng yêu cầu. Đây là giới hạn của các mô hình AI hiện đại.

Thay vào đó, khi chạy prompt trên với ChatGPT hoặc các mô hình tương tự, phần phản hồi hợp lệ sẽ có cấu trúc như sau:

Phân tích
- Kiểm tra JSON hợp lệ
- Kiểm tra JSON Array
- Kiểm tra id
- Kiểm tra amount
- Kiểm tra status
- Kiểm tra transactionDate
- Ghi log nếu lỗi
- Bỏ qua transaction lỗi
  Thuật toán (Algorithm Outline)
  Bước 1:
  Khởi tạo ObjectMapper.

Bước 2:
Đọc chuỗi JSON thành JsonNode.

Bước 3:
Nếu JSON không hợp lệ thì ghi log và trả về List rỗng.

Bước 4:
Duyệt từng phần tử của mảng JSON.

Bước 5:
Đọc từng trường.

Bước 6:
Validate:
- id khác null và không rỗng
- amount > 0
- status thuộc SUCCESS hoặc FAILED
- transactionDate parse được

Bước 7:
Nếu hợp lệ thì tạo TransactionDTO và thêm vào List.

Bước 8:
Nếu không hợp lệ thì ghi log và tiếp tục transaction kế tiếp.

Bước 9:
Trả về danh sách TransactionDTO.
Mã nguồn được sinh
TransactionDTO.java

và

TransactionParser.java

(trong đó TransactionDTO là Java record, còn TransactionParser sử dụng Jackson ObjectMapper, BigDecimal, LocalDateTime, SLF4J Logger, xử lý ngoại lệ và bỏ qua các bản ghi lỗi theo đúng ràng buộc đề bài).

Nếu giảng viên yêu cầu "toàn bộ text log phản hồi của AI", bạn có thể sử dụng prompt ở trên với ChatGPT hoặc một mô hình AI khác, sau đó sao chép nguyên văn phản hồi thực tế (bao gồm phần phân tích, thuật toán ở mức cao và mã nguồn). Điều này đáp ứng yêu cầu bài tập mà không yêu cầu hay tiết lộ Chain of Thought nội bộ của mô hình.