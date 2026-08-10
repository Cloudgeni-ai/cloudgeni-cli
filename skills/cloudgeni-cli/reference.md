# Cloudgeni CLI — Full Command Reference

Conventions used below:

- **[org]** = command accepts/requires `--org <id|slug>` (falls back to `defaultOrgId`, then auto-selection).
- **[ws]** = also accepts/requires `--workspace <id|slug>` (auto-selects the default workspace if omitted).
- **DESTRUCTIVE** = requires `--yes`/`-y` (hard-required in `--json`/non-interactive mode).
- `--body <json>` = JSON **object** string; named flags merge over `--body`.
- Array flags accept repetition or comma-separated values.
- Global flags on every command: `--json`, `--output <human|json>`, `--non-interactive`, `--request-timeout <seconds>`, `--token <bearer>`.

## auth

| Command | Description | Flags |
| --- | --- | --- |
| `auth login` | Authenticate (oauth, token, or api-key) | `--method <oauth\|token\|api-key>`, `--token`, `--key` (`cgk_...`), `--default-org`, `--force`, `--open-browser` |
| `auth setup` | Initialize auth configuration on the server | — |
| `auth status` | Show current authentication status | — |
| `auth logout` | Clear stored credentials | `--yes` |
| `auth api-login` | Verify token against the server non-interactively | `--force`, `--save` (default true), `--default-org` |
| `auth token set` | Persist a bearer token for non-interactive use | `--token`, `--default-org` |
| `auth token clear` | Clear token credentials | — |

Files: `~/.cloudgeni/auth.json` (0600), `~/.cloudgeni/config.json` (0644). Env: `CLOUDGENI_TOKEN`, `CLOUDGENI_API_KEY`, `CLOUDGENI_API_URL`, `CLOUDGENI_HOME`.

## config

`config list` · `config get --key <k>` · `config set --key <k> --value <v>` · `config unset --key defaultOrgId`

Keys: `apiUrl`, `appUrl`, `autoupdate` (`true|false|notify`), `defaultOrgId`.

## context [org]

| Command | Description | Flags |
| --- | --- | --- |
| `context use [repo]` | Set default agent context for the org | positional repo (id, owner/name, URL, or name); `--workspace`, `--repo` (array), `--branch`, `--git-integration`, `--cloud-integration` (array), `--doc-integration` (array) |
| `context current` | Show selected agent context | — |
| `context clear` | Clear selected agent context | — |

## org

| Command | Description | Flags |
| --- | --- | --- |
| `org list` | List organizations | `--page`, `--limit` |
| `org use [org]` | Set default organization | positional org (id, slug, or name) |
| `org current` | Show the default organization | — |
| `org get` [org] | Get organization details | — |
| `org create` | Create organization | `--name` (req), `--slug`, `--type <PERSONAL\|GITHUB_ORG\|GITLAB_GROUP\|CUSTOM>`, `--description`, `--avatar-url` |
| `org update` [org] | Update organization | `--name`, `--description`, `--avatar-url` |
| `org delete` [org] | **DESTRUCTIVE** delete organization | `--yes` |

Sub-groups (all [org]):

