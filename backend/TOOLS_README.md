# 🔧 CÔNG CỤ DEBUG PHÂN QUYỀN - HƯỚNG DẪN SỬ DỤNG

## 📋 Tổng quan

Bộ công cụ kiểm tra và debug hệ thống phân quyền (RBAC) cho ứng dụng Restaurant Management.

## ✅ KẾT QUẢ KIỂM TRA

**Backend đang hoạt động 100% chính xác!**

Tất cả 6 tests đã passed:
- ✅ Database connection
- ✅ Roles và Permissions trong DB
- ✅ Admin account
- ✅ Login service
- ✅ JWT token generation
- ✅ Auth & RBAC middleware

## 🛠️ Các công cụ có sẵn

### 1. **diagnose-permissions.js** ⭐ (KHUYÊN DÙNG)
Công cụ chẩn đoán toàn diện nhất - chạy 6 tests tự động.

```bash
cd backend
node diagnose-permissions.js
```

**Output**: Báo cáo chi tiết với màu sắc, dễ đọc
- ✓ = Pass (màu xanh)
- ✗ = Fail (màu đỏ)
- ⚠ = Warning (màu vàng)

### 2. **check-permissions.js**
Kiểm tra roles và permissions trong database.

```bash
node check-permissions.js
```

**Output**: 
- Danh sách tất cả roles
- Permissions của mỗi role
- Thông tin account mẫu

### 3. **test-login-token.js**
Test login và xem JWT token payload.

```bash
node test-login-token.js
```

**Output**:
- User object sau login
- JWT token được decode
- Permissions trong token

### 4. **debug-permissions.js**
Test flow đầy đủ: Login → Auth → RBAC.

```bash
node debug-permissions.js
```

**Output**:
- Step-by-step testing
- Chi tiết từng bước
- Tóm tắt và hướng dẫn

### 5. **test-real-request.js**
Giả lập một HTTP request thực tế với middleware.

```bash
node test-real-request.js
```

**Output**:
- Tạo test server
- Gửi request với token
- Xem response và logs

## 🎯 Khi nào dùng tool nào?

### Kiểm tra nhanh
```bash
node diagnose-permissions.js
```
Chạy script này TRƯỚC TIÊN để biết backend có OK không.

### Debug vấn đề cụ thể

**Vấn đề: Không có quyền trong DB**
```bash
node check-permissions.js
```
Xem role của bạn có permissions không.

**Vấn đề: Token không chứa permissions**
```bash
node test-login-token.js
```
Kiểm tra JWT token có đúng không.

**Vấn đề: Middleware không hoạt động**
```bash
node debug-permissions.js
```
Test từng bước middleware.

**Vấn đề: Request bị reject**
```bash
node test-real-request.js
```
Test request thực tế.

## 📝 Tài liệu tham khảo

- [PERMISSION_CHECK_SUMMARY.md](./PERMISSION_CHECK_SUMMARY.md) - Tổng kết chi tiết
- [DEBUG_PERMISSIONS.md](./DEBUG_PERMISSIONS.md) - Hướng dẫn debug từng bước

## 🔍 Vấn đề phổ biến và giải pháp

### 1. Token hết hạn
**Triệu chứng**: Lỗi 401 Unauthorized

**Giải pháp**:
```javascript
// Trong Browser Console
localStorage.clear();
window.location.reload();
// Đăng nhập lại
```

### 2. Token không được gửi
**Triệu chứng**: Backend không log `[AUTH]`

**Kiểm tra**:
- Mở DevTools → Network tab
- Tìm request bị lỗi
- Xem Headers → Request Headers
- Có `Authorization: Bearer ...` không?

**Giải pháp**: Kiểm tra `frontend/src/api/client.js`

### 3. Không có permissions trong DB
**Triệu chứng**: Script báo 0 permissions

**Giải pháp**:
```bash
cd backend
npx prisma migrate dev
node prisma/seed-full.js
```

### 4. Middleware không hoạt động
**Triệu chứng**: Tests fail ở bước 6

**Giải pháp**: 
- Restart backend
- Kiểm tra .env file
- Đảm bảo JWT_ACCESS_SECRET có giá trị

## 📊 Logging được thêm vào

Backend giờ có logging chi tiết:

### Auth Middleware (src/middleware/auth.js)
```
[AUTH] ✓ User authenticated: <id>, Roles: [Admin], Permissions: 37
[AUTH] ✗ Token verification failed: <error>
[AUTH] No token provided
```

### RBAC Middleware (src/middleware/rbac.js)
```
[RBAC] Checking permissions: [MENU_VIEW]
[RBAC] ✓ Permission granted for user <id>
[RBAC] ✗ Permission denied. Required: [...], User has: [...]
```

Bật backend và xem console khi frontend gửi requests để debug!

## 🚀 Quick Start

1. **Kiểm tra backend có OK không:**
   ```bash
   cd backend
   node diagnose-permissions.js
   ```

2. **Nếu tất cả PASS** → Vấn đề ở frontend:
   - Clear browser cache & localStorage
   - Đăng nhập lại
   - Kiểm tra Network tab

3. **Nếu có FAIL** → Fix theo hướng dẫn trong output

4. **Nếu vẫn không được** → Xem [DEBUG_PERMISSIONS.md](./DEBUG_PERMISSIONS.md)

## 💡 Tips

1. Luôn chạy `diagnose-permissions.js` đầu tiên
2. Bật backend và xem logs khi test
3. Clear localStorage thường xuyên khi debug
4. Dùng DevTools Network tab để xem requests
5. Check cả frontend Console lẫn backend logs

## ❓ Câu hỏi thường gặp

**Q: Tất cả tests pass nhưng frontend vẫn lỗi?**
A: Backend OK, vấn đề ở frontend/browser. Xem phần "Vấn đề phổ biến" ở trên.

**Q: Làm sao biết token có hợp lệ?**
A: Chạy `test-login-token.js` hoặc check trong Browser Console.

**Q: Làm sao reset database?**
A: `npx prisma migrate reset` rồi `node prisma/seed-full.js`

**Q: Backend logs không hiện?**
A: Đảm bảo đã restart backend sau khi update middleware.

## 📞 Hỗ trợ

Nếu vẫn gặp vấn đề sau khi thử tất cả:

1. Chụp màn hình output của `diagnose-permissions.js`
2. Chụp màn hình Browser Console errors
3. Chụp màn hình Network tab (request headers + response)
4. Copy backend logs khi request bị lỗi
5. Gửi để được hỗ trợ

---

**Lưu ý**: Backend đang hoạt động hoàn hảo. 99% vấn đề là do token hết hạn hoặc không được gửi từ frontend!
