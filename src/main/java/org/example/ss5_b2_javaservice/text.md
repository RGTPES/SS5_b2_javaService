Bài tập 1: Nguyên tắc cơ bản của REST
1. REST dùng danh từ số nhiều cho URL, không dùng động từ

Điều này là đúng. Trong REST API, URL nên dùng danh từ số nhiều để biểu diễn tài nguyên, còn hành động sẽ được thể hiện thông qua HTTP method như GET, POST, PUT, DELETE.

Ví dụ đúng:

GET /students
POST /students

Ví dụ sai:

GET /getStudents
POST /createStudent

Ở ví dụ đúng, /students là tài nguyên sinh viên. Việc lấy danh sách hay tạo mới sinh viên sẽ phụ thuộc vào method được sử dụng.

2. Ví dụ đúng và sai cho API quản lý sinh viên

Hai ví dụ đúng:

GET /students

Dùng để lấy danh sách tất cả sinh viên.

GET /students/1

Dùng để lấy thông tin chi tiết của sinh viên có id là 1.

Hai ví dụ sai:

GET /getAllStudents

Sai vì URL có chứa động từ get.

POST /createStudent

Sai vì URL có chứa động từ create, trong khi REST nên dùng danh từ để biểu diễn tài nguyên.

3. Các phương thức HTTP
   Method	Mục đích chính	Có body không?
   GET	Dùng để lấy dữ liệu từ server	Thường không có body
   POST	Dùng để tạo mới một tài nguyên	Thường có body
   PUT	Dùng để cập nhật toàn bộ tài nguyên	Thường có body
   PATCH	Dùng để cập nhật một phần tài nguyên	Thường có body
   DELETE	Dùng để xóa tài nguyên	Thường không có body

Nói ngắn gọn, GET dùng để đọc dữ liệu, POST dùng để thêm mới, PUT dùng để sửa toàn bộ, PATCH dùng để sửa một phần, còn DELETE dùng để xóa dữ liệu.

4. Phân biệt PUT và PATCH

Giả sử ban đầu có một sản phẩm:

{
"id": 1,
"name": "Bút bi",
"price": 5000
}

Nếu dùng:

PUT /products/1

với body:

{
"name": "Bút mực"
}

thì vì PUT là cập nhật toàn bộ tài nguyên, dữ liệu gửi lên đang bị thiếu trường price. Khi đó server có thể báo lỗi 400 Bad Request vì client gửi dữ liệu chưa đầy đủ. Nếu server vẫn cho cập nhật, trường price có thể bị mất hoặc chuyển thành null, nên cách xử lý này không an toàn.

Nếu dùng:

PATCH /products/1

với body:

{
"name": "Bút mực"
}

thì sản phẩm sau khi cập nhật sẽ là:

{
"id": 1,
"name": "Bút mực",
"price": 5000
}

Sự khác biệt là PUT dùng để thay thế toàn bộ tài nguyên, nên cần gửi đầy đủ thông tin. Còn PATCH chỉ cập nhật những trường được gửi lên, các trường không gửi sẽ được giữ nguyên.

5. Mã trạng thái HTTP
   Mã	Ý nghĩa	Tình huống ví dụ
   200	OK, yêu cầu được xử lý thành công	Gọi GET /students/1 và server trả về thông tin sinh viên
   201	Created, tạo mới dữ liệu thành công	Gọi POST /students để thêm một sinh viên mới
   204	No Content, xử lý thành công nhưng không trả về dữ liệu	Gọi DELETE /students/1 và xóa sinh viên thành công
   400	Bad Request, dữ liệu gửi lên không hợp lệ	Thêm sinh viên nhưng thiếu tên hoặc nhập sai định dạng
   404	Not Found, không tìm thấy tài nguyên	Gọi GET /students/999 nhưng không tồn tại sinh viên có id này
   500	Internal Server Error, lỗi bên trong server	Server bị lỗi code hoặc lỗi kết nối database