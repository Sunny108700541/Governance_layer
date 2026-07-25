# Governance Layer for Financial Agents — HLD & LLD (Mermaid Diagrams)

Companion to `Governance_Layer_Architecture.md`. All diagrams below are valid Mermaid.js and can be pasted directly into any Mermaid renderer (mermaid.live, Confluence, GitHub, Notion, etc.).

---

## 1. High-Level Design (HLD) — System Architecture

```mermaid
flowchart TB
    subgraph Agents["AI Agent Fleet"]
        A1[Payment Agent]
        A2[Trading Agent]
        A3[Loan Agent]
        A4[KYC Agent]
    end

    subgraph Admin["Admin / Operator"]
        AD[Admin Dashboard<br/>Policy Mgmt, Approvals, Audit UI]
    end

    A1 & A2 & A3 & A4 -->|Agent Requests| GW[API Gateway<br/>TLS Termination + Coarse Rate Limit]
    AD -->|Governance / Admin APIs| GW

    GW --> GOV

    subgraph GOV["Governance Layer"]
        direction TB
        AUTH[Authentication Service]
        REG[Agent Registry]
        KS[Kill Switch]
        PERM[Permission Engine RBAC/ABAC]
        SPEND[Spend Limit Engine]
        VEL[Velocity Check]
        RATE[Rate Limiter]
        TGD[Time / Geo / Device Policy]
        RISK[Risk Engine]
        COMP[Compliance Engine]
        APPR[Approval Engine]
        AUDIT[Audit Logger]
        MON[Monitoring / Metrics]

        AUTH --> REG --> KS --> PERM --> SPEND --> VEL --> RATE --> TGD --> RISK --> COMP --> APPR
        APPR --> AUDIT
        AUDIT --> MON
    end

    GOV -->|Redis: counters, cache, kill-switch state| REDIS[(Redis)]
    GOV -->|PostgreSQL: policies, agents, ledger, audit| PG[(PostgreSQL)]
    GOV -->|Kafka: audit stream, kill-switch pub/sub| KFK[(Kafka)]

    GOV -->|If ALLOWED| CORE

    subgraph CORE["Core Banking APIs"]
        CB1[Payment]
        CB2[Loan]
        CB3[UPI]
        CB4[Cards]
    end

    MON --> DASH[Grafana / Prometheus / Splunk]
    AD -.->|Kill Switch Trigger| KS
    AD -.->|Approve / Reject| APPR
    AD -.->|Query| AUDIT
```

---

## 2. Request Lifecycle — Sequence Diagram (End-to-End)

```mermaid
sequenceDiagram
    autonumber
    participant AG as AI Agent
    participant GW as API Gateway
    participant AUTH as Auth Service
    participant REG as Agent Registry
    participant KS as Kill Switch
    participant PERM as Permission Engine
    participant SPEND as Spend Limit Engine
    participant VEL as Velocity Check
    participant RATE as Rate Limiter
    participant TGD as Time/Geo/Device
    participant RISK as Risk Engine
    participant COMP as Compliance Engine
    participant APPR as Approval Engine
    participant AUD as Audit Logger (Kafka)
    participant CB as Core Banking API

    AG->>GW: POST /evaluate (action, amount, account, ip, device)
    GW->>AUTH: Verify JWT / API-Key / Cert
    alt Auth fails
        AUTH-->>AG: 401 Unauthorized
    end
    AUTH->>REG: Check agent status
    alt Not ACTIVE
        REG-->>AG: 403 Agent Inactive/Blocked/Suspended
    end
    REG->>KS: Check kill-switch (global/type/agent)
    alt Kill Switch ON
        KS-->>AG: 503 Service Halted
    end
    KS->>PERM: Check action + resource scope
    alt Denied
        PERM-->>AG: 403 Forbidden
    end
    PERM->>SPEND: Check per-txn/day/month caps (Redis Lua atomic)
    alt Limit exceeded
        SPEND-->>AG: 403 Limit Exceeded
    end
    SPEND->>VEL: Sliding window burst check
    alt Burst detected
        VEL-->>AG: 429 Suspicious Velocity
    end
    VEL->>RATE: Token bucket check
    alt Rate exceeded
        RATE-->>AG: 429 Rate Limited
    end
    RATE->>TGD: Time / Geo / Device validation
    alt Policy violated
        TGD-->>AG: 403 Policy Violation
    end
    TGD->>RISK: Compute behavioral risk score
    RISK->>COMP: AML / KYC / Sanctions / PEP / Blacklist check
    alt Compliance blocked
        COMP-->>AG: 403 Compliance Block
    end
    COMP->>APPR: Route by value + risk score
    alt High value or high risk
        APPR-->>AG: 202 Pending Approval
        APPR->>AUD: Log PENDING event
    else Auto-approved
        APPR->>AUD: Log ALLOW event (async, non-blocking)
        APPR->>CB: Call Core Banking API
        CB-->>APPR: Response
        APPR->>AUD: Log final result
        APPR-->>AG: 200 OK + Result
    end
```

