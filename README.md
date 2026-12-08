# Student Marks Management System (Excel)

Excel project that automates total, percentage, grading, pass/fail and rank for **100 students across 5 subjects** using SUM, AVERAGE, MAX, MIN, IF and RANK.

## Key Results
| Metric | Value |
|---|---|
| Students analysed | 100 (5 subjects, 500 marks each) |
| Pass / Fail | 96 passed, 4 failed (**96% pass rate**) |
| Class average | **72.95%** (average total 364.74 / 500) |
| Topper | Swati Kulkarni, **95.8%** (479/500, Grade A+) |
| Lowest | Radhika Deshmukh, **43.6%** (218/500, Grade F) |
| Strongest subject (avg) | Social Studies 74.43 |
| Weakest subject (avg) | Science 70.69 |

## What the project does
1. **Total and Percentage:** `=SUM(C2:G2)` and `=H2/500*100`
2. **Grades using nested IF:** A+ (90+), A (80+), B (70+), C (60+), D (50+), F (below 50)
3. **Pass/Fail:** a student with marks below 35 in any one subject is marked FAIL and gets Grade F, regardless of percentage
4. **Highest and lowest:** `MAX` and `MIN` for overall percentage and for each subject
5. **Rank:** `RANK` orders all students by percentage
6. **Class Summary sheet:** `COUNTA`, `COUNTIF`, `AVERAGE`, a subject-wise average bar chart and a pass/fail pie chart
7. **Conditional formatting** to highlight PASS and FAIL results

## Insights
- 60 of 100 students are in Grade B, so the class is consistently average-to-good.
- 3 of the 4 failures come from just one weak subject (Social Studies or Computer), not overall weakness. Example: one student scored 100 in Science but 5 in Computer and still failed.
- Only 1 student reached A+, and there is a gap of 12.4 percentage points between the topper (95.8%) and the second rank (83.4%).

## Skills used
`SUM` · `AVERAGE` · `MAX` · `MIN` · `IF` (nested) · `RANK` · `COUNTA` · `COUNTIF` · Conditional Formatting · Charts (Bar, Pie)

## Screenshots
![Dashboard](Dashboard.png)
![Data](Datasheet.png)

## Files
- `Student_Marks_Management.xlsx`: student data sheet and class summary sheet

## Author
Kajal Agrawal | LinkedIn: www.linkedin.com/in/kajal-agrawal09 | GitHub: [kajal090](https://github.com/kajal090)
