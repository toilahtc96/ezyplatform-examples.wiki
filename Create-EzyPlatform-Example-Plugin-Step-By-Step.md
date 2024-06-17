# Hướng dẫn tạo 1 plugin qua nền tảng Ezyplatform

## Mục lục
1. [Chuẩn bị](#chuẩn-bị)
2. [Các bước cài đặt](#các-bước-cài-đặt)
3. [Tiến hành code](#tiến-hành-code)
4. [Kiểm tra và triển khai](#kiểm-tra-và-triển-khai)

## Chuẩn bị
1. JDK version 8 hoặc 11 ( hãy đảm bảo version của bạn nằm trong 2 version này để tránh các lỗi có thể phát sinh )
2. Maven
3. Mysql (Lưu ý: hãy cài đặt với version >= 5.7 để tránh lỗi phát sinh )
4. ezyplatform: Xem hướng dẫn tại đây: [Cài đặt Ezyplatform](https://youngmonkeys.org/ezyplatform/guides/install-ezyplatform?lang=vi)
5. ezyplatform SDK: Xem hướng dẫn tại đây: [cài đặt ezyplatform SDK](https://youngmonkeys.org/ezyplatform/guides/install-ezyplatform-sdk?lang=vi) 
## Các bước cài đặt
1. Nếu bạn import 1 plugin thì bạn cần cài đặt các phụ thuộc của nó từ ezyplatform Home trước bằng cách : [Hướng dẫn import 1 plugin](https://youngmonkeys.org/ezyplatform/guides/import-a-plugin-project?lang=vi)
2. Tạo 1 database với thông tin datasource.
3. Import dự án vào IDE và bắt đầu thực hiện phát triển
## Các lỗi có thể gặp trong khi phát triển plugin
### Lỗi phổ biến hay gặp khi sử dụng Intelij là : [Lỗi không nhận biến path variable](https://youngmonkeys.org/ezyplatform/guides/fix-intellij-not-recognizing-path-variable?lang=vi) 
## Tiến hành code
Tham khảo cấu hình của một plugin theo link [Kiến trúc của một plugin](https://youngmonkeys.org/ezyplatform/guides/ezyplatform-structure?lang=vi)
## Kiểm tra và triển khai
1. Kiểm tra module abc-admin-plugin: Chạy class Test và kiểm tra đường dẫn localhost:9090 (tùy theo cấu hình) để kiểm tra hoạt động của plugin
1. Đối với các module khác cũng chạy class Test tương tự