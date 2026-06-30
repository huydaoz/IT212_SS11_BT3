# Bài 3: Đọc Hiểu, Dò Lỗi & Tái Cấu Trúc Mã Nguồn

## I. Giải Thích Lý Do Thất Bại Của Prompt Cũ

### Prompt Cũ Không Hiệu Quả:
```
"Tìm lỗi và sửa code giúp tôi"
```

### Tại Sao Thất Bại?

| Nguyên Nhân | Chi Tiết | Hậu Quả |
|-----------|---------|---------|
| **Thiếu context nghiệp vụ** | Không nêu "từ 500.000 VNĐ trở lên ≥" | AI không biết rule là gì, chỉ thấy code |
| **Prompt quá mơ hồ** | "Tìm lỗi" có thể là lỗi cú pháp, logic, hoặc style | AI chọn dễ nhất: refactor `if-else` thành toán tử 3 ngôi |
| **Lỗi logic subtle** | Toán tử `>` vs `>=` không phải lỗi syntax, không "nhảy vào mắt" | AI tập trung vào style chứ không refactor lỗi toán tử |
| **Không ánh xạ business rule** | Không nêu rõ "500.000 là threshhold" để AI so sánh | AI không có reference point để kiểm tra |
| **Prioritize sai** | AI prioritize optimization (if-else → ternary) > logic checking | Refactor style được ưu tiên hơn fix bug |

### Mô Phỏng Output Thất Bại của AI:

```
Đầu vào (code cũ):
  if (order.getTotalAmount() > 500000) {
      applyFreeShip();
  } else {
      denyFreeShip();
  }

Output của prompt cũ (SAI - chỉ refactor style):
  order.getTotalAmount() > 500000 ? applyFreeShip() : denyFreeShip();
  
❌ LỖI LOGIC VẪN CÒN: Đơn hàng 500.000 VNĐ vẫn bị từ chối freeship!
✅ CHỈ THAY ĐỔI: Style code (if-else → ternary), không fix bug
```

---

## II. Prompt Nâng Cao Có Cung Cấp Business Rule

### Prompt Tối Ưu Mới:

```
Đóng vai Senior Backend Developer và Business Rules Auditor.

Mục tiêu: 
1. Kiểm tra xem code có tuân thủ business rule: "Đơn hàng từ 500.000 VNĐ trở lên (>=) mới được freeship"
2. Tìm ra lỗi logic nếu có và giải thích tại sao sai
3. Refactor hàm loại bỏ if-else thừa, đảm bảo logic đúng

Ngữ cảnh: Hệ thống TechShop, khách hàng khiếu nại: đơn 500.000 VNĐ bị từ chối freeship 
mặc dù nên được hưởng. Đây là lỗi khiến mất khách hàng.

Business Rule (Reference):
- Đơn hàng >= 500.000 VNĐ: Được freeship
- Đơn hàng < 500.000 VNĐ: Không được freeship
- Quy tắc: Dùng toán tử ">=" (bao gồm), KHÔNG dùng ">" (loại trừ)

Ràng buộc:
- Chỉ ra lỗi toán tử (nếu > thay vì >=)
- Refactor để loại bỏ if-else (dùng single return statement hoặc ternary)
- Giữ lại kiểm tra exception (nếu amount null)
- Thêm comment giải thích business rule và toán tử
- Không thêm logic mới ngoài freeship check

Định dạng output:
- Trước tiên: Giải thích ngắn gọn lỗi (1-2 dòng)
- Sau đó: Mã nguồn refactor trong code block Java
- Cuối cùng: Comment giải thích tại sao refactor như vậy

Code hiện tại cần sửa:
[Đoạn code bị lỗi]
```

---

## III. Phân Tích Lỗi & Mã Nguồn Refactor

### Đoạn Code Hiện Tại (Có Lỗi):

```java
public boolean checkFreeshipEligibility(Order order) {
    if (order == null) {
        throw new IllegalArgumentException("Order cannot be null");
    }
    
    if (order.getTotalAmount() > 500000) {  // ❌ LỖI: Dùng > thay vì >=
        return true;  // Eligible for freeship
    } else {
        return false;  // Not eligible for freeship
    }
}
```

### Lỗi Cụ Thể:

```
❌ LỖI: if (order.getTotalAmount() > 500000)
✅ ĐÚNG: if (order.getTotalAmount() >= 500000)

Ví dụ thực tế:
- Đơn hàng 500.000 VNĐ: logic "> 500000" → false (sai!)
- Đơn hàng 500.001 VNĐ: logic "> 500000" → true (đúng)

Theo business rule: "từ 500.000 VNĐ trở lên" = ">=", không phải ">"
```

