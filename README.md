# Apache JMeter - JTL File Assignment

## Objective
To understand how JMeter stores test execution results in JTL/CSV format and how to generate an HTML Dashboard Report.

---

## Test Configuration

- Tool: Apache JMeter 5.6.3
- Protocol: HTTPS
- API: https://jsonplaceholder.typicode.com/posts
- Method: GET
- Threads (Users): 5
- Ramp-Up Period: 5 Seconds
- Loop Count: 5

---

## Result File

The test results were stored in:

ResultFiles/Result.csv

---

## Generate Result File (Non-GUI)

```bash
jmeter -n -t TestPlan/JTLFileAssignment.jmx -l ResultFiles/Result.csv
```

## Generate HTML Dashboard

```bash
jmeter -g ResultFiles/Result.csv -o ResultFiles/HTMLReport
```

---

## Project Structure

```
JMeter-JTL-File-Assignment
│
├── TestPlan
├── ResultFiles
└── Screenshots
```
---

## Screenshots

- Test Plan
- View Results Tree
- Aggregate Report
- HTML Dashboard

---
