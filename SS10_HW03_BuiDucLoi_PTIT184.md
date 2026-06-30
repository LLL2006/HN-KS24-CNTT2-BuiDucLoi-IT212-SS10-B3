# Bài 3: Đọc Hiểu Code & Cập Nhật Đặc Tả Hệ Thống

## Prompt cho Antigravity

```text
Bạn là một System Analyst. Dựa trên mã nguồn đã index, hãy phân tích đoạn code của CartService.addToCart và thực hiện hai nhiệm vụ cùng lúc:
1. Chỉ ra chính xác lỗ hổng logic trong hàm addToCart hiện tại.
2. Xuất ra danh sách Business Rules theo chuẩn SRS để Dev dùng làm căn cứ vá lỗi.

Ngữ cảnh:
- Code hiện tại lấy userId, productId, quantity và thêm/sửa CartItem.
- Hãy đặc biệt kiểm tra các trường hợp: quantity âm, quantity bằng 0, quantity vượt quá số lượng tồn kho, và sản phẩm không tồn tại.

Yêu cầu:
- Nêu rõ vị trí lỗi logic và nguyên nhân.
- Liệt kê Business Rules rõ ràng theo định dạng: ID, Tên quy tắc, Mô tả, Điều kiện tiền đề, Hành vi.
- Bao gồm quy tắc validate quantity và kiểm tra inventory trước khi ghi cart.
```

## Business Rules do AI trả về

```text
BR-01: Xác thực sản phẩm tồn tại
- Điều kiện tiền đề: Yêu cầu addToCart chứa productId.
- Hành vi: Nếu product không tồn tại, ném ResourceNotFoundException và không cập nhật giỏ hàng.

BR-02: Không cho phép quantity âm hoặc bằng 0
- Điều kiện tiền đề: Người dùng gửi giá trị quantity.
- Hành vi: Nếu quantity <= 0, trả về lỗi validate và không thực hiện cập nhật CartItem.

BR-03: Kiểm tra tồn kho trước khi thêm vào giỏ hàng
- Điều kiện tiền đề: Sản phẩm tồn tại và quantity > 0.
- Hành vi: Nếu quantity lớn hơn stock inventory của sản phẩm, trả về lỗi không đủ hàng và không ghi CartItem.

BR-04: Cộng dồn số lượng nếu sản phẩm đã có trong giỏ hàng
- Điều kiện tiền đề: CartItem hiện có tồn tại cho userId và productId.
- Hành vi: Cộng quantity mới vào quantity hiện tại, nhưng vẫn phải đảm bảo tổng quantity không vượt quá tồn kho.

BR-05: Lưu CartItem chỉ khi tất cả điều kiện hợp lệ
- Điều kiện tiền đề: Product tồn tại, quantity hợp lệ, và đủ tồn kho.
- Hành vi: Nếu các điều kiện đều đúng, tạo hoặc cập nhật CartItem và gọi cartRepository.save(item).
```
