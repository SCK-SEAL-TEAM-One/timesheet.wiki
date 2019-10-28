# API: ShowSummaryTimesheet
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
| TransactionTimesheet | list |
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
| TransactionTimesheet | list |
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

# API: CreateIncome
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

# API: CalculatePaymentSummary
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

## 4. Function name : CalculateTotalHours
**Input** : `incomeList`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อหาจำนวนชั่วโมงทำงานในแต่ละวัน
2. นำจำนวนชั่วโมงการทำงานทั้งหมดมาจัดรูปแบบให้เป็น `HH:mm:ss`

**Output** : `totalHours`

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
| TotalHours | 120:00:00 |

## 5. Function name : CalculateTotalCoachingCustomerCharging
**Input** : `incomeList`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Coaching Customer Charging

**Output** : `totalCoachingCustomerCharging`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 59 |
| MemberID | 001 |
| Month | 12 |
| Year | 2019 |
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
| Company | shuhari |
| Description | work at SCK |

| **Output**  | **Example**  |
| TotalCoachingCustomerCharging | 80000.00 |

## 6. Function name : CalculateTotalCoachingPaymentRate
**Input** : `incomeList`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Coaching Payment Rate

**Output** : `totalCoachingPaymentRate`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 58 |
| MemberID | 003 |
| Month | 12 |
| Year | 2019 |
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
| Company | shuhari |
| Description | work at SCK |

| **Output**  | **Example**  |
| TotalCoachingPaymentRate | 60000.00 |

## 7. Function name : CalculateTotalTrainingWage
**Input** : `incomeList`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Training Wage

**Output** : `totalTrainingWage`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 101 |
| MemberID | 001 |
| Month | 12 |
| Year | 2019 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 10000.00 |
| OtherWage | 0.00 |
| Company | shuhari |
| Description | work at SCK |

| **Output**  | **Example**  |
| TotalTrainingWage | 40000.00 |

## 8. Function name : CalculateTotalOtherWage
**Input** : `incomeList`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Other Wage

**Output** : `totalOtherWage`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 10 |
| MemberID | 002 |
| Month | 12 |
| Year | 2019 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 0.00 |
| OtherWage | 5000.00 |
| Company | shuhari |
| Description | work at SCK |

| **Output**  | **Example**  |
| TotalOtherWage | 5000.00 |

## 9. Function name : CalculateTotalPaymentWage
**Input** : `coachingPaymentRate, trainingWage, otherWage`

**Step** :

1. นำ `coachingPaymentRate, trainingWage, otherWage` มาบวกกันจะได้ `paymentWage`

**Output** : `paymentWage`

| **Input**  | **Example**  |
| -------------|:------------|
| CoachingPaymentRate | 85000.00 |
| TrainingWage | 70000.00 |
| OtherWage | 40000.00 |

| **Output**  | **Example**  |
| PaymentWage | 195000.00 |

## 10. Function name : UpdateTimesheet
**Input** : `timesheet, memberID, year, month`

**Step** :

1. นำ `memberID, year, month` มาต่อกันเป็น `timesheetID`
2. บันทึก `timesheet` หรือสรุปผลค่าจ้างทั้งหมดลง Database `timesheets` ด้วย `timesheetID`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 006 |
| Month | 12 |
| Year | 2018 |
| Timesheet | Object |
| TotalHours | 16:00:00 |
| TotalCoachingCustomerCharging | 130000.00 |
| TotalCoachingCustomerCharging | 85000.00 |
| TotalCoachingPaymentRate | 70000.00 |
| TotalTrainigWage | 40000.00 |
| TotalOtherWage | 195000.00 |
| PaymentWage | 13:00:00 |

## 11. Function name : GetMemberByID
**Input** : `memberID`

**Step** :

1. ดึงข้อมูลพนักงานใน Database `members` ด้วย `memberID`
2. นำข้อมูลค่าจ้างรายวันทั้งหมดใส่ struct `Member`

**Output** : `Member`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 001 |

| **Output**  | **Example**  |
| -------------|:------------|
| Member | list |
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |

## 12. Function name : CalculatePaymentSummary
**Input** : `memberList, incomeList, year, month`

**Step** :

