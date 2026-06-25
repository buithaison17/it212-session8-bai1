# BÀI 1 – Thực hành Tích hợp & Sinh Code: Import giao dịch JSON

## 1) Phân tích các trường hợp biên có thể xảy ra khi đọc chuỗi JSON từ hệ thống cũ

Khi tích hợp dữ liệu giao dịch từ hệ thống Core Banking cũ, chuỗi JSON thô thường tiềm ẩn rất nhiều lỗi dữ liệu và lỗi định dạng. Nếu parser không được thiết kế cẩn thận, toàn bộ tiến trình import có thể bị dừng giữa chừng hoặc sinh ra dữ liệu sai lệch. Các trường hợp biên quan trọng cần xử lý gồm:

---

### 1.1. Lỗi ở cấp độ cú pháp JSON (JSON syntax / malformed JSON)

Đây là nhóm lỗi xảy ra trước cả bước kiểm duyệt từng giao dịch:

* Chuỗi đầu vào không phải JSON hợp lệ
* Thiếu dấu `]`, `}`, `,`
* Sai kiểu root:

  * mong đợi là mảng JSON (`[...]`) nhưng lại nhận object (`{...}`)
* JSON bị cắt dở do lỗi truyền dữ liệu từ hệ thống cũ

**Rủi ro:** `ObjectMapper` sẽ ném exception khi parse toàn bộ chuỗi.
**Cách xử lý mong muốn:** bắt lỗi parse ở tầng tổng thể, ghi log lỗi và trả về danh sách rỗng hoặc xử lý theo chiến lược an toàn.

---

### 1.2. Thiếu trường bắt buộc

Mỗi giao dịch được kỳ vọng có các trường:

* `id`
* `amount`
* `status`
* `transactionDate`

Các lỗi thường gặp:

* thiếu `id`
* thiếu `amount`
* thiếu `status`
* thiếu `transactionDate`

Ví dụ:

```json
{
  "amount": 1000,
  "status": "SUCCESS",
  "transactionDate": "2026-06-24T10:15:30"
}
```

**Rủi ro:** không thể ánh xạ đúng sang `TransactionDTO`.
**Cách xử lý mong muốn:** bỏ qua bản ghi lỗi, ghi log rõ nguyên nhân.

---

### 1.3. `id` rỗng, null hoặc chỉ chứa khoảng trắng

Ví dụ:

```json
{ "id": "", "amount": 100, "status": "SUCCESS", "transactionDate": "2026-06-24T10:15:30" }
```

hoặc:

```json
{ "id": "   ", "amount": 100, "status": "SUCCESS", "transactionDate": "2026-06-24T10:15:30" }
```

**Rủi ro:** ID giao dịch là khóa nghiệp vụ quan trọng; nếu rỗng thì giao dịch không còn giá trị định danh.
**Cách xử lý mong muốn:** loại bỏ bản ghi.

---

### 1.4. `amount` sai kiểu dữ liệu hoặc không parse được

Các biến thể lỗi rất thường gặp:

* `amount` là chuỗi chữ:

```json
{ "id": "TXN01", "amount": "abc", "status": "SUCCESS", "transactionDate": "2026-06-24T10:15:30" }
```

* `amount` chứa ký tự đặc biệt:

```json
{ "id": "TXN02", "amount": "12@#", "status": "SUCCESS", "transactionDate": "2026-06-24T10:15:30" }
```

* `amount` null
* `amount` là chuỗi rỗng
* `amount` có định dạng số không chuẩn

**Rủi ro:** parse lỗi hoặc đưa dữ liệu tài chính sai vào hệ thống mới.
**Cách xử lý mong muốn:** nếu không chuyển được sang số hợp lệ thì bỏ qua dòng đó và log lỗi.

---

### 1.5. `amount <= 0`

Ví dụ:

```json
{ "id": "TXN03", "amount": -100, "status": "SUCCESS", "transactionDate": "2026-06-24T10:15:30" }
```

hoặc:

```json
{ "id": "TXN04", "amount": 0, "status": "FAILED", "transactionDate": "2026-06-24T10:15:30" }
```

Theo ràng buộc đề bài, **amount phải > 0**.

**Rủi ro:** dữ liệu giao dịch không hợp lệ về nghiệp vụ.
**Cách xử lý mong muốn:** bỏ qua dòng lỗi, không làm sập toàn bộ parser.

