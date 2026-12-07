# JavaScript Labs – Phát triển ứng dụng TMĐT

## 1. Thông tin sinh viên

- **Họ và tên:** Trần Hoàng Tân
- **MSSV:** 87243020285
- **Lớp học phần:** 26C3INF50902701
- **Học phần:** Phát triển ứng dụng TMĐT
- **GitHub cá nhân:** [tanseo2983](https://github.com/tanseo2983)

## 2. Mục tiêu thực hành

Thực hành kiến thức nền tảng JavaScript, thao tác với DOM, xử lý sự kiện, kiểm tra biểu mẫu, sử dụng jQuery, tạo hiệu ứng và truy xuất dữ liệu bất đồng bộ. Vận dụng các kỹ thuật đã học vào phát triển website thương mại điện tử.

## 3. Danh sách bài thực hành

| Lab | Nội dung | Số Exercise | Mã nguồn | Trang thực hành |
| --- | --- | ---: | --- | --- |
| Lab 08 | JavaScript 1: Language Foundations | 11 | [Lab08](./Lab08/) | [Xem Lab 08](https://tanseo2983.github.io/ecommerce-ui-improvement/JavaScript-Labs/Lab08/) |
| Lab 09 | JavaScript 2: DOM and Events | 8 | [Lab09](./Lab09/) | [Xem Lab 09](https://tanseo2983.github.io/ecommerce-ui-improvement/JavaScript-Labs/Lab09/) |
| Lab 10 | JavaScript 3: jQuery | 10 | [Lab10](./Lab10/) | [Xem Lab 10](https://tanseo2983.github.io/ecommerce-ui-improvement/JavaScript-Labs/Lab10/) |
| **Tổng cộng** | | **29** | | |

- **Lab 08:** Biến, kiểu dữ liệu, Browser Console, String, Date, Math, Array, Function và Object.
- **Lab 09:** DOM Selection, quan hệ giữa các phần tử DOM, thay đổi nội dung, xử lý sự kiện, Debugger, Form và Form Validation.
- **Lab 10:** Tích hợp jQuery, Selectors, Events, chèn phần tử DOM, Animation, GET Requests và jqXHR Handling.

## 4. Cấu trúc thư mục

```text
JavaScript-Labs/
├── index.html            # Trang portfolio chính
├── Lab08/
│   ├── index.html        # Danh sách Exercise 8.1–8.11
│   ├── css/
│   ├── js/
│   ├── images/
│   ├── flags/
│   └── ...               # Các file HTML thực hành
├── Lab09/
│   ├── index.html        # Danh sách Exercise 9.1–9.8
│   ├── css/
│   ├── js/
│   ├── images/
│   ├── flags/
│   └── ...               # Các file HTML thực hành
├── Lab10/
│   ├── index.html        # Danh sách Exercise 10.1–10.10
│   ├── css/
│   ├── js/
│   ├── images/
│   └── ...               # Các file HTML thực hành
└── README.md
```

Các Exercise phát triển nối tiếp trên cùng mã nguồn sử dụng chung file HTML theo tài liệu thực hành (8.2–8.5, 9.5–9.6 và 10.1–10.2). Mỗi trang thể hiện phiên bản cuối cùng của bài thực hành tương ứng.

## 5. Hướng dẫn truy cập

- **Repository:** [ecommerce-ui-improvement](https://github.com/tanseo2983/ecommerce-ui-improvement)
- **GitHub Pages:** [JavaScript Labs](https://tanseo2983.github.io/ecommerce-ui-improvement/JavaScript-Labs/)

Truy cập trang chủ, chọn Lab 08, Lab 09 hoặc Lab 10, sau đó chọn Exercise cần xem. Đối với các bài sử dụng Browser Console, mở Developer Tools (F12) để quan sát kết quả.

Để chạy trên máy tính, tải hoặc clone repository, mở thư mục JavaScript-Labs bằng Visual Studio Code và mở index.html bằng Live Server.

Lưu ý: Exercise 10.9 và 10.10 phụ thuộc vào Web Service bên ngoài. Yêu cầu HTTP có thể bị chặn khi chạy trên GitHub Pages qua HTTPS; cần kiểm tra Console nếu dữ liệu không hiển thị. Các đường dẫn GitHub Pages trên là địa chỉ triển khai dự kiến, cần kiểm tra sau khi cập nhật repository.

## 6. Định hướng ứng dụng

Vận dụng JavaScript vào website bán đồ uống Trà Hỷ Phúc: gợi ý đồ uống theo khẩu vị, tùy chọn size và lượng đường/đá, tính giá, tính lượng calo dựa trên dữ liệu dinh dưỡng, đặt lại món yêu thích và cập nhật giỏ hàng không cần tải lại trang. Đây là định hướng phát triển, không phải các tính năng đã triển khai trong bộ Lab.
