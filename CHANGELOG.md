# Changelog

All notable changes to the Earnie CLI. The release workflow publishes this
file to `scanoss/earnie-cli` and uses the section of the released version as
its release notes.

## [Unreleased]

## [0.31.0] - 2026-12-30

### Added

- `export` takes `--language` (`en`, `ja`, `zh-CN`, `fr`, `de` or `ko`) for `report-html`, `report-xlsx` and `report-pdf`: the report is written in that language and kept as its own file beside the English one. Without it the report is written in your language in Settings, or the organization's language for an API key. Component names, licence and CVE ids, file paths and what people wrote stay as they are. `report-csv` is always English, headers and cells, so a language other than `en` with it, with a compliance package or with a machine format (CycloneDX, SPDX, VEX, SARIF, notice) is refused with the code `report_language_not_applicable` before anything is made; use `report-xlsx` for a spreadsheet in your language. `--output json` carries `language` when `--language` was given, and the file name ends in the language (`earnie-billing-report-default-ja.pdf`). Requires an updated server.

### Changed

- The help of `organization language` says the language also covers the reports no person asked for. The command and its output do not change.

## [0.30.1] - 2026-12-30

### Changed

- The help of `organization language` says the language also covers the comments and checks the server posts on pull and merge requests. The command and its output do not change, and the server behaviour needs no new CLI, so no CLI release is needed on its own.

## [0.30.0] - 2026-12-30

### Added

- `organization language` prints the language the organization's Slack, Teams and webhook messages are written in (`en` unless an Admin chose another in the console, under Settings, Language). It is read-only: the setting is changed in the console or over REST by a signed-in Admin, since no API key or CLI sign-in can hold `organization:write`. `--output json` carries `organization_language` with the tag and its English name. Requires an updated server.

## [0.29.1] - 2026-12-30

### Changed

- The crypto migration reason is also answered as a stable code. A crypto finding's `migration` carries `reason_code` and `reason_params` beside `reason`, and the dependency and scan migration summaries carry `reason_details` (each reason with its `code` and `params`), so a client can say the reason in its own language. `reason` stays the English sentence and does not change, and a reason that matches no known sentence has no code. Archiving or purging the default project is now refused with the code `default_project_protected` (status 422) instead of `invalid_input`; the message is the same. These are server behaviours and the generated client gains optional fields only; no CLI release is needed on its own.

## [0.29.0] - 2026-12-29

### Added

- `findings list`, `findings export` and `findings resolve` take `--own-repository` for the open matches of a project against its own repository: the repository the project is bound to, whether the scan names it as a `pkg:github/...` (or GitLab, Bitbucket) component or as a `pkg:golang/<host>/...` module, ignoring case and version. Other repositories of the same organisation and forks of the project's repository are not its own. It needs `--project`, and with `findings resolve --decision mark_original` it is a filter on its own, so `findings resolve --project reach --own-repository --decision mark_original --reason "Own repository" --yes` marks them all (`--dry-run` counts first), with the same preview, digest and audit event as any other bulk decision. Each row of `findings list --output json` says `own_repository`. Marking from the command line records the decisions only; the Scan Configuration rule that keeps them closed on later scans is saved by the console's suggestion. One resolve decides at most 1,000 findings: a filter that matches more is refused with nothing changed, and the message now says how to split it (`--purl` for one component at a time, or `--path-glob`) and to repeat until the dry run counts 0. Requires an updated server.

### Changed

- A decision on a finding is final when it is made. `findings resolve` (one finding, several ids, or a selection) by an Operator or by an API key that holds `findings:write` is recorded confirmed at once, as an Admin's always was: nothing waits in `pending_review` and nobody confirms it afterwards. Who may decide does not change. To correct a decision, run `findings reopen`: it returns the finding to the queue and clears the gate effect the decision applied, and the history keeps the reopen. `findings show` and `findings list` report the resolution status `confirmed`. The confirm, promote and revert routes that old scripts may call still answer (confirm is a harmless no-op, revert and promote refuse a decision that is not pending and name the replacement). Requires an updated server; no CLI release is needed on its own.

## [0.28.1] - 2026-12-29

### Changed

- Changing which projects a member reaches (`member access add|remove|replace|copy`, `member add`, `team create|edit|delete`) no longer signs that member out of the CLI, the console or MCP, and no longer revokes their personal API keys. Their next request already reads the new projects, so a project they lost answers not found at once and no one signs in again. The `--dry-run` effect no longer reports a sign-in. Removing a member still ends their sessions and keys. A scan, import or other work a person queued keeps running after they sign out, and stops only if they are removed, lose the permission or lose the project. These are server behaviours and need an updated server; no CLI release is needed on its own.

## [0.28.0] - 2026-12-29

### Added

- `cra list` and `cra show --stage early_warning` carry the EU Vulnerability Database id of the CVE when the SCANOSS API has one: `euvd_id` on each exposure's `vulnerability`, and the EUVD ID row (glossary v20) of the early warning draft, marked as coming from the API until someone answers it. An answer you type wins, and clearing it brings the API value back. Requires an updated server; with an API that does not send the id yet, nothing changes.
- `findings resolve --decision intended_use --reason "..."` records real cryptography that your own code uses on purpose. It closes the finding in the queue and keeps it in the CBOM, but policies still evaluate it, so a weak algorithm can still warn or block. `--expires 2027-06-30` (a date, which ends at the close of that day in UTC, or an RFC 3339 time) returns the finding to the queue after that day. It works on first-party cryptography only; cryptography inside a dependency and other kinds of finding are refused. `findings show` and `findings list` say "until <date>" for a decision that has an end. Requires an updated server.

## [0.27.1] - 2026-12-29

### Changed

- `findings list --state open` no longer lists cryptography found inside a dependency. It cannot be decided, so it is not work, and counting it made the open total read as a backlog. `--state inventory` lists exactly those findings; without `--state` every finding is still listed. The same applies to `findings facets`. Requires an updated server.

## [0.27.0] - 2026-12-29

### Added

- `member add`, `member list` and `member access show|add|remove|replace|copy` add a member with the projects and Teams they start with, list members (`--no-projects` keeps those who reach none) and change which projects one or several members reach, all or nothing. `team list|show|create|edit|delete` manages Teams, and `service-account access show|replace` chooses a service account's projects. Names are accepted as emails, project names or slugs and ids, with repeated `--project NAME[=viewer|operator]`, `--project-group` and `--team` flags; a name that matches two things is refused with both listed. `--dry-run` shows the effect on each member and writes nothing. When a change restricts the first member, shared Slack, Microsoft channel and webhook destinations start receiving only the projects chosen for them, so the command stops and names them until you choose with `--destination NAME=all|none|PROJECT_ID,PROJECT_ID` or keep everything with `--authorize-all-destinations`. Requires an updated server with project access administration turned on.
- `auth login --sso --project-access` also allows the sign-in to change project access. Only an organization Admin signed in with their own account can; an API key never can.

## [0.26.1] - 2026-12-29

### Changed

- A member restricted to some projects is refused notifications and integrations, and policies and custom licences are read-only for them. A project write that the member's project role allows but that the CLI cannot carry now says so: project roles apply in the web console only in this version. These are server messages and need an updated server.
- `release sharing` help now says what the server has always required: a person signed in with OAuth who holds `projects:write` and `scans:write` on the project, not only an administrator.

## [0.26.0] - 2026-12-28

### Added

- `findings show` says when an elliptic-curve key has no size from the scanner and the size comes from its curve: `Key size: 192 bits, derived from the curve secp192r1 (the scanner reported none)`. `--format json` carries it as `derived_key_size`, apart from the size the scanner reported. Requires an updated server.

## [0.25.0] - 2026-12-28

### Added

- `findings resolve` records one decision on up to 1000 findings of a project, named by id or selected with `--purl`, `--purl-prefix`, `--path-glob` or `--min-not-a-match-probability`. It counts the selection first and shows the count and a sample. A selection by filter is pinned: the server decides only the findings that were counted and changes nothing if the set moved. On a terminal it asks before deciding; in scripts, CI or `--format json` it needs `--yes`, and `--dry-run` only counts. Requires an updated server. A decision named by id is recorded against each finding's own component for OSS and dependency verbs, so the component list and the SBOM reflect it; crypto and AI decisions stay on the file.
- `findings show` and `findings list` show the decision on a finding that is not open.

## [0.24.0] - 2026-12-28

### Added

- `project import` imports a connected repository and requests its first scan. `scan start` scans a project’s bound repository. Both require personal OAuth sign-in with `auth login --sso`.
- `scan config get` and `scan config update` read and change organization or project settings, including project auto-scan on merge. These commands require a server with the corresponding MCP tools.
- Administrators signed in with OAuth can inspect GitHub attachment alerts,
  explicitly choose formats and retry blocked tags with `release sharing`.
  Sharing is disabled by default and requires an updated server.

## [0.23.0] - 2026-12-28

### Added

- `auth applications list` shows this CLI’s SSO connection. `auth applications revoke <client-id>` ends only this session, preserving consent and other devices. Requires an updated server.

## [0.22.0] - 2026-12-28

### Added

- Download a frozen document with `export --release <tag>` and
  `--bom-format cyclonedx|spdx|cyclonedx-vex|openvex`. The CLI verifies
  its checksum and reports unchanged VEX revisions when available.
  Requires an updated server.

## [0.21.0] - 2026-12-28

### Added

- `findings reopen <id> --expected-version <version>` reopens a single finding. Use `findings reopen --bulk --project <project> <id> ...` to reopen selected OSS and inventory dependency findings.
- With an updated server, use `export --package supplier-assessment`
  with `--scan <id>` or `--release <tag>`
  to download SBOMs, VEX, vulnerability and license reports, and SHA-256 checksums.

## [0.20.1] - 2026-12-28

### Fixed

- Failed scans report invalid scan settings and unsupported SPDX versions through
  `error_code` and `error_message` on updated servers.

## [0.20.0] - 2026-12-28

### Added

- Fix pull request JSON includes a failure code and relevant path, package or diagnostic when available on an updated server. Text output keeps the original message.
- Compare the frozen inventories of two tags with `release compare <from> <to>`.
- Use `release create <tag>` to pin a Git commit and capture evidence. Check
  its status with `release get <tag>` or browse tags with `release list`.
  Requires an updated server.
- `export --include-finding-notes` creates a fresh CycloneDX or SPDX snapshot
  with all component notes, authors and dates. Requires `findings:read`.
  Default exports skip snapshots containing notes.
- `export list --include-finding-notes` includes annotated snapshots in
  project and organization history. By default, `--latest` and regular
  listings skip them. JSON rows report `include_finding_notes`.

### Changed

- The project snapshot list now excludes annotated exports by default, so
  older CLI versions also skip them when reusing an existing document.

### Fixed

- With an updated server, `findings facets` groups Google Vertex AI under `google`
  and reports `voyageai`, `nvidia` and `fireworks` as distinct AI vendors.

## [0.19.10] - 2026-12-28

### Fixed

- `auth logout` now asks the server to revoke the SSO session before deleting the local credential. Local logout still succeeds if the server is unreachable or does not support revocation.

## [0.19.9] - 2026-12-25

### Fixed

- `earnie vulnerabilities list` confirms a CVE when the project has several copies of the same code and only some have
  the fix. A fixed copy hid the vulnerable one. `copied_code.functions` keeps the state of each copy. Needs an updated
  server.

## [0.19.8] - 2026-12-25

### Changed

- `earnie findings` no longer calls cryptography in a C or C++ function `unreachable` when no known call reaches it
  but it may still run, through a function pointer for example: it is `unknown` with reason `unresolved_dispatch`.
  Needs an updated server.

### Fixed

- `copied_code` of `earnie vulnerabilities list` was missing for projects without C or C++ files. Needs an updated
  server.
- `reachability` of `earnie vulnerabilities list` was `not_analyzed` with reason `phase_failed` for projects with
  dependencies of six or more ecosystems. Needs an updated server.

## [0.19.7] - 2026-12-24

### Changed

- `copied_code` of `earnie vulnerabilities list` also covers Python, Java, JavaScript, TypeScript, Rust, Ruby and C#.
  Needs an updated server.
- `earnie vulnerabilities list` gives a reachability verdict to a CVE whose vulnerable code was copied into the project:
  reachable with the call path when an entry point of the project leads to it, else unknown with the reason. It said
  `not_analyzed`. Needs an updated server.

## [0.19.6] - 2026-12-24

### Changed

- `earnie vulnerabilities list` includes a CVE that no advisory lists for the version of the component when the copied
  code has its flaw. It names the project the code comes from when the component carries a copy of it, such as zlib
  inside a database: `copied_code.origin_purl` in the JSON output. Needs an updated server.

### Fixed

- `earnie licenses list` includes the components matched in files that did not change since an earlier scan. It listed
  only those in files the latest scan found changed. Needs an updated server.

## [0.19.5] - 2026-12-24

### Changed

