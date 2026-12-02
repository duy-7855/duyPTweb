# BÀI TẬP LỚN PHÁT TRIỂN WEB

**Đề tài:** Xây dựng hạ tầng máy chủ đa tên miền và tích hợp dịch vụ API bằng Docker, Nginx và Node-RED.

## THÔNG TIN SINH VIÊN

- Họ và tên: Nguyễn Văn Duy
- Mã sinh viên: K235480106010
- Lớp: K59KTP
- Học phần: Phát triển Web

---

# BÀI TẬP 1
# XÂY DỰNG HẠ TẦNG MÁY CHỦ VÀ TRIỂN KHAI ĐA TÊN MIỀN (MULTI-DOMAIN HOSTING)

## 1.1. Mục tiêu bài tập

Xây dựng môi trường máy chủ Linux sử dụng WSL Ubuntu, cài đặt và cấu hình Docker cùng Docker Compose để triển khai hệ thống nhiều dịch vụ.

Sử dụng Nginx để vận hành độc lập hai website thông qua hai tên miền phụ khác nhau. Sử dụng Cloudflare Tunnel để đưa các website lên Internet và cho phép người dùng truy cập bằng tên miền thực tế.

## 1.2. Môi trường và công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Hệ điều hành | Ubuntu trên WSL |
| Container | Docker |
| Điều phối container | Docker Compose |
| Web Server | Nginx |
| Backend service | Node-RED |
| Cơ sở dữ liệu | MariaDB |
| Quản trị cơ sở dữ liệu | phpMyAdmin |
| Kết nối Internet | Cloudflare Tunnel |

## 1.3. Chuẩn bị môi trường Linux

Sử dụng Windows Subsystem for Linux (WSL) để tạo môi trường Ubuntu phục vụ việc triển khai hệ thống.

Sau khi khởi động Ubuntu, tiến hành kiểm tra môi trường và các công cụ:

```bash
uname -a
docker --version
docker compose version
```

Các công cụ Docker và Docker Compose được sử dụng để quản lý và triển khai các dịch vụ trong hệ thống.

## 1.4. Xây dựng cấu trúc thư mục dự án

Tạo thư mục dự án `BTL_NguyenVanDuy_K235480106010` với các thành phần chính:

```text
BTL_NguyenVanDuy_K235480106010/
├── .gitignore
├── .env
├── README.md
├── docker-compose.yml
├── images/
├── nginx/
│   ├── nginx.conf
│   └── html/
│       ├── site1/
│       │   ├── index.html
│       │   └── anh-duy.jpg
│       └── site2/
│           ├── index.html
│           └── anh-duy.jpg
└── nodered/
    ├── flows.json
    ├── package.json
    └── settings.js
```

Thư mục `nginx` chứa cấu hình máy chủ web và mã nguồn giao diện của hai website.

Thư mục `nodered` chứa các luồng xử lý API.

Thư mục `images` lưu trữ hình ảnh minh chứng quá trình thực hiện.

Tệp `.env` lưu trữ các thông tin cấu hình nhạy cảm như mật khẩu và Cloudflare Tunnel Token. Tệp này được loại trừ khỏi Git thông qua `.gitignore`.

## 1.5. Cấu hình Docker Compose

Sử dụng Docker Compose để khai báo và quản lý năm dịch vụ chính:

1. Nginx: tiếp nhận và phân phối yêu cầu truy cập website.
2. Node-RED: cung cấp môi trường xây dựng API.
3. MariaDB: hệ quản trị cơ sở dữ liệu.
4. phpMyAdmin: quản lý cơ sở dữ liệu thông qua giao diện web.
5. Cloudflare Tunnel: kết nối hệ thống với tên miền công khai.

Đoạn cấu hình trong tệp `docker-compose.yml`:

