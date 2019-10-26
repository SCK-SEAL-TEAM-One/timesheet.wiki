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
| year | integer | ปีคริสต์ศักราชที่แสดงผลสรุปรวม |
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
| year | integer | ปีคริสต์ศักราชที่แสดงผลสรุปรวม |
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
| date_transfer | string | วันที่โอนเงิน |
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
	"start_time_am": "2018-01-01T09:00:00.000Z",
	"end_time_am": "2018-01-01T12:00:00.000Z",
	"start_time_pm": "2018-01-01T13:00:00.000Z",
	"end_time_pm": "2018-01-01T18:00:00.000Z",
	"overtime": 0,
	"total_hours": "2018-01-01T08:00:00.000Z",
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
| month | integer | ปีคริสต์ศักราชที่ทำการเพิ่มค่าจ้าง |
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



## API: Calculate Payment Summary
### คำอธิบาย
คำนวณค่าจ้างทั้งหมดที่ได้รับ		

### URL : /calculatePayment			
### METHOD: POST

#### Request
##### Body
```json
{
    "member_id": "001",
    "year": 2018,
    "month": 12
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| member_id | string | เลข ID ของสมาชิก |
| year | integer | ปีคริสต์ศักราชที่ดูแสดงผลสรุปผล |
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



## API: Show Timesheet By ID
### คำอธิบาย
แสดงรายละเอียดเวลาการทำงานทั้งหมดในเดือนปีของสมาชิกที่กำหนด

### URL: /showTimesheetByID
### METHOD: POST

#### Request
##### Body
```json
{
    "year": 2018,
    "month": 12,
    "member_id": "003"
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| year | integer | ปีคริสต์ศักราชที่แสดงผลสรุปรวม |
| month | integer | เดือนที่แสดงผลสรุปรวม |
| member_id | string | เลข ID ของสมาชิก |

#### Response
##### Body
```json
// Success (status code: 200)
{
    "member_name_eng": "Somkiat Puisungnoen",
    "email": "somkiat@scrum123.com",
    "overtime_rate": 0.00,
    "rate_per_day": 15000.00,
    "rate_per_hour": 1875.00,
    "year": 2018,
    "month": 12,
    "incomes": [{
        "id":61,
        "member_id":"003",
        "month":12,"year":2018,
        "day":1,
        "start_time_am":"2018-12-01T09:00:00Z",
        "end_time_am":"2018-12-01T12:00:00Z",
        "start_time_pm":"2018-12-01T13:00:00Z",
        "end_time_pm":"2018-12-01T18:00:00Z",
        "overtime":0,
        "total_hours":"2018-12-01T08:00:00Z",
        "coaching_customer_charging":0,
        "coaching_payment_rate":0,
        "training_wage":40000,
        "other_wage":0,
        "company":"shuhari",
        "description":"Technical Excellence at Khonkean"
    }],
    "timesheet_id": "003201912",
    "total_hours": "16:00:00",
    "total_coaching_customer_charging": 0.00,
    "total_coaching_payment_rate": 0.00,
    "total_training_wage": 8000.00,
    "total_other_wage": 0.00,
    "payment_wage": 8000.00
}
```

#### Error response
```json
// Failed (status code: 500)
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| member_name_eng | string | ชื่อสมาชิกภาษาอังกฤษ |
| email | string | อีเมล |
| overtime_rate | decimal(10,2) | อัตราค่าจ้างต่อจำนวนชั่วโมงการทำงานล่วงเวลา |
| rate_per_day | decimal(10,2) | อัตราค่าจ้างต่อวันการทำงาน |
| rate_per_hour | decimal(10,2) | อัตราค่าจ้างต่อจำนวนชั่วโมงการทำงาน |
| year | integer | เดือนที่แสดงผลสรุปรวม  |
| month | integer | ปีคริสต์ศักราชที่แสดงผลสรุปรวม |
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
| timesheet_id | string | เลข ID ของ timesheet |
| total_hours | string | ผลรวมของชั่วโมงการทำงานต่อเดือน |
| total_coaching_customer_charging | decimal(10,2) | ผลรวมของรายได้จากการ Coaching |
| total_coaching_payment_rate | decimal(10,2) | ผลรวมของค่าจ้าง Coaching |
| total_training_wage | decimal(10,2) | ผลรวมของค่าจ้าง Training |
| total_other_wage | decimal(10,2) | ผลรวมของค่าจ้างประเภทอื่น |
| payment_wage | decimal(10,2) | ผลรวมของค่าจ้างทั้งหมด |



## API: Update Status Checking Transfer
### คำอธิบาย
อัพเดทสถานะของการโอนเงิน วันที่ทำการโอน และหมายเหตุ		

### URL : /updateStatusCheckingTransfer			
### METHOD: POST

#### Request
##### Body
```json
{
    "transaction_id":"004201812siam_chamnankit",
    "status":"โอนเงินเรียบร้อย",
    "date":"30/12/2018",
    "comment":"หักค่าส่งพัสดุ"
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| transaction_id | string | เลข ID ของ transaction |
| status | string | สถานะการโอนเงิน |
| date | string  | วันที่โอนเงิน |
| comment | string  | หมายเหตุ |

#### Response
##### Body
```json
// Success (status code: 200)
```

#### Error response
```json
// Failed (status code: 500)
```



## API: Delete Income Item
### คำอธิบาย
ลบบันทึกเงินค่าจ้างรายวันออกจาก database		

### URL : /deleteIncomeItem			
### METHOD: POST

#### Request
##### Body
```json
{
    "id":47
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| id | integer | เลข ID ของ income |

#### Response
##### Body
```json
// Success (status code: 200)
```

#### Error response
```json
// Failed (status code: 500)
```



## API: Update Member Details
### คำอธิบาย
อัพเดทรายละเอียดข้อมูลของสมาชิก		

### URL : /updateMemberDetails			
### METHOD: POST

#### Request
##### Body
```json
{
    "id":10,
    "member_name_th":"ภาณุมาศ แสนโท",
    "member_name_eng":"Panumars Seanto",
    "email":"panumars@scrum123.com",
    "overtime_rate":2000.00,
    "rate_per_day":15000.00,
    "rate_per_hour":1875.00,
    "salary":25000.00,
    "income_tax_1":0.00,
    "social_security":750.00,
    "income_tax_53_percentage":5,
    "travel_expense":1500.00,
    "status":"salary"
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| id | integer | เลข ID ของสมาชิก |
| member_name_th | string | ชื่อสมาชิกภาษาไทย |
| member_name_eng | string | ชื่อสมาชิกภาษาอังกฤษ |
| email | string | อีเมล |
| overtime_rate | decimal(10,2) | อัตราค่าจ้างต่อจำนวนชั่วโมงการทำงานล่วงเวลา |
| rate_per_day | decimal(10,2) | อัตราค่าจ้างต่อวันการทำงาน |
| rate_per_hour | decimal(10,2) | อัตราค่าจ้างต่อจำนวนชั่วโมงการทำงาน |
| salary | decimal(10,2) | เงินเดือน |
| income_tax_1 | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.1 |
| social_security | decimal(10,2) | ค่าประกันสังคม |
| income_tax_53_percentage | integer | ร้อยละภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 |
| travel_expense | decimal(10,2) | ค่าเบี้ยเลี้ยงการเดินทาง |
| status | string | สถานะของการรับเงินเดือน |

#### Response
##### Body
```json
// Success (status code: 200)
```

#### Error response
```json
// Failed (status code: 500)
```



## API: Show Member Details By ID
### คำอธิบาย
แสดงรายละเอียดเวลาการทำงานทั้งหมดในเดือนปีของสมาชิกที่กำหนด

### URL: /showMemberDetailsByID
### METHOD: POST

#### Request
##### Body
```json
{
    "member_id": "006"
}
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| member_id | string | เลข ID ของสมาชิก |

#### Response
##### Body
```json
// Success (status code: 200)
[{
    "id": 10,
    "member_id": "006"
    "company": "siam_chamnankit"
    "member_name_th": "ภาณุมาศ แสนโท",
    "member_name_eng": "Panumars Seanto",
    "email": "panumars@scrum123.com",
    "overtime_rate": 0.00,
    "rate_per_day": 0.00,
    "rate_per_hour": 0.00,
    "salary": 0.00,
    "income_tax_1": 0.00,
    "social_security": 0.00,
    "income_tax_53_percentage": 10,
    "status":"wage",
    "travel_expense":1500.00
}]
```

#### Error response
```json
// Failed (status code: 500)
```

| **Name**  | **Type**     | **Description**  |
|---------|----------|--------|
| id | integer | เลข ID ของสมาชิก |
| member_id | string | เลข ID ของสมาชิก |
| company | string | บริษัท |
| member_name_th | string | ชื่อสมาชิกภาษาไทย |
| member_name_eng | string | ชื่อสมาชิกภาษาอังกฤษ |
| email | string | อีเมล |
| overtime_rate | decimal(10,2) | อัตราค่าจ้างต่อจำนวนชั่วโมงการทำงานล่วงเวลา |
| rate_per_day | decimal(10,2) | อัตราค่าจ้างต่อวันการทำงาน |
| rate_per_hour | decimal(10,2) | อัตราค่าจ้างต่อจำนวนชั่วโมงการทำงาน |
| salary | decimal(10,2) | เงินเดือน |
| income_tax_1 | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.1 |
| social_security | decimal(10,2) | ค่าประกันสังคม |
| income_tax_53_percentage | integer | ร้อยละภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 |
| travel_expense | decimal(10,2) | ค่าเบี้ยเลี้ยงการเดินทาง |
| status | string | สถานะของการรับเงินเดือน |