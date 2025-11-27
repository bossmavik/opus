# Specification Conventions

Standards and conventions for organizing and naming specifications in enterprise projects.

---

## File Naming

### Format

```
[type]-[feature-name]-[version].md
```

### Types

| Prefix | Full Name | Description |
|--------|-----------|-------------|
| `FEAT` | Feature | New functionality |
| `API` | API | Interface specifications |
| `SYS` | System Design | Architecture and infrastructure |
| `BUG` | Bug Fix | Bug analysis and resolution |
| `REF` | Refactoring | Code improvements |
| `INT` | Integration | Third-party integrations |
| `SEC` | Security | Security-related specifications |
| `PERF` | Performance | Performance improvements |
| `MIGR` | Migration | Data or system migrations |

### Examples

```
FEAT-user-authentication-v1.0.md
API-payment-gateway-v2.1.md
SYS-microservices-architecture-v1.0.md
BUG-memory-leak-websocket-v1.0.md
REF-database-query-optimization-v1.0.md
INT-stripe-payment-v1.0.md
```

---

## Directory Structure

### Recommended Organization

```
specs/
├── active/                    # Currently being implemented
│   ├── FEAT-user-auth-v1.0.md
│   └── API-search-v2.0.md
├── approved/                  # Approved, awaiting implementation
│   └── FEAT-notifications-v1.0.md
├── draft/                     # Work in progress
│   └── SYS-cache-layer-v0.1.md
├── archived/                  # Completed or deprecated
│   └── 2024/
│       └── Q1/
│           └── FEAT-onboarding-v1.0.md
└── templates/                 # Spec templates (from this kit)
```

### Status Transitions

```
draft/ ──▶ approved/ ──▶ active/ ──▶ archived/
              │
              ▼
          rejected/
```

---

## Version Numbering

### Semantic Versioning for Specs

```
v[MAJOR].[MINOR].[PATCH]
```

| Component | When to Increment |
|-----------|-------------------|
| MAJOR | Breaking scope changes, fundamental requirement changes |
| MINOR | New requirements added, non-breaking scope expansion |
| PATCH | Clarifications, typo fixes, formatting improvements |

### Examples

| Change | Version |
|--------|---------|
| Initial draft | v0.1.0 |
| First approved version | v1.0.0 |
| Added optional feature | v1.1.0 |
| Fixed typo in API path | v1.1.1 |
| Changed core requirement | v2.0.0 |

### Version History Section

Include in every spec:

```markdown
## Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0.0 | 2024-01-15 | @johndoe | Initial approved version |
| 1.1.0 | 2024-01-20 | @janedoe | Added export functionality |
| 1.1.1 | 2024-01-22 | @johndoe | Clarified date format |
```

---

## Metadata Standards

### Required Frontmatter

Every spec MUST include:

```yaml
---
spec_id: FEAT-001
title: User Authentication System
version: 1.0.0
status: approved
author: john.doe@company.com
reviewers:
  - jane.doe@company.com
  - bob.smith@company.com
created: 2024-01-15
updated: 2024-01-20
tags:
  - authentication
  - security
  - user-management
---
```

### Status Values

| Status | Description |
|--------|-------------|
| `draft` | Work in progress, not ready for review |
| `review` | Ready for stakeholder review |
| `approved` | Approved, ready for implementation |
| `active` | Currently being implemented |
| `completed` | Implementation finished and verified |
| `archived` | No longer active, kept for reference |
| `deprecated` | Superseded by another spec |
| `rejected` | Not approved for implementation |

---

## Cross-Referencing

### Linking to Other Specs

Use relative links with spec IDs:

```markdown
This feature depends on [User Authentication](./FEAT-user-auth-v1.0.md) 
as specified in FEAT-001.

See also:
- [API Gateway Spec](../api/API-gateway-v2.0.md) (API-042)
- [Security Requirements](../security/SEC-data-encryption-v1.0.md) (SEC-007)
```

### Linking to External Resources

