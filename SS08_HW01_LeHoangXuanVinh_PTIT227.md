1. Phân tích các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ
-Khi nhận dữ liệu JSON từ hệ thống cũ hoặc từ bên thứ ba, có thể gặp nhiều lỗi dữ liệu. Một TransactionParser an toàn nên xử lý các trường hợp sau:
| Trường hợp biên                     | Rủi ro                                            | Cách xử lý                                                 |
| ----------------------------------- | ------------------------------------------------- | ---------------------------------------------------------- |
| JSON null hoặc chuỗi rỗng           | Không thể parse                                   | Trả về List rỗng, ghi log cảnh báo                         |
| JSON sai cú pháp                    | JsonProcessingException                           | Bắt ngoại lệ, ghi log, không làm sập chương trình          |
| Thiếu trường id                     | Không định danh được giao dịch                    | Bỏ qua bản ghi                                             |
| id rỗng                             | Dữ liệu không hợp lệ                              | Bỏ qua bản ghi                                             |
| amount` là "abc"                    | Không chuyển được sang số                         | Ghi log lỗi, bỏ qua bản ghi                                |
| amount <= 0                         | Sai nghiệp vụ                                     | Bỏ qua bản ghi                                             |
| status khác "SUCCESS" hoặc "FAILED" | Không đúng quy tắc nghiệp vụ                      | Bỏ qua bản ghi                                             |
| Thiếu transactionDate               | Không xác định thời gian giao dịch                | Bỏ qua hoặc ghi log tùy yêu cầu                            |
| transactionDate sai định dạng       | Không parse được LocalDateTime                    | Ghi log và bỏ qua                                          |
| Một bản ghi lỗi giữa danh sách      | Có thể làm dừng toàn bộ quá trình nếu không xử lý | Chỉ bỏ qua bản ghi lỗi, tiếp tục xử lý các bản ghi còn lại |

2. Prompt tối ưu
Role:Bạn là một Senior Java Developer có kinh nghiệm xây dựng các hệ thống tài chính chịu tải lớn và xử lý dữ liệu đầu vào không tin cậy.
Goal:Hãy thiết kế class TransactionParser để đọc chuỗi JSON giao dịch và chuyển thành danh sách TransactionDTO một cách an toàn, không làm gián đoạn toàn bộ quá trình khi gặp dữ liệu lỗi.

Input:
- Một chuỗi JSON đại diện cho danh sách giao dịch.
- Mỗi giao dịch có các trường:
  - id
  - amount
  - status
  - transactionDate
- Dữ liệu có thể chứa các lỗi như:
  - thiếu id
  - amount = "abc"
  - amount <= 0
  - status không thuộc SUCCESS hoặc FAILED
  - transactionDate sai định dạng
  - bản ghi thiếu trường
  - JSON null, rỗng hoặc sai cú pháp

Output:
- Trả về List<TransactionDTO>.
- TransactionDTO phải được khai báo dưới dạng Java 17 record:

```java
public record TransactionDTO(
    String id,
    double amount,
    String status,
    LocalDateTime transactionDate
){}
```

Technical Constraints:
- Sử dụng Java 17.
- Sử dụng Jackson ObjectMapper của Spring Boot.
- Parse LocalDateTime bằng Java Time API.
- Kiểm tra dữ liệu từng bản ghi:
  - id không được null hoặc rỗng.
  - amount phải lớn hơn 0.
  - status chỉ được phép là SUCCESS hoặc FAILED.
- Nếu một bản ghi không hợp lệ:
  - ghi log lỗi bằng SLF4J
  - bỏ qua bản ghi
  - tiếp tục xử lý các bản ghi còn lại.
- Không được để một bản ghi lỗi làm hỏng toàn bộ tiến trình.
- Nếu JSON sai cú pháp, bắt JsonProcessingException và trả về danh sách rỗng.

Dry-run (CoT):
Trước khi viết code, hãy thực hiện theo trình tự:

1. Phân tích yêu cầu.

2. Phác thảo thuật toán (Pseudo Code).

3. Dry-run với dữ liệu mẫu:

[
 {
   "id":"TX01",
   "amount":100,
   "status":"SUCCESS",
   "transactionDate":"2026-06-10T08:30:00"
 },
 {
   "amount":"abc",
   "status":"SUCCESS"
 },
 {
   "id":"TX03",
   "amount":-50,
   "status":"FAILED"
 },
 {
   "id":"TX04",
   "amount":300,
   "status":"INVALID"
 },
 {
   "id":"TX05",
   "amount":500,
   "status":"SUCCESS",
   "transactionDate":"2026-06-10T10:15:00"
 }
]

Giải thích bản ghi nào được giữ lại và bản ghi nào bị loại bỏ.

Sau cùng sinh đầy đủ mã nguồn:

- TransactionDTO (record)
- TransactionParser
- Giải thích ngắn từng phần.
3. Minh chứng chạy thực tế (ví dụ log phản hồi của AI)
*Bước 1 – Phân tích
-TransactionParser phải đảm bảo:
+Parse JSON bằng ObjectMapper.
+Kiểm tra từng giao dịch.
+Không để một bản ghi lỗi làm dừng toàn bộ quá trình.
+Chỉ thêm TransactionDTO hợp lệ vào danh sách kết quả.
*Bước 2 – Phác thảo thuật toán
Pseudo Code
Khởi tạo ObjectMapper

Parse JSON thành List<Map>

Khởi tạo result = []

for từng transaction

    đọc id

    đọc amount

    đọc status

    đọc transactionDate

    nếu id null hoặc rỗng

        log lỗi

        continue

    nếu amount <=0

        log lỗi

        continue

    nếu status không thuộc SUCCESS/FAILED

        log lỗi

        continue

    parse LocalDateTime

    nếu lỗi

        log

        continue

    thêm TransactionDTO vào result

return result
*Bước 3 – Dry-run
-TX01
+id hợp lệ
+amount =100
+status SUCCESS
+giữ lại
-Record 2
+amount="abc"
 NumberFormatException
+log lỗi: bỏ qua

-Record 3
+amount=-50
+vì amount<=0 nên bỏ qua

Record 4

status=INVALID
status không hợp lệ
bỏ qua

-TX05
+hợp lệ
-giữ lại

-Kết quả cuối:
+TX01
+TX05

-TransactionDTO
public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime transactionDate
) {
}

-TransactionParser (rút gọn)
public class TransactionParser {

    private static final Logger log =
            LoggerFactory.getLogger(TransactionParser.class);

    private final ObjectMapper mapper = new ObjectMapper();

    public List<TransactionDTO> parse(String json) {

        List<TransactionDTO> result = new ArrayList<>();

        if (json == null || json.isBlank()) {
            return result;
        }

        try {

            JsonNode root = mapper.readTree(json);

            for (JsonNode node : root) {

                try {

                    String id = node.path("id").asText();

                    double amount =
                            Double.parseDouble(
                                    node.path("amount").asText());

                    String status =
                            node.path("status").asText();

                    LocalDateTime date =
                            LocalDateTime.parse(
                                    node.path("transactionDate").asText());

                    if (id.isBlank()) {
                        log.error("Missing id");
                        continue;
                    }

                    if (amount <= 0) {
                        log.error("Invalid amount");
                        continue;
                    }

                    if (!status.equals("SUCCESS")
                            && !status.equals("FAILED")) {

                        log.error("Invalid status");

                        continue;
                    }

                    result.add(new TransactionDTO(
                            id,
                            amount,
                            status,
                            date));

                } catch (Exception ex) {

                    log.error("Invalid transaction record", ex);

                }
            }

        } catch (JsonProcessingException ex) {

            log.error("Invalid JSON", ex);

        }

        return result;
    }
}