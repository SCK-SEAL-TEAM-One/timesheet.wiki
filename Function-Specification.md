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