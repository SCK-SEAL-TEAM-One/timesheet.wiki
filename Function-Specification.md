# API: Show Summary Timesheet
## 1. Function name : GetSummaryHandler
**Input** : `Date`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `Date`
2. ดึงข้อมูลสรุปค่าจ้างในเดือนและปีที่รับค่าเข้ามาโดยเรียกฟังก์ชัน `GetSummary(year, month)`
3. แปลงข้อมูลสรุปค่าจ้างเป็น JSON

**Output** : `TransactionTimesheet`

| **Input**  | **Example**  |
| -------------|:------------|
| Year | 2018 |
| Month | 12 |

| **Output**  | **Example**  |
| -------------|:------------|
| TransactionTimesheet | Object |
| ID | 001201812siam_chamnankit |
| MemberID | 001 |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| Month | 12 |
| Year | 2018 |
| Company | siam_chamnankit |
| Coaching | 85000.00 |
| Training | 30000.00 |
| Other | 40000.00 |
| TotalIncomes | 155000.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| NetSalary | 75000.00 |
| Wage | 75000.00 |
| IncomeTax53Percentage | 10 |
| IncomeTax53 | 7500.00 |
| NetWage | 67500.00 |
| NetTransfer | 142500.00 |
| StatusCheckingTransfer | รอการตรวจสอบ |

## 2. Function name : GetSummary
**Input** : `year, month`

**Step** :

1. ดึงข้อมูลสรุปผลค่าจ้างใน Database `transactions` ด้วย `year, month`
2. แปลงข้อมูลสรุปค่าจ้างทั้งหมดใส่ struct `TransactionTimesheet`

**Output** : `TransactionTimesheet`

| **Input**  | **Example**  |
| -------------|:------------|
| Year | 2018 |
| Month | 12 |

| **Output**  | **Example**  |
| -------------|:------------|
| TransactionTimesheet | Object |
| ID | 001201812siam_chamnankit |
| MemberID | 001 |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| Month | 12 |
| Year | 2018 |
| Company | siam_chamnankit |
| Coaching | 85000.00 |
| Training | 30000.00 |
| Other | 40000.00 |
| TotalIncomes | 155000.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| NetSalary | 75000.00 |
| Wage | 75000.00 |
| IncomeTax53Percentage | 10 |
| IncomeTax53 | 7500.00 |
| NetWage | 67500.00 |
| NetTransfer | 142500.00 |
| StatusCheckingTransfer | รอการตรวจสอบ |

# API: Create Income
## 1. Function name : CreateIncomeHandler
**Input** : `IncomeRequest`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `IncomeRequest`
2. ส่งข้อมูลเพื่อบันทึกค่าจ้างรายวันที่ได้รับมาลง Database โดยเรียกฟังก์ชัน `CreateIncome(year, month, memberID, incomes)`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| Year | 2018 |
| Month | 12 |
| MemberID | 001 |
| Incomes | Object |
| Day | 28 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 15000.00 |
| CoachingPaymentRate | 10000.00 |
| TrainingWage | 0.00 |
| OtherWage | 0.00 |
| Company | siam_chamnankit |
| Description | 2 Days Agile Project Management |

## 2. Function name : CreateIncome
**Input** : `year, month, memberID, incomes`

**Step** :

1. บันทึกข้อมูลค่าจ้างรายวันใส่ Database `incomes` ด้วย `year, month, memberID, incomes`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| Year | 2018 |
| Month | 12 |
| MemberID | 001 |
| Incomes | Object |
| Day | 28 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 15000.00 |
| CoachingPaymentRate | 10000.00 |
| TrainingWage | 0.00 |
| OtherWage | 0.00 |
| Company | siam_chamnankit |
| Description | 2 Days Agile Project Management |