- `earnie vulnerabilities list` says `vulnerable function not found` on a CVE of similar code when every copied file was
  compared with the fix and none has a function the fix changed. The CVE stays unconfirmed. The JSON output has it as
  `not_found` in `copied_code.state`. Needs an updated server.

## [0.19.4] - 2026-12-24

### Fixed

- The JSON output of a scan that read part of the codebase, such as the changes of a pull request, no longer says that
  it looks like a different codebase: `codebase_divergence` is null. Needs an updated server.

## [0.19.3] - 2026-12-24

### Changed

- `earnie vulnerabilities list` says what the code copied into the project has: the flaw of the CVE, its fix or part of
  it. A CVE whose vulnerable code was found is no longer unconfirmed, so it is counted and policies read it. The JSON
  output has the functions compared in `copied_code`. For C, C++ and Go. Needs an updated server.

## [0.19.2] - 2026-12-23

### Changed

- `earnie vulnerabilities list` marks the CVEs of a component that only snippet matches brought in as
  `unconfirmed: similar code` and leaves them out of the counts. `--status unconfirmed` lists them, and
  `earnie vulnerabilities decide` confirms or discards one. Needs an updated server.

### Fixed

- The component list keeps a CVE confirmed once the project has a statement about it, as the finding list does. Needs an
  updated server.

## [0.19.1] - 2026-12-23

### Changed

- `earnie vulnerabilities list` no longer lists the CVEs of a component whose code matches were all dismissed, unless a
  manifest or an imported SBOM also brings it. Reopening a match lists them again. Needs an updated server.

## [0.19.0] - 2026-12-23

### Added

- `earnie cra` works CRA Article 14 reporting from the terminal: `list` the report cases and the exposures that may be
  reportable, `show` a case, its draft packages and the text to paste into ENISA's platform, `decide` (confirm, dismiss,
  close, reopen), `answer` the report fields, set the `product` profile and record a `step` (a filed submission, a
  measure or a notice to users). CRA reporting is a preview: a server that does not have it answers `not_found`.
- `earnie policy baseline --import-batch <id>` proposes one policy baseline for every project of a bulk import, and
  `--apply` creates its policies once and has the import attach them to each project, those already created and those
  still to come. It takes the place of `--project` and needs an organization-wide key. Needs an updated server.
- `earnie policy baseline --new-project` proposes the policies a project should start with before it exists. Create the
  project, then apply the same answers to it. Needs an organization-wide key and an updated server.
- `earnie integrations list --provider bitbucket` and `earnie integrations connect bitbucket`
  now accept Bitbucket beside GitHub and GitLab.

### Changed

- `earnie fixes plan` lists an upgrade Earnie cannot write into a manifest under "Needs a person" and says why in
  its notes. It is no longer under "Ready to change" or "Change, then check", and `--group ready|check_first` no
  longer counts it. Needs an updated server.
- Project groups are a preview. `earnie group` answers `not_found` on an updated server unless its deployment turns on
  the `project-groups` preview.

## [0.18.0] - 2026-12-23

### Added

- `earnie scan ci` recognises Bitbucket Pipelines. A pull request scan diffs against its
  destination branch, so the step needs `clone: depth: full`; each release publishes a ready
  step as `bitbucket/earnie-scan.yml` in this repository.
- `earnie auth login --oidc` signs a Bitbucket Pipelines step in with the token the step passes
  in `EARNIE_ID_TOKEN`, against a trust rule of provider `bitbucket_pipelines`.
- A repository whose remote is on `bitbucket.org` is matched to its Earnie Project, like GitHub
  and GitLab remotes.

### Dependencies

- Updated `charm.land/bubbletea` to 2.4.1, `oapi-codegen/runtime` to 1.10.0, `tidwall/sjson` to 1.2.12,
  `tidwall/gjson` to 1.21.2 and `zalando/go-keyring` to 0.2.9. No behaviour change.

## [0.17.1] - 2026-12-23

### Fixed

- `earnie scan staged` and the pre-commit hook create a Self-check when the CLI is signed in with SSO. The server
  recorded them as Scans of the Project, and `earnie scan staged` stopped with `self_check_not_found`. Needs an updated
  server.

## [0.17.0] - 2026-12-22

### Added

- `earnie export missing [--project <id-or-slug>]` lists the completed scans no export was made from, newest first, in
  one Project or in every Project the key can read, and how many there are. `--limit` and `--cursor` page it. Prints one
  `export_missing` document under `--json`. It changes nothing and exits 0 whatever it finds. Needs `scans:read` and an
  updated server.
- `earnie group list` shows the organization's project groups, with how many projects each holds and how many have
  none. `earnie group create`, `rename` and `delete` change them, and `earnie project set-group <project> <group>`
  moves a project to a group, or out of its group with `--none`. The changes need `organization:write`, which no API
  key and no CLI sign-in holds yet: until then, change groups in the web app. Needs an updated server.
- `earnie project list` and `project show` report `group_id` in JSON for a project in a group.
- `earnie scan path`, `earnie scan diff` and `earnie scan ci` take `--version`, the version of your software the scan is
  of. `earnie scan set-version <scan-id> <version>` corrects it later and `--clear` removes it; the scan's audit trail
  keeps the version before the change. The GitHub Action and the GitLab component take the same value as `version`.
  `earnie scan status` and `earnie scan list` show it, as `version` in `--json`, null when the scan has none. Needs an
  updated server: an older one ignores `--version`, and the command warns about it.
- `earnie vulnerabilities list` and `earnie fixes plan` say `dev only` when only development dependencies reach the
  package. `earnie vulnerabilities provenance` now uses the same words instead of `development only`.
- `earnie vulnerabilities list` says how long the advisories with no decision have waited, in four ranges, and since when
  the oldest one waits (`waiting` under `--json`, null from a server that does not send it). Needs an updated server.
- `earnie vulnerabilities list --hide-dev` leaves those packages out. It needs an updated server; an older one lists
  them all.
- On updated servers, `earnie scan diff <scan-id>` lists the packages a scan added, removed, upgraded and downgraded
  since the previous completed scan of the same project on the same ref, or since the scan `--against <scan-id>` names.
  It uploads nothing and exits 0 whatever it finds. `--json` carries the answer in `dependency_diff`. Needs the
  `scans:read` permission. `earnie scan diff --base <ref>` still scans the files changed in Git.
- `earnie project history [--project <id-or-slug>] [--period 30d|90d|365d] [--interval day|week]`: how many findings
  appeared and went away per day or week, for each domain the key can see, in one Project or, without `--project`, in
  every active Project the key can read. Scans that changed what Earnie looks at (a first scan, a scanner turned on, a
  first full scan, other scan settings) are listed apart and their findings are not counted as new. A stretch nothing
  was measured in is null, never zero. Prints one `project_history` document under `--json`. Needs `scans:read` and an
  updated server.
- `earnie project history` also shows how many findings wait for a decision, by how long ago they were first seen, and
  the median days to a decision per severity over the period (`project_history.decision_timing` under `--json`).
- `earnie project actions [--project <id-or-slug>]`: how much each page of the console asks someone to do, in one Project
  or, without `--project`, in the organization: advisories with no decision, components to review, license blocks,
  approval requests, fixes ready to apply, blocked Projects and CRA report cases. The numbers are the ones the console
  shows beside its pages. `!` marks something that blocks or is late, and `unknown` (null under `--json`, never zero) a
  page the key cannot read or a Project never scanned. Prints one `project_actions` document under `--json`. Needs
  `scans:read` and an updated server.
- `earnie findings list|show --json` carry `first_seen_at`, when a scan first found the finding.
- `earnie findings list|export --top N`: the N open source code matches most likely to be genuine, most likely first.
  `--order likelihood_desc` ranks every match, and `--order` also takes `updated_desc` and `path_asc`. The ranking
  pages by cursor: `next_cursor` in `finding_list`, `--cursor` to continue, `--all` to follow. Needs an updated server;
  on an older one the command stops with `server_too_old`.
- `earnie findings show` prints how likely a match is to be genuine (0 to 100) and where that comes from: the whole
  file matched, or the snippet classifier read it. `--json` carries it as `match_likelihood` (`score`, `source`), and
  `findings export --file-format csv` adds `likelihood` and `likelihood_source` as the last two columns. A snippet the
  classifier has not read says `not scored`, has a null `score`, and comes last in the ranking.

## [0.16.5] - 2026-12-22

### Changed

- On updated servers, a module that only the Go toolchain names, and that no `go.mod` or `go.sum` of the project
  explains, is marked as a dev dependency, or is no longer listed when Go would refuse to build it. In a Go workspace
  nothing is left out for a missing content hash: those modules are marked as dev dependencies. SBOM exports still
  include the marked ones by default. No CLI change.

## [0.16.4] - 2026-12-22

### Changed

- On updated servers, a module that a Go project's `go.sum` holds and its `go.mod` does not list is marked as a dev
  dependency, or is no longer listed when `go.sum` has no content hash for it. `earnie vulnerabilities provenance`
  and `earnie vulnerabilities list --json` show the mark, and a policy that skips dev dependencies skips these too.
  SBOM exports still include them by default. No CLI change.

## [0.16.3] - 2026-12-22

### Changed

- On updated servers, a project scanned before vulnerability reachability was available gets its verdicts without a new
  scan, so the verdicts in `earnie vulnerabilities list --json` can fill in over hours after an upgrade. No CLI change.

## [0.16.2] - 2026-12-21

### Changed

- On updated servers, `earnie check`, `earnie findings` and `earnie fixes` no longer list the versions a Go project's
  `go.sum` holds only because Go looked at them while it selected versions. A Go project can show fewer dependency
  findings after its next scan. No CLI change.

## [0.16.1] - 2026-12-21

### Changed

- On updated servers, a package whose fix plan reads `not_run` (in `earnie fixes plan --json`) gets a Remediation
  Intelligence answer within hours, without a new scan or waiting for the daily refresh. The client model's description of
  `not_run` now says Earnie holds no SCANOSS answer for the package version yet. No CLI change.

## [0.16.0] - 2026-12-21

### Changed

- On updated servers, a scan or SBOM import that does not name its enrichments also runs `remediation`, as
  remediation is now one of the default enrichments. A server with no key for Remediation Intelligence skips the
  stage. No CLI change.

- Updated servers open a draft for `earnie fixes open-pr` when added package versions introduce advisory matches or the comparison is incomplete.

- On updated servers, `earnie fixes open-pr` checks the resolved versions before pushing. A mismatch fails the request. An incomplete dependency tree produces a draft with manual checks in the description.

- The CLI tests now build the binary with workspace mode disabled and can check fix plans without a Git remote.

### Added

- On updated servers, `earnie fixes plan` adds a Validation column when some package has one: the verdict
  (`verified`, `needs review` or `blocked`) of the latest validated patch on the plan's scan that changed the
  package, whoever asked for it. `--json` carries it as `validation` on each item, with its id, how many packages
  the patch changed, who asked and when it finished. A plan nobody validated prints as before.

- `earnie fixes validate` asks Earnie to check the fix patch of the chosen packages without opening a pull or
  merge request: choose them as `earnie fixes patch` does (`--package purl@version`, repeatable, or `--group`).
  The command sends the patch's scan and SHA-256, waits for the verdict and exits by it: `verified` 0,
  `blocked` 1 (with why), `needs_review` 2 (what did not resolve, skipped packages, added advisories), and 3
  with `validation_failed` when no verdict could be reached. `--scan-id` with `--patch-sha256` validates the exact
  patch you reviewed, and `earnie fixes patch` now prints both on stderr; `--no-wait` returns once it is queued and `--timeout` bounds the wait. It prints a request
  id (or takes `--request-id`) so a retry reads the same validation. Needs the `fixes:write` permission and a
  server with fix validation. `--json` carries it under `fix_validation`.
- `earnie fixes validation <id>` reads a validation's state and evidence, and `--wait` waits for its verdict.
- On updated servers, `earnie fixes patch` says on stderr when the patch cannot be validated there (its scan read no
  repository revision Earnie can check out, or no sandbox runs validations), and `--json` carries `patch_sha256` and
  `can_validate` in `fix_patch`.
- On updated servers, `earnie fixes patch` names the latest validation of that exact patch on stderr, whoever asked
  for it: its state, who requested it, when, and when it finished. `--json` carries it as `latest_validation` in
  `fix_patch`, and every fix validation now carries `requested_by` and `finished_at` (absent on validations recorded
  before the update). Older CLIs ignore these fields and keep working.
- Generated client models now include standalone fix validation requests and results.

- `earnie fixes patch` and `earnie fixes open-pr` now fix a package no manifest line declares, because
  another package brings it in: the patch pins its version in the manifest of its tree, in
  `dependencyManagement` of a `pom.xml` or in `overrides` of a `package.json` that has a
  `package-lock.json` beside it. `earnie fixes plan` shows `pin in <manifest>` under `Where` for such a
  package, and `earnie fixes patch` names each pin on stderr, since a pin changes the version every
  package of that tree gets. `--json` carries `kind`, `manifests` and `manifest_count` on a plan item's
  `patch`, and `pins` on `fix_patch`. Older CLIs ignore these fields and keep working.