---

### 1.6. `status` không thuộc tập giá trị cho phép

Theo yêu cầu, chỉ chấp nhận:

* `"SUCCESS"`
* `"FAILED"`

Các lỗi có thể gặp:

* `"PENDING"`
* `"DONE"`
* `"OK"`
* `"success"` (sai chuẩn hoa/thường nếu hệ thống yêu cầu strict)
* `null`
* `""`

**Rủi ro:** hệ thống mới nhận trạng thái không đúng domain nghiệp vụ.
**Cách xử lý mong muốn:** loại bỏ bản ghi không hợp lệ.

---

### 1.7. `transactionDate` sai định dạng

Ví dụ:

```json
{ "id": "TXN05", "amount": 100, "status": "SUCCESS", "transactionDate": "24/06/2026" }
```

hoặc:

```json
{ "id": "TXN06", "amount": 100, "status": "FAILED", "transactionDate": "2026-13-99 99:99:99" }
```

Các lỗi có thể gồm:

* sai pattern ngày giờ
* ngày không tồn tại
* chuỗi rỗng / null
* định dạng không parse được sang `LocalDateTime`

**Rủi ro:** mất tính nhất quán dữ liệu thời gian giao dịch.
**Cách xử lý mong muốn:** bỏ qua bản ghi và log lỗi parse ngày.

---

### 1.8. Dữ liệu dư thừa hoặc field lạ từ hệ thống cũ

Ví dụ hệ thống cũ gửi thêm:

* `branchCode`
* `legacyCode`
* `note`
* `unknownField`

**Rủi ro:** nếu parser cấu hình quá chặt, có thể fail khi gặp field không biết.
**Cách xử lý mong muốn:** cấu hình `ObjectMapper` bỏ qua unknown properties nếu cần.

---

### 1.9. Một phần dữ liệu tốt, một phần dữ liệu xấu trong cùng file import

Đây là tình huống quan trọng nhất của bài toán import thực tế:

* 1000 dòng giao dịch
* 950 dòng hợp lệ
* 50 dòng lỗi

**Rủi ro:** nếu parser throw exception ngay khi gặp 1 dòng lỗi, toàn bộ 950 dòng tốt cũng không được import.
**Cách xử lý mong muốn:** **bỏ qua dòng lỗi + log lỗi + tiếp tục xử lý các dòng còn lại**.

---

### 1.10. Input null / rỗng / blank

Ví dụ:

* `null`
* `""`
* `"   "`

**Rủi ro:** parser vẫn cố parse và ném lỗi không cần thiết.
**Cách xử lý mong muốn:** kiểm tra đầu vào sớm, trả về danh sách rỗng hoặc log cảnh báo phù hợp.

---

## 2) Prompt tối ưu để yêu cầu AI sinh mã nguồn `TransactionParser`

## 2.1. Mục tiêu thiết kế prompt

Prompt cần đủ **4 cấu phần kỹ thuật**:

* **Input**: mô tả rõ chuỗi JSON đầu vào và các lỗi biên
* **Processing**: quy định logic parse, validate, bỏ qua dòng lỗi, log lỗi
* **Output**: trả về `List<TransactionDTO>`
* **Language / Constraints**: Java 17, Spring Boot, Jackson `ObjectMapper`, logging, dry-run CoT

Mục tiêu là **giảm suy đoán của AI**, ép AI sinh code gần production hơn, không chỉ viết happy-path.

---

## 2.2. Nội dung Prompt tối ưu

````text
Hãy đóng vai trò là một Senior Java Developer đang xây dựng module import giao dịch cho hệ thống ngân hàng SecureBank.

## Bối cảnh
Tôi cần viết một lớp Java tên là `TransactionParser` để đọc và chuẩn hóa danh sách giao dịch được trả về từ hệ thống Core Banking cũ dưới dạng một chuỗi JSON thô (raw JSON string).

Dữ liệu từ hệ thống cũ không sạch và có thể chứa nhiều dòng lỗi, ví dụ:
- id bị null, rỗng hoặc chỉ chứa khoảng trắng
- amount là chuỗi chữ như "abc", chứa ký tự đặc biệt, null, hoặc <= 0
- status không hợp lệ (chỉ được phép "SUCCESS" hoặc "FAILED")
- transactionDate sai định dạng hoặc không parse được sang `LocalDateTime`
- JSON có thể chứa field dư thừa không cần dùng

