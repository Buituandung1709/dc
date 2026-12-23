## Các lệnh trong SQL
```sql
CREATE DATABASE <tên CSDL>;         --> Tạo CSDL mới

CREATE TABLE <tên bảng> (           --> Tạo bảng mới
  <tên trường> <kiểu dữ liệu>,      --> Tạo trường với kiểu dữ liệu
  ...
  <tên trường> <kiểu dữ liệu>       --> Trường cuối cùng không có dấu ,
);

ALTER TABLE <tên bảng>              --> Sửa thông tin bảng
  ADD PRIMARY KEY (<tên trường>);   --> Thêm trường làm khóa chính

USE <tên CSDL>;                     --> Chọn CSDL để sử dụng

SELECT <dữ liệu cần lấy>            --> Chọn dữ liệu cần lấy
  FROM <tên bảng>                   --> Từ bảng
  WHERE <điều kiện>                 --> Với điều kiện
  ORDER BY <tên trường>;            --> Sắp xếp

INSERT INTO <tên bảng> VALUES       --> Chèn vào bảng với giá trị
  (a, b, c,...),                    --> Các giá trị cách nhau bởi dấu phẩy, mỗi giá trị ứng với các trường của bảng theo thứ tự từ trái sang phải
  ...
  (a, b, c,...);                    --> Kết thúc bằng dấu ;

DELETE FROM <tên bảng>              --> Xóa từ bảng
  WHERE <điều kiện>;                --> Với điều kiện

UPDATE <tên bảng>                   --> Cập nhật bảng
  SET <tên trường> = <giá trị>      --> Đặt giá trị vào trường
  WHERE <điều kiện>;                --> Với điều kiện
```
## Kiểu dữ liệu trong SQL
```sql
CHAR (n)    --> Xâu kí tự có độ dài cố định n kí tự
VARCHAR (n) --> Xâu kí tự có độ dài không quá n kí tự
BOOLEAN     --> Chỉ có TRUE (1), FALSE (0)
INT         --> Số nguyên
REAL        --> Số thực
DATE        --> Ngày tháng, định dạng YYYY-MM-DD
TIME        --> Thời gian, định dạng HH:MM:SS
```
## Bài tập áp dụng (A4 và A5 chung đề)
### Câu 1: Vẽ bảng điểm cá nhân với 2 bản ghi. Xác định kiểu dữ liệu và khoá của bảng trên

**Trường hợp 1:** Bảng điểm 1 môn
| Mã học sinh | Họ tên | Điểm TX 1 | Điểm TX 2 | Điểm TX 3 | Điểm TX 4 | Điểm giữa kì | Điểm cuối kì |
|---|---|---|---|---|---|---|---|
| 0001 | Nguyễn Văn A | 8 | 8 | 8 | 8 | 8 | 8 |
| 0002 | Trần Thị B | 8 | 8 | 8 | 8 | 8 | 8 |

- Kiểu dữ liệu:
  + Mã học sinh: Xâu kí tự có độ dài tối đa là 4 kí tự
  + Họ tên: Xâu kí tự có độ dài tối đa là 128 kí tự
  + Điểm thường xuyên, điểm giữa kì, điểm cuối kì: Số thực
- Khóa chính: Mã học sinh

**Trường hợp 2:** Bảng điểm nhiều môn
| Mã học sinh | Họ tên | Điểm Toán | Điểm Văn | Điểm Anh |
|---|---|---|---|---|
| 0001 | Nguyễn Văn A | 8 | 8 | 8 |
| 0002 | Trần Thị B | 8 | 8 | 8 |

- Kiểu kí tự:
  + Mã học sinh: Xâu kí tự có độ dài tối đa là 4 kí tự
  + Họ tên: Xâu kí tự có độ dài tối đa là 128 kí tự
  + Điểm các môn: Số thực
- Khóa chính: Mã học sinh

### Câu 2: Tạo một cơ sở dữ liệu với bảng điểm trên
**Trường hợp 2:**
```sql
CREATE DATABASE a1k53;
```
```sql
USE a1k53;
```
```sql
CREATE TABLE bangdiem (
  mahs VARCHAR (4),
  hoten VARCHAR (128),
  diemtoan REAL,
  diemvan REAL,
  diemanh REAL
);
```
```sql
ALTER TABLE bangdiem ADD PRIMARY KEY (mahs);
```
```sql
INSERT INTO bangdiem VALUES 
  ('0001', 'Nguyễn Văn A', 8, 8, 8), 
  ('0002', 'Trần Thị B', 9, 9, 9);
```
```sql
SELECT * FROM bangdiem;
```
```sql
DESCRIBE bangdiem
```
