# Clutter.AI Admin Dashboard - Product Overview (v1.0)

The Internal Operations and Intelligence Console for Clutter.AI

Last Updated: May 19, 2026

---

## Executive Summary

The Clutter.AI Admin Dashboard is the internal web application used by authorized administrators to operate, monitor, and improve the Clutter.AI platform.

While user-facing channels focus on capture and personal organization, the admin dashboard focuses on:
- platform governance,
- quality control workflows,
- operational visibility,
- feedback triage,
- and analytics for system and product decisions.

It serves as a single control plane for administrative actions across users, dumps, reviews, feedback, and multi-domain analytics.

---

## Problem This Interface Solves

As Clutter.AI scales, operations teams need a dedicated environment to:
- monitor platform performance and reliability,
- review low-confidence or flagged AI outputs,
- manage users and content safely,
- and prioritize product improvements from structured feedback data.

Without this dashboard, teams would rely on fragmented scripts, direct database access, and ad-hoc workflows, increasing risk and slowing response time.

---

## Core Capabilities

### 1. Admin Authentication and Access Control

Phone-based login with verification code:
- administrators authenticate via send-code and login endpoints,
- access and refresh tokens are stored and refreshed through interceptors,
- sessions are persisted in local storage.

Role-based gatekeeping:
- protected routes require valid authentication and ADMIN role,
- non-admin authenticated users are blocked with explicit access-denied flow.

Security outcome:
- only authorized operators can access management and analytics surfaces.

---

### 2. Unified Admin Navigation and Workspace

Operational modules in one interface:
- dashboard/system overview,
- users,
- dumps,
- reviews,
- feedback,
- analytics subdomains (system, search, AI, user stats, feature usage).

Layout behavior:
- collapsible persistent sidebar,
- route-specific active states,
- desktop-optimized admin workspace structure for high-frequency operations.

Outcome:
- faster context switching and better operator throughput.

---

### 3. User Management and Visibility

User list operations:
- paginated/searchable user retrieval,
- detail modal workflows,
- account-level operational visibility.

Key admin insights shown directly in UI:
- verified users count,
- chat-enabled users count,
- verification rate,
- language/timezone visibility for support and diagnostics.

Outcome:
- support and trust/safety teams can quickly identify account state and communication readiness.

---

### 4. Dump Management and Content Oversight

Administrative dump operations:
- list/filter/search dumps from admin endpoints,
- inspect full dump details,
- edit/update and delete where required,
- review user association, categories, and confidence signals.

Quality-oriented view:
- confidence distribution context per item,
- category coverage and average confidence indicators.

Outcome:
- structured oversight of captured data quality and processing outputs.

---

### 5. Review Workflow for Flagged Content

Manual moderation pipeline:
- list flagged content,
- filter by pending/approved/rejected states,
- inspect details in dedicated review modal,
- approve with optional edits or reject with reasons/notes.

Priority-aware triage:
- explicit priority levels (low to critical),
- dashboards for pending, approved, rejected, and critical queues.

Outcome:
- safe human-in-the-loop resolution for uncertain or sensitive AI outcomes.

---

### 6. Feedback Operations and Product Signal Management

Feedback intake and curation:
- fetch all feedback with type/status/priority filters,
- view full feedback details,
- update status lifecycle,
- add internal notes,
- upvote and monitor issue gravity.

Management metadata and stats:
- feedback stats overview,
- metadata/options retrieval for consistent triage.

Outcome:
- transforms raw user feedback into an actionable improvement pipeline.

---

### 7. Multi-Domain Analytics Suite

The admin dashboard provides five analytics domains:

System Analytics:
- total users, dumps, reminders, active users,
- processing success and timing,
- storage footprint and daily trends.

Search Metrics:
- total search volume,
- success rate and latency metrics,
- query distribution and top queries,
- p95/p99 latency by search type.

AI Metrics:
- total AI-processed items,
- processing success rate,
- confidence distributions,
- low-confidence and needs-review counts,
- category-level performance breakdown.

User Statistics:
- active users across time windows,
- monthly registration trends,
- retention proxies,
- average dumps per user.

Feature Usage:
- total feature events,
- most-used features,
- percentage breakdown by capability,
- comparative visualizations for product prioritization.

Outcome:
- leadership and engineering teams get operational and product telemetry in one place.

---

### 8. Admin Operations and Diagnostic Utilities

Platform-level admin utilities exposed via service layer:
- vector index health checks and rebuild triggers,
- environment validation checks,
- data hygiene/cleanup operations,
- AI test endpoint support for controlled diagnostics.

Outcome:
- reduces operational friction for infrastructure and AI pipeline maintenance.

---

### 9. Reliability and Error Handling Patterns

Frontend reliability controls:
- centralized API client wrapper with normalized success/error handling,
- automatic token refresh retries on 401,
- controlled fallback to login on auth failure,
- loading and empty states across operational pages.

