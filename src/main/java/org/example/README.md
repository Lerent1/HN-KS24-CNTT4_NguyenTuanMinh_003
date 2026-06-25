## Phần 1:

# 1. Prompt
    Hãy đóng vai Software Architect.

    Phân tích đoạn code TicketingService dưới góc nhìn SOLID.
    
    Chỉ ra các vi phạm về thiết kế và đề xuất các Design Pattern phù hợp để:
    
    quản lý loại ghế
    quản lý khuyến mãi
    quản lý tích điểm
    quản lý thông báo
    
    Mục tiêu là khi thêm chương trình mới không phải sửa hàm bookTicket().
    ....code...

Kết quả AI phân tích
AI thường chỉ ra:

Trách nhiệm đang bị trộn lẫn

bookTicket() đang làm quá nhiều việc:

Tính giá ghế
Áp dụng khuyến mãi
Tính điểm thưởng
Gửi thông báo
Tạo vé

=> Vi phạm SRP.

OCP bị phá vỡ
if (s.getType().equals("VIP"))
else if (s.getType().equals("SWEETBOX"))

Thêm ghế PREMIUM:

else if (...)

=> phải sửa code.

Discount cũng vi phạm OCP
if (discountCode.equals("STUDENT"))
else if (discountCode.equals("FESTIVAL"))

Thêm:

NEWYEAR
BLACKFRIDAY
SUMMER

=> sửa code liên tục.

# 2: Bóc tách chiến lược tính giá ghế
Prompt 2:
Hãy refactor phần tính giá ghế bằng Strategy Pattern để có thể thêm loại ghế mới mà không sửa TicketingService.

Thiết kế AI đề xuất

- Interface
public interface SeatPricingStrategy {
double calculatePrice(double basePrice);
}

- Ghế thường
public class StandardSeatPricing
implements SeatPricingStrategy {

    @Override
    public double calculatePrice(double basePrice) {
        return basePrice;
    }
}

- VIP
public class VipSeatPricing
implements SeatPricingStrategy {

    @Override
    public double calculatePrice(double basePrice) {
        return basePrice + 20000;
    }
}

- SweetBox
public class SweetBoxSeatPricing
implements SeatPricingStrategy {
    @Override
    public double calculatePrice(double basePrice) {
        return basePrice + 50000;
    }
}

- Seat
public class Seat {
    private SeatPricingStrategy pricingStrategy;

    public double getPrice(double basePrice){
        return pricingStrategy.calculatePrice(basePrice);
    }
}

# 3: Bóc tách khuyến mãi
Prompt 3
Hãy refactor phần discountCode bằng Strategy Pattern và Factory Pattern.

- Interface:
public interface DiscountStrategy {
double apply(double total);
}

- Không giảm giá:
public class NoDiscount
implements DiscountStrategy {

    @Override
    public double apply(double total) {
        return total;
    }
}

- Student:
public class StudentDiscount
implements DiscountStrategy {

    @Override
    public double apply(double total) {
        return total * 0.9;
    }
}

- Festival:
public class FestivalDiscount
implements DiscountStrategy {

    @Override
    public double apply(double total) {
        return total - 40000;
    }
}

- Factory:
public class DiscountFactory {
    private Map<String, DiscountStrategy> discounts;

    public DiscountStrategy getStrategy(String code) {
        return discounts.getOrDefault(
                code,
                new NoDiscount());
    }
}

Khi thêm chương trình mới:
public class NewYearDiscount 

chỉ cần đăng ký vào Factory.

Không sửa TicketingService.

# Bước 4: Bóc tách tích điểm
Prompt 4

Hãy thiết kế Loyalty Point Engine để có thể thay đổi quy tắc tích điểm mà không sửa hệ thống đặt vé.

- Interface

public interface LoyaltyPolicy {
int calculatePoints(double total);
}

- Chính sách hiện tại

public class DefaultLoyaltyPolicy
implements LoyaltyPolicy {

    @Override
    public int calculatePoints(double total) {
        return (int)(total / 10000);
    }
}

- Dịp đặc biệt

public class DoublePointPolicy
implements LoyaltyPolicy {

    @Override
    public int calculatePoints(double total) {
        return (int)(total / 5000);
    }
}

Sau này:
- Tết: TetPointPolicy
- Sinh nhật: BirthdayPointPolicy

Không cần sửa logic đặt vé.

# 5: Bóc tách Notification
Prompt 5

Hãy tách cơ chế thông báo bằng Observer Pattern để có thể gửi Push Notification, Email hoặc SMS mà không sửa TicketingService.

- Interface:
public interface NotificationService {
void notify(User user, Ticket ticket);
}

- Push
public class PushNotificationService
implements NotificationService {

    @Override
    public void notify(User user, Ticket ticket) {
        System.out.println("Push sent");
    }
}

- Email
public class EmailNotificationService
implements NotificationService {

    @Override
    public void notify(User user, Ticket ticket) {
        System.out.println("Email sent");
    }
}

- SMS
public class SmsNotificationService
implements NotificationService {

    @Override
    public void notify(User user, Ticket ticket) {
        System.out.println("SMS sent");
    }
}

# 6: Refactor TicketingService
Sau khi bóc tách xong, yêu cầu AI:

Prompt 6:
Hãy viết lại TicketingService sử dụng Dependency Injection và các abstraction vừa tạo.

Mã nguồn mới:
public class TicketingService {

    private final DiscountFactory discountFactory;
    private final LoyaltyPolicy loyaltyPolicy;
    private final List<NotificationService> notifications;

    public TicketingService(
            DiscountFactory discountFactory,
            LoyaltyPolicy loyaltyPolicy,
            List<NotificationService> notifications) {

        this.discountFactory = discountFactory;
        this.loyaltyPolicy = loyaltyPolicy;
        this.notifications = notifications;
    }