1. วนลูปตามจำนวนใน `memberList` 
2. คำนวณจำนวนเงินค่า Coaching Payment Rate ทั้งหมดตามบริษัทที่สังกัด โดยเรียกฟังก์ชัน `calculateTotalCoachingPaymentRateByCompany(incomeList, company)`
3. คำนวณจำนวนเงินค่า Training Wage ทั้งหมดตามบริษัทที่สังกัด  โดยเรียกฟังก์ชัน `calculateTotalTrainingWageByCompany(incomeList, company)`
4. คำนวณจำนวนเงินค่า Other Wage ทั้งหมดตามบริษัทที่สังกัด  โดยเรียกฟังก์ชัน `calculateTotalOtherWageByCompany(incomeList, company, travelExpense)`
5. คำนวณจำนวนเงินรวมค่าจ้างที่ได้รับจาก Coaching Payment Rate, Training Wage, Other Wage ตามบริษัทที่สังกัด โดยเรียกฟังก์ชัน `calculateTotalPaymentWage(totalCoachingPaymentRate, totalTrainingWage, totalOtherWage)`
6. คำนวณจำนวนเงินเดือนสุทธิ โดยเรียกฟังก์ชัน `calculateNetSalary(salary, incomeTax1, socialSecurity)`
7. คำนวณจำนวนเงินค่าจ้าง โดยเรียกฟังก์ชัน `calculateWage(paymentWage, salary)`
8. คำนวณจำนวนเงินค่าหัก ณ ที่จ่าย ภ.ง.ด.53 โดยเรียกฟังก์ชัน `calculateIncomeTax53(wage, incomeTax53Percentage)`
9. คำนวณจำนวนเงินค่าจ้างสุทธิ โดยเรียกฟังก์ชัน `calculateNetWage(incomeTax53Percentage, paymentWage, salary)`
10. คำนวณจำนวนยอดโอนเงินสุทธิ โดยเรียกฟังก์ชัน `calculateNetTransfer(netSalary, netWage)`
11. นำข้อมูลสรุปค่าจ้างทั้งหมดใส่ struct `TransactionTimesheet`

**Output** : `TransactionTimesheet`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 10 |
| MemberID | 001 |
| Month | 12 |
| Year | 2019 |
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
| Company | shuhari |
| Description |  2 Days Agile Project Management |
| MemberList | list |
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |
| Year | 2019 |
| Month | 12 |

| **Output**  | **Example**  |
| -------------|:------------|
| TransactionTimesheet | list |
| ID | 001201912siam_chamnankit |
| MemberID | 001 |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| Month | 12 |
| Year | 2019 |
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

## 13. Function name : CalculateTotalCoachingPaymentRateByCompany
**Input** : `incomeList, company`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Coaching Payment Rate โดยมีเงื่อนไขว่าค่าจ้างรายวันตรงกับ `company` ที่ส่งค่ามา

**Output** : `totalCoachingPaymentRate`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 10 |
| MemberID | 002 |
| Month | 12 |
| Year | 2019 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 10000.00 |
| TrainingWage | 0.00 |
| OtherWage | 0.00 |
| Company | siam_chamnankit |
| Description | work at SCK |

| **Output**  | **Example**  |
| -------------|:------------|
| TotalCoachingPaymentRate | 10000.00 |

## 14. Function name : CalculateTotalTrainingWageByCompany
**Input** : `incomeList, company`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Training Wage โดยมีเงื่อนไขว่าค่าจ้างรายวันตรงกับ `company` ที่ส่งค่ามา

**Output** : `totalTrainingWage`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 10 |
| MemberID | 002 |
| Month | 12 |
| Year | 2019 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 10000.00 |
| OtherWage | 0.00 |
| Company | siam_chamnankit |
| Description | work at SCK |

| **Output**  | **Example**  |
| -------------|:------------|
| TotalTrainingWage | 10000.00 |

## 15. Function name : CalculateTotalOtherWageByCompany
**Input** : `incomeList, company, travelExpense`

**Step** :

1. นำ `incomeList` มาวนลูปเพื่อบวกค่า Other Wage โดยมีเงื่อนไขว่าค่าจ้างรายวันตรงกับ `company` ที่ส่งค่ามา
2. ส่งค่า Other Wage บวกกับค่าเดินทางเพิ่มเติมกลับไป

**Output** : `totalOtherWage`

| **Input**  | **Example**  |
| -------------|:------------|
| incomeList | list |
| ID | 10 |
| MemberID | 002 |
| Month | 12 |
| Year | 2019 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 0.00 |
| OtherWage | 5000.00 |
| Company | siam_chamnankit |
| Description | work at SCK |

| **Output**  | **Example**  |
| -------------|:------------|
| TotalOtherWage | 6500.00 |

## 16. Function name : CalculateNetSalary
**Input** : `salary, incomeTax1, socialSecurity`

**Step** :

1. หาค่าเงินเดือนสุทธิจากการนำเงินเดือนหัก ณ ที่จ่าย ภ.ง.ด.1 และหักค่าประกันสังคม

