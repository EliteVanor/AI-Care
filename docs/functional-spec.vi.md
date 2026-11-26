# AI Care: Thiết kế chức năng (bản gốc, 2022)

Bản gốc tiếng Việt. Bản dịch tiếng Anh: [functional-spec.md](functional-spec.md). Ảnh minh họa tham khảo trong tài liệu gốc không được đưa vào repo.

Tab 1: Camera

- danh sách camera trong hộ gia đình tài khoản đang đăng nhập(Ấn vào từng cam sẽ xem được trực tiếp.).

- Các nút:

  - Thêm camera

  - Cài đặt

Tab 2: Cẩm nang (Giống như một blog chăm sóc sức khỏe)

- Danh sách các bài viết

- Người dùng có thể đăng bài, like, bình luận.

Có thể nó sẽ kiểu như thế này:



Tab 3: Thông báo

- List các thông báo cũ (Mỗi thông báo có ảnh và mô tả, thời gian…)

Tab 4 : Cá nhân

- Thông tin cá nhân kiểu này (Nhìn avt con heo cười v :\>\>)



- Cài đặt chung

- Thêm số điện thoại khẩn cấp

- Thêm nhắc nhở

- Đổi mật khẩu

- Trợ giúp và phản hồi

- Giới thiệu

1.  **Scenario chức năng xem camera:**

- Điều kiện : Người dùng đã đăng nhập

- Kích hoạt: Người dùng ấn vào một camera

- 1trên list các camera ở Tab Camera.

- Chuỗi sự kiện:

1.  Người dùng đã đăng nhập vào hệ thống và muốn xem trực tiếp camera nào đó.

2.  Người dùng chọn vào tab Camera.

3.  Hệ thống hiện ra danh sách camera đã kết nối bao gồm tên camera, hình ảnh camera, ghi chú.

4.  Người dùng click vào hình ảnh hoặc tên của camera nào đó.

5.  Hệ thống hiện ra giao diện xem video trực tiếp.

6.  Người dùng ấn back để thoát ra ngoài

<!-- -->

2.  **Scenario chức năng xem thông báo.**

- Điều kiện : Đối tượng giám sát gặp vấn đề về sức khỏe.

- Kích hoạt : Người dùng ấn vào tab thông báo hoặc ấn trực tiếp vào thông báo được gửi về điện thoại.

- Chuỗi sự kiện:

1.  Đối tượng được giám sát gặp vấn đề về sức khỏe

2.  Hệ thống nhận biết được dấu hiệu đó và gửi thông báo về cho điện thoại.

3.  Người dùng click vào thông báo đó.

4.  Hệ thống hiện ra tab thông báo bao gồm thông báo vừa gửi và những thông báo trước đó. Mỗi thông báo thì có hình ảnh lúc hệ thống phát hiện dấu hiệu và mô tả, ex: Ông Nguyễn Văn A đã bị ngã, ngất,... vào lúc 9h00. Bên dưới có 3 button là xem lại video lúc xảy ra dấu hiệu và button Xem camera trực tiếp hiện tại và button Xử lý tình huống.

5.  Người dùng ấn vào button xem lại video lúc xảy ra dấu hiệu.

6.  Hệ thống hiển thị ra Video quay lại lúc ông Nguyễn Văn A bị ngã.

7.  Người dùng back ra và ấn vào button xem camera trực tiếp.

8.  Hệ thống hiển thị giao diện xem camera trực tiếp.

9.  Người dùng phát hiện ông A vẫn đang nằm dưới đất.

10. Người dùng back ra và ấn vào button Xử lý tình huống.

11. Hệ thống hiển thị giao diện xử lý tình huống bao gồm Danh sách các số điện thoại đã được cài đặt từ trước, các số điện thoại của các trung tâm y tế, cấp cứu,… Bên dưới có hướng dẫn cách xử lý khi có người bị ngất.

12. Người dùng ấn vào sdt của trung tâm cấp cứu

13. Hệ thống liên lạc vào sdt đó.

<!-- -->

3.  **Scenario chức năng thêm camera**

