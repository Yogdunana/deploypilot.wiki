# Roadmap

## Architecture Principle: Adapter Layer

All providers use the **Provider Registry** pattern. Adding a new vendor = implement interface + `init()` register, zero changes to existing code.

## Version Overview

| Version | Theme | Key Deliverables |
|---------|-------|-----------------|
| **v1.1** | Security & Stability | Upgrade mechanism, sandbox, confirmation, rollback, DB backup |
| **v1.2** | Adapter Layer Refactor | Eliminate 11 hardcoded switch/case, registry pattern, SSL ACME, Slack |
| **v1.3** | Deployment Enhancement | docker-compose, multi-env, MCP tools, env templates |
| **v1.4** | Enterprise Features | 2FA, API Key, credential sharing, frontend completion, audit |
| **v1.5** | Notification & Alerting | Event bus, SMTP/Bark/SMS, alert rules, notification templates |
| **v1.6** | Monitoring & Observability | Uptime monitoring, heartbeat, Prometheus, dashboard TV |
| **v1.7** | Ecosystem Integration | OpenClaw, Grafana, outbound webhooks, API platform, plugins |

---

## v1.1 — Security & Stability

### Upgrade Mechanism
- install.sh `--upgrade` mode (binary-only replacement, preserve config/data)
- Panel one-click upgrade API
- `.version` file tracking

### Command Sandbox
- Whitelist engine (30+ safe commands)
- Hard blacklist (rm -rf /, shutdown, etc.)
- Admin custom extensions
- Global toggle (default: off)

### Confirmation Mechanism
- Pending operation state machine (pending → approved/rejected/expired)
- Per-operation-type toggle (deploy, delete, rollback, etc.)
- MCP integration (needs_confirmation response)
- Frontend confirmation dialog

### Rollback Enhancement
- Deployment history chain (full config snapshots)
- Backup persistence (memory → database)
- One-click rollback to previous version

### Database Auto-Backup
- SQLite `.backup` command implementation
- Scheduled backups (daily)
- Retention policy (keep last 7)
- One-click restore API

---

## v1.2 — Adapter Layer Refactor

### Generic Registry Infrastructure
- `ProviderRegistry[T]` generic registry
- `ConfigParser` interface for provider-specific config
- Unit test framework

### Provider Refactors (9 areas)
- **DNS**: 4 providers → registry
- **Notify**: 6 channels → registry + Slack
- **CI/CD**: 2 providers → registry
- **Panel**: define interface → registry
- **OAuth**: define interface → registry
- **SSL**: define interface → ACME/Lego implementation
- **Database**: registry + configurable connection pool
- **Registry**: 2 providers → registry
- **CommandExecutor**: already good, no changes

---

## v1.3 — Deployment Enhancement

### docker-compose Support
- `DockerComposeDeployer` implementing Deployer interface
- Frontend deployment mode selection

### Multi-Environment
- App `environment` field (production/staging/development)
- Environment-scoped variables
- Staging → Production promotion

### MCP Tools
- `exec_command` — run commands inside containers
- `port_forward` — forward ports to local
- `list_images` — list Docker images
- `docker_compose_deploy` — compose deployment

### Environment Variable Templates
- Presets: MySQL, Redis, PostgreSQL, MongoDB, Nginx
- User custom templates

### Preflight Visualization
- Port conflict detection
- Disk space check
- Memory requirement estimation

---

## v1.4 — Enterprise Features

### 2FA & Session Management
- TOTP two-factor authentication
- Active session list (view/kick devices)
- Login history

### API Key Management
- Create/revoke long-lived API keys
- Key scope/permission control
- Usage statistics
- Frontend management page

### Credential Enhancement
- Credential sharing/reference (one SSH key → multiple servers)
- Credential version history
- Credential grouping/tags
- External secret manager integration (Vault, AWS SM)

### Frontend Completion
- Cluster management page
- Registry management page
- Plugin management page
- Batch operations UI
- Activity feed

### Audit Enhancement
- Audit log export (CSV/JSON)
- Scheduled archival
- Real-time audit notifications
- Append-only immutable storage

---

## v1.5 — Notification & Alerting

### Unified Notification Engine
- Event bus: all operations emit structured events
- Event types: deploy.success/failed, health.unhealthy, ssl.expiring, backup.completed, security.blocked, etc.
- Event → channel routing rules (user-configurable)
- Aggregation/deduplication (same event: once per 5 min)
- Silence periods (maintenance windows)

### Notification Channels

| Channel | Priority |
|---------|----------|
| SMTP Email (HTML templates) | High |
| Bark (iOS push) | High |
| Slack | High |
| WeCom Robot | Medium |
| DingTalk Robot | Medium |
| Feishu Robot | Medium |
| SMS (Aliyun/Tencent Cloud) | Medium |
| Telegram (improve templates) | Low |
| Discord | Low |
| Pushover | Low |
| Webhook (enhanced) | Low |

### Alert Rule Engine
- Rule CRUD: trigger condition + channels + silence period + repeat interval
- Conditions: CPU > 90%, memory > 85%, disk > 95%, container exit, HTTP non-200, SSL expiring
- Severity levels: info / warning / critical
- Alert history + acknowledge/silence

### Notification Templates
- Per-event-type message templates with variable substitution
- Per-channel customizable templates
- Variables: `{{.AppName}}`, `{{.ServerName}}`, `{{.Event}}`, `{{.Time}}`, `{{.Detail}}`

---

## v1.6 — Monitoring & Observability

### Uptime Monitoring (UptimeRobot-like)
- HTTP/HTTPS/TCP/Ping probes
- Configurable intervals (30s / 1min / 5min)
- Multi-region probes (optional)
- Public status page
- SLA calculation (99.9% uptime)
- Response time charts
- Certificate expiry monitoring

### Heartbeat Detection
- App/container heartbeat reporting
- Timeout → auto alert
- MCP tool: `report_heartbeat`

### Prometheus Metrics
- `/metrics` endpoint
- Metrics: deploy count/success/duration, container health, API request/latency/error, WebSocket connections, MCP tool calls
- `prometheus/client_golang`

### Dashboard TV (大屏看板)
- Global overview (server status, app health, recent deploys, alert stats, SLA trends)
- Auto-refresh (WebSocket push)
- Dark theme
- Embeddable via iframe

### Monitoring Frontend
- Server resource charts (CPU/memory/disk/network, real-time)
- Container status matrix
- Deploy frequency heatmap
- Alert trend charts

---

## v1.7 — Ecosystem Integration

### OpenClaw (小龙虾) Integration
- OpenClaw as external monitoring data source
- Pull cluster status from OpenClaw
- Display OpenClaw data in DeployPilot dashboard
- Alert forwarding: OpenClaw → DeployPilot notification channels

### Grafana Integration
- Prometheus data source for Grafana
- Pre-built dashboard JSON (one-click import)
- DeployPilot as Grafana annotation provider

### Outbound Webhooks
- Post-operation webhooks to external systems
- Support Slack, Discord, Teams, custom URLs
- Event filtering
- HMAC-SHA256 signature verification

### API Platform
- OAuth2 app registration (third-party access)
- Enhanced Swagger docs
- Per-API-key rate limiting
- Webhook callback management

### Plugin System (Optional)
- Plugin interface definition
- Plugin lifecycle (install/enable/disable/uninstall)
- Plugin marketplace (future)
- Frontend plugin management page
