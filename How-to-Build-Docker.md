# ขั้นตอนการ Build Docker
## ก่อนเริ่มโปรเจค
- เข้าไปที่ไดเรคทอรีของ Project ชื่อ `timesheet`
```sh
$   cd timesheet
```

## Dockerfile (Multi-stage build)

### ทำการสร้าง dockefile
```docker
FROM golang:1.12 AS builder
WORKDIR /module
COPY . /module
RUN CGO_ENABLED=0 GOOS=linux go build -o app cmd/main.go

FROM alpine:3
WORKDIR /root/
COPY --from=builder /module/app /root/
COPY config /root/config
COPY ui /root/ui
CMD ["./app"]
```

### ขั้นตอนการ Build
1. สร้าง Builder จาก Docker Image `golang:1.12` โดยใช้เป็น ​Base Image ซึ่งในการสร้าง
2. กำหนด Working Directory ไปที่ `/module`
3. Copy ไฟล์ทั้งหมดในไดเรคทอรี timesheet มาไว้ที่ `/module` 
4. ใช้คำสั่ง `CGO_ENABLED=0 GOOS=linux go build -o app cmd/main.go` สำหรับ Build Project โดยจะได้ไฟล์ Excecutable อยู่ที่ `/module/app`

### ขั้นตอนการ Run
1. ใช้ Docker Image `alpine:3` เป็น Base Image สำหรับการ Run
2. กำหนด Working Directory ไปที่ `/root/`
3. Copy ไฟล์ Excecutable ที่เกิดจาก Step Build ในไดเรคทอรี `/module/app` มาไว้ที่ `/root/`
4. Copy ไฟล์ทั้งหมดในไดเรคทอรี config จาก `/module/app` มาไว้ที่ `/root/config`
5. Copy ไฟล์ทั้งหมดในไดเรคทอรี ui มาไว้ที่ `/root/ui`
6. สั่งเรียกไฟล์ `./app`

## Docker image
### ทำการสร้าง Docker image ของ timesheet
1. Build image ชื่อ my-timesheet และติด Version tag
```
$   docker image build -t my-timesheet:1 .
```
2. Push image ขึ้นไว้บน registry
```
$   docker image push kanokpron10/my-timesheet:1
```

## Docker-compose
## ทำการสร้างไฟล์ docker-compose.yml
```
version: '3'
services:
  my-timesheet:
    container_name: my-timesheet
    image: timesheet:1
    restart: always
    build:
      context: .
    depends_on:
      - my-mariadb
    ports:
    - 8080:8080

  my-mariadb:
    container_name: my-mariadb
    image: mariadb:10.4.8
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: timesheet
      MYSQL_USER: root
      MYSQL_PASSWORD: root
    ports:
    - 3306:3306
```

### ขั้นตอนการ Build
1. ทำการ Build จาก image ที่ config ไว้ในไฟล์ docker-compose.yml
```
docker-compose build
```
2. ทำการสร้าง Container ให้ทำงานใน detached mode
```
docker-compose up —d
```
3. ใช้สำหรับลบ Container
```
docker-compose down
```
