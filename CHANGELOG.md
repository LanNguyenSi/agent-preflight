# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Security

- **cross-spawn 7.1.2 in every lockfile.** Lockfile-only update from 7.0.6 for GHSA-ghv9-86vm-4v8m (critical; command injection on Windows when spawning batch files). No direct dependency or code changed.
- **`minimatch` 11.0.10 in the dev toolchain** (GHSA-cf2h-pxjq-68xw, high; GHSA-c859-jr93-m5j4 and GHSA-hqmv-qgp3-jx75, moderate; all affect `<= 11.0.7`): the three scoped `minimatch` overrides under `eslint`, `@eslint/config-array` and `@typescript-eslint/typescript-estree` now ask for `^11.0.8` (was the exact `11.0.4`), so the lockfile resolves 11.0.10 (was 11.0.4). Lockfile and override only; no application code changed.
- **Scoped `minimatch` overrides under the ESLint toolchain removed.** The three entries under `eslint`, `@eslint/config-array` and `@typescript-eslint/typescript-estree` are gone: all three consumers now declare `minimatch` `^11.0.1` or higher themselves (`^11.0.5` for the two ESLint packages, `^11.0.1` for `@typescript-eslint/typescript-estree`), so the lockfile resolves 11.0.10 without an override, above the `11.0.8` fix floor. `eslint` 10.16.0, `@eslint/config-array` 0.23.7 and `@typescript-eslint/typescript-estree` 8.74.0 are unchanged, and no application code changed.
- **semver 7.8.6 in the lockfile.** Lockfile-only update of 1 vulnerable record for GHSA-rfgr-cjwv-66j6 (moderate; quadratic CPU use when parsing a crafted version range). No source or dependency-range changes.
- **vite 8.3.8 in the lockfile.** Lockfile-only update for GHSA-p4f5-76q4-ffq7 (critical; code execution through a Vite dev server that is exposed to the network), together with the packages the new release needs. No source or dependency-range changes.
- **hono 4.13.28 in the lockfile.** Lockfile-only update from 4.13.18 for GHSA-fchq-xxfc-3c5m (low; the AWS Lambda adapters put the `Host` header into the request URL without a check), GHSA-mw99-gmf7-9h45 (high; the response body of a `HEAD` request is not cancelled, so its handler keeps running) and six medium advisories (GHSA-35wx-x9pq-979x, GHSA-4g8q-x826-x59j, GHSA-c3fr-c59r-vjqg, GHSA-j3r2-rrfw-mq2r, GHSA-w7f3-43qv-6mx9, GHSA-wc4m-2pcm-27j4). No source or dependency-range changes.
- **`minimatch` 11.0.33 and `brace-expansion` 5.1.6 in the lockfile.** Lockfile-only update for denial-of-service and cache-poisoning advisories: minimatch 11.0.33 (GHSA-58cg-cf7x-xrp8, GHSA-p9q2-3w37-w9wr, GHSA-69rp-mmxg-f33g and GHSA-x3pc-7mcg-p4r2, moderate; GHSA-j45f-28x4-x885, GHSA-49wm-jrhm-7jr8 and GHSA-2mvf-44v5-7m6v, low), `@isaacs/nonrecursive-glob-match` 1.1.15 (GHSA-69rp-mmxg-f33g and GHSA-5r2g-5pfx-4x5m, moderate) and `brace-expansion` (GHSA-6jwq-xf8q-xcwh, high). Development tools only. No source or dependency-range changes.

## [0.12.2] - 2026-11-17

### Security

- **`hono` 4.13.18** (GHSA-46wx-v44x-9hh2, GHSA-4h7h-rv7c-7m2v, GHSA-4m76-xfj5-7975, GHSA-h7mg-cq63-vhpq, GHSA-3gg2-335m-rxc6): the lockfile resolves 4.13.18 (was 4.13.13), which fixes `csrf()` ignoring `text/ping` requests, `validator('form')` skipping multipart bodies with extra parameters, `mount()` forwarding paths that bypass scoped middleware, RegExpRouter skipping wildcard middleware, and the `css` helper HTML injection (affected: `< 4.13.16`). Lockfile only, pulled in through `@modelcontextprotocol/sdk`; the declared ranges are unchanged.
- **`minimatch` 11.0.4 in the dev toolchain** (GHSA-g3hv-75wg-m249): `package.json` pins minimatch to 11.0.4 through scoped overrides under `eslint`, `@eslint/config-array` and `@typescript-eslint/typescript-estree`, whose own ranges still ask for 10.x, which has no fix. Dev dependencies only; lint, typecheck, tests and build are unchanged. The overrides go once those packages depend on minimatch 11.
- **`@hono/node-server` 2.1.5** (GHSA-rmxm-3fg6-px4f): the lockfile resolves 2.1.5 (was 2.1.1), which fixes `serveStatic` decoding the request path a second time and so letting a request bypass middleware on static paths (affected: `>= 1.19.10, < 2.1.3`). Lockfile only, pulled in through `@modelcontextprotocol/sdk`, whose range is unchanged.
- **`@hono/node-server` 2.1.8** (GHSA-jpvv-r467-5p4w): the lockfile resolves 2.1.8 (was 2.1.5), which answers a request path containing a raw backslash with 400 instead of treating the backslash as `/`.

### Changed