---

## 3. LLD — Authentication Service (Sequence)

```mermaid
sequenceDiagram
    autonumber
    participant AG as AI Agent
    participant GW as API Gateway
    participant AUTH as Auth Service
    participant REDIS as Redis (revocation cache)
    participant PG as PostgreSQL (credentials)

    AG->>GW: Request with Authorization header
    GW->>AUTH: Forward credential

    alt JWT
        AUTH->>AUTH: Verify RS256 signature, exp, iss, agent_id claim
    else API Key
        AUTH->>PG: Lookup hashed key
        AUTH->>REDIS: Check revocation cache
    else mTLS Certificate
        AUTH->>AUTH: Verify against CA chain, extract SAN identity
    end

    alt Valid
        AUTH-->>GW: AuthContext{agent_id, agent_type, auth_method}
    else Invalid / Revoked
        AUTH-->>GW: 401 Unauthorized
    end
```

---

## 4. LLD — Permission Engine (RBAC/ABAC Decision Flow)

```mermaid
flowchart TD
    START([Incoming Request: agent_type, action, resource_id]) --> LOOKUP[Load Policy Doc for agent_type from OPA/PostgreSQL]
    LOOKUP --> CHK1{Action in allowed_actions?}
    CHK1 -->|No| DENY1[DENY: Action Not Permitted]
    CHK1 -->|Yes| CHK2{Resource within resource_scope?<br/>e.g. account_range}
    CHK2 -->|No| DENY2[DENY: Out of Scope]
    CHK2 -->|Yes| ALLOW[ALLOW: Proceed to Spend Limit Check]

    style DENY1 fill:#424242,color:#ffffff,stroke:#616161
style DENY2 fill:#424242,color:#ffffff,stroke:#616161
style ALLOW fill:#2e3b2b,color:#ffffff,stroke:#4caf50
```

---

## 5. LLD — Spend Limit Engine (Atomic Check-and-Increment)

```mermaid
sequenceDiagram
    autonumber
    participant REQ as Incoming Request
    participant SL as Spend Limit Engine
    participant RED as Redis (Lua Script)
    participant PG as PostgreSQL (Durable Ledger)

    REQ->>SL: {agent_id, amount}
    SL->>RED: EVAL Lua: GET spend:agent:day, spend:agent:month
    RED-->>SL: current_day_total, current_month_total

    SL->>SL: Compare amount vs per_txn_cap
    alt Exceeds per-txn cap
        SL-->>REQ: DENY (TXN_LIMIT_EXCEEDED)
    end

    SL->>SL: Compare (day_total + amount) vs per_day_cap
    alt Exceeds per-day cap
        SL-->>REQ: DENY (DAILY_LIMIT_EXCEEDED)
    end

    SL->>SL: Compare (month_total + amount) vs per_month_cap
    alt Exceeds per-month cap
        SL-->>REQ: DENY (MONTHLY_LIMIT_EXCEEDED)
    end

    SL->>RED: Lua: INCRBY day/month counters (atomic, TTL set)
    RED-->>SL: OK
    SL->>PG: Async write to spend_ledger (reconciliation)
    SL-->>REQ: ALLOW, proceed to Velocity Check
```