# API: Calculate Payment Summary
## 1. Function name : CalculatePaymentHandler
**Input** : `CalculatePaymentRequest`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `CalculatePaymentRequest`
2. ดึงข้อมูลสรุปค่าจ้างรายวันในเดือนปีนั้น โดยเรียกฟังก์ชัน `GetIncomes(memberID, year, month)`
3. คำนวณสรุปผลค่าจ้างทั้งหมดในเดือนปีนั้น โดยเรียกฟังก์ชัน `CalculatePayment(incomeList)`
4. บันทึกสรุปผลค่าจ้างทั้งหมดในเดือนปีนั้นลง Database `timesheets` โดยเรียกฟังก์ชัน `UpdateTimesheet(payments, memberID, year, month)`
5. ดึงข้อมูลของพนักงานออกมาจาก Database `members` โดยเรียกฟังก์ชัน `GetMemberByID(memberID)`
6. คำนวณสรุปผลรายได้สุทธิทั้งหมดในเดือนปีนั้นตามบริษัทที่สังกัด โดยเรียกฟังก์ชัน `CalculatePaymentSummary(memberList, incomeList, year, month)`
7. บันทึกรายได้สุทธิทั้งหมดในเดือนปีนั้นตามบริษัทที่สังกัดลง Database `transactions` โดยเรียกฟังก์ชัน `VerifyTransactionTimsheet(transactionTimesheetList)`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 001 |
| Year | 2018 |
| Month | 12 |

## 2. Function name : GetIncomes
**Input** : `memberID, year, month`

**Step** :

1. ดึงข้อมูลค่าจ้างรายวันในเดือนปีนั้นใน Database `incomes` ด้วย `memberID, year, month`
2. นำข้อมูลค่าจ้างรายวันทั้งหมดใส่ struct `Incomes`

**Output** : `incomeList, error`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 006 |
| Year | 2018 |
| Month | 12 |

| **Output**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 58 |
| MemberID | 006 |
| Month | 12 |
| Year | 2018 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 0.00 |
| OtherWage | 0.00 |
| Company | shuhari |
| Description | work at SCK |

## 3. Function name : CalculatePayment
**Input** : `incomeList`

**Step** :

1. คำนวณจำนวนชั่วโมงทำงานทั้งหมด โดยเรียกฟังก์ชัน `calculateTotalHours(incomeList)`
2. คำนวณจำนวนเงินค่า Coaching Customer Charging ทั้งหมด โดยเรียกฟังก์ชัน `calculateTotalCoachingCustomerCharging(incomeList)`
3. คำนวณจำนวนเงินค่า Coaching Payment Rate ทั้งหมด  โดยเรียกฟังก์ชัน `calculateTotalCoachingPaymentRate(incomeList)`
4. คำนวณจำนวนเงินค่า Training Wage ทั้งหมด  โดยเรียกฟังก์ชัน `calculateTotalTrainingWage(incomeList)`
5. คำนวณจำนวนเงินค่า Other Wage ทั้งหมด โดยเรียกฟังก์ชัน `calculateTotalOtherWage(incomeList)`
6. คำนวณจำนวนเงินรวมค่าจ้างที่ได้รับจาก Coaching Payment Rate, Training Wage, Other Wage โดยเรียกฟังก์ชัน `calculateTotalPaymentWage(totalCoachingPaymentRate, totalTrainingWage, totalOtherWage)`
7. นำข้อมูลสรุปค่าจ้างทั้งหมดใส่ struct `Timesheet`

**Output** : `Timesheet`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 58 |
| MemberID | 006 |
| Month | 12 |
| Year | 2018 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 0.00 |
| OtherWage | 0.00 |
| Company | shuhari |
| Description | work at SCK |

| **Output**  | **Example**  |
| -------------|:------------|
| Timesheet | Object |
| TotalHours | 16:00:00 |
| TotalCoachingCustomerCharging | 130000.00 |
| TotalCoachingCustomerCharging | 85000.00 |
| TotalCoachingPaymentRate | 70000.00 |
| TotalTrainigWage | 40000.00 |
| TotalOtherWage | 195000.00 |
| PaymentWage | 13:00:00 |