- `earnie fixes open-pr --package purl@version` (repeatable) asks Earnie to open a pull request (GitHub) or
  merge request (GitLab) in the Project's repository with the fix plan's upgrades and the regenerated lockfiles; Earnie never merges
  it. The command records the request and returns: the request opens in the background. It prints a
  request id (or takes `--request-id`) so a retry is applied once, names the packages another unfinished
  pull request already holds, and explains in plain words when the Project cannot get one (no repository
  connection, an unsupported provider, a connection that cannot write) or no package can be written into
  a manifest. Needs the `fixes:write` permission. `--json` carries the request under `fix_pull_request`.
- `earnie fixes prs` lists the pull or merge requests Earnie was asked to open for the Project: state,
  packages, number (`#N` on GitHub, `!N` on GitLab) and link, why one failed, what happened to each lockfile, and whether one can be opened now.
  `--json` carries the answer under `fix_pull_requests`.
- `earnie fixes patch` writes the fix plan's upgrades into the manifests of the Project's scanned source
  (`package.json`, `requirements.txt`, `pom.xml`, `go.mod`) and prints one git diff on stdout, so
  `earnie fixes patch --group ready | git apply` applies it in a checkout. Pick packages with
  `--package purl@version` (repeatable) or a plan group with `--group ready|check_first|not_assessed`.
  Packages it cannot change and the lockfile each edited manifest still needs refreshed are listed on
  stderr; the exit status is 1 when nothing could be written. `--json` carries the patch under `fix_patch`.
- `earnie fixes plan` prints each package's first declaring manifest (`Where`, as `path:line`) and the
  strongest verdict your policies give it today (`Policy`), under a header row in each group. `--json`
  carries `declared_in`, `policy` and `patch` on each item. Older CLIs ignore these fields and keep working.
- The API client models read `purls` and `component_count` on each row of the findings files listing:
  the component purls of the file's findings and how many there are. Older CLIs ignore these fields and
  keep working.
- The API client models read the upstream license and copyright evidence of a scanned component,
  and `content_scope`, which says whether a sample's content is its whole file or only its range.
  Older CLIs ignore these fields and keep working.
- The client models read MCP servers found in code: `name` and `transport` are now optional, and
  `role`, `command`, `placeholder` and `expressions` are new. Older CLIs read an unnamed server as
  an empty name and keep working.
- The client models read the route of a `prompt_flow` AI usage finding (`flow`, `flow_truncated`,
  `source`, `sink`) and its `cwe_primary`. Older CLIs ignore these fields and keep working.
- The API client models read `source_fallback` on a component's Remediation answer: set when SCANOSS
  had no answer for the source repository a code match names and scored the package published from it
  (`served_purl`, `message`). No command prints it yet.
- `earnie vulnerabilities list` prints a RELATION column: `direct`, or `transitive (N)` with the depth
  of the shortest path, as the dependency graph of the Project's source scan places the package; the
  cell is empty when the graph does not name it. `--relation direct|transitive` keeps only those rows,
  and `--json` carries each row's `dependency` (relation, depth, dev, the direct dependencies it
  arrives through). Older CLIs ignore the field and keep working.
- `earnie vulnerabilities provenance --item <purl>@<version>#<CVE>` says why one vulnerability row is in the
  Project and where to act on it: its origins, how the dependency graph places it, the scanned files it
  matched (whole file or snippet, with the match percent and the matched lines) and the manifests that
  declare it, with the line. `--json` carries the API's document. Needs the `findings:read` permission.
  The client models read the new `kind`, `match_percent` and `declared_in` fields; older CLIs ignore them.
- `earnie fixes plan` says what to change in each vulnerable package of the Project: one recommendation per
  package from SCANOSS Remediation Intelligence and the advisories, with the open advisories it clears, what
  to check before merging and the group it belongs to (ready to change, change then check, needs a person,
  not assessed, no change needed). `--purl` and `--version` narrow it to one package. `--json` carries the
  plan under `fix_plan`. Read-only; needs the `findings:read` permission.
- `earnie licenses list` measures each license against the Project's distribution license, when it has one:
  it marks an incompatible license `(incompatible)` and ends with the count of components incompatible with it.
  `--format json` carries `distribution_license`, `osadl_incompatible` and each license's `osadl_verdict`.

### Changed

- On servers with vulnerability reachability enabled, OSS folder scans can request Go dependency
  sources and `vendor/modules.txt` beside a `go.mod`. Exclusions still apply and `*_test.go` is
  omitted from these additional files. Existing clients follow the server’s upload plan.

- The CLI and its container image build with Go 1.27.5 (was 1.27.4), which fixes GO-2026-7052,
  GO-2026-7051, GO-2026-7049, GO-2026-7039, GO-2026-7038 and GO-2026-7037 in the standard library.
  No behaviour change.

### Fixed

- Downloadable binaries now use the same Go dependencies as the CLI container, even when the server workspace overrides a dependency.

## [0.15.0] - 2026-12-11

### Added

- `earnie custom-licenses list|show|create|update|archive|restore` manages the organization's custom
  license catalogue (`LicenseRef-*` ids): `show` prints a license's text, `create` and `update` read it
  from `--text-file <path>` or `-` for standard input, and `update --url ""` removes the link. Reading
  needs `scans:read`; changing needs `scanconfig:write` on a key that is not restricted to projects.
- `earnie licenses list` prints a Project's components with their licenses and the component id, and
  `earnie licenses conclude --component <id|purl@version> <spdx-id|LicenseRef-...>` concludes a
  component's license (`--clear` removes it). A `LicenseRef-*` that is archived or not in the catalogue
  exits 8 with `custom_license_unavailable`. Concluding needs `findings:write`; a purl also needs
  `scans:read` to find the id.

## [0.14.0] - 2026-12-11

### Added

- `earnie policy baseline --distribution <internal|saas|on_prem|library>` proposes the policies a Project should start with, each
  tried on the Project's latest findings (what it would block, warn on or ask approval for, and whether the Project already has
  an equivalent enabled policy), and lists the templates it left out with a reason. `--framework <slug>` adds a regulatory set.
  `--apply` creates the proposal's policies enabled and attached, reusing equivalent ones; `--exclude <key>` leaves a member out.
  `--format json` prints the `policy_baseline` document. Needs `policies:read` and `findings:read`, and `policies:write` with `--apply`.
  Servers without the baseline routes answer as a server that is too old.

### Changed

- The API client models read the organization's custom license catalogue (`/v1/custom-licenses`):
  each license's `LicenseRef-*` id, name, link, category, whether it is copyleft, who wrote it and
  whether it is archived, and its text on a single read. No command lists or sends them yet.
- The API client models read the vulnerability list's `group=component` mode: the `group` parameter and
  the `groups` it returns (each component version's advisory count, worst severity, reachable count and
  the version that fixes every advisory). The `earnie_list_vulnerabilities` MCP tool takes `group` too.
  No command sends it yet.
- The API client models read a project's distribution license (`/v1/projects/{projectId}/distribution-license`)
  and the OSADL compatibility lists and verdict on a license of the Licenses rail. No command prints them yet.
- The API client models read the new crypto finding fields: each classification profile's verdict
  (`classifications`), the curve Earnie derives from an algorithm name (`derived_elliptic_curve`), the
  named DH group (`dh_group`) and the PQC dataset release that judged them. No command prints them yet.
- The API client models read vulnerability reachability, on deployments that turn it on: each
  vulnerability row's verdict (`reachability`), the list's `counts_by_reachability`, and the
  `reachability` list parameter and the `reachability` sort key. No command prints or sends them yet.
- The API client models read each vulnerability reachability call chain's evidence, on scans whose
  analysis gave it: the chain's `root_kind`, and on each frame the outgoing call's line, arguments and
  the advisory's conditions judged on it (`call_site_line`, `parameters`, `argument_expression`,
  `resolved_value`, `conditions`), and the source around it (`excerpt`, or `excerpt_unavailable`). No
  command prints them yet.
- The API client models read the vulnerability list's `reachability_summary` (each verdict split by
  severity and status, and the rows without a verdict by why) and the `pending` value of the list's
  `status` filter (not decided or under investigation). No command prints or sends them yet.
- The API client models read a reachability analysis still in progress: the `pending` reason with the
  job `attempt` on each verdict, and the summary's `pending_attempt`. No command prints them yet.
- A vulnerability row now carries `summary`, the advisory's short description, on the list endpoint and in
  the `earnie_list_vulnerabilities` MCP tool. It is absent when no advisory source gave one.
- The API client models the vulnerabilities list's `sort` (`cve`, `component`, `severity`, `epss`,
  `updated`) and `dir` (`asc`, `desc`) parameters. No command passes them yet.

## [0.13.1] - 2026-12-04

### Fixed

- `earnie mcp setup`, `earnie mcp uninstall` and `earnie mcp doctor` follow `CLAUDE_CONFIG_DIR` and
  `CODEX_HOME`, as Claude Code and Codex do. With `CLAUDE_CONFIG_DIR` set, the MCP server goes into
  `$CLAUDE_CONFIG_DIR/.claude.json` and the user-level hooks into `$CLAUDE_CONFIG_DIR/settings.json`,
  not `~/.claude.json` and `~/.claude/settings.json`, which that Claude Code never reads; with
  `CODEX_HOME` set, `config.toml` and `hooks.json` go into it instead of `~/.codex`. Doctor names the
  directory it inspected and the variable that chose it (`user_directory` in `--json`). Detection also
  finds a Claude Code or Codex configured only there. Run `earnie mcp setup` again after updating.
- An earlier CLI wrote `~/.claude.json`, `~/.claude/settings.json` and `~/.codex` even with those
  variables set, so that Earnie entry can still hold your API key. `earnie mcp uninstall --global` now
  removes Earnie's entry and hooks from those home files as well (never another server), and lists each
  file it cleaned. `earnie mcp doctor` reports such an entry as a problem (`legacy` in `--json`) without
  printing the key, and `earnie mcp setup` warns about it and leaves it in place, since a client started
  without the variable still reads it. To remove it, run `earnie mcp uninstall --global` and then
  `earnie mcp setup --global` again.

## [0.13.0] - 2026-12-04

### Added

- The bulk import routes take a list of repositories (`repositories`, exclusive with `name_pattern`)
  and one scan choice for the whole batch (`scanners`, `enrichments`, `fetch_lfs_models`), applied
  to each repository's first scan. A named repository the connection does not list is recorded as
  failed with `repo_not_accessible`. The CLI's generated client carries the new request fields; this
  is a server change, so no new CLI release is needed to use it.
- The generated client's `bulk-resolve-preview` models carry the new `finding_ids` request field and
  the `alternative_count`, `alternative_components` and `alternatives` response fields: a preview of
  `confirm_match` lists the other candidates of the same files that the confirmation also resolves.
  No CLI command uses them, so no new CLI release is needed.

### Changed

- `earnie mcp doctor` now also reports the user-level hooks (`~/.claude/settings.json`,
  `~/.codex/hooks.json`) without `--global`. On an install that predates them, or after
  `--no-hooks`, it warns that agent sessions get no Earnie project and names
  `earnie mcp setup --client <client> --global --hooks`. The warning does not change the exit code.
- `earnie mcp setup` is global by default: run it once and every Claude Code or Codex session, in
  any folder, worktree or repository, knows its Earnie project and policies. It writes the
  user-level MCP server entry and project-less user-level hooks (`~/.claude/settings.json`,
  `~/.codex/hooks.json`); nothing goes into the repository. At session start the hook finds the
  checkout's project (`--project`, a committed Earnie policy block, then the Git remote matched to
  exactly one project you can see) and gives the agent one line naming the project to pass to
  every Earnie tool, followed by the project's policy rules. For these hooks `EARNIE_PROJECT` only
  breaks a tie: it picks the project when the Git remote matches several. It never binds a
  checkout on its own and never overrides a committed block or a remote that matches one project,
  so an `EARNIE_PROJECT` exported in your shell profile never sends a repository's session context
  or changes to another project; when it disagrees, the session start says
  `EARNIE_PROJECT=x ignored: this checkout is the Earnie project y` on stderr. `earnie mcp review`,
  which you run yourself, still uses it first, anywhere. Hooks committed with `--repo` pin their
  project. A checkout that matches no project, or several without `EARNIE_PROJECT`, gets nothing
  and the session is never blocked;
  that answer is remembered for an hour, so a session start in an unrelated repository asks the
  server at most once an hour.
  The end-of-turn review resolves the project the same way and stays silent outside a bound
  checkout. Setup installs the user-level hooks the first time it configures a client; a later
  plain `earnie mcp setup` keeps them on or off as they are, so `--no-hooks` lasts until
  `--hooks`. An install from an earlier release keeps no user-level hooks, and
  `earnie mcp doctor --global` points to `earnie mcp setup --hooks`.
  **Breaking:** committing a project's policy block and hooks into a repository now needs
  `earnie mcp setup --repo` (or `--project <id>`); plain `earnie mcp setup` no longer writes
  `CLAUDE.md`, `AGENTS.md` or repository hooks. `earnie mcp uninstall` follows the same rule:
  plain removes the user-level entries and hooks, `--repo` removes the repository's. Cursor keeps
  repository hooks only. Codex asks you to trust the new hooks with `/hooks`.
