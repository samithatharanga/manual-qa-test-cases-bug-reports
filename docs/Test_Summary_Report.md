# 📊 IEEE 829 Test Summary Report — SauceDemo QA Cycle

**Report ID:** `TSR-SD-2026-01`  
**Standard:** IEEE 829 / ISTQB Test Closure & Reporting  
**Executed By:** Samitha Tharanga Wijesinghe  

---

## 1. Execution Summary Metrics
| Metric | Count / Value |
| :--- | :--- |
| **Total Test Cases Executed** | 12 |
| **Passed** | 9 (75.0%) |
| **Failed** | 3 (25.0%) |
| **Blocked / Skipped** | 0 (0.0%) |
| **Total Defects Logged** | 3 (`BUG-01`, `BUG-02`, `BUG-03`) |

---

## 2. Defect Breakdown by Severity & Priority
| Severity | Priority | Count | Defect IDs |
| :--- | :--- | :--- | :--- |
| **High** | P1 | 2 | `BUG-01` (Catalog image mismatch), `BUG-02` (Checkout Last Name input failure) |
| **Medium** | P2 | 1 | `BUG-03` (Inventory/Cart Remove button state failure) |

---

## 3. Release Readiness Assessment
* **Standard User Flow:** Stable; all smoke and critical-path checkout journeys pass.
* **Overall Release Recommendation:** **Conditional Hold / Do Not Release** until `BUG-01` and `BUG-02` (High Severity / P1) are resolved and verified via regression testing.
