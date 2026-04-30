<p align="center">
  <img src="https://skopx.com/logo-light.png" alt="Skopx" width="200" />
</p>

<h1 align="center">AI Integration Guide</h1>

<p align="center">
  <strong>How to connect AI to your business tools</strong>
</p>

<p align="center">
  <a href="https://skopx.com"><img src="https://img.shields.io/badge/Skopx-AI%20Analytics-6366f1" alt="Skopx" /></a>
  <a href="https://skopx.com/integrations"><img src="https://img.shields.io/badge/Integrations-47%2B-10b981" alt="Integrations 47+" /></a>
  <a href="#tool-by-tool-integration-guide"><img src="https://img.shields.io/badge/Tools%20Covered-20%2B-f59e0b" alt="Tools Covered" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT License" /></a>
</p>

<p align="center"><em>From Skopx to the world.</em></p>

---

## Table of Contents

- [Why Integration Matters](#why-integration-matters)
- [Integration Patterns](#integration-patterns)
- [Tool-by-Tool Integration Guide](#tool-by-tool-integration-guide)
- [Authentication Methods](#authentication-methods)
- [Code Examples](#code-examples)
- [Common Pitfalls](#common-pitfalls)
- [How Skopx Solves This](#how-skopx-solves-this)
- [About Skopx](#about-skopx)
- [License](#license)

---

## Why Integration Matters

### The 12-Tab Problem

The average knowledge worker switches between **12 different applications** every day. Each switch costs 23 minutes of refocus time (University of California, Irvine). Over a week, that is nearly an entire workday lost to context switching alone.

### Data Silos Kill Insight

When your sales data lives in HubSpot, your support tickets in Zendesk, your project tasks in Jira, and your communications in Slack, no single person or system has the full picture. Questions like "Which features drive the most support tickets from enterprise customers?" require manually exporting, joining, and analyzing data from three or more systems.

### The Real Cost of Context Switching

| Impact Area | Cost |
|---|---|
| Time lost per switch | ~23 minutes to regain deep focus |
| Error rate increase | 50% more errors during multitasking |
| Decision latency | 2-5x slower when data is fragmented |
| Missed correlations | Teams miss cross-system patterns entirely |
| Employee burnout | Top driver of "tool fatigue" in surveys |

### What Integration Enables

When your tools are connected to a central AI layer, you unlock:

- **Cross-system queries**: "Show me Jira tickets from customers with declining NPS scores"
- **Automated workflows**: Slack alert when a high-value deal in Salesforce goes silent
- **Unified dashboards**: Revenue, support health, and engineering velocity in one view
- **Proactive insights**: AI detects patterns no human would spot across 12 tools

---

## Integration Patterns

Every tool integration follows one of these fundamental patterns. Understanding them helps you pick the right approach for each use case.

| Pattern | How It Works | Latency | Best For | Complexity |
|---|---|---|---|---|
| **REST API** | Client sends HTTP requests, server responds with JSON | On-demand (100-500ms) | Reading/writing data, CRUD operations | Low |
| **Webhooks** | Server pushes events to your endpoint when something happens | Real-time (seconds) | Notifications, triggers, sync | Medium |
| **OAuth 2.0** | Delegated authorization; user grants scoped access to their data | Setup-time only | Third-party integrations, user-facing apps | Medium-High |
| **Database Direct** | Connect directly to PostgreSQL, MongoDB, or data warehouse | On-demand (10-100ms) | Analytics, reporting, bulk queries | Medium |
| **File Import** | Upload CSV, Excel, or JSON files for batch processing | Batch (seconds-minutes) | One-time imports, legacy systems, offline data | Low |

### When to Use Each Pattern

- **REST API**: Default choice. Works for 80% of integrations. Predictable, well-documented.
- **Webhooks**: When you need real-time reactions. "Tell me the moment a deal closes."
- **OAuth 2.0**: When connecting on behalf of users. Required for Slack, Google, GitHub.
- **Database Direct**: When you need full query power over your own data. Best for analytics.
- **File Import**: When the source system has no API, or for one-time migrations.

---

## Tool-by-Tool Integration Guide

### Communication & Collaboration

#### Slack

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (Bot Token + User Token) |
| **Key Endpoints** | `conversations.list`, `conversations.history`, `chat.postMessage`, `users.list`, `reactions.get` |
| **Available Data** | Messages, channels, threads, reactions, user profiles, files, channel membership |
| **Rate Limits** | Tier 1: 1 req/min, Tier 2: 20 req/min, Tier 3: 50 req/min, Tier 4: 100 req/min |
| **Common Use Cases** | Sentiment analysis on team channels, automated standup summaries, alert routing, knowledge base from threads |
| **Gotchas** | Bot must be invited to channels; message history requires `channels:history` scope; Enterprise Grid has separate org-level APIs |

#### Gmail

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (Google Cloud Console, Gmail API scopes) |
| **Key Endpoints** | `messages.list`, `messages.get`, `messages.send`, `threads.list`, `labels.list` |
| **Available Data** | Emails (headers, body, attachments), threads, labels, drafts, send history |
| **Rate Limits** | 250 quota units/second per user, daily sending limits vary by plan |
| **Common Use Cases** | Customer communication analysis, response time tracking, email volume trends, auto-categorization |
| **Gotchas** | Restricted scopes require Google verification; `gmail.readonly` is easier to approve than `gmail.modify`; base64url encoding for message bodies |

### Project Management

#### Jira

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (Atlassian Connect) or API Token (Basic Auth) |
| **Key Endpoints** | `/rest/api/3/search` (JQL), `/rest/api/3/issue`, `/rest/api/3/project`, `/rest/agile/1.0/board` |
| **Available Data** | Issues, sprints, boards, epics, worklogs, comments, custom fields, changelogs |
| **Rate Limits** | Varies by deployment; Cloud: concurrent request limits per tenant |
| **Common Use Cases** | Sprint velocity tracking, bug trend analysis, cycle time measurement, workload distribution, blocking issue alerts |
| **Gotchas** | JQL is powerful but has quirks; custom fields use `customfield_XXXXX` IDs; pagination via `startAt` + `maxResults` |

#### Linear

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or Personal API Key |
| **Key Endpoints** | GraphQL API at `https://api.linear.app/graphql` |
| **Available Data** | Issues, projects, cycles, teams, labels, comments, workflows, roadmaps |
| **Rate Limits** | 1,500 requests/hour for OAuth apps, 400 for personal tokens |
| **Common Use Cases** | Engineering velocity dashboards, cycle analytics, priority distribution, cross-team dependency tracking |
| **Gotchas** | GraphQL-only API (no REST); use query complexity limits; webhook payloads are slim, fetch full objects separately |

#### Asana

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or Personal Access Token |
| **Key Endpoints** | `/tasks`, `/projects`, `/portfolios`, `/goals`, `/workspaces`, `/sections` |
| **Available Data** | Tasks, subtasks, projects, portfolios, goals, custom fields, stories (activity log) |
| **Rate Limits** | 1,500 requests/minute per app |
| **Common Use Cases** | Cross-project status reporting, goal progress tracking, workload analysis, timeline compliance |
| **Gotchas** | Pagination uses `offset` token (not numeric); opt-in fields via `opt_fields` parameter; rich text uses HTML format |

#### Monday.com

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or API Token |
| **Key Endpoints** | GraphQL API at `https://api.monday.com/v2` |
| **Available Data** | Boards, items, columns, groups, updates, subitems, activity logs |
| **Rate Limits** | 5,000,000 complexity points/minute (each query has a complexity cost) |
| **Common Use Cases** | Workflow automation, cross-board reporting, status tracking, time-to-completion analysis |
| **Gotchas** | Complexity-based rate limiting (not request count); column values are JSON strings; board schemas can vary wildly |

#### ClickUp

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or Personal API Token |
| **Key Endpoints** | `/team`, `/space`, `/folder`, `/list`, `/task`, `/time_entries` |
| **Available Data** | Tasks, lists, folders, spaces, time entries, goals, custom fields, comments |
| **Rate Limits** | 100 requests/minute per token |
| **Common Use Cases** | Time tracking analysis, task completion trends, team capacity planning, goal alignment |
| **Gotchas** | Hierarchy is deep (Workspace > Space > Folder > List > Task); custom fields vary by list; date fields in millisecond timestamps |

#### Trello

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 1.0a or API Key + Token |
| **Key Endpoints** | `/boards`, `/lists`, `/cards`, `/members`, `/actions`, `/checklists` |
| **Available Data** | Boards, lists, cards, checklists, labels, members, activity history, attachments |
| **Rate Limits** | 300 requests/10 seconds per API key, 100 requests/10 seconds per token |
| **Common Use Cases** | Kanban flow analysis, card aging reports, label distribution, team activity heatmaps |
| **Gotchas** | Uses OAuth 1.0a (older standard); nested resources require multiple calls; webhooks need a callback URL reachable from the internet |

### Developer Tools

#### GitHub

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (GitHub App) or Personal Access Token |
| **Key Endpoints** | `/repos`, `/pulls`, `/issues`, `/commits`, `/actions/runs`, `/orgs` |
| **Available Data** | Repos, PRs, issues, commits, actions, code search, reviews, deployments, releases |
| **Rate Limits** | 5,000 requests/hour (authenticated), 60/hour (unauthenticated) |
| **Common Use Cases** | PR review velocity, deployment frequency, issue triage, code churn analysis, DORA metrics |
| **Gotchas** | GraphQL API (v4) is more efficient for nested data; REST (v3) is simpler; abuse detection on search endpoints; webhook secret validation is critical |

#### Figma

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or Personal Access Token |
| **Key Endpoints** | `/files`, `/file/comments`, `/file/versions`, `/team/projects`, `/file/images` |
| **Available Data** | Files, components, styles, comments, version history, exported images, team projects |
| **Rate Limits** | Varies; image export has separate limits |
| **Common Use Cases** | Design system auditing, component usage tracking, design-to-dev handoff monitoring, feedback analysis |
| **Gotchas** | File responses can be very large (full node tree); use `depth` parameter to limit; image exports are async |

### CRM & Sales

#### HubSpot

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (recommended) or API Key (deprecated) |
| **Key Endpoints** | `/crm/v3/objects/contacts`, `/crm/v3/objects/deals`, `/crm/v3/objects/companies`, `/crm/v3/objects/tickets` |
| **Available Data** | Contacts, companies, deals, tickets, engagements, pipelines, custom objects, workflows |
| **Rate Limits** | 100 requests/10 seconds (OAuth), 200,000/day |
| **Common Use Cases** | Pipeline velocity analysis, lead scoring enrichment, customer journey mapping, churn prediction |
| **Gotchas** | Property names are internal IDs; associations link objects together; search API has a 10,000 result limit; batch endpoints are more efficient |

#### Salesforce

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (JWT Bearer or Web Server flow) |
| **Key Endpoints** | `/services/data/vXX.0/sobjects/`, `/services/data/vXX.0/query/` (SOQL), Bulk API 2.0 |
| **Available Data** | Any standard/custom object: Accounts, Opportunities, Leads, Cases, Reports, Dashboards |
| **Rate Limits** | Based on edition; Enterprise: 100,000 API calls/24 hours per org |
| **Common Use Cases** | Revenue forecasting, win/loss analysis, territory performance, customer health scores |
| **Gotchas** | SOQL is SQL-like but has unique syntax; API versioning matters; field-level security can hide data; Bulk API for large extracts |

#### Stripe

| Aspect | Details |
|---|---|
| **Auth Method** | API Key (Secret Key for server-side, Publishable Key for client-side) |
| **Key Endpoints** | `/v1/charges`, `/v1/customers`, `/v1/subscriptions`, `/v1/invoices`, `/v1/balance_transactions` |
| **Available Data** | Payments, customers, subscriptions, invoices, refunds, disputes, payouts, products, prices |
| **Rate Limits** | 100 requests/second (read), 25/second (write) for most endpoints |
| **Common Use Cases** | Revenue analytics, churn analysis, MRR tracking, payment failure patterns, cohort analysis |
| **Gotchas** | Use `expand[]` to include related objects; list endpoints auto-paginate; webhook signatures must be verified; test mode vs. live mode keys |

### Knowledge & Docs

#### Notion

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (Public Integrations) or Internal Integration Token |
| **Key Endpoints** | `/pages`, `/databases`, `/blocks`, `/search`, `/users` |
| **Available Data** | Pages, databases, blocks (content), comments, users, page properties |
| **Rate Limits** | 3 requests/second per integration |
| **Common Use Cases** | Knowledge base search, documentation analytics, meeting notes aggregation, wiki content analysis |
| **Gotchas** | Block-based content model (pages are trees of blocks); database queries use a filter DSL; rich text is nested objects; integration must be shared to specific pages |

### Customer Support

#### Zendesk

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or API Token (email/token) |
| **Key Endpoints** | `/api/v2/tickets`, `/api/v2/users`, `/api/v2/organizations`, `/api/v2/search` |
| **Available Data** | Tickets, users, organizations, comments, satisfaction ratings, SLA policies, custom fields |
| **Rate Limits** | Varies by plan; Team: 200 req/min, Enterprise: 700 req/min |
| **Common Use Cases** | Ticket volume forecasting, first response time analysis, topic clustering, agent performance, CSAT trends |
| **Gotchas** | Incremental exports for bulk data; cursor-based pagination on newer endpoints; side-loading reduces API calls; Sunshine custom objects for extended data |

#### Intercom

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 or Access Token |
| **Key Endpoints** | `/contacts`, `/conversations`, `/articles`, `/companies`, `/data_events`, `/tags` |
| **Available Data** | Contacts, conversations, messages, articles, events, companies, tags, segments |
| **Rate Limits** | Varies by plan; generally 1,000 requests/minute |
| **Common Use Cases** | Conversation analytics, resolution time tracking, self-service deflection rates, customer engagement scoring |
| **Gotchas** | Scroll API for listing large datasets; conversation parts model for message history; event-based tracking requires `data_events` scope |

### Scheduling

#### Google Calendar

| Aspect | Details |
|---|---|
| **Auth Method** | OAuth 2.0 (Google Cloud Console, Calendar API scopes) |
| **Key Endpoints** | `/calendars`, `/events`, `/calendarList`, `/freeBusy`, `/acl` |
| **Available Data** | Events, calendars, attendees, free/busy data, recurring event instances, reminders |
| **Rate Limits** | 500 requests/100 seconds per user |
| **Common Use Cases** | Meeting load analysis, schedule optimization, availability tracking, event categorization |
| **Gotchas** | Recurring events have a master event + instances; use `singleEvents=true` to expand; timezone handling is critical; push notifications require domain verification |

### Databases & Data Warehouses

#### PostgreSQL

| Aspect | Details |
|---|---|
| **Connection Method** | Direct TCP (port 5432), connection pooling (PgBouncer), SSL/TLS |
| **Query Patterns** | Standard SQL, `information_schema` for metadata, `pg_stat_*` for monitoring |
| **Available Data** | Full database access based on role permissions |
| **Connection String** | `postgresql://user:password@host:5432/dbname?sslmode=require` |
| **Common Use Cases** | Business analytics, operational reporting, data exploration, real-time dashboards |
| **Gotchas** | Use connection pooling in production; set `statement_timeout` to prevent runaway queries; read replicas for analytics workloads; use parameterized queries to prevent SQL injection |

#### MongoDB

| Aspect | Details |
|---|---|
| **Connection Method** | MongoDB connection string (`mongodb+srv://`), MongoDB Atlas API |
| **Query Patterns** | Aggregation pipeline, find/filter, Atlas Search (full-text) |
| **Available Data** | Collections, documents, indexes, change streams |
| **Connection String** | `mongodb+srv://user:password@cluster.mongodb.net/dbname` |
| **Common Use Cases** | Document analytics, flexible schema exploration, time-series analysis, log analysis |
| **Gotchas** | Aggregation pipeline stages have memory limits (100MB default); use `$allowDiskUse` for large sorts; Atlas free tier has connection limits; no JOINs (use `$lookup` instead) |

#### Snowflake

| Aspect | Details |
|---|---|
| **Connection Method** | JDBC/ODBC, Snowflake Connector (Python, Node.js), REST API |
| **Query Patterns** | ANSI SQL, semi-structured data queries (`VARIANT`, `FLATTEN`), time travel |
| **Available Data** | Warehouses, databases, schemas, tables, views, stages, streams |
| **Connection String** | `snowflake://user:password@account.snowflakecomputing.com/db/schema?warehouse=WH` |
| **Common Use Cases** | Enterprise analytics, data lake queries, cross-database joins, historical analysis with time travel |
| **Gotchas** | Warehouse auto-suspend saves credits; use `RESULT_SCAN` for large results; virtual warehouses bill per-second; `ACCOUNTADMIN` role should be limited |

---

## Authentication Methods

### OAuth 2.0 Authorization Code Flow

This is the most common pattern for third-party integrations. Here is the flow:

```
+--------+                               +---------------+
|        |  (1) Authorization Request     |               |
|        | -----------------------------> |               |
|        |                               | Authorization  |
|  User  |  (2) User Authenticates       |    Server     |
|  Agent |  and Grants Consent           |               |
|        | <----------------------------- |               |
|        |                               +---------------+
|        |  (3) Authorization Code
|        | -----------------------------> +---------------+
|        |                               |               |
|        |  (4) Access Token             |   Your App    |
|        | <----------------------------- |   Backend     |
|        |                               |               |
+--------+                               +---------------+
                                                |
                                          (5) API Calls
                                          with Bearer Token
                                                |
                                                v
                                         +---------------+
                                         |  Target API   |
                                         |  (Slack, etc) |
                                         +---------------+
```

### Auth Method Comparison

| Method | Security | User Experience | Complexity | When to Use |
|---|---|---|---|---|
| **OAuth 2.0** | High (scoped, revocable) | User clicks "Authorize" | Medium-High | User-facing apps, third-party integrations |
| **API Keys** | Medium (full access, static) | Copy-paste key | Low | Server-to-server, internal tools |
| **Bearer Tokens** | High (short-lived) | Transparent after OAuth | Low (after OAuth) | API calls post-authentication |
| **Basic Auth** | Low (credentials in header) | Username + password | Low | Legacy APIs, internal systems |
| **JWT** | High (signed, expiring) | Transparent | Medium | Service accounts, machine-to-machine |

### Token Lifecycle

1. **Obtain**: Exchange authorization code for access + refresh tokens
2. **Store**: Encrypt tokens at rest (AES-256 recommended)
3. **Use**: Include in `Authorization: Bearer <token>` header
4. **Refresh**: When access token expires (typically 1 hour), use refresh token to get a new one
5. **Revoke**: When user disconnects, revoke both tokens via provider's revocation endpoint

---

## Code Examples

### Python: Connect to Slack and Fetch Messages

```python
import requests

SLACK_TOKEN = "xoxb-your-bot-token"
BASE_URL = "https://slack.com/api"

def get_channel_messages(channel_id, limit=100):
    """Fetch recent messages from a Slack channel."""
    response = requests.get(
        f"{BASE_URL}/conversations.history",
        headers={"Authorization": f"Bearer {SLACK_TOKEN}"},
        params={"channel": channel_id, "limit": limit}
    )
    data = response.json()

    if not data["ok"]:
        raise Exception(f"Slack API error: {data['error']}")

    return data["messages"]


def list_channels():
    """List all channels the bot has access to."""
    response = requests.get(
        f"{BASE_URL}/conversations.list",
        headers={"Authorization": f"Bearer {SLACK_TOKEN}"},
        params={"types": "public_channel,private_channel", "limit": 200}
    )
    data = response.json()
    return [
        {"id": ch["id"], "name": ch["name"], "members": ch["num_members"]}
        for ch in data["channels"]
    ]


# Usage
channels = list_channels()
for ch in channels:
    print(f"#{ch['name']} ({ch['members']} members)")

messages = get_channel_messages("C01ABCDEF12")
for msg in messages[:5]:
    print(f"{msg.get('user', 'bot')}: {msg.get('text', '')[:80]}")
```

### JavaScript: Connect to GitHub and Analyze PRs

```javascript
const GITHUB_TOKEN = "ghp_your_personal_access_token";
const HEADERS = {
  Authorization: `Bearer ${GITHUB_TOKEN}`,
  Accept: "application/vnd.github.v3+json",
};

async function getPullRequests(owner, repo, state = "closed", perPage = 30) {
  const response = await fetch(
    `https://api.github.com/repos/${owner}/${repo}/pulls?state=${state}&per_page=${perPage}`,
    { headers: HEADERS }
  );
  return response.json();
}

async function calculatePRMetrics(owner, repo) {
  const prs = await getPullRequests(owner, repo);

  const metrics = prs.map((pr) => {
    const created = new Date(pr.created_at);
    const merged = pr.merged_at ? new Date(pr.merged_at) : null;
    const hoursToMerge = merged
      ? (merged - created) / (1000 * 60 * 60)
      : null;

    return {
      number: pr.number,
      title: pr.title,
      author: pr.user.login,
      hoursToMerge: hoursToMerge ? hoursToMerge.toFixed(1) : "not merged",
      reviewers: pr.requested_reviewers.length,
      additions: pr.additions,
      deletions: pr.deletions,
    };
  });

  const merged = metrics.filter((m) => m.hoursToMerge !== "not merged");
  const avgHours =
    merged.reduce((sum, m) => sum + parseFloat(m.hoursToMerge), 0) /
    merged.length;

  console.log(`Average time to merge: ${avgHours.toFixed(1)} hours`);
  console.log(`Merge rate: ${((merged.length / metrics.length) * 100).toFixed(0)}%`);

  return metrics;
}

// Usage
calculatePRMetrics("your-org", "your-repo");
```

### Python: Query HubSpot Deals Pipeline

```python
import requests

HUBSPOT_TOKEN = "pat-na1-your-token"
BASE = "https://api.hubapi.com"

def get_deals(limit=100):
    """Fetch deals with pipeline and stage info."""
    response = requests.get(
        f"{BASE}/crm/v3/objects/deals",
        headers={"Authorization": f"Bearer {HUBSPOT_TOKEN}"},
        params={
            "limit": limit,
            "properties": "dealname,amount,dealstage,pipeline,closedate,createdate"
        }
    )
    return response.json()["results"]


def pipeline_summary(deals):
    """Summarize deals by stage."""
    stages = {}
    for deal in deals:
        props = deal["properties"]
        stage = props.get("dealstage", "unknown")
        amount = float(props.get("amount", 0) or 0)

        if stage not in stages:
            stages[stage] = {"count": 0, "total_value": 0}
        stages[stage]["count"] += 1
        stages[stage]["total_value"] += amount

    for stage, data in stages.items():
        print(f"Stage: {stage}")
        print(f"  Deals: {data['count']}")
        print(f"  Total Value: ${data['total_value']:,.0f}")
    return stages


# Usage
deals = get_deals()
pipeline_summary(deals)
```

### JavaScript: Listen to Jira Webhooks

```javascript
const express = require("express");
const app = express();
app.use(express.json());

app.post("/webhooks/jira", (req, res) => {
  const event = req.body;
  const eventType = event.webhookEvent;

  switch (eventType) {
    case "jira:issue_created":
      console.log(`New issue: ${event.issue.key} - ${event.issue.fields.summary}`);
      break;

    case "jira:issue_updated":
      const changes = event.changelog?.items || [];
      for (const change of changes) {
        console.log(
          `${event.issue.key}: ${change.field} changed from "${change.fromString}" to "${change.toString}"`
        );
      }
      break;

    case "jira:issue_deleted":
      console.log(`Issue deleted: ${event.issue.key}`);
      break;
  }

  res.status(200).send("OK");
});

app.listen(3000, () => console.log("Jira webhook listener on port 3000"));
```

---

## Common Pitfalls

### 1. Rate Limiting

**Problem**: Your integration hammers the API and gets throttled (HTTP 429).

**Solution**:
- Implement exponential backoff: wait 1s, 2s, 4s, 8s between retries
- Batch requests where possible (HubSpot batch API, GitHub GraphQL)
- Cache responses that do not change frequently
- Respect `Retry-After` headers

```python
import time

def api_call_with_backoff(url, headers, max_retries=5):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)
        if response.status_code == 429:
            wait = int(response.headers.get("Retry-After", 2 ** attempt))
            print(f"Rate limited. Waiting {wait}s...")
            time.sleep(wait)
            continue
        return response
    raise Exception("Max retries exceeded")
```

### 2. Token Refresh Failures

**Problem**: Access tokens expire and your integration silently breaks.

**Solution**:
- Always store refresh tokens securely (encrypted at rest)
- Refresh proactively before expiry (check `expires_in`)
- Handle refresh token rotation (some providers issue new refresh tokens)
- Alert on refresh failures; do not fail silently

### 3. Webhook Reliability

**Problem**: Webhooks can fail, arrive out of order, or be duplicated.

**Solution**:
- Implement idempotency: use event IDs to deduplicate
- Respond with 200 quickly, then process async
- Log all incoming webhooks for debugging
- Set up a dead letter queue for failed processing
- Implement a periodic "reconciliation" fetch to catch missed events

### 4. Data Mapping Inconsistencies

**Problem**: Field names, date formats, and data types vary across tools.

**Solution**:
- Build a canonical data model for your domain
- Write explicit mapping functions per integration
- Handle null/missing fields gracefully
- Normalize dates to ISO 8601 (UTC) immediately on ingestion

### 5. Pagination Gotchas

**Problem**: Missing data because you only fetched the first page.

**Solution**:
- Always implement full pagination (cursor, offset, or link-based)
- Set reasonable page sizes (100-200 per request)
- Watch for APIs that default to tiny page sizes (Notion: 100 max)
- Log total counts to verify completeness

### 6. Security Missteps

**Problem**: Tokens leaked in logs, repos, or client-side code.

**Solution**:
- Never log full tokens; mask all but last 4 characters
- Use environment variables, not hardcoded strings
- Rotate keys periodically
- Audit token scopes (principle of least privilege)

---

## How Skopx Solves This

Building and maintaining integrations with 20+ tools is a full-time engineering job. That is exactly why we built [Skopx](https://skopx.com).

### One Platform, 47+ Integrations

Skopx connects to your entire tool stack with pre-built integrations. No code, no API keys to manage, no webhook endpoints to deploy.

| What You Get | How It Works |
|---|---|
| **Zero-code setup** | Click "Connect," authorize via OAuth, done |
| **Unified data layer** | All your tools' data in one queryable interface |
| **Natural language queries** | Ask "What's our sprint velocity this quarter?" in plain English |
| **Cross-tool insights** | AI spots patterns across Slack, Jira, HubSpot, and more |
| **Real-time sync** | Webhooks + polling keep data fresh automatically |
| **Enterprise security** | AES-256 encryption, row-level security, SOC 2 compliant |

### Instead of building this yourself:

- No rate limiting logic to write
- No token refresh handlers to maintain
- No webhook endpoints to deploy and monitor
- No data mapping functions to update when APIs change
- No pagination bugs to debug at 2 AM

Just connect your tools and start asking questions.

**[Get started with Skopx](https://skopx.com)**

---

## About Skopx

[Skopx](https://skopx.com) is an AI-powered analytics platform that connects to your business tools and turns raw data into actionable insights through natural language conversation.

- [Website](https://skopx.com)
- [Integrations](https://skopx.com/integrations)
- [Resources](https://skopx.com/resources)
- [Blog](https://skopx.com/resources?tab=blog)
- [Documentation](https://skopx.com/docs)
- [Contact](https://skopx.com/contact)

---

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
