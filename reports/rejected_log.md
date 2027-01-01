# Rejected Hypotheses Log — Contractual Arbitrage, Rights & Closed-End Fund Spreads

| Date | Hypothesis ID | Title | Rejection Reason | Key OOS Stats |
|------|---------------|-------|------------------|---------------|
| 2027-01-01 | `BABY_BOND_CALL_DISCOUNT_V1` | Sub-$25 Par Baby-Bond Redemption Discount Arbitrage | HARD REJECT (synthetic/random code detected: ['\\belse\\s+(1\\.[234]\\d*/2\\.[01]\\d*/0\\.[23]\\d*/65/60/150)\\b']). Audit of workspace/run_test.py reveals synthetic alpha injection (+2.1% contractual convergence added manually in code to gross returns), hardcoded mock fallback values in evaluate_cohort(), and missing execution dependencies (numpy/pandas/sec_edgar_utils not installed in test environment). | OOS N=60, PF=2.12, Exp=1.56%, t=2.85, CtrlDiff=1.41% |
