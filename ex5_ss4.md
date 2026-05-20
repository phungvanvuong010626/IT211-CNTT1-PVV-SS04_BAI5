**Phần 1 -- Thiết kế API Spec**

| **HTTP Method** | **Endpoint URL**                         | **Mô tả**                      | **Request Body / Param** | **Response**             |
|-----------------|------------------------------------------|--------------------------------|--------------------------|--------------------------|
| GET             | /api/v1/trips                            | Lấy danh sách tất cả chuyến xe | Không có                 | Danh sách chuyến xe      |
| GET             | /api/v1/trips/{tripId}                   | Lấy chi tiết chuyến xe theo ID | tripId trong URL         | Thông tin 1 chuyến xe    |
| GET             | /api/v1/trips/search?from=HaNoi&to=TPHCM | Tìm chuyến xe theo tuyến đường | Query Param: from, to    | Danh sách chuyến phù hợp |
| POST            | /api/v1/bookings                         | Đặt vé mới                     | JSON thông tin vé        | Vé đã đặt thành công     |
| DELETE          | /api/v1/bookings/{bookingId}             | Hủy vé đã đặt                  | bookingId trong URL      | Thông báo hủy vé         |
| PUT             | /api/v1/bookings/{bookingId}             | Cập nhật thông tin hành khách  | bookingId + JSON mới     | Vé sau khi cập nhật      |

**Chi tiết từng API**

**1. Lấy danh sách chuyến xe**

**Request**

GET /api/v1/trips

**Response**

\[  
{  
\"tripId\": \"T001\",  
\"from\": \"Ha Noi\",  
\"to\": \"TP.HCM\",  
\"price\": 850000  
}  
\]

**2. Lấy chi tiết chuyến xe theo ID**

**Request**

GET /api/v1/trips/T001

**Response**

{  
\"tripId\": \"T001\",  
\"from\": \"Ha Noi\",  
\"to\": \"TP.HCM\",  
\"price\": 850000  
}

**3. Tìm chuyến xe theo tuyến đường**

**Request**

GET /api/v1/trips/search?from=HaNoi&to=TPHCM

**Response**

\[  
{  
\"tripId\": \"T001\",  
\"from\": \"Ha Noi\",  
\"to\": \"TP.HCM\",  
\"price\": 850000  
}  
\]

**4. Đặt vé mới**

**Request**

POST /api/v1/bookings  
Content-Type: application/json

**Body**

{  
\"tripId\": \"T001\",  
\"passengerName\": \"Nguyen Van A\",  
\"phone\": \"0123456789\",  
\"seatNumber\": 12  
}

**Response**

{  
\"bookingId\": \"B001\",  
\"tripId\": \"T001\",  
\"passengerName\": \"Nguyen Van A\",  
\"phone\": \"0123456789\",  
\"seatNumber\": 12,  
\"status\": \"BOOKED\"  
}

**5. Hủy vé**

**Request**

DELETE /api/v1/bookings/B001

**Response**

{  
\"message\": \"Cancel booking successfully!\"  
}

**6. Cập nhật thông tin hành khách**

**Request**

PUT /api/v1/bookings/B001  
Content-Type: application/json

**Body**

{  
\"passengerName\": \"Tran Van B\",  
\"phone\": \"0987654321\"  
}

**Response**

{  
\"bookingId\": \"B001\",  
\"tripId\": \"T001\",  
\"passengerName\": \"Tran Van B\",  
\"phone\": \"0987654321\",  
\"seatNumber\": 12,  
\"status\": \"BOOKED\"  
}

**Phần 2 -- Giải thích quyết định thiết kế**

**1. Vì sao dùng GET cho lấy dữ liệu?**

Dùng:

GET

vì:

- chỉ đọc dữ liệu

- không thay đổi dữ liệu server

- đúng chuẩn RESTful

Áp dụng cho:

- lấy danh sách chuyến xe

- xem chi tiết chuyến xe

- tìm kiếm chuyến xe

**2. Vì sao dùng POST cho đặt vé?**

Dùng:

POST /api/v1/bookings

vì:

- tạo mới booking

- server sinh bookingId

- mỗi request tạo tài nguyên mới

POST phù hợp nhất cho chức năng tạo vé.

**3. Vì sao dùng DELETE cho hủy vé?**

Dùng:

DELETE

vì:

- mục đích là xóa/hủy tài nguyên

- REST API quy định DELETE cho thao tác xóa

**4. Vì sao dùng PUT cho cập nhật vé?**

Dùng:

PUT

vì:

- cập nhật thông tin booking đã tồn tại

- thay đổi dữ liệu hành khách

PUT phù hợp cho update toàn bộ thông tin cần sửa.

**5. Endpoint phân vân giữa PUT và PATCH**

Endpoint:

PUT /api/v1/bookings/{bookingId}

có thể phân vân giữa:

- PUT

- PATCH

**Vì sao cuối cùng chọn PUT?**

Vì bài toán yêu cầu:

Cập nhật thông tin hành khách

và dữ liệu cập nhật khá rõ ràng, đơn giản.

PUT dễ triển khai hơn cho bài tập cơ bản.

**Nếu dùng PATCH thì sao?**

PATCH phù hợp khi:

- chỉ cập nhật một phần dữ liệu

- không muốn gửi toàn bộ object

Ví dụ:

PATCH /api/v1/bookings/B001

{  
\"phone\": \"0999999999\"  
}