- Dependency updates: `renovate.json` extends the shared `github>LanNguyenSi/renovate-config` preset (weekly grouped patch/minor pull requests, 7-day minimum release age, no automerge, majors only through the Dependency Dashboard). It replaces `.github/dependabot.yml` (security updates now come from Renovate's vulnerability alerts).
- Runtime and CI move from Node 20 (EOL) to Node 24 LTS; `@types/node` stays on the Node 20 types because the package is published and `engines` still allows Node 20. The sandbox image is `node:24-bookworm`, the CI matrix is Node 22 and 24, and the release and publish workflows run on Node 24. Users of the plain `agent-preflight:local` image tag run `make sandbox-build` (or `preflight sandbox --build`) once to pick up the new base; hash-keyed tags rebuild on their own.
- CI now runs `npm run lint` right after `npm ci`, once on the Node 22 matrix entry, so lint regressions fail the pipeline instead of showing up only locally.
- Dev tooling: ESLint 8 to ESLint 10 with a flat `eslint.config.mjs` (replaces `.eslintrc.json`), using the unified `typescript-eslint` package. `npm run lint` now takes no `--ext`; the same `.ts` files under `src` and `tests` are linted. The ESLint 10 `recommended` set adds six rules and drops three removed ones; `no-constant-condition` is set to `checkLoops: "all"` so `while (true)` stays reported despite the new ESLint 10 default. No source change was needed. Dev-only, no runtime change.
- Non-major dependency updates (#165): runtime ranges `@modelcontextprotocol/sdk` ^1.32.2, `commander` ^12.1.0 and `zod` ^4.6.7; dev ranges `@types/node` ^20.19.43 (still the Node 20 types), `typescript` ^5.9.3, `vitest` and `@vitest/coverage-v8` ^4.1.12, `globals` ^17.14.0. No intended behaviour change; the test suite is unchanged.

### Fixed

- GitHub releases now carry the CHANGELOG section of their version as the release body, and the release job fails before publishing when that section is missing or empty.

## [0.12.1] - 2026-10-25

### Changed

- Test names and comments no longer carry review-round or finding labels, and long source comments are wrapped to 80 columns (task 5de6dfe8). No behaviour change.

### Fixed

- CI simulation registers its parent-death hooks (SIGINT, SIGTERM, SIGHUP, exit) before it spawns `act`, so a termination signal that reaches preflight while `act` is starting no longer ends preflight with `act` still running; a signal that arrives before the hooks know `act`'s pid is remembered and stops its process group as soon as the pid is bound (task 314f942b).

### Docs

- docs/checks.md now says, at each place that names the wall-clock budget of the `--setup` build step, that the budget bounds a command still running at the deadline: a command that exited on its own while a background descendant keeps its output streams open is waited for and is not cut off by the budget. No behaviour change.

## [0.12.0] - 2026-10-12

### Breaking

- **Node.js floor raised:** `engines.node` is now `^20.19.0 || >=22.12.0` (was `>=18`), the floor the CommonJS build needs to `require` the ESM-only `execa`; CI runs on 20.19.0, 20 and 22. Installing on Node 18, 21, 20 below 20.19 or 22 below 22.12 prints an npm engine warning (an error with `engine-strict`), and the CLI is not expected to run there.
- **BEHAVIOR CHANGE for MCP users:** CI simulation through the MCP server now needs `PREFLIGHT_MCP_ALLOW_CUSTOM_CHECKS=1`, like `customChecks` and `commands.*`; without it `act` is not run and the check reports `skip` (details under Security). This gate does not apply to the CLI.
- **CI simulation (CLI and MCP):** the repo's `.actrc` is no longer read, and `actFlags` that would turn the leading `--dryrun` into step execution (a `-self-hosted` platform mapping, a non-ASCII `<label>=<image>` argument, a `--dryrun=`/`-n=` value other than a true spelling) make `act-dry-run` fail, so `ready` is `false` (details under Security).

### Changed

- `preflight sandbox` now honors `--no-audit` and `--no-secrets` (they were parsed but never passed into the container), and reports an error such as a missing Docker binary or a missing sandbox Dockerfile as a single `preflight: <message>` line with exit code 1 instead of a stack trace. The npm package deliberately still does not ship the Dockerfile and sources, so sandbox mode needs a source checkout, an `./install.sh` install or a release bundle. Source comments no longer cite tracker task ids or review finding labels (task a7ad29d5).
- Auto-detected Node checks (`npm-test`, `npm-typecheck`, `tsc`, `npm-lint`, `eslint`, `tsc-lint-fallback`) report a `skip` plus a limitation ("dependencies not installed; run with --setup or install first") instead of a `fail` when `package.json` declares dependencies but no `node_modules` (or Yarn PnP map) exists in the target directory or an ancestor up to the enclosing git repository root, and `--setup` is not given. The skip is not a pass, so it cannot raise confidence, and the run adds one blocker carrying the same install hint, so `ready` is `false` in the default configuration as well as when the kind is required. With an install present, or when the state is uncertain, the checks run as before (task 4f577c58).

### Security

- **Sandbox image pins act v0.2.89** (task fd274f4d): the sandbox Dockerfile built act v0.2.82, which is affected by CVE-2026-34041 and CVE-2026-34042 (fixed upstream in act 0.2.86), while the CI-simulation refusal rules and docs were measured against act 0.2.89. The download is now also verified against the sha256 from the official nektos/act v0.2.89 `checksums.txt` (the previous `curl | tar` step verified nothing); the build fails on a mismatch. Rebuild the sandbox image (`preflight sandbox --build`) to pick it up.
- **`@modelcontextprotocol/sdk` 1.32.1** (GHSA-6qxp-vccf-f47h, task aff72e2b): the lockfile resolves 1.32.1 and the dependency range is now `^1.32.1`, so consumers cannot resolve an affected version. Since 1.30.1 the SDK's HTTP server transports apply a 4 MiB default request-body limit and a 100-message batch cap.
- MCP: CI simulation (`checks.ciSimulation` from the repo config, or the caller's `ciSimulation` argument) is now behind the same shell-execution gate as `customChecks` and `commands.*`. While `PREFLIGHT_MCP_ALLOW_CUSTOM_CHECKS` is not exactly `1`, `act` is not run and the repo's `actFlags` are ignored: the run reports an `act-dry-run` check with status `skip` (message names the variable) and one `limitations` line. A `requiredChecks` entry of `ci-simulation` is unmet while skipped, and a test pins the exact blocker text. The CLI is unchanged (tasks 87b835ad, dcd4a109).
- CI simulation runs `act` against repository-controlled configuration (the repo's `actFlags`, its `.actrc`, and its workflow files with their `runs-on` labels), so treat it as executing repository code. Measured with act 0.2.89: a self-hosted platform mapping (`-P <label>=-self-hosted`) for any label the workflow uses, from `actFlags` or from `.actrc`, runs the workflow's `run:` steps on the host even under the leading `--dryrun` (a marker-writing fixture step left its file on three of three runs for each form); `--dryrun=false` together with a container platform runs the steps inside a job container that has the host Docker socket (measured with a reachable Docker daemon). The default `--platform` only overrides the label it names, and neither an operator `--config` nor the absence of a repo `.preflight.json` prevented the `.actrc` path (until task 6018d276, see the next entry). Entry points: `--ci-simulation`, a repo's own `checks.ciSimulation` in `.preflight.json`, `sandbox --ci-simulation` (act runs inside the sandbox container, which is not an isolation boundary: writable workspace and cache mounts, and the host Docker socket with `--docker-socket`), and the MCP server only with `PREFLIGHT_MCP_ALLOW_CUSTOM_CHECKS=1`. The guidance is to run preflight only against trusted repositories; README and docs/checks.md list the measured cases as examples, not an exhaustive set (task dcd4a109).
- CI simulation refuses `actFlags` that turn the leading `--dryrun` into step execution and no longer reads the repo's `.actrc` (task 6018d276). A platform mapping whose value ends in `-self-hosted` (compared as ASCII, ignoring case) or whose `<label>=<image>` argument contains any non-ASCII character (act folds U+017F to `s` when it compares the value; measured with act 0.2.89), in any of the spellings (`-P`, `--platform`, `--platform=`, `-P=`, attached `-P<label>=...`, and `-P` inside a short-flag cluster) and a `--dryrun=<value>` or `-n=<value>` override with any value other than the true spellings (`1`, `t`, `T`, `TRUE`, `true`, `True`) make the `act-dry-run` check fail with a message naming the entry, so act is not started and `ready` is `false`; container platform mappings pass through unchanged. act runs from a new empty working directory with `-C <repo>`, because act 0.2.89 reads `.actrc` from its process working directory, not from `-C` (measured in a container: a repo `.actrc` with `-P <label>=-self-hosted` left the marker file on the previous build and did not on this one); a `limitations` entry reports a repo `.actrc` that exists. The operator's own actrc files are still read. Other act flags are not screened and other act versions were not measured, so CI simulation remains for trusted repositories; see docs/checks.md for the exact spellings and the measured cases.

### Fixed

- Missing-dependency detection classifies a `.git` file by the position of its `gitdir` segments (`<common>/worktrees/<id>` is a linked worktree, `.git/modules/<name>` a submodule), so a worktree whose id is `modules` or a submodule named `worktrees` is no longer misclassified (task db58cb71).
- A command that hit its timeout could be reported as a plain failure (`test command failed`, no `timed out after N ms`) in rare cases. execa 8 hands its `timeout` to `child_process.spawn` as well as arming its own timer, and when Node's timer killed the child and its exit was seen first, execa reported a SIGTERM kill with `timedOut: false`. The configured-command checks, the `--setup` build step and the `npm audit` runner no longer pass `timeout` to execa and arm their own timer instead. When it fires, the child gets SIGTERM from `subprocess.kill()` (then execa's SIGKILL after five seconds, as before) only after Node has processed any child exit already pending, so a command that exited just before the timer is not killed and not called a timeout. The run is reported as timed out exactly when that kill reached the child, also when the child handles the SIGTERM and exits 0; a SIGTERM from elsewhere is never counted, even when its result settles after the budget. One second after that kill the output streams are destroyed, so a background process that keeps them open holds the call at most that second past the timeout (the process itself keeps running, as before); the result then carries the output read so far (task 55b334ca).
- Test-only: the process tests for CI simulation's parent-death handling (SIGTERM, SIGINT, SIGHUP) failed intermittently (task 9590fa12). Two causes, both fixed in the tests. First, a signal sent to the parent before the check had installed its hooks left act running; this reproduces under CPU load even with a reaping init, and the tests now wait for a ready file the parent writes after the check has started. Second, on a machine whose pid 1 does not reap orphans (a container without an init), a stopped act stayed a zombie and `kill(pid, 0)` counted it as alive; the tests now read the process state and a failure names it. The assertion that act and its descendants are gone is unchanged. No package code change.
- CI simulation: a timed-out `act` run no longer leaves descendants behind (act runs in its own process group and the timeout kills the whole group), and the timed-out check says so, also when act exits 0 just as the timeout fires. The group is also killed when preflight exits or receives SIGINT, SIGTERM or SIGHUP while act runs (SIGKILL of preflight cannot be intercepted). Two seconds after the group kill the output streams are destroyed, so a descendant that left the group and holds act's pipes cannot keep the call waiting past the timeout; that descendant itself keeps running. A missing `act` binary is reported as the "act not installed" limitation instead of a failed `act-dry-run` check (task 599101dd).
- The CI simulation refusal for a platform mapping with a non-ASCII character now reads as one sentence naming the whole `<label>=<image>` argument, the ASCII-only rule and its reason, instead of repeating "refused" (task f06ee007).
- MCP: with the shell-execution gate closed, a malformed `commands` value in the repo config (a non-array `commands.<kind>`, an array with a malformed entry such as `{"lint": [5]}`, or an unrecognized key in `commands`) is no longer dropped or reported as `skip` with `ready: true`. It stays in the gated config and is reported as a `<kind>:configuration` failure exactly like the CLI, so readiness is false; nothing executes (task 47223fad). Well-formed commands are still skipped.
- **Sandbox image installs the act binary for its own architecture** (task f43bed34): the Dockerfile selected `act_Linux_x86_64.tar.gz` on every platform, so an arm64 image ran an x86_64 act under emulation. The asset and its sha256 (from the official `checksums.txt`) are now chosen per `TARGETARCH` (amd64, arm64; other architectures fail the build), and the archive is extracted with `--no-same-owner`, so `/usr/local/bin/act` is owned by root. Rebuild the sandbox image (`preflight sandbox --build`) to pick it up.

### CI

- A `workflow-guard` workflow runs the agent-dx workflow-slop pack against `.github/workflows/` through the reusable workflow, pinned to a commit SHA (task a17055cc). CI only; no package code change.

### Docs

- The Sandbox chapter of `docs/architecture.md` now states that the sandbox is not an isolation boundary and lists what `src/sandbox.ts` mounts (writable workspace, writable package caches, and the host Docker socket with `--docker-socket`); the README feature lines that mention the `act` CI dry-run link to the CI-simulation security note (task 4eab4ff6).
- The README overview, feature and usage lines no longer describe the `act` dry run as validating the workflow plan; they say it can still execute workflow steps and point at the security note. The `runtime-decision.md` references of the three skill templates recommend `--docker-socket --ci-simulation` only for trusted repositories, with a link to that note (task 78b68aaa).
- **Skill templates: trust note for the host run** (task 8b8e56e1): each `runtime-decision.md` now says once that `preflight run` executes repository-defined commands and should only be pointed at trusted repositories, linking the security note.
- Docs drift fixes: README states the Node.js floor the build needs (20.19+ or 22.12+), that sandbox mode needs a checkout, `install.sh` install or release bundle (the npm package lacks the image sources), the options of each subcommand and the current summary format, and points to docs/checks.md for the full security note. `docs/integration.md` no longer describes agent-relay as a GitHub bridge or harness as shipping a preflight hook. `docs/architecture.md` covers the MCP entry point, the shell gate, the sandbox image tags and the exit codes as implemented; docs/checks.md and docs/confidence-scoring.md gain diagrams of the execution surface and the readiness derivation.

## [0.11.0] - 2026-10-05

### Breaking

- **BEHAVIOR CHANGE for MCP users:** MCP: `customChecks` and `commands.*` from the repo config are now skipped by default in `preflight_run` and `preflight_batch`; set `PREFLIGHT_MCP_ALLOW_CUSTOM_CHECKS=1` in the MCP server environment to restore the previous behavior. Only the exact value `1` enables it (`true`, `yes`, `01`, `1 ` and unset all stay off). Each skipped entry is still reported as a check with status `skip` whose message names the variable, one `limitations` line counts them, and a `requiredChecks` kind that was skipped blocks readiness. The CLI is unchanged. A kind whose configured commands were skipped is also switched off for that run, so it does not fall back to the repo's autodetected script (for example `npm run lint`); it reports only its `skip` entries. A malformed top-level `commands` value (for example `null` or a number) is left as is, so each kind keeps failing with its `<kind>:configuration` result instead of autodetecting. Not covered by the gate: built-in checks that run repo-controlled scripts (for example `npm run lint` or `npm test` from the target's `package.json`), `setup.enabled`, and CI simulation (`checks.ciSimulation` or the `ciSimulation` argument runs `act` with repo-supplied `actFlags`), so keep pointing the tools at trusted repositories. Both tool descriptions now carry a note about the gate after the existing trusted-repositories warning.

### Docs

- `docs/secret-scanner-investigation.md` now opens with the current secret-detection engine (nine `SECRET_PATTERNS`, the high-confidence recheck, the test-fixture heuristic, severity including `secretDetectionStrict`, the git-listed file set) with `src/checks/secrets.ts` line citations; the investigation-time five-regex description and its known-gaps list stay as marked history, and the option paragraphs no longer present AWS keys as a current gap.

### Added

- The `preflight batch` CLI and the MCP `preflight_batch` tool now carry each repository's `.preflight.json` validation warnings in that repo's `limitations` as `config <path>: <warning>` entries, matching `preflight run --json` and the MCP `preflight_run` tool (batch has no explicit config file support, so only repo-file warnings can appear); as there, each entry lowers that repo's `confidence` slightly.
- A compile-time guard in `src/config.ts` fails `tsc` when a `PreflightConfig` field, or one of its `checks`, `setup`, `sandbox` or `commands` sub-fields or a `customChecks[]` entry field, is missing from the matching `*_KEYS` list that drives the unknown-key warnings.

## [0.10.0] - 2026-10-04

### Changed

- The publish workflow now installs npm with `npm install -g npm@^11.5.1` (the documented trusted-publishing floor) instead of the floating `npm@11`, and the publish step's two success-on-registry exits (the "already on the registry" idempotency check before the retry loop and the loop's "reached the registry despite a non-zero publish exit" branch) now probe `npm view <pkg>@<version> dist.attestations` and fail with an error when the attestation is empty (or when the probe itself fails), so a partially completed publish is no longer announced green. CI only; no package code change.

### Added

- Validation warnings for `<repo>/.preflight.json` (wrong field type, unknown key, dropped entry, or a file that failed to parse) now also appear in the result's `limitations` as `config <path>: <warning>` entries in `preflight run --json` output and in the MCP `preflight_run` result, next to the unchanged `console.warn` output. Because `confidence` deducts per limitation (0.03 each, capped at 0.2, see `src/runner.ts`), each extra limitation lowers `confidence` slightly. Unknown keys inside `customChecks[]` entries warn too (the entry is kept, only the unknown key is ignored), matching the top level and the `checks`/`setup`/`sandbox` sub-objects. Explicit config files stay strict (every warning is fatal), so their results carry no such entries; for an explicit file an unknown `customChecks[]` key is therefore now fatal like any other warning.

- `preflight run --config <path>` and the `PREFLIGHT_CONFIG` environment variable load the config from a file outside the target repository (#100). Precedence is `--config`, then `PREFLIGHT_CONFIG`, then `<repoPath>/.preflight.json`; the sources are not merged. A relative path is resolved against the current working directory, while `workingDir`, `cwd` and `logDir` in the file stay relative to the target repository. A missing, unreadable or invalid explicit file is an error with a non-zero exit, never a silent fallback, and every validation warning (wrong field type, dropped entry, unknown key) is fatal for it, while the repo file keeps warning and applying defaults; an empty `PREFLIGHT_CONFIG` counts as unset. The result gains `config: { source: "option" | "env" | "repo" | "none", path }`, and the MCP `preflight_run` tool gains `configPath`. `batch` does not support an explicit file and `sandbox` rejects it with a one-line error and exit 1. `PREFLIGHT_CONFIG` is removed by the shared command runner (`runShellCheck`) from the environment of configured checks and other commands routed through it. Direct subprocess paths, including the built-in npm audit runner and `act` CI simulation, currently inherit it; other direct children are outside this filter. This is a command-runner boundary, not a guarantee that every child process lacks the selector. The reported source is `none` when a broken repo file made defaults apply. An explicit file can define shell commands like `.preflight.json`, so only use trusted files.
- The `agent-preflight` executable aliases `preflight`, so
  `npx @lannguyensi/agent-preflight run .` can resolve the CLI directly
  (#101). The existing `preflight` and `preflight-mcp` executables remain
  available.

### Fixed

- Timed-out tests remain failures with the timeout duration in their message; incomplete output is not classified as a missing build artifact (#105). Removed the nonexistent library `main` entry and added `--version` to `preflight-mcp`.

- Upgrade the TypeScript-ESLint parser and plugin to 8.71.0, removing the development dependency path through globby, fast-glob and micromatch to vulnerable braces (CVE-2026-93687). ESLint 8.57 and the legacy ESLint configuration remain in use. The parser and plugin declare Node.js `^18.18.0 || ^20.9.0 || >=21.1.0`; their resolved eslint-visitor-keys 5.0.1 dependency requires `^20.19.0 || ^22.13.0 || >=24`.

- Explicit config errors let stderr drain before exiting with code 1, including large validation diagnostics and sandbox rejection messages.

- Secret detection validates an inherited `GIT_INDEX_FILE` independently of repository redirect variables. It keeps only an index whose real path is inside the selected worktree's own git directory; foreign indexes, symlink escapes and unresolvable paths are dropped. Raw path traversal and the required directory or regular-file type are validated before native canonicalization, so invalid file-parent or trailing-directory syntax cannot select a different usable root or index. The scan root is canonicalized before Git and filesystem consumers, including walk fallback; an unresolvable or non-directory root fails instead of reporting an empty pass. Physical resolution preserves symlink followed by `..` traversal, and Git uses the validated canonical index path; owned partial indexes reached through those aliases retain their selected file set. Owned temporary indexes used by partial-commit hooks and linked worktrees remain supported. Tests now distinguish ignored files from unclassifiable paths after a failed ignore batch and pin the filesystem-walk fallback when the target-directory ignore query fails.

## [0.9.0] - 2026-10-02

### Changed

- Secret detection inside a git work tree now enumerates files with `git ls-files -z --cached --others --exclude-standard` (tracked plus untracked-not-ignored) instead of walking the filesystem, so large gitignored directories outside the built-in skip list are no longer read (#98). Gitignored, untracked files are therefore no longer scanned and no longer produce non-blocking warnings; there is no opt-in. Deleted entries are skipped, symlinks are still not followed (neither a listed link nor a link standing in for any parent directory of a listed path: a path is read only when every directory on the way is a real directory), the skip-list and file-level filters apply to the listed set, submodules and nested repositories are not scanned (scan them from inside, also when pushes recurse into submodules). The ignore classification passes NUL-separated `./`-prefixed paths to `git check-ignore`, so a file name that looks like pathspec magic is classified as itself, and a path git cannot classify inside a work tree stays eligible to block instead of turning every finding into a non-blocking warning; only a directory that is not a git work tree keeps the "not a git repository" downgrade. Outside git, when git fails, when the listing cannot be trusted (the scanned directory is ignored by a parent repository, the work tree's top level does not contain it, or no listed entry exists on disk), the filesystem walk remains the fallback; every git call made by secret detection (listing, ignore classification, diff base and changed files) runs in one environment chosen once per run. Inherited `GIT_DIR`, `GIT_WORK_TREE`, `GIT_COMMON_DIR`, `GIT_PREFIX` and `GIT_INDEX_FILE` are kept when they select the repository that contains the scanned directory (hooks of linked worktrees and of bare repositories with a separate work tree) and removed when the redirect variables point at another repository (`GIT_INDEX_FILE` follows that decision and is not checked on its own), so a redirect to an unrelated repository cannot replace the scanned set or its classification. Inherited `GIT_LITERAL_PATHSPECS`, `GIT_GLOB_PATHSPECS`, `GIT_NOGLOB_PATHSPECS` and `GIT_ICASE_PATHSPECS` are always removed for secret detection: they select no repository and make `git check-ignore` fail. Two limits remain: "same repository" compares the common git directory, so the hook environment of one linked worktree is also accepted when a sibling worktree is scanned; and when only the environment defines the repository (no repository is discoverable without it), that repository's ignore rules decide what is listed. A side effect of not walking submodules: a finding inside one no longer makes `git check-ignore` fail and downgrade every finding to a non-blocking warning. Patterns, severity rules and diff-scoping are unchanged. See [checks.md](docs/checks.md#secret-detection-scanned-file-set).

### Fixed

- `passRegex` and `failRegex` now search the first and the last 65536 UTF-16
  code units of long combined output (the whole output up to 131072), so
  verdict lines printed at the end of long runner output are no longer missed
  (#97). Text in the omitted middle is still not searched, the head and the
  tail are matched separately so no pattern matches across the omitted part,
  and `passRegex` ignores the partial lines at the window's cut edges. The head
  part ends before the terminator of its last complete line, so a `passRegex`
  that consumes that terminator or requires text after it does not match
  there, which can only turn a pass into a fail. Lookarounds cannot see past a
  cut, so exclusions belong in `failRegex`. A `failRegex` searches both parts
  untrimmed and can still match a line partly cut at a window edge and veto.
- The `tdd-test-counterpart` check (#99) reported `pass` ("No checkable source
  files changed") for PHP- or Python-only changes, uncommitted work and
  multi-commit branches, which raised the confidence score. The changed-file
  set is now the diff against one base, the nearest trustworthy merge base of
  HEAD, so a branch pushed with `-u` still shows all of its commits. The
  candidates are local refs only: the base resolved by diff-scoped secret
  detection, `<remote>/HEAD`, `<remote>/main` and `<remote>/master` of every
  remote, and local `main` and `master` only when all of their commits are
  already on a remote. The current branch, its upstream and symbolic refs to
  them are never candidates. The branch's pushed copies `<remote>/<branch>`
  do not vouch for local `main`/`master`, and a secret-detection base that
  comes from the upstream copy is used only when no other merge base remains,
  so every unpushed commit is still checked. A merge base equal to HEAD is
  ignored, and the merge base with the fewest commits up to HEAD wins, so a
  fork branch is compared with `upstream/main` when that ref or a local `main`
  pulled from it exists. When the only candidates are stale the check can
  over-report; a default branch other than `main` or `master` is found only
  through `<remote>/HEAD`. A stacked branch is compared with its parent only
  while the parent is its upstream, otherwise with the nearest default
  branch, so an untested file from a pushed parent feature branch is
  reported. Working-tree and untracked changes are included. Files deleted
  within the compared range are ignored. When no merge base remains,
  `HEAD~1..HEAD` is used instead; when HEAD is a root commit or sits on a
  shallow boundary that range cannot be computed, and the limitation "diff
  range could not be determined (shallow clone or root commit)" is added,
  also when other changed files are visible; if no other changed file was
  found the check reports `skip` instead of `pass`. CI checkouts with
  `actions/checkout` default to depth 1, so set `fetch-depth: 0` when `tdd` is
  required. When the last
  commit is examined through `HEAD~1..HEAD`, a file committed in HEAD and
  deleted only in the working tree is still flagged. Only `.ts`/`.js` sources
  are checked; `.tsx`, `.jsx`, `.mts`, `.cts`, `.mjs` and `.cjs` are other file
  types. When files changed but none is a `.ts`/`.js` file (a PHP-only,
  `.tsx`-only, docs-only or config-only change) the check reports `skip` with
  the limitation "other file types not checked"; when source files of other
  types change alongside `.ts`/`.js` files the verdict stays as computed for
  the `.ts`/`.js` files and the same limitation is added. With no changed files
  at all the result stays `pass`. With `tdd` in `requiredChecks`, a change
  containing only non-`.ts`/`.js` files, or one whose diff range could not be
  determined and shows no other change, now blocks readiness because `skip` is
  not `pass`.

## [0.8.0] - 2026-10-01

### Added

- Command objects can use `passRegex` and optional `failRegex` to judge
  completed runs by combined output, including tools whose exit code is noisy.
  Timeouts, signals, spawn errors and exit 127 cannot pass this predicate.

## [0.7.0] - 2026-10-01

### Added

- `commands.lint`, `commands.typecheck`, `commands.test` and `commands.audit` accept command objects with `run`, optional `name`, `cwd` relative to `workingDir`, and `timeoutMs` up to one day. Existing strings and empty-list auto-detection remain supported; invalid explicit overrides fail visibly.
- Opt-in `requiredChecks` requires at least one actual result and all results passing for every named kind. Missing, disabled, skipped, warned, acknowledged or failed required checks block readiness; omitted or empty policies retain the existing gate and confidence calculation.

### Changed

- PHP tool paths honor Composer `config.bin-dir`. Auto-detected PHPStan and PHPCS use the nearest supported config through the Git root, or report a limitation when no config is found. Bare PHPUnit is no longer auto-run: configure the intended command or a Composer `test` script. See [checks.md](docs/checks.md#php-configuration-and-test-scope) for migration details.

- Measured and rejected the proposed narrow partial-build exemption (task
  ac5b94b3). The literal `tracked AND not ignored AND another populated
  declared output directory` condition left both motivating unbuilt shapes
  blocked. Of 15 corpus rows, only the mutual-exemption control changed:
  two committed, nonignored output directories exempted each other, turning
  a real failure into a build-required skip. The three committed-output
  controls and seven existing built partial-build fixtures stayed blocked. No
  production partial-build behavior changed; the portable corpus, candidate
  patch, normalized verdicts, and raw replay instructions live in
  `experiments/partial-build-exemption/`.

### Security

- Bumped `js-yaml` (transitive, via eslint) to 4.3.2, closing
  GHSA-2883-xcg3-v3hh.
- Bumped `hono` (transitive, via `@modelcontextprotocol/sdk`) to 4.13.7,
  closing GHSA-gqvv-2mrq-wpjv, GHSA-g6gw-c38x-mqfc and GHSA-crvj-82cr-hjcx.
- Bumped `vitest`, `@vitest/coverage-v8` and `@vitest/mocker` to 4.1.11,
  closing GHSA-82fw-gwwq-j7x9.
- Bumped `ip-address` (transitive, via `express-rate-limit`) to 10.7.2,
  closing GHSA-2vr4-cq9g-pvrc and GHSA-rpw4-54j3-4h4q.
- Bumped `brace-expansion` (transitive, via `minimatch`) to 5.0.12 and
  `fast-uri` (transitive, via `ajv`) to 3.1.8, closing
  GHSA-q2hr-2g5m-vwhr, GHSA-qhr7-859c-m2p7, GHSA-6j4f-fj2g-mc7p and
  GHSA-hrr3-gc8f-f4qj.

## [0.6.2] - 2026-09-10

### Changed

- The publish workflow now authenticates through npm Trusted Publishing
  (OIDC) instead of a token, and no longer needs the `NPM_TOKEN` secret.

- **`sanitizePathName` now escapes DEL, the C1 range and the Unicode line
  separators, narrowing the residual left open by task 4036f6b7 (task
  dd8258ca).** Measured at the base with node: `JSON.stringify` renders
  U+001F as `\u001f` (length 8, quotes included) but passes U+007F
  (DEL), the whole C1 range U+0080-U+009F (including U+009B, a CSI
  escape introducer some terminals honour), U+2028 and U+2029 through
  verbatim (length 3: just the quotes plus the raw character). Decision:
  narrowed, not accepted. `src/checks/git.ts`'s `sanitizePathName` now
  runs a second pass after `JSON.stringify` that renders that class as
  `\uXXXX` the same way the C0 range already is, so a `--setup`-produced
  path name carrying one of these code points can no longer smuggle a
  raw C1 escape sequence or a Unicode line terminator into the CLI's
  Limitations text. The comment above the function documents the
  narrowed class and supersedes the "not escaped and pass through"
  wording from task 4036f6b7. A new test in `tests/git-state.test.ts`
  pins a path name containing DEL, U+009B and U+2028 to the escaped
  rendering. No change to the C0 escaping, the backslash/quote
  side-effect, or the `MAX_PATH_NAME_LENGTH` truncation rule itself;
  the cap counts the escaped string's length, so a name carrying the
  newly escaped class now truncates earlier than before, and a cut
  can land inside a `\uXXXX` sequence, as it already could for the
  C0 class.

- **Cleaned up three lows accepted at the end of task b16ab5d8 (task
  4036f6b7).** `allPreExistingUntracked` (`src/checks/git.ts`) now reuses
  `isUntrackedOrIgnoredStatus` instead of testing `entry.status === "??"`
  directly, so an ignored (`!!`) pre-existing entry reads the same way an
  untracked one does (unreachable today, since the check never passes
  `--ignored`), matching the produced-paths branch a few lines below it;
  a test added to `tests/setup-clean-worktree.test.ts` covers a
  MIXED pre-existing set (one untracked entry alongside one tracked
  entry) to pin the fall-through to the plain "Repository has
  uncommitted changes" message, which previously was only pinned
  indirectly via the all-tracked control test. `sanitizePathName`'s
  comment now states, rather than leaves implicit, that reusing
  `JSON.stringify`'s escaping also renders a literal backslash or double
  quote in a path escaped (`\\`, `\"`); kept as-is (not narrowed to
  control characters only) since that's a harmless side effect of
  borrowing the escaper and narrowing it would add surface for no
  behaviour gain. No behaviour change to the snapshot rule itself.

## [0.6.1] - 2026-09-07

### Added

- **`PREFLIGHT_LOG_DIR` environment variable overrides the default
  failure-log directory (task 2e8bcc7e).** `defaultLogDir()` now honours
  `PREFLIGHT_LOG_DIR` when set to an absolute path (a leading `~/` is
  expanded to the home directory first, same as `.preflight.json`'s
  `logDir`), sitting between `.preflight.json`'s `logDir` (still highest
  precedence) and the `~/.agent-preflight/logs` default. A value that is
  still relative once expanded, or empty, or whitespace-only, is ignored
  with a warning naming the variable, printed once per repository run
  (once for `preflight run`, once per repository for `preflight batch`,
  since `runBatch` calls `runPreflight` once per discovered repo) rather
  than once per failing check. The warning is emitted once when the run
  starts, resolved alongside the log directory itself before any check
  executes, whether or not a check ends up failing. Lets a CLI run
  against a scratch fixture, or a parallel worktree sharing `$HOME` with
  other checkouts, isolate its failure logs without a `.preflight.json`
  edit. See README's log directory section for the full precedence
  table.

### Fixed

- **`--setup`'s own untracked install/build output no longer fails
  `clean-worktree`; a tracked file it modifies still does (task b16ab5d8,
  round 2: review finding F1).** `ensureProjectSetup` (`npm ci`, the build
  step) writes into the target worktree, and when the repo does not
  gitignore that output the tool's own `clean-worktree` check would then
  fail on the files `--setup` had just created, flipping `ready` to
  `false` for no real reason. `runPreflight` now snapshots `git status
  --porcelain -z` before `ensureProjectSetup` runs, and
  `runCleanWorktreeCheck` judges the check against that snapshot: a change
  present before setup still fails the check exactly as before. Of the
  paths absent from the snapshot (produced by setup), only UNTRACKED ones
  are excused, staying a `pass`, with the produced paths named in the
  check's `details` (`--json` and MCP) and in a `limitations` entry (shown
  by the CLI) recommending `.gitignore`. A TRACKED path setup modified or
  removed (a committed `dist/` file the build rewrote, `package-lock.json`
  rewritten by `npm ci`) still fails, naming the paths and recommending
  they be committed or untracked, with no `.gitignore` suggestion. Without
  `--setup`, or when the snapshot itself could not be taken (a git error,
  flagged via its own `limitations` entry), the check's behaviour is
  unchanged. Round 2 also moved the snapshot and its per-path comparison
  from the newline-based `git status --porcelain` text format to `-z`
  (NUL-separated) parsing, so a repository-controlled filename containing
  a literal newline or a literal `" -> "` substring can no longer be
  misread as a rename or corrupt the parsed path (review finding F4).
  Round 3 additionally names the paths (and adds the `.gitignore` remedy)
  when a SECOND `--setup` run finds that same untracked output already
  present in the pre-setup snapshot (left un-ignored, it now reads as
  pre-existing dirt and blocks, rather than the old undifferentiated
  message), adds a `limitations` entry to the TRACKED-path failure so the
  CLI shows the paths too (review round 3 finding N2), and sanitizes every
  path name emitted in a check message/limitation (control characters
  escaped, length capped) before interpolating it, so a repository-
  controlled filename can no longer forge extra output lines (review
  round 3 finding N3). See README's "`--setup` can run the build for
  you" section and `docs/checks.md`'s git-state row and Setup phase
  section.

## [0.6.0] - 2026-09-07

### Docs

- **Package-level partial-build rule, item 1: checked-in source declared as
  an artifact stays a documented cost, a narrower rule was tried and
  rejected.** A directory a package declares an artifact in that is actually
  checked-in source (an oclif-style `bin/` launcher beside a real `dist/`,
  an `exports` target inside a source tree) still counts as build output and
  blocks a never-built package; that cost stays open, no opt-out was added
  for it. A candidate fix -- exclude a directory from the read whenever it
  holds a git-tracked file -- was tried and rejected on the argument that
  actually holds: a tracked-file test cannot distinguish a checked-in source
  directory from a checked-in build-output directory (a committed `dist/`,
  a committed symlink standing in for one, a committed `.keep` placeholder
  that lets git carry an otherwise empty output directory), so a repository
  that commits its output would turn its blocking `fail` into the named
  `skip`, the exact false-green class this rule exists to prevent. An
  earlier draft of this rejection cited a flip count from a corpus of this
  package's fixtures and hand-built reproduction cases; that count is
  retracted: the corpus driver runs `git init && git add -A` with no
  `.gitignore` for any case, so every output directory already present
  before the build is git-tracked by construction, and the count measured
  "output directory present before the build" rather than "output
  directory checked in". Under realistic ignore rules the flips that
  survive are the checked-in stand-in shapes (a committed symlink or a
  committed file where the output directory belongs), the same class the
  argument above names; the exact count depends on the ignore-pattern
  convention and on where the filter sits, and is recorded with those
  parameters in the run files, not here. A narrower
  rule (tracked, AND not `.gitignore`d, AND another declared output
  directory of the same package is populated) was not measured and is not
  claimed to work. No production code changed.

- **Package-level partial-build rule, item 2: a declared output directory a
  build never fills stays a documented cost, no opt-out added.** An optional
  CSS export, a `types` directory a JavaScript-only build never writes, and
  similar shapes make the precondition hold forever no matter what else the
  package holds. No per-declaration opt-out was added to `.preflight.json`
  for it: every instance of the shape in this package's fixtures and
  hand-built reproduction cases was constructed to exercise this rule (the
  `single-package-second-output-dir` fixture and its reproduction
  siblings), no organically occurring instance is known, and one hand-built
  family does not by itself justify a `.preflight.json` surface; the cost
  is closed by fixing the declaration.
  No production code changed.

- **Package-level partial-build rule, item 3: the unreadable-output message
  is now pinned for `EACCES`, not only `ENOTDIR`.** A unit test chmods a real
  output directory unreadable (skipped when running as root, or when the
  platform does not enforce the mode) and asserts the message names
  `EACCES`. No production code changed: the message already carries whatever
  errno it observed.

- **Package-level partial-build rule, item 4: two declared output
  directories sharing a basename are now pinned as a unit case.** `a/dist`
  and `b/dist` under different parents are read as two separate
  directories, guarding against a future dedupe-by-basename regression. No
  production code changed: `packageOutputDirs` already dedupes by the full
  relative path, not `path.basename`.

### Added

- **`--setup` builds the repo before the test check when CI shows build-before-test** (agent-tasks c5810885). `ensureProjectSetup` (`src/checks/shared.ts`) runs `npm run build` when both hold: `package.json` has a `build` script, AND `.github/workflows/ci.yml` has a `run:` step invoking `npm run build`/`yarn build`/`pnpm build` earlier in the file than a step invoking the test script (`ciShowsBuildBeforeTest`/`workflowTextShowsBuildBeforeTest`). This is a best-effort, single-file, line-order read, not an Actions execution-graph evaluator: reusable workflows, job `needs:` graphs, and `run: |` block scalars are not modeled, and a build step in an unrelated job still reads as "before" a later test job. A miss costs only the extra manual `npm run build` this feature exists to avoid (`--setup` then behaves exactly as before, dependency install only); a false hit costs only a redundant rebuild. A `run:` step whose value is itself a shell comment, or that only echoes a string, is recognized and skipped. The build step has its own wall-clock budget, 300000 ms by default, overridable with the new `setup.buildTimeoutMs` in `.preflight.json` (the dependency-install setup commands keep their shared 120000 ms). A build that exits non-zero keeps the downstream test failure a blocking `fail` naming the exit code and the persisted build log; a build that exhausts the budget leaves the test check "not evaluated" (the named `skip` plus a limitation), never a blocker; after a successful build, any test failure is a genuine blocker. Trust boundary, documented in the README's Security note and `docs/checks.md`: under `--setup`, a `run:` line in the target repo's own workflow file decides whether that repo's `build` script executes locally, so `--setup` belongs only on repositories you already trust to run.

### Fixed

- **Every `runPreflight()`/`runShellCheck()` call under `tests/` that can
  reach a failing check now overrides `logDir`, and a structural guard
  keeps it that way** (task a53ff28e). The symptom that started this: a
  `tsc-lint-fallback-*.log` was found sitting in the real
  `~/.agent-preflight/logs`, left over from `tests/profiles.test.ts`'s
  "uses tsc as a lint fallback" case (its mocked `npx` only accepts
  `$1 == "tsc"`; under `set -euo pipefail` any other argument exits
  non-zero via `-e`, which is exactly the failure path `persistFailureOutput`
  writes out for). `ShellCheckOptions.logDir` (`src/checks/shared.ts`)
  falls back to the real default log directory whenever a call omits it,
  and `tests/profiles.test.ts` was missing the override on every one of
  its ten `runPreflight()` calls, unlike every other test file in the
  suite at the time.
  - All ten `tests/profiles.test.ts` calls now pass
    `logDir: path.join(repoPath, ".preflight-test-logs")`, the pattern
    `tests/build-required.test.ts` and `tests/workspace.test.ts` already
    used. The "does not run setup steps unless explicitly enabled" case's
    mocked `npm` script also gets a real stderr message on its failing
    branch (previously silent, so its failure carried empty output and
    never reached the log-persistence path at all), so the fix is
    mutation-testable.
  - A follow-up review pass found the same gap in two more files that
    target the live repo (`.`) with lint/typecheck/audit enabled:
    `tests/contract/integrations.test.ts` (all 10 cases) and
    `tests/integration/error-handling.test.ts` ("should handle missing
    repository path gracefully", "should handle empty configuration
    gracefully", "should handle repositories without package.json",
    "should handle repositories without tsconfig.json", "should handle
    concurrent preflight runs safely", "should handle disabled checks
    without errors", "should handle malformed command output gracefully",
    "should provide meaningful error context in check results", "should
    maintain JSON output contract even on errors" (9 cases total). Both files
    now create a temp `logDir` per test (`beforeEach`/`afterEach`) and
    pass it into every config object.
  - Every other `runPreflight()`/`runShellCheck()` call under `tests/`
    that genuinely cannot reach `persistFailureOutput` (every
    lint/typecheck/test/audit/custom-check toggle is `false`, or the
    check kind never routes through `runShellCheck` at all, e.g.
    `gitState`, `commitConvention`, `secretDetection`, `tdd`, or the
    `npm audit` classifier path) is now marked with an inline
    `// logdir-guard: <reason>` comment instead of silently relying on
    that being true forever.
  - New: `tests/setup/logdir-override-guard.test.ts` statically scans
    every `.ts` file under `tests/` (via the TypeScript compiler API,
    already a dependency) for `runPreflight(`/`runShellCheck(` calls whose
    options don't carry a `logDir` property (traced through variable
    declarations, `.logDir =` assignments, and `...spread`s) and have no
    `// logdir-guard:` opt-out in their enclosing test body; it fails
    naming `file:line` for each violation. This makes the class
    structural: `tests/setup/no-real-home-writes.globalSetup.ts`'s
    existing guard only catches a missing override after it has already
    written into the real log directory during a run; this one catches it
    at the call site before any check ever executes. Three self-check
    fixtures pin that the scanner actually discriminates (flags a bare
    call, clears once `logDir` is added, clears with an opt-out comment).
  - Separately, `tests/setup/no-real-home-writes.globalSetup.ts`'s existing
    `process.exitCode = 1` mechanism was re-verified against the currently
    pinned vitest 4.1.5: a real write during the run's window is correctly
    turned into a non-zero `npx vitest run` exit, not just a printed
    warning.

- **`preflight run --json` and `preflight batch --json` no longer truncate a large result envelope when stdout is a pipe** (task 0089e6f5). Both commands' `--json` path called `console.log(JSON.stringify(result))` immediately followed by `process.exit()`; writing to a pipe is asynchronous, so a payload bigger than the OS pipe buffer (commonly 64 KB / 65536 bytes on both Linux and macOS) only had its first chunk copied into the kernel synchronously before `process.exit()` tore the process down, and a reader on the other end (`preflight run --json | some-consumer`) saw a cut-off, unparseable JSON document -- confirmed directly: the same payload written to a regular file (no pipe-buffer limit there) came through complete, while the piped copy stopped at exactly 65536 bytes. The T-008 pathological-path-token fixture's 30000-segment token (agent-tasks c5810885) was measured under task 0089e6f5 and does not reach this: its full envelope is a few KB under the buffer on this repo's dev/CI platforms. Fixed by `writeJsonAndExit` (`src/cli.ts`), now used by both commands' `--json` path: the process exits only from the stdout write's own completion callback, so the whole payload is guaranteed to have reached the OS first, rather than exiting unconditionally right after scheduling the write. This also means a consumer piping either command's `--json` output must read stdout concurrently with the process running rather than waiting for it to exit first. A reader that closes the pipe early (`preflight run --json | head -c 100`) makes that write fail with EPIPE; direct measurement (Node 26, macOS, 25 runs across four reader shapes) found this always arrives at the write callback's own `err` argument, never as a `process.stdout` 'error' event, so the intended exit code (`0`/`1` from `result.ready`/`batchResult.notReady`) is kept from there. A `process.stdout` 'error' listener is still registered as a defensive fallback for a platform where the callback itself is never invoked, not because it is the path a real EPIPE takes here. Any other write failure (e.g. ENOSPC, EIO) writes a one-line diagnostic to stderr and exits non-zero instead of silently keeping the intended exit code or crashing with an uncaught exception. Both commands' non-JSON pretty-print paths still call `process.exit()` immediately after `console.log()` and are not touched by this fix.

- **A `npm-test` failure that only means "run the build first" is no longer a blocker** (agent-tasks c5810885). Reproduced against fixture repos in `tests/fixtures/`: a package whose test loads its own `dist/` output failed the default `npm-test` check with a bare `fail`/"npm test failed" in a fresh, unbuilt checkout, exactly the shape reported against a real repo whose CI always builds first. `runTestChecks` (`src/checks/test.ts`) now reports that as a named `skip` carrying the missing artifact and a remedy, and the decision is made by `evaluateBuildRequiredTestFailure` (`src/checks/shared.ts`) from three conditions that must ALL hold for EVERY package that failed. First, the filesystem precondition (`evaluateBuildPrecondition`): the package has a `build` script OF ITS OWN and at least one artifact it declares is missing on disk. A root fan-out (`npm run build --workspaces --if-present`) does not count for a workspace that has no build script: `--if-present` skips exactly such a workspace, and a fan-out without it would fail outright on one, so the workspace's own script is the only honest test. Declared artifacts are `main`, `module`, `types`/`typings`, `bin` (string or map values), the string targets of `exports` (subpath keys plus the `import`/`require`/`default`/`types` conditions, `*` patterns skipped) and the `outDir` of the package's own `tsconfig.json`, each resolved against the package directory, with Node's extension resolution applied to an extensionless entry point and a `dist/` fallback for a package that declares nothing. Second, corroboration (`findMissingArtifactEvidence`): that package's own output must blame the missing artifact, decided as a PATH rule rather than a text match. Every path-shaped token on a line (an absolute path, a `file://` URL, or a `./`/`../` specifier; a bare specifier such as `lodash` or `dist/index.js` is not one, since Node resolves those through `node_modules`) is resolved -- relative tokens against the failing package's own directory -- and accepted only when the resolved path IS the missing artifact, or is (or lies inside) the build-output directory that artifact identifies AND is itself not present on disk, is inside the repository, carries no `node_modules` segment, and belongs to the failing package rather than a neighbouring or nested one. Third, the package must not already be built (`evaluatePartialBuild`), which is a property of the PACKAGE and not of any one artifact: a package is PARTIALLY BUILT when any output directory it identifies holds an entry, or cannot be read at all. The directories it identifies are the directory of each declared artifact (`dist/index.js` identifies `dist`, a bare `dist` or a tsconfig `outDir` identifies itself, an artifact at the package root identifies none, since a whole package is not build output), plus `dist` when it identifies none of its own; a directory that canonicalizes outside the package is not read. Symlinks are resolved on both sides through the longest existing part of each path, so a package whose declared `dist` is a symlink to the directory its build really writes matches its own artifact; comparison is case-sensitive whatever the filesystem does; and a token past a hard bound (4096 characters or 256 path segments) is not resolved at all, since test output is untrusted input and every resolved path is walked segment by segment (an unbounded token used to abort the whole run with a `RangeError` and no JSON, which is now contained by an iterative walk, the bound, and a guard at the call sites that degrades an unanswerable corroboration to a blocking `fail` plus a `limitations` entry). That package-level condition is what keeps a PARTIALLY built package a blocker: a package can declare an artifact its build never emits (a `types` next to a JavaScript-only build, a dropped `exports` subpath, a `bin` that moved), so the precondition holds permanently while the real `dist/` is on disk and is what the tests load, and every failure of such a package -- a genuine runtime failure's own stack frame inside that built output, an `ENOENT` on an asset the build never copies, a `Cannot find module` for the never-emitted artifact itself -- used to corroborate as "not built yet" and stay `ready: true` even after a successful `npm run build`. Output already on disk means a build ran and did not produce the artifact, which no further build fixes, so such a package never downgrades. Reading the DIRECTORIES, and all of them, is what makes this a package property and covers the artifact reading as well (a declared artifact on disk necessarily makes its own directory non-empty): deciding it from the missing artifact's own directory read the wrong directory whenever a package declares output in more than one place, and both counter-shapes are ordinary -- a `main: dist/index.js` that is built beside a `types: dist/types/index.d.ts` that is never emitted (populated `dist/`, absent `dist/types/`), and `exports` naming `./dist/index.js` and `./lib/styles.css` where only `dist/` is written. Both are built, and reading one directory reported both as unbuilt and `ready: true`. The deliberate cost, unchanged in kind: any entry counts, so a STALE partial output directory (an older build missing a newly added entry), a checked-in file or `.keep`/`.gitkeep` placeholder, an OS or tool artefact such as a `.DS_Store`, and a file a test itself writes into the output directory during the run (the state is read at classification time, after the tests; nothing is snapshotted beforehand) all make the package read as partially built and block instead of skipping. So does a directory the package declares an artifact in that is not build output at all (a checked-in `bin/` launcher beside a `dist/` the build writes, an `exports` target inside a source directory), since the rule cannot tell source from output; there what fixes it is the declaration, not a build. A declared directory under `node_modules` is never read, the same rule the corroboration applies to paths: installed dependencies say nothing about whether the package was built. The remedy is otherwise the same build, and blocking is the safe direction for a verdict that opens push gates. The directory read goes through the filesystem, so on a case-insensitive filesystem a differently-cased declaration (`Dist/index.js`) reads the real `dist/`, which is the opposite of the case-sensitive PATH comparison in the corroboration and deliberately so: one asks the OS what is on disk, the other compares two strings. An output path that exists but cannot be read as a directory (a `dist` that is a FILE, a permission error) leaves the state unproven, which counts as built (the safe direction) and is reported as what it is (`could not be read (ENOTDIR)`) rather than as entries nobody counted, and that message claims nothing about what the output contains: it names the state, the artifact and the remedy (make the path a readable directory, then rebuild). The blocking message names the directory that decided it -- not necessarily the missing artifact's own -- the artifact, and the rebuild remedy, and it is used only when the failure actually names a path in that package's output; a partially built package whose failure names nothing of the kind keeps the plain "a declared build artifact (X) is missing, but the failure does not name it" sentence. That covers both real shapes, a package's own guard printing `<abs>/dist/index.js is missing` with no error prefix and Node's own `Cannot find module './dist/index.js'`/`ENOENT ... open '<path>'`, without either being decided by a substring: an earlier substring form accepted a stale relative require in an unbuilt package, a dependency missing under `node_modules/<lib>/dist/`, another workspace's artifact, and any runner stack frame through `node_modules/vitest/dist/`, each of them hiding a genuinely broken package behind `ready: true`. What stays indistinguishable by construction, and is documented rather than claimed away: a package with NO output on disk at all (every output directory it identifies absent or empty), failing on a path inside one of them a build would not create either (a stale reference to a renamed `dist/old.js`), which nothing on disk separates from "not built yet" until a build has run -- and the remedy the skip names resolves it either way, since after the build the output directory holds entries. No condition alone downgrades anything: without the precondition, one output line could hide a genuine failure (the previous, text-only classification did exactly that); without the corroboration, every failure in an unbuilt checkout would be downgraded, including in a package that compiles to `dist/` but runs its tests from source; and without the package-level condition, a package whose build never emits one of its declarations stays `ready: true` for every failure it ever has. An npm-workspaces fan-out is split per workspace (`splitWorkspaceSegments`, which now excludes the root package's own `> name@version script` preamble by identity and understands scoped names) and each failing workspace is resolved to its directory by package name, so one unbuilt workspace can never hide a different, genuinely broken one. Negative controls, each with a fixture: no build script anywhere; artifacts all present (including a module error for another file inside an already-built `dist/`); an unbuilt package whose failure does not name the artifact; a mixed monorepo in either workspace order; an unbuilt package failing on a stale relative require into its own source tree, alone and next to an unbuilt workspace; a missing dependency reported by a `node_modules` path whose tail equals the declared artifact; a package declaring no entry points whose assertion failure only carries a runner frame through `node_modules/<runner>/dist/`; a workspace corroborating on a neighbour's artifact; a workspace with no build script of its own under a root `--if-present` fan-out; an unparseable (JSONC) `tsconfig.json` whose failure names a directory other than the fallback artifact; seven partially built packages (a never-emitted `types`, a dropped `exports` subpath, a `bin` the build never emits while the test loads exactly it, a stale `types` next to a template the build never copies, that shape again as a workspace under a root `--if-present` fan-out, a `types` in a NESTED directory (`dist/types/`) beside a populated `dist/`, and an `exports` target in a SECOND output directory (`lib/`) beside a populated `dist/` -- the last two being exactly the shapes a per-artifact reading got wrong), each asserted in BOTH states: the named skip while nothing is built at all, a blocking `fail` after a successful build, and still that after a second build. Five of them name an absent path in their own output and are reported with the directory, the artifact and the remedy; the two whose failure is a genuine bug inside the live `dist/` (so the only path they name IS on disk) keep the plain "the failure does not name it" sentence, which is pinned in both directions; a package whose output directory holds a single placeholder file (blocking) next to the same fixture with an EMPTY output directory (the named skip); and a failing test printing a 30000-segment path token, asserted to leave the classification answering and the test failure the blocker (the CLI's own former 64 KB stdout truncation on such output was a separate, pre-existing limitation, fixed under task 0089e6f5). A package whose declared `dist` is a symlink to its real output directory has a fixture too, in both states, plus the third state where the `.keep` that lets git carry its empty output directory is left in place and the package therefore reads as partially built. The remedy names `npm run build` and `--setup` when the failing unit is the root package or the root build script fans out over the workspaces (the only cases where `--setup`'s root-level build reaches them), and a workspace-scoped `npm run build -w <name>` (or `--workspaces --if-present` for several) otherwise, so it never names a no-op. Scored exactly like any other `skip` (see `docs/confidence-scoring.md`): counted in the confidence denominator but not the numerator, plus the usual 0.03 `limitations` penalty; never scored as a `pass`. Scoped to the default auto-detected `npm run test` check; a `commands.test` override in `.preflight.json` is not classified.

- **TDD counterpart checks now compare paths relative to `workingDir`.** Git
  diff paths were repository-root-relative while discovered tests were
  target-relative, producing false missing-test warnings for nested packages.
  The check now resolves the real git/worktree root, rebases changed sources
  into the evaluated target, and excludes sibling paths by directory segment.

- **`setup.buildTimeoutMs` now rejects non-finite, non-integer, non-positive
  or absurdly large values instead of clamping** (task 17d1851f). Every
  config field ending in `TimeoutMs` (currently the only one is
  `setup.buildTimeoutMs`; `pickTimeoutMs` in `src/config.ts` is the one shared
  validator every such field goes through) previously accepted any positive
  number, including `1e21`, which Node's timer APIs would then silently clamp
  to about 24.8 days or 1 ms depending on the API rather than honoring the
  configured value or erroring. `pickTimeoutMs` now drops (warn-and-drop, so
  the default applies) any value that is not a finite, integer, positive
  number no greater than a new named upper bound, `MAX_TIMEOUT_MS` (86400000
  ms, one day), naming the field and the accepted range in the warning.

## [0.5.0] - 2026-09-04

### Added

- **AWS credential detection, round 2 boundaries and coverage** (agent-tasks 9ef05069, fix-round and R2 review). The AWS access-key-ID prefix set was widened from `AKIA` alone to `AKIA`/`ASIA`/`ABIA`/`ACCA`/`A3T[A-Z0-9]` (matching gitleaks/detect-secrets), and the secret-value patterns gained identifier variants (`secretAccessKey`, `secret_access_key`, `aws_secret_key`, bare `secret_key`) plus a quoted-key fix for generic `api_key`/`token`/`secret`/`password` assignments. This fix-round pins the review-round boundaries: every 40-char-value pattern now end-anchors consistently so a longer session token/JWT sharing the first 40 characters is not misread as a 40-char AWS secret; the bare `secret_key` alternative now requires a standalone identifier boundary that permits leading hyphens (CLI flag / YAML dash forms `--secret-key=`, `-secret_key:` are detected) while blocking underscore-suffixed env-var cases (`MY_SECRET_KEY`/`jwt_secret_key` do not match — that broader identifier family is out of scope for an AWS-named pattern); and the quoted-key generic patterns' known false-positive class against JSON/YAML fixtures (OpenAPI specs, Postman collections, recorded HTTP responses) is documented in code and pinned by tests rather than exempted, with `secretAllowlist` / `pragma: allowlist secret` remaining the escape hatch. See `src/checks/secrets.ts` for the full per-decision rationale.

### Fixed

- **`npm audit` in the audit check is now bounded, and an audit that did not answer is reported as `skip`, not `warn`**. The npm branch of `runAuditChecks` (`src/checks/audit.ts`) previously ran `npm audit --json` with no timeout and read only its exit code and `metadata.vulnerabilities`, so a registry advisory-endpoint outage could hang the whole preflight run and, once it did return, was misread as `warn` (a non-zero exit with zero counts) rather than as "not evaluated". The npm call now goes through an exported `npmAuditRunner` object with a 90s timeout, and its result is classified in a fixed order: a parsed report carrying `metadata.vulnerabilities` is judged purely on its own counts (`pass`/`fail`/`warn`) whatever else npm printed, even for a run that was killed at the timeout after writing it; a timeout with no parsable report is `skip`; exit 0 without such a report stays `pass`; and a non-zero exit without such a report means the audit did not answer, which is `skip` with a message naming the cause and one `limitations` entry. `ready` is unaffected, and a skipped check is not counted toward confidence the way a `pass` is.

  The direction of that last rule is deliberate, and is the substance of this change: registry-side failures are **not** enumerated. npm's output for an unreachable or failing registry carries no `error.code` at all (the reason sits in a top-level `message`, `error.summary`/`error.detail` are empty, and an HTTP-status answer adds a top-level `statusCode`), and its exact shape varies with the transport failure and with the npm version, so any list of codes or message fragments silently misclassifies whatever it failed to anticipate. Earlier attempts at such a list produced both failure modes in turn: matching outage markers anywhere in the output turned real findings into `skip` (fail-open), and splitting error envelopes by `error.code` turned every real registry outage into `warn "unknown error"` (fail-shut). Only the other side of the split is enumerable, so only it is enumerated: an `error.code` of `ENOLOCK`, `EUSAGE`, `EAUDITNOPJSON`, `EAUDITNOLOCK`, `ENOAUDIT`, `EJSONPARSE`, `ENOENT`, `EACCES`, `EPERM` or `ENOTDIR` is npm refusing to run the audit locally, and stays a `warn` naming that failure (a repo with no lockfile, the normal case for a yarn/pnpm repo or one not yet installed, is unchanged). Everything else on a non-zero exit without a report degrades to "we did not learn anything" instead of to a fabricated finding. The cause text in the message and the limitation is npm's own: the payload's top-level `message`, else the envelope's summary or code, else the marker-bearing stderr line, else the exit code. Markers are only ever used to pick that text, never to decide an outcome.

  `npmAuditRunner` is a documented test seam: the test suite spies on it instead of shelling out to the real registry, and CI's `npm ci` now runs with `--no-audit --no-fund` so its own implicit audit no longer depends on registry reachability either. `tests/audit.test.ts` replays recorded real `npm audit --json` failure payloads (a refused connection, an unresolvable registry host, and a registry answering HTTP 503, across two npm majors whose advisory endpoint paths differ) rather than hand-written approximations, alongside negative controls that pin each boundary: a real finding whose stderr carries a network-errno warning stays `fail`, a marker token inside the report body stays `fail`, a clean exit-0 report with a stderr retry warning stays `pass`, exit 0 with empty or non-JSON output stays `pass`, an errno-shaped `error.code` is `skip`, and a local usage code is `warn`.

## [0.4.1] - 2026-08-20

### Fixed

- **`loadConfig()` no longer crashes the CLI on a malformed `.preflight.json` field** (task 850903cb). `JSON.parse(raw) as Partial<PreflightConfig>` previously trusted the parsed shape with no runtime check, so e.g. `logDir: 123` reached `expandLeadingTilde()`/`path.isAbsolute()` in `runner.ts` and threw `TypeError: value.startsWith is not a function`, crashing the whole run. `src/config.ts` now hand-rolls a field-by-field type check (no schema library) covering every `PreflightConfig` field: a field whose value has the wrong type is dropped (falls back to `defaultConfig()`'s value via the existing `mergeConfig` merge) and reported via `console.warn`, instead of being merged in as-is. Nested objects (`checks`, `setup`, `commands`, `sandbox`) are validated sub-field-by-sub-field so one malformed sibling doesn't drop the whole object; `customChecks[]` entries are validated individually so one malformed entry is dropped without discarding the rest of the array. A top-level JSON value that isn't even a plain object (array, string, etc.) invalidates the whole file. Valid configs are unaffected: every field that already matches its declared type passes through exactly as before. The new `validateConfig()` and `ConfigValidationResult` are exported from `src/config.ts`. **Fix-round (review of task 850903cb):** `checks.secretDetection`/`checks.ciSimulation` are now validated the same boolean-or-object way as every other `checks.*` toggle instead of being dropped when object-shaped (dropping them had made a `checks.secretDetection: { acknowledge: "..." }` in `.preflight.json` invisible to `runPreflight`, so the D-013 "not supported, use `secretAllowlist` instead" `limitations` entry, see `runner.ts#checkSecretDetectionAcknowledgeIgnored`, could never actually fire from a config FILE, only from a config built programmatically); it is reachable again. An unrecognized key, at the top level or inside `checks`/`commands`/`sandbox`/`setup`, is now warned about by name (e.g. a typo'd `"chekcs"`) instead of being silently dropped with no signal at all; still warn-only, never a reject, so a config written for a newer version of this field set still loads under an older one.

## [0.4.0] - 2026-08-18

### Added

- **MCP server (`preflight-mcp`)** (task 91953eae). `src/mcp.ts` / `dist/mcp.js`, stdio only, registered via `claude mcp add preflight -- preflight-mcp`. Exposes `preflight_run({ repoPath, ciSimulation?, noAudit?, noSecrets? })` and `preflight_batch({ root, only?, exclude?, noAudit?, noSecrets? })`, calling `runPreflight`/`runBatch` directly (no CLI shelling) and returning the exact structured JSON `preflight run --json` / `preflight batch --json` produce. Both tool descriptions carry two pinned warnings: the existing "`ready:false` means this PR will likely break CI; do not merge" guidance, and (fix-round finding, review of PR for task 91953eae) that the target repo's `.preflight.json` can define shell commands (`customChecks[].command`, `commands.lint`/`typecheck`/`test`/`audit`) these tools will execute — only point them at trusted repositories. A `repoPath`/`root` that doesn't exist, or exists but isn't a directory, returns a structured tool error instead of crashing or leaking a raw `ENOTDIR`. Both tools send periodic `notifications/progress` pings (~10s) while a check is still running, for clients that attached a `progressToken` (e.g. via an `onprogress` callback) — surviving the MCP SDK's 60s default request timeout on a long `preflight_run`/`preflight_batch` additionally requires the client to pass `resetTimeoutOnProgress: true` (or a raised timeout), a separate switch from just attaching the token; see README "MCP server" for details.
- **`@modelcontextprotocol/sdk` accepted as a production dependency** (89 additional transitive packages, measured via a `package-lock.json` diff with/without the dependency), for the `preflight-mcp` stdio server above. Deliberate trade-off, not an oversight: the feature is stdio-only (no new attack surface beyond what `preflight run`/`preflight batch` already have on the CLI), `npm audit` is clean on the added tree, and it's consistent with this org's other MCP servers (e.g. `codebase-oracle`) already carrying the same dependency. Tracked by the normal CVE-Sweep process going forward, same as every other production dependency.
- **`PreflightConfig.logDir`** (task 016425e6, follow-up to the 0.3.0 fail-log feature / PR #45). Wired through every check runner that persists failure logs (lint, typecheck, test, audit, custom), so operators can override the default `~/.agent-preflight/logs` per repo via `.preflight.json`. A relative value resolves against the repo root, not `workingDir` and not `process.cwd()`; a leading `~/` expands to the home directory.
- **Secret-detection test-fixture downgrade** (agent-tasks b31065cc). A secret-shaped finding whose matched VALUE starts with `test-`/`test_`/`dummy-`/`dummy_`/`fake-`/`fake_`, and whose file lives under a directory literally named `test` or `tests`, is downgraded from `fail` to a non-blocking `warn` — even when the current change introduces it. Deliberately narrow on both axes (exact-segment directory match, value-anchored prefix) so a realistic secret is never masked; see the README's "Secret detection: obvious test-fixture values don't block" section.
- **`checks.<kind>.acknowledge`** (agent-tasks b31065cc). Any `checks.*` toggle except `ciSimulation`, `secretDetection`, and `custom` can be set to `{ "acknowledge": "<non-empty reason>" }` instead of `true`/`false`, downgrading a `fail` on that check kind to a non-blocking `acknowledged` status carrying the reason, visible in `checks[]`, `message`, and `limitations` (never in `blockers[]`/`warnings[]` — see "Deliberate boundaries" in the README). A missing/non-string `acknowledge` value is rejected, reported in `limitations`, and leaves the check blocking. See the README's "Waiving a permanently-failing check" section for the full contract.
- **AWS credential detection in secret-detection** (agent-tasks 211f559c). `SECRET_PATTERNS` had no AWS coverage at all, so a file containing an AWS access key ID plus an `AWS_SECRET_ACCESS_KEY` assignment passed with zero findings. Two patterns added: `AKIA[0-9A-Z]{16}` (an AWS access key ID's fixed shape, no surrounding keyword required — added to `HIGH_CONFIDENCE_PATTERNS` alongside the existing `ghp_...`/PEM entries, so it is never downgraded by the test-fixture heuristic), and an `AWS_SECRET_ACCESS_KEY`-style identifier (any `_`/`-`/camelCase separator, case-insensitive) assigned a 40-char base64-ish value, anchored to the identifier so it cannot fire on an arbitrary 40-char string with no AWS-shaped key name on the line. Deliberate decision: AWS's own canonical documentation example access key ID matches `AKIA[0-9A-Z]{16}` and is **not** exempted — same hard-line, no-exemption treatment the existing `ghp_...`/PEM patterns already get; use `secretAllowlist` or an inline `pragma: allowlist secret` comment for a deliberately-committed example. **Hardened in review (fix-round, agent-tasks 211f559c):** the `AKIA` pattern is now boundary-anchored (`(?<![A-Z0-9])AKIA[0-9A-Z]{16}(?![A-Z0-9])`) in both `SECRET_PATTERNS` and `HIGH_CONFIDENCE_PATTERNS`, so it no longer fires on `AKIA...` merely embedded inside a longer uppercase/digit run (e.g. a base32-style build hash); and the secret-access-key assignment pattern now allows an optional closing quote directly on the identifier, so a quoted-key serialization (`"aws_secret_access_key": "<value>"` in JSON or quoted YAML) is detected too, not just an unquoted `key: value`/`key = value` form.

### Changed

- **Fail-log hardening: pid in filename, name-key rotation sort, stricter failure-marker matching** (task 016425e6, follow-up to the 0.3.0 fail-log feature / PR #45). The persisted-failure-log filename now includes `process.pid` (`<check>-<epoch-ms>-<pid>-<sequence>.log`) so two different `preflight` processes failing the same check in the same millisecond no longer collide — the previous scheme was only collision-free within a single process. `rotateLogFiles` now sorts by the filename's own `(epochMs, pid, sequence)` key instead of `statSync` mtime, which is both deterministic (no more races with other tools touching mtimes) and avoids a stat syscall per log file. `FAILURE_LINE_PATTERN`'s bullet markers (`×`, `✗`, `❯`, `●`) now require trailing whitespace, narrowing accidental matches on glyphs glued to unrelated text; this only affects which lines are highlighted in the informational `details` array on an already-failing check; it never touches `ready`, `confidence`, or pass/fail status.
- **Legacy pre-pid log filenames (`<check>-<epoch-ms>-<sequence>.log`, written by agent-preflight <0.4.0) are drained by rotation again, not orphaned.** The stricter own-file pattern above stopped matching that older two-segment shape, so any log left over from before this change would sit in the directory forever instead of aging out through the normal 20-file cap. Rotation now also recognizes the legacy shape, sorting it in by a synthetic `[epochMs, 0, 0]` key alongside current-format files. This is a one-time drain: once a legacy file rotates out, nothing writes that shape again.
- **`OWN_LOG_FILE_PATTERN` / `LEGACY_LOG_FILE_PATTERN` now require a 13-plus-digit epoch group** (task 016425e6, fail-log hardening review). The prior width-unbounded `\d+` matched any dash-number-count shape, so a foreign file dropped into the log directory by another tool, e.g. `nginx-2026-08-17.log` or `backup-2026-08.log`, was misclassified as this feature's own and became eligible for silent deletion by rotation. Real `Date.now()` values are 13 digits for the lifetime of this feature, so the guard rejects short numeric groups like a calendar year or month while accepting every genuine epoch-ms timestamp.
- **Secret-detection test-fixture downgrade hardened against two false negatives found in review of agent-tasks b31065cc.** `TEST_FIXTURE_VALUE_PATTERN` is now anchored to the FIRST `:`/`=` in the matched text: the prior unanchored pattern searched the whole matched text for any separator followed by a fixture-looking prefix, so a value with an inner separator — e.g. `password = "db://u:S3cretPr0d:test-1"` — matched on the embedded `:test-` and was wrongly downgraded, masking a real password. Separately, a new `HIGH_CONFIDENCE_PATTERNS` subset (the `ghp_...` and `-----BEGIN ... PRIVATE KEY-----` shapes) is now re-checked against the full line after a match, forcing `testFixture: false` regardless of which (possibly weaker) `SECRET_PATTERNS` entry actually won and regardless of the matched value's own prefix — `SECRET_PATTERNS` is checked in order and `scanDir` stops at the first match per line, so e.g. `TOKEN = "test-ghp_<36 chars>"` under `tests/` previously matched the earlier, weaker `(?:secret|token)` pattern and never even reached the `ghp_` check, downgrading a real GitHub token dressed up with a `test-` prefix. `isTestPath` also now checks only directory segments (`relPath.split("/").slice(0, -1)`) instead of every path segment, so a file merely NAMED `tests` (e.g. `bin/tests`), rather than living under a `test`/`tests` directory, no longer qualifies.
- **`checks.secretDetection.acknowledge` no longer waives anything (Orchestrator decision D-013, review of agent-tasks b31065cc).** `secret-detection` is removed from the internal kind→config-key map the acknowledge mechanism uses, alongside `ciSimulation` and `custom` — unlike those other check kinds, one `acknowledge` reason would have blinded every *future* secret-detection finding for the run, not just the one an operator actually reviewed. `PreflightConfig.checks.secretDetection` is now a plain `boolean` (matching `ciSimulation`); a configured-but-now-inert `{ "acknowledge": ... }` is reported once in `limitations`, pointing at `secretAllowlist` / the inline `pragma: allowlist secret` comment as the finding-scoped alternative, instead of being silently ignored.
- **`preflight batch`'s pretty output now flags acknowledged checks.** Acknowledged checks never appear in `blockers[]`/`warnings[]`, and batch's one-line-per-repo summary previously showed nothing to indicate a waiver was in play. A repo's line now appends `[n acknowledged]` when it has one or more acknowledged checks. The `agent-preflight`-named skill template (`templates/skills/agent-preflight/SKILL.md`) now also instructs consumers to scan `checks[]` for `status: "acknowledged"` and report it alongside blockers/warnings, rather than only quoting `blockers`/`warnings`.
- **A rejected `checks.<kind>.acknowledge` is now reported once per config key, not once per underlying `CheckResult`.** A config key such as `test` can back several results (one per `commands.test` entry); the rejection message previously embedded the individual check's name, so a malformed acknowledge on a multi-command check kind produced one near-duplicate `limitations` line per command instead of one.

### Fixed

- **Test suite no longer writes into the real `~/.agent-preflight/logs`** (task 086ac782, follow-up to the `PreflightConfig.logDir` rollout above). `tests/integration/critical-path.test.ts` (6 call sites, real `npx tsc` failing on a fixture with no local TypeScript), `tests/workspace.test.ts` (2 call sites, deliberately broken nested `npm run lint`/`test`), and the remaining uncovered `runShellCheck()` calls in `tests/runShellCheck.test.ts` (7 call sites) were spawning real failing shell commands without overriding `ShellCheckOptions.logDir`/`PreflightConfig.logDir`, so every full suite run wrote 12 real files into the operator's actual home directory, contradicting the `logDir` docblock ("Tests MUST override this to a temp directory"). All 15 call sites now route to a temp directory nested inside each test's own fixture repo path, cleaned up by the existing `afterAll`. Added a Vitest `globalSetup` (`tests/setup/no-real-home-writes.globalSetup.ts`) that snapshots the real log directory before the run and fails the whole run (verified via a grep-checked mutation probe: removing a `logDir` override reliably turns the run red) if any test writes into it during the run, structurally guarding against this class regressing.

## [0.3.0] - 2026-07-18

### Added

- **Failing shell checks now persist their full stdout+stderr to a log file and lead `details` with parsed failure lines** (PR #45). A failing `runShellCheck` (both the non-zero-exit branch and the timeout/error catch branch) previously truncated `details` to the raw first 10 output lines, discarding the rest — no consumer could recover a failing test's name or the full log, which is exactly the useless one-line diagnosis harness#356 hit on `npm-test`. The complete interleaved output is now written best-effort to `<logDir>/<check>-<epoch-ms>-<sequence>.log` (default `~/.agent-preflight/logs`, injectable per call via the new `ShellCheckOptions.logDir`; a per-process sequence number keeps same-millisecond failures of the same check from colliding), and `details` now lead with `full output: <path>` followed by up to 10 parsed vitest/jest failure lines (`FAIL `, `×`, `✗`, `❯`, `●` markers). When no marker matches or the log write fails, `details` falls back to the previous first-10-lines behavior, so a logging failure can never mask or alter the check's own result. Only the 20 newest logs matching this feature's own `-<epoch-ms>-<sequence>.log` naming are kept (`rotateLogFiles`); files any other tool drops into the same directory are never touched. The pass path, limitation classification, timeout handling, and exit-code semantics are unchanged.

### Fixed

- **Two pre-existing macOS-only failures in `profiles.test.ts`** (PR #45). `does not run setup steps unless explicitly enabled` relied on a bare failing `[[ -f ... ]]` propagating through `set -e` in its fake-npm fixture; bash 3.2.57 (macOS system bash) does not terminate on that construct, so the fixture fell through to exit 0 and the check reported a false pass. `resolves workingDir before running checks` compared the child's reported cwd against the literal `os.tmpdir()` path, which macOS resolves through the `/var` → `/private/var` symlink, so the string comparison always failed. Both fixes are test-only and behavior-preserving (Linux CI was already green); their absence had left this repo's own `preflight` gate reporting `not ready` on a spurious `npm-test` failure.

### Docs

- README documents the new `~/.agent-preflight/logs` persisted-failure-log side effect and its keep-last-20 rotation (PR #45).

## [0.2.1] - 2026-06-09

Security release closing the 2026-05-30 audit findings. The headline is a fail-closed fix to preflight's own audit and secret checks: high-severity CVEs and several secret patterns were silently downgraded to warnings. No new features (the solution-acceptance gate explored in PR #34 was reverted in PR #35 and is not part of this release).

### Fixed

- **`npm-audit` now fails on HIGH-severity CVEs, not just critical** (PR #36). The check counted only the `critical` bucket, so HIGH CVEs were downgraded to a non-blocking warning even though `npm audit` exits non-zero, contradicting the documented contract in `docs/checks.md` (audit fails on high-severity findings). It now reads the `high` bucket too and fails when `critical + high` is non-zero. The parse-failure path is preserved: a registry or parse error leaves both counts at 0 and stays a warning.
- **Secret detection closes three gaps** (PR #38). The line-wide negative lookaheads are dropped from `SECRET_PATTERNS`, so a trailing `example` / `here` / `todo` no longer suppresses a real secret (placeholder filtering stays scoped to the matched value via `PLACEHOLDER_PATTERNS`). The diff-base invocation gains `--relative` so diff paths line up with findings when run from a subdirectory (previously findings were silently downgraded to warnings). The text-extension allowlist is inverted to a binary-extension denylist, so every non-binary file is scanned, including `.pem` / `.key` / `.crt` and extensionless `id_rsa`, with a 2 MiB size cap.
- **Neutral strict-mode wording for the secret-detection blocking message** (PR #33). The message hardcoded "introduced by this change", which is wrong under `secretDetectionStrict: true` where the blocking set also includes pre-existing findings in untouched files.

### Changed

- **Removed stale planforge / scaffoldkit bootstrap artifacts** (PR #37).

## [0.2.0] - 2026-05-20

### Changed

- **Secret detection is now git-aware: a hit blocks only when the secret can actually reach the remote** (agent-tasks 6c717d8d). Previously any pattern hit produced `status: "fail"` (a hard blocker) regardless of git status, so a gitignored `.env` holding real credentials — the normal, correct state — blocked preflight, and a secret in an unrelated pre-existing file blocked a change that never touched it. The check now classifies each finding: a file that is gitignored AND untracked, or a `.md` documentation file, or any finding when the directory is not a git repository, is reported as a non-blocking `warn`; only a tracked or untracked-but-not-ignored file (one that can be committed and pushed) is a `fail`. The gitignored-and-untracked set is resolved with a single `git check-ignore --stdin` call over the finding files — `check-ignore` without `--no-index` never lists a tracked file, so it returns exactly the "cannot leak via git" set. A genuine secret committed to a tracked source file still fails.
- **Secret detection is now diff-scoped: a committable finding blocks only when the current change introduced it** (agent-tasks 1b93636a). On top of the git-aware tiering above, a finding in a committable file is a `fail` only when the file was changed by the current branch — measured against the merge-base with the upstream / default branch, and including uncommitted working-tree edits and new untracked files. A secret in a tracked file the branch never touched is reported as a non-blocking `warn`: it is real and surfaced, but it is not this push's regression and should not block an unrelated change. When the merge-base cannot be resolved (orphan / detached branch, no upstream and no default branch) the check fails safe and treats every committable finding as blocking. The new `secretDetectionStrict: true` config opts out of diff-scoping entirely — every committable finding is a `fail` regardless of which branch touched it.

### Added

- **`secretAllowlist` in `.preflight.json` and inline `pragma: allowlist secret` comments** (agent-tasks 6c717d8d). Secret detection previously had no suppression path, so an intentional demo/example key could only be silenced by deleting it. `secretAllowlist` accepts repo-relative paths, `path:line` pairs, and `*`-globs; a finding matching any entry is dropped. Alternatively, a line carrying a `pragma: allowlist secret` comment (the detect-secrets convention, comment-style agnostic) is skipped. The scanner now reports findings as `path:line` so a specific line can be allowlisted.

## [0.1.2] - 2026-05-18

### Fixed

- **Secret detection no longer false-positives in framework build dirs.**
  Bundler output (Next.js, Nuxt, SvelteKit, Gatsby/Parcel cache,
  Turborepo cache) routinely contains hashed identifier strings that
  match the `secret/token` heuristic, blocking preflight on every
  project that has run `next build` / `npm run dev` locally. `SKIP_DIRS`
  now also excludes `.next`, `.nuxt`, `.svelte-kit`, `.cache`,
  `.parcel-cache`, `.turbo`. These are always gitignored and
  rebuildable, so a secret that only lives inside them never reaches
  the remote, which is the contract this gate is protecting. Two new
  test cases in `tests/secrets.test.ts` cover the skip (including a
  nested `apps/web/.next/...` case for recursion depth) plus a
  mirror-image source control that asserts the same string in a non-
  skipped path still trips the detector.

## [0.1.1] - 2026-05-17

### Fixed

- **Wrapper-script "tool not installed" is now a limitation, not a fail**
  (PR #27). `npm run lint` / `npm run test` / `npm run typecheck` (and the
  analogous `composer run ...` invocations) previously surfaced as real
  blockers when the underlying tool (eslint, vitest, tsc, phpstan) was
  not installed, even though the missing toolchain is a setup issue and
  not a code issue. The new opt-in `treatToolNotFoundAsLimitation` on
  `runShellCheck` reclassifies these as limitations based on the specific
  shell error patterns (`: command not found`, `: Permission denied`);
  deliberate non-zero exits (including the existing workspace-script
  `exit 127` contract) remain real fails. Seven new test cases in
  `tests/runShellCheck.test.ts` cover the branches.

### Docs

- Open source surface added: LICENSE, CODE_OF_CONDUCT, CONTRIBUTING,
  SECURITY, plus issue + PR templates (PR #26).
- README cross-links harness as the canonical hook-wiring consumer of
  agent-preflight (PR #25).
- `git-batch-cli` inspiration link redirected to its new home in
  `agent-dx` (PR #24).
- README "60-second hook" rewrite + supporting prose moved into `docs/`
  (PR #23).

## [0.1.0] - 2026-04-26

First public release. Pre-1.0: the configuration schema, CLI flags,
and JSON output shape are not yet stable; minor versions may break
compatibility until v1.0.0.

### Added

- **Hybrid local CI checks**: git state, lint, typecheck, test,
  dependency audit, secret detection, commits hygiene, runs in a
  few seconds against the working tree.
- **Confidence scoring** in JSON output for downstream agents to
  decide whether to proceed.
- **Optional `act`-based CI simulation** that dry-runs GitHub
  Actions workflows locally (`act --dryrun`) before pushing.
- **Sandbox installer** + release bundle pipeline. The
  `release-bundle` Make target produces tarballs + SHA256 checksums
  that are attached to GitHub Releases by `release.yml`.
- **TDD check** that flags source files without a test counterpart
  (PR #15).
- **Monorepo workspace support**: when run at a workspace root,
  `typecheck`/`lint` falls through to root-level scripts (PR #18).
- **Git state hygiene checks** (clean-worktree + protected-branch).
- **PHP extension detection** in sandbox setup.
- **Skill templates** for downstream agents.

### Changed

- Single source of truth for the package version (`src/version.ts`,
  reads `package.json` at module-load). The pre-release shape
  hardcoded `.version("0.1.0")` directly into `src/cli.ts`; locked
  in by a vitest test that fails if any source file outside
  `version.ts` re-introduces a hardcoded literal.
- `runShellCheck` pre-checks the primary binary to prevent
  exit-127 misclassification (PR #19).

### Fixed

- Sandbox image entrypoint is now correct when invoked outside the
  workspace repo.
- Sandbox CI simulation + test execution stabilised across a range
  of project shapes.
- TDD tests configure git identity for CI compatibility (PR #16).
- ESLint warnings (no `any`, no unused vars) cleared across the
  codebase.

### Security

- `vitest 1.x → 4.1.2` to patch transitive `esbuild` and
  `brace-expansion` CVEs (PR #13).
- `vite` bumped to patch high-severity CVEs (PR #17).
- Dependabot scoped to security alerts only.

### Distribution

- npm package: `@lannguyensi/agent-preflight` (scoped; npm's
  typo-squatting protection blocks the unscoped name; binary stays
  `preflight`). This release is the first publish.
  Install with `npm install -g @lannguyensi/agent-preflight` or run
  via `npx @lannguyensi/agent-preflight`.
- GitHub Release bundles: `.tar.gz` source bundles with `.sha256`
  checksums for offline / air-gapped install.
- Docker image (Node 20 + Python + PHP + Java + `act` preinstalled)
  via the bundled `Dockerfile`.
