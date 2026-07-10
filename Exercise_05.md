# BÀI 5: Thực hành Thiết kế Cổng Kiểm toán đối soát giao dịch

## 1. Mô tả ý đồ thiết kế

Mục tiêu của hệ thống đối soát giao dịch (Reconciliation System) là phát hiện các giao dịch bị sai lệch giữa hệ thống Core Banking và đối tác thanh toán (Visa/Mastercard). Quy trình thiết kế được chia thành 3 bước nhằm tận dụng AI theo hướng tư duy kiến trúc phần mềm:

- **Bước 1:** Phân tích và lựa chọn kiến trúc đối soát phù hợp thông qua việc so sánh các phương án triển khai.
- **Bước 2:** Phân tích rủi ro nghiệp vụ liên quan đến lệch múi giờ giữa các hệ thống và đề xuất giải pháp chuẩn hóa thời gian.
- **Bước 3:** Sinh mã nguồn hoàn chỉnh bằng kỹ thuật Chain of Thought (CoT), đảm bảo tính chính xác, khả năng mở rộng và khả năng giám sát vận hành.

---

# BƯỚC 1 - TƯ VẤN GIẢI PHÁP ĐỐI SOÁT

## Prompt 1

Bạn hãy đóng vai trò là một Solution Architect chuyên thiết kế hệ thống ngân hàng và thanh toán quốc tế.

### Bối cảnh

Mỗi ngày hệ thống nhận:

- 5 triệu giao dịch từ Core Banking.
- 5 triệu giao dịch từ Visa/Mastercard.

Nhiệm vụ là đối soát giao dịch giữa hai nguồn dữ liệu.

### Yêu cầu

Hãy đề xuất và so sánh 2 phương án:

#### Phương án 1

Đọc toàn bộ dữ liệu vào Java Collection:

```java
List<Transaction>
HashMap<String, Transaction>
```

sau đó đối soát trong bộ nhớ.

#### Phương án 2

Nạp dữ liệu vào database và thực hiện đối soát bằng SQL JOIN.

### Đầu ra

Lập bảng so sánh theo các tiêu chí:

- Hiệu năng
- RAM sử dụng
- Khả năng mở rộng
- Chi phí vận hành
- Độ phức tạp triển khai
- Khả năng xử lý 5 triệu giao dịch/ngày

Cuối cùng đề xuất phương án phù hợp nhất.

---

## Minh chứng chạy thực tế

### Phản hồi của AI

| Tiêu chí | Java Collection | SQL JOIN |
|-----------|-----------|-----------|
| Hiệu năng | Rất nhanh với dữ liệu nhỏ | Tốt với dữ liệu lớn |
| RAM | Tiêu thụ rất lớn | Thấp hơn |
| Khả năng mở rộng | Hạn chế | Cao |
| Tận dụng Index | Không | Có |
| Phù hợp 5 triệu giao dịch/ngày | Rủi ro OutOfMemory | Phù hợp |
| Vận hành Production | Khó | Tốt |

### Kết luận

Đối với khối lượng:

```text
5 triệu giao dịch/ngày
```

nên sử dụng:

```text
SQL JOIN tại tầng Database
```

vì khả năng mở rộng và tối ưu tài nguyên tốt hơn.

---

# BƯỚC 2 - PHÂN TÍCH WHAT-IF (LỆCH MÚI GIỜ)

## Prompt 2

Bạn hãy đóng vai trò là Senior Java Engineer.

### Kịch bản What-if

Core Banking lưu thời gian theo:

```text
GMT+7
```

Visa lưu thời gian theo:

```text
GMT+0
```

Nếu đối soát trực tiếp theo LocalDateTime có thể dẫn tới sai lệch ngày giao dịch.

### Yêu cầu

1. Phân tích hậu quả của việc lệch múi giờ.
2. Minh họa bằng ví dụ thực tế.
3. Đề xuất giải pháp sử dụng:

```java
ZonedDateTime
ZoneId
Instant
```

4. Chuẩn hóa toàn bộ thời gian về UTC trước khi đối soát.
5. Viết ví dụ Java minh họa.

---

## Minh chứng chạy thực tế

### Phản hồi của AI

Ví dụ:

Core Banking:

```text
2026-07-10 00:30 GMT+7
```

Visa:

```text
2026-07-09 17:30 UTC
```

Thực chất là cùng một thời điểm.

Nếu so sánh:

```java
LocalDateTime
```

thì sẽ cho kết quả khác nhau.

### Cách xử lý