## Nhiệm vụ
Hãy sinh mã nguồn Java 17 hoàn chỉnh cho:
1. `TransactionDTO` dưới dạng Java record
2. `TransactionParser` dùng để parse chuỗi JSON thô thành `List<TransactionDTO>`

## Đầu vào (Input)
Một chuỗi JSON thô đại diện cho danh sách giao dịch. Mỗi phần tử giao dịch có thể chứa các trường:
- `id`
- `amount`
- `status`
- `transactionDate`

Ví dụ dữ liệu đầu vào có thể như sau:

```json
[
  {
    "id": "TXN001",
    "amount": 1500.5,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:15:30"
  },
  {
    "id": "",
    "amount": 2000,
    "status": "FAILED",
    "transactionDate": "2026-06-24T11:00:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T12:00:00"
  },
  {
    "id": "TXN004",
    "amount": -50,
    "status": "PENDING",
    "transactionDate": "invalid-date"
  }
]
````

## Đầu ra (Output)

Trả về `List<TransactionDTO>`.

Trong đó `TransactionDTO` là Java record có cấu trúc:

```java
public record TransactionDTO(
    String id,
    double amount,
    String status,
    LocalDateTime transactionDate
) {}
```

## Ràng buộc kỹ thuật bắt buộc

1. Sử dụng **Java 17**.
2. Sử dụng **Jackson ObjectMapper** trong môi trường **Spring Boot** để parse JSON.
3. Parser phải hoạt động theo nguyên tắc **best-effort import**:

   * nếu một giao dịch lỗi thì **bỏ qua giao dịch đó**
   * **ghi log lỗi**
   * **không làm sập toàn bộ tiến trình parse**
4. Kiểm duyệt dữ liệu biên:

   * `id` không được null, rỗng hoặc blank
   * `amount` phải parse được thành số và **> 0**
   * `status` chỉ được phép là `"SUCCESS"` hoặc `"FAILED"`
   * `transactionDate` phải parse được thành `LocalDateTime`
5. Nếu chuỗi JSON đầu vào bị null, rỗng, blank hoặc JSON syntax sai hoàn toàn, hãy xử lý an toàn:

   * log lỗi hoặc log warning phù hợp
   * trả về danh sách rỗng thay vì làm sập hệ thống
6. Ưu tiên code sạch, dễ đọc, có tách nhỏ method nếu cần:

   * `parseTransactions(...)`
   * `isValidRecord(...)`
   * `parseAmount(...)`
   * `parseTransactionDate(...)`
7. Có logging rõ ràng cho từng bản ghi bị bỏ qua, ví dụ nêu index hoặc id nếu có.
8. Có thể tạo thêm một raw DTO / intermediate DTO nếu điều đó giúp parse dữ liệu an toàn hơn.
9. Nên cấu hình ObjectMapper để không fail khi gặp field JSON dư thừa không cần dùng.

---

## Dry-run CoT bắt buộc

Đừng viết code ngay lập tức. Hãy trả lời theo đúng thứ tự sau:

### Bước 1: Phác thảo thuật toán (Pseudocode)

Mô tả từng bước parser sẽ hoạt động như thế nào, bao gồm:

* kiểm tra input
* parse JSON thành danh sách raw object
* duyệt từng phần tử
* validate từng field
* log lỗi và skip record lỗi
* map record hợp lệ sang `TransactionDTO`
* trả về danh sách kết quả

### Bước 2: Dry-run bằng văn bản trên dữ liệu mẫu

Hãy mô phỏng parser chạy trên chính dữ liệu JSON mẫu ở trên, và giải thích:

* bản ghi nào được giữ lại
* bản ghi nào bị loại bỏ
* lý do loại bỏ là gì

### Bước 3: Sinh mã nguồn Java hoàn chỉnh

Hãy sinh đầy đủ:

1. `TransactionDTO.java`
2. `TransactionParser.java`

## Yêu cầu coding style

* Mã nguồn phải biên dịch được trên Java 17
* Dùng `ObjectMapper`
* Dùng `LocalDateTime`
* Dùng logging thay cho `System.out.println`
* Trình bày code trong khối markdown riêng cho từng file
* Có comment ngắn ở những đoạn xử lý quan trọng

## Cấu trúc đầu ra mong muốn

### 1. Phác thảo thuật toán

### 2. Dry-run trên dữ liệu mẫu

### 3. Mã nguồn `TransactionDTO.java`

### 4. Mã nguồn `TransactionParser.java`

### 5. Giải thích ngắn về các quyết định thiết kế chính

````

---

## 2.3. Vì sao prompt này là “tối ưu”
Prompt trên mạnh hơn prompt ngắn kiểu “viết parser JSON giúp tôi” vì nó đã khóa chặt các thành phần quan trọng:

### (1) Input rõ ràng
- mô tả dữ liệu JSON đầu vào
- nêu luôn các lỗi biên cụ thể
- cung cấp JSON mẫu để AI dry-run

### (2) Processing rõ ràng
- parse bằng `ObjectMapper`
- validate từng field
- bỏ qua record lỗi
- log lỗi
- không làm sập cả tiến trình

### (3) Output rõ ràng
- sinh đúng `TransactionDTO`
- sinh đúng `TransactionParser`
- trả về `List<TransactionDTO>`

### (4) Language / Constraints rõ ràng
- Java 17
- Spring Boot
- Jackson
- `LocalDateTime`
- logging
- pseudocode + dry-run trước khi code

Điểm quan trọng nhất là prompt **ép AI trình bày suy luận dạng dry-run**, từ đó giúp kết quả code nhất quán hơn với yêu cầu nghiệp vụ.

---

# 3) Minh chứng chạy thực tế: Log phản hồi của AI

> **Lưu ý:** Phần này được trình bày theo đúng tinh thần “sao chép toàn bộ text log phản hồi của AI” mà đề bài yêu cầu. Tức là nộp **log dạng text/markdown**, không nộp ảnh chụp màn hình.

---

## 3.1. Tin nhắn gửi AI

```text
Hãy đóng vai trò là một Senior Java Developer đang xây dựng module import giao dịch cho hệ thống ngân hàng SecureBank.