**Output** : `netSalary`

| **Input**  | **Example**  |
| -------------|:------------|
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |

| **Output**  | **Example**  |
| -------------|:------------|
| NetSalary | 75000.00 |

## 17. Function name : CalculateWage
**Input** : `paymentWage, salary`

**Step** :

1. หาค่าจ้างจากเงื่อนไขถ้าค่าแรงมากกว่าหรือเท่ากับเงินเดือน ค่าจ้างเท่ากับค่าแรงลบกับเงินเดือน ถ้าน้อยกว่าค่าจ้างเท่ากับค่าแรง

**Output** : `wage`

| **Input**  | **Example**  |
| -------------|:------------|
| PaymentWage | 155000.00 |
| Salary | 80000.00 |

| **Output**  | **Example**  |
| -------------|:------------|
| Wage | 75000.00 |

## 18. Function name : CalculateIncomeTax53
**Input** : `wage, incomeTax53Percentag`

**Step** :

1. หาค่าหัก ณ ที่จ่าย ภ.ง.ด. 53 จากค่าจ้างคูณด้วยร้อยละของหัก ณ ที่จ่าย ภ.ง.ด. 53

**Output** : `incomeTax53`

| **Input**  | **Example**  |
| -------------|:------------|
| Wage | 40000.00 |
| IncomeTax53Percentag | 10 |

| **Output**  | **Example**  |
| -------------|:------------|
| IncomeTax53 | 4000.00 |

## 19. Function name : CalculateNetWage
**Input** : `incomeTax53Percentage, paymentWage, salary`

**Step** :

1. คำนวณหาเงินค่าจ้าง โดยเรียกฟังก์ชัน `calculateWage(paymentWage, salary))`
2. คำนวณหาเงินค่าหัก ณ ที่จ่าย ภ.ง.ด. 53 โดยเรียกฟังก์ชัน `calculateIncomeTax53(wage, incomeTax53Percentage)`
3. ส่งเงินค่าจ้างสุทธิกลับไปโดยนำเงินค่าจ้างลบกับค่าหัก ณ ที่จ่าย ภ.ง.ด. 53

**Output** : `netWage`

| **Input**  | **Example**  |
| -------------|:------------|
| IncomeTax53Percentag | 10 |
| PaymentWage | 155000.00 |
| Salary | 80000.00 |

| **Output**  | **Example**  |
| -------------|:------------|
| NetWage | 67500.00 |

## 20. Function name : CalculateNetTransfer
**Input** : `transactionTimesheetList`

**Step** :

1. หายอดโอนสุทธิจากเงินเดือนสุทธิลบกับค่าจ้างสุทธิ

**Output** : `netWage`

| **Input**  | **Example**  |
| -------------|:------------|
| NetSalary | 75000.00 |
| NetWage | 67500.00 |

| **Output**  | **Example**  |
| -------------|:------------|
| NetTransfer | 142500.00 |

## 21. Function name : VerifyTransactionTimsheet
**Input** : `transactionTimesheetList`

**Step** :

1. นำ `transactionID` ที่มาจาก `memberID, year, month` ไป query นับจำนวนที่พบถ้ามีค่าเป็น 0 ให้สร้าง `transactionTimesheet` ใน Database `transactions` โดยเรียกฟังก์ชัน `CreateTransactionTimsheet(transactionTimesheet, transactionID)`
2. ถ้าพบจำนวนมากกว่า 0 ให้อัปเดตค่าใน Database `transactions` โดยเรียกฟังก์ชัน `UpdateTransactionTimsheet(transactionTimesheet, transactionID)`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| TransactionTimesheetList | list |
| MemberID | 001 |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| Month | 12 |
| Year | 2019 |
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

## 22. Function name : CreateTransactionTimsheet
**Input** : `transactionTimesheet, transactionID`

**Step** :

1. บันทึก `transactionTimesheet` ลงใน Database `transactions` โดยบันทึก `id` เป็น `transactionID`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| TransactionTimesheet | Object |
| MemberID | 001 |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| Month | 12 |
| Year | 2019 |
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
| TransactionID | 001201912siam_chamnankit |

## 23. Function name : UpdateTransactionTimsheet
**Input** : `transactionTimesheet, transactionID`

**Step** :

1. อัปเดต `transactionTimesheet` ลงใน Database `transactions` ที่ `id` เป็น `transactionID`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| TransactionTimesheet | Object |
| MemberID | 001 |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| Month | 12 |
| Year | 2019 |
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
| TransactionID | 001201912siam_chamnankit |

