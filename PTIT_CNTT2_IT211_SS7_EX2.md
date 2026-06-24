# BÀI 2: Tối ưu Prompt (Thực hành viết Prompt giải nghĩa Stack Trace và gỡ lỗi)

---

### 1. Nội dung Prompt sau khi tối ưu (Áp dụng cấu trúc 5 thành phần cốt lõi)

> **Role:** Hãy đóng vai trò là một chuyên gia gỡ lỗi Java xuất sắc (Java Debugger) và kiến trúc sư phần mềm am hiểu sâu sắc về nguyên lý lập trình hướng đối tượng (OOP).
> **Context:** Tôi đang chạy thử nghiệm một lớp xử lý thanh toán đa tiền tệ trong dự án Spring Boot và gặp lỗi sập chương trình ngay khi thực thi luồng main. Dưới đây là mã nguồn và nhật ký log lỗi (Stack Trace) thu được từ Console:
>
> *Mã nguồn gây lỗi:*
> ```java
> import java.util.Map;
>  
> public class PaymentProcessor {
>     private Map<String, Double> exchangeRates; 
>  
>     public double processPayment(String currency, double amount) {
>         double rate = exchangeRates.get(currency); 
>         return amount * rate;
>     }
> }
> ```
>
> *Dấu vết lỗi ở Console (Stack Trace):*
> ```text
> Exception in thread "main" java.lang.NullPointerException: Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null 
>     at PaymentProcessor.processPayment(PaymentProcessor.java:7) 
>     at Main.main(Main.java:8)
> ```
>
> **Goal:** Nhiệm vụ của bạn là phân tích nhật ký lỗi trên để làm rõ nguyên nhân gốc rễ (Root Cause) khiến hệ thống bị crash.
> **Constraint:** Sửa lại mã nguồn Java trên đảm bảo hoạt động an toàn, đề xuất giải pháp khởi tạo cấu trúc map bằng `ConcurrentHashMap` để an toàn cho môi trường đa luồng (Thread-safe) của Spring Boot. Đồng thời, giải pháp phải bảo toàn tính bao đóng (Encapsulation) của OOP, không để lộ dữ liệu thô ra ngoài và chặn các trường hợp phần tử truyền vào bị null/không tồn tại.
> **Format:** Trình bày phản hồi rõ ràng gồm 2 phần: (1) Giải nghĩa nguyên nhân gốc rễ, (2) Khối mã nguồn Java hoàn chỉnh đã sửa lỗi có kèm chú thích tiếng Việt trực quan.

---

### 2. Phản hồi hệ thống từ AI (Giải nghĩa lỗi & Mã nguồn sửa đổi)

Chào bạn, tôi đã tiếp nhận mã nguồn và Stack Trace từ phân hệ thanh toán của bạn. Dưới đây là báo cáo phân tích lỗi chi tiết và giải pháp khắc phục chuẩn mực:

#### Phần 1: Phân tích nguyên nhân gốc rễ (Root Cause Analysis)
Dựa trên vết lỗi hệ thống để lại: `Cannot invoke "java.util.Map.get(Object)" because "this.exchangeRates" is null`, nguyên nhân cốt lõi gây sập luồng được xác định như sau:
1. **Thuộc tính chưa cấp phát vùng nhớ:** Lớp `PaymentProcessor` khai báo biến instance `private Map<String, Double> exchangeRates;` nhưng chưa khởi tạo giá trị (vẫn mang giá trị mặc định là `null` trong bộ nhớ Heap).
2. **Kích hoạt hành vi trên đối tượng rỗng:** Tại dòng số 7 (`exchangeRates.get(currency)`), chương trình cố gắng gọi phương thức `.get()` từ một đối tượng rỗng (`null`), dẫn đến việc máy ảo Java (JVM) lập tức ném ra ngoại lệ `NullPointerException` (NPE).
3. **Lỗi tiềm ẩn Unboxing (NPE thứ hai):** Kể cả khi map đã khởi tạo, nếu biến `currency` truyền vào không tồn tại trong map, phương thức `map.get()` sẽ trả về giá trị `null` (kiểu đối tượng `Double`). Khi gán vào biến primitive `double rate`, Java sẽ tự động thực hiện cơ chế Auto-unboxing (`.doubleValue()`). Việc gọi hành vi trên giá trị `null` này sẽ gây ra một lỗi `NullPointerException` ngầm định thứ hai.

