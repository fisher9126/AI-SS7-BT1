# BÀI 1: Phân tích & Lựa chọn (Prompt viết hàm/code snippet theo mô tả)

**Họ và tên:** Nguyễn Quang Huy  
**Mã sinh viên:** PTIT022  

---

## 1. Đáp án lựa chọn: **Phương án B**

---

## 2. Phân tích tại sao Phương án B là tối ưu nhất

Phương án B đáp ứng đầy đủ **4 cấu phần kỹ thuật** của một prompt sinh mã nguồn chuyên nghiệp và tích hợp kỹ thuật **Dry-run CoT**:

### 2.1. Đầu vào (Input) — Rõ ràng, cụ thể

Prompt B mô tả chính xác dữ liệu đầu vào: *"Một chuỗi XML đại diện cho danh sách giao dịch. Mỗi nút giao dịch gồm: `<id>`, `<amount>`, `<status>`."* AI biết chính xác cấu trúc XML cần parse, không phải đoán hay tự suy luận.

### 2.2. Logic xử lý (Processing) — Có ràng buộc kỹ thuật cụ thể

- Chỉ định thư viện: DOM hoặc SAX Parser (thư viện tích hợp sẵn của Java).
- Kiểm duyệt dữ liệu biên: `amount > 0`, `id` không null/rỗng → ném `InvalidTransactionException`.
- Xử lý ngoại lệ XML: bắt `XMLStreamException` hoặc `ParserConfigurationException`.

Những ràng buộc này giúp AI sinh code đúng yêu cầu nghiệp vụ thay vì tự đưa ra giải pháp không phù hợp.

### 2.3. Đầu ra (Output) — Định nghĩa kiểu dữ liệu cụ thể

Prompt B chỉ rõ: trả về `List<TransactionDTO>`, trong đó `TransactionDTO` là Java record gồm `String id, double amount, String status`. AI không cần tự đặt tên trường hay chọn kiểu dữ liệu.

### 2.4. Công nghệ/Ngôn ngữ (Language) — Xác định phiên bản

Prompt ghi rõ **Java 17** và gán vai trò **"Java Tech Lead"**, giúp AI sinh code theo chuẩn Java hiện đại (record, try-with-resources...).

### 2.5. Kỹ thuật Dry-run CoT — Phòng ngừa lỗi logic trước khi viết code

Prompt B yêu cầu AI thực hiện **3 bước tuần tự** trước khi sinh code:

1. **Phác thảo thuật toán** bằng mã giả (Pseudocode) → đảm bảo logic đúng trước khi code.
2. **Chạy thử bằng tay (Dry-run)** với ca dữ liệu lỗi (XML thiếu thẻ `</id>`) → xác nhận cơ chế xử lý ngoại lệ hoạt động.
3. **Sinh mã nguồn hoàn chỉnh** → code cuối cùng đã được kiểm chứng qua 2 bước trên.

Kỹ thuật này ép AI "suy nghĩ trước khi viết", giảm thiểu lỗi logic runtime mà việc sinh code trực tiếp thường gặp.

---

## 3. Phân tích lý do loại trừ các phương án còn lại

### 3.1. Phương án A — Quá chung chung, thiếu ràng buộc

> *"Viết hộ tôi một hàm Java đọc chuỗi XML giao dịch và trả về danh sách TransactionDTO. Hãy bắt các lỗi dữ liệu."*

**Nhược điểm:**

- **Thiếu Input cụ thể:** Không mô tả cấu trúc XML (các thẻ `<id>`, `<amount>`, `<status>`). AI có thể tự đoán sai cấu trúc XML.
- **Thiếu Processing:** Không chỉ định thư viện (DOM/SAX/StAX), không nêu điều kiện biên (`amount > 0`, `id` không rỗng). Câu "bắt các lỗi dữ liệu" quá mơ hồ — AI không biết lỗi nào cần bắt, lỗi nào bỏ qua.
- **Thiếu Output cụ thể:** Không định nghĩa `TransactionDTO` gồm những trường gì, kiểu dữ liệu ra sao.
- **Không có Dry-run CoT:** AI sẽ sinh code ngay mà không kiểm chứng logic, dễ bỏ sót trường hợp biên.
- **Không gán vai trò (Role):** Prompt mang tính "nhờ vả" thay vì chuyên nghiệp, dẫn đến output thiếu chiều sâu kỹ thuật.

### 3.2. Phương án C — Sai hướng thiết kế, nguy cơ lỗi nghiêm trọng

> *"Hãy viết một class Java sử dụng Java Stream API song song và Spring XML Reader để đọc chuỗi XML giao dịch với hiệu năng cực cao, bỏ qua các dòng lỗi và lưu thẳng vào database."*

**Nhược điểm:**

- **Sai công nghệ:** Yêu cầu "Spring XML Reader" — đây không phải thư viện phù hợp để parse chuỗi XML giao dịch. Spring XML Reader dùng cho cấu hình bean, không phải xử lý dữ liệu nghiệp vụ.
- **Stream API song song không phù hợp:** Sử dụng `parallelStream()` cho XML parsing có thể gây ra race condition khi các luồng truy cập đồng thời vào DOM tree.
- **"Bỏ qua các dòng lỗi"** — vi phạm trực tiếp yêu cầu bài toán. Đề bài yêu cầu ném `InvalidTransactionException` khi giao dịch không hợp lệ, không phải bỏ qua.
- **"Lưu thẳng vào database"** — vượt phạm vi yêu cầu. Bài toán chỉ yêu cầu trả về `List<TransactionDTO>`, không liên quan đến persistence.
- **Không có kiểm duyệt dữ liệu biên**, không có Dry-run CoT → AI sinh code thiếu an toàn và không được kiểm chứng.