- `org users` — `list` · `add --email <e> [--role <org:admin|org:member>]` · `update --user <id> [--role ...]` · `remove --user <id>` **DESTRUCTIVE**
- `org invitations` — `list [--status] [--channel] [--include-expired]` · `get --invitation <id>` · `create --email <e> [--role] [--expires-at] [--message]` · `update --invitation <id> [--role] [--status] [--message] [--expires-at]` · `delete --invitation <id>` **DESTRUCTIVE**
- `org api-keys` — `list [--status <ACTIVE|REVOKED>] [--include-inactive]` · `get --key <id>` · `create [--name] [--description] [--expires-at]` · `update --key <id> [--name] [--description] [--status] [--expires-at]` · `delete --key <id>` **DESTRUCTIVE** · `stats` · `get-stats --key <id>` · `bulk-update --body <json>`
- `org onboarding` — `list` · `get --step <id>`
- `org settings` — `get` · `update --body <json>` · `get-slack` · `test-slack [--webhook-url]`
- `org login-audit` — `list [--limit] [--offset] [--user-id] [--login-type] [--login-result] [--device-type] [--ip-address] [--start-date] [--end-date] [--sort-by] [--sort-order]` · `stats [--days]`
- `org dashboard` [ws] — `widgets --type <t> [--duration] [--integration-ids] [--framework-id] [--days-back] [--max-results] [--analysis-engine]`
- `org pr-reviews` [ws] — `list [--limit] [--offset] [--repository-id] [--status] [--pr-state]` · `get --review <id>`
- `org tasks` [ws] (scheduled tasks) — `list [--status] [--task-type]` · `get --task <id>` · `create --body <json>` · `update --task <id> --body <json>` · `delete --task <id>` **DESTRUCTIVE** · `trigger --task <id> [--body]` · `cron-presets` · `setup-defaults [--body]`

## integration [org][ws]

| Command | Description | Flags |
| --- | --- | --- |
| `integration create azure` | Create Azure cloud integration | `--subscription`, `--tenant`, `--name`, `--credential-client-id`, `--credential-client-secret` (all req), `--region` (default eastus), `--replace-existing`, `--yes` |
| `integration create github` | Create GitHub integration (browser app-install flow) | `--name` (default GitHub), `--replace-existing`, `--print-url`, `--wait`, `--timeout` (300s), `--poll-interval` (2s), `--yes` |
| `integration list` | List integrations | `--type`, `--provider`, `--status` |
| `integration get` | Get integration | `--id` (req), `--verify` |
| `integration update` | Update or trigger sync | `--id` (req), `--name`, `--sync` (triggers `?action=sync`), `--body` |
| `integration delete` | **DESTRUCTIVE** | `--id` (req), `--yes` |
| `integration repos list` | List repos for an integration | `--id` (req) |
| `integration service-principal set/get/verify/delete` | Azure DevOps service principal | `--id` (req); set: `--client-id`, `--client-secret`, `--tenant-id`; delete **DESTRUCTIVE** |

## repo [org][ws]

| Command | Description | Flags |
| --- | --- | --- |
| `repo list` | List repositories | — |
| `repo get` | Repository details | `--repo` (req) |
| `repo use [repo]` | Set default repo context for agent sessions | `--branch` |
| `repo current` / `repo clear` | Show / clear default repo context | — |
| `repo update` | Update repo settings | `--repo`, `--default-branch`, `--pr-review-enabled`, `--pr-review-agent-id`, `--body` |
| `repo trees` | Repo file tree | `--repo`, `--branch`, `--recursive`, `--max-depth` |
| `repo content` | Get file content | `--repo`, `--path`, `--branch` |

- `repo iac-scan` — `list --repo <r> [--limit] [--offset] [--status ...] [--sort-by <createdAt|updatedAt|status>] [--sort-order] [--start-date] [--end-date]` · `get --repo <r> --scan-id <id>` · `create --repo <r> --entrypoint path:provider[,path:provider...]` · `update --scan-id <id> --status CANCELLED` · `delete --scan-id <id>` **DESTRUCTIVE**
- `repo static-analysis` — `list --repo <r> [--current] [--limit] [--offset] [--include-deleted]` · `get --sa-id <id>` · `create --repo <r> [--analysis-engine checkov] [--excluded-path ...]` · `cancel --sa-id <id>`
- `repo static-analysis findings` — `list --repo <r> --sa-id <id> [--limit] [--offset] [--search] [--severity ...] [--status ...] [--check-id] [--file-path] [--result <PASSED|FAILED|SKIPPED>] [--sort-by] [--sort-order]` · `get --finding-id <id>` · `update --finding-id <id> --status <s>` · `delete --finding-id <id>` **DESTRUCTIVE**

## drift [org][ws]