```markdown
## References

1. [OAuth 2.0 Specification](https://oauth.net/2/) - External standard
2. [Internal Auth Service Wiki](https://wiki.company.com/auth) - Internal docs
3. [Figma Mockups](https://figma.com/file/xxx) - Design assets
4. [JIRA Epic](https://company.atlassian.net/browse/PROJ-123) - Tracking
```

---

## Requirement Identifiers

### Format

```
[SPEC-ID]-[TYPE]-[NUMBER]
```

### Types

| Code | Type |
|------|------|
| `FR` | Functional Requirement |
| `NFR` | Non-Functional Requirement |
| `UC` | Use Case |
| `AC` | Acceptance Criteria |
| `TC` | Test Case |

### Examples

```markdown
## Requirements

### Functional Requirements

| ID | Requirement | Priority |
|----|-------------|----------|
| FEAT001-FR-001 | Users MUST authenticate via email/password | P0 |
| FEAT001-FR-002 | Users MUST be able to reset password | P0 |
| FEAT001-FR-003 | Users SHOULD be able to use SSO | P1 |
| FEAT001-FR-004 | Users MAY enable 2FA | P2 |

### Non-Functional Requirements

| ID | Requirement | Metric |
|----|-------------|--------|
| FEAT001-NFR-001 | Authentication MUST complete in <500ms | p95 latency |
| FEAT001-NFR-002 | System MUST support 10,000 concurrent users | Load test |
| FEAT001-NFR-003 | Password hashing MUST use bcrypt | Security audit |
```

---

## Priority Classifications

### MoSCoW Method

| Priority | Label | Description |
|----------|-------|-------------|
| P0 | Must Have | Critical, non-negotiable |
| P1 | Should Have | Important, high value |
| P2 | Could Have | Desirable, if time permits |
| P3 | Won't Have | Out of scope for this version |

### Usage

```markdown
| Requirement | Priority | Rationale |
|-------------|----------|-----------|
| User login | P0 | Core functionality |
| Password reset | P0 | Security requirement |
| Remember me | P1 | UX improvement |
| Social login | P2 | Nice to have |
| Biometric auth | P3 | Future consideration |
```

---

## Review Process

### Required Approvals

| Spec Type | Required Reviewers |
|-----------|-------------------|
| Feature | Product Owner, Tech Lead, QA Lead |
| API | API Owner, Security, Consumer Teams |
| System Design | Architecture Board, DevOps |
| Security | Security Team, Compliance |

### Review States

```
┌──────────┐    submit    ┌───────────┐
│  Draft   │─────────────▶│  Review   │
└──────────┘              └───────────┘
                               │
              ┌────────────────┼────────────────┐
              ▼                ▼                ▼
        ┌──────────┐    ┌───────────┐    ┌───────────┐
        │ Approved │    │  Changes  │    │ Rejected  │
        └──────────┘    │ Requested │    └───────────┘
                        └───────────┘
                               │
                               ▼
                        ┌──────────┐
                        │  Draft   │ (revised)
                        └──────────┘
```

---

## Tags and Categories

### Standard Tags

```yaml
tags:
  # Domain tags
  - authentication
  - payments
  - notifications
  - search
  - reporting
  
  # Technical tags
  - api
  - database
  - frontend
  - backend
  - infrastructure
  
  # Cross-cutting tags
  - security
  - performance
  - scalability
  - compliance
  - accessibility
```

### Tag Usage Guidelines

1. Use lowercase, hyphenated tags
2. Limit to 5-7 tags per spec
3. Include at least one domain tag and one technical tag
4. Add cross-cutting tags when applicable

---

## Archival Policy

### When to Archive

- Implementation complete and verified
- Spec superseded by newer version
- Feature deprecated or removed
- Project cancelled

### Archive Metadata

Add to archived specs:

```yaml
archived: 2024-06-15
archive_reason: Implementation complete
successor_spec: null  # or link to superseding spec
implementation_refs:
  - https://github.com/company/repo/pull/1234
  - https://company.atlassian.net/browse/PROJ-567
```

### Retention

- Keep archived specs for minimum 2 years
- Move to cold storage after 5 years
- Never delete specs referenced by other active specs
