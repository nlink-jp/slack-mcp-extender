# Changelog

All notable changes to this project are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.6.4] - 2026-12-31

### Fixed

- Release archives no longer contain the absolute paths of the machine that built
  them (`go build -trimpath`), and `make verify-release` refuses an
  archive that does.
- Linux archives record `root:root` as the owner of every file. They named the
  account that built them.
- Built with Go 1.27.5, which `go.mod` now requires (it was 1.25.0). The
  published binaries were built with Go 1.27.4, whose standard library has
  GO-2026-7038, GO-2026-7049, GO-2026-7051 and GO-2026-7052.

## [0.6.3] - 2026-11-29

### Changed

- A legacy upstream's refusal of the era probe is told by nlink-jp/mcp's
  `Tracker.IsEraProbe` rather than by comparing the method with
  `"server/discover"` here (organization ADR-031 §4). The log reads as
  before.

### Fixed

- Through nlink-jp/mcp v0.4.0: a rebuilt `tools/list` and the bodies the
  relay delivers or synthesizes for a non-2xx answer keep `<`, `>` and `&`
  (they arrived as `\u003c` and the like), so a request id comes back byte
  for byte.

### Dependencies

- `github.com/nlink-jp/mcp` v0.4.0 (was v0.3.0).

## [0.6.2] - 2026-11-28

### Changed

