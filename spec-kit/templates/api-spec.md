# API Specification Template

---
spec_id: API-XXX
title: [API Name]
version: 0.1.0
status: draft
author: [your.email@company.com]
reviewers:
  - [reviewer1@company.com]
  - [reviewer2@company.com]
created: [YYYY-MM-DD]
updated: [YYYY-MM-DD]
tags:
  - api
  - [additional tags]
---

## Table of Contents

1. [Overview](#overview)
2. [Base Configuration](#base-configuration)
3. [Authentication](#authentication)
4. [Rate Limiting](#rate-limiting)
5. [Common Headers](#common-headers)
6. [Error Handling](#error-handling)
7. [Endpoints](#endpoints)
8. [Data Models](#data-models)
9. [Webhooks](#webhooks)
10. [SDK Support](#sdk-support)
11. [Migration Guide](#migration-guide)
12. [Appendix](#appendix)

---

## Overview

### Purpose

[Brief description of what this API does and its business value]

### Audience

| Consumer | Use Case |
|----------|----------|
| [Consumer 1] | [How they use this API] |
| [Consumer 2] | [How they use this API] |

### API Style

- [ ] REST
- [ ] GraphQL
- [ ] gRPC
- [ ] WebSocket

---

## Base Configuration

### Base URL

| Environment | URL |
|-------------|-----|
| Production | `https://api.company.com/v1` |
| Staging | `https://api.staging.company.com/v1` |
| Development | `https://api.dev.company.com/v1` |

### Versioning Strategy

[How the API handles versioning]

- **Current Version**: v1
- **Versioning Method**: URL path (`/v1/`, `/v2/`)
- **Deprecation Policy**: 12 months notice before sunsetting

### Content Types

| Type | Media Type |
|------|------------|
| Request | `application/json` |
| Response | `application/json` |

---

## Authentication

### Method

[OAuth 2.0 / API Key / JWT / etc.]

### Obtaining Credentials

[How to get API credentials]

### Request Authentication

```bash
# Example: Bearer Token
curl -H "Authorization: Bearer <access_token>" \
     https://api.company.com/v1/resource
```

### Token Lifecycle

| Token Type | Expiration | Refresh Method |
|------------|------------|----------------|
| Access Token | 1 hour | Refresh token |
| Refresh Token | 30 days | Re-authenticate |

### Scopes

| Scope | Description | Endpoints |
|-------|-------------|-----------|
| `read:users` | Read user data | GET /users/* |
| `write:users` | Modify user data | POST/PUT/DELETE /users/* |
| `admin` | Full administrative access | All endpoints |

---

## Rate Limiting

### Limits

| Plan | Requests/Minute | Requests/Day |
|------|-----------------|--------------|
| Free | 60 | 1,000 |
| Pro | 600 | 50,000 |
| Enterprise | 6,000 | Unlimited |

### Rate Limit Headers

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1609459200
```

### Handling Rate Limits

When rate limited, the API returns:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Please retry after 60 seconds.",
    "retry_after": 60
  }
}
```

**Recommended**: Implement exponential backoff with jitter.

---

## Common Headers

### Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | Yes | Bearer token |
| `Content-Type` | Yes | `application/json` |
| `Accept` | No | `application/json` |
| `X-Request-ID` | No | Idempotency key for POST/PUT |
| `X-Client-Version` | No | Client SDK version |

### Response Headers

| Header | Description |
|--------|-------------|
| `X-Request-ID` | Unique request identifier for tracing |
| `X-Response-Time` | Server processing time in ms |
| `X-RateLimit-*` | Rate limiting information |

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "ERROR_CODE",
    "message": "Human readable message",
    "details": [
      {
        "field": "email",
        "issue": "Invalid email format"
      }
    ],
    "request_id": "req_abc123",
    "documentation_url": "https://docs.company.com/errors/ERROR_CODE"
  }
}
```

### HTTP Status Codes

| Code | Meaning | When Used |
|------|---------|-----------|
| 200 | OK | Successful GET, PUT, PATCH |
| 201 | Created | Successful POST creating resource |
| 204 | No Content | Successful DELETE |
| 400 | Bad Request | Invalid request body/parameters |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | Valid auth but insufficient permissions |
| 404 | Not Found | Resource doesn't exist |
| 409 | Conflict | Resource already exists (duplicate) |
| 422 | Unprocessable Entity | Validation error |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server-side error |
| 503 | Service Unavailable | Temporary unavailability |

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `INVALID_REQUEST` | 400 | Request body malformed |
| `VALIDATION_ERROR` | 422 | Field validation failed |
| `AUTHENTICATION_REQUIRED` | 401 | No auth token provided |
| `INVALID_TOKEN` | 401 | Token expired or invalid |
| `PERMISSION_DENIED` | 403 | Insufficient permissions |
| `RESOURCE_NOT_FOUND` | 404 | Requested resource doesn't exist |
| `DUPLICATE_RESOURCE` | 409 | Resource already exists |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Unexpected server error |

---

## Endpoints

### [Resource Name]

#### List [Resources]

Retrieves a paginated list of [resources].

```
GET /[resources]
```

**Query Parameters**

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `page` | integer | No | 1 | Page number |
| `limit` | integer | No | 20 | Items per page (max 100) |
| `sort` | string | No | `created_at` | Sort field |
| `order` | string | No | `desc` | Sort order (asc/desc) |
| `filter[field]` | string | No | - | Filter by field |

**Example Request**

```bash
curl -X GET "https://api.company.com/v1/resources?page=1&limit=10" \
     -H "Authorization: Bearer <token>"
```

**Example Response** `200 OK`

```json
{
  "data": [
    {
      "id": "res_123",
      "name": "Resource Name",
      "created_at": "2024-01-15T10:30:00Z"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total_pages": 5,
    "total_items": 47
  }
}
```

---

#### Get [Resource]

Retrieves a single [resource] by ID.

```
GET /[resources]/:id
```

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | string | Resource identifier |

**Example Request**

```bash
curl -X GET "https://api.company.com/v1/resources/res_123" \
     -H "Authorization: Bearer <token>"
```

**Example Response** `200 OK`

```json
{
  "id": "res_123",
  "name": "Resource Name",
  "description": "Resource description",
  "status": "active",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

**Error Responses**

| Status | Code | Condition |
|--------|------|-----------|
| 404 | `RESOURCE_NOT_FOUND` | Resource doesn't exist |

---

#### Create [Resource]

Creates a new [resource].

```
POST /[resources]
```

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | Yes | Resource name (max 100 chars) |
| `description` | string | No | Resource description |
| `config` | object | No | Configuration options |

**Example Request**

```bash
curl -X POST "https://api.company.com/v1/resources" \
     -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -H "X-Request-ID: unique-request-id" \
     -d '{
       "name": "New Resource",
       "description": "A new resource"
     }'
```

**Example Response** `201 Created`

```json
{
  "id": "res_456",
  "name": "New Resource",
  "description": "A new resource",
  "status": "active",
  "created_at": "2024-01-15T12:00:00Z",
  "updated_at": "2024-01-15T12:00:00Z"
}
```

**Error Responses**

| Status | Code | Condition |
|--------|------|-----------|
| 400 | `INVALID_REQUEST` | Missing required fields |
| 422 | `VALIDATION_ERROR` | Field validation failed |
| 409 | `DUPLICATE_RESOURCE` | Name already exists |

---

#### Update [Resource]

Updates an existing [resource].

```
PUT /[resources]/:id
```

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | string | Resource identifier |

**Request Body**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | No | Updated name |
| `description` | string | No | Updated description |
| `status` | string | No | Updated status |

**Example Request**

```bash
curl -X PUT "https://api.company.com/v1/resources/res_123" \
     -H "Authorization: Bearer <token>" \
     -H "Content-Type: application/json" \
     -d '{
       "name": "Updated Name"
     }'
```

**Example Response** `200 OK`

```json
{
  "id": "res_123",
  "name": "Updated Name",
  "description": "Resource description",
  "status": "active",
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T14:00:00Z"
}
```

---

#### Delete [Resource]

Deletes a [resource].

```
DELETE /[resources]/:id
```

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `id` | string | Resource identifier |

**Example Request**

```bash
curl -X DELETE "https://api.company.com/v1/resources/res_123" \
     -H "Authorization: Bearer <token>"
```

**Example Response** `204 No Content`

(Empty response body)

---

## Data Models

### [Resource] Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | string | Unique identifier (prefix: `res_`) |
| `name` | string | Display name |
| `description` | string | Optional description |
| `status` | enum | One of: `active`, `inactive`, `archived` |
| `config` | object | Configuration settings |
| `metadata` | object | Custom key-value pairs |
| `created_at` | datetime | ISO 8601 timestamp |
| `updated_at` | datetime | ISO 8601 timestamp |

**Example**

```json
{
  "id": "res_123abc",
  "name": "Example Resource",
  "description": "An example resource",
  "status": "active",
  "config": {
    "setting1": true,
    "setting2": "value"
  },
  "metadata": {
    "custom_field": "custom_value"
  },
  "created_at": "2024-01-15T10:30:00Z",
  "updated_at": "2024-01-15T10:30:00Z"
}
```

---

## Webhooks

### Overview

[Description of webhook functionality]

### Available Events

| Event | Trigger | Payload |
|-------|---------|---------|
| `resource.created` | New resource created | Resource object |
| `resource.updated` | Resource modified | Resource object with changes |
| `resource.deleted` | Resource deleted | Resource ID |

### Webhook Payload

```json
{
  "id": "evt_123",
  "type": "resource.created",
  "created_at": "2024-01-15T10:30:00Z",
  "data": {
    "object": { ... }
  }
}
```

### Signature Verification

```
X-Webhook-Signature: sha256=<signature>
```

Verify by computing HMAC-SHA256 of the raw request body using your webhook secret.

### Retry Policy

| Attempt | Delay |
|---------|-------|
| 1 | Immediate |
| 2 | 1 minute |
| 3 | 5 minutes |
| 4 | 30 minutes |
| 5 | 2 hours |

---

## SDK Support

### Official SDKs

| Language | Package | Repository |
|----------|---------|------------|
| JavaScript | `@company/sdk` | [GitHub](link) |
| Python | `company-sdk` | [GitHub](link) |
| Go | `company-go` | [GitHub](link) |

### Quick Start

```javascript
// JavaScript
import { Client } from '@company/sdk';

const client = new Client({ apiKey: 'your_api_key' });
const resources = await client.resources.list();
```

```python
# Python
from company import Client

client = Client(api_key="your_api_key")
resources = client.resources.list()
```

---

## Migration Guide

### From v0 to v1

| v0 | v1 | Notes |
|----|-----|-------|
| `GET /resource` | `GET /resources` | Pluralized endpoints |
| `created` field | `created_at` field | Renamed for consistency |
| Integer IDs | String IDs | Now uses prefixed IDs |

### Breaking Changes

1. [Breaking change 1]
2. [Breaking change 2]

### Deprecation Timeline

| Version | Sunset Date | Action Required |
|---------|-------------|-----------------|
| v0 | 2024-06-01 | Migrate to v1 |

---

## Appendix

### Glossary

| Term | Definition |
|------|------------|
| [Term 1] | [Definition] |
| [Term 2] | [Definition] |

### Changelog

| Version | Date | Changes |
|---------|------|---------|
| 1.0.0 | 2024-01-15 | Initial release |

### References

1. [API Design Guidelines](link)
2. [Authentication Documentation](link)

### Version History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 0.1.0 | [Date] | [Author] | Initial draft |