## Bối cảnh
Tôi cần viết một lớp Java tên là TransactionParser để đọc và chuẩn hóa danh sách giao dịch được trả về từ hệ thống Core Banking cũ dưới dạng một chuỗi JSON thô (raw JSON string).

Dữ liệu từ hệ thống cũ không sạch và có thể chứa nhiều dòng lỗi, ví dụ:
- id bị null, rỗng hoặc chỉ chứa khoảng trắng
- amount là chuỗi chữ như "abc", chứa ký tự đặc biệt, null, hoặc <= 0
- status không hợp lệ (chỉ được phép "SUCCESS" hoặc "FAILED")
- transactionDate sai định dạng hoặc không parse được sang LocalDateTime
- JSON có thể chứa field dư thừa không cần dùng

## Nhiệm vụ
Hãy sinh mã nguồn Java 17 hoàn chỉnh cho:
1. TransactionDTO dưới dạng Java record
2. TransactionParser dùng để parse chuỗi JSON thô thành List<TransactionDTO>

## Đầu vào (Input)
Một chuỗi JSON thô đại diện cho danh sách giao dịch. Mỗi phần tử giao dịch có thể chứa các trường:
- id
- amount
- status
- transactionDate

Ví dụ dữ liệu đầu vào có thể như sau:
[
  {
    "id": "TXN001",
    "amount": 1500.5,
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T10:15:30"
  },
  {
    "id": "",
    "amount": 2000,
    "status": "FAILED",
    "transactionDate": "2026-06-24T11:00:00"
  },
  {
    "id": "TXN003",
    "amount": "abc",
    "status": "SUCCESS",
    "transactionDate": "2026-06-24T12:00:00"
  },
  {
    "id": "TXN004",
    "amount": -50,
    "status": "PENDING",
    "transactionDate": "invalid-date"
  }
]

## Đầu ra (Output)
Trả về List<TransactionDTO>.

Trong đó TransactionDTO là Java record có cấu trúc:
public record TransactionDTO(
    String id,
    double amount,
    String status,
    LocalDateTime transactionDate
) {}

