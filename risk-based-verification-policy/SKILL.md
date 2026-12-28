---
name: risk-based-verification-policy
description: Apply fail-closed mandatory verification gates and LOW/MEDIUM/HIGH/CRITICAL risk-tier escalation rules without cross-gate score averaging.
aliases: [risk-verification, fail-closed-gates]
triggers: [RiskBasedVerificationPolicy, mandatory verification gates, high risk approval]
allowed-tools: Read, Grep, Bash
---

# Fail-Closed Risk-Based Verification Policy

1. **Mandatory Code Gates (`DefaultVerificationPolicy`)**: `compilation`, `staticAnalysis`, `unitTests`, and `security` must each pass independently (non-code doc/config tasks require `requirementReview`).
2. **Zero Score Averaging (`RiskBasedVerificationPolicy`)**: Never average a high test score with a failing security or compilation check — any failing mandatory gate blocks completion.
3. **High-Risk Escalation**: Changes touching auth, cryptography, payments, policy enforcement, or destructive migrations classify as `HIGH` / `CRITICAL` and require `requireHumanApprovalHighRisk`.
