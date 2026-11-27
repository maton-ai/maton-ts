# Changelog

All notable changes to `@maton/sdk` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.4.0] - 2026-11-26

### Added

- `maton.logs` reads your account's logs: `list` for a page of `GET /logs`,
  taking its parameters (`from`, `to`, `query`, `sort`, `limit`, `nextToken`),
  and `tail` to follow new logs as they arrive, like `maton log tail`.
- `maton.requests` reads the API requests Maton records: `list` / `iter` for
  summaries, filtered by `app`, `source`, `connectionId`, `method`, `status`
  (`404`, `"5xx"`, `">=400"`), and `search`; `get` for one request in full with
  its headers and bodies; and `query` for a SQL `SELECT` over all of them.
- `maton.metrics.query` aggregates requests and logs as totals or a time series.
  The shorthand (`aggregation`, `metric`, `groupBy`, ...) describes one query
  like `maton metric query`; `queries` and `formulas` take the full body.
- `maton.logs`, `maton.requests`, and `maton.metrics` take the API's `from` /
  `to`: epoch milliseconds or an ISO 8601 string, sent as is, or a `Date`.
- `maton.context` runs GraphQL against the objects observed in your connected
  apps: `maton.context.graphql(...)` for a query or mutation and
  `maton.context.graphql.paginate(...)` to follow a query's `$endCursor` across
  pages, matching `maton context graphql --paginate`. The new optional peer
  `graphql` parses the query so the `pageInfo` of the field taking
  `$endCursor` is followed. GraphQL errors throw the new `ContextError`,
  carrying the server's `errors` and any partial `data`.

### Deprecated

- `maton.functions.runs.logs.tail({ pollIntervalMs })` is now `intervalMs`, the
  name `maton.logs.tail` and `maton.triggers.events.watch` use. `pollIntervalMs`
  still works with a deprecation warning (`intervalMs` wins when both are
  given) and will be removed in 1.0.

### Changed

- `maton.functions.runs.logs.tail` and `maton.triggers.events.watch` reject an
  `intervalMs` that is not a positive number of ms up to 2^31 - 1, as
  `maton.logs.tail` does; `setTimeout` would otherwise fire at once and poll
  in a tight loop.

## [0.3.1] - 2026-09-02

### Changed

- `maton.api.*` now takes a single endpoint path, matching the Maton CLI
  (`maton api /google-mail/gmail/v1/...`, `maton api /connections`). A relative
  path is joined onto `baseUrl` by the transport, so
  `maton.api.post("/google-mail/gmail/v1/users/me/messages/send", { json })`
  replaces the former `("google-mail", "/gmail/v1/...")` pair. A single absolute
  URL is still sent verbatim with your Maton credential attached, with an
  optional `path` appended to that host.

### Deprecated

- The two-argument `api.*(app, path)` form still resolves through the gateway
  but emits a one-time `DeprecationWarning` pointing at the single-path spelling.
  It is removed in 1.0; fold the app and upstream path into one leading-slash
  path instead.

## [0.3.0] - 2026-08-31

### Added

- `maton.functions` for Maton's function service: deploy a Python or Node file
  tree, naming its entry point with `handler` (`"<file>.<symbol>"`, e.g.
  `main.handler`), then `list` / `search` / `get` / `update` / `delete` it. A
  deployed symbol is invoked positionally as `handler(event, context)`, where
  `event.body` is the raw request body as a string, absent for a bodyless
  request rather than empty or null. Sub-resources cover code
  versions (`functions.versions`, with `list` and `get`), environment variables
  (`functions.env`, where a `SENSITIVE` value is write-only), a version's source
  bundle (`functions.code`, with `get` for the presigned envelope and `download`
  for the tree itself), and run history (`functions.runs`, with
  `functions.runs.logs` for a run's CloudWatch events — `list` for a page, `tail`
  to follow a live run until it finishes).
- `types.function` with the runtime, visibility, owner, network-policy,
  env-type, and search enums; the `FileTree` and `EnvVarInput` input types;
  `FUNCTION_CODE_EXTENSIONS` and `DEFAULT_HANDLERS` for the per-runtime source
  extension and entry-point default. The invocation contract — the `event` and
  `context` a handler receives and the response envelope it may return — is
  documented in the README; typed declarations for it come later.
