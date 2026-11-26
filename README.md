# 📋 Manual QA Testing Suite — ISTQB & IEEE 829 Standard (`SauceDemo`)

[![Standard](https://img.shields.io/badge/Standard-IEEE%20829%20%26%20ISTQB-0A66C2?style=flat-square)](https://www.istqb.org/)
[![QA Domain](https://img.shields.io/badge/Domain-Manual%20QA%20%26%20Defect%20Mgmt-2EA44F?style=flat-square)](#)
[![Target SUT](https://img.shields.io/badge/SUT-SauceDemo%20Web%20App-FF6C37?style=flat-square)](https://www.saucedemo.com/)

A structured manual Quality Assurance testing portfolio repository authored in alignment with **IEEE 829** test documentation guidelines and **ISTQB** testing principles against [SauceDemo](https://www.saucedemo.com/). It includes a formal Test Plan, Test Case Specification, Defect / Incident Reports, Test Summary Report, and visual reproduction evidence.

---

## 📑 IEEE 829 & ISTQB Documentation Index

* **Test Plan (`TP-SD-2026-01`):** [`./docs/Test_Plan.md`](./docs/Test_Plan.md) — Scope, test items, ISTQB black-box/exploratory approach, entry/pass/fail/suspension criteria, test environment, and risk contingencies.
* **Test Case Specification:** [`./test-cases/Functional_Test_Cases.md`](./test-cases/Functional_Test_Cases.md) — 12 structured test cases (`TC01`–`TC12`) covering authentication, negative/error states, catalog sorting, cart operations, checkout validation, and `problem_user` defect probes.
* **Defect / Incident Reports:** [`./bug-reports/Bug_Reports.md`](./bug-reports/Bug_Reports.md) — Detailed incident reports (`BUG-01`–`BUG-03`) with Severity, Priority, Environment, Preconditions, Steps to Reproduce, Expected vs. Actual results, and visual proof.
* **Test Summary Report (`TSR-SD-2026-01`):** [`./docs/Test_Summary_Report.md`](./docs/Test_Summary_Report.md) — Execution metrics, pass/fail rates, severity/priority distribution, and release readiness assessment.

---

## 📂 Repository Structure

```text
manual-qa-test-cases-bug-reports/
├── docs/
│   ├── Test_Plan.md                 # IEEE 829 Test Plan
│   └── Test_Summary_Report.md       # IEEE 829 Test Summary & Closure Report
├── test-cases/
│   └── Functional_Test_Cases.md     # Functional, negative & defect-probe test cases
├── bug-reports/
│   └── Bug_Reports.md               # Structured defect reports (BUG-01 to BUG-03)
├── screenshots/
│   ├── bug-01-broken-images.jpg     # BUG-01 evidence: identical wrong thumbnail on catalog grid
│   ├── bug-02-detail-image-mismatch.png # BUG-02 evidence: valid detail image vs grid image
│   └── bug-03-remove-button-issue.png   # BUG-03 evidence: cart/remove action behavior
└── README.md                        # Portfolio documentation & executive summary
```

---

## 📊 Execution & Defect Overview

| Metric | Value | Notes |
| :--- | :--- | :--- |
| **Total Test Cases Executed** | **12** | Positive, negative, boundary/validation & `problem_user` checks |
| **Passed** | **9 (75.0%)** | Core `standard_user` authentication, cart & checkout flows verified |
| **Failed** | **3 (25.0%)** | Mapped directly to `BUG-01`, `BUG-02`, and `BUG-03` |
| **Open Defects Logged** | **3** | `2` High / P1, `1` Medium / P2 |

---

## 🐛 Highlighted Defect Evidence

### BUG-01 — Identical Wrong Thumbnail Across Inventory Products (`problem_user`)
![BUG-01 Broken Catalog Images](./screenshots/bug-01-broken-images.jpg)

### BUG-02 — Product Detail Image vs. Inventory Grid Mapping Mismatch
![BUG-02 Detail Image Mismatch](./screenshots/bug-02-detail-image-mismatch.png)

### BUG-03 — Remove Button / Item State Behavior
![BUG-03 Remove Button Issue](./screenshots/bug-03-remove-button-issue.png)

---

## 👤 Author

**Samitha Tharanga Wijesinghe**  
B.Sc. (Hons) in Information Technology Undergraduate | Aspiring QA & Test Automation Engineer  
- **GitHub:** [@samithatharanga](https://github.com/samithatharanga)