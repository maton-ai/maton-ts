# Changelog

All notable changes to `@maton/sdk` are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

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