- `maton.api.*` accepts an absolute URL in place of an app name, sending it
  verbatim instead of resolving it under the gateway. A deployed function is a
  plain HTTP handler on its own host, so any HTTP library can invoke it; passing
  its `url` to `maton.api` injects the Maton credential for you. A second
  argument is now optional and appends a path to that host. Absolute requests
  are never retried, since a handler is arbitrary code and re-sending would run
  it twice.
- `MatonError.functionRunId` carries the failing response's `X-Function-Run-Id`, and is
  `null` for every gateway error. A function handler that throws returns a `500`
  and one that times out a `504`, both with the body `Internal Server Error`,
  making the run id the only handle into `functions.runs.logs.list`. The function
  service sends no `X-Request-Id`, so `requestId` is `null` there.
- `maton.api.*` returns an `APIPromise`, so a successful call's response is
  reachable. Awaiting one is unchanged and still yields the parsed body;
  `asResponse()` returns the raw `Response` with its body unread, and
  `withResponse()` returns `{ data, response, functionRunId, requestId }`. Until now the
  parsed path dropped the response on a 2xx, leaving the status, the headers,
  and the `X-Function-Run-Id` handle into a function invocation's logs
  observable only when a call failed. `APIPromise` extends `Promise`, so
  existing callers and the `Promise<unknown>` they were typed against are
  unaffected.

### Changed

- Error messages now read the gateway auth middleware's nested
  `{"error": {"message": ...}}` envelope and FastAPI's 422 `detail` list
  (rendered as `body.name: field required`), instead of falling back to
  `HTTP 401 from GET /...`. This applies to every surface, not just functions.
- Telemetry redacts run ids and environment-variable names from recorded path
  templates. An env key is a caller-defined string and was previously recorded
  verbatim.
- Every collection accessor is now plural: `maton.connections`,
  `maton.triggers`, `triggers.destinations`, `triggers.events`, and the same
  rule through all 21 app accessors — `google_mail.messages`, `github.repos` /
  `github.prs`, `hubspot.companies`, `jira.issuetypes` / `jira.statuses`,
  `notion.data_sources`, `salesforce.limits`, `trello.lists`,
  `youtube.video_categories`, and so on. The rule is: anything on which `list`
  is meaningful is plural.

  This matches the TypeScript SDKs models and developers see most, and matches
  the upstream APIs these accessors wrap. It is a deliberate divergence from the
  Maton CLI, whose subcommands stay singular.

  Left singular on purpose, because they are singletons, uncountables, or names
  fixed by the upstream API: `api`, `functions.env`, `functions.code`,
  `github.repos.gitignore`, `google_calendar.acl` / `colors` / `freebusy` /
  `settings`, `google_drive.about`, `google_sheets.values`,
  `hubspot.associations` / `properties`, `jira.cloud`, `linear.org`,
  `microsoft_teams.presence`, `salesforce.composite`, `slack.search`,
  `youtube.search`.

  The exported resource classes follow their accessors, so `maton.connections`
  is a `Connections`, `maton.triggers` a `Triggers`, and `maton.functions` a
  `Functions`. `Functions` needs no alias — it is new in this release — while
  `Connection` and `Trigger` remain as deprecated aliases below.

### Deprecated

- The singular spelling of every renamed accessor still resolves to the same
  object and emits a one-time `DeprecationWarning` pointing at the plural name.
  Aliases are removed in 1.0, and no earlier than two minor releases from now.
  Run Node with `--throw-deprecation` to turn them into errors or
  `--no-deprecation` to mute them; every notice carries the code
  `MATON_DEP0001`, so one `process.on("warning", ...)` filter catches the wave.
  TypeScript strikes the aliases through at the call site and `tsc` suggests the
  plural name for a typo.

  The function accessors are exempt: they are plural in their first release, so
  `maton.function`, `functions.version`, `functions.run`, and `runs.log` never
  existed and are `undefined`.
- The class names `Connection` and `Trigger` are aliases of `Connections` and
  `Triggers`, removed in 1.0. They are the same class object, so `instanceof`
  and type annotations keep working. Unlike the accessors these cannot warn at
  runtime — a type-only reference is erased before it runs — so the only signal
  is the strikethrough `tsc` puts on the old name.

## [0.2.0] - 2026-08-20

### Added

- `login()` signs in through the browser: a loopback redirect with PKCE (RFC 7636)
  against a dynamically registered public client (RFC 7591), discovered from the
  API's protected-resource metadata (RFC 9728). No secret ships in the package and
  no other tool is required. `logout()` revokes the session.
