# timesheet

### Table name : members

| **Name**  | **Type**     | **Description**  | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| member_id | string | เลข ID ของสมาชิก | 001 |
| company | string | บริษัท | shuhari |
| member_name_th | string | ชื่อสมาชิกภาษาไทย | นารีนารถ เนรัญชร |
| member_name_eng | string | ชื่อสมาชิกภาษาอังกฤษ | Nareenart Narunchon |
| email | string | อีเมล | nareenart@scrum123.com |
| over_time_rate | decimal(10,2) | อัตราค่าล่วงเวลา | 0.00 |
| rate_per_day | decimal(10,2) | อัตรารายได้ทำงานต่อวัน | 15000.00 |
| rate_per_hour | decimal(10,2) | อัตรารายได้ทำงานต่อชั่วโมง | 1875.00 |
| salary | decimal(10,2) | เงินเดือน | 80000.00 |
| income_tax_1 | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.1 | 5000.00 |
| income_tax_53_percentage | integer | ร้อยละภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 | 10 |
| social_security | decimal(10,2) | ค่าประกันสังคม | 750.00 |
| status | string |สถานะของการรับเงินเดือน | Salary |
| travel_expense | decimal(10,2) | ค่าเบี้ยเลี้ยงการเดินทาง | 1500.00 |

### Table name : customer_infos

| **Name**  | **Type**     | **Description**  | **Example** |
| ----------|:------------ |:---------------- |:-----------:|
| member_id | string | เลข ID ของสมาชิก | 001 |
| day | integer | วันที่ทำการเพิ่ม inmcome | 1 |
| month | integer | เดือนที่ทำการเพิ่ม inmcome | 12 |
| year | integer | ปีที่ทำการเพิ่ม inmcome |2018 |
| start_time_am| time | เวลาที่เริ่มงานช่วงเช้า | 09:00:00 |
| end_time_am| time | เวลาที่สิ้นสุดการทำงานช่วงเช้า | 12:00:00 |
| start_time_pm | time | เวลาที่เริ่มงานช่วงบ่าย | 13:00:00 |
| end_time_pm | time | เวลาที่สิ้นสุดการทำงานช่วงบ่าย | 18:00:00 |
| overtime| integer | จำนวนชั่วโมงการทำงานล่วงเวลา | 8 |
| total_hours | time | ผลรวมของชั่วโมงการทำงานต่อวัน | 08:00:00 |
| coaching_customer_charging | decimal(10,2) | รายได้จากการ Coaching | 15000.00 |
| coaching_payment_rate | decimal(10,2) | ค่าจ้าง Coaching | 10000.00 |
| training_wage | decimal(10,2) | ค่าจ้าง Training | 10000.00 |
| other_wage | decimal(10,2) | ค่าจ้างอื่น | 10000.00 |
| company | string | บริษัท | siam-chamnankit |
| description | string | คำอธิบายหัวข้องาน และสถานที่ทำ | [Fujisu] Agile for software development |

### Table name : timesheets

| **Name**  | **Type**     | **Description**  | **Example** |
| ----------|:------------:|:---------------- |:------:|
| timesheet_id | string | เลข ID ของ Timesheet | 001201812 |
| member_id | string | เลข ID ของสมาชิก | 001 |
| month | integer | เดือนที่ดูแสดงผลสรุปรายบุคคล  | 12 |
| year |  integer | ปีที่แสดงผลสรุปรายบุคคล  | 2018 |
| total_hours | time | ผลรวมของชั่วโมงการทำงานต่อเดือน | 416:00:00 |
| total_coaching_customer_charging | decimal(10,2) | ผลรวมของรายได้จากการ Coaching | 75000.00 |
| total_coaching_payment_rate | decimal(10,2) | ผลรวมของค่าจ้าง Coaching | 50000.00 |
| total_training_wage |  decimal(10,2) | ผลรวมของค่าจ้าง Training | 70000.00 |
| total_other_wage | decimal(10,2) | ผลรวมของค่าจ้างอื่น | 10000.00 |
| payment_wage | decimal(10,2) | ผลรวมของค่าจ้างทั้งหมด | 1300000.00 |

### Table name : transactions

| **Name**  | **Type**     | **Description**  | **Example** |
| ----------|:------------:|:---------------- |:------:|
| member_id | string | เลข ID ของสมาชิก | 001 |
| company | string | บริษัท | siam-chamnankit |
| month   | integer | เดือนที่แสดงผลสรุปรวม  | 12 |
|  year  | integer | ปีที่แสดงผลสรุปรวม | 2018 |
| member_name_th | string | ชื่อสมาชิกภาษาไทย | นารีนารถ เนรัญชร |
| coaching | time | รายได้รวมจากค่าจ้าง Coaching | 85000.00 |
| training | decimal(10,2) | รายได้รวมจากค่าจ้าง Training | 30000.00 |
| other | decimal(10,2) | รายได้รวมจากค่าจ้างอื่น | 40000.00 |
| total_incomes | decimal(10,2) | ผลรวมของรายได้ทั้งหมด | 155000.00 |
| salary | decimal(10,2) | เงินเดือน | 80000.00 |
| income_tax_1 | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.1 | 5000.00 |
| social_security | decimal(10,2) | ค่าประกันสังคม | 750.00 |
| net_salary | decimal(10,2)| ยอดสุทธิเงินเดือน  | 75000.00 |
| wage | decimal(10,2) | เงินค่าจ้าง | 75000.00 |
| income_tax_53_percentage | integer | ร้อยละภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 | 10 |
| income_tax_53  | decimal(10,2) | ภาษีที่หัก ณ ที่จ่าย ภ.ง.ด.53 | 7500.00 |
| net_wage | decimal(10,2) | ยอดสุทธิค่าจ้าง | 67500.00 |
| net_transfer | decimal(10,2) | ยอดโอนเงินสุทธิ | 142500.00 |
| status_checking_transfer  | string | สถานะการตรวจสอบ | โอนเงินเรียบร้อย |
| date_transfer | string | วันที่โอนเงิน | 2018-12-31 |
| comment | string | หมายเหตุ | SEPหัก3500 / OCTหัก3500 /Novหัก2500 |
