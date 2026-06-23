# BÀI 2: THỰC HÀNH XÂY DỰNG THUẬT TOÁN KHUYẾN MÃI PHỨC TẠP

## Chain-of-Thought (CoT)

---

# 1. Phân tích bối cảnh

Trong các hệ thống thương mại điện tử, thứ tự tính toán chiết khấu, thuế và phí vận chuyển có ảnh hưởng trực tiếp đến:

* Doanh thu doanh nghiệp.
* Quy định kế toán.
* Quy định thuế.
* Tính công bằng với khách hàng.

Nếu thực hiện sai thứ tự:

* Thuế VAT có thể bị tính sai.
* Khách hàng được giảm nhiều hơn quy định.
* Hệ thống thất thoát doanh thu.
* Báo cáo tài chính không chính xác.

Do đó, bài toán này rất phù hợp với kỹ thuật **Chain-of-Thought (CoT)** vì AI phải suy luận tuần tự từng bước trước khi đưa ra kết quả cuối cùng.

---

# 2. Prompt CoT được thiết kế

## Vai trò (Role)

Bạn là chuyên gia thiết kế hệ thống thanh toán thương mại điện tử và kế toán tài chính.

## Bối cảnh (Context)

SpeedyCart cần tính tổng tiền đơn hàng với nhiều loại khuyến mãi và quy tắc tài chính khác nhau.

## Nhiệm vụ (Task)

Hãy suy luận từng bước theo phương pháp Chain-of-Thought.

### Bước 1

Tính tổng tiền gốc của giỏ hàng.

### Bước 2

Áp dụng giảm giá sản phẩm.

### Bước 3

Kiểm tra điều kiện áp dụng coupon.

### Bước 4

Áp dụng giảm giá thành viên.

### Bước 5

Kiểm tra điều kiện miễn phí vận chuyển.

### Bước 6

Tính phí vận chuyển.

### Bước 7

Tính VAT.

### Bước 8

Tính tổng tiền cuối cùng.

---

## Yêu cầu

* Giải thích từng bước.
* Ghi rõ công thức.
* Không bỏ qua bước trung gian.
* Thực hiện Dry-run bằng tay.
* Sinh mã Java sử dụng BigDecimal.

---

## Dữ liệu kiểm thử

* Sản phẩm A:

    * Giá: 400.000 VND
    * Số lượng: 2
    * Giảm giá: 10%

* Sản phẩm B:

    * Giá: 300.000 VND
    * Số lượng: 1
    * Không giảm.

* Coupon:

    * Giảm 50.000 VND.
    * Đơn tối thiểu 500.000 VND.

* Thành viên:

    * Gold giảm 5%.

* Khoảng cách giao hàng:

    * 12 km.

---

# 3. Minh chứng phản hồi AI

## Bước 1: Tính tổng tiền gốc

Công thức:

```text
Tổng gốc = Σ (Đơn giá × Số lượng)
```

Sản phẩm A:

```text
400.000 × 2 = 800.000
```

Sản phẩm B:

```text
300.000 × 1 = 300.000
```

Tổng:

```text
1.100.000 VND
```

---

## Bước 2: Giảm giá sản phẩm

Sản phẩm A giảm 10%.

```text
400.000 × 10% = 40.000
```

Hai sản phẩm:

```text
40.000 × 2 = 80.000
```

Tổng sau giảm:

```text
1.100.000 − 80.000
= 1.020.000 VND
```

---

## Bước 3: Áp dụng Coupon

Điều kiện:

```text
Đơn hàng ≥ 500.000
```

Thỏa mãn.

Giảm:

```text
50.000 VND
```

Tổng:

```text
1.020.000 − 50.000
= 970.000 VND
```

---

## Bước 4: Giảm giá thành viên Gold

Giảm:

```text
970.000 × 5%
= 48.500
```

Tổng:

```text
970.000 − 48.500
= 921.500 VND
```

---

## Bước 5: Kiểm tra miễn phí vận chuyển

Điều kiện:

```text
Sau chiết khấu > 1.000.000
```

Kết quả:

```text
921.500 < 1.000.000
```

Không được miễn phí.

---

## Bước 6: Tính phí vận chuyển

* 10 km đầu: 30.000
* 2 km tiếp theo:

```text
2 × 5.000 = 10.000
```

Phí ship:

```text
40.000 VND
```

---

## Bước 7: Tính VAT

VAT tính trên tiền hàng sau giảm giá:

```text
921.500 × 10%
= 92.150
```

---

## Bước 8: Tổng tiền cuối cùng

```text
921.500
+ 92.150
+ 40.000
= 1.053.650 VND
```

---

# Kết quả cuối cùng

| Thành phần    |   Giá trị |
| ------------- | --------: |
| Tổng gốc      | 1.100.000 |
| Giảm sản phẩm |    80.000 |
| Coupon        |    50.000 |
| Giảm Gold     |    48.500 |
| Sau giảm      |   921.500 |
| VAT           |    92.150 |
| Phí ship      |    40.000 |
| Tổng cuối     | 1.053.650 |

---

# 4. Java OrderCalculator

```java
import java.math.BigDecimal;
import java.math.RoundingMode;

public class OrderCalculator {

    private static final BigDecimal VAT_RATE =
            new BigDecimal("0.10");

    private static final BigDecimal GOLD_DISCOUNT =
            new BigDecimal("0.05");

    private static final BigDecimal FREE_SHIPPING_LIMIT =
            new BigDecimal("1000000");

    public BigDecimal calculateTotal(Order order) {

        BigDecimal subtotal =
                order.getSubtotal();

        BigDecimal productDiscount =
                order.getProductDiscount();

        BigDecimal afterProductDiscount =
                subtotal.subtract(productDiscount);

        BigDecimal coupon =
                order.getCouponDiscount();

        BigDecimal afterCoupon =
                afterProductDiscount.subtract(coupon);

        BigDecimal loyaltyDiscount =
                afterCoupon.multiply(GOLD_DISCOUNT);

        BigDecimal afterLoyalty =
                afterCoupon.subtract(loyaltyDiscount);

        BigDecimal shipping =
                calculateShipping(
                        order.getDistance(),
                        afterLoyalty);

        BigDecimal vat =
                afterLoyalty.multiply(VAT_RATE);

        return afterLoyalty
                .add(vat)
                .add(shipping)
                .setScale(
                        0,
                        RoundingMode.HALF_UP);
    }

    private BigDecimal calculateShipping(
            int distance,
            BigDecimal amount) {

        if (amount.compareTo(
                FREE_SHIPPING_LIMIT) > 0) {
            return BigDecimal.ZERO;
        }

        BigDecimal shipping =
                new BigDecimal("30000");

        if (distance > 10) {
            int extra = distance - 10;

            shipping = shipping.add(
                    new BigDecimal(extra * 5000));
        }

        return shipping;
    }
}
```

---

