# Specification Writing Guide

A comprehensive guide to writing effective, enterprise-grade specifications.

## Table of Contents

1. [Fundamentals](#fundamentals)
2. [Writing Style](#writing-style)
3. [Requirements Language](#requirements-language)
4. [Technical Specifications](#technical-specifications)
5. [Diagrams and Visuals](#diagrams-and-visuals)
6. [Common Pitfalls](#common-pitfalls)
7. [Advanced Techniques](#advanced-techniques)

---

## Fundamentals

### What Makes a Good Spec?

A good specification is:

- **Complete**: Contains all information needed to implement
- **Consistent**: No contradictions within the document
- **Unambiguous**: Only one possible interpretation
- **Verifiable**: Can be tested/validated objectively
- **Modifiable**: Easy to update as requirements evolve
- **Traceable**: Links to business objectives and user needs

### Audience Awareness

Write for multiple audiences:

| Audience | What They Need |
|----------|----------------|
| Developers | Technical details, edge cases, data models |
| QA Engineers | Test scenarios, acceptance criteria |
| Product Managers | Scope, timelines, dependencies |
| Stakeholders | Business value, metrics, risks |
| Operations | Deployment, monitoring, rollback |

### Spec Anatomy

Every spec should answer:

1. **WHY** - Business context and motivation
2. **WHAT** - Scope and deliverables
3. **HOW** - Technical approach and design
4. **WHEN** - Timeline and milestones
5. **WHO** - Stakeholders and responsibilities

---

## Writing Style

### Be Direct and Concise

```
❌ Bad:  "It would be nice if the system could potentially 
         provide users with the ability to maybe export data."

✅ Good: "Users MUST be able to export their data in CSV format."
```

### Use Active Voice

```
❌ Bad:  "The form will be validated by the system."
✅ Good: "The system validates the form."
```

### Avoid Ambiguity

```
❌ Bad:  "The system should handle large files."
✅ Good: "The system MUST accept files up to 100MB."

❌ Bad:  "Response should be fast."
✅ Good: "Response time MUST be under 200ms at p95."

❌ Bad:  "Support recent browsers."
✅ Good: "Support Chrome 90+, Firefox 88+, Safari 14+, Edge 90+."
```

### Define Terms

Create a glossary for domain-specific terms:

```markdown
## Glossary

| Term | Definition |
|------|------------|
| Tenant | A distinct customer organization in the system |
| Workspace | A collaborative environment within a tenant |
| Asset | Any file or resource uploaded by users |
```

---

## Requirements Language

Use RFC 2119 keywords for precise requirement levels:

| Keyword | Meaning |
|---------|---------|
| **MUST** | Absolute requirement |
| **MUST NOT** | Absolute prohibition |
| **SHOULD** | Recommended, but exceptions possible |
| **SHOULD NOT** | Not recommended, but exceptions possible |
| **MAY** | Optional feature |

### Examples

```markdown
## Authentication Requirements

1. Users MUST authenticate via SSO or email/password
2. Sessions MUST expire after 24 hours of inactivity  
3. Failed login attempts SHOULD be rate-limited
4. Users MAY enable two-factor authentication
5. Passwords MUST NOT be stored in plain text
```

---

## Technical Specifications

### Data Models

Define schemas precisely:

```markdown
## User Entity

| Field | Type | Constraints | Description |
|-------|------|-------------|-------------|
| id | UUID | PK, NOT NULL | Unique identifier |
| email | string(255) | UNIQUE, NOT NULL | User email address |
| name | string(100) | NOT NULL | Display name |
| role | enum | NOT NULL | One of: admin, member, guest |
| created_at | timestamp | NOT NULL | Creation timestamp (UTC) |
| updated_at | timestamp | NOT NULL | Last update timestamp (UTC) |
| deleted_at | timestamp | NULL | Soft delete timestamp |
```

### API Contracts

Specify endpoints completely:

```markdown
## Create User Endpoint

**POST** `/api/v1/users`

### Request Headers
| Header | Required | Description |
|--------|----------|-------------|
| Authorization | Yes | Bearer token |
| Content-Type | Yes | application/json |
| X-Request-ID | No | Idempotency key |

### Request Body
```json
{
  "email": "user@example.com",
  "name": "John Doe",
  "role": "member"
}
```

### Response Codes
| Code | Condition |
|------|-----------|
| 201 | User created successfully |
| 400 | Invalid request body |
| 401 | Missing or invalid auth token |
| 409 | Email already exists |
| 429 | Rate limit exceeded |
| 500 | Internal server error |

### Success Response (201)
```json
{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "email": "user@example.com",
  "name": "John Doe",
  "role": "member",
  "created_at": "2024-01-15T10:30:00Z"
}
```
```

### State Machines

Document state transitions:

```markdown
## Order States

```
┌─────────┐    payment    ┌───────────┐
│ PENDING │──────────────▶│ CONFIRMED │
└─────────┘               └───────────┘
     │                          │
     │ timeout                  │ ship
     ▼                          ▼
┌───────────┐             ┌───────────┐
│ CANCELLED │◀────────────│  SHIPPED  │
└───────────┘   refund    └───────────┘
                               │
                               │ deliver
                               ▼
                          ┌───────────┐
                          │ DELIVERED │
                          └───────────┘
```

### Transitions
| From | To | Trigger | Conditions |
|------|----|---------|------------|
| PENDING | CONFIRMED | payment_received | Valid payment |
| PENDING | CANCELLED | timeout | 24h elapsed |
| CONFIRMED | SHIPPED | ship_order | Inventory available |
| SHIPPED | DELIVERED | delivery_confirmed | Proof of delivery |
| SHIPPED | CANCELLED | refund_requested | Within 30 days |
```

---

## Diagrams and Visuals

### When to Use Diagrams

- System architecture
- Data flow
- User journeys
- State machines
- Sequence diagrams

### Tools Recommended

1. **Mermaid** - Markdown-native diagrams
2. **PlantUML** - UML diagrams as code
3. **Excalidraw** - Hand-drawn style diagrams
4. **Figma** - UI/UX mockups

### Example: Mermaid Sequence Diagram

```mermaid
sequenceDiagram
    participant U as User
    participant A as API Gateway
    participant S as Auth Service
    participant D as Database
    
    U->>A: POST /login
    A->>S: Validate credentials
    S->>D: Query user
    D-->>S: User data
    S-->>A: JWT token
    A-->>U: 200 OK + token
```

---

## Common Pitfalls

### 1. Gold Plating
Adding features not requested or needed.

**Fix**: Stick to stated requirements. Tag nice-to-haves as "Future Considerations."

### 2. Ambiguous Scope
Unclear boundaries of what's included.

**Fix**: Explicitly state what's IN scope and OUT of scope.

### 3. Missing Error Cases
Only documenting happy paths.

**Fix**: For every operation, document: What can go wrong? How is it handled?

### 4. Assumed Knowledge
Expecting readers to know context you have.

**Fix**: Define all terms. Link to related specs. Include background.

### 5. Static Thinking
Not considering system evolution.

**Fix**: Address versioning, migration paths, backward compatibility.

### 6. Security Afterthought
Adding security considerations late.

**Fix**: Include security section from day one. Consider OWASP top 10.

---

## Advanced Techniques

### Decision Records

Document significant decisions:

```markdown
## Decision: Database Selection

### Context
Need a database for user data with high read throughput.

### Options Considered
1. **PostgreSQL** - Mature, ACID compliant, good tooling
2. **MongoDB** - Flexible schema, horizontal scaling
3. **DynamoDB** - Managed, auto-scaling, AWS native

### Decision
PostgreSQL

### Rationale
- Team expertise
- Complex queries needed
- ACID requirements for financial data
- Cost-effective at our scale

### Consequences
- Must manage database ourselves
- Need to plan for read replicas at scale
```

### Risk Assessment

```markdown
## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Third-party API downtime | Medium | High | Implement circuit breaker, cache responses |
| Data migration failure | Low | Critical | Run migration in stages, maintain rollback |
| Performance degradation | Medium | Medium | Load test early, establish baselines |
```

### Dependency Mapping

```markdown
## Dependencies

### Internal
| Service | Type | Notes |
|---------|------|-------|
| Auth Service | Hard | Required for user authentication |
| Notification Service | Soft | Can queue if unavailable |

### External
| Service | Type | SLA | Fallback |
|---------|------|-----|----------|
| Stripe API | Hard | 99.99% | Manual processing |
| SendGrid | Soft | 99.95% | Queue for retry |
```

---

## Checklist

Before finalizing any spec, verify:

- [ ] All requirements use precise language (MUST/SHOULD/MAY)
- [ ] Acceptance criteria are testable
- [ ] Edge cases and error scenarios documented
- [ ] Security considerations addressed
- [ ] Performance requirements quantified
- [ ] Dependencies identified
- [ ] Rollback/recovery plan included
- [ ] Glossary includes all domain terms
- [ ] Diagrams are clear and labeled
- [ ] Version number assigned
