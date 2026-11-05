# BÁO CÁO KIỂM THỬ PHẦN MỀM

## 1. Thông tin chung

| Thông tin | Chi tiết |
|---|---|
| Tên dự án | Portfolio cá nhân — Trịnh Kim Long |
| Sản phẩm | Website CV/portfolio tĩnh |
| Phiên bản | v1.0 |
| Ngày kiểm thử | 05/11/2026 |
| Người thực hiện/đánh giá | QA/QC — rà soát mã nguồn và chụp ảnh viewport bằng Chrome headless 156.0.8078.79 |
| Phạm vi | Rà soát `index.html`, CSS, README, release note, cấu trúc repository và giao diện ở ba viewport mô phỏng |
| Phương pháp | Kiểm tra tĩnh và kiểm tra trực quan bằng ảnh chụp viewport Chrome headless 156.0.8078.79; chưa kiểm thử trên thiết bị thật hoặc môi trường triển khai |

### Quy ước trạng thái

- **Đạt:** Đã xác nhận từ nội dung/mã nguồn hoặc trong điều kiện kiểm thử được ghi rõ.
- **Chưa đạt:** Có vấn đề cụ thể cần khắc phục trước khi bàn giao.
- **Cần cải thiện:** Chưa có đủ kiểm thử/minh chứng để kết luận, hoặc cần xác nhận thêm trong môi trường thực tế.

> Ảnh viewport được chụp bằng Chrome headless, không phải ảnh chụp từ thiết bị vật lý. Kết quả không thay thế kiểm thử trên thiết bị thật hoặc các trình duyệt khác.

## 2. Bảng tổng quan trạng thái

| # | Nhóm tiêu chí | Trạng thái | Tóm tắt |
|---:|---|---|---|
| 1 | Tính đúng đắn và mức độ đáp ứng yêu cầu chức năng | **Chưa đạt** | Các mục nội dung chính hiện diện; liên kết “Xem chi tiết” của dự án đều chưa có đích thực tế. |
| 2 | Giao diện, trải nghiệm người dùng và khả năng tương thích | **Cần cải thiện** | Đã kiểm tra trực quan ở viewport mobile, tablet và desktop bằng Chrome headless; chưa kiểm tra thiết bị thật hoặc khả năng tương thích đa trình duyệt. |
| 3 | Khả năng vận hành, xử lý lỗi và hiệu năng cơ bản | **Cần cải thiện** | README hướng dẫn chạy cục bộ và Docker; chưa thực thi kiểm thử vận hành, lỗi hoặc hiệu năng. |
| 4 | Bảo mật, quản lý cấu hình và dữ liệu | **Cần cải thiện** | Trang tĩnh, không thấy luồng backend trong phạm vi rà soát; chưa chạy quét bảo mật/secret và cần xem xét thuộc tính cho liên kết mở tab mới. |
| 5 | Chất lượng mã nguồn, cấu trúc repository và tài liệu bàn giao | **Cần cải thiện** | Có README, release note và AI change log; chưa có kiểm tra tự động hoặc xác nhận toàn diện tính nhất quán nội dung. |
| 6 | Khả năng triển khai, kiểm thử và cung cấp minh chứng | **Cần cải thiện** | Đã lưu ảnh minh chứng responsive; chưa triển khai thử hoặc lưu kết quả kiểm thử vận hành trên môi trường mục tiêu. |

## 3. Nội dung chi tiết theo tiêu chí

### 3.1. Tính đúng đắn và mức độ đáp ứng yêu cầu chức năng

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Hiển thị các phần Giới thiệu, Kỹ năng, Dự án và Liên hệ | **Đạt** | Có các section tương ứng trong `index.html`. |
| Điều hướng nội bộ đến các section | **Đạt** | Các mục menu liên kết tới `#about`, `#skills`, `#projects` và `#contact` trong `index.html`. Chưa kiểm tra thao tác thực tế trên trình duyệt. |
| Hiển thị danh sách dự án và ảnh minh họa | **Đạt** | Mã nguồn có các thẻ dự án và tham chiếu ảnh trong `assets/img/`; chưa xác nhận ảnh tải thành công khi chạy. |
| Liên kết “Xem chi tiết” dẫn tới nội dung dự án | **Chưa đạt** | Các liên kết trong thẻ dự án đang dùng `href="#"`, chưa mở trang hoặc nội dung chi tiết. |
| Liên kết email và hồ sơ mạng xã hội | **Cần cải thiện** | Có `mailto:` và URL GitHub/LinkedIn; chưa xác nhận địa chỉ, đích liên kết hoặc khả năng truy cập. |