Outcome:
- predictable operator experience even during transient backend issues.

---

### 10. Technical Infrastructure (Admin Client)

Framework and runtime:
- React 19 + TypeScript,
- React Router for protected navigation,
- Axios for service orchestration,
- Recharts for analytics visualization,
- Tailwind-based component styling.

Delivery model:
- CRA-based build/start pipeline,
- Docker and Railway deployment support,
- environment-driven backend URL configuration via REACT_APP_API_URL.

Outcome:
- stable deployment path for internal operations tooling.

---

## Key Differentiators of the Admin Dashboard

1. End-to-end internal control plane:
- combines operations, moderation, analytics, and feedback in one interface.

2. Human-in-the-loop AI quality control:
- review queues and confidence-aware workflows reduce risk from automated errors.

3. Analytics breadth with practical depth:
- system, AI, search, user, and feature metrics are all first-class views.

4. Role-gated access model:
- explicit admin-only authorization at route level.

5. Operations-ready service surface:
- includes diagnostic and maintenance endpoints beyond simple CRUD.

---

## Primary Admin Journeys

### 1. Daily Platform Check
1. Admin logs in.
2. Opens system analytics dashboard.
3. Verifies health, throughput, and key trend movement.

### 2. Quality Triage
1. Admin opens reviews.
2. Filters pending and critical items.
3. Approves, edits, or rejects flagged content.
4. Confirms queue reduction.

### 3. Support and Account Investigation
1. Admin opens users module.
2. Searches target user.
3. Reviews verification/chat/timezone/language details.
4. Cross-checks dumps or feedback if needed.

### 4. Product Signal Processing
1. Admin opens feedback module.
2. Filters by status and priority.
3. Adds notes and updates workflow state.
4. Uses analytics signals to guide roadmap decisions.

### 5. Performance Diagnosis
1. Admin checks search and AI metrics.
2. Validates latency, confidence, and error indicators.
3. Executes diagnostics or escalates engineering action.

---

## Route Map

- /login - admin authentication
- /dashboard - primary system analytics landing
- /users - user management
- /dumps - dump oversight and inspection
- /reviews - flagged content moderation
- /feedback - feedback operations
- /analytics - system analytics overview
- /analytics/search - search performance analytics
- /analytics/ai - AI processing analytics
- /analytics/users - user statistics analytics
- /analytics/features - feature usage analytics

---

## API Surface (Frontend Consumption)

Authentication:
- send verification code
- login
- refresh token
- logout

User management:
- list, inspect, update, delete users

Dump management:
- list admin dumps
- inspect, update, delete dump records

Review workflows:
- list flagged items
- approve/reject review actions

Analytics:
- system metrics
- search metrics
- AI metrics
- user stats
- feature usage stats

Feedback operations:
- list, inspect, filter feedback
- status updates
- notes and upvotes
- stats and metadata

Admin diagnostics:
- vector index operations
- environment checks
- cleanup operations
- AI test endpoint

---

## Non-Functional Goals

Performance intent:
- fast dashboard navigation for operations workflows,
- responsive chart rendering for analytics pages,
- low-friction modals for high-volume triage tasks.

Reliability intent:
- no silent failures on moderation or status updates,
- graceful auth/session recovery paths,
- consistent feedback on loading and error states.

Maintainability intent:
- centralized API service with typed contracts,
- modular page-per-domain architecture,
- reusable UI primitives for consistency.

---

## Current Status and Near-Term Roadmap

### Status (Implemented)
- admin auth with role-gated route protection
- users, dumps, reviews, and feedback management pages
- five analytics domains (system/search/AI/users/features)
- service-layer support for diagnostic admin operations
- deployment-ready Docker and Railway configurations

### Next Priorities
- add richer pagination/sorting controls on heavy tables
- strengthen audit-trail visibility for sensitive admin actions
- expand alerting-oriented analytics and threshold views
- improve consistency of error messaging across all admin modules

---

## Success Metrics for the Admin Interface

Operational efficiency:
- median time to resolve flagged review items
- backlog size and age of pending reviews
- admin task completion time for user/dump investigations

Quality control:
- reduction in low-confidence unresolved items
- moderation throughput and approval/rejection cycle time

Product operations:
- feedback response and resolution rates
- trend alignment between feature usage and roadmap priorities

Platform reliability:
- admin UI error rate
- auth recovery success rate
- analytics data freshness and load success rate

---

## Conclusion

The Clutter.AI Admin Dashboard is the internal command center that keeps the platform reliable, measurable, and continuously improving.

By combining access control, moderation workflows, management tools, analytics, and diagnostic operations, it enables teams to maintain system quality while accelerating product learning and iteration.

---

This document reflects the admin dashboard implementation state in May 2026 and should be updated as operational workflows, analytics models, and governance requirements evolve.
