# Bài 5: Khởi Tạo Workflow SRS Hoàn Chỉnh

## 1. Thiết kế luồng xử lý

### Input

- User ID
- Product ID đang xem
- Lịch sử mua hàng của người dùng
- Danh sách sản phẩm hiện có
- Trạng thái sản phẩm (Còn hàng/Hết hàng)

### Output

- Danh sách sản phẩm được đề xuất
- Mỗi sản phẩm gồm:
  - Product ID
  - Product Name
  - Price
  - Recommendation Score
  - Recommendation Reason

---

### Luồng xử lý (ASCII)

```text
Người dùng mở trang chi tiết sản phẩm
                │
                ▼
     Kiểm tra User đã đăng nhập?
        │                    │
      Có                     Không
        │                    │
        ▼                    ▼
Lấy lịch sử mua hàng     Gợi ý theo sản phẩm liên quan
        │
        ▼
Phân tích sản phẩm đã mua
        │
        ▼
Tìm các sản phẩm liên quan
        │
        ▼
Loại bỏ sản phẩm hết hàng
        │
        ▼
Sắp xếp theo độ phù hợp
        │
        ▼
Trả về danh sách sản phẩm gợi ý
```

---

# 2. Workflow Prompt

```text
Bạn là Senior System Analyst có nhiều kinh nghiệm xây dựng tài liệu SRS cho các hệ thống E-commerce sử dụng Java Spring Boot.

Bối cảnh:
Hệ thống Shop AI cần xây dựng module AI Product Recommendation.

Yêu cầu thô của khách hàng:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy phân tích yêu cầu này và xây dựng tài liệu SRS hoàn chỉnh.

Yêu cầu thực hiện:

Bước 1.
Phân tích nghiệp vụ và mô tả Use Case.

Bao gồm:
- Use Case Name
- Goal
- Actors
- Preconditions
- Trigger
- Main Flow
- Alternative Flow
- Exception Flow
- Post Conditions

Bước 2.
Viết Functional Requirements.

Bao gồm:
- Input
- Output
- Validation Rules
- Business Rules
- Edge Cases

Bước 3.
Thiết kế Data Dictionary sơ bộ.

Bao gồm:
- User
- PurchaseHistory
- Product
- Recommendation
- RecommendationResult

Định dạng:
Xuất kết quả bằng Markdown, chia thành từng mục rõ ràng.
Không viết mã nguồn Java.
```

---

# 3. Minh chứng chạy thực tế (Prompt sử dụng)

```text
User:

Bạn là Senior System Analyst có nhiều kinh nghiệm xây dựng tài liệu SRS cho các hệ thống E-commerce sử dụng Java Spring Boot.

Bối cảnh:
Hệ thống Shop AI cần xây dựng module AI Product Recommendation.

Yêu cầu thô của khách hàng:
"Tôi muốn hệ thống tự động gợi ý các sản phẩm liên quan khi người dùng đang xem một món đồ, dựa trên lịch sử mua hàng của họ."

Hãy phân tích yêu cầu này và xây dựng tài liệu SRS hoàn chỉnh.

Yêu cầu thực hiện:

1. Phân tích Use Case.
2. Viết Functional Requirements.
3. Thiết kế Data Dictionary.

Xuất kết quả bằng Markdown.
Không sinh mã nguồn Java.
```