# API: ShowSummaryTimesheetByID
## 1. Function name : GetSummaryByIDHandler
**Input** : `TimesheetRequest`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `TimesheetRequest`
2. ดึงข้อมูลสรุปค่าจ้างในเดือนปีนั้น โดยเรียกฟังก์ชัน `GetSummaryByID(memberID, year, month)`
3. ส่งสรุปค่าจ้างในเดือนปีนั้นกลับไป

**Output** : `SummaryTimesheet`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 003 |
| Year | 2019 |
| Month | 12 |

| **Output**  | **Example**  |
| -------------|:------------|
| SummaryTimesheet | Object |
| MemberNameENG | Somkiat Puisungnoen |
| Email | somkiat@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Year | 2019 |
| Month | 12 |
| Incomes | list |
| ID | 61 |
| MemberID | 003 |
| Month | 12 |
| Year | 2019 |
| Day | 1 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 10000.00 |
| OtherWage | 0.00 |
| Company | shuhari |
| Description | Technical Excellence at Khonkean |
| TimesheetID | 003201912 |
| TotalHours | 16:00:00 |
| TotalCoachingCustomerCharging | 0.00 |
| TotalCoachingPaymentRate | 0.00 |
| TotalTrainigWage | 80000.00 |
| TotalOtherWage | 0.00 |
| PaymentWage | 80000.00 |

## 2. Function name : GetSummaryByID
**Input** : `memberID , year, month`

**Step** :

1. ดึงข้อมูลพนักงานจาก Database `members` โดยเรียกฟังก์ชัน `GetMemberByID(memberID)`
2. ดึงข้อมูลค่าจ้างรายวันจาก Database `incomes` โดยเรียกฟังก์ชัน `GetIncomes(memberID, year, month)`
3. ดึงข้อมูลสรุปสรุปค่าจ้างในเดือนปีนั้น โดยเรียกฟังก์ชัน `GetTimesheet(memberID, year, month)` 
4. ถ้าไม่มีสรุปค่าจ้างในเดือนปีนั้นให้สร้างสรุปค่าจ้างใน Database `timesheets` โดยเรียกฟังก์ชัน `CreateTimesheet(memberID, year, month)`
5. ส่งข้อมูลพนักงาน ค่าจ้างรายวัน และสรุปค่าจ้างใส่ struct `SummaryTimesheet` กลับไป

**Output** : `SummaryTimesheet, error`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 003 |
| Year | 2019 |
| Month | 12 |

| **Output**  | **Example**  |
| -------------|:------------|
| SummaryTimesheet | Object |
| MemberNameENG | Somkiat Puisungnoen |
| Email | somkiat@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Year | 2019 |
| Month | 12 |
| Incomes | list |
| ID | 61 |
| MemberID | 003 |
| Month | 12 |
| Year | 2019 |
| Day | 1 |
| StartTimeAM | 09:00:00 |
| EndTimeAM | 12:00:00 |
| StartTimePM | 13:00:00 |
| EndTimePM | 18:00:00 |
| Overtime | 0 |
| TotalHours | 08:00:00 |
| CoachingCustomerCharging | 0.00 |
| CoachingPaymentRate | 0.00 |
| TrainingWage | 10000.00 |
| OtherWage | 0.00 |
| Company | shuhari |
| Description | Technical Excellence at Khonkean |
| TimesheetID | 003201912 |
| TotalHours | 16:00:00 |
| TotalCoachingCustomerCharging | 0.00 |
| TotalCoachingPaymentRate | 0.00 |
| TotalTrainigWage | 80000.00 |
| TotalOtherWage | 0.00 |
| PaymentWage | 80000.00 |

## 3. Function name : GetMemberByID
**Input** : `memberID`

**Step** :

1. ดึงข้อมูลพนักงานใน Database `members` ด้วย `memberID`
2. นำข้อมูลค่าจ้างรายวันทั้งหมดใส่ struct `Member`

**Output** : `Member`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 001 |

| **Output**  | **Example**  |
| -------------|:------------|
| Member | list |
| ID | 1 | 
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |

## 4. Function name : GetIncomes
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

## 5. Function name : GetTimesheet
**Input** : `memberID , year, month`

**Step** :

1. นำ `timesheetID` ที่มาจาก `memberID, year, month` ไปดึงข้อมูลสรุปสรุปค่าจ้างในเดือนปีนั้น จาก Database `timesheets`
2. นำข้อมูลที่ได้มาใส่ struct `Timesheet`

**Output** : `Timesheet, error`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 003 |
| Year | 2019 |
| Month | 12 |