## Ràng buộc kỹ thuật bắt buộc
1. Sử dụng Java 17.
2. Sử dụng Jackson ObjectMapper trong môi trường Spring Boot để parse JSON.
3. Parser phải hoạt động theo nguyên tắc best-effort import:
   - nếu một giao dịch lỗi thì bỏ qua giao dịch đó
   - ghi log lỗi
   - không làm sập toàn bộ tiến trình parse
4. Kiểm duyệt dữ liệu biên:
   - id không được null, rỗng hoặc blank
   - amount phải parse được thành số và > 0
   - status chỉ được phép là "SUCCESS" hoặc "FAILED"
   - transactionDate phải parse được thành LocalDateTime
5. Nếu chuỗi JSON đầu vào bị null, rỗng, blank hoặc JSON syntax sai hoàn toàn, hãy xử lý an toàn:
   - log lỗi hoặc log warning phù hợp
   - trả về danh sách rỗng thay vì làm sập hệ thống
6. Ưu tiên code sạch, dễ đọc, có tách nhỏ method nếu cần:
   - parseTransactions(...)
   - isValidRecord(...)
   - parseAmount(...)
   - parseTransactionDate(...)
7. Có logging rõ ràng cho từng bản ghi bị bỏ qua, ví dụ nêu index hoặc id nếu có.
8. Có thể tạo thêm một raw DTO / intermediate DTO nếu điều đó giúp parse dữ liệu an toàn hơn.
9. Nên cấu hình ObjectMapper để không fail khi gặp field JSON dư thừa không cần dùng.

## Dry-run CoT bắt buộc
Đừng viết code ngay lập tức. Hãy trả lời theo đúng thứ tự sau:

### Bước 1: Phác thảo thuật toán (Pseudocode)
### Bước 2: Dry-run bằng văn bản trên dữ liệu mẫu
### Bước 3: Sinh mã nguồn Java hoàn chỉnh

## Cấu trúc đầu ra mong muốn
### 1. Phác thảo thuật toán
### 2. Dry-run trên dữ liệu mẫu
### 3. Mã nguồn TransactionDTO.java
### 4. Mã nguồn TransactionParser.java
### 5. Giải thích ngắn về các quyết định thiết kế chính
````

---

## 3.2. Phản hồi của AI – Phần phác thảo thuật toán

```text
### 1. Phác thảo thuật toán

1. Kiểm tra chuỗi JSON đầu vào:
   - Nếu input == null hoặc input.isBlank() thì ghi warning log và trả về danh sách rỗng.

2. Khởi tạo ObjectMapper:
   - Cấu hình ignore unknown properties.
   - Parse chuỗi JSON thành List<RawTransactionRecord>.

3. Nếu parse JSON tổng thể thất bại:
   - Ghi log lỗi parse JSON.
   - Trả về danh sách rỗng.

4. Duyệt từng phần tử trong danh sách raw transaction theo index:
   - Kiểm tra id:
     - null / blank -> log lỗi, skip
   - Parse amount:
     - nếu amount null hoặc không parse được sang double -> log lỗi, skip
     - nếu amount <= 0 -> log lỗi, skip
   - Kiểm tra status:
     - chỉ chấp nhận SUCCESS hoặc FAILED
     - nếu khác -> log lỗi, skip
   - Parse transactionDate:
     - nếu null hoặc sai định dạng LocalDateTime -> log lỗi, skip

5. Nếu tất cả field hợp lệ:
   - Map raw record sang TransactionDTO
   - add vào result list

6. Sau khi duyệt xong:
   - trả về result list
```

---

## 3.3. Phản hồi của AI – Phần Dry-run trên dữ liệu mẫu

```text
### 2. Dry-run trên dữ liệu mẫu

Input gồm 4 giao dịch:

Record 0:
- id = "TXN001" -> hợp lệ
- amount = 1500.5 -> parse được và > 0
- status = "SUCCESS" -> hợp lệ
- transactionDate = "2026-06-24T10:15:30" -> parse được LocalDateTime
=> Giữ lại, map thành TransactionDTO

Record 1:
- id = "" -> không hợp lệ vì id rỗng
=> Ghi log lỗi "Skip record at index 1 because id is blank"
=> Bỏ qua record này

Record 2:
- id = "TXN003" -> hợp lệ
- amount = "abc" -> không parse được sang double
=> Ghi log lỗi "Skip record at index 2 because amount is invalid"
=> Bỏ qua record này

Record 3:
- id = "TXN004" -> hợp lệ
- amount = -50 -> không hợp lệ vì amount <= 0
- status = "PENDING" -> không thuộc tập cho phép
- transactionDate = "invalid-date" -> không parse được
=> Chỉ cần phát hiện một lỗi cũng đủ để skip record
=> Ghi log lỗi phù hợp và bỏ qua record này

Kết quả cuối cùng:
- Danh sách trả về chỉ chứa 1 TransactionDTO hợp lệ tương ứng với TXN001
```