- `drift config` — `get [--include-stats]` · `set --config-id <id> [--frequency <UNMONITORED|HOURLY|DAILY|WEEKLY|MONTHLY|MANUAL>] [--enabled] [--body]` · `sync-cloud --config-id <id> --integration-id <id> [...]` (replaces the synced set — omitting `--integration-id` clears it) · `sync-repos --config-id <id> --repo-id <id> [...]`
- `drift scans` — `list [--latest]` · `get --scan-id <id>` · `create [--trigger-type <MANUAL|SCHEDULED|WEBHOOK>] [--repo-id ...]` · `update --scan-id <id> --status <QUEUED|PENDING|RUNNING|COMPLETED|FAILED|CANCELLED|TIMEOUT>` · `delete --scan-id <id>` **DESTRUCTIVE**
- `drift findings` — `list [--limit] [--offset] [--severity ...] [--status ...] [--scan-id] [--sort-by] [--sort-order]` · `get --finding-id <id>` · `delete --finding-id <id>` **DESTRUCTIVE** · `remediate --finding-id <id>` · `remediate-all (--finding-id ... | --file findings.json)` (file shape: `{"findingIds": [...]}`)

## cloud [org][ws] — all subgroups require `--integration <id>`

- `cloud resources` — `list [--limit] [--offset] [--search] [--type] [--status] [--region]` · `get --resource <id>` · `update --resource <id> --body <json>` · `set-usage --resource <id> --body <json>` · `stats` · `remediate --body <json>`
- `cloud resource-scans` — `list [--limit] [--offset] [--status]` · `get --scan <id>` · `create [--body]` · `update --scan <id> --body <json>` · `delete --scan <id>` **DESTRUCTIVE** · `supported-resources`
- `cloud infra-scans` (also `--analysis-engine`) — `list` · `get --scan <id>` · `create [--body]` · `update --scan <id> --body <json>` · `delete --scan <id>` **DESTRUCTIVE**
- `cloud infra-findings` (`--analysis-engine`, `--scan`) — `list [--limit] [--offset] [--status]` · `get --finding <id>` · `update --finding <id> --body <json>` · `bulk-suppress --body <json>`
- `cloud relationships` — `list` · `graph` · `resource --resource <id>` · `stats` · `link-dangling [--body]`
- `cloud suppression-settings` — `get` · `set --body <json>`

## pipeline [org][ws]

- Top level: `list [--limit] [--offset] [--status]` · `get --pipeline <id>` · `update --pipeline <id> --body <json>` · `delete --pipeline <id>` **DESTRUCTIVE** · `trigger --pipeline <id> [--body]`
- `pipeline runs` — `list [--limit] [--offset] [--status]` · `summary` · `get --run <id>` · `logs --run <id>` · `cancel --run <id>` **DESTRUCTIVE**
- `pipeline session-runs` — `list --session <id>` · `logs --session <id> --run <id>`

## policy [org] (no workspace)

`list [--limit] [--offset] [--status] [--search]` · `get --id <id>` · `create --body <json>` · `update --id <id> --body <json>` · `delete --id <id>` **DESTRUCTIVE** · `activate --id <id>` · `deactivate --id <id>` · `duplicate --id <id> [--body]` · `history --id <id>` · `bulk-update --body <json>` · `versions list --id <id>` · `versions get --id <id> --version <v>`

## policy-template (not org-scoped)

`list [--category] [--limit] [--offset]` · `get --id <id>` · `categories`

## event [org]

`list [--page] [--limit] [--eventType]` · `get --event <id>` · `create --body <json>` · `delete --event <id>` **DESTRUCTIVE** · `stats`

## audit-log [org]

- `audit-log list [--limit] [--offset] [--category] [--action] [--severity] [--actorUserId] [--search] [--startDate] [--endDate]` — note camelCase flags here.
- `audit-log get --audit-log <id>`
- `audit-log export [--format <csv|json|ndjson>] [same filters]` — streams raw export to stdout; redirect to a file.

## billing