| **Input**  | **Example**  |
| -------------|:------------|
| Timesheet | Object |
| ID | 003201912 |
| TotalHours | 16:00:00 |
| TotalCoachingCustomerCharging | 0.00 |
| TotalCoachingPaymentRate | 0.00 |
| TotalTrainigWage | 80000.00 |
| TotalOtherWage | 0.00 |
| PaymentWage | 80000.00 |

## 6. Function name : CreateTimesheet
**Input** : `memberID , year, month`

**Step** :

1. นำ `timesheetID` ที่มาจาก `memberID, year, month` และ `memberID, year, month` ไปบันทึกลง Database `timesheets`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 003 |
| Year | 2019 |
| Month | 12 |

# API: UpdateStatusCheckingTransfer
## 1. Function name : UpdateStatusCheckingTransferHandler
**Input** : `UpdateStatusRequest`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `UpdateStatusRequest`
2. อัปเดตข้อมูลถานะการโอน วันที่โอน และหมายเหตุ ลง Database `transations` โดยเรียกฟังก์ชัน `UpdateStatusTransfer(transactionID, status, date, comment)`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| TransactionID | 004201912siam_chamnankit |
| Status | โอนเงินเรียบร้อยแล้ว |
| Date | 30/12/2019 |
| Comment | หักค่าตั๋วเครื่องบิน |

## 2. Function name : UpdateStatusCheckingTransferHandler
**Input** : `transactionID, status, date, comment`

**Step** :

1. อัปเดตข้อมูลถานะการโอน วันที่โอน และหมายเหตุ ลง Database `transations` ด้วย `id` เท่ากับ `transactionID`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| TransactionID | 004201912siam_chamnankit |
| Status | โอนเงินเรียบร้อยแล้ว |
| Date | 30/12/2019 |
| Comment | หักค่าตั๋วเครื่องบิน |

# API: DeleteIncomeItem
## 1. Function name : DeleteIncomeHandler
**Input** : `DeleteIncomeRequest`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `DeleteIncomeRequest`
2. ลบข้อมูลค่าจ้างรายวันออกจาก Database `incomes` โดยเรียกฟังก์ชัน `DeleteIncome(incomeID)`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| IncomeID | 48 |

## 2. Function name : DeleteIncome
**Input** : `incomeID`

**Step** :

1. ลบข้อมูลค่าจ้างรายวันออกจาก Database `incomes` โดยเรียกฟังก์ชัน `DeleteIncome(incomeID)` ด้วย `id` เท่ากับ `incomeID`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| IncomeID | 48 |

# API: UpdateMemberDetails
## 1. Function name : UpdateMemberDetailsHandler
**Input** : `Member`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `Member`
2. อัปเดตข้อมูลพนักงานใน Database `members` โดยเรียกฟังก์ชัน `UpdateMemberDetails(member)`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| ID | 1 |
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |

## 2. Function name : UpdateMemberDetails
**Input** : `Member`

**Step** :

1. อัปเดตข้อมูลพนักงานใน Database `members` ด้วย `id` เท่ากับ `id`

**Output** : `error`

| **Input**  | **Example**  |
| -------------|:------------|
| ID | 1 |
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |

# API: ShowMemberDetailsByID
## 1. Function name : ShowMemberDetailsByIDHandler
**Input** : `MemberRequest`

**Step** :

1. แปลงข้อมูลที่รับจาก API เข้า struct `MemberRequest`
2. ดึงข้อมูลพนักงานใน Database `members` โดยเรียกฟังก์ชัน `GetMemberByID(memberID)`

**Output** : `memberList`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 001 |

| **Output**  | **Example**  |
| -------------|:------------|
| Member | list |
| ID | 1 |
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |

## 2. Function name : GetMemberByID
**Input** : `memberID`

**Step** :

1. ดึงข้อมูลพนักงานใน Database `members` ด้วย `memberID`
2. นำข้อมูลค่าจ้างรายวันทั้งหมดใส่ struct `Member`

**Output** : `Member`

| **Input**  | **Example**  |
| -------------|:------------|
| MemberID | 001 |

| **Output**  | **Example**  |
| -------------|:------------|
| Member | list |
| ID | 1 | 
| MemberID | 001 |
| Company | siam_chamnankit |
| MemberNameTH | ประธาน ด่านสกุลเจริญกิจ |
| MemberNameENG | Prathan Dansakulcharoenkit |
| Email | prathan@scrum123.com |
| OvertimeRate | 0.00 |
| RatePerDay | 15000.00 |
| RatePerHour | 1875.00 |
| Salary | 80000.00 |
| IncomeTax1 | 5000.00 |
| SocialSecurity | 0.00 |
| IncomeTax53Percentage | 10 |
| TravelExpense | 0.00 |