```yaml
services:
  nginx:
    image: nginx:latest
    container_name: mon_ptweb_nginx
    restart: unless-stopped
    ports:
      - "8082:80"
    volumes:
      - ./nginx/nginx.conf:/etc/nginx/nginx.conf:ro
      - ./nginx/html:/usr/share/nginx/html:ro
    depends_on:
      - nodered

  nodered:
    image: nodered/node-red:latest
    container_name: mon_ptweb_nodered
    restart: unless-stopped
    ports:
      - "1881:1880"
    volumes:
      - ./nodered:/data

  mariadb:
    image: mariadb:latest
    container_name: mon_ptweb_mariadb
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mariadb_data:/var/lib/mysql
    ports:
      - "3300:3306"

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: mon_ptweb_phpmyadmin
    restart: unless-stopped
    environment:
      PMA_HOST: mariadb
      PMA_PORT: 3306
    ports:
      - "8081:80"
    depends_on:
      - mariadb

  cloudflared:
    image: cloudflare/cloudflared:latest
    container_name: mon_ptweb_cloudflared
    restart: unless-stopped
    command: tunnel --no-autoupdate run
    environment:
      TUNNEL_TOKEN: ${TUNNEL_TOKEN}
    depends_on:
      - nginx

volumes:
  mariadb_data:
```

Các thông tin bí mật được khai báo trong tệp `.env`, không ghi trực tiếp mật khẩu hoặc token vào mã nguồn công khai.

Sau khi hoàn thành cấu hình, sử dụng lệnh:

```bash
docker compose up -d
```

Để kiểm tra các container đang hoạt động, sử dụng:

```bash
docker ps
```

## 1.6. Cấu hình Nginx với Virtual Host

Nginx được sử dụng làm Web Server và phân phối yêu cầu truy cập đến hai website dựa trên tên miền.

Hệ thống sử dụng hai Virtual Host:

- Website 1: `site1.duy59kmt.id.vn`
- Website 2: `site2.duy59kmt.id.vn`

Mỗi website sử dụng một thư mục gốc độc lập.

Cấu hình tiêu biểu trong tệp `nginx/nginx.conf`:

```nginx
events {
}

http {
    server {
        listen 80;
        server_name site1.duy59kmt.id.vn;

        root /usr/share/nginx/html/site1;
        index index.html;

        location /api/ {
            proxy_pass http://nodered:1880;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            try_files $uri $uri/ =404;
        }
    }

    server {
        listen 80;
        server_name site2.duy59kmt.id.vn;

        root /usr/share/nginx/html/site2;
        index index.html;

        location /api/ {
            proxy_pass http://nodered:1880;

            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            try_files $uri $uri/ =404;
        }
    }
}
```

Trong cấu hình trên:

- `listen 80`: Nginx tiếp nhận yêu cầu HTTP.
- `server_name`: xác định tên miền của từng website.
- `root`: xác định thư mục chứa mã nguồn website.
- `index index.html`: xác định trang mặc định.
- `location /`: xử lý yêu cầu truy cập giao diện website.
- `location /api/`: chuyển tiếp yêu cầu API đến Node-RED.
- `proxy_pass`: định tuyến yêu cầu đến dịch vụ Node-RED.

## 1.7. Cấu hình tên miền bằng Cloudflare Tunnel

Sử dụng Cloudflare Tunnel để kết nối máy chủ đang chạy trong môi trường WSL với Internet.

Hai tên miền phụ được sử dụng:

- `https://site1.duy59kmt.id.vn`
- `https://site2.duy59kmt.id.vn`

Cloudflare Tunnel được cấu hình để chuyển tiếp yêu cầu truy cập từ các tên miền công khai đến dịch vụ Nginx.

Nhờ đó, người dùng có thể truy cập hai website thông qua Internet mà không cần mở trực tiếp cổng dịch vụ trên router.

## 1.8. Kiểm tra và đánh giá kết quả

Sau khi hoàn thành cấu hình, tiến hành kiểm tra hoạt động của hệ thống.

Các nội dung kiểm tra:

- Kiểm tra Docker và Docker Compose.
- Kiểm tra cấu hình Nginx.
- Kiểm tra trạng thái các container bằng `docker ps`.
- Truy cập Website 1 thông qua tên miền thật.
- Truy cập Website 2 thông qua tên miền thật.
- Kiểm tra khả năng kết nối từ Internet thông qua Cloudflare Tunnel.

Kết quả thực tế ghi nhận năm container chính gồm Nginx, Node-RED, MariaDB, phpMyAdmin và Cloudflare Tunnel đang hoạt động.

Hai website có thể truy cập bằng hai tên miền phụ riêng biệt.

## 1.9. Hình ảnh minh chứng Bài tập 1

### 1.9.1. Cấu hình Docker Compose

![Minh chứng cấu hình Docker Compose](images/compose.png)

### 1.9.2. Cấu hình Nginx

**Website 1:**

![Cấu hình Nginx Website 1](images/nginxweb1.png)

**Website 2:**

![Cấu hình Nginx Website 2](images/nginxweb2.png)

### 1.9.3. Kết quả hoạt động của các container

![Năm container Docker đang hoạt động](images/containers.png)

## 1.10. TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM BÀI TẬP 1

### a. Kết quả đạt được

Qua bài tập 1, em đã xây dựng được môi trường máy chủ Linux trên WSL Ubuntu, cài đặt và sử dụng Docker cùng Docker Compose để quản lý các dịch vụ.

Em đã cấu hình Nginx với hai Virtual Host độc lập, triển khai hai website thông qua hai tên miền phụ thực tế và sử dụng Cloudflare Tunnel để công khai hệ thống trên Internet.

Các dịch vụ chính của hệ thống đã được khởi chạy và kiểm tra hoạt động.

### b. Lỗi kỹ thuật và phương pháp khắc phục

**Lỗi định tuyến giữa hai website:**

Trong quá trình kiểm tra, có thời điểm yêu cầu truy cập Website 2 trả về nội dung Website 1.

Nguyên nhân liên quan đến việc cấu hình và kiểm tra tên miền trong Virtual Host chưa chính xác.

Phương pháp khắc phục là kiểm tra lại `server_name`, `root` và cấu hình từng khối `server` trong `nginx.conf`, sau đó kiểm tra lại nội dung trả về của từng website.

**Lỗi khi kiểm tra container:**

Khi sử dụng `docker compose ps`, một số container không xuất hiện trong danh sách của dự án Compose hiện tại.

Qua kiểm tra bằng `docker ps`, xác định các container MariaDB và phpMyAdmin vẫn đang hoạt động nhưng được tạo trong một lần triển khai hoặc dự án Compose khác.

Phương pháp xử lý là kiểm tra trạng thái container trước khi khởi chạy lại, tránh tạo các container trùng tên.

**Lỗi xung đột tên container:**

Khi triển khai lại MariaDB và phpMyAdmin, Docker thông báo tên container đã được sử dụng.

Em đã kiểm tra các container hiện có và xác định dịch vụ đã chạy, từ đó tránh tạo thêm container trùng tên không cần thiết.

### c. Bài học kinh nghiệm

Qua bài tập 1, em rút ra được các kinh nghiệm:

- Cần hiểu rõ vai trò của từng dịch vụ trong hệ thống Docker.
- Cần tổ chức thư mục và tệp cấu hình rõ ràng.
- Khi cấu hình Nginx phải xác định chính xác tên miền và thư mục gốc.
- Cần kiểm tra trạng thái container trước khi thực hiện các thao tác khởi chạy lại.
- Cần bảo vệ thông tin mật khẩu và token bằng biến môi trường.
- Cần kiểm tra hoạt động thực tế của website thông qua tên miền công khai.

Bài tập giúp em hiểu rõ hơn về cách xây dựng hạ tầng máy chủ, triển khai dịch vụ bằng container và vận hành nhiều website trên cùng một máy chủ.

---

# BÀI TẬP 2
# XÂY DỰNG VÀ TÍCH HỢP DỊCH VỤ API