```java
ZonedDateTime coreTime =
        ZonedDateTime.of(
                2026,
                7,
                10,
                0,
                30,
                0,
                0,
                ZoneId.of("Asia/Ho_Chi_Minh")
        );

Instant utcTime =
        coreTime.toInstant();
```

Sau khi chuyển về:

```java
Instant
```

thì mọi hệ thống đều sử dụng cùng một mốc UTC để đối chiếu.

### Kết luận

Toàn bộ thời gian phải được chuẩn hóa:

```text
UTC
```

trước khi thực hiện đối soát.

---

# BƯỚC 3 - THIẾT KẾ PROMPT SINH MÃ NGUỒN CoT

## Prompt 3

Bạn hãy đóng vai trò là Senior Java Developer và Spring Boot Architect.

### Nhiệm vụ

Xây dựng dịch vụ:

```java
ReconciliationService
```

với phương thức:

```java
reconcile(
    List<Transaction> coreTxns,
    List<Transaction> partnerTxns
)
```

---

### Quy trình CoT

Đừng viết code ngay.

Thực hiện lần lượt:

#### Bước 1

Phân tích bài toán.

#### Bước 2

Xác định cấu trúc dữ liệu phù hợp.

#### Bước 3

Thiết kế thuật toán đối soát.

#### Bước 4

Dry-run bằng dữ liệu mẫu.

#### Bước 5

Sinh mã nguồn Java hoàn chỉnh.

---

### Quy tắc nghiệp vụ

- Chuẩn hóa thời gian về UTC.
- So khớp theo Transaction ID.
- Nếu:
  - lệch amount
  - lệch status
  - thiếu giao dịch

thì:

- tạo bản ghi lỗi
- ghi log
- hoặc ném ngoại lệ phù hợp

---

### Công nghệ

- Java 17
- Spring Boot
- Lombok
- @Slf4j

---

## Minh chứng chạy thực tế

### Phản hồi của AI

### Phân tích bài toán

Mục tiêu:

```text
Đối chiếu giao dịch giữa Core Banking và Partner
```

theo:

- transactionId
- amount
- status
- transactionTime

---

### Thuật toán

```text
1. Chuyển toàn bộ transactionTime sang UTC.
2. Chuyển partnerTxns thành HashMap theo ID.
3. Duyệt coreTxns.
4. Tìm giao dịch tương ứng.
5. So sánh:
   - amount
   - status
6. Nếu khác:
   - ghi log
   - tạo reconciliation error
```

---

### ReconciliationService.java

```java
import lombok.extern.slf4j.Slf4j;
import org.springframework.stereotype.Service;

import java.time.Instant;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

@Slf4j
@Service
public class ReconciliationService {

    public void reconcile(
            List<Transaction> coreTxns,
            List<Transaction> partnerTxns
    ) {

        Map<String, Transaction> partnerMap =
                new HashMap<>();

        for (Transaction txn :
                partnerTxns) {

            partnerMap.put(
                    txn.getId(),
                    txn
            );
        }

        for (Transaction coreTxn :
                coreTxns) {

            Transaction partnerTxn =
                    partnerMap.get(
                            coreTxn.getId()
                    );

            if (partnerTxn == null) {

                log.error(
                        "Missing transaction: {}",
                        coreTxn.getId()
                );

                continue;
            }

            Instant coreUtc =
                    coreTxn.getTransactionTime()
                           .toInstant();

            Instant partnerUtc =
                    partnerTxn.getTransactionTime()
                              .toInstant();

            if (!coreUtc.equals(
                    partnerUtc
            )) {

                log.error(
                        "Timezone discrepancy {}",
                        coreTxn.getId()
                );
            }

            if (Double.compare(
                    coreTxn.getAmount(),
                    partnerTxn.getAmount()
            ) != 0) {

                log.error(
                        "Amount mismatch {}",
                        coreTxn.getId()
                );
            }

            if (!coreTxn.getStatus()
                    .equals(
                            partnerTxn.getStatus()
                    )) {

                log.error(
                        "Status mismatch {}",
                        coreTxn.getId()
                );
            }
        }

        log.info(
                "Reconciliation completed."
        );
    }
}
```

---

## Kết luận

Quy trình 3 bước giúp AI hỗ trợ đầy đủ vòng đời thiết kế hệ thống:

1. Đánh giá kiến trúc và lựa chọn giải pháp.
2. Phân tích rủi ro nghiệp vụ (What-if Analysis).
3. Sinh mã nguồn bằng CoT để đảm bảo tính đúng đắn và khả năng vận hành.

Cách tiếp cận này phù hợp với các hệ thống ngân hàng, thanh toán và kiểm toán giao dịch quy mô lớn.