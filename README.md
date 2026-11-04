# Portfolio cá nhân - Trịnh Kim Long

## Mô tả
Website portfolio/CV cá nhân giới thiệu Trịnh Kim Long, định hướng Frontend Developer. Trang tổng hợp phần giới thiệu, kỹ năng, một số dự án tiêu biểu và thông tin liên hệ. Giao diện được thiết kế responsive để sử dụng trên điện thoại, máy tính bảng và máy tính.

## Chức năng

- Điều hướng nhanh đến các phần Giới thiệu, Kỹ năng, Dự án và Liên hệ.
- Trình bày thông tin cá nhân và định hướng nghề nghiệp.
- Hiển thị danh sách kỹ năng và các dự án tiêu biểu kèm hình ảnh, mô tả, nhãn công nghệ.
- Cung cấp liên kết email, GitHub và LinkedIn.
- Bố cục thích ứng với các kích thước màn hình khác nhau.

## Công nghệ

- HTML5: cấu trúc và nội dung trang.
- CSS3: giao diện, Flexbox, CSS Grid và responsive design.
- Python 3 (tùy chọn): chạy máy chủ HTTP phục vụ trang trong quá trình thử nghiệm.
- Docker và Nginx (tùy chọn): phục vụ trang web trong container.

Dự án hiện là website tĩnh, không có bước biên dịch, không cần Node.js/npm và không cần cài thư viện bên thứ ba.

## Yêu cầu môi trường

### Mở trực tiếp

- Windows, macOS hoặc Linux.
- Trình duyệt hiện đại như Chrome, Firefox, Edge hoặc Safari.
- Toàn bộ thư mục dự án, bao gồm `index.html` và thư mục `assets/`.

### Chạy bằng máy chủ cục bộ

- Python 3 đã được cài đặt và có thể gọi bằng lệnh `python`, `python3` hoặc `py`.
- Hoặc Docker Desktop (Windows/macOS) hay Docker Engine (Linux) nếu chạy bằng Docker.

## Cài đặt

Không cần cài dependency. Tải hoặc sao chép toàn bộ dự án về máy, sau đó mở terminal tại thư mục chứa `index.html`. Không di chuyển riêng file HTML vì trang cần các tài nguyên trong `assets/`.

### Windows (PowerShell)

```powershell
cd "E:\duong-dan\den\thu-muc-du-an"
```

### macOS

```bash
cd "/duong-dan/den/thu-muc-du-an"
```

### Linux

```bash
cd "/duong-dan/den/thu-muc-du-an"
```

Thay đường dẫn ví dụ phía trên bằng đường dẫn thư mục dự án trên máy của bạn.

## Cấu hình

Dự án không yêu cầu file cấu hình môi trường hay khóa API. Có thể chỉnh sửa trực tiếp:

- Nội dung, tiêu đề trang và thông tin liên hệ trong `index.html`.
- Màu sắc, kiểu chữ, khoảng cách và bố cục trong `assets/css/styles.css`.
- Hình ảnh trong `assets/img/`. Khi thay ảnh, cập nhật đường dẫn `src` tương ứng trong `index.html`.

Các đường dẫn tài nguyên hiện được viết tương đối, ví dụ `./assets/css/styles.css` và `./assets/img/avatar.jpg`. Hãy giữ nguyên cấu trúc thư mục hoặc sửa lại các đường dẫn nếu thay đổi vị trí tệp.

## Chạy thử

### Cách nhanh: mở bằng trình duyệt

Mở file `index.html` bằng trình duyệt. Cách này phù hợp để xem nội dung cơ bản.

### Chạy qua máy chủ HTTP cục bộ

Tại thư mục dự án, chạy một trong các lệnh sau. Nếu cổng `8000` đang được sử dụng, thay `8000` bằng một cổng khác.

Windows PowerShell:

```powershell
py -m http.server 8000
```

macOS hoặc Linux:

```bash
python3 -m http.server 8000
```

Nếu hệ thống không nhận lệnh trên, thử `python -m http.server 8000`. Sau đó mở [http://localhost:8000](http://localhost:8000) trong trình duyệt. Dừng máy chủ bằng `Ctrl+C`.

## Chạy bằng Docker

Cần cài và khởi động Docker trước. Lần đầu chạy, Docker cần tải image `nginx:alpine` từ registry; các lần sau có thể dùng image đã lưu trên máy.

Mở terminal tại thư mục gốc dự án và chạy lệnh phù hợp:

Windows PowerShell:

```powershell
docker run --rm --name portfolio-web -p 8080:80 --mount "type=bind,source=$($PWD.Path),target=/usr/share/nginx/html,readonly" nginx:alpine
```

macOS hoặc Linux:

```bash
docker run --rm --name portfolio-web -p 8080:80 --mount "type=bind,source=$(pwd),target=/usr/share/nginx/html,readonly" nginx:alpine
```

Truy cập [http://localhost:8080](http://localhost:8080). Dừng container bằng `Ctrl+C`. Lệnh trên mount thư mục hiện tại ở chế độ chỉ đọc vào Nginx, vì vậy không cần Dockerfile hoặc build image riêng.

## Thông tin liên hệ

- **Tác giả:** Trịnh Kim Long
- **Email:** [trinhkimlong948@gmail.com](mailto:trinhkimlong948@gmail.com)
- **GitHub:** [github.com/lt4463680-hue](https://github.com/lt4463680-hue)
- **LinkedIn:** [linkedin.com/in/trinhkimlong](https://linkedin.com/in/trinhkimlong)

---

© 2026 Trịnh Kim Long. Portfolio được xây dựng bằng HTML5 và CSS3.
