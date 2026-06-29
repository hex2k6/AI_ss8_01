Bạn là Senior Java Developer có hơn 15 năm kinh nghiệm phát triển hệ thống Core Banking và Spring Boot.

## Bối cảnh (Context)

SecureBank đang thực hiện migration dữ liệu từ hệ thống Core Banking cũ.

Nguồn dữ liệu là một Raw JSON String.

JSON chứa danh sách transaction.

Mỗi transaction gồm

- id
- amount
- status
- transactionDate

Do dữ liệu được sinh từ hệ thống cũ nên có rất nhiều dữ liệu lỗi như:

- thiếu id
- id rỗng
- amount âm
- amount là chuỗi "abc"
- amount chứa ký tự đặc biệt
- status sai
- transactionDate sai định dạng
- thiếu field
- JSON không hợp lệ

Yêu cầu parser phải xử lý được các trường hợp trên mà không làm chương trình bị crash.

-------------------------------------------------

## Nhiệm vụ (Task)

Sinh mã nguồn Java 17 gồm:

1. Java Record

TransactionDTO

gồm

- String id
- BigDecimal amount
- String status
- LocalDateTime localDateTime

2. Class

TransactionParser

gồm phương thức

public List<TransactionDTO> parse(String rawJson)

Parser phải:

- sử dụng Jackson ObjectMapper
- đọc JSON Array
- validate từng transaction
- chỉ chấp nhận

amount > 0

status ∈ {SUCCESS, FAILED}

id không null

id không rỗng

transactionDate parse được LocalDateTime

Nếu transaction lỗi

- ghi log bằng SLF4J Logger
- bỏ qua transaction
- tiếp tục đọc các transaction còn lại

Nếu JSON lỗi

- log lỗi
- trả về List rỗng

-------------------------------------------------

## Ràng buộc kỹ thuật (Constraints)

- Java 17
- Spring Boot
- Jackson ObjectMapper
- BigDecimal
- LocalDateTime
- Không sử dụng thư viện ngoài Jackson
- Code clean
- Chia nhỏ method
- Có comment ngắn cho từng bước
- Có xử lý Exception đầy đủ
- Không để parser dừng khi gặp transaction lỗi

-------------------------------------------------

## Định dạng đầu ra (Output)

Trước khi sinh code:

1. Phân tích các trường hợp dữ liệu lỗi.

2. Mô tả thuật toán ở mức cao từng bước (Algorithm Outline), không tiết lộ suy luận nội bộ.

Sau đó sinh:

- TransactionDTO.java

- TransactionParser.java

Cuối cùng giải thích ngắn gọn luồng hoạt động của parser.