---

#### Phần 2: Mã nguồn Java hoàn chỉnh, an toàn đa luồng và chuẩn hóa OOP

Để khắc phục triệt để, chúng ta áp dụng:
* Khởi tạo map bằng **`ConcurrentHashMap`** nhằm đảm bảo an toàn luồng (Thread-safe) khi nhiều request thanh toán đồng thời truy cập vào bảng tỷ giá trong ứng dụng Spring Boot.
* Giữ nguyên phạm vi `private` của thuộc tính `exchangeRates` để bảo toàn tính bao đóng (**Encapsulation**), cung cấp một phương thức cập nhật tỷ giá an toàn.
* Xử lý chặt chẽ điều kiện biên đầu vào và cơ chế fallback nếu không tìm thấy tỷ giá phù hợp.

```java
package com.safepay.processor;

import java.util.Collections;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

public class PaymentProcessor {
    
    // 🛡️ OOP Encapsulation & Thread-safe: Khai báo final và khởi tạo bằng ConcurrentHashMap chống NullPointerException
    private final Map<String, Double> exchangeRates;

    // Constructor mặc định khởi tạo cấu trúc dữ liệu an toàn
    public PaymentProcessor() {
        this.exchangeRates = new ConcurrentHashMap<>();
    }

    /**
     * Xử lý tính toán số tiền thanh toán dựa trên tỷ giá tiền tệ.
     * @param currency Mã tiền tệ cần quy đổi (ví dụ: "USD", "EUR")
     * @param amount Số tiền gốc thực hiện thanh toán
     * @return Tổng số tiền sau quy đổi quy về double
     */
    public double processPayment(String currency, double amount) {
        // 🛡️ Kiểm duyệt dữ liệu biên đầu vào
        if (currency == null || currency.trim().isEmpty()) {
            throw new IllegalArgumentException("Mã tiền tệ thanh toán không được để trống hoặc null.");
        }
        if (amount < 0) {
            throw new IllegalArgumentException("Số tiền thực hiện thanh toán không được nhỏ hơn 0.");
        }

        // Lấy tỷ giá từ ConcurrentHashMap an toàn
        Double rate = exchangeRates.get(currency.toUpperCase());

        // 🛡️ Khử lỗi Auto-unboxing NPE: Nếu không tìm thấy tỷ giá phù hợp, ném ngoại lệ rõ ràng thay vì để crash ngầm
        if (rate == null) {
            throw new IllegalStateException("Hệ thống chưa cấu hình tỷ giá quy đổi cho đồng tiền: " + currency);
        }

        // Hoạt động an toàn tuyệt đối
        return amount * rate;
    }

    /**
     * Phương thức an toàn để cập nhật tỷ giá từ các phân hệ quản trị.
     * @param currency Mã tiền tệ
     * @param rate Tỷ giá quy đổi
     */
    public void updateExchangeRate(String currency, double rate) {
        if (currency == null || currency.trim().isEmpty() || rate <= 0) {
            throw new IllegalArgumentException("Dữ liệu cập nhật tỷ giá không hợp lệ.");
        }
        this.exchangeRates.put(currency.toUpperCase(), rate);
    }

    /**
     * 🛡️ Bảo toàn tính bao đóng: Trả về một Read-Only Map (Bản chỉ đọc) 
     * để ngăn các class bên ngoài tự ý dùng lệnh clear() hoặc thay đổi bảng tỷ giá nội bộ.
     */
    public Map<String, Double> getExchangeRates() {
        return Collections.unmodifiableMap(this.exchangeRates);
    }
}
```