## 2.1. Mục tiêu bài tập

Kế thừa hạ tầng máy chủ và hệ thống hai website đã xây dựng ở Bài tập 1, tiếp tục phát triển Backend API bằng Node-RED và tích hợp API vào giao diện Frontend.

Sử dụng các node HTTP In, Function và HTTP Response để xây dựng RESTful API đơn giản.

Sử dụng Nginx làm Reverse Proxy để chuyển tiếp yêu cầu API và sử dụng JavaScript Fetch để lấy dữ liệu JSON, hiển thị kết quả trực quan lên giao diện website.

## 2.2. Kế thừa hạ tầng Bài tập 1

Bài tập 2 sử dụng lại các thành phần đã triển khai ở Bài tập 1:

- Docker và Docker Compose.
- Nginx.
- Node-RED.
- Cloudflare Tunnel.
- Hai website với hai tên miền riêng biệt.

Nhờ kế thừa hạ tầng đã có, việc xây dựng và kiểm tra API được thực hiện trên hệ thống đang vận hành mà không cần triển khai lại toàn bộ môi trường.

## 2.3. Xây dựng Backend API bằng Node-RED

Node-RED được sử dụng để xây dựng các API tiếp nhận yêu cầu HTTP và trả về dữ liệu JSON.

Hệ thống triển khai hai API:

| Website | Phương thức | Endpoint |
|---|---|---|
| Website 1 | GET | `/api/site1/students` |
| Website 2 | GET | `/api/site2/students` |

Mỗi API sử dụng ba loại node chính:

1. HTTP In: tiếp nhận yêu cầu từ Client.
2. Function: xử lý dữ liệu và xây dựng kết quả JSON.
3. HTTP Response: trả kết quả về Client.

Sơ đồ xử lý:

```text
HTTP In
   |
   v
Function
   |
   v
HTTP Response
```

## 2.4. Xây dựng thuật toán xử lý dữ liệu

Trong node Function, sử dụng JavaScript để xây dựng danh sách sinh viên và tính toán các thông tin thống kê.

Các phép xử lý bao gồm:

- Tạo danh sách sinh viên.
- Tính tổng tiền bằng `reduce()`.
- Tính giá trị trung bình.
- Tìm sinh viên có số tiền cao nhất.
- Đóng gói kết quả thành đối tượng JSON.
- Thiết lập Content-Type là JSON.

### a. Function xử lý dữ liệu Website 1

Đoạn mã tiêu biểu:

```javascript
const dssv = [
    { name: "Nguyễn Văn Duy", money: 123 },
    { name: "Trần Văn An", money: 456 },
    { name: "Lê Văn Bình", money: 789 },
    { name: "Phạm Thị Hoa", money: 321 },
    { name: "Đỗ Văn Nam", money: 654 }
];

// Tính tổng tiền
const tongTien = dssv.reduce(
    (tong, sv) => tong + sv.money, 0
);

// Tính trung bình
const trungBinh = tongTien / dssv.length;

// Tìm sinh viên có số tiền cao nhất
const caoNhat = dssv.reduce(
    (max, sv) => sv.money > max.money ? sv : max
);

msg.payload = {
    ok: 1,
    website: "Website 1",
    dssv: dssv,
    thongKe: {
        soLuong: dssv.length,
        tongTien: tongTien,
        trungBinh: trungBinh,
        sinhVienCaoNhat: caoNhat
    }
};

msg.headers = {
    "Content-Type": "application/json; charset=utf-8"
};

return msg;
```

### b. Function xử lý dữ liệu Website 2

Đoạn mã tiêu biểu:

```javascript
const dssv = [
    { name: "Nguyễn Thị Mai", money: 900 },
    { name: "Vũ Văn Hùng", money: 800 },
    { name: "Bùi Thị Lan", money: 700 },
    { name: "Hoàng Văn Minh", money: 600 },
    { name: "Đặng Thị Hương", money: 500 },
    { name: "Phan Văn Long", money: 400 }
];

// Tính tổng tiền
const tongTien = dssv.reduce(
    (tong, sv) => tong + sv.money, 0
);

// Tính trung bình
const trungBinh = tongTien / dssv.length;

// Tìm sinh viên có số tiền cao nhất
const caoNhat = dssv.reduce(
    (max, sv) => sv.money > max.money ? sv : max
);

msg.payload = {
    ok: 1,
    website: "Website 2",
    dssv: dssv,
    thongKe: {
        soLuong: dssv.length,
        tongTien: tongTien,
        trungBinh: trungBinh,
        sinhVienCaoNhat: caoNhat
    }
};

msg.headers = {
    "Content-Type": "application/json; charset=utf-8"
};

return msg;
```

Hai Function sử dụng cùng thuật toán xử lý nhưng có danh sách sinh viên riêng cho từng website.

## 2.5. Cấu hình HTTP In và HTTP Response

### a. API Website 1

Cấu hình node HTTP In:

- Method: GET
- URL: `/api/site1/students`

Node HTTP In kết nối đến Function xử lý dữ liệu, sau đó chuyển kết quả đến HTTP Response.

### b. API Website 2

Cấu hình node HTTP In:

- Method: GET
- URL: `/api/site2/students`

Node HTTP In kết nối đến Function xử lý dữ liệu Website 2 và trả kết quả thông qua HTTP Response.

## 2.6. Định tuyến API qua Reverse Proxy bằng Nginx

Để Frontend có thể gọi API thông qua cùng tên miền, Nginx sử dụng `location` và `proxy_pass` để chuyển tiếp yêu cầu đến Node-RED.

Đoạn cấu hình:

