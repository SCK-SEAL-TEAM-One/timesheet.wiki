## API: Show Summary Timesheet
### คำอธิบาย
แสดงสรุปผลค่าจ้างทั้งหมดในเดือนปีที่กำหนด

### URL: /showSummaryTimesheet
### METHOD: POST

#### Request
##### Body
```json
{
    "year": 2018,
    "month": 12
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| year | integer | ปีคริตศักราชที่แสดงผลสรุปรวม |
| month | integer | เดือนที่แสดงผลสรุปรวม |

#### Response
##### Body
```json
// Success (status code: 200)
[{
    "id": "001201812siam_chamnankit",
    "member_id": "001",
    "member_name_th": "ประธาน ด่านสกุลเจริญกิจ",
    "month": 12,
    "year": 2018,
    "company": "siam_chamnankit",
    "coaching": 85000.00,
    "training": 30000.00,
    "other": 40000.00,
    "total_incomes": 155000.00,
    "salary": 80000.00,
    "income_tax_1": 5000.00,
    "social_security": 0.00,
    "net_salary": 75000.00,
    "wage": 75000.00,
    "income_tax_53_percentage": 10,
    "income_tax_53": 7500.00,
    "net_wage": 67500.00,
    "net_transfer": 142500.00,
    "status_checking_transfer": "รอการตรวจสอบ",
    "date_transfer": "",
    "comment": ""
}]
```

#### Error response
```json
// Failed (status code: 500)
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| id | integer | ลำดับของ TransactionTimesheet |
| member_id | string | เลข ID ของสมาชิก |
| month | integer | เดือนที่แสดงผลสรุปรวม  |
| year | integer | ปีคริตศักราชที่แสดงผลสรุปรวม |
| company | string | บริษัท |
| member_name_th | string | ชื่อสมาชิกภาษาไทย |
| coaching | decimal(10,2) | รายได้รวมจากค่าจ้าง Coaching |
| training | decimal(10,2) | รายได้รวมจากค่าจ้าง Training |
| other | decimal(10,2) | รายได้รวมจากค่าจ้างอื่น |
| total_incomes | decimal(10,2) | ผลรวมของรายได้ทั้งหมด |
| salary | decimal(10,2) | เงินเดือน |
| income_tax_1 | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.1 |
| social_security | decimal(10,2) | ค่าประกันสังคม |
| net_salary | decimal(10,2) | ยอดสุทธิเงินเดือน |
| wage | decimal(10,2) | เงินค่าจ้าง |
| income_tax_53_percentage | integer | ร้อยละภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 |
| income_tax_53 | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 |
| net_wage | decimal(10,2) | ยอดสุทธิค่าจ้าง |
| net_transfer | decimal(10,2) | ยอดโอนเงินสุทธิ |
| status_checking_transfer | string | สถานะการตรวจสอบ |
| date_transfer | TIMESTAMP | วันที่โอนเงิน |
| comment | string | หมายเหตุ |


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
// Failed (status code: 500)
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
// Failed (status code: 500)
```
