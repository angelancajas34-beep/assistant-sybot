This version is the one I would use as the architectural source of truth. In particular, the KV wording now matches Cloudflare's current documentation: KV is explicitly read-heavy/eventually consistent, and concurrent writes to the same key can overwrite each other.
The Cron section is also aligned with current Cloudflare behavior: scheduled() is the execution handler, Cron expressions are UTC, and multiple schedules can be dispatched through the same handler.
TeamMarySy Bot — Feature-Oriented Architecture (Cloudflare Workers)
Runtime Topology
Telegram User
 ↓
 Telegram Bot API
 ↓
 setWebhook
 ↓
 Cloudflare Worker — Single Entry Point
 ↓
 Webhook Handler
 ↓
 Authentication & Security Layer
 ↓
 Update Router
 ↓
 Feature Handlers — by command / event
Core Design
TeamMarySy Bot operates as a single Cloudflare Worker with a unified webhook endpoint. All bot functionality is structured by feature domain rather than being split into separate services or external SDK abstractions.
The Worker communicates directly with the Telegram Bot API using fetch() calls. No external Telegram SDK is required.
The runtime consists of:
Telegram Bot API as the external messaging interface
Cloudflare Workers as the execution platform
Workers KV as minimal persistent application state
Cloudflare Cron as the scheduled execution mechanism when scheduling is enabled
The application is request-isolated but maintains minimal persistent state where operationally required.
Ingress and Webhook Flow
Telegram delivers an update to the Worker webhook.
The Webhook Handler validates the incoming request.
Authentication and security checks are applied.
The Update Router dispatches the update based on its type.
The corresponding Feature Handler executes the business logic.
The Worker responds to Telegram with 200 OK as quickly as possible.
Webhook processing must remain lightweight. Long-running or heavy operations should not block the webhook response.
Authentication & Security
The security layer is responsible for:
Webhook secret-token validation
Owner verification
Permission control per chat and per user
Rate limiting per chat and per user
Optional IP-based rate limiting
Optional IP allowlisting based on Telegram webhook IP ranges
The webhook secret should be treated as the primary request-authentication mechanism. IP allowlisting is optional and should not be the sole protection.
Update Routing
Supported update types include:
message
callback_query
chat_join_request
edited_message
Additional Telegram update types as required
Routing is performed first by update type, then refined by:
command
callback data
message content
chat context
user permissions
Unsupported update types should be handled safely without causing the Worker to fail.
Operational Areas
Each command is mapped to a dedicated feature handler within the Worker.
CommandArea/panel
Centralized control panel providing unified navigation across all operational areas.
content
Create, edit, publish, and archive content.
community
Manage groups, members, and join requests.
support
Handle tickets, conversations, and responses.
buttons
Configure inline menus and workflow actions.
automation
Define keyword-based, event-driven, and scheduled automation rules.
schedule
Manage publishing schedules, broadcasts, and reminders.
broadcast
Distribute updates to channels, groups, or individual users.
approvals
Review, approve, or reject pending requests.
knowledge
Access FAQs, documentation, and operational guides.
tasks
Create, assign, track, and complete tasks.
polls
Create, manage, and close community polls.
Each feature remains logically isolated inside the Worker even though all features share the same runtime and webhook endpoint.
Feature Handler Responsibilities
Each handler is responsible for:
Reading and writing KV storage for configuration, state, tickets, counters, and related data
Sending messages through the Telegram Bot API
Editing messages and inline keyboards
Answering callback queries promptly
Managing chat permissions and join requests
Creating and managing polls where applicable
Applying per-chat configuration such as language, feature flags, and permissions
Applying global bot configuration such as owner IDs, allowed chats, and feature toggles
Feature handlers should avoid unnecessary KV operations and should not store transient information that can be derived directly from the Telegram update.
State Model
The Worker maintains only the minimum persistent state required for operation.
Configuration
Configuration may include:
owner and administrator identifiers
allowed chats
per-chat permissions
feature flags
language preferences
operational settings
Active Workflows
Temporary state used for multi-step interactions such as:
content creation flows
approval flows
task flows
ticket flows
Workflow state should have an expiration policy where appropriate.
Support Tickets
Ticket records may contain:
ticket ID
status
owner
chat
creation time
last activity
Optional: a limited number of recent messages or a compact summary, only when operationally necessary.
Full conversation history is not required by the architecture.
Scheduled Jobs
Scheduled job metadata may contain:
job ID
job type
next-run timestamp
status
compact payload
references to stored content
Large payloads should not be embedded unnecessarily in scheduling records.
Sequential Counters
Counters may be used for:
ticket IDs
task IDs
content IDs
poll IDs
Workers KV is eventually consistent and is not a transactional counter system. Low-contention identifiers may use KV, but strict global sequencing or atomic increments should be migrated to a stronger coordination mechanism such as Durable Objects if the requirement arises.
Update Deduplication
Telegram updates contain an update_id.
The application should use this identifier to prevent duplicate processing when the same update is delivered or replayed.
Deduplication state should be short-lived and bounded. The implementation should avoid creating an unbounded update-history dataset.
Not Stored
The architecture does not require:
Full conversation logs
Analytics pipelines
Machine-learning datasets
Behavioral profiling
Long-term message archives
Request Flow by Update
For each incoming update:
Telegram Bot API sends the update to the Worker webhook.
The Webhook Handler validates the request.
The request authentication layer validates the webhook secret.
Authorization checks verify whether the user and/or chat is permitted.
Rate limits are enforced.
The update identifier is checked for duplicate processing.
The Update Router dispatches the update by type.
The Feature Handler executes the required action.
The Worker interacts with Telegram via fetch() to:
send replies
edit messages or inline keyboards
answer callback queries promptly
manage group membership
create or close polls
perform other required Telegram API operations
The Worker returns 200 OK without unnecessary delay.
Telegram API Failure Handling
Telegram API operations should be treated as external network operations and must not be assumed to succeed.
The implementation should:
Detect HTTP errors
Handle Telegram 429 responses according to Retry-After
Retry appropriate transient 5xx and network failures with bounded exponential backoff
Avoid retrying permanent client errors unnecessarily
Apply per-chat and global rate limits
Prevent duplicate sends when retrying operations
Webhook acknowledgement and downstream Telegram operations should remain logically separated where heavy processing is involved.
Cloudflare Workers KV Usage
Workers KV is used intentionally for configuration and operational metadata.
KV is optimized for high-read workloads and is eventually consistent. Changes can take time to become visible across Cloudflare locations, and concurrent writes to the same key can overwrite one another.
Therefore:
Avoid using KV as a transactional database
Avoid high-contention single-key writes
Avoid relying on immediate global read-after-write behavior
Cache frequently used configuration during a Worker invocation
Keep hot keys small
Use separate keys for independently changing state
Escalate strongly consistent coordination requirements to Durable Objects
Cron-Triggered Maintenance
Cloudflare Cron is used for scheduled operations that do not belong in the webhook request path.
Cron invokes the Worker scheduled() handler. Multiple Cron expressions may use the same handler, with controller.cron identifying the trigger that fired. Cron schedules use UTC.
Scheduled Operations
Cron may handle:
scheduled publishing
scheduled broadcasts
reminders
workflow expiration
stale-ticket cleanup
retention cleanup
operational counters
Send Operations
Scheduled jobs are resolved from stored metadata and then delivered through the Telegram Bot API.
Cleanup
Expired workflow state can be removed, and stale or resolved operational records can be marked or deleted according to retention rules.
Cron Design Principle
Cron should perform only the work actually required by the configured schedule.
A single frequent trigger can dispatch multiple maintenance categories internally, or multiple triggers can be used when different schedules have clearly different operational requirements. Cloudflare supports both patterns.
Cron execution is separate from Telegram webhook processing and should never be required for normal command responsiveness.
Heavy and Long-Running Work
Webhook execution should remain fast.
Heavy operations should be deferred when necessary to mechanisms such as:
Cloudflare Cron
Cloudflare Queues
Durable Objects
Cloudflare Workflows where appropriate
A dedicated external worker
The webhook should not wait unnecessarily for long-running operations before returning to Telegram.
Security and Operations
Secrets
Telegram bot token stored as a Cloudflare Worker Secret
Webhook secret stored as a Cloudflare Worker Secret
Owner and administrator identifiers stored in environment variables or KV
No credentials or tokens committed to source control
Secrets should be rotated when compromised or when operational policy requires rotation.
Webhook Security
The Worker should strictly validate incoming webhook requests.
Primary protection:
X-Telegram-Bot-Api-Secret-Token
Optional additional protection:
IP allowlisting
request rate limiting
request-size validation
content-type validation
IP allowlists should not replace secret-token validation.
Authorization
Authorization should be evaluated after request authentication and before feature execution.
The authorization layer determines:
whether the user is the owner
whether the user is an administrator
whether the chat is allowed
whether the requested feature is enabled
whether the user has permission for the requested operation
Observability
Structured logs may include non-content operational metadata:
update type
chat_id
from.id
command or callback action
selected feature handler
execution duration
high-level result (ok / error)
Telegram API status category
No message body or full conversation content should be logged.
Logs must avoid exposing:
bot tokens
webhook secrets
authorization credentials
unnecessary personal data
Optional metrics may track:
update throughput
handler latency
Telegram API errors
rate-limit events
scheduled-job success/failure
webhook error rate
The architecture does not require an external analytics platform.
Deployment Model
The source repository is the deployment source of truth.
Recommended production flow:
Developer
   │
   ▼