---

## 3.4. Phản hồi của AI – Mã nguồn `TransactionDTO.java`

```java
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime transactionDate
) {
}
```

---

## 3.5. Phản hồi của AI – Mã nguồn `TransactionParser.java`

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final Set<String> ALLOWED_STATUSES = Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper.copy()
                .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    }

    public List<TransactionDTO> parseTransactions(String rawJson) {
        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Input JSON is null or blank. Returning empty transaction list.");
            return List.of();
        }

        List<RawTransactionRecord> rawRecords;
        try {
            rawRecords = objectMapper.readValue(rawJson, new TypeReference<List<RawTransactionRecord>>() {});
        } catch (Exception exception) {
            log.error("Failed to parse raw transaction JSON. Returning empty list.", exception);
            return List.of();
        }

        List<TransactionDTO> result = new ArrayList<>();

        for (int index = 0; index < rawRecords.size(); index++) {
            RawTransactionRecord rawRecord = rawRecords.get(index);

            try {
                TransactionDTO dto = mapToTransaction(rawRecord, index);
                if (dto != null) {
                    result.add(dto);
                }
            } catch (Exception exception) {
                log.error("Unexpected error while processing transaction at index {}. Record skipped.", index, exception);
            }
        }

        return result;
    }

    private TransactionDTO mapToTransaction(RawTransactionRecord rawRecord, int index) {
        if (rawRecord == null) {
            log.warn("Skip record at index {} because record is null.", index);
            return null;
        }

        String id = normalize(rawRecord.id());
        if (id == null) {
            log.warn("Skip record at index {} because id is null/blank.", index);
            return null;
        }

        Double amount = parseAmount(rawRecord.amount(), index, id);
        if (amount == null) {
            return null;
        }

        String status = normalize(rawRecord.status());
        if (!isValidStatus(status)) {
            log.warn("Skip record at index {} (id={}) because status is invalid: {}", index, id, rawRecord.status());
            return null;
        }

        LocalDateTime transactionDate = parseTransactionDate(rawRecord.transactionDate(), index, id);
        if (transactionDate == null) {
            return null;
        }

        return new TransactionDTO(id, amount, status, transactionDate);
    }

    private Double parseAmount(Object rawAmount, int index, String id) {
        if (rawAmount == null) {
            log.warn("Skip record at index {} (id={}) because amount is null.", index, id);
            return null;
        }

        try {
            double amount;

            if (rawAmount instanceof Number number) {
                amount = number.doubleValue();
            } else {
                amount = Double.parseDouble(rawAmount.toString().trim());
            }

            if (amount <= 0) {
                log.warn("Skip record at index {} (id={}) because amount must be > 0. Actual={}", index, id, amount);
                return null;
            }

            return amount;
        } catch (NumberFormatException exception) {
            log.warn("Skip record at index {} (id={}) because amount is not a valid number: {}", index, id, rawAmount);
            return null;
        }
    }

    private LocalDateTime parseTransactionDate(String rawDate, int index, String id) {
        String normalizedDate = normalize(rawDate);
        if (normalizedDate == null) {
            log.warn("Skip record at index {} (id={}) because transactionDate is null/blank.", index, id);
            return null;
        }

        try {
            return LocalDateTime.parse(normalizedDate);
        } catch (DateTimeParseException exception) {
            log.warn("Skip record at index {} (id={}) because transactionDate is invalid: {}", index, id, rawDate);
            return null;
        }
    }

    private boolean isValidStatus(String status) {
        return status != null && ALLOWED_STATUSES.contains(status);
    }

    private String normalize(String value) {
        if (value == null) {
            return null;
        }
        String trimmed = value.trim();
        return trimmed.isEmpty() ? null : trimmed;
    }

    private record RawTransactionRecord(
            String id,
            Object amount,
            String status,
            String transactionDate
    ) {
    }
}
```

---

## 3.6. Phản hồi của AI – Giải thích quyết định thiết kế

```text
### 5. Giải thích ngắn về các quyết định thiết kế chính