### Mã Nguồn Refactor (Output của AI):

```java
/**
 * Checks if an order is eligible for freeship based on order amount.
 * 
 * Business Rule: Orders with total amount >= 500,000 VNĐ are eligible for freeship.
 * This is a threshold-based check where 500,000 VNĐ is the INCLUSIVE minimum.
 * 
 * @param order The order to check (must not be null)
 * @return true if order amount >= 500,000 VNĐ; false otherwise
 * @throws IllegalArgumentException if order is null
 */
public boolean checkFreeshipEligibility(Order order) {
    if (order == null) {
        throw new IllegalArgumentException("Order cannot be null");
    }
    
    // Business Rule: >= 500,000 VNĐ (INCLUSIVE threshold)
    // Using >= instead of > ensures orders at exactly 500,000 VNĐ qualify for freeship
    // Bug fix: Changed from ">" to ">=" to match business requirement
    final long FREESHIP_THRESHOLD = 500_000L;  // Named constant for clarity
    return order.getTotalAmount() >= FREESHIP_THRESHOLD;
}
```

---

## IV. Giải Thích Refactor

### Thay Đổi Chính:

| Thay Đổi | Lý Do |
|---------|-------|
| `>` → `>=` | **Bug fix**: Tuân thủ business rule "từ 500.000 trở lên" |
| `if-else` → single return | **Simplify**: Loại bỏ if-else thừa, tăng readability |
| Thêm `FREESHIP_THRESHOLD` constant | **Magic number elimination**: Dễ tìm kiếm, tái sử dụng |
| Thêm Javadoc chi tiết | **Documentation**: Giải thích tại sao dùng `>=`, không phải `>` |
| Thêm inline comment | **Maintainability**: Developer mới hiểu ngay business rule |

### So Sánh Trước-Sau:

```
TRƯỚC (Sai):
  if (order.getTotalAmount() > 500000) {  // BUG: > thay vì >=
      return true;
  } else {
      return false;  // WRONG: 500,000 VNĐ bị từ chối!
  }

SAU (Đúng):
  final long FREESHIP_THRESHOLD = 500_000L;
  return order.getTotalAmount() >= FREESHIP_THRESHOLD;  // CORRECT: >= 500,000
```

---

## V. Tại Sao Prompt Nâng Cao Hiệu Quả Hơn?

### So Sánh Prompt:

| Yếu Tố | Prompt Cũ | Prompt Nâng Cao |
|--------|----------|-----------------|
| **Context** | Không có | ✅ "Khách hàng khiếu nại đơn 500K bị từ chối" |
| **Business Rule** | Không nêu | ✅ "Nêu rõ >=, không phải >" |
| **Reference** | Không có | ✅ Cung cấp rule để AI so sánh |
| **Yêu cầu cụ thể** | Mơ hồ | ✅ "Chỉ ra lỗi toán tử", "refactor if-else" |
| **Priority** | Không rõ | ✅ "Bug fix prioritized, không chỉ style" |
| **Output** | Hỗn loạn | ✅ "Giải thích lỗi, sau đó refactor code" |

---

## VI. Bài Học Rút Ra

### Khi dò lỗi logic với AI:

✅ **DO:**
- Nêu rõ Business Rule / Requirement tham chiếu
- Cung cấp concrete example thất bại (500K case)
- Ghi rõ prioritize: logic bug > style optimization
- Yêu cầu giải thích ngắn **tại sao** là lỗi
- Dùng constant/named value thay vì magic number

❌ **DON'T:**
- Dùng prompt mơ hồ: "Tìm lỗi"
- Bỏ qua context: "Sửa code"
- Đặt yêu cầu chung chung không có reference
- Để AI tự quyết định prioritize
- Dùng magic number (500000) trực tiếp trong code

### 5 Thành Phần Prompt Được Áp Dụng:

1. ✅ **Role**: "Senior Backend Developer + Business Rules Auditor"
2. ✅ **Goal**: "Tìm lỗi logic + refactor + giải thích"
3. ✅ **Context**: "TechShop, khách hàng khiếu nại, business rule"
4. ✅ **Constraints**: Business Rule reference, >= not >, loại bỏ if-else
5. ✅ **Format**: "Giải thích lỗi, sau đó code block, sau đó comment"


