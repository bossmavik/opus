# Bug Fix Specification Template

---
spec_id: BUG-XXX
title: [Bug Title]
version: 0.1.0
status: draft
author: [your.email@company.com]
reviewers:
  - [reviewer@company.com]
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
tags:
  - bug-fix
  - [affected-component]
severity: [critical/high/medium/low]
priority: [P0/P1/P2/P3]
---

## Table of Contents

1. [Summary](#summary)
2. [Bug Details](#bug-details)
3. [Root Cause Analysis](#root-cause-analysis)
4. [Proposed Fix](#proposed-fix)
5. [Testing Plan](#testing-plan)
6. [Rollout Plan](#rollout-plan)
7. [Post-Mortem](#post-mortem)

---

## Summary

### One-Liner

[Single sentence describing the bug]

### Impact

| Metric | Value |
|--------|-------|
| Users Affected | [Number or percentage] |
| Revenue Impact | [If applicable] |
| Duration | [How long has this existed?] |

### Severity Classification

| Level | Criteria |
|-------|----------|
| **Critical** | System down, data loss, security breach |
| **High** | Major feature broken, significant user impact |
| **Medium** | Feature degraded, workaround exists |
| **Low** | Minor issue, cosmetic |

**This bug is classified as**: [Severity]

---

## Bug Details

### Description

[Detailed description of the bug]

### Steps to Reproduce

1. [Step 1]
2. [Step 2]
3. [Step 3]
4. [Step 4]

### Expected Behavior

[What should happen]

### Actual Behavior

[What actually happens]

### Environment

| Factor | Value |
|--------|-------|
| Environment | Production / Staging / Dev |
| Browser/Client | [If applicable] |
| OS | [If applicable] |
| Version | [App version] |
| User Role | [If applicable] |

### Evidence

#### Error Logs

```
[Relevant error logs]
```

#### Screenshots

[Attach or link to screenshots]

#### Stack Trace

```
[Stack trace if available]
```

### Related Issues

| Issue | Relationship |
|-------|--------------|
| [JIRA-123](link) | Duplicate |
| [JIRA-456](link) | Related |

---

## Root Cause Analysis

### Investigation Timeline

| Time | Action | Finding |
|------|--------|---------|
| [Time] | [What was checked] | [What was found] |
| [Time] | [What was checked] | [What was found] |

### Root Cause

[Detailed explanation of what caused the bug]

### Contributing Factors

1. [Factor 1]
2. [Factor 2]
3. [Factor 3]

### Affected Code

```
File: [path/to/file]
Lines: [line numbers]
```

```[language]
// Problematic code
[code snippet]
```

### Why It Wasn't Caught

| Stage | Why Missed |
|-------|------------|
| Code Review | [Reason] |
| Unit Tests | [Reason] |
| Integration Tests | [Reason] |
| QA | [Reason] |

---

## Proposed Fix

### Solution Overview

[High-level description of the fix]

### Code Changes

#### File: [path/to/file]

**Before:**
```[language]
[original code]
```

**After:**
```[language]
[fixed code]
```

### Alternative Solutions Considered

| Solution | Pros | Cons | Why Not Chosen |
|----------|------|------|----------------|
| [Solution 1] | [Pros] | [Cons] | [Reason] |
| [Solution 2] | [Pros] | [Cons] | [Reason] |

### Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Regression in [area] | Low | Medium | Additional test coverage |
| [Risk 2] | [Prob] | [Impact] | [Mitigation] |

### Dependencies

| Dependency | Status |
|------------|--------|
| [Dependency 1] | [Ready/Blocked] |
| [Dependency 2] | [Ready/Blocked] |

---

## Testing Plan

### Unit Tests

| Test Case | Description | Status |
|-----------|-------------|--------|
| [Test 1] | [Description] | [ ] New |
| [Test 2] | [Description] | [ ] New |

### Integration Tests

| Scenario | Description | Status |
|----------|-------------|--------|
| [Scenario 1] | [Description] | [ ] New |
| [Scenario 2] | [Description] | [ ] Existing |

### Manual Testing

| Test Case | Steps | Expected Result |
|-----------|-------|-----------------|
| Reproduce original bug | [Steps] | Bug no longer occurs |
| [Related scenario 1] | [Steps] | [Expected] |
| [Related scenario 2] | [Steps] | [Expected] |

### Regression Tests

| Area | Test Suite | Status |
|------|------------|--------|
| [Affected area 1] | [Suite name] | [ ] Pass |
| [Affected area 2] | [Suite name] | [ ] Pass |

### Performance Impact

| Metric | Before | After | Acceptable |
|--------|--------|-------|------------|
| [Metric 1] | [Value] | [Value] | Yes/No |
| [Metric 2] | [Value] | [Value] | Yes/No |

---

## Rollout Plan

### Pre-Deployment Checklist

- [ ] Code review approved
- [ ] All tests passing
- [ ] Documentation updated
- [ ] Monitoring alerts configured
- [ ] Rollback procedure documented

### Deployment Steps

1. [Step 1]
2. [Step 2]
3. [Step 3]

### Rollback Plan

**Trigger**: [Conditions that would trigger rollback]

**Steps**:
1. [Rollback step 1]
2. [Rollback step 2]
3. [Rollback step 3]

**Time to Rollback**: [Estimated time]

### Monitoring

| Metric | Normal Range | Alert Threshold |
|--------|--------------|-----------------|
| Error rate | < 0.1% | > 0.5% |
| [Metric 2] | [Range] | [Threshold] |

### Communication Plan

| Audience | Channel | Timing | Message |
|----------|---------|--------|---------|
| Engineering | Slack #eng | Deploy time | Fix deployed |
| Support | Email | Deploy time | Issue resolved |
| Customers | Status page | If needed | [Template] |

---

## Post-Mortem

### Timeline of Events

| Time | Event |
|------|-------|
| [Time] | Bug introduced |
| [Time] | First report received |
| [Time] | Investigation started |
| [Time] | Root cause identified |
| [Time] | Fix deployed |
| [Time] | Verified fixed |

### Impact Summary

| Metric | Value |
|--------|-------|
| Total Duration | [Time] |
| Users Affected | [Number] |
| Tickets Created | [Number] |
| Revenue Impact | [Amount] |

### What Went Well

1. [Positive 1]
2. [Positive 2]

### What Went Poorly

1. [Negative 1]
2. [Negative 2]

### Action Items

| Item | Owner | Due Date | Status |
|------|-------|----------|--------|
| Add test coverage for [scenario] | [Name] | [Date] | [ ] |
| Update documentation | [Name] | [Date] | [ ] |
| Add monitoring for [metric] | [Name] | [Date] | [ ] |

### Prevention Measures

| Measure | Type | Implementation |
|---------|------|----------------|
| [Measure 1] | Process | [How] |
| [Measure 2] | Technical | [How] |
| [Measure 3] | Training | [How] |

---

## Appendix

### Glossary

| Term | Definition |
|------|------------|
| [Term 1] | [Definition] |

### References

1. [Reference 1](link)
2. [Reference 2](link)

### Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | [Date] | [Author] | Initial draft |
