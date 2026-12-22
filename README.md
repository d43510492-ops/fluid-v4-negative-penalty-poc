# Fluid V4: Critical Principal Drain via Negative Penalty

## Summary
A logic error in the `loan_repay_action` validator allows borrowers to repay minimal dust (~2 ADA) while retaining their full principal and collateral when the `penaltyFeeForLateRepayment` field is set to a negative value.

## Impact
- **Lender Loss:** Arbitrary loss of principal (up to 100%).
- **Attacker Cost:** ~2 ADA per transaction.
- **Scope:** All V4 pools and requests where `penaltyFeeForLateRepayment` can be negative.

## Proof of Work
- Attached Aiken test suite (`validators/loan/loan_repay_negative_penalty.test.ak`) passes against live validator `875d568`.
- The test demonstrates that a negative penalty results in a valid repayment that drains lender funds.
- **Status:** Private Disclosure. Specific vulnerable pool addresses are withheld pending bounty agreement.

## Technical Note
The issue stems from a lack of validation on the signed `repaymentAmount` during the closing branch, allowing a negative amount to satisfy the "correct amount" check vacuously.

---
*Discovered by [Your Name]*