- `new Maton()` with no options authenticates from the stored session, so nothing
  needs to be exported into the environment. Access tokens are renewed in-process
  from the stored refresh token, and concurrent callers share one renewal rather
  than each starting their own.
- Sessions are stored in the TypeScript section of the shared `credentials.json`
  under `$MATON_CONFIG_DIR`,
  `$XDG_CONFIG_HOME/maton`, or `~/.config/maton`, written atomically at mode
  `0600`.
- Tokens are kept in the OS keyring when the optional `@napi-rs/keyring` peer is
  installed, and otherwise in the store file as plaintext, which `login()` warns
  about.
- `new Maton({ profile })` selects a specific account, and `MATON_PROFILE` does
  the same for a whole process. `logout({ profile })` signs one account out.
- New public exports: `login`, `logout`, `OAuthError`, and the `LoginOptions` /
  `LogoutOptions` types.

### Changed

- Credential precedence is explicit `profile`, explicit `apiKey`,
  `MATON_API_KEY`, `MATON_PROFILE`, then the active stored session (or the sole
  session when none is marked active). Explicit credentials cannot be replaced by
  ambient machine state; passing both explicit options is rejected as ambiguous;
  and a named profile throws when it cannot be resolved rather than
  authenticating as a different account.
- `MatonClient` accepts an optional token provider and resolves the bearer token
  per request, which makes request-header assembly async internally.
- A missing credential now names all three ways to supply one (`login()`,
  `apiKey`, `MATON_API_KEY`) instead of only the latter two.

## [0.1.0] - 2026-07-09

Initial public release of the official Maton TypeScript SDK (`@maton/sdk`).

### Added

- `Maton` client with connection selection at three levels — constructor,
  accessor, and per-call (per-call beats accessor beats constructor).
- `maton.connection` resource for creating and managing app connections.
- App accessors covering 21 integrations: Asana, GitHub, Google Ads, Google
  Calendar, Google Docs, Google Drive, Google Mail, Google Sheets, Google
  Tasks, HubSpot, Jira, Linear, Microsoft Teams, Notion, OneDrive, Outlook,
  Salesforce, Slack, Stripe, Trello, and YouTube. Accessors are lazy getters,
  instantiated on first use and cached per client, so cold-import time stays
  small as more apps come online.
- `maton.trigger` with `destination` and `event` sub-resources for registering
  event sources, fanning events out to webhook destinations (including signing
  secret rotation), and listing, replaying, or watching events.
- `maton.api` generic passthrough for calling any gateway endpoint directly,
  with `get` / `post` / `put` / `patch` / `delete` helpers.
- `fetch`-based client (native `fetch`, Node 18+, zero runtime dependencies)
  with automatic retries on connection errors and `429 / 500 / 502 / 503 /
504`, truncated exponential backoff with full jitter, and `Retry-After`
  support. Configurable `timeoutMs`, `maxRetries`, and `maxBackoffMs`, plus an
  injectable `fetch` for tests.
- `NULL` sentinel for sending a field as an explicit JSON `null` (e.g. clearing
  a value), distinct from omitting a key — the default for `null` / `undefined`
  values.
- Typed error hierarchy rooted at `MatonError` (`AccessDeniedError`,
  `ResourceNotFoundError`, `TooManyRequestsError`, `ValidationError`,
  `InternalServerError`, `APIConnectionError`), each carrying `statusCode`,
  `requestId`, and parsed `body`. `TooManyRequestsError` also exposes
  `retryAfter`.
- App-specific error subclasses: `GitHubError`, `GoogleDriveError`,
  `OneDriveError`, `LinearError`, `SlackError`, `StripeError`, and
  `YouTubeError`, for apps that report failures inside a `200 OK` envelope.
- Anonymous, best-effort usage telemetry (opt-out). Reports HTTP method, a
  redacted low-cardinality path template, outcome, timing, and coarse runtime
  metadata — never API keys, connection ids, bodies, or arguments. Batched,
  sampled at 1% per session, and never throws into user code. Disable via
  `new Maton({ telemetry: false })`, `MATON_TELEMETRY=0`, or `DO_NOT_TRACK=1`;
  use `telemetry: "log"` to print batches instead of sending. `Maton.flush()` /
  `Maton.close()` for graceful shutdown. Sends a `User-Agent` and structured
  `X-Maton-Client` header identifying the SDK version on every request.
- Ships dual ESM + CJS builds with TypeScript type declarations, plus a
  `@maton/sdk/types` subpath export for the generated app types.
- Requires Node 18+.