### 3.2. Giao diện, trải nghiệm người dùng và khả năng tương thích

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Khai báo viewport cho thiết bị di động | **Đạt** | `index.html` có thẻ `meta viewport`. |
| Bố cục responsive tại các viewport mobile/tablet/desktop | **Đạt** | Đã chụp và kiểm tra trực quan ở 390×844, 768×1024 và 1440×1000 bằng Chrome headless; ảnh minh chứng nằm trong `docs/screenshots/`. |
| Ảnh giới hạn theo chiều rộng vùng chứa | **Đạt** | CSS đặt `img { max-width: 100%; height: auto; }`; ảnh hiển thị trong các viewport đã chụp. |
| Điều hướng, bố cục và khả năng đọc trên màn hình nhỏ | **Cần cải thiện** | Ảnh mobile cho thấy menu xuống dòng và nội dung chính hiển thị trong viewport 390×844; chưa thử thao tác bàn phím hoặc trên thiết bị thật. |
| Khả năng tương thích trình duyệt | **Cần cải thiện** | Đã kiểm tra Chrome headless 156.0.8078.79 ở các viewport nêu trên; chưa kiểm thử đa trình duyệt hoặc trên thiết bị vật lý. |
| Tôn trọng tùy chọn giảm chuyển động | **Đạt** | CSS có media query `prefers-reduced-motion: reduce`; cần xác nhận hành vi trực quan khi bật tùy chọn hệ điều hành. |

#### Minh chứng ảnh chụp responsive

Ảnh được chụp bằng Chrome headless 156.0.8078.79 ở các kích thước viewport mô phỏng sau:

| Thiết bị mô phỏng | Viewport | Minh chứng |
|---|---:|---|
| Mobile | 390×844 | [responsive-mobile-390x844.png](screenshots/responsive-mobile-390x844.png) |
| Tablet | 768×1024 | [responsive-tablet-768x1024.png](screenshots/responsive-tablet-768x1024.png) |
| Desktop | 1440×1000 | [responsive-desktop-1440x1000.png](screenshots/responsive-desktop-1440x1000.png) |

### 3.3. Khả năng vận hành, xử lý lỗi và hiệu năng cơ bản

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Chạy trang tĩnh theo hướng dẫn | **Cần cải thiện** | README hướng dẫn mở trực tiếp hoặc chạy Python HTTP server; chưa thực hiện lệnh và xác nhận trang tải thành công. |
| Phục vụ trang qua Docker/Nginx | **Cần cải thiện** | README có hướng dẫn chạy Docker; chưa chạy container hoặc xác nhận cổng truy cập. |
| Xử lý khi ảnh/tài nguyên không tải được | **Cần cải thiện** | Chưa thử đường dẫn sai hoặc mất tài nguyên; cần xác nhận giao diện dự phòng và thông báo phù hợp. |
| Xử lý liên kết không có đích | **Chưa đạt** | Các CTA “Xem chi tiết” hiện trỏ `#`, không cung cấp chức năng như nhãn liên kết hứa hẹn. |
| Đo hiệu năng tải trang | **Cần cải thiện** | Chưa đo thời gian tải, kích thước tài nguyên, Core Web Vitals hoặc kiểm tra mạng chậm. |

### 3.4. Bảo mật, quản lý cấu hình và dữ liệu

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Bề mặt xử lý dữ liệu phía máy chủ | **Đạt** | Theo README, đây là website tĩnh; trong phạm vi rà soát, không thấy luồng backend hoặc biểu mẫu gửi dữ liệu. Điều này không thay thế rà soát hạ tầng hosting. |
| Quản lý cấu hình và khóa bí mật | **Cần cải thiện** | Repository được rà soát không cho thấy cấu hình môi trường trong các tệp đã xem; chưa chạy quét toàn repository để phát hiện secret hoặc cấu hình nhạy cảm. |
| Liên kết ngoài mở tab mới | **Cần cải thiện** | Liên kết GitHub/LinkedIn có `target="_blank"` nhưng không khai báo `rel`; nên bổ sung `rel="noopener noreferrer"` và xác nhận hành vi. |
| Thu thập/lưu trữ dữ liệu cá nhân | **Cần cải thiện** | Chưa có kiểm thử mạng hoặc rà soát đầy đủ các dịch vụ bên ngoài; cần xác nhận không gửi dữ liệu ngoài dự kiến khi triển khai. |
| Quét lỗ hổng/phụ thuộc | **Cần cải thiện** | Chưa thực hiện công cụ quét bảo mật. README cho biết dự án không cần thư viện bên thứ ba, nhưng điều đó chưa thay thế việc kiểm tra tệp triển khai và môi trường hosting. |