---

## 6. LLD — Velocity Check & Rate Limiter (Sliding Window + Token Bucket)

```mermaid
flowchart TD
    A([Request arrives]) --> B[Add timestamp to Redis sorted set<br/>velocity:agent_id]
    B --> C[Trim entries older than window e.g. 5s]
    C --> D{count > threshold?<br/>e.g. 100 in 5s}
    D -->|Yes| E[DENY: SUSPICIOUS_VELOCITY<br/>Flag agent for review]
    D -->|No| F[Proceed to Rate Limiter]

    F --> G[Token Bucket: rate:agent_id in Redis]
    G --> H{Tokens available?}
    H -->|No| I[DENY 429: RATE_LIMITED]
    H -->|Yes| J[Consume token, decrement bucket]
    J --> K[ALLOW: Proceed to Time/Geo/Device Check]

    style DENY1 fill:#424242,color:#ffffff,stroke:#616161
style DENY2 fill:#424242,color:#ffffff,stroke:#616161
style ALLOW fill:#2e3b2b,color:#ffffff,stroke:#4caf50
```

---

## 7. LLD — Risk Engine (Behavioral Scoring)

```mermaid
flowchart TD
    A([Request: agent_id, amount, counterparty]) --> B[Load agent_behavior_baseline<br/>mean, stddev, typical_counterparties]
    B --> C[Compute z_score = amount - mean / stddev]
    C --> D[Check new_counterparty flag]
    D --> E[Check off_hours flag]
    E --> F[Check geo_mismatch flag]
    F --> G[Weighted Risk Score = f z_score, flags]

    G --> H{Risk Score Band}
    H -->|"< 30% Low"| I[Continue to Compliance Check]
    H -->|"30–70% Medium"| J[Flag for step-up / stricter approval threshold]
    H -->|"> 70% High"| K[Force Manual Approval or Reject]

    style I fill:#333333,color:#ffffff,stroke:#666666
    style J fill:#4f4f4f,color:#ffffff,stroke:#777777
    style K fill:#222222,color:#ffffff,stroke:#555555
```

---

## 8. LLD — Compliance Engine

```mermaid
flowchart TD
    A([Request: customer_id, account, counterparty, geo]) --> B{KYC Status}
    B -->|Pending| DENY1[DENY: KYC_PENDING]
    B -->|Verified| C{Sanctioned Country match?}
    C -->|Yes| DENY2[DENY: SANCTIONED_COUNTRY]
    C -->|No| D{Blacklisted Account?}
    D -->|Yes| DENY3[DENY: BLACKLISTED_ACCOUNT]
    D -->|No| E{PEP Match?}
    E -->|Yes| FLAG[FLAG: Route to Manual Approval]
    E -->|No| F{AML Pattern Check<br/>structuring / round-tripping}
    F -->|Suspicious| FLAG
    F -->|Clear| PASS[PASS: Proceed to Approval Engine]

    style DENY1 fill:#222222,color:#ffffff,stroke:#555555
    style DENY2 fill:#222222,color:#ffffff,stroke:#555555
    style DENY3 fill:#222222,color:#ffffff,stroke:#555555
    style FLAG fill:#4f4f4f,color:#ffffff,stroke:#777777
    style PASS fill:#333333,color:#ffffff,stroke:#666666
```

---

## 9. LLD — Approval Engine (Decision Matrix)