- `earnie vulnerabilities list` marks a CVE on a component whose version could not be resolved
  (a version range with no lockfile) as `unconfirmed: version unresolved`. The CVE was matched on
  the package name alone and may not apply, so the `Counts` line leaves it out and a new
  `Unconfirmed` line counts it. The JSON document carries `version_unresolved` on each row and
  `unconfirmed` beside `counts`. `--status unconfirmed` lists only those CVEs, and the five
  statuses leave them out.
- `earnie vulnerabilities list` also marks a CVE as `unconfirmed: likely past its fix` when
  every source that reports it lists a fixed version and the component's version is at or past
  every one of them, on the release line of the highest one (its fields up to the first non-zero
  one: 2 for 2.20.0, 0.3 for 0.3.1), such as requests 2.34.2 for a CVE fixed in 2.20.0. A source
  with no fix, or a newer release line (3.2 past a fix in 1.5, 0.6.0 past a fix in 0.3.1), keeps
  the CVE confirmed. Only purely numeric versions compare. Like a
  version-unresolved CVE, it is counted on the `Unconfirmed` line, not in `Counts`, and
  `--status unconfirmed` lists it. The JSON document carries `past_fixed_version` on each row. The
  server decides it, so the counts and the `--status` filter change without a new CLI release; the
  row label needs one.

### Fixed

- The user-level session-start hook binds a checkout whose `CLAUDE.md` is a symbolic link to
  `AGENTS.md`. It used to stop at the link and leave the session with no Earnie project; it now
  skips a file it may not read and goes on to the next instructions file and the Git remote.
- `earnie scan` no longer answers `Gate: error` ("the evidence it reads is missing") on every scan of a server
  that runs Remediation Intelligence with a SCANOSS API key that does not include it, or against a SCANOSS API
  that does not serve it. A policy that reads only Remediation Intelligence fields, such as
  `block-malware-components`, now reports `not_applicable` and does not decide the gate, and the scan's
  `remediation` stage reads `skipped` with the reason. An outage of the API still fails the gate closed. This is a
  server change; no new CLI release is needed.

## [0.12.0] - 2026-11-30

### Added

- The `earnie_bulk_triage` MCP tool resolves up to 1000 findings of one project with one decision
  and reason in a single call, for example every snippet match of the project's own repository
  marked original. It is all or nothing and names the finding that stopped it; `dry_run` reports
  how many it would resolve and changes nothing. Needs a key with `findings:write`, like
  `earnie_triage_finding`. Comes from the server: no CLI release is needed to use it.

### Changed

- `earnie policy try` and `earnie policy list` report a policy over the findings of its domain only:
  an `oss` policy runs on OSS and dependency findings, a `crypto` policy on crypto findings, an `ai`
  policy on AI findings. A draft that matched a crypto or AI finding through its package's licence or
  vulnerability no longer counts it. This is a server change; no new CLI release is needed.

### Fixed

- `earnie scan path` no longer stalls at "Receiving files" with `502 Bad Gateway [ingest_stalled]`
  on a folder with several large files, such as AI model weights. A file larger than 16 MiB now
  uploads on its own, with no other upload running beside it; smaller files still upload four
  batches at a time.

## [0.11.0] - 2026-11-25

### Added

- `earnie auth login --sso --device` signs you in on a machine with no browser (a CI runner, an
  SSH session, a container): the CLI prints a URL and an 8-character code, you open the URL on
  any device, sign in, type the code and allow, and the CLI stores the same self-renewing sign-in
  as the browser flow. `--sso` does this on its own when it cannot open a browser (no `DISPLAY` or
  `WAYLAND_DISPLAY` on Linux, an SSH session, or a browser that fails to start). The code expires
  in 10 minutes; a denial exits 4 and an expired code exits 7. Needs a server that offers the
  device grant; on an older one, `--sso` without a browser prints the sign-in URL instead.
- The CLI now registers its SSO client for both sign-ins. A sign-in reusing a client registered
  by 0.10.0 registers once more the first time it signs in with a code.

### Changed

- When a deployment offers no SSO sign-in, `earnie auth login --sso` and `earnie mcp setup` now say
  that an Admin turns it on in Settings > Single sign-on: it is an organization setting, no longer
  an environment variable of the server.
- A command whose SSO sign-in has ended, was revoked, or whose deployment turned sign-in off now
  exits 4 with `sso_sign_in_ended` and says to run `earnie auth login --sso` (or where an Admin
  turns sign-in on), instead of a bare `HTTP 401 invalid_token`.

## [0.10.0] - 2026-11-24

### Added

- `earnie auth login --sso` signs you in through your organization's SSO in the browser, with no
  API key: the CLI registers itself with Earnie (once: a later sign-in within 25 days reuses that registration and skips the consent page), opens the browser (`--no-browser` prints the
  URL instead), and stores a sign-in that renews itself, in every command and in the MCP review
  hooks, until it ends after 7 days or is revoked. `EARNIE_API_KEY` still wins over it, and a key
  login replaces it. Needs a server with MCP sign-in enabled (`MCP_OAUTH_ENABLED`) that accepts
  the CLI's sign-in on the REST API.
- `earnie auth logout` forgets the sign-in or the API key stored for the API URL.
- `earnie mcp setup` writes Claude Code, Cursor, VS Code and Codex without an `Authorization`
  header when the deployment offers MCP sign-in, so each client signs you in through SSO itself.
  `--api-key` writes the stored key as before. `earnie mcp doctor` reports such an entry as
  signing in through SSO, and `earnie auth login` with a key no longer writes the key into it.
- `earnie export --package everything` writes every file of the scan as one ZIP: CycloneDX
  and SPDX, both VEX documents, SARIF, the CRA SBOM annex, the export-control report, the
  notice file and the Compliance report as HTML, PDF, CSV and XLSX, each as far as your
  modules allow, with a `README.txt` that lists the files and what was left out. Needs a server
  that offers the `everything` package (`earnie packages` lists it).
- Reports downloaded with `earnie export` (`report-csv`, `report-xlsx`, `report-html`,
  `report-pdf`) carry a Files table when the server has it: one row per matched file per
  component, with its match type, matched percentage, lines and matched open source file. The
  server builds the report, so the current CLI already receives it; only the generated
  client's format descriptions changed.
- `earnie findings note add <finding-id> --text "..."` adds an analysis note to a finding, and
  `earnie findings note list <finding-id>` lists them, newest first. A note is free text of 1 to
  4000 characters that changes nothing about the finding and stays with it across rescans. Each
  `add` sends a fresh request id; repeat it with `--request-id` and the same text after a lost
  answer and the note is not added twice. `--format json` prints a `finding_note_add` or
  `finding_notes` document. `add` needs the `findings:write` permission and `list` `findings:read`.
  They need a server that has the notes routes.
- `earnie findings show` prints a finding's notes, and its `--format json` document gains
  `finding_notes` when the finding has some.
- `earnie findings export --file-format csv` gains a last column, `latest_note`, with the newest
  note's text. The earlier columns keep their place.

### Changed

- Dependency updates: bubbletea 2.1.2, lipgloss 2.1.1, sjson 1.2.11, gjson 1.20.5, yaml 3.0.6,
  and a newer `golang:1.27.4-alpine` base image for the CLI container. No behaviour change.

## [0.9.0] - 2026-11-23

### Added

- `earnie auth login --oidc` signs a CI job in without a stored key. It exchanges the job's
  OIDC token (GitHub Actions with `id-token: write`, GitLab CI through an `id_tokens` entry, or
  any variable named by `--oidc-token-env`) for a short-lived key held by a service account and
  stores it where `--api-key-stdin` does. `--oidc-audience` overrides the audience, which
  defaults to the API URL without a trailing slash. `--format json` prints an `oidc_login`
  document (service account, `key_id`, `expires_at`, `trust_rule_id`, platform), never the key.
  A refused token exits 4, a disabled exchange 5, an unreachable issuer or a rate limit 6, and
  a missing token or wrong flag 8, each with the fix in the message. When a later command meets
  the expired key it says to run `earnie auth login --oidc` again; on GitHub Actions it signs in
  again once by itself. The generated client gains `POST /v1/auth/token-exchange`. Needs a
  server with CI token exchange.
- The GitHub Action signs in with OIDC when `api-key` is empty and the job has
  `id-token: write` (inputs `oidc` and `oidc-audience`; `api-key` is no longer required). The
  GitLab template takes an `oidc` input that uses the job's `EARNIE_ID_TOKEN` and falls back to
  `EARNIE_API_KEY`.

## [0.8.0] - 2026-11-20

### Added

- `earnie findings list` and `export` take more filters: `--severity critical,high`, `--facet
  <path>:<value>` (repeatable; any path the policies read, such as `license.spdx_id`,
  `crypto.mode` or `ai.vendor`), `--new-in-scan <scan-id>` (only what a pull request scan
  introduced), `--source direct|dependency` for crypto, and `--full` for the whole evidence.
  `earnie findings facets` lists the paths and values the findings carry, with counts
  (`--field`, `--search`, `--limit`), in a `finding_facets` document under `--json`. An
  unknown facet path names `earnie findings facets`. The generated client gains
  `GET /v1/findings/facets` and the `facet`, `scan_only` and `evidence_source` filters.
- `earnie findings list|show|export`: read a Project's findings without the console. `list`
  pages with `--limit`/`--offset` (`next_offset` in the document) or reads every page with
  `--all`, filtered by `--state`, `--domain`, `--scan`, `--purl` and `--path`. `show <id>`
  prints one finding with its evidence fields (`--scan` reads it as a pull request scan saw it).
  `export --output <file> [--file-format json|csv]` streams every matching finding into a
  file and replaces it only once complete. Each prints one `finding_list`, `finding` or
  `finding_export` document under `--json`; `consistent: false` there (and a warning on
  stderr) means findings changed between pages and some may be missing. Needs `findings:read`.
- `earnie project list|show|create|update`: script Projects without the console. `list` prints
  the Projects the key can read (`--include-archived` adds archived ones), `show <id-or-slug>`
  one Project, `create --name --slug [--description]` a new one and `update <id-or-slug>
  [--name] [--description]` renames it. Each prints one `project_list` or `project_detail`
  document under `--json`. `create --if-not-exists` exits 0 with the existing Project
  (`created: false`) when a live Project has the slug, so a script can run it again; an
  archived one still exits 8 and says to restore it. A conflict says whether the name or the
  slug is taken. An unknown slug
  names the nearest slugs the key can read, on `project show|update` and on any command's
  `--project` or `EARNIE_PROJECT`. Reading needs `projects:read`, writing `projects:write`. The
  generated client gains `POST /v1/projects` and `PATCH /v1/projects/{projectId}`.