### 3.5. Chất lượng mã nguồn, cấu trúc repository và tài liệu bàn giao

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Cấu trúc tệp chính và tài nguyên | **Đạt** | Có `index.html`, `assets/css/`, `assets/img/` và `docs/`; đường dẫn CSS/ảnh được khai báo tương đối. |
| Hướng dẫn cài đặt và chạy | **Đạt** | README mô tả mở trực tiếp, chạy bằng Python HTTP server và Docker. Chưa xác minh các hướng dẫn bằng thực thi. |
| Tài liệu phát hành | **Đạt** | Có `docs/RELEASENOTE.md` ghi phiên bản v1.0, chức năng, lỗi đã sửa và hạn chế. |
| Nhật ký thay đổi lớn do AI | **Đạt** | Có `docs/AI.LOG.md` với mục ghi nhận thay đổi release note v1.0. |
| Kiểm tra tĩnh/lint và kiểm thử tự động | **Cần cải thiện** | Chưa có kết quả lint, kiểm tra HTML/CSS hoặc bộ kiểm thử tự động được cung cấp trong phạm vi rà soát. |
| Tính nhất quán và độ chính xác nội dung | **Cần cải thiện** | Cần chủ sở hữu sản phẩm xác nhận thông tin hồ sơ, mô tả dự án, nhãn công nghệ và các liên kết trước khi phát hành. |

### 3.6. Khả năng triển khai, kiểm thử và cung cấp minh chứng

| Hạng mục kiểm tra | Trạng thái | Ghi chú/Minh chứng |
|---|---|---|
| Triển khai tĩnh không cần bước build | **Đạt** | README mô tả dự án không có bước biên dịch và có thể phục vụ trực tiếp bằng máy chủ tĩnh. Chưa thực hiện deploy. |
| Hướng dẫn triển khai cục bộ | **Đạt** | Có hướng dẫn Python HTTP server và Docker/Nginx trong README. |
| Kiểm thử trên môi trường mục tiêu | **Cần cải thiện** | Chưa xác định/xác nhận URL, hosting, cấu hình cache, HTTPS hoặc môi trường đích bàn giao. |
| Kết quả kiểm thử có thể tái hiện | **Cần cải thiện** | Có ghi nhận ba kích thước viewport để đối chiếu; chưa có log kiểm thử vận hành hoặc kết quả hiệu năng. |
| Minh chứng trực quan responsive | **Đạt** | Đã lưu ảnh chụp Chrome headless cho mobile 390×844, tablet 768×1024 và desktop 1440×1000 trong `docs/screenshots/`. |

## 4. Đánh giá tổng kết và đề xuất

### Nhận định chung

Sản phẩm có cấu trúc phù hợp với một website portfolio tĩnh và có các tài liệu cơ bản để giới thiệu, chạy cục bộ và mô tả phiên bản. Đã có ảnh minh chứng giao diện ở ba viewport mô phỏng bằng Chrome headless; chưa kiểm thử trên thiết bị vật lý, nhiều trình duyệt hoặc môi trường triển khai. Ngoài ra, các liên kết “Xem chi tiết” chưa có đích hoạt động.

**Mức độ sẵn sàng bàn giao: Cần cải thiện — chưa nên xác nhận nghiệm thu cuối cùng** cho tới khi xử lý liên kết dự án và hoàn tất các kiểm thử runtime tối thiểu.

### Vấn đề cần xử lý trước bàn giao

1. Thay `href="#"` ở các liên kết dự án bằng URL/trang chi tiết hợp lệ; nếu chưa có nội dung, bỏ liên kết hoặc đổi thành thành phần không gây hiểu nhầm là có thể mở.
2. Kiểm tra thủ công trên thiết bị thật và các trình duyệt mục tiêu; xác nhận menu, ảnh, liên kết nội bộ và không có nội dung tràn/che khuất.
3. Chạy thử ít nhất một phương thức phục vụ được README hướng dẫn; kiểm tra toàn bộ ảnh, CSS và đường dẫn trang.
4. Bổ sung `rel="noopener noreferrer"` cho liên kết ngoài dùng `target="_blank"`.
5. Xác nhận nội dung hồ sơ và URL mạng xã hội với chủ sở hữu sản phẩm.
6. Ghi lại phiên bản trình duyệt, thiết bị/môi trường, kết quả đạt/không đạt và bổ sung ảnh chụp thiết bị thật nếu quy trình bàn giao yêu cầu.

### Kiểm thử đề xuất để hoàn tất nghiệm thu

- Đối chiếu ảnh đã chụp tại viewport 390×844, 768×1024 và 1440×1000; bổ sung kiểm thử thiết bị thật nếu thuộc phạm vi nghiệm thu.
- Thử mở các mục điều hướng, email, GitHub, LinkedIn và từng dự án.
- Kiểm tra tải lại trang, tải trực tiếp bằng máy chủ HTTP và kiểm tra lỗi tài nguyên trong Developer Tools.
- Chạy kiểm tra HTML/CSS và rà soát lại các liên kết, nội dung, lỗi console trước khi phát hành.
- Cập nhật trạng thái và minh chứng của từng hạng mục sau khi thực hiện; chỉ chuyển sang **Đạt** khi có kết quả kiểm thử xác nhận.