---

## 4. Mã nguồn Java hoàn chỉnh (sinh từ Prompt B)

### 4.1. Pseudocode (Bước 1 — Dry-run CoT)

```
HÀM parseTransactions(xmlString):
    1. Khởi tạo DocumentBuilderFactory → DocumentBuilder
    2. Parse xmlString thành Document (DOM)
       → Nếu XML lỗi định dạng: bắt SAXException/ParserConfigurationException → ném RuntimeException
    3. Lấy danh sách các nút <transaction> từ Document
    4. Với mỗi nút <transaction>:
       a. Đọc giá trị <id>, <amount>, <status>
       b. Kiểm tra: id == null hoặc rỗng → ném InvalidTransactionException
       c. Kiểm tra: amount <= 0 → ném InvalidTransactionException
       d. Tạo TransactionDTO(id, amount, status) → thêm vào danh sách
    5. Trả về danh sách TransactionDTO
```

### 4.2. Dry-run với dữ liệu lỗi (Bước 2 — Dry-run CoT)

**Dữ liệu mẫu (XML thiếu thẻ đóng `</id>`):**

```xml
<transactions>
    <transaction>
        <id>TXN001
        <amount>50000</amount>
        <status>SUCCESS</status>
    </transaction>
</transactions>
```

**Luồng chạy:**

1. `DocumentBuilder.parse()` nhận chuỗi XML trên.
2. Parser phát hiện thẻ `<id>` không có thẻ đóng `</id>` → ném `SAXException` (XML không hợp lệ - malformed).
3. Khối `catch (SAXException e)` bắt ngoại lệ → ghi log lỗi chi tiết kèm nội dung XML gốc.
4. Ném `XmlParsingException` (RuntimeException) với thông báo rõ ràng.
5. Hàm dừng lại an toàn, không trả về danh sách rỗng hay dữ liệu thiếu.

→ Code xử lý đúng: không để lọt dữ liệu lỗi, không crash âm thầm.

### 4.3. Mã nguồn Java hoàn chỉnh (Bước 3)

```java
package com.quickpay.sync;

import org.w3c.dom.*;
import javax.xml.parsers.*;
import org.xml.sax.SAXException;
import org.xml.sax.InputSource;
import java.io.StringReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;

// Java 17 record cho DTO
public record TransactionDTO(String id, double amount, String status) {
}

// Custom exception cho giao dịch không hợp lệ
class InvalidTransactionException extends RuntimeException {
    public InvalidTransactionException(String message) {
        super(message);
    }
}

// Custom exception cho lỗi parse XML
class XmlParsingException extends RuntimeException {
    public XmlParsingException(String message, Throwable cause) {
        super(message, cause);
    }
}

// Class chính xử lý parse XML
class TransactionXmlParser {

    public List<TransactionDTO> parseTransactions(String xml) {
        Document document = buildDocument(xml);
        NodeList transactionNodes = document.getElementsByTagName("transaction");
        List<TransactionDTO> result = new ArrayList<>();

        for (int i = 0; i < transactionNodes.getLength(); i++) {
            Element element = (Element) transactionNodes.item(i);
            TransactionDTO dto = mapToDto(element, i);
            result.add(dto);
        }

        return result;
    }

    private Document buildDocument(String xml) {
        try {
            DocumentBuilderFactory factory = DocumentBuilderFactory.newInstance();
            DocumentBuilder builder = factory.newDocumentBuilder();
            InputSource source = new InputSource(new StringReader(xml));
            return builder.parse(source);
        } catch (ParserConfigurationException e) {
            throw new XmlParsingException("Lỗi cấu hình XML Parser.", e);
        } catch (SAXException e) {
            throw new XmlParsingException("XML không hợp lệ: " + e.getMessage(), e);
        } catch (IOException e) {
            throw new XmlParsingException("Lỗi đọc chuỗi XML đầu vào.", e);
        }
    }

    private TransactionDTO mapToDto(Element element, int index) {
        String id = getTextContent(element, "id");
        String amountStr = getTextContent(element, "amount");
        String status = getTextContent(element, "status");

        if (id == null || id.isBlank()) {
            throw new InvalidTransactionException(
                "Giao dịch tại vị trí " + index + ": id không được null hoặc rỗng."
            );
        }

        double amount;
        try {
            amount = Double.parseDouble(amountStr);
        } catch (NumberFormatException | NullPointerException e) {
            throw new InvalidTransactionException(
                "Giao dịch '" + id + "': amount không hợp lệ — giá trị: '" + amountStr + "'."
            );
        }

        if (amount <= 0) {
            throw new InvalidTransactionException(
                "Giao dịch '" + id + "': amount phải lớn hơn 0, nhận được: " + amount + "."
            );
        }

        return new TransactionDTO(id, amount, status);
    }

    private String getTextContent(Element parent, String tagName) {
        NodeList nodes = parent.getElementsByTagName(tagName);
        if (nodes.getLength() == 0) {
            return null;
        }
        return nodes.item(0).getTextContent().trim();
    }
}
```

---

*File: SS07_HW01_NguyenQuangHuy_PTIT022.md*