```mermaid
flowchart TD
    A([Request: amount, risk_score, compliance_flag]) --> B{compliance_flag == true?}
    B -->|Yes| MANUAL[Route to Manual Approval Queue]
    B -->|No| C{risk_score > 70%?}
    C -->|Yes| MANUAL
    C -->|No| D{amount > auto_approve_threshold?<br/>e.g. above configured cap}
    D -->|Yes| MANUAL
    D -->|No| AUTO[AUTO-APPROVE]

    MANUAL --> E[Write to approval_queue table]
    E --> F[Notify Approver via Kafka + Dashboard]
    F --> G[Agent receives 202 Pending]
    F --> H[Approver Decision]
    H -->|Approve| CALL[Call Core Banking API]
    H -->|Reject| REJ[DENY: MANUAL_REJECTED]

    AUTO --> CALL

    style AUTO fill:#333333,color:#ffffff,stroke:#666666
style CALL fill:#333333,color:#ffffff,stroke:#666666
style REJ fill:#222222,color:#ffffff,stroke:#555555
style MANUAL fill:#4f4f4f,color:#ffffff,stroke:#777777
```

---

## 10. LLD — Emergency Kill Switch Propagation

```mermaid
sequenceDiagram
    autonumber
    participant ADMIN as Admin Dashboard
    participant API as Admin API
    participant PG as PostgreSQL (kill_switch_state)
    participant KFK as Kafka (governance.kill-switch topic)
    participant N1 as Governance Node 1 (in-memory flag)
    participant N2 as Governance Node 2 (in-memory flag)
    participant N3 as Governance Node N (in-memory flag)

    ADMIN->>API: POST /admin/v1/kill-switch {scope, scope_value, activate:true}
    API->>PG: Persist kill_switch_state (audit trail)
    API->>KFK: Publish kill-switch event
    par Broadcast to all nodes
        KFK-->>N1: kill-switch ON event
        KFK-->>N2: kill-switch ON event
        KFK-->>N3: kill-switch ON event
    end
    N1->>N1: Update in-memory flag (< 1s)
    N2->>N2: Update in-memory flag (< 1s)
    N3->>N3: Update in-memory flag (< 1s)
    Note over N1,N3: Any node missing the event<br/>self-heals via periodic Redis reconciliation poll
    N1-->>ADMIN: All subsequent requests return 503 Service Halted
```

---

## 11. LLD — Audit Logger (Async Non-Blocking Pipeline)

```mermaid
sequenceDiagram
    autonumber
    participant GOV as Governance Decision Path
    participant KFK as Kafka (governance.audit topic)
    participant CONS as Audit Consumer Service
    participant PG as PostgreSQL (audit_log, partitioned)
    participant SPLUNK as Splunk / SIEM (optional)

    GOV->>GOV: Finalize decision (ALLOW/DENY/PENDING)
    GOV-->>GOV: Return response to Agent (does NOT wait for audit write)
    GOV->>KFK: Publish audit event (async, fire-and-forget)
    KFK->>CONS: Consume event
    CONS->>PG: Insert into audit_log (append-only)
    CONS->>SPLUNK: Forward for long-term SIEM / regulatory search
    Note over GOV,SPLUNK: Decision latency to Agent is unaffected<br/>by audit persistence time
```

---

## 12. Data Model — Entity Relationship Diagram

