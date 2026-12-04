# Agent management

CASCI includes a companion agent for collecting machine health and metrics.
Its `--version` output reports the embedded release version, commit ID, and
UTC build timestamp, matching the server and client binaries.
Server administrators manage server agents at
`https://casci.casapps.us/server/{admin_path}/agents`; regular users manage only their own agents at
`https://casci.casapps.us/users/agents`. The default administrator path is `administration`.

## Create an agent

Sign in and create an agent from the appropriate Agents page. Choose an
expiration of one hour, 24 hours, seven days, or never. The page displays the
generated install command once. Treat the token in that command as a secret:
CASCI stores only its SHA-256 hash. Use the rotate action if the command or
token is lost or exposed.

The machine token is a regular `adm_` or `usr_` token with `scope: agent` and
is limited to its own registration and reports. It cannot use account
management routes. User management requires the owner's bearer JWT; the agent
token must not be used for management calls.

## Agent API

The administrator base path is
`https://casci.casapps.us/api/{api_version}/server/{admin_path}/agents`; the user base path is
`https://casci.casapps.us/api/{api_version}/users/agents`. Management routes require an administrator
or owner account token respectively.

| Method | Suffix | Purpose |
|--------|--------|---------|
| GET | empty | List agents for the authenticated owner |
| POST | empty | Create an agent record and scoped token |
| GET | `/{name}` | Read one owned agent |
| PATCH | `/{name}` | Update its optional name and tags |
| DELETE | `/{name}` | Revoke its token and remove its metrics and record |
| POST | `/{name}/token` | Rotate its token |
| GET | `/{name}/metrics` | Read up to 100 recent metric samples |
| POST | `/register` | Register the machine using its agent token |
| POST | `/heartbeat` | Report uptime, collection interval, version, update availability, and latest metrics |
| POST | `/report` | Submit up to 100 ordered metric samples using the agent token |

Management `PATCH /{name}` accepts optional `name` and `tags` fields. Omitted
fields stay unchanged. `labels` can be supplied at machine registration but is
not part of the management update contract.

Machine requests send the credential only in the authorization header:

```http
Authorization: Bearer adm_<agent-token>
Content-Type: application/json
```

Registration payload:

```json
{
  "hostname": "build-01",
  "os": "linux",
  "arch": "amd64",
  "version": "1.0.0",
  "interval_seconds": 60,
  "display_name": "build-01",
  "tags": ["ci"],
  "labels": {"zone": "east"}
}
```

Heartbeat requests include `uptime_seconds` and `interval_seconds`; they may
also update the agent version and latest metric object. Report requests contain
a `samples` array, ordered oldest first and limited to 100 items. Each sample
has an RFC 3339 UTC `recorded_at`, supported metric fields, and optional JSON
`custom_metrics`. The server stores each sample and refreshes last-seen time
and the peer IP from the socket address. Agents with no heartbeat or report
for 90 seconds appear offline. The owner can read metric history; an agent
token cannot.

Downloads from `https://casci.casapps.us/agent/binaries/{name}` require any valid agent-scoped bearer
token. The server serves only published agent binaries with a matching
SHA-256 entry in the release checksum file. The `https://casci.casapps.us/api/autodiscover` response
advertises available platform versions and checksums.

## Local configuration

The agent reads `agent.yml` from the directory selected by `--config`. By
default, it uses CASCI's resolved configuration directory. Enrollment writes
`agent.yml` atomically with owner-only permissions and stores the agent
credential in its `auth.token` setting. Keep this file private. The token is
not accepted as a command-line value: `--token` is unsupported. To supply a
token during enrollment, use `--token-file FILE`; relative paths resolve from
the configuration directory, and `--token-file -` reads one line from
standard input.

The configuration supports the `server`, `identity`, `collection`, `logging`,
`health`, `update`, and `output` groups, plus `lang`, `debug`, and `mode`. For
example:

```yaml
lang: auto
server:
  primary: https://casci.example
  api_version: v1
  admin_path: administration
  timeout: 30s
  retry: 3
  retry_delay: 5s
  reconnect_delay: 10s
auth:
  token: ""
identity:
  hostname: build-01
  display_name: Build node 01
  tags: [ci]
collection:
  enabled: true
  interval: 60s
  batch_size: 100
  buffer_size: 1000
logging:
  level: info
  max_size: 10MB
  max_files: 5
health:
  enabled: true
  interval: 30s
update:
  auto: false
  check_interval: 6h
output:
  color: auto
  # emoji: false
debug: false
mode: production
```

The agent accepts `--config`, `--data`, `--log`, `--server`, `--token-file`,
`--mode`, `--debug`, `--status`, `--color`, `--lang`, `--update`, `--service`,
and `--shell`, alongside `--help` and `--version`. Its commands are `status`,
`test`, and `register`; `test` checks the configured server connection, while
`status` reports the last persisted health state. `--color` accepts `auto` or
a documented truthy/falsey value. Color and emoji output requires TTY stdout;
a non-empty `NO_COLOR` disables both, and `TERM=dumb` blocks configured color
and emoji.

These environment variables override the corresponding agent settings:

| Variable | Setting |
|----------|---------|
| `CASCI_AGENT_SERVER_PRIMARY` | `server.primary` |
| `CASCI_AGENT_SERVER` | Compatibility alias for the server URL |
| `CASCI_SERVER` | Compatibility alias for the server URL |
| `CASCI_AGENT_TOKEN` | Agent token |
| `CASCI_TOKEN` | Compatibility alias for the agent token |
| `CASCI_AGENT_HOSTNAME` | `identity.hostname` |
| `CASCI_AGENT_COLLECTION_INTERVAL` | `collection.interval` |
| `CASCI_AGENT_MODE` | `mode` |
| `CASCI_DEBUG` | Debug logging |
| `CASCI_OUTPUT_COLOR` | `output.color` |
| `CASCI_OUTPUT_EMOJI` | `output.emoji` |

## Current limits

Agent ownership currently supports administrator and individual user scopes.
Organization-scoped agent APIs, real-time connection notifications, and
cross-platform full-fidelity host metrics are not implemented. Agent
configuration, service behavior, update behavior, and platform coverage still
have gaps. Check this guide and the release notes for the deployed version
before installing agents in production.
