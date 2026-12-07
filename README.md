# Postman-API-Test
Everything related to Swagger Petstore API testing project is put here

========================================================================
                 HƯỚNG DẪN KIỂM THỬ API VỚI POSTMAN
                     Dự án: KTPM's Project (Swagger Petstore)
========================================================================

1. GIỚI THIỆU TỔNG QUAN
------------------------------------------------------------------------
Bộ tài liệu kiểm thử tự động (API Automated Testing) này được xây dựng 
cho dịch vụ API Swagger Petstore, bao gồm các kịch bản kiểm thử (Test Cases) 
cho các module:
- /pet   : Quản lý thông tin thú cưng (Thêm, Sửa, Xóa, Tìm kiếm theo ID/Status).
- /user  : Quản lý người dùng (Đăng ký, Đăng nhập, Tra cứu, Xóa tài khoản).
- /store : Quản lý đơn hàng và tồn kho (Tạo đơn, Kiểm tra đơn hàng, Xóa đơn, Tồn kho).

Tệp đính kèm gồm:
- `KTPM's project.postman_collection.json`: Chứa bộ các Request và kịch bản Test Script.
- `Petstore_env.postman_environment.json` : Chứa các biến môi trường (Environment variables).


2. YÊU CẦU TIỀN ĐỀ (PREREQUISITES)
------------------------------------------------------------------------
- Tải và cài đặt ứng dụng Postman Desktop: https://www.postman.com/downloads/
- (Tùy chọn) Newman (nếu muốn chạy qua CLI/Terminal): `npm install -g newman`


3. HƯỚNG DẪN IMPORT VÀO POSTMAN
------------------------------------------------------------------------
Bước 1: Khởi động phần mềm Postman.
Bước 2: Chọn nút "Import" ở góc trên bên trái giao diện.
Bước 3: Chọn hoặc kéo-thả cả 2 tệp `.json` vào Postman:
        + KTPM's project.postman_collection.json
        + Petstore_env.postman_environment.json
Bước 4: Nhấn nút "Import" để hoàn tất.


4. CẤU HÌNH BIẾN MÔI TRƯỜNG (ENVIRONMENT)
------------------------------------------------------------------------
Sau khi import thành công, bạn cần cấu hình giá trị `base_url`:

1. Ở góc trên bên phải màn hình Postman, chọn Environment là "Petstore_env" 
   từ menu thả xuống (Dropdown).
2. Nhấn vào biểu tượng con mắt (Environment quick look) hoặc icon "Environments" 
   ở thanh bên trái.
3. Chọn chỉnh sửa (Edit) "Petstore_env" và gán giá trị sau:
   - `base_url`: https://petstore.swagger.io/v2  (Hoặc URL server API thực tế của bạn)
   - `api_key` : special-key (Hoặc API key dự phòng tùy chọn)
4. Nhấn "Save" (Ctrl + S) để lưu cấu hình.


5. HƯỚNG DẪN CHẠY KIỂM THỬ (TEST EXECUTION)
------------------------------------------------------------------------

--- CÁCH 1: CHẠY TỪNG REQUEST ĐƠN LẺ ---
1. Chọn một Request bất kỳ trong Collection (ví dụ: `/pet` -> `GET` -> `Check_pets_status`).
2. Đảm bảo môi trường "Petstore_env" đang được chọn.
3. Nhấn nút "Send".
4. Xem kết quả trả về tại tab "Test Results" phía dưới.

--- CÁCH 2: CHẠY TOÀN BỘ COLLECTION (COLLECTION RUNNER) ---
1. Nhấp chuột phải vào Collection "KTPM's project" -> Chọn "Run collection".
2. Chọn danh sách các Request bạn muốn thực thi (mặc định sẽ chọn tất cả).
3. Đảm bảo ở mục Environment bên phải đã chọn "Petstore_env".
4. Nhấn nút "Run KTPM's project".
5. Postman sẽ tự động chạy toàn bộ các Test Case và hiển thị bảng tổng hợp Pass/Fail.

--- CÁCH 3: CHẠY BẰNG NEWMAN (DÒNG LỆNH - CLI) ---
Chạy lệnh sau trên Terminal/Command Prompt:
  newman run "KTPM's project.postman_collection.json" -e "Petstore_env.postman_environment.json" --env-var "base_url=https://petstore.swagger.io/v2"


6. DANH SÁCH MỘT SỐ TEST CASE TIÊU BIỂU TRONG COLLECTION
------------------------------------------------------------------------
[PET MODULE]
- Check_pets_status  : Lấy danh sách Pet 'available', lưu danh sách ID vào biến.
- Pet_id             : Validate thông tin Pet theo ID (TC_PET_006).
- Pet_id_aaa         : Kiểm tra xử lý lỗi khi nhấp sai định dạng petID (TC_PET_007).
- Create_pets        : Thêm Pet mới và tự động lưu `pet_id` vào môi trường.
- Delete_pet         : Kiểm tra xóa thông tin Pet (TC_PET_011).

[USER MODULE]
- Create_user        : Đăng ký người dùng mới (TC_USER_001).
- user_wrong_password: Kiểm tra đăng nhập thất bại khi sai mật khẩu (TC_USER_003).
- Find_user_not_existing: Kiểm tra tra cứu người dùng không tồn tại (TC_USER_004).

[STORE MODULE]
- Order              : Tạo đơn đặt hàng mới (TC_STORE_001).
- Order_id_10        : Kiểm tra thông tin đơn hàng biên ID = 10 (TC_STORE_004).
- Follow_status_warehouse: Kiểm tra sự đồng bộ tồn kho 'sold' khi tạo Pet mới (TC_STORE_008).


7. MỘT SỐ LƯU Ý KHI CHẠY
------------------------------------------------------------------------
- Một số kịch bản test sử dụng các ID cố định (như 1001, 10, 1) dựa trên dữ liệu 
  mẫu của hệ thống Petstore Public, có thể cần đảm bảo server API chứa dữ liệu mẫu 
  này hoặc chạy Request tạo dữ liệu trước.
- Các kịch bản test tự động trích xuất dữ liệu (ví dụ: `pet_id`) sẽ tự động cập nhật 
  vào biến môi trường/biến collection trong suốt quá trình chạy.
========================================================================
