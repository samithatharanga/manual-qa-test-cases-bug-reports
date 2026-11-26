# 📋 IEEE 829 Standard Test Plan — SauceDemo E-Commerce Application

**Document ID:** `TP-SD-2026-01`  
**Standard Compliance:** IEEE 829-2008 / ISTQB Foundation Level Syllabus  
**Author:** Samitha Tharanga Wijesinghe  

---

## 1. Test Plan Identifier & Introduction
This document defines the structured Quality Assurance Test Plan for the **SauceDemo** web application (`https://www.saucedemo.com/`), authored in alignment with **IEEE 829** test documentation guidelines and **ISTQB** functional testing principles.

## 2. Test Items (System Under Test)
* **Application:** SauceDemo E-Commerce Web Portal (v2.x)
* **Modules Covered:** Authentication (`/`), Product Inventory (`/inventory.html`), Product Detail View (`/inventory-item.html`), Shopping Cart (`/cart.html`), and Checkout Workflow (`/checkout-step-one.html` to `/checkout-complete.html`).

## 3. Features to be Tested (In-Scope)
* **Authentication & Role Behavior:** Valid login (`standard_user`), invalid credentials, locked account restriction (`locked_out_user`), and defect-prone account behavior (`problem_user`).
* **Catalog & Asset Rendering:** Product grid display, product detail navigation, image asset mapping, and price/name sorting.
* **Cart & Checkout State Management:** Adding/removing items, cart badge synchronization, mandatory field validation, and end-to-end order completion.

## 4. Features Not to be Tested (Out-of-Scope)
* Backend payment gateway settlement and database persistence (simulated front-end mock environment).
* Automated CI/CD regression execution (documented separately in the Playwright automation repository).

## 5. Testing Approach (ISTQB Techniques)
* **Black-Box Functional Testing:** Equivalence Partitioning and Error Guessing applied to login and checkout input fields.
* **Exploratory & Defect-Based Testing:** Session-based exploratory testing using `problem_user` to uncover UI, asset-mapping, and state-management anomalies.

## 6. Item Pass/Fail, Suspension & Resumption Criteria
* **Pass Criteria:** Actual behavior matches the documented Expected Result with zero Critical/High functional or UI defects.
* **Fail Criteria:** Application blocks user workflow, displays incorrect assets/data, or violates expected state transitions.
* **Suspension/Resumption:** Testing is suspended if the public host becomes unreachable (`HTTP 5xx`) and resumed once connectivity is restored.

## 7. Test Deliverables (IEEE 829 Artefacts)
1. **Test Plan:** `docs/Test_Plan.md`
2. **Test Case Specification:** `test-cases/Functional_Test_Cases.md`
3. **Test Incident / Defect Reports:** `bug-reports/Bug_Reports.md`
4. **Test Summary Report:** `docs/Test_Summary_Report.md`
5. **Visual Execution & Defect Evidence:** `screenshots/`

## 8. Test Environment
* **URL:** `https://www.saucedemo.com/`
* **OS & Browsers:** Windows / macOS — Google Chrome & Microsoft Edge (Desktop Viewport)
* **Test Accounts:** `standard_user`, `locked_out_user`, `problem_user` (Password: `secret_sauce`)

## 9. Risks & Contingencies
| Risk | Likelihood | Impact | Mitigation |
| :--- | :--- | :--- | :--- |
| External demo site latency or downtime | Low | Medium | Re-verify across browser sessions and capture timestamped visual evidence. |
| Incomplete defect reproduction steps | Low | High | Enforce strict IEEE 829 defect reporting fields (Preconditions, Steps, Expected vs. Actual, Evidence). |