> \- Điều kiện: Người dùng đã đăng nhập.
>
> \- Kích hoạt: Nút thêm Camera ở Tab Camera

\- Chuỗi sự kiện:

> 1- Người dùng ấn vào button Thêm camera ở Tab Camera
>
> 2- Hệ thống hiện ra giao diện thêm camera gồm các trường:
>
> \+ Tên Camera
>
> \+ Tài khoản
>
> \+ Mật khẩu
>
> \+ Nhà sản xuất
>
> \+ Stream Url
>
> \+ Thông tin Camera
>
> Bên dưới có 2 nút Thêm Camera và Hủy Bỏ
>
> 3- Người dùng điền thông tin và ấn vào nút Thêm camera
>
> 4- Hệ thống thông báo thêm camera thành công

4.  **Scenario chức năng đăng bài viết**

- Điều kiện: người dùng đã đăng nhập

- Kích hoạt: Ấn vào tab cẩm nang sau đó ấn vào dấu + ở góc

- Chuỗi sự kiện chính:

  - 1\. Nhập tiêu đề cho bài viết

  - 2\. Chọn cỡ chữ, kiểu chữ, nhập nội dung bài viết

  - 3\. Chèn ảnh vào bài viết

(Giao diện tương tự như ảnh ở trên)

- 4\. Có 3 nút Hủy - Lưu - Đăng

- 5\. Ấn Hủy -\> nội dung bị xóa và quay lại màn hình trước đó

Ấn Lưu -\> lưu bài đang viết dở và quay lại

Ấn Đăng -\> hệ thống thông báo “Bài viết của bạn đã được đăng và đang chờ admin duyệt”

5.  **Scenario chức năng thêm số điện thoại khẩn cấp:**

- Điều kiện: Người dùng đã đăng nhập

- Kích hoạt: Nút thêm số điện thoại khẩn cấp ở Tab Cá nhân

- Chuỗi sự kiện chính:

> 1- Người dùng ấn vào nút thêm sdt khẩn cấp ở tab cá nhân
>
> 2- Giao diện hiện ra với các trường nhập:

- Chọn Camera

- Tên

- Số điện thoại

- Mô tả

Bên dưới có 2 nút “Thêm” và “Hủy bỏ”

3- Người dùng nhập đủ thông tin và ấn vào nút Thêm

4- Hệ thống thông báo thêm thành công

- 

6.  **Scenario chức năng nhắc nhở (ex: uống thuốc, tập thể dục,...)**

- Điều kiện : Người dùng đã đăng nhập.

- Kích hoạt: Nút “Tạo nhắc nhở” ở tab cá nhân

- Chuỗi sự kiện chính:

> 1- Người dùng ấn vào Nút Tạo nhắc nhở ở Tab cá nhân
>
> 2- Giao diện hiện ra với các trường nhập:

- Chọn camera

- Chọn giờ

- Lặp lại (Tất cả các ngày, một lần, tùy chỉnh)

- Nhập thông điệp nhắc nhở

Bên dưới có 2 nút Thêm nhắc nhở và Hủy bỏ

3- Người dùng nhập đủ thông tin và ấn nút Thêm nhắc nhở

4- Hệ thống thông báo Thêm nhắc nhở thành công

5- Nếu ấn hủy bỏ thì back về giao diện tab Cá nhân

7.  **Scenario chức năng cài đặt thông tin cá nhân**

- Điều kiện: Người dùng đã đăng nhập

- Kích hoạt: Nút cập nhật hồ sơ ở Tab Cá Nhân

- Chuỗi sự kiện chính:

> 1- Người dùng ấn vào nút cập nhật hồ sơ
>
> 2- Hệ thống hiển thị giao diện gồm các trường nhập:

- Tên

- Ngày tháng năm sinh

- Giới tính

- Số điện thoại

- Email

- Địa chỉ

Bên dưới có nút lưu thông tin và Hủy bỏ

3- Người dùng điền đủ thông tin và ấn Lưu thông tin

4- Hệ thống thông báo “Sửa hồ sơ thành công”