GitHub Repository
   │
   ▼
CI Validation
   │
   ├── install dependencies
   ├── build
   └── tests / smoke checks
   │
   ▼
Wrangler
   │
   ▼
Cloudflare Workers
   │
   ▼
Production Worker
   │
   ▼
Telegram Webhook

GitHub Actions and Wrangler are deployment infrastructure, not runtime dependencies of the bot.
Production secrets must remain outside the repository.
Environment Separation
Production and staging should use separate:
Worker environments
Telegram bot tokens
webhook secrets
KV namespaces where practical
configuration values
A staging deployment must never accidentally register the production Telegram bot webhook.
Failure Boundaries
The architecture separates failures into several boundaries:
Telegram → Worker
Handled by webhook validation, authentication, routing, and HTTP response handling.
Worker → KV
Handled by bounded reads/writes, error handling, and eventual-consistency-aware logic.
Worker → Telegram API
Handled by status checking, rate limits, retries, backoff, and duplicate-send protection.
Worker → Scheduled Operations
Handled independently through the scheduled() handler.
CI/CD → Cloudflare
Handled through build validation, deployment credentials, and deployment status checks.
Production Principles
The following principles are architectural invariants:
Telegram remains the primary interface.
The Worker remains the single runtime entry point.
Feature domains remain logically separated.
Persistent state remains minimal.
KV is not treated as a transactional database.
Webhook requests remain fast.
Duplicate updates must not cause duplicate side effects.
Telegram API failures must be handled explicitly.
Secrets never enter source control.
Operational logging must not become conversation logging.
Scheduled work remains separate from normal webhook processing.
Strong-consistency requirements are introduced only when the actual workload requires them.
Summary
TeamMarySy Bot consolidates all functionality into a single Cloudflare Worker while maintaining a clear feature-oriented structure.
Telegram provides the user interface and event source. Cloudflare Workers provides execution. Workers KV provides minimal persistent application state. Cloudflare Cron provides scheduled execution where required. GitHub Actions and Wrangler provide reproducible deployment automation.
The architecture remains lightweight and Telegram-native while explicitly accounting for idempotency, eventual consistency, API failures, authorization, rate limiting, scheduled work, observability, and production deployment concerns.
This is the authoritative architectural model for TeamMarySy Bot unless a subsequent architecture decision explicitly supersedes it.



