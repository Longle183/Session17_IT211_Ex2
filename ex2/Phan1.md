# PHẦN 1 - PHÂN TÍCH LOGIC LỖI JWTAUTHENTICATIONFILTER

## 1. Mô tả vấn đề

Trong hệ thống quản lý hàng tồn kho, các API được bảo vệ bằng JWT và Spring Security. Người dùng gửi JWT hợp lệ nhưng vẫn nhận lỗi 403 Forbidden hoặc không được xác thực.

Nguyên nhân nằm ở cách JwtAuthenticationFilter và JwtTokenProvider tương tác với nhau.

---

## 2. Phân tích đoạn mã lỗi

Trong JwtAuthenticationFilter:

```java
String jwt = getJwtFromRequest(request);

if (StringUtils.hasText(jwt) &&
    tokenProvider.validateToken(jwt, null)) {

    String username = tokenProvider.getUsernameFromJWT(jwt);

    UserDetails userDetails =
        userDetailsService.loadUserByUsername(username);
}
```

Tại đây phương thức:

```java
tokenProvider.validateToken(jwt, null)
```

được gọi với tham số thứ hai là null.

---

## 3. Điểm không nhất quán

Theo cách triển khai JwtTokenProvider trong tài liệu Lesson 3, phương thức validateToken thường có dạng:

```java
public boolean validateToken(String token,
                             UserDetails userDetails) {

    final String username =
        getUsernameFromJWT(token);

    return username.equals(
            userDetails.getUsername())
            && !isTokenExpired(token);
}
```

Phương thức này yêu cầu một đối tượng UserDetails hợp lệ để:

1. Lấy username từ UserDetails.
2. So sánh với username được giải mã từ JWT.
3. Kiểm tra token còn hiệu lực.

Tuy nhiên JwtAuthenticationFilter lại truyền:

```java
null
```

vào tham số userDetails.

Khi validateToken thực hiện:

```java
userDetails.getUsername()
```

sẽ xảy ra:

```java
NullPointerException
```

hoặc phương thức sẽ trả về false.

---

## 4. Hậu quả

Do validateToken trả về false hoặc phát sinh ngoại lệ:

```java
String username =
    tokenProvider.getUsernameFromJWT(jwt);
```

không được thực thi.

Hệ quả:

* UserDetails không được tải từ database.
* Authentication không được tạo.
* SecurityContextHolder không được cập nhật.
* Spring Security xem request là chưa xác thực.
* API trả về 401 Unauthorized hoặc 403 Forbidden.

---

## 5. Kết luận

Lỗi chính nằm ở việc gọi:

```java
tokenProvider.validateToken(jwt, null)
```

trước khi tải UserDetails.

JwtTokenProvider yêu cầu UserDetails để xác thực username trong token, vì vậy JwtAuthenticationFilter cần:

1. Trích xuất username từ JWT.
2. Tải UserDetails bằng UserDetailsService.
3. Gọi validateToken(jwt, userDetails).
4. Tạo Authentication.
5. Đưa Authentication vào SecurityContextHolder.

Sau khi sửa theo quy trình trên, JWT sẽ được xác thực đúng và người dùng có thể truy cập các API được bảo vệ.
