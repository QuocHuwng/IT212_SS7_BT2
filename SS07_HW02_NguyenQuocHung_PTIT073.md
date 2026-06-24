Bạn có thể copy nguyên khối dưới đây vào file `.md`:

# BÀI 2: TỐI ƯU PROMPT (THỰC HÀNH VIẾT PROMPT GIẢI NGHĨA STACK TRACE VÀ GỠ LỖI)

## 1. Nội dung Prompt sau khi tối ưu

```text id="9fzt5d"
Hãy đóng vai trò là một Java Debugger và Senior Spring Boot Developer có nhiều kinh nghiệm phân tích Stack Trace.

## Mục tiêu

Phân tích nguyên nhân gây lỗi chương trình Java, xác định Root Cause, giải thích ý nghĩa Stack Trace và đề xuất cách sửa an toàn theo nguyên tắc OOP.

## Ngữ cảnh

Tôi có đoạn mã Java sau:

import java.util.Map;

public class PaymentProcessor {

    private Map<String, Double> exchangeRates;

    public double processPayment(String currency, double amount) {

        double rate = exchangeRates.get(currency);

        return amount * rate;

    }
}

Khi chạy chương trình xuất hiện Stack Trace:

Exception in thread "main"
java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)

at Main.main(Main.java:8)

## Nhiệm vụ

Đừng sửa code ngay.

Hãy thực hiện lần lượt:

Bước 1:
Phân tích Stack Trace theo từng dòng.

Bước 2:
Xác định chính xác Root Cause của lỗi.

Bước 3:
Giải thích tại sao NullPointerException xuất hiện.

Bước 4:
Đề xuất ít nhất 2 cách khắc phục.

Bước 5:
Đánh giá ưu và nhược điểm của từng cách.

Bước 6:
Chọn phương án tốt nhất theo nguyên tắc:

- Encapsulation
- Thread-safe
- Clean Code
- Production-ready

Ràng buộc:

- Không được public field exchangeRates.
- Không được bỏ qua lỗi bằng try-catch rỗng.
- Không được dùng static global variable.
- Ưu tiên ConcurrentHashMap.

Bước 7:
Sinh mã nguồn Java hoàn chỉnh đã sửa.

Bước 8:
Giải thích vì sao giải pháp cuối cùng là tối ưu nhất.
```

---

# 2. Phản hồi của AI sau khi chạy Prompt

## Bước 1: Phân tích Stack Trace

Stack Trace:

```text id="zv7a6n"
Exception in thread "main"
java.lang.NullPointerException:
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null

at PaymentProcessor.processPayment(PaymentProcessor.java:7)

at Main.main(Main.java:8)
```

### Dòng 1

```text id="4v3wtv"
Exception in thread "main"
```

Lỗi xảy ra trong luồng chính của ứng dụng.

---

### Dòng 2

```text id="s88njs"
java.lang.NullPointerException
```

Chương trình cố gắng gọi phương thức trên một đối tượng null.

---

### Dòng 3

```text id="yx0cnr"
Cannot invoke "java.util.Map.get(Object)"
because "this.exchangeRates" is null
```

JVM chỉ rõ:

```java id="10qzlb"
exchangeRates == null
```

nhưng lại gọi:

```java id="54akjs"
exchangeRates.get(...)
```

---

### Dòng 4

```text id="x8v71h"
at PaymentProcessor.processPayment(PaymentProcessor.java:7)
```

Lỗi phát sinh tại:

```java id="29gl0v"
double rate =
        exchangeRates.get(currency);
```

---

### Dòng 5

```text id="yxj3ra"
at Main.main(Main.java:8)
```

Phương thức processPayment được gọi từ Main.

---

# Bước 2: Root Cause

Nguyên nhân gốc rễ:

```java id="8v0x6z"
private Map<String, Double> exchangeRates;
```

được khai báo nhưng chưa được khởi tạo.

Mặc định:

```java id="nk4z9r"
exchangeRates == null
```

Do đó:

```java id="f7m5r3"
exchangeRates.get(...)
```

sẽ gây:

```java id="w6ckg5"
NullPointerException
```

---

# Bước 3: Tại sao lỗi xuất hiện?

Trạng thái bộ nhớ:

```text id="8ldz7g"
PaymentProcessor
        |
        +-- exchangeRates = null
```

Khi chạy:

```java id="gfp66r"
exchangeRates.get(currency);
```

JVM phải gọi phương thức:

```java id="oh6jrq"
Map.get(...)
```

trên đối tượng null.

Điều này không hợp lệ.

Kết quả:

```java id="g4tlj4"
NullPointerException
```

---

# Bước 4: Các cách khắc phục

## Cách 1

Khởi tạo trong constructor

```java id="y0ll8l"
exchangeRates = new HashMap<>();
```

Ưu điểm:

* Đơn giản.

Nhược điểm:

* Không thread-safe.

---

## Cách 2

Khởi tạo bằng ConcurrentHashMap

```java id="5zk0i4"
exchangeRates =
        new ConcurrentHashMap<>();
```

Ưu điểm:

* Thread-safe.
* Phù hợp môi trường Production.
* Hỗ trợ truy cập đồng thời.

Nhược điểm:

* Tốn bộ nhớ hơn HashMap một chút.

---

# Bước 5: Lựa chọn giải pháp tối ưu

Giải pháp được chọn:

```java id="4rjtnm"
ConcurrentHashMap
```

Lý do:

* An toàn đa luồng.
* Không phá vỡ Encapsulation.
* Dễ mở rộng.
* Production-ready.

---

# Bước 6: Mã nguồn Java hoàn chỉnh

```java
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {

    private final Map<String, Double> exchangeRates;

    public PaymentProcessor() {

        this.exchangeRates =
                new ConcurrentHashMap<>();

        initializeDefaultRates();
    }

    private void initializeDefaultRates() {

        exchangeRates.put("USD", 1.0);

        exchangeRates.put("VND", 25500.0);

        exchangeRates.put("EUR", 0.92);
    }

    public double processPayment(
            String currency,
            double amount) {

        if (currency == null
                || currency.isBlank()) {

            throw new IllegalArgumentException(
                    "Currency cannot be empty");
        }

        if (amount <= 0) {

            throw new IllegalArgumentException(
                    "Amount must be greater than zero");
        }

        Double rate =
                exchangeRates.get(currency);

        if (rate == null) {

            throw new IllegalArgumentException(
                    "Unsupported currency: "
                            + currency);
        }

        return amount * rate;
    }
}
```

---

# Bước 7: Giải thích mã nguồn đã sửa

### Khởi tạo dữ liệu an toàn

```java id="3h3oem"
private final Map<String, Double>
        exchangeRates;
```

Kết hợp:

```java id="mwrb5u"
new ConcurrentHashMap<>()
```

giúp đảm bảo đối tượng luôn tồn tại.

---

### Bảo vệ tính đóng gói (Encapsulation)

Field vẫn là:

```java id="i4onkh"
private
```

Không cho phép truy cập trực tiếp từ bên ngoài.

---

### Kiểm tra dữ liệu đầu vào

```java id="26r7jv"
currency == null

amount <= 0
```

đều được kiểm tra trước khi xử lý.

---

### Kiểm tra currency tồn tại

```java id="5adww0"
rate == null
```

sẽ ném:

```java id="rk1xki"
IllegalArgumentException
```

thay vì phát sinh lỗi khó kiểm soát.

---

# Kết luận

Nguyên nhân thực sự của lỗi là biến exchangeRates chưa được khởi tạo trước khi gọi phương thức get(). Giải pháp tốt nhất là khởi tạo Map trong constructor bằng ConcurrentHashMap, đồng thời bổ sung kiểm tra dữ liệu đầu vào và giữ nguyên tính đóng gói của lớp theo nguyên tắc OOP. Đây là cách xử lý an toàn, dễ bảo trì và phù hợp cho môi trường Production.