```nginx
location /api/ {
    proxy_pass http://nodered:1880;

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

Cấu hình này được sử dụng trong cả hai Virtual Host.

Nginx tiếp nhận yêu cầu từ trình duyệt và chuyển tiếp đến Node-RED thông qua tên dịch vụ nội bộ Docker là `nodered`.

Việc sử dụng cùng tên miền và giao thức HTTPS cho giao diện website và đường dẫn API giúp tránh các vấn đề CORS và Mixed Content trong trường hợp triển khai này.

## 2.7. Tích hợp API vào Frontend bằng JavaScript Fetch

JavaScript Fetch được sử dụng để gửi yêu cầu đến API, nhận dữ liệu JSON và cập nhật giao diện website.

### a. Tích hợp API Website 1

Đoạn mã thực tế trong `nginx/html/site1/index.html`:

```javascript
function layDuLieu() {
    document.getElementById("thongbao").innerText =
        "Đang lấy dữ liệu...";

    fetch("/api/site1/students")
        .then(response => {
            if (!response.ok) {
                throw new Error("API trả về lỗi");
            }

            return response.json();
        })

        .then(data => {
            console.log("Dữ liệu API:", data);

            if (data.ok === 1 && Array.isArray(data.dssv)) {

                document.getElementById("thongbao").innerText =
                    "Lấy dữ liệu thành công!";

                let html = "";

                data.dssv.forEach(function(sv, index) {
                    html += `
                        <tr>
                            <td>${index + 1}</td>
                            <td>${sv.name}</td>
                            <td>${sv.money}</td>
                        </tr>
                    `;
                });

                document.getElementById("danhsach").innerHTML = html;

                const tk = data.thongKe;

                if (tk) {
                    document.getElementById("thongke").style.display =
                        "block";

                    document.getElementById("soluong").innerText =
                        "Số lượng sinh viên: " + tk.soLuong;

                    document.getElementById("tongtien").innerText =
                        "Tổng tiền: " + tk.tongTien;

                    document.getElementById("trungbinh").innerText =
                        "Tiền trung bình: " + tk.trungBinh;
                }
            }
        });
}
```

Chức năng:

- Gửi yêu cầu GET đến API Website 1.
- Kiểm tra trạng thái phản hồi.
- Chuyển dữ liệu nhận được thành JSON.
- Duyệt danh sách sinh viên bằng `forEach()`.
- Hiển thị danh sách và các thông tin thống kê lên giao diện.

### b. Tích hợp API Website 2

Đoạn mã thực tế trong `nginx/html/site2/index.html`:

```javascript
function goiAPI() {
    document.getElementById("thongbao").textContent =
        "Đang lấy dữ liệu...";

    document.getElementById("ketqua").textContent =
        "Đang tải...";

    fetch("/api/site2/students")
        .then(function(response) {
            if (!response.ok) {
                throw new Error("HTTP Error: " + response.status);
            }

            return response.json();
        })

        .then(function(data) {
            console.log(data);

            if (data.ok !== 1 || !Array.isArray(data.dssv)) {
                throw new Error("Dữ liệu API không đúng định dạng.");
            }

            document.getElementById("thongbao").textContent =
                "Lấy dữ liệu thành công!";

            document.getElementById("json").textContent =
                JSON.stringify(data, null, 4);

            let html = "";

            data.dssv.forEach(function(sv, index) {
                html += `
                    <div class="student">
                        <strong>Sinh viên ${index + 1}</strong>
                        <br>
                        Tên: ${sv.name}
                        <br>
                        Money: ${sv.money}
                    </div>
                `;
            });

            document.getElementById("ketqua").innerHTML = html;

            if (data.thongKe) {
                document.getElementById("soluong").textContent =
                    data.thongKe.soLuong;

                document.getElementById("tongtien").textContent =
                    data.thongKe.tongTien;

                document.getElementById("trungbinh").textContent =
                    Number(data.thongKe.trungBinh).toFixed(2);

                let caoNhat = data.thongKe.sinhVienCaoNhat;

                document.getElementById("caonhat").textContent =
                    caoNhat
                        ? caoNhat.name + " (" + caoNhat.money + ")"
                        : "Chưa có";
            }
        })

        .catch(function(error) {
            console.error(error);

            document.getElementById("thongbao").textContent =
                "Có lỗi khi gọi API.";

            document.getElementById("ketqua").textContent =
                "Không gọi được API: " + error.message;
        });
}
```

Chức năng:

- Gửi yêu cầu GET đến API Website 2.
- Nhận và kiểm tra dữ liệu JSON.
- Hiển thị dữ liệu JSON trên giao diện.
- Hiển thị danh sách sinh viên.
- Hiển thị số lượng, tổng tiền, trung bình và sinh viên có giá trị cao nhất.
- Sử dụng `catch()` để xử lý lỗi khi gọi API.

## 2.8. Kiểm tra kết quả API

Hai API được kiểm tra trực tiếp trên trình duyệt thông qua tên miền công khai.

**API Website 1:**

`https://site1.duy59kmt.id.vn/api/site1/students`

Kết quả trả về là dữ liệu JSON gồm trạng thái, tên website, danh sách sinh viên và các thông tin thống kê.

**API Website 2:**

`https://site2.duy59kmt.id.vn/api/site2/students`

Kết quả trả về là dữ liệu JSON của Website 2 với danh sách sinh viên và các thông tin thống kê tương ứng.

## 2.9. Kết quả thực hiện Bài tập 2

Sau khi hoàn thành việc xây dựng Backend API và tích hợp Frontend:

- Hai API GET hoạt động theo đúng endpoint đã cấu hình.
- Node-RED xử lý dữ liệu và trả về JSON.
- Nginx chuyển tiếp các yêu cầu API đến Node-RED.
- JavaScript Fetch nhận dữ liệu từ API.
- Website 1 hiển thị danh sách sinh viên và thống kê.
- Website 2 hiển thị danh sách sinh viên, dữ liệu JSON và các thông tin thống kê.
- Hai website hoạt động thông qua tên miền thật.

