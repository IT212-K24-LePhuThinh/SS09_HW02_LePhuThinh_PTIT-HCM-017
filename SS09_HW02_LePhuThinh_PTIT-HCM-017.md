# HW02 - Prompt tối ưu

## Prompt

```text
Vai trò: System Analyst.
Mục tiêu: Sinh Functional Requirements cho module Login.
Ngữ cảnh: Shop AI sử dụng JWT và RBAC.
Ràng buộc:
- Đặc tả đầy đủ luồng đăng nhập.
- Phân tích 3 ngoại lệ:
  1. Sai mật khẩu quá 5 lần.
  2. JWT hết hạn trong phiên làm việc.
  3. Tài khoản Inactive đăng nhập.
Định dạng:
- Functional Requirements
- Business Rules
- Exceptions
- Acceptance Criteria
```

## Functional Requirements

```text
FR-01 Người dùng nhập username/password.
FR-02 Kiểm tra tài khoản tồn tại.
FR-03 Kiểm tra trạng thái Active.
FR-04 Kiểm tra mật khẩu.
FR-05 Sai quá 5 lần → khóa tạm thời.
FR-06 Đăng nhập thành công sinh JWT.
FR-07 JWT hết hạn yêu cầu đăng nhập lại.
FR-08 RBAC xác thực quyền trước khi truy cập API.
```