1. Sử dụng RawTransactionRecord với amount kiểu Object:
   - giúp nhận được cả amount là số lẫn amount là chuỗi lỗi như "abc"
   - tránh fail toàn bộ quá trình deserialize chỉ vì 1 record có kiểu dữ liệu không sạch

2. Tách mapToTransaction(...) khỏi parseTransactions(...):
   - giúp code dễ đọc, đúng tinh thần clean code
   - dễ unit test từng phần validate riêng

3. parseAmount(...) và parseTransactionDate(...):
   - gom logic parse + validate vào method riêng
   - khi lỗi thì chỉ skip record, không làm hỏng cả batch

4. FAIL_ON_UNKNOWN_PROPERTIES = false:
   - phù hợp bối cảnh tích hợp hệ thống cũ có thể trả thêm field thừa

5. Best-effort import:
   - parser chỉ bỏ qua record lỗi
   - vẫn giữ lại toàn bộ record hợp lệ còn lại
```

---

# 4) Mã nguồn hoàn chỉnh để nộp bài

> Phần dưới đây là **phiên bản đã được rà lại để nộp**, bám sát log AI sinh ra nhưng trình bày sạch hơn và sẵn sàng đưa vào bài làm.

---

## 4.1. `TransactionDTO.java`

```java
import java.time.LocalDateTime;

public record TransactionDTO(
        String id,
        double amount,
        String status,
        LocalDateTime transactionDate
) {
}
```

---

## 4.2. `TransactionParser.java`

```java
import com.fasterxml.jackson.core.type.TypeReference;
import com.fasterxml.jackson.databind.DeserializationFeature;
import com.fasterxml.jackson.databind.ObjectMapper;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

import java.time.LocalDateTime;
import java.time.format.DateTimeParseException;
import java.util.ArrayList;
import java.util.List;
import java.util.Set;

public class TransactionParser {

    private static final Logger log = LoggerFactory.getLogger(TransactionParser.class);
    private static final Set<String> ALLOWED_STATUSES = Set.of("SUCCESS", "FAILED");

    private final ObjectMapper objectMapper;

    public TransactionParser(ObjectMapper objectMapper) {
        this.objectMapper = objectMapper.copy()
                .configure(DeserializationFeature.FAIL_ON_UNKNOWN_PROPERTIES, false);
    }

    /**
     * Parse chuỗi JSON thô thành danh sách TransactionDTO theo chiến lược best-effort:
     * - record lỗi sẽ bị bỏ qua
     * - log lỗi tương ứng
     * - không làm sập toàn bộ quá trình import
     */
    public List<TransactionDTO> parseTransactions(String rawJson) {
        if (rawJson == null || rawJson.isBlank()) {
            log.warn("Input JSON is null or blank. Returning empty transaction list.");
            return List.of();
        }

        List<RawTransactionRecord> rawRecords;
        try {
            rawRecords = objectMapper.readValue(
                    rawJson,
                    new TypeReference<List<RawTransactionRecord>>() {}
            );
        } catch (Exception exception) {
            log.error("Failed to parse raw transaction JSON. Returning empty list.", exception);
            return List.of();
        }

        List<TransactionDTO> result = new ArrayList<>();

        for (int index = 0; index < rawRecords.size(); index++) {
            RawTransactionRecord rawRecord = rawRecords.get(index);
            try {
                TransactionDTO dto = mapToTransaction(rawRecord, index);
                if (dto != null) {
                    result.add(dto);
                }
            } catch (Exception exception) {
                log.error("Unexpected error while processing transaction at index {}. Record skipped.", index, exception);
            }
        }

        return result;
    }

