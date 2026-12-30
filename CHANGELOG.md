# Changelog

All notable changes to DirXMLDevWeb are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.101.0] - 2026-12-30

### Fixed
- **Servers: the address offered for another server was garbage** when its IP had a byte above 127
  (192.168.x.x, 172.16–31.x.x): 192.168.231.201 showed as 191.189.239.191. DirXMLDev 0.83.0 reads the
  server object's `networkAddress` as bytes.

### Changed
- Needs DirXMLDev 0.83.0 (was 0.82.0).
- **docs/quickstart.md, "From another machine":** reaching the local install from a laptop through a
  reverse proxy with your certificate (nginx or Caddy, the SELinux and firewall settings on RHEL), with
  `public.url` set to the proxy's name; what changes after that (localhost refused, the MCP address, the
  `Secure` cookie), and when the team install fits better.

## [0.100.0] - 2026-12-21

### Changed
- Needs DirXMLDev 0.82.0 (was 0.81.0): its sign-in check says when a vault's name doesn't resolve,
  as the page now does.
- **A vault name that doesn't resolve says so.** Adding or checking a vault whose host name the server can't
  look up showed `Can't reach ldaps://x:636: x`, which read as if the name had been put in twice (Java names an
  unknown host by the bare name). It now says the name doesn't resolve from the server and, for a container,
  to add it with `--add-host` / `extra_hosts` or set `--dns`.