```mermaid
erDiagram
    AGENTS ||--o{ SPEND_LIMITS : has
    AGENTS ||--o{ SPEND_LEDGER : generates
    AGENTS ||--o{ AUDIT_LOG : produces
    AGENTS ||--o{ APPROVAL_QUEUE : triggers
    AGENTS ||--o{ AGENT_BEHAVIOR_BASELINE : has
    AGENTS ||--o{ POLICIES : governed_by
    KILL_SWITCH_STATE ||--o{ AGENTS : may_halt

    AGENTS {
        string agent_id PK
        string agent_type
        string status
        string credential_ref
        string allowed_geo
        string allowed_time_window
        string trusted_devices
        datetime created_at
    }

    POLICIES {
        string policy_id PK
        string agent_type
        string action
        string resource_scope
        string effect
        int version
        string updated_by
        datetime updated_at
    }

    SPEND_LIMITS {
        string agent_id FK
        decimal per_txn_cap
        decimal per_day_cap
        decimal per_month_cap
    }

    SPEND_LEDGER {
        string id PK
        string agent_id FK
        decimal amount
        string txn_id
        string window_type
        string window_key
        datetime created_at
    }

    COMPLIANCE_LISTS {
        string list_type
        string value
        datetime added_at
        string source
    }

    APPROVAL_QUEUE {
        string approval_id PK
        string agent_id FK
        string request_payload
        decimal risk_score
        string status
        string approver_id
        datetime decided_at
    }

    KILL_SWITCH_STATE {
        string scope
        string scope_value
        boolean is_active
        string activated_by
        datetime activated_at
    }

    AUDIT_LOG {
        string event_id PK
        string agent_id FK
        string action
        string decision
        string reason_code
        string policy_chain
        datetime timestamp
        int latency_ms
    }

    AGENT_BEHAVIOR_BASELINE {
        string agent_id FK
        decimal mean_amount
        decimal stddev_amount
        string typical_counterparties
        datetime last_updated
    }
```

---

## 13. Component / Class Diagram — Governance Service Layer

```mermaid
classDiagram
    class GovernanceOrchestrator {
        +evaluate(request) DecisionResult
    }
    class AuthenticationService {
        +verify(credential) AuthContext
    }
    class AgentRegistry {
        +getStatus(agent_id) AgentStatus
        +updateStatus(agent_id, status)
    }
    class KillSwitchService {
        +isActive(scope, scope_value) bool
        +activate(scope, scope_value)
        +deactivate(scope, scope_value)
    }
    class PermissionEngine {
        +check(agent_type, action, resource) bool
    }
    class SpendLimitEngine {
        +checkAndReserve(agent_id, amount) bool
    }
    class VelocityCheckEngine {
        +checkBurst(agent_id) bool
    }
    class RateLimiter {
        +allowRequest(agent_id) bool
    }
    class ContextPolicyEngine {
        +checkTimeGeoDevice(agent_id, ctx) bool
    }
    class RiskEngine {
        +computeScore(agent_id, request) float
    }
    class ComplianceEngine {
        +check(customer_id, account, geo) ComplianceResult
    }
    class ApprovalEngine {
        +decide(amount, risk_score, compliance_flag) ApprovalDecision
    }
    class AuditLogger {
        +log(event) void
    }
    class CoreBankingClient {
        +call(action, payload) BankingResponse
    }

    GovernanceOrchestrator --> AuthenticationService
    GovernanceOrchestrator --> AgentRegistry
    GovernanceOrchestrator --> KillSwitchService
    GovernanceOrchestrator --> PermissionEngine
    GovernanceOrchestrator --> SpendLimitEngine
    GovernanceOrchestrator --> VelocityCheckEngine
    GovernanceOrchestrator --> RateLimiter
    GovernanceOrchestrator --> ContextPolicyEngine
    GovernanceOrchestrator --> RiskEngine
    GovernanceOrchestrator --> ComplianceEngine
    GovernanceOrchestrator --> ApprovalEngine
    GovernanceOrchestrator --> AuditLogger
    GovernanceOrchestrator --> CoreBankingClient
```

---

## 14. Agent Status — State Diagram

```mermaid
stateDiagram-v2
    [*] --> INACTIVE : Agent Registered
    INACTIVE --> ACTIVE : Admin Activates
    ACTIVE --> SUSPENDED : Risk/Compliance Trigger
    ACTIVE --> BLOCKED : Admin Blocks / Kill Switch
    SUSPENDED --> ACTIVE : Admin Reinstates
    BLOCKED --> ACTIVE : Admin Reinstates (manual review)
    ACTIVE --> INACTIVE : Admin Deactivates
    BLOCKED --> [*] : Agent Decommissioned
```

---

*All diagrams are self-contained and can be rendered independently. Update this file alongside `Governance_Layer_Architecture.md` whenever the design changes — treat both as the versioned source of truth.*
