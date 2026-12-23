# รายงานผลการปฏิบัติ Workshop บทที่ 5 (`StudentScoreReport`)

**รายวิชา**: CS34204 การเขียนโปรแกรมคอมพิวเตอร์ขั้นสูง  
**หัวข้อ**: เมธอดและการจัดโครงสร้างโปรแกรม (Steps 01–14)  
**เอกสารอ้างอิง**: `Chapter05_Workshop.pdf`  
**สภาพแวดล้อมทดสอบ**: .NET SDK `10.0.405`

---

## 1. สรุปเมธอดทั้งหมดใน `Program.cs` (ไฟล์เดียว ไม่มี `.cs` เพิ่ม)
- `Main(string[] args)` — กำหนด `CultureInfo.InvariantCulture`, ข้อมูลทดสอบ, เรียก `ShowTitle()`, `ValidateScores()`, `FormatName()`, `DisplayReport()`
- `ShowTitle()` — แสดงหัวรายงาน `STUDENT SCORE REPORT`
- `IsValidScore(int score)` — ตรวจช่วงคะแนน `0–100`
- `CalculateTotal(int[] scores)` — คำนวณผลรวมจาก `int[]`
- `CalculateTotal(List<int> scores)` — Method Overloading คำนวณผลรวมจาก `List<int>`
- `CalculateAverage(int[] scores)` — คำนวณค่าเฉลี่ย (ป้องกันหารด้วย 0)
- `FindHighestScore(int[] scores)` / `FindLowestScore(int[] scores)` — หาคะแนนสูงสุดและต่ำสุด
- `GetResult(double average, int passingScore = 50)` — Optional Parameter & Named Arguments
- `AddBonusByValue(int score)` / `AddBonusByReference(ref int score)` — เปรียบเทียบ Pass by Value กับ `ref`
- `CalculateSummary(int[] scores, out int total, out double average)` — ส่งหลายค่ากลับด้วย `out`
- `ShowScore(in int score)` — อ่านค่าอย่างเดียวด้วย `in`
- `FormatName(string name)` — ตัดช่องว่างและแปลงตัวพิมพ์ใหญ่ด้วย `Trim()` + `ToUpperInvariant()`
- `ValidateScores(int[] scores)` — ปฏิเสธอาร์เรย์ว่างและคะแนนที่อยู่นอกช่วง `0–100`
- `DisplayReport(string studentName, int[] scores, int passingScore = 50)` — แสดงสรุปรายงานฉบับสมบูรณ์

## 2. ผลการรัน Step 13 (`dotnet build` และ `dotnet run`)
- **Build**: `0 Warning(s), 0 Error(s)`
- **Output**:
```text
==================================
       STUDENT SCORE REPORT
==================================
Student : ALEX SMITH
Scores  : 75, 82, 68, 90, 79
Count   : 5
----------------------------------
Total   : 394
Average : 78.80
Highest : 90
Lowest  : 68
----------------------------------
Passing Score : 50
Result        : PASS
==================================
```