- **docs/container-dns.md:** names inside the container. How a name that resolves on the host fails in the
  container (the host's `/etc/hosts`, a local resolver, VPN DNS, WSL 2, search domains), how to check from
  inside it, and the fixes for Docker, Podman, Docker Desktop and a team server, including the ones that
  survive `setup` rewriting `compose.yml`. Linked from the quickstart (Vaults, Podman), hosted-install,
  upgrading and the README.

### Fixed
- **Podman keeps your uid:** `setup --podman` prints a start and stop command that names both
  compose files (`-f compose.yml -f compose.podman.yml`), and `podman exec` / `podman restart` for
  the rest. The command it printed, and the one in the quickstart, named only `compose.yml`; an
  explicit `-f` makes compose ignore `COMPOSE_FILE` in `.env`, so `compose.podman.yml`
  (`userns_mode: keep-id`) was left out and the container ran under a sub-uid. Quickstart and
  upgrading.md give the two-file command.

## [0.99.0] - 2026-12-15

### Changed
- Needs DirXMLDev 0.81.0 (was 0.79.0). The `idm` CLI in the image picks up two core changes:
  `driver.migrate --direction vault` queues one `<sync>` per object into the driver's cache, so the engine
  matches, creates or merges each one (it submitted them as commands, which a SCIM driver refused), and
  `import-ldif` / `import-project` written over an existing tree keep its Library folder names.

### Fixed
- **Image build checks the page:** the image workflow and `hosted/docker/build.sh` stop when `web/dist/index.html` is missing. The 0.98.0 page zip had its files under an extra `dist/` folder, so the GHCR 0.98.0 (`latest`) image answered "The page is not built" after sign-in; the zip was replaced and the image rebuilt on 2026-12-01 (Harbor's 0.98.0 was never affected).

## [0.98.0] - 2026-11-25

### Changed

- Needs DirXMLDev 0.79.0 (was 0.78.0). **Reads of the vault take in other Libraries**
  (PointBlueTechnology/DirXMLDev#115): Compare, Plan, Deploy and capture now see the objects the driver set's
  links name outside it, as the LDIF and Designer imports do, so a tree read from the vault no longer reports
  `link-unresolved` for them. Deploy's verify no longer fails on a trace size limit it leaves alone. The
  simulator behind Simulate is 1.10.0: entitlements a user holds are seen, and Matching, Create and Placement
  run only when the engine runs them.
- **Update this branch from <env>** keeps the tree's folder name for each other Library (a read could name
  `Library@services` just `Library`). Updating chosen drivers brings in the other-Library objects they link
  that the tree doesn't have yet, with the folder when the tree has none for that container; the tree's
  other objects stay as they are.

## [0.97.0] - 2026-11-23

### Changed

- Needs DirXMLDev 0.78.0 (was 0.76.0). **Every Library in its own place** (L3 of DirXMLDev's
  docs/library-containers.md, PointBlueTechnology/DirXMLDev#133): an object of another Library or container
  the driver set uses now lives in the tree's `libraries/<alias>/`, and two Libraries can each hold one of a
  name.
  - The outline and the Developer view list the driver set's own Library, then each other Library in a
    read-only group of its own, with its DN. The driver set page counts the own Library's items and names
    each other Library (or says only links reach it).
  - A policy set's members and its "link an existing policy" picker say which Library a copy comes from
    (`shared-only (Library@services)`), and so does a policy's hover text in the flow.
  - Validation groups another Library's findings under it (`Library pub`). Promotion knows the manifest of a
    `libraries/` file. The trace links a policy name to the driver set's own Library first.
  - A tree written before DirXMLDev 0.77.0 still reads: its other-Library objects stay in `library/`, marked
    read-only, until the next import (DirXMLDev's tree-layout.md, "Trees imported before 0.77.0").

## [0.96.0] - 2026-11-23

### Changed

- Needs DirXMLDev 0.76.0 (was 0.75.0). `idm import-ldif` in the image takes the vault's schema from an LDIF
  that carries `cn=schema` (PointBlueTechnology/DirXMLDev#139), and validation no longer calls a Map token
  column named by a local variable or GCV an error (PointBlueTechnology/DirXMLDev#140): it is listed as
  `mapping-table-dynamic` info.

### Added

- **Copy validation findings (#197):** each finding has a copy button (on hover or focus), and the panel head
  has **Copy shown** for every finding at the selected severities. The text reads like `idm validate`'s line:
  severity, code, path, message, and the detail under it. Where the browser won't let the page use the
  Clipboard API (plain http to another host), it falls back to the copy command, and a refusal says
  "copy failed".

## [0.95.0] - 2026-11-20

### Changed

- Needs DirXMLDev 0.75.0 (was 0.74.0). Imports find a driver's channels by object class, so a channel not
  called `Publisher`/`Subscriber` (`cn=pub`) keeps its policies under the driver, and deploy writes to its
  real DN. The duplicate-name note across Libraries says the limit is the tree's, not IDM's, and names the
  drivers that link a copy left out when the copies differ (PointBlueTechnology/DirXMLDev#133). Nothing
  else changes on the page.

## [0.94.0] - 2026-11-18

### Changed

- Needs DirXMLDev 0.74.0 (was 0.73.0). `idm import-ldif` in the image reads a second Library inside the driver
  set (`cn=SKyPRO,<driver set>`) as a Library, not a driver, so the links to its objects resolve; a link finds
  its target by the DN it names (PointBlueTechnology/DirXMLDev#133). Nothing changes on the page.

## [0.93.0] - 2026-11-16

### Changed

- Needs DirXMLDev 0.73.0 (was 0.72.0). The `idm` command in the image reads an LDIF of a whole vault:
  `idm import-ldif --driver-set DN` takes one driver set's own objects by DN, and objects from Libraries
  outside it as read-only references, instead of stopping on `duplicate artifact path`
  (PointBlueTechnology/DirXMLDev#133). Nothing changes on the page.

## [0.92.0] - 2026-11-13

### Fixed

- **Driver-set GCV objects in the simulator (#187):** a case now runs with the GCV objects its driver set links,
  as the engine does, so a policy naming one of their GCVs (a User Application package's `~UAProvURL~`) no
  longer stops with "referenced but not defined". The fix is in DirXMLDev 0.72.0.
- **A missing engine jar says which one (#186):** when the engine can't find a class, the case's error now names
  the jar it is in and where to copy it from, for example `xp.jar` for `com.jclark.xml.sax.CommentDriver`. The
  quickstart and `setup.sh` say that engines from 4.10.2 on ship `xp.jar` as `xp-1.0.0.jar`, which works as it is.

### Changed

- Needs DirXMLDev 0.72.0 (was 0.70.0).
- `bin/install-deps` (the same as DirXMLDev's) fetches a pinned version that is on Maven Central into
  `~/.m2` instead of skipping it, so `bin/idmweb` finds the libraries before the first build.

## [0.91.0] - 2026-11-11

### Changed

- **The libraries come from Maven Central:** needs DirXMLDev 0.70.0 (was 0.69.0), DirXMLSimulator 1.9.0
  (was 1.8.0), the trace parser 1.12.0 (was 1.10.0) and `console-auth` 0.4.11 (was 0.1.0), all on Maven
  Central under `com.pointbluetech`, so Maven fetches them: a build from source needs no install step, CI
  no longer runs `bin/install-deps`, and the image workflow resolves the pom instead of downloading each jar
  from a release. `bin/install-deps` (the same as DirXMLDev's, now taking each groupId from the pom) stays
  for building older tags. Nothing changes on the page.
- `bin/idmweb` and `hosted/docker/build.sh` take the simulator's version from the pom (`IDM_SIM_VERSION`
  still overrides it).

## [0.90.0] - 2026-11-11

### Added

- **`bin/install-deps`:** installs the libraries this build pins (`dirxml-dev`, the simulator, the trace
  parser, `console-auth`) from their GitHub releases into `~/.m2`, so a build from source no longer
  means building each from the right tag in the right order. `docs/development.md` uses it; so does CI,
  in place of its own download steps. DirXMLDev carries the same script.

### Changed

- Needs DirXMLDev 0.69.0 (was 0.67.0). 0.68.0 added a work-order lookup for Directory Console, and 0.69.0
  added `bin/install-deps`; nothing changes on the page.

## [0.89.0] - 2026-11-10

Needs DirXMLDev 0.67.0 and DirXMLSimulator 1.8.0.

### Changed

- **Simulation honours query scope** (DirXMLSimulator 1.8.0). In a simulated case, a query's `scope` now
  works as in XDS: `entry` is the base object, `subordinates` one level, and `subtree` (the default) the base
  and everything below it. Before, `dest-dn` / `src-dn` had to match exactly, so `do-find-matching-object`
  under a container found nothing. A case that relied on that may now see more results.

### Fixed

- **Work orders shows the Work Order driver's work orders** (DirXMLDev 0.66.0). The list searched under the
  driver set; it now looks in the container the `idv.workorder.container` GCV names, or the Work Order driver
  object.

## [0.88.0] - 2026-11-03

Needs DirXMLDev 0.65.0.

### Fixed

- **A GCV tested in a policy condition but defined nowhere no longer fails validation** (DirXMLDev 0.65.0).
  The engine reads an undefined GCV in an `<if-global-variable>` condition as having no value, so nothing
  fails. An `available` / `not-available` test is no longer reported, and any other test is the info
  `gcv-undefined-condition`. This no longer blocks Plan and Deploy. A GCV that a policy substitutes is
  still an error.

## [0.87.0] - 2026-11-02

Needs DirXMLDev 0.64.0.

### Added

- **Trace size limits in deploys** (DirXMLDev 0.64.0). The tree now records each driver's trace size
  limit, and a new driver is created with it and with the trace level and file the tree saw. On the
  Deploy step, **write the tree's trace size limits over the vault's** also writes the limit on existing
  drivers. Without it the vault keeps its own and the plan notes the difference. It never restarts a
  driver, and a limit difference never stops a production deploy as drift. The agent tools `plan_deploy`
  and `deploy` take `traceSizeLimit`.

## [0.86.0] - 2026-11-02

Needs DirXMLDev 0.63.0.

### Fixed

- **A deploy no longer rewrites package stamps it doesn't change** (DirXMLDev 0.63.0). Changing a
  packaged object, such as one value in a GCV object a package installed, planned the
  `DirXML-PkgItemAux` class and all three package stamps again with the values the vault already held,
  so a one-value change showed five steps. The plan now writes only the stamps that differ.
- **Cache sizes say they are bytes.** The Drivers tab, the engine counters, a driver's status and the
  Architecture view's tooltip showed a driver's cache as a bare number, such as `465`. That reads as 465
  queued events, but the engine reports the size in bytes; 465 bytes was two events. They now read
  `465 bytes`. **view** beside the size still lists and counts the events.

## [0.85.0] - 2026-11-02

Needs DirXMLDev 0.62.0.

### Added

- **Remote Loader drivers' driver object password** (DirXMLDev 0.62.0). A secrets file can hold
  `<driver>.driver-object-password`, the password the Remote Loader signs in to the engine with,
  and a deploy sets it on the driver object. A new Remote Loader driver needs it, as it needs
  `<driver>.remote-loader-password`.

### Fixed

- **Remote Loader drivers set up the usual way are recognised** (DirXMLDev 0.62.0). A driver whose
  auth server is `REMOTE(hostname=… port=…)…`, as Designer writes it for a native shim such as
  AD's, now counts as a Remote Loader driver. Before, a deploy never set its Remote Loader password.
  **Upgrading:** a deploy that creates such a driver now needs both passwords in the secrets file,
  or it is refused.
- **A deploy of chosen drivers keeps to their secrets** (DirXMLDev 0.62.0). With the secrets set
  to *missing* or *all*, it no longer plans, or refuses over, other drivers' secrets.

## [0.84.0] - 2026-11-02

Needs DirXMLDev 0.61.0.

### Fixed

- **A driver's shim password set by a deploy now works** (DirXMLDev 0.61.0). Before, a deploy that
  set `<driver>.shim-auth-password` wrote it to the vault in clear text. The shim then connected
  with no DN and no password, and the engine refused to change that password afterwards (`-638`).
  The password is now set through the engine, as Designer and iManager do it. When it meets a
  clear-text value left by an earlier version, it removes it and sets the password again, and the
  deploy's notes say so. **Upgrading:** set the shim password once more, with a deploy or in
  Designer or iManager, on every driver where an earlier version set it.

### Changed

- The hosted install says how to cap the server's memory on a shared host (#179).

## [0.83.0] - 2026-10-29

Needs DirXMLDev 0.59.0.

### Fixed

- A large project no longer runs the server out of memory on the schema and provisioning pages
  (#177). Each of their requests read and parsed the whole tree again, and a page sends several at
  once. They now read the tree the outline keeps, read again only when its files change.
- The warning that `hosted.properties` "is readable by other users" no longer shows on a folder
  that ignores `chmod`, such as a Windows folder mounted into the container, where its advice
  can't be followed (DirXMLDev 0.59.0).

### Changed

- The server may use three quarters of the container's memory (`-XX:MaxRAMPercentage=75`); Java's
  default is a quarter. `IDM_JAVA_OPTS` in `idmweb.env` still overrides it (`-Xmx4g`). The first
  log line says how much it has (`heap up to … MB`), and the quickstart and hosted install say
  what to do when the log shows `OutOfMemoryError`.

## [0.82.0] - 2026-10-28

Needs DirXMLDev 0.58.0.

### Added

- Library objects that live in another Library of the vault (DirXMLDev #111) are marked
  **read-only**:
  - **Outline and Developer view:** a badge, with the Library's DN on hover.
  - **The object's page:** the source only. There's no Rename, Delete or structured editor, and a
    note says where the object lives.

  Links to it keep its DN, compare and deploy leave it alone, and the core refuses an edit to it.

### Changed

- Pins DirXMLDev 0.58.0:
  - `vault.deploy-schema --yes` is behind the agent write gate;
  - the `idm` CLI in the image refuses arguments a command doesn't take, and a flag no longer
    takes the next word;
  - `driver.query` is gated, and `driver.migrate --dry-run` isn't.

## [0.81.0] - 2026-10-28

Needs DirXMLDev 0.57.0.

### Fixed

- Importing a Designer project that holds two objects of one name (a driver set using Libraries in
  two containers, or a package upgrade's leftover) no longer gives a project where nearly every
  page fails with `duplicate artifact path` (#174). The import keeps one, and the page now waits
  on the result, saying which one it kept and what was left out, until you open the workbench. The
  first commit's message records it too. A project imported before this loads again, and
  validation names the duplicate.

### Changed

- "An internal error" says where the server log is (`docker logs idmweb`, or the terminal that
  runs the server); the quickstart's *Day to day* says so too.

## [0.80.0] - 2026-10-27

Needs DirXMLDev 0.56.0.

### Added

- **The GCV tab on a driver set served by several servers** (#134). Each server holds its own copy of a
  driver's GCVs, and the tab showed the primary's without saying so. Now:
  - the Value column is headed *Value on <server> (primary)*, and a note above the table names the
    servers that follow it;
  - each of the driver's own GCVs has a field per other server, outlined where that server holds a
    value of its own and *not defined* where its copy lacks the GCV. Typing sets that server's value
    (`gcv.set --server`, through the review); emptying it puts the primary's back;
  - a GCV only another server defines is listed, *not defined on <primary>*, with no delete button.

  GCVs from a resource or the driver set are the same on every server and have no server fields.

### Changed

- **README screenshots retaken** on the current page, from one lab driver set; the GCV shot shows the per-server field.

## [0.79.0] - 2026-10-26

Needs DirXMLDev 0.55.0.

### Added

- **Compare projects: pairing on the page.** **Pair with <project>…** proposes the map (look-alike
  drivers, the nearest-named servers) or shows the pair's file, compares with it as you edit it,
  and lets you leave differences pending or accept them as known. Then it writes the map (as
  written), the first record and the known differences into a new branch, `promote/<project>-pair-<time>`,
  committed and pushed for review. `GET /api/promote/map`, `POST /api/promote/pair`,
  `GET /api/promote/compare?map=`.
- **Known differences on the page:** accept a difference as known (intended, or to decide later),
  or a known one as no longer known. The decisions go with the next promotion, or alone in a
  branch of their own (`known`, `forget` on `POST /api/promote/apply`).
- **Cases move with their driver:** when both projects have simulator cases, their files compare
  and promote as `cases/<path>`, with `driver=` written as this project names the driver.
- **Agents:** MCP `compare_projects` (each difference with its bucket and changed lines) and
  `promote_changes` (dry run by default; the branch otherwise). `GET /api/promote/compare?brief=true`,
  `dryRun` on `POST /api/promote/apply`.
- **Docs:** compare-projects.md (pairing, known differences, cases, agents, a first time
  through), agents.md (the two tools), the tutorial's next steps. git-workflow.md opens with the
  two ways to keep environments side by side, and when to choose which. features.md lists
  Compare projects.

## [0.78.0] - 2026-10-26

Needs DirXMLDev 0.54.0.

### Added

- **Compare projects** ([docs/compare-projects.md](docs/compare-projects.md)), for teams that
  keep a project per environment:
  - **The comparison:** this project and another, both read from their base branch as the
    repository has it, in this project's terms (the pair's map, `promotions/<source>.properties`).
  - **The list:** by driver, each difference sorted by the pair's promotion record into pending,
    both changed, this project's own, not paired yet, known and unchanged. Values that differ are
    listed apart and never make their file look changed.
  - **The review:** each file side by side, this project's against what promoting writes (the
    other project's logic with this project's values), merged line by line if you want.
  - **Promote:** the ticked files and values go into a new branch, `promote/<source>-<time>`,
    made from the base. The result is validated, committed as you with the promotion record and a
    `Promoted-from:` trailer, and pushed. The page then opens the branch, where the bar offers
    the pull request. A promotion that wouldn't validate, or that adds a file without its
    manifest, is refused before any branch is made.
  - **The audit log** records each one as `promote`.
  - **API:** `GET /api/promote/projects`, `GET /api/promote/compare`, `POST /api/promote/apply`.

## [0.77.0] - 2026-10-26

Needs DirXMLDev 0.52.0 (was 0.50.0).

### Changed

- **DirXMLDev 0.52.0 in the server and the image** (the container's `idm` reports 0.52.0). It builds
  against trace-core 1.10.0, the version the image already carried since 0.76.0, and adds
  `Vault.open` over a caller's own connection for Directory Console. Nothing changes on the page or
  in the CLIs' behaviour.

## [0.76.0] - 2026-10-23

Needs DirXMLDev 0.50.0. Uses DirXML Trace Viewer's `dirxml-trace-core` 1.10.0 (was 1.8.0).

### Fixed

- **Live trace lines carry the vault's time.** Each line of the Trace view is stamped with the time
  eDirectory reports for the event, not the time it reached the server, so it lines up with the
  engine's own trace files. With several servers, each line carries its own server's clock. A server
  that sends no time falls back to ours. (trace-core 1.10.0, from @klasen's PR there.)
- **Server and driver names with escaped commas.** A name such as `cn=Smith\, John`, or one with an
  escaped equals sign, plus sign or UTF-8 escape, showed wrongly in the trace's server and driver
  lists, and the check for which server a connection reaches could miss it. DNs are read the LDAP way
  now (trace-core 1.10.0).

## [0.75.0] - 2026-10-23

Needs DirXMLDev 0.50.0.

### Changed

- **The audit log is rotated by size (#161); a change in default behaviour.** Before a line would
  take `audit.log` past `audit.maxBytes` (default `10MB`), it moves to `audit.log.1` and the older
  ones up by one; past `audit.keep` (default 10) the oldest is deleted, so the log takes at most
  about 110 MB. `audit.keep=0` deletes nothing, `audit.maxBytes=0` never rotates (the old
  behaviour). An existing `audit.log` larger than the limit is rotated on the first line after the
  upgrade; nothing is deleted then. The Audit view reads the files newest first, from their ends,
  and stops as soon as it has its lines, instead of reading the whole log for every request.
- **Docs brought up to date.**
  - pull-requests.md and multi-user.md are user references now, not design notes, each with its
    API fields.
  - data-model.md has people's own connections, Git and agent tokens, sessions, the overrides
    file's names, servers and jobs, and known differences.
  - design.md is marked historical (W7 built; rollback, secrets and driver deletion are on the
    page), and connections-ui.md says it is built.
  - limits.md gives the trace view's real buffer (50,000 records, 15,000 shown, adjustable), and
    development.md the release steps as they are.
  - hosted-install.md no longer describes Point Blue's own lab.

### Fixed

- The Audit view's *since* compares times as times. Times are written with 3, 6 or 9 fraction
  digits, and compared as text a later line could sort before an earlier one and end the list too
  soon. A partly typed time (`2026-10-07`, `2026-10-07T09:30`) is the start of that period, in UTC.

### Removed

- **Design notes for features that are built:** docs/architecture-view.md, docs/trace-viewer.md,
  docs/simple-install.md and docs/event-logger.md. What they describe is in features.md,
  quickstart.md and upgrading.md; the two event-logger steps still to build are issues #164 (the
  logger as a catalog package) and #165 (`pbt-eventlog.js`, capture samples at a stage). Git
  history keeps the notes.
- docs/hosted.md, the hosted-mode design note of 2026-10-05: its body described the design before it
  was built (one shared vault bind, compare-page pull requests, no merging on the page, decisions
  still open), and hosted-mode.md, hosted-install.md, security.md, multi-user.md,
  git-workflow.md and pull-requests.md cover what was built. Git history keeps it. The audit log's
  rotation, which it promised and which wasn't built, is issue #161.

## [0.74.0] - 2026-10-22

Needs DirXMLDev 0.50.0.

### Changed

- **Tutorial: do it again with an agent** (docs/tutorial.md §9): make a token, connect Claude Code,
  run the setup prompt, then have the agent make the change on a branch, plan and deploy it with
  the environment's name typed by you, and find its lines in the audit log.

### Fixed

- The agent tokens dialog wraps the token, the command and the setup prompt instead of cutting
  their long lines off.

## [0.73.0] - 2026-10-22

Needs DirXMLDev 0.50.0.

### Added

- **An agent moves between branches on its own:** MCP tools `open_branch` (work on another branch;
  a new name branches from the base branch, nothing reaches the repository until a commit and push)
  and `list_branches` (the projects, branches and base branch, and which you have open). Before,
  an agent stayed on the branch its token's session first opened. The page and the agent each keep
  their own branch.

### Changed

- **Docs and help for agents.** docs/agents.md now starts with a four-step quick start for Claude
  Code, lists every MCP tool with its required and optional arguments and accepted values, the
  resources and prompts, Cursor's and a script's connection, which branch an agent works on, and
  what to do when it is refused. The agent tokens dialog says what the agent does next and links
  there; `setup`'s summary names `/mcp__dirxmldev__setup`. The README, quickstart, tutorial,
  features, upgrading, team-server install and security docs cover agents and their tokens.

## [0.72.0] - 2026-10-22

Needs DirXMLDev 0.50.0.

### Added

- **Agents get everything a DirXMLDev install gives them** (docs/agents.md).
  - **MCP:** the server is an MCP server at `/mcp`, with 22 tools: orientation, edit operations
    (preview, then apply), commit, compare, compare environments, plan, deploy, rollback, driver
    control, simulate, trace. Each tool is a call to the server's own API with the caller's token:
    the same sign-in, roles, audit, write lock and production gate as the page.
  - **Personal agent tokens:** your name at the top right → *agent tokens…*. An agent with your
    token acts as you (your roles, connections, workspace), marked `via` the token in the audit log.
    Only a hash is kept; roles follow you; an agent cannot make tokens. The dialog shows the command
    that connects Claude Code. `agent.tokens` / `agent.tokens.maxDays` in `hosted.properties`.
  - **Discoverable over MCP:** the agent kit is served as MCP resources (`dirxmldev://kit/…`), and
    two prompts: `setup` (read the rules, install the skills, orient; `/mcp__dirxmldev__setup` in
    Claude Code) and `orient`. The token dialog's *Set up your agent* gives the same text to paste
    into agents without MCP prompts; it holds no token.
  - **The agent kit:** this version's `AGENTS.md`, `CLAUDE.md`, the `dirxml-dev` and
    `dirxml-policy-testing` skills and the agent docs. In the image; the local install's `setup`
    writes it to `agent/`; *Download the agent kit* gives it with the server's MCP address.
  - **`sim` and `apps` in the image**, beside `idm`: `docker exec idmweb sim …` (the policy
    simulator's CLI), `docker exec idmweb apps …` (Identity Applications), in your workspace.

## [0.71.0] - 2026-10-20

Needs DirXMLDev 0.49.0.

### Added

- **Setting up an environment against the tree** (*Vault → Environments*), for taking on existing
  systems whose environments have grown apart (DirXMLDev docs/existing-environments.md): two
  environments' vaults compared, with five steps to work through: names, servers, what only one
  holds, values, and the remaining differences by driver with likely causes, each recordable or
  acceptable as known. Verified against a customer's QA and production exports (827 raw differences
  sorted into causes; renames proposed correctly; a production-to-QA feed flagged) and live on two lab
  trees (a job's server difference resolved by mapping the servers; a known difference accepted).
- **Environments on drivers:** a driver's settings say which environments get it, which it is planned
  for, and its name in each. Compare and deploy follow them.
- **A new driver's server**, chosen in the plan when the environment has several.
- **Update this branch from an environment** keeps the tree's drivers it doesn't get, maps names and
  servers back, and on a tree several environments share marks a driver new to the tree as that
  environment's only.
- **docs/environment-practices.md:** practices that keep environments comparable through the
  development and deployment cycle, grounded in the customer data.

## [0.70.0] - 2026-10-19

Needs DirXMLDev 0.48.0.

### Changed

- **dirxml-trace-core 1.8.0.** The trace's jump list offers **Policy result**, the engine's "Query from
  policy result" line. With DirXMLDev 0.47.0, a policy's query result no longer ends that policy's
  step in the trace's transactions.
- **Update this branch from <env> follows Compare.** The button now sits under Compare's
  differences, beside *Deploy this branch to <env>*, instead of beside Compare. It uses what Compare
  just read rather than reading the vault again, so it opens at once. The dialog says when that read
  was made and offers *Read again*. The read is kept for ten minutes and dropped by a deploy, a
  rollback or a capture.
- **Compare shows what the read couldn't take.** The read's notes now appear under Compare in a
  warning box: another server that couldn't be read, or (with DirXMLDev 0.48.0 or later) a value
  eDirectory can't return (-325, invalid attribute syntax), named by object and attribute.
- **Spinners.** The update dialog shows a spinner and the time so far while it reads, compares or
  applies. So does Compare.
- **Commit shows its progress until the bar is right.** After Commit or Commit & push, the
  repository bar shows a spinner where the uncommitted count was ("Committing…", then
  "Refreshing…") until the count is read again. Before, the old count stayed for a few seconds on a
  big change.

### Fixed

- **A value eDirectory can't return no longer stops a compare** (DirXMLDev 0.48.0). A damaged
  value, or one that doesn't fit its attribute's syntax, made the whole read fail with "invalid
  attribute syntax" (LDAP 21, NDS -325), naming only the driver set. The read now goes past it, and
  Compare names the object and attribute in its warning box.
- **A reload showed "No session token…" in red until the tree loaded,** on the local install and on any
  page at `localhost`. The page guessed from the session cookie, which it can't read (it is HttpOnly).
  It now goes by the server's answer, and keeps the message for a local-mode page that really has no
  token.
- **The top bar didn't show a rejected password after a reload or an upgrade.**
  - **Waiting on every vault:** the sign-in checks ran one vault after another, so nothing showed
    until the slowest had answered.
  - **No retry:** a failed ask wasn't repeated for five minutes.
  - **Connections:** that page's own checks never reached the top bar.

  Now the checks run side by side, a failed ask is repeated after 20 seconds, and each check on the
  Connections page updates the top bar.

## [0.69.0] - 2026-10-19

Needs DirXMLDev 0.46.0.

### Changed

- **The notices are in the image.** `THIRD-PARTY.md` and `LICENSE` are now at `/opt/idmweb/` in the
  container image, as directory-console does. `THIRD-PARTY.md` is also attached to every release. It
  now says that DirXMLDevWeb is made by Point Blue Technology and is not affiliated with, endorsed by
  or supported by OpenText, and it carries the trademark notice.

## [0.68.0] - 2026-10-19

Needs DirXMLDev 0.46.0.

### Added

- **Delete merged branches.** Next to **switch**, **merged branches…** lists every branch on the
  repository whose every commit is already in the base branch.
  - **The list:** each with when and by whom it last changed. Tick the ones to delete.
  - **Checked again:** the server re-checks that each one is merged before deleting it, and never
    deletes the branch you have open.
  - **Your copy:** your own copy on the server goes too, unless it holds uncommitted work or commits
    the repository never had.
  - **After a merge:** **Merge into main…** offers **Open main and delete <branch>**.
  - **Where:** for repositories with no GitHub or GitLab in front of them; a merged pull request has
    its own button there.
  - New routes: `GET /api/git/merged-branches` and `POST /api/git/delete-branches`.

## [0.67.0] - 2026-10-18

Needs DirXMLDev 0.46.0.

### Added

- **Resolve conflicts in the page.** When **Update from main** conflicts, the bar offers **Resolve
  the conflicts…**. So does merging a captured production state.
  - **The dialog:** for each conflicting file, the incoming version is on the left and the merge is
    on the right, with git's conflict marks where they clash.
  - **Settling a conflict:** **Keep this branch's**, **Take main's** or **Keep both**. You can also
    use the block arrows or edit the right side. A file deleted on one side is kept or deleted
    whole.
  - **Committing:** **Commit the merge**, with your message, redoes the merge on the server and
    commits exactly what you settled. It refuses if either side moved meanwhile, if a conflict mark
    remains, or if the tree wouldn't read.
  - **Nothing is left half-merged** while the dialog is open.
  - New routes: `POST /api/git/conflicts` and `POST /api/git/resolve`.
- **Know when a newer release is out (#126).** The server asks GitHub once a day, in the background,
  and keeps the answer in its data folder. The top bar shows "N is available ↗", linking the release
  notes; **×** hides it until the next release. `release.check=false` in `hosted.properties`, or
  `IDMWEB_NO_UPDATE_CHECK`, turns the check off.

### Changed

- **A successful Update from main** says "brought main into this branch" instead of git's "Merge
  made by the 'ort' strategy".

## [0.66.0] - 2026-10-17

Needs DirXMLDev 0.46.0.

### Added

- **A granular update from the vault.** **Update this branch from <env>…** gives each file a tick.
  - **Untick** a file to leave it as the branch has it. **all** and **none** pick quickly.
  - **Apply** says "Apply N of M files".
  - **Manifests:** taking a manifest (`driverset.xml`, a driver's `driver.xml`) apart from the files
    it lists is warned about. A choice that would leave the tree unreadable is refused, and nothing is
    written.
  - **Line-level merge within a file.** The left side is your branch, and the right side is what
    Apply writes, starting as the vault's version.
    - The arrow beside each changed block keeps your branch's lines there, and the right side can be
      edited.
    - A merged file is marked in the list. **take all of <env>'s** and **keep all of this branch**
      start a file over.
    - Apply writes the merged text. A merge that would leave the tree unreadable (for example, broken
      XML) is refused.
    - Lines wrap, so long values are readable.
  - **Deploys stay whole:** a deploy still covers its whole scope, so the vault always matches a
    commit.
- **Discard one file's change, or some of its blocks.** In **Changes**, on *since the last commit*:
  - **discard…** puts the selected file back as the last commit has it, or removes it when it's new.
    You're asked once more first, and a rename gets its old name back.
  - **Block by block:** the right side is your working file. The arrow beside a block puts the last
    commit's lines back there, and the right side can be edited. **Save** writes it, or **start
    over** drops your choices. A result the tree can't read is refused, and nothing is written.
- **Merge views stay side by side.** Both the update dialog and Changes used to switch to an inline
  diff in narrow space; the arrows need side by side.

### Fixed

- **The update dialog's title** still said "Take <env>'s state into this branch". It now says
  "Update this branch from <env>", like its button.

## [0.65.0] - 2026-10-17

Needs DirXMLDev 0.46.0.

### Changed

- **Compare & deploy is three steps (#136).** **Compare**, **Plan** and **Deploy** each show
  their state and keep their result beside them. Each step names its scope ("the whole driver set,
  every driver and the driver set's own objects", or one driver).
  - **Changing an option** marks the plan out of date instead of clearing it.
  - **The deploy button** says why it's disabled.
- **The plan foresees production's checks.** Against a production vault, the plan reports what a
  deploy would be refused for, before you type the name. It says so in the page's words, with a
  button for the way on:
  - **Capture <env>'s current state**, when its state isn't on record or has changed outside the
    tree;
  - **Push**, or **Get latest main**;
  - otherwise, what to do: merge into main, deploy to test first, or commit.

  The check's own words are one click away. A deploy refused anyway gets the same panel.
- **Capture is its own action.** The "capture drift first" checkbox is gone. The capture reads the
  vault and records its state, writing nothing to the vault and needing no typed name. Its steps
  follow as buttons: **Merge it into this branch**, **Commit and push the record**, **Compare
  again**.
- **"Take the vault's state into this branch…" is now "Update this branch from <env>…"**, with a
  line saying what it does.

### Fixed

- **A capture wrote the vault's state at the repository's top, not into the tree's folder.**
  Every page project keeps its tree in `tree/` (DirXMLDev 0.46.0). The as-found commit added the
  whole driver set beside `tree/`, so it looked as if everything had changed. Merging it put a
  second copy of the driver set in the repository. Captures made on earlier versions should be
  thrown away, not merged.

## [0.64.0] - 2026-10-17

Needs DirXMLDev 0.45.0.

### Added

- **Copy server-specific settings between servers (#134).** On a driver set with several servers,
  the Driver set view's **Servers** row offers **Copy server-specific settings from one server to
  another…**. Choose:
  - the source and target servers;
  - one driver, or every driver;
  - which settings: GCV values, shim parameters, engine control values, the shim's server and
    account.

  The copy is reviewed like any edit, and a deploy writes it to the target server
  (`driver.server.copy` in DirXMLDev 0.45.0).

### Fixed

- **GCVs held by another server showed as undefined (#134).** Validation now counts every server's
  values (DirXMLDev 0.45.0), so a deploy of the whole driver set is no longer refused for them.
- **A server an import couldn't read** now gets a link under the note in **Take the vault's state
  into this branch…**, to that vault's Connections page, where its address is given. The trace's
  "not streaming from" message names the same place.

## [0.63.0] - 2026-10-16

Needs DirXMLDev 0.44.0.

### Added

- **Production from any branch, per vault.** A project with only a production vault has nowhere to
  try a change before merging it. Tick **deploy from any branch, not only main** under **More
  settings** on a production vault (`<env>.fromAnyBranch=true`, deployers). That vault then takes
  deploys from any branch. Committed work, the typed name and a known state are still required
  (docs/git-workflow.md, "Only one environment").

### Changed

- **The tutorial ends with docs/git-workflow.md as the next step.**
- **docs/hosted.md's "As built" box** now covers projects, server-made repositories, merging on the
  page, and production from the base branch.

## [0.62.0] - 2026-10-16

Needs DirXMLDev 0.44.0.

### Added

- **Merge into main** (docs/git-workflow.md). A branch of a repository with no GitHub or GitLab in
  front of it (one the server made, or plain git) is merged into the project's base branch from the
  bar.
  - The dialog lists the commits and files the branch carries. It warns when the base branch has
    commits the branch lacks, because then the merge holds content no environment has tested.
  - The merge is made with your name and pushed. Your checkout stays on its branch, and **Open
    main** takes you there.
  - A conflict merges nothing and lists the files; Update from main on the branch resolves it.
  - On GitHub or GitLab, branches are still merged there as pull requests, with their reviews.
- **docs/git-workflow.md**, a guide to working with git, with screenshots: how the page uses
  git; one driver set's dev, test and production vaults; overrides; promotion; when to start a
  branch; merging into main; resolving a conflict; where the repository lives.
- **Get latest main.** On the base branch, the bar brings in what others merged since your copy
  was taken.

### Changed

- **Production deploys come from the base branch, as the repository has it.** A deploy to a
  production-kind vault is refused when:
  - the open branch isn't the project's base branch (usually main);
  - it has commits not pushed;
  - the base has moved on since your copy was taken.

  Test and dev deploys are unchanged: any branch.

### Fixed

- **"Requires a green test deploy" refused after "Commit the deploy record".** A production
  deploy whose content was deployed to test now passes, even though committing the record made a
  new commit (DirXMLDev 0.44.0).
- **Deploy logs merge without conflicts.** Two branches that both deployed used to conflict in
  `deploy-log/<env>.jsonl` when merged. Every checkout now merges them line by line, as a new
  import's `.gitattributes` also says.
- **Update from main** fetched the base branch into nothing the merge could see in a checkout
  cloned for an existing branch. It now fetches it by name.
- **The production tag on the Vault page was never red** (it checked for `prod`; the tier is
  `prd`).

## [0.61.0] - 2026-10-16

Needs DirXMLDev 0.43.0.

### Changed

- **The Connections page, rebuilt** (#131, docs/connections-ui.md).
  - **One status and one action per vault:** connected, not signed in, password rejected,
    certificate not trusted or changed, vault unreachable, password expires in N days, N grace
    logins left. Sign-ins are checked when the page opens and every five minutes.
  - **Add a vault** follows the order its fields depend on:
    1. the address, and its certificate;
    2. the account and password, then **Test sign-in**;
    3. the driver set, chosen from the vault's list;
    4. a name and kind.

    Optional settings go under **More settings**.
  - **Edit** shows one vault's sections: your sign-in, the vault, driver secrets, more settings,
    remove.
  - Kinds are shown as production, test and dev. The files keep prd, stg and dev.
- **Certificates are pinned, not accepted wholesale.** The page shows the vault certificate's
  subject, issuer, expiry and SHA-256, and **Trust this certificate** pins it for the vault
  (`certSha256`, DirXMLDev 0.43.0).
  - A changed certificate is refused, naming both fingerprints, until someone trusts the new one.
  - Pinning a vault that accepted any certificate removes that setting.
- **Rotated passwords are obvious.** A rejected password is its own state, separate from an
  unreachable vault.
  - **Update password** tests the new password before it replaces the old, so a typo can't lock
    you out.
  - The top bar shows your vaults whose sign-in needs you, and vault errors from other views link
    to **Update password**.
  - A password read from a secret manager or variable gets **Check again**.

### Added

- **The project's repository (Projects → Repository).** Shows where a project pushes, its base
  branch, whether it has a token, and your own Git token (moved here from Connections). The Projects
  view is now open to everyone on a hosted server; archive and remove stay deployers'.
  - **Push this project to a remote…** (deployers) moves a project off the repository the server
    made for it, as described in docs/hosted-mode.md: check the remote, list unpushed work, copy every
    branch and tag, switch the project and every workspace, keep the old repository.
  - **Change remote…** covers a remote that moved.
- **Server addresses (#134).** A driver set on several servers lists them under **Edit → Servers**,
  each with the address it's reached at and whether it answers. Give a reachable address where the
  one on its server object doesn't work from here. It's saved as `servers=`, which the trace,
  import and deploy use. The list row says "2 servers, 1 unreachable".

### Fixed

- **`setup`'s tokens are always 40 characters.** They lost a character for every `-` or `_` the
  encoding produced, so some came out shorter than intended. A test caught it about once in
  fourteen runs.
- **Push** (nothing to commit, commits waiting) pushes. It used to fail with "a commit needs a message".
- **The branch switcher lists your own branches, not only the repository's.**
  - A branch started on the page lives only in your workspace until it's pushed, so it was missing
    from the list, and the only way back to it was typing its name.
  - The switcher now shows **Your branches** first, marked "not pushed" or "N commits not pushed",
    then the rest under **On the repository**.
  - The list refreshes each time the switcher opens.

- **"Merge it into this branch" after a capture, and "Update from <base>", work in the container.**
  git there has no identity, so the merge commit was refused, and the page reported "conflicts in
  0 file(s)". Merges now carry the signed-in person's name and email, as commits already did. A
  merge that fails for another reason now says what git said.

## [0.60.0] - 2026-10-15

Needs DirXMLDev 0.42.0, which also fixes **capture drift first** inside the container (git had no
identity, so the capture failed before recording the vault's state).

### Added

- **Deploy and rollback progress.** After **Deploy** (or **Roll back**) the page shows each step as
  the server takes it, with a running clock: the snapshot, each write (`3/9`), the driver restart and
  its wait for Running, verify. A line at the top of the tab says what's running and who started it.
  - The deploy runs on the server as a task (`POST /api/vault/deploy` or `/rollback` with
    `"async": true`, then `GET /api/vault/task?id=` or `?env=`), so leaving the page stops nothing.
  - Coming back shows the running deploy, or the result of one that finished in the last half hour,
    with its **Commit the deploy record** button.
  - **One write at a time per environment:** while a deploy or rollback to it runs, every other write
    to it is refused, with who started the running one and when.
  - Agents and scripts calling without `async` get the result at the end, as before, and are shown
    and locked the same way.

  Needs DirXMLDev 0.42.0.

### Fixed

- **Upgrading with `setup` and `:latest` actually takes the new release.** `docker run` reuses the
  `latest` it already holds, so setup wrote the old version back. Every setup command in the docs now
  has `--pull always`, and docs/upgrading.md explains how to check the version you're on and what to
  do when it didn't change.

## [0.59.0] - 2026-10-15

Needs DirXMLDev 0.41.0.

### Changed

- **Compare & deploy scoped to a driver is no longer refused for validation errors in other
  drivers.** It's held to the errors in that driver, the Library artifacts it links, and the driver
  set itself. Errors elsewhere are listed on the plan's first line. A whole-driver-set deploy still
  needs the whole tree clean (DirXMLDev 0.41.0).

### Fixed

- **RBE policies no longer show as changed right after an import from a vault**, when a Description
  or criteria was typed on Windows (CR LF) (DirXMLDev 0.41.0). A tree imported earlier keeps the
  difference until you choose **Take the vault's state into this branch…** once.
- **Live trace, All servers:** a server of the driver set that can't be reached no longer fails the
  whole stream. Its address comes from its server object, which is often an internal one. The trace
  now streams from every server it can reach, and the page names each one it can't reach, with the
  fix: give a reachable address in the environment's `servers=` setting, or pick one server. The
  stream fails only when no server can be reached.

## [0.58.0] - 2026-10-15

### Fixed

- After a deploy, the page no longer says "The tree changed since this comparison", which also
  disabled Plan the deploy until the next Compare (#128). The deploy record
  (`deploy-log/<env>.jsonl`, which every vault write appends to) no longer moves the tree's
  revision. The commit bar still counts it, and refreshes after every vault write.

### Added

- **Commit the deploy record** under a deploy's or a rollback's result. It commits
  `deploy-log/` alone, whatever else is uncommitted (`POST /api/git/commit` with `"record": true`;
  audit action `commit-deploy-record`). The tutorial's last step uses it.
- `docs/tutorial.md`: a new user's first session, from a new install without a tree to a first
  deploy: read a driver set from an Identity Vault, change a policy, commit, deploy, and commit
  the deploy record. Linked from the README and the quickstart.

## [0.57.0] - 2026-10-15

### Fixed

- **A fresh install can export from an Identity Vault, and import a Designer project or export,
  without the engine jars.** These failed with `NoClassDefFoundError` when no `lib/` was mounted.
  Needs DirXMLDev 0.40.0, whose readers parse with the JDK.

## [0.56.0] - 2026-10-15

**The local install is two commands, and Docker is the only requirement** (docs/simple-install.md):
`docker run … setup` writes `~/idmweb` from inside the image, then `docker compose up -d` starts it.
The same commands work in PowerShell, macOS and Linux (Linux adds `-u "$(id -u):$(id -g)"`). The
release no longer carries the `single-user` zip: `setup` replaces it, and `setup.sh` stays for
installs from a checkout.

### Added

- **`idmweb setup`** (the image's `setup` command). It writes:
  - the compose file and `.env`, pinned to the release that ran it;
  - `config/hosted.properties` and the tokens;
  - the repository, seeded from a mounted tree (`--tree`, `--cases`, `--project`);
  - the environments, split from a mounted CLI file (`--environments`).

  It prints the sign-in link. A re-run keeps the folder and takes a new `--image` or `--port`. On
  Linux, when the folder isn't writable, it explains how to run as yourself.
- **`docker exec idmweb idm …`** runs in your workspace with your credentials file: the image's
  `idm` finds them, so there is no wrapper script on any OS. The compose file names the container
  `idmweb` (one local install per machine).
- `bin/smoke-hosted.sh` runs `setup` into a temporary folder.
- **`docs/upgrading.md`** covers upgrading each install (local, team server, checkout), what to
  check first, moving an install made with the old zip, and rolling back.

### Changed

- Needs DirXMLDev 0.39.0: `validate` without the engine jars skips the checks that need them
  instead of crashing, so `docker exec idmweb idm validate tree` works on a fresh install.
- The team server's `compose.env.example` names the public image
  (`ghcr.io/pointbluetechnology/dirxml-dev-web:latest`), where it used to name a local build.

**The single-user install is shorter.** On a release's bundle, `setup.sh` with no argument starts
without a tree (`-` still works) and runs the bundle's own release, so `IDMWEB_IMAGE` is no longer
needed. It prints a link that signs you in. The engine jars are optional.

### Changed

- **`setup.sh`:**
  - With no argument it starts without a tree.
  - The default image is the bundle's own release (`VERSION`, which the release workflow writes
    into the zip). A checkout still builds `dirxml-dev-web:latest`.
  - Compose's progress lines show only when the start fails.
  - Engine jars added on a re-run are loaded: the running container is restarted.
  - The note about missing engine jars is corrected: they are optional, only validate's compile
    check and the simulator need them, and `ldap.jar` is not one of them.
- **Signing in with a link:** `setup.sh` prints `http://localhost:<port>/auth/login#signin=<token>`.
  The token sign-in page reads the fragment, which never reaches the server or its logs, removes it
  from the address bar and history, and signs you in.
- **The quickstart:**
  - Docker is the only requirement, and the engine jars are an optional later step.
  - It has a Windows section (Docker Desktop with WSL 2, the commands in an Ubuntu terminal).
  - Upgrading is "run the new bundle's `setup.sh`".

### Changed

- **CI no longer needs a `DIRECTORY_CONSOLE_TOKEN` secret.** directory-console is public, so the
  workflows download console-auth with their own token. That also lets pull requests from forks
  (which get no secrets) build. The secret can be deleted from the repository settings.

### Added

- **`THIRD-PARTY.md`** lists what a release carries and loads (the jars, the page's libraries, the
  image's base) with their licenses, and states that the engine jars are never included.
- **`SECURITY.md`** says how to report a vulnerability privately (GitHub's private vulnerability
  reporting), what is in scope, and that the latest release gets the fixes.
- **The README says DirXMLDevWeb is a beta**, as directory-console's does: try it on a
  non-production tree first. It links THIRD-PARTY.md and SECURITY.md.

## [0.55.0] - 2026-10-15

**Vault access no longer needs the engine jars.** On DirXMLDev 0.37.0, talking to a vault uses
open-source JLDAP and the core's own extended operations. The image and the launchers now carry
`jldap.jar`, so import, diff, deploy and the driver operations work with no `/opt/idm/lib` mounted.
Validate's compile check and the simulator still need the customer's engine jars. `ldap.jar` is no
longer one of them.

### Changed

- Needs DirXMLDev 0.37.0, which also brings `trace.view` and the MCP trace view.
- The quickstart and hosted install docs list the engine jars without `ldap.jar` and say what still
  needs them. The container's start-up warning no longer says vault access needs them.

## [0.54.0] - 2026-10-15

### Added

- **Container and category are separate in Roles and resources** (core #70). The new-role and
  new-resource rows have a container field and a category picker drawn from the tree's category
  list. Each row's category is a picker too, which stages `role.set` or `resource.set`. A key the
  list does not have is marked.
- **A Categories tab** lists the role and resource category keys with their labels and how many
  roles or resources use each. It edits the English label, and it adds or removes a key
  (`category.*`); Remove is disabled while a key is in use.
- `GET /api/roles` now also returns `categories`: per driver, the role and resource lists (`null`
  where the tree has none).

Needs DirXMLDev 0.36.0.

## [0.53.0] - 2026-10-14

### Added

- **Rename… and Delete… on every artifact**: policies, mapping tables, ECMAScript and GCV resources,
  and the rest. Before, only the CLI could do either.
  - **Rename** rewrites every reference, as the core's `artifact.rename` does: policy-set links,
    includes and Map tokens. The review lists every file it touches, and the page then shows the
    renamed artifact.
  - **Delete** removes the artifact's policy-set links with it. While anything else refers to it,
    such as a policy reading a mapping table, the review refuses and names the reference.
- **A mapping table column's type.** *Add column* now offers text ignoring case (the default),
  case-sensitive text, or numeric, which is how the engine compares the column's values. A column
  that isn't `nocase` shows its type in the grid's header.

### Fixed

- **Vault Compare failed with `NullPointerException: Cannot invoke "String.length()"`** (#116). It
  happened when the vault holds the driver set's own jobs, templates or RBE policies and the tree has
  none. The core's diff JSON choked on the driver-set-level guard; fixed in DirXMLDev 0.35.0.
- **An internal error now leaves its stack trace in the server log** with the request's method and
  path, and the page's message says the server log has the details. Before, the log had nothing,
  so #116 could only be found by reproducing it.

**Needs DirXMLDev 0.35.0.**

## [0.52.0] - 2026-10-14

### Added

- **Mapping tables: CSV import and export.** The table editor has *Export CSV*, which downloads the
  table as saved, and *Import CSV…*. An import replaces the table: its columns become the CSV's
  header, existing column types are kept, and its rows become the CSV's rows. With *merge by key* it
  adds and updates rows by key instead and keeps the others. The import is staged and reviewed like
  any change, and a duplicate or empty key, a ragged row or bad quoting is refused in the review.
- **Mapping tables: the drivers that use one.** References now lists, besides the policies that
  read a table, each driver that runs one of those policies: its own, a Library one it links, or one
  the driver set links for every driver. This is the counterpart of an ECMAScript resource's driver
  links.

### Fixed

- **New mapping table note.** It said "a table with one column is written"; a new table has two,
  `key` and `value`.

**Needs DirXMLDev 0.34.0** (`mapping-table.import-csv`, `Refs.withDrivers`).

## [0.51.0] - 2026-10-14

### Fixed

- **The container's `idm` reaches a vault.** The environments file of a hosted server holds the
  definitions only, and each person's bind DN and password are in their own file, so the `idm`
  inside the container saw the environments but could not bind. With DirXMLDev 0.33.0 the CLI
  merges the file `IDM_CREDENTIALS` names:
  - **The local container:** `~/idmweb/idm` passes your own file. Run `setup.sh` again to rewrite
    the wrapper.
  - **A team server:** `docker exec -e IDM_CREDENTIALS=/var/lib/idmweb/users/<subject>/environments.properties idmweb idm …`
    (docs/hosted-install.md §5).
  - **Needs DirXMLDev 0.33.0.**
- **The local container's `~/idmweb/idm` ran nothing.** `setup.sh` wrote `COMPOSE=docker compose`
  unquoted into `.engine`, so sourcing it tried to run a command named `compose`. It now writes the
  values quoted.
- **`~/idmweb/idm` works before a branch is opened, and with no project.** It used to `cd` into a
  workspace that did not exist yet. It now runs in the workspace when there is one, and otherwise
  outside it with a note, which is enough for vault commands and `doctor`.
- **The wrapper names the workspace the way the server does.** It cleans the user name the same way
  the server's workspace paths do.

## [0.50.0] - 2026-10-14

### Added

- **Trace: folding** (DirXMLTraceViewer #3, its library's `TraceFolds`; docs/folding.md there).
  - **What folds.** A policy set, a policy, or an XML document folds to its first line, with what
    it hid summed up, e.g. "2 policies, 17 lines".
  - **How.** Use the toggle in the gutter beside a region, or *Fold* sets, policies or XML in the
    jump row to fold every one of a kind; *unfold all* opens everything.
  - **Interleaved drivers.** A region holds only its own driver's and channel's records, so other
    drivers' lines stay where they fall.
  - **A trace file's XML.** An XML document inside a message (a trace file keeps it there) folds by
    its lines.
  - **Find and jumps.** Find, the jumps and *Time* open the folds around whatever they land on.
  - **Save and Copy** still write everything in full.
  - **Server fields.** Each record from the server carries `fo` (regions it opens), `fw` (the
    region it sits in) and `fx` (XML line ranges in its text).
  - **Needs dirxml-trace-core 1.7.0** (DirXMLTraceViewer 1.7.0).

## [0.49.0] - 2026-10-14

### Added

- **Trace: jump markers and more highlighting** (DirXMLTraceViewer #2 and #4, through its library 1.6.0).
  *Jump to* under the filters picks a kind of place by the engine's own message (driver start,
  publisher event, subscriber event, subscriber shim, policy set, policy, end transaction, log event,
  pump to eDirectory). ◀ and ▶ (or `[` and `]` in the trace) step to the previous and next one from
  the line last landed on, or from the top of the view, and *most recent* (`Shift-]`) goes to the
  latest. *Time* goes to the first message at or after a time of day, by the messages' own
  timestamps. A jump turns *follow* off and marks the line it lands on; only what is shown is
  searched. Rule names in policy trace and JSON bodies (a REST shim's) are coloured too. Each record
  from the server carries `k` (its marker) and `tm` (its time of day). **Needs dirxml-trace-core 1.6.0** (DirXMLTraceViewer 1.6.0).

## [0.48.0] - 2026-10-14

### Fixed

- **The local container answers at `http://127.0.0.1:8080`** as well as `http://localhost:8080`. A
  hosted server whose `public.url` names a loopback host now accepts each loopback name
  (`localhost`, `127.0.0.1`, `[::1]`) for that port, in `Host` and `Origin`; any other name is still
  refused. A server on a public name is unchanged.
- **`single-user/setup.sh` no longer copies passwords into `config/environments.properties`**, which
  made the server refuse to start. With `IDM_ENVIRONMENTS` set, it splits your CLI file: the
  environments go to `config/`, each `bindDn`, `trustAll` and password line goes to your own
  `data/users/<you>/environments.properties`, and a relative `<env>.secrets` file is copied beside
  the definitions. It names any Keychain reference (it cannot resolve in the container) and any
  `…Env` reference (add the variable to `idmweb.env`). Run again on an older install whose
  `config/` file holds passwords, it splits that file the same way and keeps the original as
  `environments.properties.before-split`.

### Documentation

- **The docs say which install a statement holds for.** docs/security.md opens with a table of the
  workstation install (local mode) against the local container and the team server (hosted mode):
  where it listens, sign-in, the Host and Origin check, roles, where credentials live, the audit
  log. It no longer says the server binds to loopback only.
  - **Container installs.** docs/quickstart.md, the single-user README and README.md now say a
    person's password goes to their own file under `data/users/`, not `config/environments.properties`.
    The CLI inside the container cannot bind to a vault, since it sees no password.
  - **The Keychain and secret managers.** Keychain settings work only on macOS, never in the
    container, and the examples use `…Env`. The image carries none of the secret managers' CLIs.
    docs/secret-managers.md gains a table by install.
  - **Smaller fixes.** "Local install" becomes "workstation" where it meant `serve <tree>`. The trace
    and workspace paths and the environments lookup order are corrected. hosted.md and design.md
    gain a note on what has changed since they were written, and event-logger.md and
    trace-viewer.md are marked as built.

## [0.47.0] - 2026-10-14

### Changed

- **Default behaviour change on a hosted server: environment-variable and Keychain references are a
  deployer's too.** 0.46.0 kept commands to deployers; a variable reference is resolved on the server as
  well, so an editor could name one of the server's own variables and have it sent as a vault password.
  An editor may now keep their own vault password, event-store password or Git provider token only as
  the value in their own (owner-only) file. Saving an `env:` (or Keychain) reference is refused (403); one
  saved before is kept in their file but never read: Connections shows it as *env (deployers only)* and
  the environment as not connected, opening it says why, and a pull request falls back to the project's
  token. **Editors who use `env:` references must re-enter the password or token in their file.** Local
  installs and deployers are unaffected. **Needs DirXMLDev 0.32.0** (`Environments.load(…, false)` leaves
  out every reference form).

## [0.46.0] - 2026-10-14

### Changed

- **Default behaviour change on a hosted server: command references are a deployer's.** A command or
  secret-manager reference runs on the server as the server, so only a deployer may keep their own vault
  password, event-store password or Git provider token that way. An editor's attempt is refused (403),
  and one an editor saved before is kept in their file but never run: Connections shows it as *command
  (deployers only)* and the environment as not connected, opening it says why, and a pull request falls
  back to the project's token. Editors keep theirs in their own file or an environment variable. Local
  installs and deployers are unaffected. **Needs DirXMLDev 0.31.0** (`Environments.load(…, commands)`).

- **The image is public on GHCR**: `ghcr.io/pointbluetechnology/dirxml-dev-web:<version>` and `:latest`
  pull without a login. docs/quickstart.md, the single-user bundle's README and `setup.sh` name it
  (they still pointed at Point Blue's Harbor and at 0.12.0); Harbor stays the lab's (docs/hosted-install.md §6).

## [0.45.0] - 2026-10-14

### Added

- **Pull requests from a local install** (#35, P3 of docs/pull-requests.md): the repository bar's
  *Create pull request…* works on a workstation too, through the provider's CLI (`gh` for GitHub,
  `glab` for GitLab), signed in as you already; nothing is stored. Without the CLI, or not signed in,
  the bar keeps the compare link and says what to run. With this, #35 is complete.

## [0.44.0] - 2026-10-13

### Added

- **Your own Git provider token** (#35, P2 of docs/pull-requests.md): *My Git provider tokens* under
  Connections, one per provider host the server's projects use, kept in your own file (owner-only)
  or read from an environment variable or a secret manager, and never shown again. With one, a pull
  request you create from the bar is yours on GitHub or GitLab; without one, the project's token
  still creates it and the description says you opened it. A token that cannot be read falls back
  to the project's, and the dialog says why. (`GET`/`POST /api/credentials/git`,
  `POST /api/credentials/git/remove`.)

## [0.43.0] - 2026-10-13

### Added

- **Create pull request** from the repository bar (#35, P1 of docs/pull-requests.md), through GitHub's
  or GitLab's API (github.com, GitHub Enterprise, gitlab.com, self-managed GitLab). A short dialog
  takes the title, description and a draft tick, and says whose account creates it. The bar then
  shows the branch's open request (`#12 open ↗`). It is created with the project's repository token,
  and the description says who opened it. A local install, an unknown provider or a project without
  a token keeps the compare-page link. Settings: `repo.provider`, `repo.apiUrl`, `repo.caFile`
  (docs/hosted-mode.md). (`GET`/`POST /api/git/pull-request`.)

### Fixed

- A hosted workspace now tracks its own branch, so a push records `origin/<branch>`: the bar shows
  what is left to push, and the branch has its upstream.

## [0.42.0] - 2026-10-13

### Changed

- **Needs DirXMLDev 0.30.0**: updating a Designer project the core has just written changes nothing
  (the package linkage records are written, and only files whose bytes change are listed), so the
  Designer tab's preview shows only real changes; and a project written from the page now carries the
  tree's jobs, notification templates and entitlement policies.

## [0.41.0] - 2026-10-12

### Added

- **Designer export** (#66), a *Designer* tab on the driver set, with the CLI's output byte for byte:
  - *Download export XML*: the driver set, or one driver, as a Designer export (`idm export`;
    `GET /api/export/designer[?driver=D]`, anyone signed in).
  - A Designer project updated to match the tree or written new (`idm export-project [--new]`),
    previewed file by file first. As a zip, for editors: an existing project uploaded and given
    back updated, or a new one given back (`POST /api/export/project-zip?mode=update|new&dryRun=…`
    with `name`, `vaultName`, `vaultHost`, `vaultUser`, `server`, `serverContext` for a new one;
    the raw zip as the body for an update). To a folder on the server's host, for deployers
    (`POST /api/export/project` with `mode`, `path`, `dryRun` and the same fields; hosted mode
    keeps it under `setup.roots`). No vault password is ever written. The server's package
    catalog fills a new project's own.

## [0.40.0] - 2026-10-12

### Added

- **Take the vault's state into this branch** (#67): on *Compare*, an editor pulls the live vault
  into the workspace's files, for the driver set or the one driver in scope, with the same result
  as `idm import-live --env` (checked byte for byte on edir3): the stage's overrides folded back, a
  secret shim authentication id kept out, files the vault no longer has removed. A dry run shows
  each file before and after; the apply must name the revision the dry run planned against. The
  commit message is suggested in the repository bar. (`POST /api/vault/pull` with `env`, `drivers`,
  `dryRun`, `revision`.)
- **Capture drift first** on deploy (#67): `Deployer.Options.captureDrift`, offered when a deploy is
  refused because the vault changed since the last deploy. The vault's state goes to a local
  `as-found/<stage>/<time>` branch and nothing is deployed; *Merge it into this branch* merges it
  (`POST /api/git/merge-captured`, only an `as-found/` branch; a conflict is listed and the merge
  aborted).

### Changed

- **Needs DirXMLDev 0.28.0**: drift capture clears jobs, entitlement policies and notification
  templates too, and the pull writes the same paths (`AsCodeWriter.MANAGED_PATHS`).
- Drift capture is no longer CLI-only (docs/limits.md).

## [0.39.0] - 2026-10-12

### Added

- **Engine strip** on the Drivers tab (#69): the engine's version, JVM heap and threads, each driver's
  counters (`GET /api/vault/engine`).
- **manage** on each driver (#68, #69): `driver.status` with recent audit lines; the trace file set or
  reset to its previous level and file; the trace file read over SSH with lines, minutes and grep, kept
  as one of your trace files and opened in the Trace Viewer; resync (full or since an instant); migrate
  from the application and submit an XDS command (with the simulator canary, MATCH or MISMATCH, and a
  simulator case's input to start from); the driver's named passwords in the vault listed, set and
  removed, values write-only. (`GET /api/vault/driver-status`, `/trace-show`, `/named-passwords`;
  `POST /api/vault/trace-level` now also takes `file`, `/trace-reset`, `/trace-tail`, `/resync`,
  `/migrate`, `/submit`, `/named-password`; every write a deployer's, with the environment's name typed.)

## [0.38.0] - 2026-10-11

### Changed

- **Needs DirXMLDev 0.26.0**: the core's Designer project readers now read entitlement policies and
  notification templates as real projects hold them, and entitlement refs derived from Designer's display
  documents carry LDAP DNs. Nothing in the web itself changes.

## [0.37.0] - 2026-10-10

### Fixed

- **Architecture view**: every driver card is drawn at the same height again. The cards' class name `app`
  was also the app shell's (`.app { height: 100% }`), and under SVG 2 a CSS height overrides a
  rectangle's own, so each card stretched to the full picture and only the bottom card of each column
  showed it. Every class in the picture now carries an `arch-` prefix, and a test checks that none of
  them collides with the page's stylesheet.

### Changed

- **OIDC sign-in now comes from Directory Console's `console-auth` library** (needs
  `com.pointblue.console:console-auth` 0.1.0, `console.version` in `pom.xml`): discovery,
  authorization code with PKCE, ID-token verification and the groups claim moved there unchanged,
  so DirXMLDevWeb and Directory Console share one implementation. `OidcIdentity` keeps the same
  `oidc.*` settings and behaviour. The launcher, the image and CI put the library's jar on the
  classpath; CI and the image workflow download it from the directory-console release. That
  repository is private, so both need a `DIRECTORY_CONSOLE_TOKEN` secret: a token that can read it.
- The server uses DirXMLDev's `LegacyTls` instead of its own copy (same rule, same
  `idm.tls.legacy` / `IDM_TLS_LEGACY` opt-out).

## [0.36.0] - 2026-10-09

### Added

- **Driver set** tab on the Vault view (needs DirXMLDev 0.25.0): activation, servers, the set's log
  level, the notification e-mail server (non-secret settings editable by deployers), users and
  associations counted, work orders (`GET /api/vault/driverset`, `/email-server`, `/log-level`,
  `/metrics`, `/workorders`; `POST /api/vault/email-server`).
- **health** on each driver of the Drivers tab: the Driver Health job's verdict, the health
  configuration and jobs (*Clear status*), the log level (set, or back on the set's), effective
  rights on an object (`GET /api/vault/health`, `/log-level`, `/rights`; `POST /api/vault/health-clear`,
  `/log-level`; the writes are deployers' with the environment's name typed).

## [0.35.0] - 2026-10-09

### Added

- **Policies** tab on the Vault view (needs DirXMLDev 0.24.0): the Entitlements Service driver's
  role-based entitlement policies as the vault holds them — priority, the members the directory
  computes, the grants; a policy opens its member list (`GET /api/vault/rbe`, `/api/vault/rbe-members`).
- **Ask the application** on the Objects tab: the engine's query verb through a running driver, the
  shim's instances shown (`POST /api/vault/query`; a production environment wants its name typed).

## [0.34.0] - 2026-10-09

### Changed

- **Architecture view**: the drivers that serve the vault itself (User Application, Loopback,
  Role and Resource Service, …) now take the two columns like every other driver, at the foot of
  each column, instead of a row of small cards beneath the vault whose connectors did not meet the
  set cleanly; the usage hint moved out of the picture to a readable line under the canvas, so it
  no longer overran the cards (the state legend stays in the picture for the export).

## [0.33.0] - 2026-10-09

### Added

- **Jobs** (needs DirXMLDev 0.21.0): a **Jobs** tab on the Vault view — every job of the driver
  set with its owner, class, running and configuration state, whether it is scheduled and when it
  next runs, with *Start* and *Abort* behind the typed environment name; the outline and the
  Developer tree list each driver's and the set's jobs; Compare & deploy reports and deploys job
  changes through the core. (`GET /api/vault/jobs`, `POST /api/vault/job` (deployers).)

## [0.32.0] - 2026-10-09

### Added

- **Identity Console gaps in the Vault view** (needs DirXMLDev 0.19.0): on the Drivers tab, each
  driver's **start option** (auto, manual, disabled) set live behind the typed environment
  name, and *objects* — the objects associated with the driver by state (processed, pending,
  manual, disabled, migrate) with their association values, and the driver set's password-sync
  timeout with the driver's password-related settings; an **Objects** tab that inspects one object
  by DN: its classes, its associations across every driver with their state, its password-sync
  status. (`POST /api/vault/start-option` (deployers); `GET /api/vault/associations`,
  `/api/vault/inspect`, `/api/vault/password-sync`.)

## [0.31.0] - 2026-10-09

### Changed

- **Architecture view**: the driver set is drawn as its own panel inside the Identity Vault and
  the connectors run to it — the drivers belong to the set, not to the vault (Jerry). Card text
  is clipped to its card (the second line is the driver's name when the application type names
  it, else the shim), the vault-only cards are wider, and the legend has its own room.

## [0.30.0] - 2026-10-09

### Added

- **Vault: rollback, driver delete and deploy-time secrets from the page** (#34). *Compare &
  deploy* gains the secrets mode (`none` / `missing` / `all`), *allow missing secrets* for a
  first deploy, and a *delete from the vault* tick for each driver the comparison reports as
  only in the vault (the core refuses unless it is stopped; the snapshot captures the subtree).
  A **Snapshots** panel lists the environment's snapshots (when, label, who, objects, drivers,
  server) with *Roll back…* behind the typed environment name — the current state is
  snapshotted first and the result verified; a deploy's result offers *Roll back to it…* too.
  (`GET /api/vault/snapshots?env=`, `POST /api/vault/rollback` (deployers); `plan` and `deploy`
  take `secrets`, `allowMissingSecrets`, `deleteDrivers`.) The interactive step-by-step deploy
  stays with the CLI; the page deploys in parts by scope.

## [0.29.0] - 2026-10-09

### Added

- **Developer view** (#32 A2, docs/architecture-view.md §3): the whole driver set as one tree —
  the set's configuration and library, then each driver's configuration, Subscriber and
  Publisher policy sets in engine order with the policies in linkage order, schema mapping,
  resources, entitlements, forms and PRDs; a filter that keeps matching nodes and their
  ancestors, expand and collapse all, the driver's icon and type on its row, *show state* for the
  chosen environment, every node opening its editor. (`GET /api/developer`.)

## [0.28.0] - 2026-10-09

### Added

- **Architecture view** (#32, docs/architecture-view.md; needs DirXMLDev 0.18.0): the driver set
  as Designer's Modeler draws it — the Identity Vault and its driver set in the centre, one
  application per driver in two columns with the driver's own icon and its Designer application
  type's name, the driver as a badge on the connector, the drivers that serve the vault itself
  (User Application, Loopback, Entitlements Service…) beneath. Hover for the shim and counts,
  click a card for its policy flow or a badge for its configuration, filter, zoom; *show state*
  colours each driver by its state in the chosen environment; *Download SVG* (self-contained:
  tokens and icons embedded) and *Download PNG* (2×). (`GET /api/architecture`,
  `GET /api/driver-icon?driver=`.)

## [0.27.0] - 2026-10-09

### Added

- **Projects view** for deployers on a hosted server (#76): every project with **Archive…** —
  the repository as a git bundle (complete history), the project's workspaces, recordings,
  server-made repository and token moved into `data.dir/archive/<project>-<when>/`, the project
  forgotten; the bundle downloads from the page — and **Remove…**, the plain forget. Past archives
  are listed with what they hold. (`POST /api/setup/archive`, `GET /api/setup/archives`,
  `GET /api/setup/archive/file`; audited as `project.archive`.)

## [0.26.0] - 2026-10-08

### Added

- **Schema compare** (#77; needs DirXMLDev 0.17.0): *Compare with vault* on the Schema tab sets the
  tree's `schema/vault.xml` against the chosen environment's live `cn=schema` — only here, only
  there, or in both with another syntax, OID, flag, superclass or attribute list — with a custom
  definition not yet pushed marked; *against* another environment compares two live schemas;
  *All environments* fills a matrix of every environment of the project against the model.
  Nothing written. (`GET /api/vault/schema-diff?env=E[&other=F]`.)

## [0.25.0] - 2026-10-08

### Changed

- **Definitions in full from the page** (docs/multi-user.md U4): the environment definition form
  takes `requires` and the event store (URL, reader account, table, pseudonymise, tree name); a
  person's connection takes the event store's reader password beside the vault password, from
  a file, a variable, a command or a secret manager. The environment pickers mark an environment
  the project defines but you have not connected to with *set up your connection*, linking to
  Connections (`GET /api/vault/environments` carries `split`, `defined`, `connected`, `own`).

## [0.24.0] - 2026-10-08

### Changed

- **Trace recordings and uploads are the person's** (docs/multi-user.md U3): on a hosted server
  they live under `data.dir/users/<subject>/traces/<project>/`, so one person's recordings are
  never listed for another. Recordings from before stay where they were; at start-up the server
  prints a NOTICE naming every `traces/<x>` and `workspaces/<x>` directory no project claims, and
  never removes one.

## [0.23.0] - 2026-10-08

### Changed

- **Per-person connections on a hosted server** (docs/multi-user.md U2). The environments file
  is now the project's *definitions* — vault URL, driver set, tier, prerequisite, SSH host, event
  store — and holds no password: the server refuses to start while it does, naming the keys. Each
  person's bind DN and password source live in their own `data.dir/users/<subject>/
  environments.properties` (`0600`), written from **Connections → My connections** by any
  signed-in role; the definitions are edited by deployers. A name the project does not define is
  the person's own environment. Driver secrets stay beside the definitions, deployer-only.
  (`POST /api/credentials/mine`, `/api/credentials/mine/remove`; `GET /api/credentials` carries
  `split`, `defined`, `own`, `connected`.)

## [0.22.0] - 2026-10-08

### Changed

- **Environments come from an explicit pair of files** (docs/multi-user.md U1): every service
  that opens an environment takes an `EnvFiles` — one file as the CLI reads it, or the project's
  definitions merged with one person's credentials by the core (DirXMLDev 0.16.0,
  `Environments.load(definitions, credentials)`). Nothing in the server reads the environments
  file by name any more, so `IDM_ENVIRONMENTS` no longer matters to a hosted server and its
  start-up warning is gone. A hosted server still offers everyone the one `environments.file`
  until U2 adds the per-person credentials directory.

## [0.21.0] - 2026-10-08

### Added

- **Trace recordings and files** (docs/trace-viewer.md, T3): *record to a file* on the Trace tab
  writes every record of the live stream, unfiltered, to `<env>/<driver or all>-<time>.trace`
  under the project's data directory (`~/.idm/traces/<tree>` locally); **Trace files** in the
  sidebar lists recordings and uploads, opens one in the viewer (parsed once on the server, read
  in pages with the channel, driver and text filters applied there, so a large file never travels
  whole), downloads it, removes it; *Upload a trace file…* takes a file from a server, up to 1 GB.
  The viewer's pop-out works for a file too (`#type=trace&file=…`).
- **Links into the tree** (T4): in the trace, a driver's name in a header opens the driver, and a
  policy's name — in "Applying policy" lines and anywhere else — opens the policy, dotted-underlined.
- **Compare & deploy**: a change's diff says which side is which — "−" is what the vault holds
  now, "+" is what the tree holds and a deploy writes — with the lines coloured by side.
- **Driver cache, per event**: the cache panel shows the queued events in pages of 200; picking
  one shows its document, exports it, makes a simulator case from it alone, or deletes it — a
  deployer, the environment's name typed, the event's document kept in `deploy-snapshots/` first
  (`DeleteCacheEntries` by position). The whole cache exports as the engine's merged document
  (a recovery copy) or as one simulator input; *Whole cache as a case* and *Clear cache* stay,
  now in an action bar that stays visible above a long list. (`GET /api/vault/cache?from&count`,
  `GET /api/vault/cache-file?kind=cache|input`, `POST /api/vault/cache-event-case`,
  `POST /api/vault/cache-delete`.)

### Changed

- **One environment per tree, chosen once.** The Vault view, the Schema and App schema tabs and
  everything under the Vault view share one remembered choice of environment, and with a single
  environment there is nothing to choose: the name is shown. In hosted mode a project names the
  environments its tree is deployed to with `project.<name>.environments=…` (names from the
  environments file); only those are offered, and a request for another is refused. Jerry: "the
  tree on the left represents a single IDV at a time" — it represents one driver set, deployed to
  its own dev/stage/production environments, and no others.

## [0.20.0] - 2026-10-08

### Added

- **Driver cache** on the Drivers tab: *view* beside the cache size lists the queued events
  (operation, class, object) through the core's `driver.cache view`, with the cache document;
  *Save as case* turns the whole cache into one simulator case (the core's simulator-ready
  input; the files shown first, then written where the simulator lists them); *Clear cache*
  for deployers with the environment's name typed, the count shown, the core's snapshot taken
  first (`GET /api/vault/cache`, `POST /api/vault/cache-case`, `POST /api/vault/cache-clear`).

## [0.19.0] - 2026-10-08

Needs DirXMLDev 0.15.0 and its PostgreSQL JDBC jar (`postgresql-42.7.7.jar`, attached to the core's release; the launchers take it from `~/.m2`, the image carries it).

### Added

- **Events**: a tab on the Vault view reads the environment's Event Logger store (docs/event-logger.md) through the core's event store: filters for an object's timeline, a subtree, a name, a driver, a policy and stage, the driver's own rows or what policies logged, types, class, a time window, free text and a modified attribute; a row opens with its modify diff, JSON, the stored XML and the other rows of the same engine event; the driver and a policy named in a row open in the tree. **Save as case** plans a simulator case from the row (the files shown first), writes it into the tree's `cases/`, and opens the simulator. A store flagged `eventsPseudonymise` is masked before the page sees it. Counts by type, class and driver are over the rows shown.

## [0.18.0] - 2026-10-08

Needs DirXMLDev 0.15.0 (a blank driver's templates).

### Changed

- New driver, "a blank driver with a shim class": the core now writes a starting filter (User and
  Group), shim settings with an example parameter per section, and configuration values, so the
  option says so and the review shows them.

### Added

- Connections: *Look up* beside the driver set field connects with the URL, bind DN and password
  typed (or the saved environment's) and lists the driver sets the account sees
  (`POST /api/credentials/driversets`, one subtree search for `DirXML-DriverSet`); the field
  becomes a select, one found is filled in, *type* goes back to typing a DN.

## [0.17.0] - 2026-10-07

### Fixed

- A connection test or vault bind failing with "simple bind failed" against an eDirectory whose
  LDAPS listener offers only static-RSA suites (`TLS_RSA_*`, e.g. `AES256-GCM-SHA384`): recent JDK
  builds (the image's Temurin 21.0.12, JDK 24+) disable those suites. The server keeps them
  enabled by default, first thing at start-up; opt out with `IDM_TLS_LEGACY=false`
  (`-Didm.tls.legacy=false`). Until an image with this change runs, the same effect comes from a
  `java.security` override file passed with `IDM_JAVA_OPTS=-Djava.security.properties=…`
  (docs/security.md).

## [0.16.0] - 2026-10-07

Needs the DirXML Trace Viewer's library `dirxml-trace-core` 1.5.0 on the class path (the launchers take it from `~/.m2`; CI and the image fetch it from the viewer's release).

### Added

- **Trace viewer**: the Vault view's Trace tab is now the DirXML Trace Viewer on the same parser and highlighting as the desktop app (`dirxml-trace-core`): every driver of the set streamed at once (one event registration per server, or one server chosen), channel, driver and text filters, find with every match marked and Enter/Shift-Enter stepping, the engine's own DSTrace colours, compact whitespace, timestamp formats, pause while the buffer keeps filling, save and copy of what is shown, wrap, font size, buffer sizes. The list is virtualised, so the default fifteen thousand shown records scroll without the DOM holding them all.
- **Pop out**: the trace opens in its own window (`#type=trace&env=…`), the viewer alone, full height; the token travels in the link for the local install.
- **Trace level**: the Drivers tab sets a driver's trace level (0–10) through the core's `driver.trace set`, with the environment's name typed like every vault write (`POST /api/vault/trace-level`, deployers).

### Changed

- Viewing trace is for every signed-in user; driver control and the trace level stay with deployers. The stream sends parsed records (`TraceService.json`) instead of raw lines.

## [0.15.0] - 2026-10-07

Needs DirXMLDev 0.13.0 (the vault schema in the tree, `schema.*`, `vault.schema`, `vault.app-schema`, `vault.deploy-schema`).

### Added

- **Schema**: a Schema tab on the driver set (and a leaf in the outline) shows the vault's classes and attributes as the tree keeps them, with the attributes of a class on demand. *Refresh from vault* reads `cn=schema` of an environment into the tree — only when you ask; nothing reads a vault on its own. A Designer project's schema comes along on import.
- **Define schema and push it**: new attributes and classes are defined on the Schema tab (reviewed like every change), marked *defined here*, and *Push additions to vault* adds them to an environment — planned first, then the environment's name typed to confirm; production needs the deployer role. Nothing is ever removed from a vault's schema.
- **Application schema**: an *App schema* tab on a driver asks the engine for the shim's schema (`DriverGetSchema`; the driver stopped) and keeps the answer in the tree.
- **Pickers from the schema**: eDirectory class and attribute fields in the filter, the schema map and the entity editor offer the tree's schema (attributes narrowed to the class); the application side of the schema map offers the driver's application schema.
- Validation warns about classes and attributes the schema does not know (`schema-unknown-class`, `schema-unknown-attr`, `schema-attr-not-of-class`) once the tree has a schema.

### Changed

- GCVs: each one takes two lines — name, type and the value with the room it needs, then where
  it is defined, what uses it and the environment overrides underneath — instead of every field
  squeezed into one row.
- Filter: each channel mode and merge authority shows as a glyph and a colour on its select
  (⇄ sync green, ⚑ notify blue, ∅ ignore grey, ↺ reset amber; ⬅ vault wins, ➡ app wins, ✕ none)
  with a legend above the classes, so a filter reads at a glance.
- Settings: the engine control values are folded away under their heading (with the count); open
  the section when you need them. × on one is "back to the engine's default" (removed from the
  tree; the engine rewrites its default at the next start) and says so; an engine value cannot be
  cleared to empty.
- A driver's GCV table is grouped by where each value comes from: the driver's own, GCV
  resources the driver links (packages), and the ones inherited from the driver set (its own
  GCVs, and Library resources linked at the set) — with the warning that the inherited ones are
  shared by every driver. The rows carry a `scope` field.

## [0.14.0] - 2026-10-07

Needs DirXMLDev 0.12.0 (`driver.set --clear`, `driver.setting.add/remove`).

### Security (hosted mode)

- `POST /api/credentials/resolve` with a typed `command` needs the deployer role; an editor may
  still resolve a saved credential by key. (#38)
- Path-based setup (`/api/setup/project`, `/existing`, `/directory`) needs the deployer role, and
  the path must lie under `setup.roots` (default: the data directory and `/srv`). (#41)
- A token typed for a clone is written to `<data.dir>/secrets/<project>.repo.token` (owner-only)
  and referenced as `tokenCommand`, never as a literal in `hosted.properties`. (#40)
- A project used in place is one person's working copy: a second principal is refused, and the
  workspace list shows it to its holder only. (#39)

### Added

- Sessions survive a restart (`<data.dir>/sessions.json`, owner-only), a session timeout or a
  restart no longer resets where you were — the last project and branch are reopened on the
  next session, and the page returns to the view it was on after a sign-in. `session.hours=0`
  means never; the one-person install sets it. (#37, #50)
- Outline: a filter box narrows every list to the names holding the text; drivers with nothing
  matching disappear, groups with a match open. (#44)
- Packages: a package jar from your disk is imported into the catalog from the Catalog tab
  (`POST /api/packages/import`). (#36)
- Settings: a value can be cleared to empty (`driver.set --clear`, DirXMLDev 0.12.0; the review
  says "cleared"). (#45)
- CI: `.github/workflows/test.yml` runs the server's tests (DirXMLDev's and the simulator's jars
  from their releases) and the page's tests and build on every pull request and push to main. (#43)
- New driver, the whole of `driver.add`: from a Designer export (a driver export, or a driver-set
  export with the driver picked from the file), from a base package with its features (mandatory
  ones locked, optional ones chosen) and the packages' questions answered in a form, as a copy,
  or blank. The same form answers a package's questions on the Packages view, so an install with
  prompts no longer needs Operations. `GET /api/packages/prompts?packages=…&driver=…` (the
  prompts' definitions, pre-populated by the package's prompt stylesheet); the catalog listing
  carries each package's features, supported shims and whether it asks questions. (#31)
- A loading bar with a spinner under the repository bar while a branch is opened ("Opening X —
  cloning it on the server…"), the tree read and validated; the outline is shown before the
  (slower) validation finishes, so the page is usable sooner.
- MIT license (`LICENSE`, the pom and `package.json`); two screenshots in the README: adding a
  project, a PRD workflow.

### Fixed

- Packages: the banner on a server without a catalog read as an error while installed packages
  were listed; it now says the list comes from the tree and what a catalog would add. (#48)
- Audit log view (hosted mode, deployers): `GET /api/audit?since=&user=&project=&event=&limit=`
  and a filterable table under the advanced buttons — who did what, where, how it went; names
  and flags only. (#42)
- Entities: the Roles view has an Entities tab — each directory-abstraction entity with its
  attributes (key, LDAP/NDS names, type, label, flags) editable in place, attributes added and
  removed (`entity.attr.add` / `set` / `remove`). (#46)
- Settings: shim parameters and engine control values are added (name, display, type, value,
  section) and removed from the tab — what a shim under development needs without editing the
  XML (`driver.setting.add` / `remove`, DirXMLDev 0.12.0).
- Podman: `CONTAINER=podman setup.sh …` for the one-person install (`podman compose` or
  `podman-compose`; `compose.podman.yml` keeps your uid in a rootless container). (#33)

## [0.13.0] - 2026-10-06

### Added

- `docs/quickstart.md`: one person, one container, from the release bundle — no checkout.
  `setup.sh` pulls the image when `IDMWEB_IMAGE` names a registry and starts without a tree
  (`setup.sh -`, the page's first run takes it from there); every release carries
  `dirxml-dev-web-single-user-<version>.zip` (attached by the image workflow).

### Changed

- The README is an overview; its sections moved to `docs/`: features, hosted-mode
  configuration, security model, secret managers, development (run from a checkout, layout,
  tests, releasing), known limits.

### Added

- The image on GHCR: `ghcr.io/pointbluetechnology/dirxml-dev-web:<version>` (+ `latest`, amd64 +
  arm64), built by `.github/workflows/image.yml` when a release is published (or by hand for a
  version). Everything comes from GitHub releases — this repo's jar and page, DirXMLDev's jar and
  tag (helpers, Terraform module), the simulator's jar (now attached to its release) — so the
  image is reproducible from the tags alone and the engine-jar check runs there too.

## [0.12.0] - 2026-10-06

### Changed

- The hosted image is published to a registry and the lab pulls it (Harbor:
  `harbor.pointbluetech.com/dirxmldev/dirxml-dev-web:<version>`, multi-arch amd64+arm64), instead
  of being built on the lab host from a tarball. `hosted/docker/build.sh` pushes with buildx when
  `PUSH=1` (`ALSO_TAG=latest`), refuses to build if an engine or driver jar reached the image
  context, and copies the jars the poms name; `hosted/docker/push-on-host.sh` does the same from a
  Linux host for a registry a Mac cannot trust. When the project goes public the same image goes
  to GHCR (`ghcr.io/pointbluetechnology/dirxml-dev-web`) — a registry name, nothing else changes.

## [0.11.0] - 2026-10-06

### Added

- Validation: the counts (errors, warnings, info) are always in the top bar; the findings list is
  optional (hide ▸ / the "Validation" word), and clicking a count opens the list filtered to that
  severity. The list groups findings by the module they occur in (each driver, the Library, the
  driver set; modules with errors first), each group folds, and the severity pills at its top
  toggle what it shows. Both choices are remembered per browser.
- Repository bar: uncommitted files show as an amber "● N uncommitted files" pill and unpushed
  commits as "↑ N to push", instead of muted text.

## [0.10.0] - 2026-10-06

### Fixed

- Home: a driver card's shim class ran past the card; it is one line with an ellipsis (hover for
  the whole name).
- `hosted/docker/build.sh` takes the jars the poms name, not the newest files in `target/` — a
  rebuild of an older core had put core 0.10.0 into the 0.9.1 lab image.
- Policy flow: "Command Transformation" overran its box, and its policy stacks overlapped the
  Input/Output Transformation stacks (the boxes touched). Set boxes are 170 wide on ribs 180
  apart now, with a gutter before the Input/Output column.

## [0.9.1] - 2026-10-06

### Fixed

- The server announced itself as 0.8.1 in 0.9.0 (`Serve.VERSION` was not bumped); a test now pins it to the pom.

## [0.9.0] - 2026-10-06

Needs DirXMLDev 0.11.0.

### Added

- New menus cover every kind: a mapping table, ECMAScript resource and GCV resource on a driver
  and on the Library (the Library is always listed), an entity on the User Application driver,
  and role / resource entries that open the Roles view. ECMAScript and GCV resources are linked
  into the driver's set on creation.
- A new policy starts linked into the channel's first policy set (choose another, or none), at a
  position: first, last, before or after any policy already there.
- Policy flow: hovering a policy shows its description (and its kind); clicking a policy set opens
  it beside the picture to reorder (▲ ▼), unlink, or link an existing policy or resource — one
  reviewed change (`policy.reorder` / `policy.link` / `policy.unlink`).
- GCVs: a "Used by" column names every policy and configuration document that reads the GCV
  (click to open).
- Packages → Update sites: browse a package repository (the catalog's `sites.properties`, or any
  update-site URL) against the catalog, fetch chosen packages or every newer version of what the
  tree has installed; the Installed tab then offers the upgrade. `GET /api/packages/sites`,
  `GET /api/packages/site?site=`, `POST /api/packages/fetch`.

## [0.8.1] - 2026-10-06

### Fixed

- No way back from a file opened from another view: the selection now lives in the address
  (`#type=file&file=…`), so the browser's Back and Forward move between views, a reload keeps
  the place and a link can be shared; the file view has a "← back" link.

## [0.8.0] - 2026-10-06

### Added

- Driver set view: DN, servers (primary marked), drivers, Library, driver-set-level linkage,
  recorded packages, env overrides and files on an Overview tab; the GCV editor as a tab.
- Trace from any server of the driver set: the servers are read from the vault
  (`GET /api/vault/servers?env=`) and the stream opens at the chosen server's own address.

### Changed

- "Stage overrides" is "Env overrides" everywhere.

## [0.7.0] - 2026-10-06

### Added

- Changes view: the changed files with both sides, since the last commit, against the base
  branch on the remote (what a pull request would carry), or against upstream (what is not
  pushed); reached from the counts in the repository bar. `GET /api/git/diff?against=`.

### Changed

- Forms and PRDs are shown and offered only on the User Application driver, recognised by its
  shim class (`com.novell.idm.driver.ComposerDriverShim`), not its name.

- "Export from an Identity Vault" lists the driver sets the vault holds (name, driver count,
  the connection's own preselected) and reads the chosen one; `GET /api/setup/driversets?env=`.

### Fixed

- Adding a project to a server configured with the single `repo.*` keys dropped the first
  project from the file; every project is written when one is saved.

## [0.6.1] - 2026-10-06

### Fixed

- "Add a project" → "add or edit a connection" did nothing: the Connections view now opens
  inside the add-project flow with a way back, and the "Open a branch" block no longer shows
  underneath it.

## [0.6.0] - 2026-10-06

### Added

- Projects: one hosted server holds any number of trees (`projects=` with `project.<name>.repo.*`;
  the single `repo.*` keys still describe one). A project picker in the repository bar, "add a
  project…" through the setup ways, workspaces under `workspaces/<project>/<user>/<branch>`,
  `/api/workspaces?project=`, `POST /api/workspaces/open {project, branch}`, `POST /api/setup/remove`.

- First-run setup for a hosted server without a repository: export from a vault, import a
  Designer project (zip upload or a directory) or export, use an existing repository (bare,
  cloned per branch; or a checkout used in place), use a plain directory of files, or clone a
  remote; the choice is written to the configuration. `GET /api/setup`, `POST /api/setup/*`;
  the Connections view works before a workspace exists.
- "+ New" in the outline: policy (with policy-set linking), entitlement, form, PRD from a
  template, and a new driver (base package, copy, or shim class), each through the review and
  opening the new thing afterwards.

- One person, one container: `hosted/docker/single-user/setup.sh <tree>` builds or takes the
  image, makes a bare repository from the tree, copies the engine jars into the `lib` volume,
  mints a sign-in token and an agent token, writes the configuration, starts the container as
  the host user and prints the URL; `~/idmweb/idm …` runs the CLI and the simulator inside it.
- `identity=token`: one shared secret as the sign-in for a trusted single-user host.

## [0.5.0] - 2026-10-06

### Added

- Entitlement editor: display name, description, conflict resolution, multi-valued, and the
  values switchable between the requester's, a fixed list, and a query against the application
  (class, scope, search classes, attributes, result tokens); the XML tab for the rest.

### Changed

- Hosted mode's branch picker is a list of the repository's branches with a "new branch…" entry.

### Fixed

- A file argument (`entitlement.set --definition-file`, `form.set-content`) was deleted before an
  operation that reads it at apply time ran; it now lives until the transaction has finished.

## [0.4.0] - 2026-10-06

Hosted mode (W7): a team on one repository, with sign-in, workspaces, commit and push, roles,
an audit log, the container, and agents. Live on the Point Blue lab.

### Added

- Hosted mode, step 3: the container (`hosted/docker/`: image with the server, page and `idm`
  CLI; compose with Caddy and Keycloak; `build.sh`), agent bearer tokens (`agents=`,
  `agent.<name>.token*`) for non-browser callers, `docs/hosted-install.md`,
  `bin/smoke-container.sh`.

- Hosted mode, step 2: `identity=oidc` — OpenID Connect with discovery, authorization code with
  PKCE, the ID token verified against the provider's JWKS (RS256/384/512, ES256), groups from a
  configurable claim path with the userinfo fallback. A ready Keycloak realm
  (`hosted/keycloak/`) and `bin/smoke-oidc.sh`, which signs in through a real Keycloak in Docker.

- Hosted mode (W7, first step): `serve --hosted hosted.properties`. Sign-in (the `none`
  provider on loopback; OIDC next), a session cookie with CSRF protection, roles from groups
  (editor, deployer), a workspace per user and branch cloned from the team's repository, commit
  and push as the signed-in person, update from the base branch, the pull-request link, the
  server's environments file, and an audit log. The repository bar on the page; local mode shows
  it too when the tree sits in a git checkout. `bin/smoke-hosted.sh`.

## [0.3.0] - 2026-10-05

### Added

- Connections view: environments (vault URL, bind DN, driver set, tier, trust, SSH) created and
  edited from the page with a connection test; the password and each driver secret the tree's
  drivers need, stored in the macOS Keychain or an owner-only file and never shown again. Reached
  from the Vault view's picker, its empty state, and any connection or credential error.
  `GET /api/credentials`, `/api/credentials/secrets`; `POST /api/credentials/{test,environment,environment/remove,secret}`.
- Secret managers: a password or driver secret as a reference to AWS Secrets Manager, Azure Key
  Vault, Google Cloud Secret Manager, CyberArk CCP, BeyondTrust Password Safe, Bitwarden, Bitwarden
  Secrets Manager, a Terraform output or any command, built from a preset, tested
  (`POST /api/credentials/resolve`) and saved as the core's `…Command=` line; helper scripts
  `bin/secrets/cyberark-ccp.sh` and `bin/secrets/beyondtrust.sh`; a *Check* per configured secret.

## [0.2.0] - 2026-10-05

The first release: local mode complete (W0–W6). 0.1.0 was the unreleased spike.

### Changed

- Built against DirXMLDev 0.8.0: the operation factory is reached through the public
  `Registry.Spec.create`, not reflection.

### Added

- W6 packages view: installed packages per driver and the Library against the catalog
  (upgrade, uninstall, revert customized objects, adopt records, install through the review),
  the catalog's packages, and building a package from the tree into the catalog.
  `GET /api/packages`, `POST /api/packages/build`; `serve --catalog DIR` (or `IDM_CATALOG`),
  supplied to every package operation the page runs.

- W5 provisioning views: a PRD's workflow as a diagram with an activity panel (properties,
  links, data items, insert, rename, remove) and a details tab; a form's fields, JSON and
  bindings; the role and resource catalog. New endpoints `GET /api/prd`, `/api/form`,
  `/api/roles`; every change is one of the core's `flow.*`, `form.*`, `role.*`, `resource.*`
  operations through the review dialog.

- W4 simulator view: the corpus with a verdict per case, one case stage by stage (document
  before and after each policy, trace, queries, commands), trying an input without saving it,
  recording expected output, running with a stage's values and comparing two stages. New
  endpoints under `/api/sim/`; `serve --cases DIR`.

- W3 vault view: compare the tree with an environment's vault, plan and run a deploy, see and
  control the drivers, follow a driver's trace. New endpoints under `/api/vault/`; a write to a
  vault needs the environment's name typed into the page, checked by the server.

- W2 structured policy editor: rules, condition groups, actions, arguments and tokens of a
  DirXML Script policy, driven by a grammar table generated from the DTD
  (`tools/dtd2grammar.py`), sharing one draft with the Source tab and checked live by the
  engine's compiler through the preview endpoint.
- W1 configuration editors: GCVs in scope with per-environment override columns, driver
  settings (shim, parameters, engine control values), the filter, policy-set order with drag,
  link and unlink, the schema map, mapping tables, and the stage-override matrix. Configuration
  files and entitlement definitions are editable as XML.
- `POST /api/batch`: several operations as one transaction. A dry run is run against a
  throwaway copy of the tree and returns each changed file before and after, which the review
  dialog shows; `GET /api/config` and `GET /api/overrides` serve the editors.
- W0 spike. `bin/idmweb serve <tree>`: a loopback server over the DirXMLDev core (session
  token, host and origin checks, tree revision on every write) and a page with the outline,
  the policy-flow fishbone, an artifact view in two modes (structured rules, source), the
  references, the validation report, a generated form for each of the core's operations, and
  live reload when anything changes the tree.
