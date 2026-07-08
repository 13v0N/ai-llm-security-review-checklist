# AI/LLM Security Risk Table Template

This template can be used to document security and privacy risks found during a review of LLM, RAG, and AI agent applications.

## Risk Rating Scale

| Severity | Description |
|---|---|
| Critical | Major data breach, unsafe high-impact action, or compromise of a sensitive business process. |
| High | Sensitive data leakage, broken access control, or serious abuse of AI functionality. |
| Medium | Limited data exposure, weakened security controls, or increased abuse potential. |
| Low | Limited impact, but should be tracked and improved. |

## Risk Table

| ID | Risk | Scenario | Severity | Recommended Mitigation | Status |
|---|---|---|---|---|---|
| R-001 | Cross-user document leakage in RAG | A user retrieves documents that belong to another user or tenant through semantic search. | High | Enforce authorization before retrieval. Apply user and tenant filtering at query level. | Open |
| R-002 | Prompt injection through retrieved documents | A malicious document manipulates the LLM response or bypasses system instructions. | High | Treat retrieved content as untrusted input. Add prompt injection tests. Separate system instructions from retrieved content. | Open |
| R-003 | Sensitive data stored in prompts and logs | Prompts, responses, or retrieved documents containing PII are stored without masking or retention limits. | High | Mask or redact sensitive data. Restrict log access. Define retention periods. | Open |
| R-004 | Excessive AI agent tool permissions | An AI agent can call tools or APIs beyond the user's actual business need. | High | Apply least privilege. Scope tools by user role. Require approval for high-impact actions. | Open |
| R-005 | System prompt leakage | A user manipulates the model into revealing hidden instructions or internal policies. | Medium | Test for leakage. Avoid storing sensitive secrets or policies in prompts. Limit sensitive context. | Open |
| R-006 | No human approval for high-impact actions | An AI agent can perform sensitive actions without human confirmation. | High | Require human-in-the-loop approval for high-risk operations. Log approval decisions. | Open |
| R-007 | Weak monitoring of AI-specific abuse | Prompt injection attempts, abnormal retrievals, or suspicious tool calls are not monitored. | Medium | Monitor suspicious prompts, retrieval patterns, and tool calls. Define AI abuse alerts. | Open |
| R-008 | Secrets exposed to LLM context | API keys, tokens, or credentials may be included in prompts, logs, or model context. | Critical | Store secrets in a secrets manager. Never expose secrets to LLM context. Rotate keys regularly. | Open |

## Review Workflow

1. Identify risks during the AI/LLM security review.
2. Assign severity based on business impact.
3. Collect evidence.
4. Define mitigation actions.
5. Assign an owner.
6. Track the status until closure.

## Common Status Values

| Status | Meaning |
|---|---|
| Open | Risk is identified but not yet mitigated. |
| In Progress | Mitigation is being implemented. |
| Accepted | Business accepted the risk. |
| Mitigated | Controls were implemented. |
| Closed | Risk was reviewed and closed. |