Các API hiện sử dụng dữ liệu được khai báo và xử lý trực tiếp trong Function của Node-RED; MariaDB là dịch vụ được triển khai trong hạ tầng Bài tập 1, chưa được tích hợp làm nguồn dữ liệu cho hai API này.

## 2.10. Hình ảnh minh chứng Bài tập 2

### 2.10.1. Giao diện Website 1

![Giao diện Website 1](images/website1.png)

### 2.10.2. Giao diện Website 2

![Giao diện Website 2](images/website2.png)

### 2.10.3. Luồng xử lý API trên Node-RED

**API Website 1:**

![Luồng Node-RED Website 1](images/nodered1.png)

**API Website 2:**

![Luồng Node-RED Website 2](images/nodered2.png)

### 2.10.4. Kết quả trả về của API

**API Website 1:**

![Kết quả API Website 1](images/api1.png)

**API Website 2:**

![Kết quả API Website 2](images/api2.png)

## 2.11. TỔNG KẾT VÀ BÀI HỌC KINH NGHIỆM BÀI TẬP 2

### a. Kết quả đạt được

Qua bài tập 2, em đã xây dựng được hai API bằng Node-RED sử dụng các node HTTP In, Function và HTTP Response.

Em đã tự thiết kế thuật toán xử lý dữ liệu bằng JavaScript để tính tổng tiền, giá trị trung bình và tìm sinh viên có số tiền cao nhất.

Bên cạnh đó, em đã cấu hình Nginx làm Reverse Proxy để chuyển tiếp yêu cầu API và tích hợp JavaScript Fetch vào hai website để nhận dữ liệu JSON và hiển thị kết quả trực quan.

### b. Lỗi kỹ thuật và phương pháp khắc phục

**Lỗi định tuyến API:**

Trong quá trình tích hợp, việc cấu hình đường dẫn API và định tuyến giữa Nginx với Node-RED cần được kiểm tra chính xác.

Phương pháp khắc phục là kiểm tra lại đường dẫn trong node HTTP In, cấu hình `location /api/` và địa chỉ `proxy_pass` trong Nginx.

**Lỗi khi nhận dữ liệu JSON:**

Khi Frontend nhận dữ liệu từ API, cần đảm bảo phản hồi có định dạng JSON hợp lệ và các thuộc tính dữ liệu đúng với cấu trúc mà JavaScript sử dụng.

Phương pháp xử lý là kiểm tra trạng thái HTTP, sử dụng `response.json()` và kiểm tra các thuộc tính `ok`, `dssv`, `thongKe` trước khi hiển thị.

**Lỗi khi hiển thị dữ liệu:**

Nếu tên thuộc tính hoặc cấu trúc dữ liệu giữa Backend và Frontend không thống nhất, nội dung có thể không hiển thị đúng.

Phương pháp khắc phục là kiểm tra dữ liệu JSON trả về từ Node-RED và điều chỉnh cách truy cập thuộc tính trong JavaScript.

### c. Bài học kinh nghiệm

Qua bài tập 2, em rút ra được các kinh nghiệm:

- Hiểu rõ quy trình xử lý yêu cầu HTTP trong Node-RED.
- Biết cách sử dụng HTTP In, Function và HTTP Response để xây dựng API.
- Biết sử dụng JavaScript để xử lý và thống kê dữ liệu.
- Hiểu cách Nginx hoạt động như một Reverse Proxy.
- Biết sử dụng Fetch API để trao đổi dữ liệu giữa Frontend và Backend.
- Biết kiểm tra và xử lý lỗi khi nhận dữ liệu JSON.
- Hiểu cách kết hợp nhiều công nghệ để xây dựng một ứng dụng web hoàn chỉnh.

Bài tập giúp em củng cố kiến thức về lập trình Backend, Frontend, API và cách tích hợp các dịch vụ trong một hệ thống website thực tế.

---

# KẾT THÚC BÀI TẬP LỚN

**Sinh viên thực hiện: Nguyễn Văn Duy**

**Mã sinh viên: K235480106010**

**Lớp: K59KTP**
