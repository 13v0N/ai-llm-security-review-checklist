# AI/LLM Security Review Checklist

This checklist is designed for reviewing security and privacy risks in LLM, RAG, and AI agent applications.

## 1. System Overview

### What to check
- What is the main purpose of the AI/LLM application?
- Which users can access the system?
- What data sources does the system use?
- Does the system use RAG, external tools, plugins, APIs, or autonomous agent actions?
- Which LLM providers, vector databases, and infrastructure components are involved?

### Evidence to request
- Architecture diagram
- Data flow diagram
- List of integrations
- List of LLM providers and APIs
- User roles and permissions

---

## 2. Data Classification

### What to check
- Does the system process personal data, confidential data, credentials, internal documents, or regulated data?
- Is user input stored?
- Are prompts and responses logged?
- Are documents embedded into a vector database?
- Are data retention rules defined?

### Risks
- Sensitive data leakage
- Excessive data retention
- Unauthorized access to indexed documents
- Exposure of personal data through prompts, logs, or model responses

### Recommended controls
- Classify data before ingestion
- Define retention periods
- Mask or redact sensitive data where appropriate
- Restrict access to sensitive datasets
- Avoid storing unnecessary prompts and responses

---

## 3. Authentication and Authorization

### What to check
- How are users authenticated?
- Are roles and permissions clearly defined?
- Does the system enforce authorization before accessing documents, tools, APIs, or actions?
- Are admin functions separated from regular user functions?
- Is service-to-service access controlled?

### Risks
- Broken access control
- Cross-user data exposure
- Excessive privileges
- Unauthorized tool or API usage

### Recommended controls
- Apply RBAC or ABAC
- Enforce authorization before retrieval and tool execution
- Use least privilege for users, services, and agents
- Review admin and service accounts regularly

---

## 4. RAG Security

### What to check
- What documents are indexed?
- Who can upload documents?
- Are uploaded documents trusted or untrusted?
- Does retrieval respect user, tenant, and document permissions?
- Can retrieved documents influence the model with malicious instructions?

### Risks
- Cross-user document leakage
- RAG poisoning
- Indirect prompt injection
- Retrieval of outdated, unauthorized, or malicious content

### Recommended controls
- Apply access control before retrieval
- Separate trusted and untrusted sources
- Track document ownership and tenant boundaries
- Treat retrieved content as untrusted input
- Monitor unusual retrieval patterns

---

## 5. Prompt Injection

### What to check
- Can users override system instructions?
- Can retrieved documents contain malicious instructions?
- Can the model be tricked into revealing hidden prompts, policies, or sensitive data?
- Are there test cases for jailbreaks and prompt injection attempts?

### Risks
- System prompt leakage
- Policy bypass
- Unauthorized data disclosure
- Unsafe tool execution

### Recommended controls
- Separate system instructions from user and retrieved content
- Treat all user and retrieved content as untrusted
- Add prompt injection test cases
- Limit what the model can access and execute
- Do not rely only on prompt wording as a security boundary

---

## 6. AI Agent Tool Permissions

### What to check
- What tools can the AI agent use?
- Can the agent read, write, delete, send, approve, or trigger actions?
- Are dangerous actions protected by human approval?
- Are tool calls logged and reviewable?
- Are tool permissions scoped by user role and business need?

### Risks
- Excessive agency
- Unauthorized actions
- Data modification or deletion
- Abuse of external APIs
- Business logic abuse

### Recommended controls
- Use least privilege for tools
- Require human approval for high-impact actions
- Log all tool calls
- Scope tools by user, role, and context
- Disable unnecessary tools

---

## 7. Logging and Monitoring

### What to check
- Are prompts, responses, retrieved documents, embeddings, and tool calls logged?
- Do logs contain personal data or secrets?
- Who can access logs?
- Are AI-specific abuse patterns monitored?
- Are suspicious prompts and outputs detectable?

### Risks
- Sensitive data exposure through logs
- Lack of incident visibility
- Undetected prompt injection or abuse
- Excessive retention of personal data

### Recommended controls
- Mask or redact sensitive data in logs
- Restrict access to logs
- Define retention periods
- Monitor suspicious prompts, retrievals, and tool calls
- Keep audit trails for high-risk actions

---

## 8. Secrets Management

### What to check
- Where are API keys, tokens, and credentials stored?
- Are secrets exposed in prompts, logs, code, or configuration files?
- Are LLM provider keys scoped and rotated?
- Can the AI agent access secrets directly?

### Risks
- Credential leakage
- Unauthorized access to LLM providers or APIs
- Abuse of exposed tokens
- Lateral movement through leaked secrets

### Recommended controls
- Store secrets in a dedicated secrets manager
- Never expose secrets to the LLM context
- Rotate keys regularly
- Use scoped API keys
- Monitor abnormal API usage

---

## 9. Output Handling

### What to check
- Where is model output displayed or executed?
- Can output contain unsafe code, commands, links, or instructions?
- Is output used by downstream systems?
- Are there filters for sensitive data and unsafe content?

### Risks
- Insecure output handling
- Leakage of sensitive information
- Unsafe downstream execution
- User manipulation through generated content

### Recommended controls
- Validate and sanitize model outputs
- Avoid executing model output directly
- Filter sensitive data
- Add review steps for high-risk outputs
- Clearly separate generated content from trusted system actions

---

## 10. Human-in-the-loop Controls

### What to check
- Which actions require human review?
- Are approvals logged?
- Can users override or approve high-risk actions?
- Is there a clear escalation path for suspicious behavior?

### Risks
- Fully automated high-impact decisions
- Unauthorized business actions
- Lack of accountability
- Poor incident response

### Recommended controls
- Require approval for high-impact actions
- Log approval decisions
- Define escalation workflows
- Disable autonomous execution for sensitive operations

---

## 11. Incident Response

### What to check
- Is there an incident response process for AI-specific risks?
- Can the team investigate prompt injection attempts, data leakage, unsafe tool calls, or model abuse?
- Are logs sufficient for investigation?
- Are rollback and containment steps defined?

### Risks
- Slow response to AI-specific incidents
- Inability to investigate abuse
- Repeated exploitation of the same weakness
- Unclear ownership

### Recommended controls
- Define AI-specific incident scenarios
- Assign responsible owners
- Keep investigation logs
- Create playbooks for prompt injection, data leakage, and tool abuse
- Review incidents and update controls
