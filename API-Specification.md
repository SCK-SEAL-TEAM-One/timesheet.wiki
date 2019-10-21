## API: Create Income
### คำอธิบาย
บันทึกเงินค่าจ้างรายวันลง database

### URL: /addIncomeItem
### METHOD: POST

#### Request
##### Body
```json
{
    "year": 2018,
    "month": 12,
    "member_id": "001",
    "incomes": {
	"day": 28,
	"start_time_am": "2018-01-01 9:00:00",
	"end_time_am": "2018-01-01 12:00:00",
	"start_time_pm": "2018-01-01 13:00:00",
	"end_time_pm": "2018-01-01 18:00:00",
	"overtime": 0,
	"total_hours": "2018-01-01 08:00:00",
	"coaching_customer_charging": 15000.00,
	"coaching_payment_rate": 10000.00,
	"training_wage": 0,
	"other_wage": 0,
	"company": "siam_chamnankit",
	"description": "[KBTG] 2 Days Agile Project Management"
    }
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| year | integer | เลข ID ของสมาชิก |
| month | integer | ปีคริตศักราชที่ทำการเพิ่มค่าจ้าง |
| member_id | string |เดือนที่ทำการเพิ่มค่าจ้าง |
| incomes | Object | ค่าจ้างรายวัน |
| day | integer | วันที่ทำการเพิ่มค่าจ้าง |
| start_time_am | TIMESTAMP | เวลาที่เริ่มงานช่วงเช้า |
| end_time_am | TIMESTAMP | เวลาที่สิ้นสุดการทำงานงานช่วงเช้า |
| start_time_pm | TIMESTAMP | เวลาที่เริ่มงานช่วงบ่าย |
| end_time_pm | TIMESTAMP | เวลาที่สิ้นสุดการทำงานงานช่วงบ่าย |
| overtime | integer | จำนวนชั่วโมงการทำงานล่วงเวลา |
| total_hours | TIMESTAMP | ผลรวมของชั่วโมงการทำงานต่อวัน |
| coaching_customer_charging | decimal(10,2) | รายได้จากการ Coaching |
| coaching_payment_rate | decimal(10,2) | ค่าจ้างจากการ Coaching |
| training_wage | decimal(10,2) | ค่าจ้างจากการ Training |
| other_wage | decimal(10,2) | ค่าจ้างประเภทอื่น |
| company | string | บริษัท |
| description | string | คำอธิบายหัวข้องาน และสถานที่ทำ |

#### Response
##### Body
```json
// Success (status code: 201)
```

#### Error response
```json
// Failed (status code: 400)
```

## API : Calculate Payment Summary
### คำอธิบาย
คำนวณค่าจ้างทั้งหมดที่ได้รับ		

### URL : /calculatePayment			
### METHOD: POST

#### Request
##### Body
```json
{
    "member_id": 001,
    "year": 2018,
    "month": 12
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| member_id | string | เลข ID ของสมาชิก |
| year | integer | ปีคริตศักราชที่ดูแสดงผลสรุปผล |
| month | integer  | เดือนที่ดูแสดงผลสรุปผล |

#### Response
##### Body
```json
// Success (status code: 200)
```

#### Error response
```json
// Failed (status code: 400)
```