- The shared MCP protocol layer is updated to nlink-jp/mcp v0.3.0
  (organization ADR-030 §6: the module at its latest tag). v0.3.0 changes only
  the module's `ToolServer` — it answers the calls already received before it
  returns at end of input, and refuses nil streams — which this relay does not
  use (it uses the server package's lower layer), so its behaviour does not
  change.


## [0.6.1] - 2026-11-27

### Changed

- The shared MCP protocol layer is updated to nlink-jp/mcp v0.2.0
  (organization ADR-030 §6: the module at its latest tag). v0.2.0 changes only
  the client's line reading (`LineConn`), which this relay does not use, so
  its behaviour does not change.

## [0.6.0] - 2026-11-27

The proxy speaks both MCP eras (ADR-0005). MCP 2026-07-28 replaced the
`initialize` handshake with a version carried on every request; the proxy
passes the era your agent opens through to Slack unchanged and adds what the
specification requires of an HTTP client, through
[nlink-jp/mcp](https://github.com/nlink-jp/mcp), the MCP protocol layer shared
by nlink-jp's servers and relays (standard library only).

### Added

- **The MCP protocol headers.** A handshake session's messages after
  `initialize`, and the DELETE that ends the session, carry the negotiated
  `MCP-Protocol-Version` — required since 2025-06-18 and
  missing until now. A 2026-07-28 request carries its version, `Mcp-Method`,
  `Mcp-Name`, and the `Mcp-Param-*` headers a tool's schema asks for.
- **Official tools with an invalid `x-mcp-header` declaration are left out of
  the tool list**, as the specification requires; the log names them.
- **A tool call Slack refuses because its headers no longer match is sent once
  more** after the proxy reads the tool list again.
- **The `ext_` tools answer in the agent's era**: a 2026-07-28 request's answer
  carries `resultType` and the extender's `serverInfo`.

### Changed

- `make package` runs `govulncheck ./...` first (`make vuln`) and stops on a
  finding, so a release cannot be built past one.
- `make check` passes again. It stopped at lint: nine test statements dropped
  the result of `wantViolation` without the `_ =` the rest of the package
  writes. Only tests changed.
- `make vuln` — and so `make package` — scans every platform in `PLATFORMS`,
  with the environment `build-all` builds each with. It scanned the host's
  build alone, so an advisory in a Linux- or Windows-only package could not
  stop a release.

### Fixed

- **An `id: null` error from Slack no longer stops the agent for 120 seconds.**
  It is answered under the request's id; so is a non-2xx answer without a
  JSON-RPC body, a 2xx that is empty or not JSON, and a stream that ends without
  the answer. The proxy handles one request at a time, so each of these used to
  hold every later message until the timeout.
- **One over-long or malformed message from the agent no longer ends or stalls
  the proxy.** An over-long line used to end it; a malformed one went
  unanswered. Both are answered with `-32700`, and the proxy goes on.
- **Slack's answers are bounded**: a JSON body at 8 MiB (it was read without a
  bound) and an SSE line or event at 1 MiB, each answered with `-32603` past the
  bound (an over-long SSE line used to end the stream silently).
- **A request whose headers cannot be built is answered with `-32602` and not
  sent**; a batch is sent without protocol headers.
- **A request gets one answer.** An answer Slack sends after the proxy has
  answered the request at its 120-second timeout is logged and dropped instead
  of reaching the agent as a second answer.
- **An agent line that is JSON but not a JSON-RPC message gets `-32600`**
  (Invalid Request); malformed JSON keeps `-32700`.

## [0.5.2] - 2026-11-04

### Security

- **Checking that `work_dir` is writable no longer writes anything.** The
  check comes from nlink-jp/pathguard, now v0.3.1 (nlink-jp/pathguard#1). It
  used to create and remove a probe file by name after judging the directory
  by name, so a path component swapped for a link in between could put the
  probe inside a protected place. On macOS and Linux it is now `access(2)`
  (`W_OK|X_OK`), which writes nothing. On Windows writability is no longer
  checked, so `work_dir_not_writable` is never returned there; a directory the
  server cannot write to fails later, at the first write. Both READMEs say so.

### Fixed

- **The Linux archives no longer carry macOS file metadata.** macOS `tar` wrote
  each bundled file's extended attributes (`com.apple.provenance`, and a Dropbox
  attribute where the tree is synced) into the `.tar.gz` twice: as AppleDouble
  `._` members, which GNU tar extracts as stray `._<name>` files beside the real
  ones, and as `LIBARCHIVE.xattr.*` / `SCHILY.xattr.*` pax headers, which it
  reports as unknown keywords. `make package` now archives with
  `COPYFILE_DISABLE=1 tar --no-xattrs`; each setting stops one of the two.
  Archives already published still carry them; the files themselves are
  unaffected.

### Internal

- `make verify-release` also judges each Linux archive: no AppleDouble or other
  macOS metadata members — listed with `--options 'tar:!mac-ext'`, because a
  plain macOS listing folds `._` members away — no extended attributes as pax
  headers, and exactly the canonical binary, `README.md` and `LICENSE`, compared
  in the C locale.
- The Linux-archive check in `make verify-release` reads each archive's pax
  headers with Python's `tarfile` instead of grepping the decompressed stream,
  which also matched file text that names the keywords (a bundled CHANGELOG,
  for one).

## [0.5.1] - 2026-09-22

### Fixed

- A path's place is nlink-jp/pathguard v0.3.0's `Where`, the end of its walk.
  It was the last of pathguard's forms, which is a middle hop when a chain of
  links comes back to a spelling it already passed.

## [0.5.0] - 2026-09-22

### Security

- **Another spelling of a refused place got past v0.4.1 and earlier.** APFS
  folds case and the places were compared as strings, so `work_dir=~/.SSH`,
  `GCLOUD/credentials.db` under `work_dir=~/.config`, and `WS.STATE/tokens.json`
  under the parent of the state directory (the OAuth tokens, sent to Slack)
  were accepted. Places are now compared by file identity and by folded name.
- Whether a path exists no longer changes the answer. An upload of a
  credential file that does not exist was `not_found` while one that exists
  was refused, which told the caller which secrets are there; and a path
  outside the work directory was `not_found` when missing and
  `outside_allowed_roots` when present, in both directions. Both are now
  answered alike.
- A download whose directory is reached through a chain of links passing
  through a credential directory is refused: only the end of the chain was
  judged.

### Changed

- **Path judgement moved to [nlink-jp/pathguard](https://github.com/nlink-jp/pathguard)**
  (ADR-0004). `internal/workdir` is now an adapter onto it, with the same call
  shape. `go.mod` requires that one module of this organization, which itself
  has no dependency; CLAUDE.md says so.
- Uploads are judged as files that **leave the machine** (pathguard's Outbound
  policy): a file named as a secret (`id_rsa`, `credentials.json`,
  `*service-account*.json`) or whose path passes through a credential
  directory or file name (`.ssh`, `.aws`, `.config/gcloud`, `.npmrc`, `.netrc`,
  `.git-credentials`, `.bash_history`, `.docker/config.json`, `.claude.json`
  and the like) is refused wherever it sits — a project's `.npmrc` with
  `allow_hidden` included. Downloads are judged by the Local policy.
- The real places under your home from the list gem-agent and lagent use are
  refused as `work_dir`, upload source and download target (newly `~/.kube`,
  `~/.config/gh`, `~/.azure`, `~/.terraform.d`, `~/.gemini`,
  `~/.config/mcp-bridge`, `~/.netrc`, `~/.npmrc`, `~/.pypirc`,
  `~/.git-credentials`, `~/.vault-token`, `~/.docker/config.json`,
  `~/.claude.json`, `~/.bash_history`, `~/.zsh_history`), under every spelling,
  and wherever a link directly inside one of those directories points. When
  `$HOME` names another directory than the account's home, those places are
  protected under both; this server's own directories follow `$HOME`, as they
  did before. When the home directory cannot be determined, every call is
  refused. `/etc` is refused as a work directory on Linux too.
- The directory a file is taken from or lands in may not be a system
  directory (reachable only for a server running as root, through a
  `work_dir` above one) or your home directory itself (a file directly in it,
  reached through a `work_dir` above it), in both directions.
- A path that cannot be resolved — a chain of links that does not end, a NUL
  byte, over 4096 bytes — is refused as `sensitive_path` with `floor_reason`
  `unresolvable_path`, where it was `not_found`.
- **`.env` is refused** as `sensitive_path`, even with `allow_hidden=true` (it
  could be uploaded then); its templates (`.env.example` and the like) are not.
- `path_denied` for a floor refusal carries pathguard's reason in
  `details.floor_reason` (`sensitive_path`, `server_dir`, `system_dir`,
  `home_dir`, `unresolvable_path`, `home_unknown`, `unconfigured`); `reason` stays
  `sensitive_path`. A symlink to a file under `/etc` is refused as
  `outside_allowed_roots` rather than `sensitive_path`.
- `work_dir_denied` carries `reason` in its `details`, and the details now reach
  the caller.

## [0.4.1] - 2026-09-21

### Fixed

- **`make verify-release` now fails closed.** Its last block chained unzip, the
  packaged binary's `--version` and `spctl` with `&&` and ended the whole chain
  in `|| true`, so a zip that did not unpack or a binary that did not run exited
  0 and the upload proceeded. Each step is now judged on its own, the packaged
  binary's `--version` must contain the tag being released, and only the
  informational `spctl` line may be ignored. Matches the org template
  (CONVENTIONS.md §Code Signing → Verifying a release).

### Security

- **The credential floor's list is now held by a test, not only its scenario.**
  The floor that refuses a credential file named inside an accepted work
  directory (0.4.0) was pinned by the case it was built for —
  `~/.config` with `gcloud/credentials.db` under it — plus this server's own
  state directory. Every other entry of the list (`~/.ssh`, `~/.aws`,
  `~/.gnupg`, `~/.config/{gem-agent,lagent}`, `~/.claude`, `~/.codex`,
  `~/Library/Keychains`) was unexercised for a file, so one removed in passing
  would have taken no test with it. A table now refuses a file under each, and
  a second test holds the implementation's list to the expected one so an entry
  added or dropped fails. No behaviour change: the floor itself is unchanged.

## [0.4.0] - 2026-09-21

### Security

- **The credential denial list is now applied to the file a call names, not
  only to the `work_dir` it was resolved under.** ADR-021 §7 states the list
  is "a floor, not a boundary", and a floor tested only against the directory
  argument is stepped over by naming the directory one level above a
  credential one: `~/.config` is not itself a denied tree, so it was accepted
  as a work directory, and `ext_file_upload` would then post
  `gcloud/credentials.db` under it to a Slack channel. The same shape covered
  `~/Library` above `Library/Keychains`, and the parent of the state
  directory above `tokens.json` — the work_dir check refuses the state
  directory, but not its parent. `workdir.DeniedPath` exports the one list and
  `containment.Policy` applies it as stage 2 of `Resolve`, ahead of
  containment so the refusal names the credential rather than the root it
  escaped, and to the joined target in `ResolveNewFile` so a caller-named
  download destination cannot land on a sensitive path either. Symlinks are
  resolved before the comparison and both spellings are checked, so a link in
  an innocuous directory cannot stand in for its target — including a link
  whose target stays *inside* the work_dir, which containment cannot see at
  all. Refusals are the existing structured `path_denied` error with
  `reason: sensitive_path`, they name the path, and they are audited. The
  `work_dir` validation itself is unchanged: this is an additional check at
  the point of use, not a replacement.
- **`work_dir` may no longer be this server's own config or state
  directory.** Organization ADR-021 §4 closes the work-directory checks with
  "not a system location … and not the server's own config or state
  directory" → `work_dir_denied`, and this server's `workdir` package had no
  hook for it at all. The consequence here is sharper than elsewhere in the
  fleet, because ADR-021 §7's one exception is this server: an upload is
  taken from inside `work_dir` and **leaves the machine**. A caller could
  pass `work_dir = <state dir>` and have `ext_file_upload` post
  `tokens.json` — the OAuth access and refresh tokens — into a Slack
  channel, or the workspace config with its client secret, on a model's
  say-so. Now refused, subdirectories included: the state directory, the
  directory the config was loaded from, and `~/.config/slack-mcp-extender`
  (so other workspaces' configs are covered too, not only this one's).
- `workdir.Resolve` and `workdir.Validate` take the list as a parameter
  rather than reading a package variable set at startup: a variable has an
  initialization order, and a call that arrived before it was set would
  resolve with nothing denied and look exactly like a call that was allowed.
  The existing system-location, home-directory and credential checks are
  unchanged.

### Fixed

- **A failed write to the transfer audit log is now reported.** The log records
  that a file left this machine; its close was deferred and its error discarded,
  so a full disk could lose the line that had just been written.

## [0.3.2] - 2026-09-14

### Added

- `TestEveryRequiredNameIsDeclared` — a schema that lists a name in `required`
  without declaring it in `properties` makes a strict client refuse the whole
  tool list (Vertex AI: "schema at top-level requires unspecified property").
  data-toolbox-mcp shipped exactly that and broke a session outright; the
  existing contract test checked declared ⇒ required only, so the fleet is
  pinned in both directions now.

## [0.3.1] - 2026-09-13

### Fixed

- **The path errors still told the model to register `allowed_roots` in the
  operator config** — a key 0.3.0 removed and now refuses to load. They name
  what actually supplies the root: the `work_dir` of the call. The
  `requires workspace_dir` / `workspace_dir must be absolute` details say
  `work_dir` too, which is the argument that exists.
- `--help` still listed `allowed_roots` among what `init` asks for; `init`
  stopped asking in 0.3.0.
- The setup guide (both languages) documented `allowed_roots` as a config key
  to fill in. It now says the key is gone and what replaced it.
- The package doc described containment as operator-configured.

### Added

- A contract test walking every injected tool: no retired name in a schema or
  a description, and `work_dir` declared and required on all three. ADR-0003
  asked for this test and the release shipped without it.

## [0.3.0] - 2026-09-13

### Changed

- **Breaking: `workspace_dir` is now `work_dir`, and every injected tool
  requires it.** It means the absolute path of a directory the caller can read
  back, and it *is* the containment boundary: an upload comes from inside it, a
  download lands inside it, and `dest_dir` defaults to it. See
  [ADR-0003](docs/en/adr/0003-work-dir-as-containment.md); organization ADR-021.
- **Breaking: `allowed_roots` is removed from the config**, and a config still
  carrying it fails at startup with the replacement named. The list could not
  express what it was for — prefix matching has no per-repository granularity,
  so covering a work root meant naming the home directory, which admits the
  credential files the list existed to keep out. What an operator could write
  was a narrow exchange directory, which in practice meant the file an agent was
  working on could not be sent. `init` no longer asks for roots.
- The work directory is validated before it is trusted: absolute, no `~`, no
  `..`, exists, writable, and never a system location, the home directory
  itself, or a credential directory (`~/.ssh`, `~/.aws`, `~/.gnupg`,
  `~/.config/gcloud`, `~/Library/Keychains`, `~/.claude`, `~/.codex`) — checked
  on both spellings of the path, as given and symlink-resolved.
- A runtime may supply the directory instead of the model: the server reads
  `_meta["jp.nlink/work_dir"]` when the argument is absent. The argument wins.
- Everything ADR-0002 decided stands — canonicalization, hidden-component
  rejection, regular files only, size caps, never overwriting, the audit log.
  Only the reference point moves, from the matched root to the work directory.

### Added

- `work_dir_required`, `work_dir_invalid`, `work_dir_not_found`,
  `work_dir_not_writable`, `work_dir_denied` — the fleet's codes, so a caller
  sees the same vocabulary from every nlink-jp MCP server.

## [0.2.0] - 2026-07-20

### Changed

- **Breaking**: the injected tools moved into an explicit `ext_`
  namespace — `upload_file` → `ext_file_upload`, `upload_file_to_thread`
  → `ext_file_upload_to_thread` (ADR-0001). Extension tools can now
  never collide with — or mask — official `slack_*` tools. No
  compatibility aliases.

### Added

- `ext_file_download`: the symmetric counterpart of upload — save a
  Slack file (`file_id`) to the local disk (ADR-0002). Write-side
  containment mirrors the read side: destination parent must resolve
  into `allowed_roots`, Slack-supplied filenames are sanitized to a bare
  basename (name-only influence), hidden names rejected, existing
  targets never overwritten, size cap enforced against the declared size
  and on the wire, atomic writes, ingress audit entries.
- Live E2E upload→download roundtrip test.

## [0.1.0] - 2026-07-20

### Added

- Default Slack App icon (`docs/slack-app-icon.png`, 1024×1024, SVG
  source included): paperclip + upload arrow on the manifest's
  background color.
- `--config` accepts a bare workspace name (resolved in
  `~/.config/slack-mcp-extender`, `.json` appended automatically) in
  addition to a path.
- Live E2E suite (`make e2e`, build-tag gated): drives the built binary
  against the real Slack MCP — transparency, containment denials (no
  Slack side effects), and an opt-in posting test (root + thread
  attachments with audit verification).
- `init` command: interactive per-workspace config scaffolding — OAuth
  client identity, secret storage (environment variable recommended),
  callback port, and allowed_roots registration — writing a validated
  0600 config and printing the login command plus the Claude Desktop
  registration snippet.
- Phase 1 core: transparent MCP proxy to the official Slack MCP
  (`mcp.slack.com/mcp`, Streamable HTTP/SSE) with two injected tools —
  `upload_file` (root-message attachment) and `upload_file_to_thread`
  (thread-reply attachment) — implemented via the Slack external upload
  3-step under the same user token as the proxy connection.
- Path containment: operator-configured `allowed_roots`, deny-by-default,
  canonicalized checks (containment → regular-file-only → hidden-component
  rejection → size cap), structured `path_denied` errors, and a JSONL
  egress audit log.
- OAuth2 authorization_code login (`login`) with PKCE over an HTTPS
  loopback callback; tokens stored per workspace (0600), refresh-less
  non-expiring Slack tokens supported.
- Per-workspace JSON config (strict decode, 0600, `client_secret_env`)
  with `config show` (redacted) and `config validate` (warnings).
- Project scaffold: CLI dispatch skeleton, org-standard Makefile (signed
  builds, notarized packages, Homebrew tap generation), documentation
  set, and the RFP
  (`docs/ja/slack-mcp-extender-rfp.ja.md`, `docs/en/slack-mcp-extender-rfp.md`).
