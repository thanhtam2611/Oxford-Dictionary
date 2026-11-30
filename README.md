# Oxford Picture Dictionary – 90 Days

Website: https://thanhtam2611.github.io/Oxford-Dictionary/

## Hướng dẫn hoàn thiện bằng 1 file ZIP

1. Tải file **oxford-site.zip** do ChatGPT cung cấp (17.8 MB).
2. Tại repository này, chọn **Add file → Upload files**, chọn **oxford-site.zip**, sau đó **Commit changes** lên nhánh `main`.
3. GitHub Actions tự chạy workflow **Install Oxford book images** để giải nén và thêm `index.html` cùng 238 ảnh vào `pages/`. Kiểm tra tab **Actions** để biết kết quả.
4. Mở **Settings → Pages**, đặt **Deploy from a branch**, nhánh **main**, thư mục **/(root)**, nhấn **Save**.
5. Mở đường dẫn website phía trên sau khi Pages báo xuất bản thành công.

Website hoạt động trực tiếp trên trình duyệt và không cần tải sách PDF. Tính năng gồm 90 ngày, trang ảnh sách, checklist, sổ từ vựng, giọng đọc và ôn tập. Dữ liệu học được lưu trong localStorage của từng trình duyệt. Hãy dùng nút sao lưu định kỳ.

**Lưu ý:** Gói ZIP chứa toàn bộ hình ảnh trang sách, nhưng từ vựng trên từng trang chưa được số hóa thành cơ sở dữ liệu có thể tìm kiếm; học viên ghi từ quan trọng vào sổ từ vựng cá nhân.
