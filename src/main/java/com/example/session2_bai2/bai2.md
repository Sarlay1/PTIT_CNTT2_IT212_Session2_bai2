# BÀI 2: Tối ưu Prompt (Bảo mật thông tin nhạy cảm)

## Prompt sau khi tối ưu

```text
Hãy viết một class Java tên là VNPayPaymentService để hỗ trợ tích hợp thanh toán với VNPay. Tuyệt đối không hardcode API Key, Secret Key hoặc bất kỳ thông tin nhạy cảm nào trong mã nguồn. Thay vào đó, hãy sử dụng System.getenv() để đọc khóa bí mật từ biến môi trường có tên VNPAY_HASH_SECRET.

Yêu cầu bổ sung:
- Nếu biến môi trường VNPAY_HASH_SECRET không tồn tại, null hoặc rỗng thì phải ném ra IllegalStateException với thông báo lỗi rõ ràng.
- Viết mã nguồn theo hướng an toàn, dễ bảo trì.
- Chỉ sử dụng dữ liệu mẫu, không sử dụng khóa bí mật thật.
- Trả về một class Java hoàn chỉnh có phương thức lấy Secret Key từ Environment Variable.
```

## Mã nguồn Java an toàn do AI sinh ra

```java
public class VNPayPaymentService {

    private static final String ENV_SECRET_KEY = "VNPAY_HASH_SECRET";

    /**
     * Lấy Secret Key từ Environment Variable.
     */
    private String getHashSecret() {
        String secret = System.getenv(ENV_SECRET_KEY);

        if (secret == null || secret.trim().isEmpty()) {
            throw new IllegalStateException(
                "Missing required environment variable: " + ENV_SECRET_KEY
            );
        }

        return secret;
    }

    /**
     * Ví dụ phương thức khởi tạo thanh toán.
     */
    public void createPayment() {

        String hashSecret = getHashSecret();

        // Thực hiện các bước xử lý thanh toán VNPay tại đây.
        // Ví dụ:
        // - Tạo request
        // - Ký dữ liệu bằng hashSecret
        // - Gửi request đến VNPay

        System.out.println("VNPay payment request initialized securely.");
    }
}
```