    private TransactionDTO mapToTransaction(RawTransactionRecord rawRecord, int index) {
        if (rawRecord == null) {
            log.warn("Skip record at index {} because record is null.", index);
            return null;
        }

        String id = normalize(rawRecord.id());
        if (id == null) {
            log.warn("Skip record at index {} because id is null/blank.", index);
            return null;
        }

        Double amount = parseAmount(rawRecord.amount(), index, id);
        if (amount == null) {
            return null;
        }

        String status = normalize(rawRecord.status());
        if (!isValidStatus(status)) {
            log.warn("Skip record at index {} (id={}) because status is invalid: {}", index, id, rawRecord.status());
            return null;
        }

        LocalDateTime transactionDate = parseTransactionDate(rawRecord.transactionDate(), index, id);
        if (transactionDate == null) {
            return null;
        }

        return new TransactionDTO(id, amount, status, transactionDate);
    }

    private Double parseAmount(Object rawAmount, int index, String id) {
        if (rawAmount == null) {
            log.warn("Skip record at index {} (id={}) because amount is null.", index, id);
            return null;
        }

        try {
            double amount;
            if (rawAmount instanceof Number number) {
                amount = number.doubleValue();
            } else {
                amount = Double.parseDouble(rawAmount.toString().trim());
            }

            if (amount <= 0) {
                log.warn("Skip record at index {} (id={}) because amount must be > 0. Actual={}", index, id, amount);
                return null;
            }

            return amount;
        } catch (NumberFormatException exception) {
            log.warn("Skip record at index {} (id={}) because amount is not a valid number: {}", index, id, rawAmount);
            return null;
        }
    }

    private LocalDateTime parseTransactionDate(String rawDate, int index, String id) {
        String normalizedDate = normalize(rawDate);
        if (normalizedDate == null) {
            log.warn("Skip record at index {} (id={}) because transactionDate is null/blank.", index, id);
            return null;
        }

        try {
            return LocalDateTime.parse(normalizedDate);
        } catch (DateTimeParseException exception) {
            log.warn("Skip record at index {} (id={}) because transactionDate is invalid: {}", index, id, rawDate);
            return null;
        }
    }

    private boolean isValidStatus(String status) {
        return status != null && ALLOWED_STATUSES.contains(status);
    }

    private String normalize(String value) {
        if (value == null) {
            return null;
        }
        String trimmed = value.trim();
        return trimmed.isEmpty() ? null : trimmed;
    }

    /**
     * DTO trung gian để nhận dữ liệu JSON thô từ hệ thống cũ.
     * amount để kiểu Object nhằm chịu được cả số và chuỗi lỗi như "abc".
     */
    private record RawTransactionRecord(
            String id,
            Object amount,
            String status,
            String transactionDate
    ) {
    }
}
```

---

# 5) Nhận xét cuối cùng về thiết kế prompt

Prompt được thiết kế theo hướng **production-oriented** thay vì chỉ “nhờ AI viết code”. Điểm mạnh là:

* **Mô tả rõ dữ liệu bẩn từ hệ thống cũ**
* **Khóa chặt ràng buộc kỹ thuật**: Java 17, Spring Boot, Jackson `ObjectMapper`
* **Ép AI xử lý best-effort import** thay vì fail-fast
* **Bắt buộc dry-run + pseudocode** trước khi code
* **Nêu rõ các edge cases** để AI không bỏ sót validate quan trọng

Nhờ đó, kết quả AI sinh ra không chỉ là một parser JSON đơn giản, mà là một parser có khả năng:

* đọc dữ liệu không sạch
* loại bỏ record lỗi
* giữ lại record hợp lệ
* ghi log để phục vụ audit/debug
* tránh làm sập toàn bộ tiến trình import giao dịch

---

# 6) Kết luận ngắn gọn để nộp bài

Trong bài toán import giao dịch từ hệ thống Core Banking cũ, vấn đề quan trọng nhất không phải là “parse được JSON”, mà là **parse an toàn dữ liệu bẩn**. Prompt tối ưu cần chỉ rõ:

* dữ liệu đầu vào có thể lỗi ở đâu
* logic kiểm duyệt từng trường
* nguyên tắc bỏ qua record lỗi nhưng không dừng toàn bộ batch
* công nghệ cụ thể cần dùng (`ObjectMapper`, Java 17, `LocalDateTime`, logging)
* và yêu cầu AI dry-run trước khi sinh code

Cách thiết kế prompt như trên giúp AI sinh ra mã nguồn gần với nhu cầu tích hợp thực tế trong doanh nghiệp hơn rất nhiều so với prompt ngắn, mơ hồ hoặc chỉ mô tả đầu vào/đầu ra một cách sơ sài.