- `earnie policy` can now write policies, so a person or a coding agent authors one from the
  terminal: `fields` (the fields a rule can read, each with `cel_path`, the path to write in an
  expression, a description and an example; `--domain oss|crypto|ai`; `fields values <path>`
  searches a field's legal values), `templates` (the built-in templates and regulatory sets),
  `check <file|->` (every problem a save would meet at once, with the fix; exits 8
  `policy_check_failed` when a save would be refused), `try <file|->` (what a draft would do on
  the Project's findings, nothing saved), `create [file|-]` (or `--from-template <slug> --set
  key=value`; created enabled; `--attach`; sends an `Idempotency-Key` that is printed, reuse it
  with `--idempotency-key` after a lost response; a repeat reports `already_exists`), `update <file|->` (only the members the file
  names change, conditional on `revision` from the file or `--revision`) and `delete <id|slug>
  --revision <r>`. A policy file is YAML or JSON, a path or `-` for standard input. Every command
  takes `--format json` and the v1 envelope gains `policy_fields`, `policy_field_values`,
  `policy_templates`, `policy_saved`, `policy_deleted`, `policy_try` and `policy_check`. Nothing
  prompts unless standard input is a terminal: `delete` without `--yes` and without a terminal
  exits 8 `confirmation_required`. A refusal names the fix (the nearest field path, the missing
  `has()` guard, the scope the key lacks). Needs a server with `POST /v1/policies:check` and the
  `cel_path` member of `GET /v1/policies/fields`; `check` on an older server exits 8
  `server_too_old`, and `fields` reports `cel_path` null rather than guess one.
  `earnie policy push` (policy as code from git) is not part of this.
- `earnie export --bom-format sarif` downloads the Project's findings as a SARIF 2.1.0 log
  (`earnie-<project>.sarif`), the file GitHub code scanning, GitLab, Azure DevOps and
  DefectDojo ingest. Each open vulnerability of a component, and each sighting of a
  quantum-vulnerable cryptographic asset when you add `--include oss,crypto`, is a result
  located at the file it was found in. The rest of the crypto inventory stays in the CBOM
  (`--preset cbom`). A finding the scan cannot place in a file is left out and counted in the
  log, and so is anything past 25,000 results, the most GitHub code scanning accepts in one
  run: the most severe are kept. Needs a server that supports the format.
- `earnie export -o` is short for `--output`, and `-o -` writes the document alone to stdout
  with the command's report (human or `--json`) on stderr, so it can be piped:
  `earnie export --project billing --bom-format sarif -o - | jq '.runs[0].results | length'`.
  With `--format json`, stderr then holds the JSON report and nothing else; the report's
  `stale_regenerated` says when a stale snapshot was replaced. `earnie export --help` shows
  examples.
- `earnie vulnerabilities import <file>` imports an OpenVEX 0.2 or CycloneDX 1.4-1.7 VEX
  document (or a CycloneDX BOM's vulnerability analysis) as statements on the Project.
  `--dry-run` lists what each entry would do and writes nothing; `--replace-existing`
  replaces statements that say something else with a new revision. It needs a server with
  the `:import` endpoint; an older one answers `server_too_old`.
- The statements `earnie vulnerabilities list` and `decide` print under `--format json` now
  carry `source` (`decision` or `vex_import`) and, for an import, `source_document`. Against
  an older server `source` is empty.
- `earnie check` and the review hook now say when a submitted manifest could not be
  evaluated (it failed to parse, or no dependency could be read from it, as with a
  fragment of changed lines). A pass beside such a manifest is not a clearance of it.
  Older CLI versions keep working; they just do not print the new line.

### Changed

- The generated API client knows the `agent_rule_changed` notification kind. No behaviour
  change in the CLI.
- The generated client's import and connect-repository requests gain an optional `ref`, the
  branch, tag or commit the first scan reads. It is additive and the CLI does not send it yet.
- The generated client gains `include_transitive_dependencies`: an optional boolean on the
  SBOM generate request (default true) and a required one on a snapshot, which records whether
  the export lists the packages only another package pulls in. The CLI has no flag for it yet,
  so a CLI export keeps listing them. Additive; older versions keep working.
- The generated client gains `scan_completed` in the notification kind enum. It is a kind
  of the `policy` class that a rule must name to take effect, so `earnie notifications rules
  create --kind scan_completed` sends a webhook, Slack or Teams channel one message when a
  scan completes. The CLI itself does not change.
- The generated client gains three optional fields on an identified AI model's evidence
  (`verdict_class`, `calibration_quality_reason` and a `provenance` block naming the host to
  trust for the weights) and an optional `bias_source` on a model's enrichment. All are
  additive and the CLI does not use them yet.
- The generated client gains the crypto migration priority override of ADR 0105: a
  `migration_override` on a finding read, `GET` and `POST /v1/findings/{findingId}/migration-override`,
  and an optional `deferred` count on the migration summaries. All are additive and the CLI
  does not use them yet.
- The components list (`GET /v1/findings/components`) narrows a component's counts to the
  selected domains when the request carries a `finding.domain` facet, and the generated
  client's description of `facet` now says so. The CLI sends no facet there, so its output
  does not change.
- Snippet classification is generally available on the server. A scan the CLI submits
  without an explicit enrichment list now scores its OSS snippet matches too, and the
  findings the CLI prints carry the score. The CLI itself does not change; older versions
  keep working.
- The generated client's description of an SBOM import's default `enrichments` now says
  `["vulnerabilities","licenses"]`, as the server does. An imported document has no source
  files, so snippet classification does not run by default. Behaviour is unchanged.
- The crypto triage verbs `confirm_usage` and `accepted_risk` are retired on the server.
  Resolving a finding with either now answers `422` with the error code
  `reason_retired`, and the message names the replacement: a Policy Approval to let a real
  cryptographic finding through the gate, or `false_positive` (shown as "Wrong detection")
  when the detection is not cryptography. The `earnie_triage_finding` MCP tool no longer
  lists them in its `decision` enum. Past resolutions keep both slugs, their labels and
  their gate effect. The generated client's descriptions of the triage reasons and of the
  crypto rollup's `triaged.confirmed_usage` and `triaged.accepted_risk` counts, which no
  longer grow, say so. The CLI itself does not change.
- The AI triage verbs `confirm_ai_usage`, `approve_ai_usage`, `approve_model` and
  `reject_model` are retired on the server (ADR 0106). Resolving a finding with one now
  answers `422` with the error code `reason_retired`, and the message names the
  replacement: a Policy Approval to let a real AI usage or model through the gate, nothing
  for a real detection (it stays open), or `not_ai_usage` (shown as "Wrong detection") or
  `wrong_identification` when the detection is wrong. The `earnie_triage_finding` MCP tool
  no longer lists them in its `decision` enum. Past resolutions keep the slugs, their
  labels and their gate effect. The generated client's descriptions of the triage reasons
  say so. The CLI itself does not change.
- The generated API client knows the Cryptography overview's post-quantum migration
  counts (assets per priority `P1`-`P3` and the closest deadline) and the priority of each
  Needs attention row. No behaviour change in the CLI.
- `earnie scan path`, `scan diff`, `scan ci` and `scan staged` upload a project's source
  faster. The CLI reads the upload cursor once to start and once to finish instead of after
  every batch (for a 50,000-file tree that cursor came to 2.6 GiB, more than the source
  itself), sends batches of up to 1,024 files and 16 MiB, the window model uploads already
  use, keeps up to four in flight, and asks again for a keep set the server is still
  computing after 100 ms instead of a second. Against a server that advertises it, each
  batch also goes gzip-compressed, about a third of the bytes for code. An older server
  gets uncompressed batches, and a server that turns a compressed batch away gets the rest
  uncompressed. Measured against a local API, a 50,000-file tree (716 MiB) now uploads in
  about 7 s instead of 30 s, with 30 ms per request in about 7 s instead of 78 s, and over
  a 100 Mbit/s link in about 22 s instead of four minutes. Peak memory is unchanged.
  Older servers keep working with this CLI; the gzip saving needs a server with this
  release.
- The generated API client's descriptions of `include_dev_dependencies` now say that the
  manifest, as well as the lockfile, marks a dependency as dev. No behaviour change in the CLI.
- The generated API client knows the `new_vulnerability` notification kind. No behaviour
  change in the CLI.
- The generated API client knows the `remediation` enrichment key. No behaviour change in
  the CLI.
- The generated API client knows the `hybrid` post-quantum status and the `hybrid` count in
  post-quantum status rollups. No behaviour change in the CLI.
- The generated API client knows the post-quantum `migration` summary on crypto algorithm
  and library rows, and the `migration` path on crypto finding evidence. No behaviour
  change in the CLI.
- The generated API client knows the post-quantum migration priority (`P1`-`P3`) on crypto
  finding evidence and in the migration summaries. No behaviour change in the CLI.
- The generated API client's finding and component `remediation` has a new shape: an `outcome`, `scored_at`, and for a scored answer the
  band, what limits it, any hard stop, the advisory findings and the ranked actions. The
  old `coverage`, `priority`, `action`, `signals` and `confidence` fields are gone. No
  behaviour change in the CLI.

### Fixed

- Under `--json` (or `--format json`), a command given the wrong number of arguments, such
  as `earnie scan wait` with no scan id or `earnie scan list extra`, now prints the JSON
  envelope with `error.code` `invalid_arguments` on stdout and nothing on stderr. It still
  exits 8. Before, stdout was empty and the error was plain text on stderr. Without
  `--json` nothing changes. This includes `earnie integrations list|verify|connect` and
  `earnie hook install`, whose other errors are still plain text on stderr under `--json`.
- Server side, no new CLI needed: a scan that asks for a scanner the deployment does not
  provide (AI provenance on a server without the AI scanner, for example) now runs the
  scanners it can and completes degraded, with the missing scanner recorded as failed. The
  CLI then exits with the gate's code instead of 3 (`scan_failed`). A scan whose every scanner
  is unavailable still fails.
- Server side, no new CLI needed: a scan reads its settings only from the
  `scanoss.json` (or legacy `settings.json`) at the repository root. A file of
  that name in a subfolder, such as VS Code's `.vscode/settings.json`, was
  taken as the scan settings and failed the scan when it held `//` comments.

### Dependencies

- Updated `spf13/pflag` to 1.1.0, `tidwall/sjson` to 1.2.6 and `tidwall/gjson` to 1.20.0.
  No behaviour change. The server's `go-chi/chi` is already at 5.4.0, past the
  `middleware.RealIP` advisory (GHSA-3fxj-6jh8-hvhx); the CLI does not use chi.

## [0.7.0] - 2026-11-04

### Added

- `earnie check <path>...` checks local files and folders once, in a Git
  repository or not. It runs a Self-check, so it records no findings and never
  changes the Project's posture, and it prints everything the scanners found,
  path by path, even when no policy fired: kind, component, match type and
  percentage, your lines against the open source lines, licence and CVE count.
  Then the verdict, the violations with the detections that fired them, the
  policies not evaluated, the scanners that did not run with their reason, and
  the Self-check link. `--json` adds a `check` member to the schema version 1
  envelope. Exits 0, 1 or 2 from the verdict, 3 on failure, 7 on `--timeout`,
  130 when you interrupt it (Ctrl-C or SIGTERM), 8 on a usage error. A file
  you name is checked even when the Project's Scan Configuration, a
  `scanoss.json` or a `.gitignore` would skip it; Earnie's built-in exclusions
  (folders such as `node_modules` and `vendor`, hidden files and folders such
  as `.github`, lock files, documentation and data files, model weights, empty
  files) still apply, and each named file they keep from matching prints as a
  `Not matched:` line with the reason (`files.named_skipped` in JSON). Files
  inside a folder you name follow every exclusion. Needs a new CLI release and
  a server that supports `named_paths`; an older server checks named files
  like any other.
- The crypto overview (`GET /v1/projects/{projectId}/cryptography/overview`)
  carries `attention_totals`: every open, reachable finding a policy gates,
  counted by verdict before `attention` is cut to 50. The Go client models
  gain the field. Customers need no CLI change.
- `pkg/earnieclient` regenerates for the crypto rework. Crypto finding
  evidence carries each call-chain hop's `Parameters` (argument, resolved
  value, `Sources` of the value), `Excerpt` or `ExcerptUnavailable`, and the
  entry hop's `EntryRule`, plus `KeySizeSource`, `ParameterConditions` and
  `ConditionedValue`. The scans models add `CryptoOverview` (the
  `GET /v1/projects/{projectId}/cryptography/overview` response: funnel,
  reached assets by source, attention rows, library rows), and each
  `CryptoAlgorithmRow` gains `AssetType`, `LibraryKeys`, `Verdict` and
  `Reached`. Every new field is optional or absent against an older server.
  No command changes, so no CLI release is needed.
- The projects posture read (`GET /v1/scans/projects:posture`) gives each
  row `evidence`: the project's newest SBOM, CBOM and notice file, each with
  its date, the scan it was made from and whether that is the posture scan,
  or `null` when there is none. The Go client models gain the fields.
  Customers need no CLI change.
- The decision throughput read (`GET /v1/resolutions/throughput`) accepts
  `projects`, a comma-separated list of up to 500 project ids, as an
  alternative to `project_id`; the series is summed over the set. In the Go
  client models `project_id` is now optional. Customers need no CLI change.
- `earnie export --bom-format openvex` downloads the same vulnerability
  statements as an OpenVEX v0.2.0 file (`earnie-<project>.openvex.json`), for
  tools that read OpenVEX (`grype --vex`, `trivy --vex`). Each statement names
  its products by purl, so the file needs no SBOM beside it, and a CVE with no
  statement is not in it. Needs a server that supports the format.
- `earnie export --bom-format cyclonedx-vex` downloads your vulnerability
  statements as a standalone CycloneDX 1.7 VEX file (`earnie-<project>.vex.cdx.json`),
  the file scanners such as Trivy read (`trivy --vex`). Each entry points at a
  component of the same snapshot's CycloneDX SBOM by BOM-Link, so read the two
  together; a CVE with no statement is not in it. The CRA compliance package
  now holds the VEX as one of its files. Needs a server that supports the
  format.
- `earnie vulnerabilities list --json` gives each row `origins`: the inventory
  sources that brought the component into the project (`matched_code`,
  `declared_dependency`, `imported_sbom`, `resolved_dependency`,
  `enriched_purl`). Against a server without the field, it is `null`.
- `pkg/earnieclient`: `SelfCheckList` carries `Counts` (`SelfCheckStatusCounts`:
  `All`, `Running`, `Completed`, `Failed`), the number of Self-checks in each
  status under the list's other filters. No command changes.
- `pkg/earnieclient`: the project summary carries `VulnsExcludedByStatement`,
  the number of CVEs left out of its severity counts because the project
  stated them not affected or fixed. Against an older server it is 0. No
  command changes.
- `pkg/earnieclient` regenerates for the Algorithms and Models lists: the crypto
  algorithms response and the model list carry `as_of` (the scan the list is as
  fresh as), and each model finding carries `also_in` (other files of the
  project that report the same candidate). No command changes.
- `pkg/earnieclient`: `VulnerabilityList` carries `CountsBySeverity`: for
  `Critical`, `High`, `Medium`, `Low` and `Unknown`, the rows in each decision
  status under the list's kev, query, purl and CVE filters. No command changes.
- `pkg/earnieclient`: each model finding carries `LicenseCategory`
  (`permissive`, `copyleft`, `use_restricted`, `non_commercial`, `proprietary`
  or `unknown`), the category of its license, null for a row that is not an
  identified model. Against an older server it is nil. No command changes.
- `--include-findings` (on `scan wait`, `scan status` and `verdict`) gives a
  finding `suggested_resolution` when the server proposes a decision for it,
  such as `{"reason": "not_a_match", "probability": 0.93}`, and `--details`
  prints it beside the finding as `(likely not a match, 93%)`. It is a
  proposal: nothing is decided. Absent when the server proposes nothing or
  does not send the field.

### Changed

- `earnie scan path <file>` now exits 8 with a message pointing at
  `earnie check <file>`, instead of failing with `source set is empty`.
- The Go client (`pkg/earnieclient`) builds against `oapi-codegen/runtime`
  1.8.0 (was 1.7.0), and the CLI image's Alpine base moves to the latest 3.22
  digest. No command changes; a release is only needed to ship the refreshed
  dependency.
- The interactive CLI builds against `bubbletea` 2.1.1 (was 2.1.0), and the
  CLI image builds on the current `golang:1.27.3-alpine` digest. No command
  changes.

### Fixed

- `earnie scan staged` (outside the pre-commit hook) reports its own bound
  when `--timeout` runs out: `error.code: wait_timeout` and "the Self-check did
  not finish within <timeout>; it keeps running on the server", as `earnie
  scan path` does. It used to report `hook_timeout` and "exceeded 60 seconds"
  whatever `--timeout` was. Exit 7 is unchanged. A script that matched
  `hook_timeout` for `scan staged` should match `wait_timeout`; the pre-commit
  hook (`--format hook`) still reports `hook_timeout`.
- `earnie scan staged` interrupted while it waits for its Self-check (Ctrl-C
  or SIGTERM) exits 130 with `user_interrupt` and `wait.outcome: interrupted`,
  as `earnie scan path` does. It used to report a timeout and exit 7, so a
  wrapper that retries on 7 retried a cancelled run. A fail-closed pre-commit
  hook interrupted the same way exits 130 instead of 6, and a fail-open one
  says the wait was interrupted instead of naming the 60-second limit.
- `earnie export --scan <id>` refuses a scan of another Project with exit 8
  and `scan_not_in_project`. It used to make the export in that scan's
  Project, where the next run never found it to reuse, so every export of
  such a scan generated a new snapshot.
- `pkg/earnieclient` brings back the `PolicyViolationSeverity` constants
  `Critical`, `High`, `Medium`, `Low`, `Info` and `None`. 0.6.0 renamed them to
  `PolicyViolationSeverityCritical` and so on when it added the severity filter
  of `earnie vulnerabilities list`, which broke Go code that imports the client.
  The filter's own `GetV1ProjectsProjectIdVulnerabilitiesParamsSeverity`
  constants stay as they were in 0.6.0. The prefixed
  `PolicyViolationSeverityCritical`, `PolicyViolationSeverityHigh`,
  `PolicyViolationSeverityMedium`, `PolicyViolationSeverityLow`,
  `PolicyViolationSeverityInfo` and `PolicyViolationSeverityNone` that 0.6.0
  introduced are removed again: code written against them uses the bare names.

## [0.6.0] - 2026-10-28

### Added

- `earnie export` can make everything the New export sheet makes, not only a
  CycloneDX or SPDX bill of materials. `--preset sbom|cbom|aibom|notice|export-control|report`
  picks the kind of export. `--bom-format` now also takes `notice` (the
  attribution text to ship with your product), `export-control` (the
  cryptography evidence for export classification) and `report-html`,
  `report-csv`, `report-xlsx` and `report-pdf`. A report takes
  `--template compliance|executive|operator` and `--sections` (a comma list of
  `merge_gate`, `vulnerabilities`, `license_obligations`, `cryptography_export`,
  `ai_provenance` and `quantum_vulnerable_assets`); without them you get the
  default report. `--package <id>` makes a compliance package and downloads it
  as one ZIP with its README, and says which of its files were left out and
  why. `--out` is the same as `--output` and also takes a directory. As before,
  `--scan` names the scan (default: the newest completed one) and an existing
  export is reused unless you pass `--fresh`. Without the new flags the command
  behaves exactly as it did. `--format` stays the output format of the command
  (human or json); the document's format is `--bom-format`. Making a notice, a
  report or a package needs `scans:write` unless the export already exists.
- `earnie export list` lists the exports that exist, newest first: the
  organization's exports across every Project the API key may read, or one
  Project's with `--project`. `--latest` keeps each Project's newest, `--kind`
  filters by sbom, cbom, aibom, notice, export-control, report or package, and
  `--limit` and `--cursor` page the list, for one Project as for all (the
  server matches `--kind` by the files an export carries). Against a server that
  predates the organization list, `--project` falls back to the Project's
  single list, filtered by the CLI: `--limit` only trims it and `--cursor` is refused.
  A report is saved as `earnie-<project>-report-<template>-<hash>.<ext>` (`report-default` for the
  default report), so two reports never overwrite each other. Against a server
  that is too old for a feature, the command says so instead of a bare not found.
  An export is reused only when it holds everything a fresh one would: a package
  without omitted parts and with every part's file, a report of the same
  template and sections (an every-section report only from one that froze every
  section). A report whose first every-section ask is refused keeps the
  cryptography sections when the key can see them. A package download that
  arrives as a truncated ZIP is a retryable `bundle_truncated` error and no file
  is written.
- `earnie packages` lists the compliance packages you can make with
  `earnie export --package`, with what each one is for and the files it holds.
- Clear messages for the refusals an export can meet: a package you cannot make,
  a report section your organization or API key cannot see, a scan without
  cryptography evidence, and a scan that predates exports.
- The generated Go client `pkg/earnieclient` gains the organization export
  list, the package catalog, the render and bundle endpoints, and the report
  template and sections of a document download.
- `earnie vulnerabilities list` lists the CVEs of the Project's current
  inventory with the statement made on each: CVE, `component@version`,
  severity, Known Exploited flag and status (`undecided`, `not_affected`,
  `affected`, `fixed` or `under_investigation`), plus a counts line per status.
  Filter with `--status`, `--severity` (repeatable), `--kev`, `--purl`, `--cve`
  and `--q`, and page with `--limit` and `--cursor`. `--json` prints the rows,
  the counts and `next_cursor` in a new `vulnerabilities` member of the
  envelope. It needs an API key with `projects:read` (to resolve the Project)
  and `findings:read`.
- `earnie vulnerabilities decide` records or withdraws a vulnerability
  statement (VEX) on one or more CVEs, all or none. Name them with
  `--item purl@version#CVE` (repeatable) or `--file items.json`, and give
  `--status` with `--justification` and `--impact` for `not_affected`,
  `--action-statement` for `affected`, or `--withdraw`. A request id is
  generated and printed when `--request-id` is absent; repeating the command
  with it applies the decision once. A refused request exits 8 with the server's
  code, such as `justification_required`, `not_in_inventory` or
  `request_conflict`. `--json` prints a `vulnerability_decision` member. It
  needs an API key with `projects:read` and `vulnerabilities:decide`.

### Fixed

- `earnie doctor` and `earnie mcp doctor` no longer probe the API with the key
  of an MCP client configured for a different Earnie URL. They used it whenever
  one existed, so a valid `EARNIE_API_KEY` was reported as invalid and the
  integrations check was skipped. A client's own key is still checked when the
  client targets the same API, and the report names that source.
- The connect message for an integration reads "they install ... or sign in"
  and "they paste a GitLab access token" instead of the singular verbs.

## [0.5.0] - 2026-10-23

### Added

- A webhook notification channel can post a markdown message to chat platforms
  that take "POST JSON with a message field and an API key header" (Mattermost,
  Discord, relays and messengers with an API key). `earnie
  notifications channels create --kind webhook` and `channels update` gain
  `--webhook-format earnie|message`, `--webhook-field <key>` (the JSON key that
  holds the markdown, default `text`) and `--webhook-auth-header <name>` (an API
  key header such as `X-API-Key`; an empty value on `update` removes it). The
  header value is a secret, so it has no flag: the channel is saved disabled and
  a person enters it in Settings > Notifications. `channels update` with a
  webhook flag merges with the stored webhook settings, which needs
  `organization:read`. `channels list` and the other channel commands report
  the new `webhook_format`, `webhook_field` and `webhook_auth_header` members.
  The generated Go client `pkg/earnieclient` gains the new webhook settings.
- `earnie notifications channels create --kind teams` creates a Microsoft Teams
  channel, a Workflows webhook ("When a Teams webhook request is received").
  Like Slack it takes no URL flag: the channel is saved disabled and a person
  pastes the workflow URL in Settings > Notifications. `channels list` reports
  such a channel as needing its secret, and `notifications test` reports the new
  `teams_workflow_unavailable` reason. The generated Go client
  `pkg/earnieclient` gains the `teams` channel kind.

### Changed

- The server now limits the checks that call a third party to 10 a minute per
  person or API key: `earnie integrations verify`, `earnie notifications test`
  and the SCANOSS key check `earnie doctor` runs. A call past the limit comes
  back as HTTP 429 with the server's message, which the CLI reports as a
  retryable error. None of these commands repeats the call on its own, and
  `earnie doctor` goes on to read the last recorded status. The generated Go
  client `pkg/earnieclient` gains the 429 response on those three operations.
- The generated Go client `pkg/earnieclient` knows that a GitLab project can be
  bound with its webhook left for an admin to install: a project carries
  `repo_webhook_pending_manual` and a bulk import counts such hooks as `manual`.
  No CLI command changes.
- The generated Go client `pkg/earnieclient` gains the optional `context` field
  on oss-diff finding evidence, the label that says why SCANOSS reported a
  full-file candidate. No command reads it yet.

## [0.4.0] - 2026-10-22

### Added

- `earnie model scan <file>` uploads one AI model file (weights such as
  `.safetensors`, `.gguf` or `.onnx`, or a Hugging Face snapshot as `.tar`,
  `.tar.gz` or `.tgz`) to the Project and waits for its AI provenance result,
  listing each finding with its status, component, confidence and license. The
  file is sent in 16 MiB windows, and scanning the same file again after an
  interruption resumes from the bytes the server already holds. `--no-wait`
  returns once the upload is sealed, and `--timeout` bounds the wait. It exits 0
  when the model was identified or not matched, 3 with `model_scan_failed` when
  its scan failed, and 8 with `model_too_large` when the file exceeds the
  deployment's model size cap (larger models cannot be scanned yet). `--json`
  prints the report in a new `model` member of the envelope. It needs an API key
  scoped to the `ai` scanner with `scans:read` and `scans:write`. The generated
  Go client `pkg/earnieclient` gains the model upload and read operations.
- The notification kinds `earnie notifications rules create --kind` accepts now
  include `cra_deadline`, the security reminder that a CRA reporting stage is
  near, at or past its due time. It is a security kind, so it cannot be turned
  off and `earnie notifications health` counts a rule for it as a security
  route.
- `earnie integrations list [--provider github|gitlab]` lists the GitHub and
  GitLab connections with their recorded health, the permissions each is missing
  (with the level needed) and the provider page where an admin grants them.
  `earnie integrations verify <connection-id>` asks the provider again, records
  its answer as the connection's health and exits 9 when the connection is
  degraded or disconnected; when the provider cannot be reached it fails and the
  recorded health is kept. Both need an API key with `integrations:read` and
  change no setting. `earnie integrations connect <github|gitlab>` prints the
  Settings > Integrations link where a person signed in to Earnie connects the
  provider; it makes no request, because an API key cannot connect a provider.
  `--json` prints the report. The commands need a server that serves
  `POST /v1/integrations/connections/{connection_id}:verify`.
- `earnie doctor` checks the SCANOSS API key before it reads the integrations
  status: the server calls the SCANOSS API once with its configured key, and the
  SCANOSS API key entry then says whether the key works, was refused, is rate
  limited or out of quota, or could not be checked because the SCANOSS API was
  unreachable. A refused key shows up as a disconnected integration with a link
  to get a key, so the command exits 9. A server that does not have the check
  yet, or a key that may not run it, still gets the status as before. The
  command needs a server that serves `POST /v1/integrations/scanoss-api-key:test`
  to run the check.

- `earnie doctor` shows one status for every integration the server knows
  (source-code connections, single sign-on, notification channels, the SCANOSS
  API key and API keys), each with a link to fix it when it is degraded or
  disconnected, and runs the checks of `earnie mcp doctor` after it. It reads
  what the server already recorded and changes nothing. It exits 9 when an
  integration is degraded or disconnected or an MCP check fails; an integration
  that was never configured is not a problem. A key without `integrations:read`
  still gets the MCP checks and the output says the integrations were not
  checked. An integration whose settings the caller may not read (single
  sign-on needs `sso:read`, notification channels `organization:read`, API keys
  `apikeys:read:all`) is left out. `--json` prints `{ok, integrations, mcp}`. The command needs a
  server that serves `GET /v1/integrations/status`.

- `earnie notifications test <channel>` sends a real test message through a saved
  notification channel and reports how it ended. `<channel>` is a channel id or the
  exact name of a channel; a name is looked up in the channel list, so a key that
  tests by id needs only `notifications:write`. The output names the channel, the
  outcome and the message that says what to fix, plus the address an email test went
  to. It exits 0 when the message was sent and exits 3 with
  `notification_test_failed` and the failure reason when it was not. It never
  repeats a test on its own, because the message is real. A key without
  `notifications:write` exits 5, and an unknown channel exits 8 with
  `channel_not_found`. No flag takes a secret: a secret is set by a person in the
  web app. The JSON output gains an optional `notification_test` member with the
  channel, outcome, reason, message and recipient. It needs a server that has the
  channel test endpoint and a key with `notifications:write`.

- `earnie notifications channels list|create|update|delete` sets up notification
  channels from a terminal or an agent. A channel is a channel id or an exact name.
  `channels create` takes `--kind`, `--name`, `--enabled`, the `--email-*` settings
  and `--webhook-url`. `channels update` sends only the flags you pass. No flag takes
  a secret: a channel that needs one is saved disabled, and the output says so and
  prints the web link `<server>/settings/notifications?channel=<id>` where a person
  enters it. Reads need `organization:read` and changes `notifications:write`. A
  missing scope exits 5 naming it, an unknown channel exits 8, and writes are never
  repeated on their own. An API key cannot change where a stored secret is sent:
  `channels update` that moves it exits 5 with `secret_requires_member`. The JSON output gains the optional `notification_channels`,
  `notification_channel` and `notification_deleted` members. It needs a server that
  serves the notification channel routes of the REST API.

- `earnie notifications rules list|create|delete` and `earnie notifications health`
  finish the setup. `rules create --class <class> [--kind <kind>]... --channel
  <channel>` routes a class of notification to a channel, and `rules delete
  <rule-id>` removes a rule. `health` says whether the server holds the
  notifications key and whether security notifications have a route outside the
  inbox. Reads need `organization:read` and changes `notifications:write`. An
  unknown rule exits 8. The JSON output gains the optional `notification_rules`,
  `notification_rule` and `notification_health` members.

- The bulk-resolve response model gains an optional `needs_decision` count,
  present only on an `introduced_via` dry run: how many of the selected findings
  a policy flags. Nothing the CLI sends or prints changes.

- `earnie scan retry <scan-id> --producer crypto|ai` runs a failed scanner again
  on a scan that completed without it. The scan and the findings of the scanners
  that finished stay as they are; when the new attempt succeeds, that scanner's
  findings and the scan's gate update. Asking again while an attempt is in
  flight opens no second one. Without `--wait` it exits 0 once the attempt is
  accepted; with `--wait` (and `--timeout`) it waits for the attempt to end and
  exits like `earnie scan wait`, or exits 3 with `producer_retry_failed` and the
  failure code when the attempt fails again. A scanner that cannot be retried
  exits 8 with the server's code, such as `producer_not_failed` or
  `scan_superseded`. The JSON output gains an optional `retry` member with the
  producer, whether this call opened the attempt, its outcome and every
  attempt. It needs a server that has the retry endpoint and a key with
  `scans:write`.

- A scan read now says whether a failed scanner can be retried: each failed
  scanner in a scan's `producers` carries `retry_refusal` when a retry would be
  refused (`scan_not_retryable`, `producer_not_retryable` or `scan_superseded`),
  and carries none when a person who can run scans may retry it.

- `earnie scan ci` scans what the pipeline checks. In a GitHub pull request or
  GitLab merge request pipeline it diffs against the base the pipeline names;
  in any other pipeline it scans the whole tree; outside a CI it exits 8 with
  `ci_not_detected`. `--base <ref>` replaces the base. A shallow clone without
  the base exits 8 with `shallow_clone` and names `fetch-depth: 0` or
  `GIT_DEPTH: 0`.

- Each policy approval in the JSON output of `earnie policy violations` and
  `earnie policy show` now carries `different_approver_required`: whether the
  organization setting "Require a different approver" was on when the approval
  was decided. It is `false` for a pending request and for every decision made
  before the setting existed.
- The generated `earnieclient` models gain fields the CLI does not read, so its
  behaviour is unchanged: `inventory` on the AI usage rollup, and `inventory`,
  `files_inventory` and `findings_inventory` on the review file queue, and
  `needs_decision` on a finding, for AI usage findings that need no decision.
- The generated `earnieclient` models gain `roots` and `dev` on dependency
  evidence: the root manifests whose lockfile graph holds the package, and
  whether the project needs it only to develop it. A package only a lockfile
  names carries no declarations. The CLI does not read `roots` or `dev`, so its
  behaviour is unchanged. `dependency_count` in a scan or project summary now
  counts the packages of the lockfile graph when the scan has one.
- The generated `earnieclient` models gain the GitLab import hook plan
  (`hooks` on the bulk import preview, `hook_scope` on the bulk import request
  and batch, and per-repository hook results on the batch). The CLI does not
  read them, so its behaviour is unchanged.
- The generated `earnieclient` models gain the `inventory` component state and
  its `state` filter value, for a component whose declared dependencies need no
  decision. The CLI does not read them, so its behaviour is unchanged.

- The model finding status gains `declared`: a repository the knowledge base
  knows whose files were not matched. `earnie` reports it as a model status that
  is not identified. The generated `earnieclient` models gain the matching
  `declared` count and `ModelDeclaredDetail`.
- A Model gains `source` (`upload` or `huggingface`) and `source_ref`, its
  `weights` gain `none` for a Model that was never uploaded, and the server gains
  `POST /v1/projects/{projectId}/models/huggingface`, which adds a Model by its
  Hugging Face id. The generated `earnieclient` models carry them. No CLI command
  uses them, so its behaviour is unchanged.
- A declared model finding gains the reason `gated`: Hugging Face hides the file
  hashes of a gated repository, so none could be looked up. The generated
  `earnieclient` models carry it. The CLI does not read it.
- A scan read of a single scan now carries `degraded`, true when the scan
  completed but one of its scanners failed, and `producers`, the outcome and
  attempts of each scanner. The generated `earnieclient` models gain both
  fields, plus `ScanProducerResult` and `ScanProducerAttempt`. The CLI does not
  read them, so its behaviour is unchanged.

- Each version in a component of `GET /v1/findings/components` now carries its
  own `total_count` and `decided_count`, its own `vulnerabilities` and a
  `canonical_purl`, and the generated `earnieclient` models gain those fields on
  `ComponentVersionRef`. The component's counts are still the sums of its
  versions. The CLI does not read them, so its behaviour is unchanged.

### Changed

- `earnie export` no longer lists dev dependencies (test runners, build tools and the
  packages only they pull in, as the lockfile marks them) in the CycloneDX or SPDX document.
  The server now leaves them out unless the snapshot is generated with
  `include_dev_dependencies`; the CLI has no flag for it yet, so a CLI export always omits them.
  A package your code matched in the tree stays. This needs no CLI release: the change is in the server.
- The SBOM that `earnie export` downloads now carries the dependency graph
  Earnie stored for the scan: CycloneDX `dependencies` and per-manifest
  `compositions`, SPDX `DEPENDS_ON` relationships. The change is on the server,
  so it needs no new CLI release; snapshots made before it keep their old
  statement that the graph was not assessed.

- The GitHub Action and the GitLab template now run `earnie scan ci` by
  default instead of `earnie scan path .`, so a pull or merge request scans only
  its changes. Check out with `fetch-depth: 0` in GitHub Actions; the GitLab
  template sets `GIT_DEPTH: 0`. Set `args: path .` to keep the old scan.

- On macOS and Windows the CLI now honours `SSL_CERT_FILE` and `SSL_CERT_DIR`
  over the system keychain. Unset them, or set
  `GODEBUG=x509sslcertoverrideplatform=0`, to keep using the keychain.
- The macOS builds now need macOS 13 Ventura or later.
- Dependency updates: `charm.land/bubbletea/v2` 2.1.0, `golang.org/x/mod`
  0.42.0, `golang.org/x/sys` 0.49.0 and `golang.org/x/term` 0.47.0. No
  behaviour change is expected.

### Security

- The CLI is built with Go 1.27.3 instead of 1.25.8, picking up the standard
  library security fixes since, including `crypto/tls`, `crypto/x509` and
  `net/http`. 1.27.3 fixes GO-2026-6809 in `crypto/x509`. Building the CLI from
  source now needs Go 1.27.

## [0.3.1] - 2026-10-07

### Added

- `install.sh` verifies the cosign signature of `checksums.txt` against the
  release's `checksums.txt.bundle` when `cosign` is on your `PATH`, and refuses
  to install when the signature is bad. Without `cosign` it prints one line
  saying signature verification was skipped, with the exact `cosign
  verify-blob` command to run. The SHA-256 check stays.
- The generated `earnieclient` models gain fields the CLI does not read, so its
  behaviour is unchanged: `advisory_gate` on the scan publication block
  (whether a blocking verdict can stop the change request's merge);
  `project_count` on a bulk import batch, with an optional `batch` filter on the
  estate reads `projects:posture` and `crypto/posture`; `projects_updating` on
  the estate crypto posture, `updating` and `as_of` on each of its projects,
  and `weak_crypto_updating` and `weak_crypto_as_of` on the project posture
  row, for numbers still being recalculated.

### Changed

- The findings of a scan, which the scan commands read, now include crypto,
  dependency and AI findings on files the OSS scan skips by default (HTML,
  Markdown, YAML). Before, they were left out of the count. No CLI change is
  needed to get this; the server returns them.
- `earnie scan staged` run by hand now records its run as a `CLI self-check`
  instead of `Pre-commit hook`. Only the installed hook (`--format hook`)
  reports the pre-commit producer. Every other `earnie scan` run now declares
  the `cli` producer, so a raw REST call with an API key reads `API` while the
  CLI still reads `CLI`. Scans from CLI 0.3.0 and earlier keep the `CLI` label:
  the server treats an API-key submission that declares no producer and names
  its archive exactly `cli` as a CLI scan. Any other undeclared API-key
  submission reads `API`.
- The compatibility check that starts every command, including `earnie scan
  wait`, now retries network errors and 5xx answers with the polling budget (8
  attempts, 1 second doubling to a 30 second cap) instead of failing at once
  during an outage. An incompatible CLI or a 4xx answer still fails at once.
  The `earnie scan` and `earnie scan wait` help names the budget.
- Self-checks and scans from `earnie scan` are named after the branch and
  short commit (`feat/payments@4f9c2a1`), or the first file and how many more,
  instead of `cli`.
- `earnie export` documents now name the project they describe. The CycloneDX
  root component carries the project name, a slug-based `bom-ref` and the
  scan's commit as its version (omitted for an uploaded archive), and the SPDX
  document is titled after the project instead of `earnie-project`. The server
  generates the document, so no CLI update is needed.
- CycloneDX documents carry a `compositions` entry with aggregate `unknown`,
  stating that the dependency graph is not included, and an SPDX document's
  `documentNamespace` is unique per snapshot. The CLI downloads these
  documents as they are.
- The snapshot format enum gains `report-html`, `report-csv`, `report-xlsx`
  and `report-pdf`. Older CLIs list such artifacts without error.
- The `earnieclient` models change in ways the CLI does not read, so its
  behaviour is unchanged. The project posture row has `scan_in_progress`, true
  while the project has a scan that has not finished, and `high_cves`, which
  counts critical plus high CVEs the way the project dashboard does. The
  posture gate gains the value `require` (a project with findings awaiting
  approval) and the attention condition `approval_required`; the attention
  condition constants are now prefixed `AttentionCondition`. `weak_crypto` on
  the posture row is the same number as the project's crypto card (dependency
  crypto in a dismissed dependency no longer counts, and a project scanned
  clean reports 0 instead of null). `review_coverage` on an SBOM snapshot is
  the share of the scan's findings that need a decision and have one, the same
  figure as the Review header, and `component_count` is the components included
  in the snapshot. The project summary model no longer has `crypto` or
  `last_crypto_scan_at`; they are on the new project crypto summary model. The
  bulk-resolve and bulk-resolve preview descriptions now say they select open
  or reopened findings.
- Dependency updates: `bubbletea` 2.0.9, `huh` 2.0.3, `go-toml` 2.4.3,
  `go-keyring` 0.2.8 and `oapi-codegen/runtime` 1.7.0.

## [0.3.0] - 2026-10-03

### Added

- `earnie mcp setup` (and `--hooks`) now installs a session-start hook for
  Claude Code, Cursor and Codex that refreshes the Earnie policy block in
  `AGENTS.md`, `CLAUDE.md` or `.cursor/rules/earnie.mdc`. It replaces only what
  lies between the `<!-- earnie:policies:start ... -->` and
  `<!-- earnie:policies:end -->` markers, does nothing when the server's set
  revision equals the block's, never creates a block setup did not write, and
  never fails a session: an unreachable server adds at most about three
  seconds, and a timeout or a missing key leaves the file untouched and logs
  to stderr. Claude Code and Codex run it on `startup` and `resume` only;
  Cursor has no matcher. Edits made inside the managed block are overwritten
  the next time the revision changes, and edits to the markers themselves stop
  the refresh. `earnie mcp doctor` reports hooks that predate it
  (`policy_refresh` in `--json`), and `earnie mcp uninstall` removes it with
  the other hooks. Rerun `earnie mcp setup --hooks` to add it to an existing
  checkout.

- `earnie export --fresh` always generates a new SBOM snapshot.

- The generated triage models carry new optional crypto evidence fields: per
  call-chain frame `library` (module, version, purl), `entry_resolution` and
  `entry_declared_type`; per chain `dependency_path` and `root_kind`; the
  `call_paths_total` / `call_paths_kept` route counts; the `route_evidence`
  tier (`direct`, `dispatch`, `name_only`) and `no_callers_only` flag;
  `dependency_provenance` (the dependency's `direct` or `transitive`
  relationship and declared path, each step marked `without_source` when it
  was scanned without source); and the `unresolved_dispatch` and
  `dependency_without_source` unknown reasons. No CLI command renders them yet.

### Changed

- **Behaviour change for CI scripts:** `earnie mcp doctor` and
  `earnie mcp setup --check` now exit 9, not 2, when they find a problem. 2 is
  the gate Require code. A script that treated doctor's exit 2 as "problems
  found" must test for 9. Exit 0 (healthy) is unchanged.

- **Behaviour change for CI scripts:** `earnie mcp review` now exits from the
  review's gate like `scan` and `verdict`: 1 for Block, 2 for Require, 0 for
  Pass, Warn and None, and 3 (fail closed) when the review did not complete,
  for example because it is still running, or its gate is an error or unknown.
  It used to exit 0 whatever the gate said, so a CI step could not fail on a
  blocked review.

- `earnie export` no longer generates a new SBOM snapshot on every run. It
  downloads the scan's latest snapshot that has the requested `--bom-format`
  and the sections you named with `--include`, or, without `--include`, the
  default sections the server reports for your key and plan, so a crypto-only
  or AI-only snapshot is never returned in place of the default export. It
  generates one only when none matches, when the server does not report its
  default sections, or when the project's review state changed since the
  latest snapshot (stale), saying so on stderr; `--quiet` silences the note.

- Server: crypto findings in a project whose dependencies do not resolve (no
  lockfile or build file) now read `reachable` or `unreachable` instead of
  `unknown`, because the scan traces the project's own source. A policy on
  reachable crypto can therefore start to fire on such a project, and
  `earnie scan` reports it.

### Fixed

- `EARNIE_SKIP_REVIEW` is read as a boolean. `1`, `true`, `yes` and `on` skip the
  review; `0`, `false`, `no` and an empty value no longer do. Any non-empty
  value used to skip, so `EARNIE_SKIP_REVIEW=0` silently disabled the review.

- Usage errors now exit 8, as documented, instead of 3: `earnie mcp review`
  without exactly one selector, `earnie scan diff` without `--base`, an unknown
  or duplicate `--client`, `--global` with `--project`, `--check` with
  `--dry-run`, `--hooks` and `--no-hooks` together, a missing API URL in
  `mcp setup` and `mcp doctor`, and unreadable `mcp hook` input or a missing
  `--client`. Hook adapters stay clear of exit 2, which Claude Code and Cursor
  read as "block", so their input errors cannot block an agent.

- `earnie export` on a project whose latest scan finished before SBOM evidence
  was kept now fails with the error code `scan_evidence_unavailable` and a
  message telling you to run a new scan. The server used to answer HTTP 500,
  which the CLI reported as a retryable `api_unavailable`, so a retry could
  never succeed.

- Server: SBOM documents from `earnie export` and the `earnie_export_bom` tool
  keep the licence the scan detected next to a concluded one: a `declared`
  entry beside the `concluded` one in CycloneDX, and `licenseDeclared` in SPDX
  (it read `NOASSERTION`).

- Server: SBOM documents name Earnie and the server build as the generating
  tool (`earnie` and its version). They named the SBOM library (`scanoss`,
  version `dev`).

## [0.2.3] - 2026-10-01

### Added

- `earnie scan path` and `earnie scan diff` send the GitHub Actions or GitLab
  CI pipeline they run in, and a GitHub Action and a GitLab CI template run
  them. A pipeline the CLI cannot read now fails with exit 8.
- The generated findings list parameters carry an optional `scan_only` filter,
  which narrows a pull request scan's findings to the ones it introduced. No
  CLI command sends it yet, so no CLI release is required.
- The generated scans models include the upload limits the api reports from
  `GET /v1/scans/upload-limits`. No CLI command reads them yet, so no CLI
  release is required.

### Changed

- A server error (5xx) no longer carries the server's internal error text.
  The CLI prints a fixed message with the request ID instead, for example
  `Internal Server Error. Quote request ID <id> when you report this.`, and
  the cause is in the API log under that ID. The error `code` is unchanged.
  Three errors keep a fixed hint instead: a repository that could not be
  fetched, a scanner worker that is not running, and models that are not
  available on the deployment.
  No CLI release is required: the CLI already prints the message it gets.
- The generated project models accept an optional `connection_id` on
  repository import and connect, so two hosts can each bind a repository at
  the same path. Resolving a project by `--repository` answers
  `ambiguous_project` when that path is bound on two hosts; select the project
  instead. Existing CLI requests remain compatible; no CLI release is required.

### Fixed

- `earnie scan staged` and `earnie scan diff` with nothing to check exit 0 and
  say so. They print `nothing to check:` and the reason on standard error, and
  under `--format json` they print one document whose `gate` is `none` and
  whose `wait.outcome` is `nothing_to_check`. An empty diff used to exit 8 with
  `source_unavailable`, and an empty staged scan printed nothing at all. No
  request reaches the API in either case.
- A scan that did not select a scanner, such as an OSS-only scan on a project
  with an AI policy attached, no longer reports the gate as `error` with
  `missing_evidence`. A policy that reads only a scanner the scan left out
  reports the new verdict `not_applicable` and does not decide the gate, so
  `earnie scan` and `earnie verdict` exit on the policies that did apply. A
  scanner the scan selected that fails still exits 3. The fix is on the
  server, and the CLI passes the verdict through unchanged, so no CLI release
  is required.

## [0.2.2] - 2026-09-30

### Added

- The generated project models include the bulk import of a connection's
  repositories. No CLI command uses them yet, so no CLI release is required.

- Model inventory responses include source-discovered model findings alongside
  uploaded assets, with optional current triage state/version and matched model
  license. Scan file listings include model paths without counting them as OSS
  matches. Existing CLI requests remain compatible; no CLI release is required
  for these server-side projections.

- The generated API models accept a per-scan Git LFS model-download choice
  for Git submissions, repository import/connect, and reruns. Existing CLI
  requests remain compatible; no CLI release is required for the server fix.

- The generated `Project` model carries the bound repository's provider and
  connection. No CLI command reads them yet, so no CLI release is required.

- The generated client models for findings and component rows carry an
  optional `remediation` assessment. No CLI command renders it yet, so the
  CLI does not need a new release for it.

### Changed

- Trusted default-head scans retain their results for pull-request baseline
  inheritance without being labelled as push events. Historical scans without
  retained results still fall back to full scanning. No CLI release is required.

- Server-side crypto normalization preserves malformed padding-as-mode evidence
  without exposing it as a cipher mode; policy fields now offer JCA PKCS1Padding.
  No CLI binary release is required.

- Project posture now includes the first completed full default-head repository
  scan, without requiring a later push. This is a server-side correction;
  existing CLI requests remain compatible and no new CLI release is required.

- The container image builds from Go 1.25.14 and Alpine 3.22 base images
  pinned by digest, so a rebuild of the same release uses the same bases.
- `earnie export --bom-format spdx` with the crypto or ai section writes an
  SPDX file whose document comment counts the cryptographic assets and AI
  models it leaves out. SPDX 2.3 cannot describe them; export CycloneDX to
  get them. The server makes this change, so it needs no new CLI.
- A policy that reads a vulnerability's CWE classification is reported as not
  evaluated, with `cwe` as the missing enrichment, instead of passed. The
  server receives no CWE data yet, so the pass meant nothing. Missing
  evidence fails the gate, for a `warn` policy too. `earnie scan` exits
  with `evaluation_error`, `earnie mcp review` shows `Gate: error`, and the
  pre-commit hook reports the Self-check as failed, which blocks the commit
  when the hook is fail-closed. Detach the policy from the Project to clear
  it. Every CLI version behaves this way, because the server decides it.

- A Self-check whose upload stopped, for example when a hook timed out or
  was interrupted, reads `failed` once the server cancels it after an hour
  idle. It read `running` until it was purged 30 days later, and a
  `status=failed` listing never found it. This is a server-side correction;
  no CLI release is required for it.

### Fixed

- `earnie scan staged` and the pre-commit hook run the Self-check again.
  Since 0.2.0 they waited for the upload through the Scan read, which never
  serves a Self-check. The hook reported "scan status returned HTTP 404" and
  allowed every commit without checking it. They now wait on the ingest
  cursor. Install this release to get the fix: the server did not change.
- `earnie scan path`, `scan staged` and `scan diff` skip symlinks,
  submodules and special files such as sockets instead of refusing the whole
  source, so repositories like kubernetes and django scan, and a pre-commit
  hook no longer skips its Self-check on a commit that touches a symlink. A
  link is never followed: its target inside the tree is scanned at its own
  path, and nothing outside the scanned path is read. A file replaced by a
  link counts as deleted. A scan path that is itself a symlink is still
  refused.
- An error names its cause in the text output, the JSON `message` and the
  pre-commit hook notice. `collect the source set [source_unavailable]` now
  says which file failed and why, and `check server compatibility` says why
  the server could not be reached. A flag error no longer repeats itself.
- `earnie scan staged --format hook --scanners <list>` runs the scanners it
  names. The hook accepted `--scanners` and ran every scanner the
  organization enabled. The hook `earnie hook install` writes passes no
  `--scanners`, so it is unchanged. Customers get this fix from a new CLI
  release.
- The pre-commit hook and `earnie scan staged` report the files their
  Self-check reviewed and the scanners it did not run. They showed
  `Files: 0 submitted, 0 included` and no `Scanners not run` line, and
  `scan staged --json` reported `files_total: 0`. A policy whose scanner did
  not run on such a Self-check is reported as not evaluated instead of
  passing with no findings to read, as it already was for `earnie mcp review`.
  The server makes this change, so it needs no new CLI.
- A pre-commit hook or `earnie scan staged` Self-check completes on a
  deployment that cannot run a scanner the organization enabled. It runs the
  scanners the deployment has and reports the missing one as unavailable, as
  `earnie mcp review` does. It failed with `the Self-check failed: requested
  scanner is not configured`, so a fail-closed hook blocked every commit.
  `--scanners` naming a scanner the deployment cannot run is refused with
  `module_disabled`. The server makes this change, so it needs no new CLI.

## [0.2.1] - 2026-09-26

### Added

- `earnie mcp review`, the coding-agent hooks and the pre-commit hook name
  every scanner a Self-check did not run, with the reason. A Self-check now
  also runs AI provenance.
- `earnie mcp doctor` says, for each scanner domain, whether your key sees
  it and why not: the organization has not enabled it, or the key is not
  scoped to it.
- `earnie scan path|staged|diff --scanners oss,crypto,ai` chooses the
  scanners. Without it the server runs every scanner your organization
  enabled that your key may use.
- A model file finding reports its identification (status, model, match
  method and confidence) in JSON output and in `--details`.
- `earnie export --include oss,crypto,ai --bom-format cyclonedx|spdx
  --output FILE` downloads a bill of materials for the Project: crypto alone
  is a CBOM, ai alone an AIBOM. It reuses the scan's snapshot with the same
  sections when there is one.

### Changed

- A request refused because the organization has not enabled a scanner, or
  because the API key is not scoped to it, says which of the two it is and
  what to do.
- `earnie policy violations` reads every page of a policy's violations. The
  server now returns them in pages, and 0.1.1 shows only the first one.
- `earnie scan` waits until the server has prepared the scan before it
  uploads files.
- A repository with a `gitlab.com` remote resolves to its Earnie project.

### Fixed

- `earnie mcp setup` accepts the file modes Windows reports for existing
  agent configuration files.
- The release installs the GitHub CLI it needs, so it publishes from the
  self-hosted runners.

## [0.2.0] - 2026-09-26

- Release tag that never published; use 0.2.1.

## [0.1.1] - 2026-09-11

### Fixed

- The release keeps its `cli/v` tag prefix, so the first public release
  publishes.

## [0.1.0] - 2026-09-10

- First release tag. It never published; use 0.1.1.