    public Ticket bookTicket(
            User user,
            ShowTime show,
            List<Seat> seats,
            String discountCode) {

        double total = seats.stream()
                .mapToDouble(
                        seat -> seat.getPrice(
                                show.getBasePrice()))
                .sum();

        DiscountStrategy strategy =
                discountFactory.getStrategy(discountCode);

        total = strategy.apply(total);

        int points =
                loyaltyPolicy.calculatePoints(total);

        user.addPoints(points);

        Ticket ticket =
                new Ticket(user, show, seats, total);

        notifications.forEach(
                n -> n.notify(user, ticket));

        return ticket;
    }
}

## Phần 2:
# 1. prompt
   Bạn là Senior Spring Security Architect và Backend Troubleshooting Expert chuyên xử lý sự cố Production trong hệ thống Java Spring Boot.

Hãy thực hiện một phiên điều tra lỗi (Debug Session) như một Software Architect.

Không chỉ sửa lỗi, hãy phân tích nguyên nhân gốc rễ (Root Cause Analysis), luồng hoạt động của hệ thống và đề xuất kiến trúc xử lý lỗi phù hợp cho môi trường Enterprise.

Hệ thống sử dụng JWT Authentication với Spring Security.

Đây là đoạn code hiện tại:

package com.rikkei.security;

import io.jsonwebtoken.Jwts;
import jakarta.servlet.FilterChain;
import jakarta.servlet.ServletException;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import org.springframework.security.core.context.SecurityContextHolder;
import org.springframework.web.filter.OncePerRequestFilter;
import java.io.IOException;

public class JwtAuthenticationFilter extends OncePerRequestFilter {

private final String SECRET_KEY = "rikkei_secret_key_super_secure_do_not_share";

    @Overrideprotected void doFilterInternal(HttpServletRequest request, HttpServletResponse response, FilterChain filterChain)throws ServletException, IOException {

        String authHeader = request.getHeader("Authorization");

        if (authHeader != null && authHeader.startsWith("Bearer ")) {
            String token = authHeader.substring(7);

            String username = Jwts.parser()
                    .setSigningKey(SECRET_KEY)
                    .parseClaimsJws(token)
                    .getBody()
                    .getSubject();

            if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
                // Logic set Authentication vào SecurityContext (đã rút gọn)
            }
        }

        filterChain.doFilter(request, response);
    }
}

Khi JWT có chữ ký không hợp lệ, hệ thống sinh ra log:

io.jsonwebtoken.security.SignatureException: JWT signature does not match locally computed signature.
at io.jsonwebtoken.impl.DefaultJwtParser.parse(DefaultJwtParser.java:381)
at com.rikkei.security.JwtAuthenticationFilter.doFilterInternal(JwtAuthenticationFilter.java:45)
at org.springframework.web.filter.OncePerRequestFilter.doFilter(OncePerRequestFilter.java:119)
...

1. Mục tiêu: tìm giải pháp để bắt lỗi này một cách tập trung, ở tầng cao nhất của ứng dụng,
   dảm bảo mọi lỗi liên quan đến xác thục đều trả về một format Json đồng nhất
2. Chứng minh bằng cách đưa ra các đoạn code giải pháp và giải thích tại sao không nên chỉ
   dùng try-catch dơn thuần bên trong hàm filter

# 2. Xử lý tập trung JWT SignatureException trong Spring Security

# Vấn đề

Khi JWT không hợp lệ:

```java
Jwts.parser()
    .setSigningKey(SECRET_KEY)
    .parseClaimsJws(token);
```

hệ thống phát sinh:

```text
SignatureException: JWT signature does not match locally computed signature
```

Nếu bắt lỗi trực tiếp trong Filter:

```java
try {
    // parse token
} catch (Exception e) {
    response.setStatus(401);
    response.getWriter().write("Invalid Token");
}
```

thì:

* Filter phải tự xử lý lỗi.
* Khó tái sử dụng.
* Không thống nhất format JSON giữa các loại lỗi.
* Vi phạm nguyên tắc SRP.

---

## Giải pháp

### Bước 1: Tạo Custom Exception

```java
public class JwtAuthenticationException
        extends AuthenticationException {

    public JwtAuthenticationException(String message) {
        super(message);
    }
}
```

### Bước 2: Ném exception từ Filter

```java
try {

    Jwts.parser()
        .setSigningKey(SECRET_KEY)
        .parseClaimsJws(token);

} catch (SignatureException e) {

    throw new JwtAuthenticationException(
            "Invalid JWT Signature");
}
```

### Bước 3: Xử lý tập trung bằng AuthenticationEntryPoint

```java
@Component
public class CustomAuthenticationEntryPoint
        implements AuthenticationEntryPoint {

    @Override
    public void commence(
            HttpServletRequest request,
            HttpServletResponse response,
            AuthenticationException ex)
            throws IOException {

        response.setStatus(401);
        response.setContentType("application/json");

        response.getWriter().write("""
        {
            "status":401,
            "message":"%s"
        }
        """.formatted(ex.getMessage()));
    }
}
```

### Bước 4: Đăng ký trong SecurityConfig

```java
http.exceptionHandling(ex ->
        ex.authenticationEntryPoint(
                customAuthenticationEntryPoint));
```

---

## Kết quả

JWT sai chữ ký:

```json
{
  "status": 401,
  "message": "Invalid JWT Signature"
}
```

JWT hết hạn:

```json
{
  "status": 401,
  "message": "JWT Expired"
}
```

Tất cả lỗi xác thực đều trả về cùng một format JSON và được xử lý tập trung tại một nơi.