- `billing plans list` (not org-scoped) · `billing plans get --plan <id>`
- `billing subscription` [org] — `get` · `status` · `update --body <json>` (Free plan changes only; paid plans go through checkout)
- `billing checkout-session create --body <json>` [org]
- `billing portal-session create --body <json>` [org]

## user (not org-scoped; most take `--user <id>`)

- `user me` — `get` · `update --body <json>`
- `user invitations` — `list --user <id>` · `get --invitation <id>` · `accept --invitation <id> [--body]` · `reject --invitation <id> [--body]`
- `user notifications` — `list --user <id> [--read]` · `update --notification <id> --body <json>`
- `user notification-preferences` — `get --user <id>` · `update --user <id> --body <json>`
- `user promotions` — `list` · `get` · `mark-viewed`
- `user instrumentation-context get --user <id>`
- `user login-audit` — `list` · `get --audit <id>` · `stats` · `delete --audit <id>` **DESTRUCTIVE**

## admin (admin-only, server-enforced)

`admin sessions list [--limit] [--offset]` · `admin sessions get --session <id>` · `admin sessions messages --session <id>`

## agent [org][ws]

| Command | Description | Flags |
| --- | --- | --- |
| `agent [message]` | Open the active agent session (interactive REPL — avoid in scripts) | `--session`, `--agent <slug>`, `--repo` (array, `owner/name@branch`), `--cloud-integration` (array), `--doc-integration` (array), `--context-file` (array, `target=local` or `local`), `--env KEY=VALUE` (array) |
| `agent run [prompt]` | Start a new agent session | same context flags plus `--watch` |
| `agent send <session> [message]` | Send message to a session | `--agent`, `--watch` |
| `agent watch <session>` | Stream live session output (SSE) | — |
| `agent current` / `switch <session>` / `clear` | Manage the active-session pointer per org | — |

- `agent configs list` · `agent files list/get/create/update/delete` (delete **DESTRUCTIVE**) · `agent pull-requests list` [ws]
- `agent sessions` — `list` · `get --session <id>` · `create --body <json>` · `delete --session <id>` **DESTRUCTIVE** · `changes` · `answer-question --body <json>` · `cancel --session <id>` **DESTRUCTIVE** · `fork [--body]` · `fork-context` · `pull-requests` · `stream` · `stream-stats`
- `agent messages` — `list --session <id>` · `send --session <id> --body <json>`
- `agent queued-messages` — `list/update/delete/move --session <id> [--message <id>]` (delete **DESTRUCTIVE**)
- `agent sharing update --session <id> --body <json>` · `agent runs feedback --session <id> --run <id> --body <json>`
- `agent pipelines` — `list --session <id>` · `logs --session <id> --run <id>`

## support-case [org]

`list [--limit] [--offset]` · `get --case <id>` · `create --body <json>` · `test-error [--body]`

## vars (not org-scoped)

`list [--limit] [--offset] [--scope]` · `get --variable <id>` · `create --body <json>` · `update --variable <id> --body <json>` · `delete --variable <id>` **DESTRUCTIVE** · `list-by-repository --repository <id>`

## analytics

- `analytics global` (not org-scoped) — `list` · `get --event <id>` · `track --body <json>`
- `analytics org` [org] — same subcommands

## system

`system version` (unauthenticated CLI-vs-API version check) · `system health check|live|ready` · `system stream connect --channel <c> --token <stream-token> --org <o> [--follow]` (this `--token` is a stream token, not the global bearer override; `--follow` defaults to true and streams raw SSE — pass `--follow=false` for a JSON connect check) · `system stream stats` · `system onboarding-definitions list`

## email

`email lookup --email <address>`

## webhook (test/debug utilities)

- `webhook cloudgeni` — `cli-errors --body <json>` · `cli-errors-health` · `health`
- `webhook git receive --provider <github|gitlab> [--integration <id>] --body <json>`
- `webhook stripe receive --body <json>`

## upgrade

`upgrade [target-version] [--force]` — self-updates the binary in `~/.cloudgeni/bin`. Autoupdate check behavior is controlled by `config set --key autoupdate --value <true|false|notify>`.
