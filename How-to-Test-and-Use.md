# ขั้นตอนการ Test
****การทดสอบนี้ รองรับการทดสอบแค่ Linux กับ macOS เท่านั้น**

## เครื่องมือ
| Tools | Version | Description |
| --- | --- | --- |
| docker | [18.03.0 Community Edition ขึ้นไป](https://docs.docker.com/install/) | ใช้สำหรับสร้างและรัน Container ของ Insurance Gateway |
| newman | [4.0.0 ขึ้นไป](https://www.npmjs.com/package/newman) | ใช้สำหรับรัน Acceptance Test เป็น Postman ในเวอร์ชันของ Command Line Interface |
| go | [1.12 ขึ้นไป](https://golang.org/dl/) | ใช้สำหรับรัน Unit Test, Build เป็น Binary File |

## วิธี Configuration ของ Database
1. เข้าไปยังที่อยู่ Project ของ timesheet
```sh
$   cd timesheet
```
2. สร้างโฟลเดอร์ config
```sh
$   mkdir config
```
3. ย้ายเข้าไปยังโฟลเดอร์ config
```sh
$   cd config
```
4. สร้างไฟล์ database.yml โดยจะทำการอ่าน config จากไฟล์นี้เป็นค่าเริ่มต้นเสมอ ในการเข้าถึง Database
```yml
username: root
password: root
host: my-mariadb
port: '3306'
database: timesheet
```

### คำอธิบาย Configuration Database
#### Database timesheet
| Name | Default Value | Description |
| :----: | ------------- | ----------- |
| username | root | ตั้งค่า username ของ digital loan |
| password | root | ตั้งค่า password ของ digital loan |
| host | my-mariadb | ตั้งค่า host ของ digital loan |
| port | 3306 | ตั้งค่า port ของ digital loan |
| database | timesheet | ตั้งค่า database ของ digital loan |

## ขั้นตอนการทดสอบ
****หากไม่ทำขั้นตอน Configuration มาก่อน จะไม่สามารถ seed ข้อมูลที่ต้องใช้ในการทดสอบได้**

1. เข้าไปยังที่อยู่ Project ของ timesheet
```sh
$   cd timesheet
```
2. Run docker-compose ภายในเครื่อง local เพื่อสร้าง container สำหรับจำลอง my-timesheet และ my-mariadb
```sh
$   docker-compose up -d
```
3. ทำการ sleep ไว้เป็นเวลา 30 วินาที
```sh
$   sleep 30
```
4. ใช้คำสั่งในการ seed ข้อมูลที่ต้องใช้จากไฟล์ prepare_timesheet.sql เข้าไปใน container ชื่อ my-mariadb ภายในเครื่อง local
```sh
$   docker exec -i my-mariadb mysql --user=root --password=root timesheet < atdd/data/prepare_timesheet.sql
```
5. รันการทดสอบ unit test ของ go รวมถึงแสดงผล coverage
```sh
$   go test ./cmd/... && go test ./internal/timesheet/...
```
6. รันการทดสอบ integration test ของ go รวมถึงแสดงผล coverage
```sh
$   go test ./internal/repository
```
7. ใช้คำสั่งในการ seed ข้อมูลที่ต้องใช้จากไฟล์ prepare_timesheet.sql เข้าไปใน container ชื่อ my-mariadb ภายในเครื่อง local อีกครั้งเพื่อเตรียมข้อมูลสำหรับทดสอบ
```sh
$   docker exec -i my-mariadb mysql --user=root --password=root timesheet < atdd/data/prepare_timesheet.sql
```
8. รันการทดสอบ acceptance test ด้วย newman
```sh
$   newman run atdd/api/showSummaryTimesheetSuccess.json
```
```sh
$   newman run atdd/api/showTimeSheetByIDSuccess.json
```
```sh
$   newman run atdd/api/updateStatusCheckingTransferSuccess.json
```
```sh
$   newman run atdd/api/deleteIncomeItemSuccess.json
```
```sh
$   newman run atdd/api/showMemberDetailsByIDSuccess.json
```
```sh
$   newman run atdd/api/updateMemberDetailsSuccess.json
```

9. รันการทดสอบ robot test ด้วย robot famework
```sh
$   robot atdd/ui/timesheet.robot
```

10. รัน docker compose ภายในเครื่อง local เพื่อหยุดและลบ container ที่ใช้จำลอง my-timesheet และ my-mariadb
```sh
$   docker-compose down
```

## วิธีการใช้ Makefile script
1. `make all` เป็นคำสั่งที่ใช้ run คำสั่งทั้งหมด analysis, unit_test, build-artifact, integration_test, acceptance_test, robot_test
2. `make analysis` เป็นคำสั่งในการตรวจสอบ code 
3. `make unit_test` เป็นคำสั่งการ run unit test
4. `make build_artifact` เป็นคำสั่งการ build image docker
5. `make integration_test` เป็นคำสั่งการ run integrate test ฟังก์ชันการทำงานในชั้นของ repository ที่มีการเชื่อมต่อกับ Datatbase
6. `make acceptance_test` เป็นคำสั่งการ run acceptance test
7. `robot_test` เป็นคำสั่งการ run robot test
8. `make down` เป็นคำสั่ง down service ของ docker
9. `make seed` เป็นคำสั่งในการ seed ข้อมูลสำหรับทดสอบลงใน database