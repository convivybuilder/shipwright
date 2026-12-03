# Release notes

This page says what changed in each release of Builder, newest first, for anyone deciding whether to
install it or move an existing install to a later release. [After the install](after-installing.md#moving-to-a-later-release)
shows how to move.

## 0.8.2, 2026-11-29

**Update to this release if you run a two- or three-account install on 0.8.1.** It fixes the
update that 0.8.1 broke on those shapes: the update rolled back, and the rollback itself could not
finish. This is the release that 0.8.1's notes call "the next release."

### Reviews

- **A three-account install now places the review launcher's own Library credentials**, on install
  and on update, so it can record each review there before posting it.
- **A reviewer or security reviewer can no longer start a sub-agent of its own.** Review-launch now
  denies the Agent tool outright, and records that the denial took effect.

### Updating

- **Updating a two- or three-account install no longer rolls back over write-better.** The
  updater's last check compared write-better with the newest commit on write-better's own main,
  rather than the commit the release names, so once that main moved on, every update rolled back.
  It now checks the commit the release names.
- **An install made with `--no-github-app` updates.** The updater's last check counted the Library's
  person-save step as unfinished whenever no GitHub App was connected, and rolled the update back.
  It now reports that step as not configured, which is what it is until you connect an App.
- **A rollback that 0.8.1 left unfinished on a two- or three-account install can now finish.** Run
  this release's `builder-update --rollback`, then update as usual. Before, the rollback failed the
  same check as the update, its record stayed, and every later update refused.
- **The updater no longer leaves the Library's deploy area writable by its group.** Where an
  account's default umask lets its group write, as on Ubuntu 24.04, the steps the updater ran as
  other accounts left that area group-writable, and the Library refused to start from it. The
  updater now runs those steps with a umask that removes group write. This release still does not
  install the two- and three-account shapes on Ubuntu 24.04; see the known limits below.
- **`builder-update` runs for an account that installed its own Python 3.11**, as a Mac
  account without administrator rights does when it follows the Mac install page. It used to look for
  Python only at Homebrew's path and refuse when nothing was there.

### Installing

- **Every install route now provides `gpg`.** The one-command install on a Mac installs it, and
  `gnupg` is now in the packages an administrator installs in [the Mac install
  steps](install-mac.md), [the install checklist](install-checklist.md) and [the page for
  installing on Linux without sudo](install-linux-without-sudo.md). Orient checks each commit it deploys with `gpg`, and on a clean Mac, or a
  Linux machine set up by that page, the install stopped because `gpg` was missing.

### Uninstalling

- **On a Mac two- or three-account install, the uninstaller now removes the document service**, its
  LaunchDaemon and its socket directory. Before, it reported that nothing was left behind while the
  service was still loaded.
- **The uninstaller removes the run register's socket file**, which it used to leave in the account's
  home.
- **The uninstaller runs for an account that installed its own Python 3.11**, as `builder-update`
  now does.
- **On a Mac two- or three-account install, the uninstaller now removes the `kb` and `ops` entries
  from Claude Code's settings.** It used to report that `claude mcp remove` failed for both and
  leave them in place.
- **Every install shape's removal has been rehearsed**, and [Removing Builder](after-installing.md#removing-builder)
  says when to run the uninstaller again with `--purge-homes`.

### Merging on GitHub

- **`agentctl review-status` no longer reports a pull request ready while a required check's
  latest run is still unfinished or has not started.** It used to fall back to an older,
  already-finished run of that check instead.
- **`agentctl docs merge` now checks with the Library before merging a knowledge-document pull
  request**, instead of merging it straight away.

### Agents

- **A dispatched agent is no longer told to use the Task tool to start another agent.** That tool
  was never available to a dispatched run; the instructions it starts with no longer mention it.
- **A new command, `agentctl switch-model`, switches which model a session runs on**, recording
  the switch and refusing one your install does not allow.
- **A run that times out waiting for its own library card no longer leaves its work item's lease
  held.** Before, that lease stayed active and blocked anyone else from picking up the work item.
- **A crew nested inside another crew no longer needs `--agents-dir` pointed at its own agent
  personas by hand.** `agentctl` now finds them on its own.
- **A crew's session can keep asking you questions on the Slate once its board is full.** The Slate
  is the board of questions a session leaves for you, which Deck shows. When a board reached its
  size limit, every new question was refused. Now the oldest questions you have already answered
  move to an archive file beside the board, one at a time, until the new question fits. Open
  questions are never moved.

### Backend jobs

- **On Linux, a two- or three-account install's Library service no longer restarts in a loop when
  it refuses to start because its store's permissions are wrong.** That refusal needs an operator
  to fix the permissions, so systemd now leaves the service stopped instead of restarting it every
  30 seconds.

### Releasing

- **`tools/release` says how to start again when an old practice build is in the way.** When the
  practice build on disk was made from different commits and the version is not published yet, its
  refusal now prints the command that moves the old build aside.

### Orient

- **Orient no longer names Convivy's own site.** Its page headings, its footers and the message
  shown when access is refused now read your install's name and address from `site.json` in
  Orient's configuration directory. Without that file, Orient calls itself "Orient" and names no
  address. 0.8.0 and 0.8.1 listed this as a known limit.
- **You can set or clear an agent's model from its page in Orient**, and narrow that setting to one
  project from the agents page, which now labels its controls.
- **The policy page grants, lists and revokes extra directories an agent of a crew may read**,
  including for a private crew's agent that has no model set.
- **Orient shows a single review record** at `/engineering/reviews/<record id>`.
- **Spending pages show a black-box crew's spending as one total**, and `/crews` and `/crews/runs`
  no longer show its cost run by run.
- **A project's page no longer lists a declined epic among its open epics.**

### Known limits of this release

- **The two- and three-account installs do not install on Ubuntu 24.04 in this release.** On
  2026-11-29 a three-account install from this release's code on an Ubuntu 24.04 test machine
  stopped at the step that sets up agent-platform's shared area, which only those two shapes run.
  That step needs an interpreter named `python3.11`, and Ubuntu 24.04 ships Python 3.12 and no
  `python3.11`. The single-account install has not been rehearsed on Ubuntu 24.04 in this release.
  Debian 12 and macOS 26 are not affected. A later release fixes this. The partial install it left was removed by the uninstaller as usual: the
  same rehearsal's dry run, real run and `--purge-homes` all exited 0, and nothing of Builder's
  was left.

## 0.8.1, 2026-11-27

**Do not update a two- or three-account install to this release with `builder-update`.** The
update rolls back, and the rollback cannot finish, which leaves every later update refused. The
next release fixes both; Known limits, below, says more. A fresh install of 0.8.1 does not
run the update, so it is not affected. This release fixes the refused reviews of a three-account
install on 0.8.0.

### Reviews

- **Reviews work again on a three-account install.** To post a review, Builder needs the GitHub
  account the [approver](glossary.md) is installed on, the App that posts review checks. 0.8.0
  looked for it in the wrong place, the organisation Builder downloads its own code from. Builder
  now records the right account when you place the approver's key (`github-gate --place-key`), and again when you update to
  this release or rerun the installer, so you need no new key. If the update ends with a warning
  about this, run the command the warning names.
- **Each review now starts with a one-line summary**: the verdict, the commit reviewed, which round
  of review it was, and the review's record number. The rest of the review is posted in full, as
  before. You can choose to post only the verdict, for one repository or for the whole install.
  The record number links to a page only when your install's registry sets
  `_review_record_url_template`.
- **The line a session prints at start-up when work items are waiting on you no longer links to a
  page Builder does not ship.** It prints the count alone, or a link when your install's registry
  sets `_operator_issues_url`.

### Updating

- **Updating a single-account install to 0.8.0 failed and rolled back.** The updater tried to start
  two background services that only the two- and three-account installs have. This release fixes
  it.

### Merging on GitHub

- **Builder can now set up a rule that only an owner of your GitHub organisation may merge into
  `main`**, on the two- and three-account installs. `github-gate --ruleset` prints the rule for you
  to add on GitHub, and `github-gate --check` confirms it is there. Every `github-gate` command now
  needs `--shape`, saying which kind of install it is for.
- **The two-account install's GitHub check covers more.** `github-gate --shape two` prints and
  checks both of that install's rules: one that requires a pull request and the checks you name,
  and the merge rule. It also checks that the agents' account cannot find your own GitHub login, by
  looking in that account's environment, shell profiles and `~/.netrc`, and that the agents' App is
  not installed where Builder downloads its own code. `connect-github --check` looks in more places
  for credentials, including a `gh` login, git credential helpers and SSH keys. The two-account
  install does not apply these rules yet, so until it does, merge each pull request yourself on
  GitHub.

### Known limits of this release

- **Updating a two- or three-account install to 0.8.1 rolls back.** Updating a published 0.8.0
  two-account install to 0.8.1 on Debian 12, on 2026-11-29, rolled back at the updater's last
  check. That check compares write-better with the newest commit on write-better's own main, which
  has moved past the commit 0.8.1 names. On an install made with `--no-github-app`, the same
  check also counts the Library's person-save step as unfinished. A single-account install is not
  affected.
- **That rollback cannot finish.** 0.8.1's rollback runs the same check against the release it
  puts back, and fails it the same way, so the update's record stays and every later update
  refuses. Run the next release's `builder-update --rollback` to finish it, then update.
- **Orient's pages still name Convivy's own site**, in their headings and in the message shown when
  access is refused, as they did in 0.8.0. The text is wrong for your install, but nothing works
  differently because of it.

## 0.8.0, 2026-11-26

### Installing

- **Builder now supports Ubuntu 24.04 in place of Ubuntu 22.04.** Ubuntu 22.04 ships Python 3.10,
  older than the 3.11 Builder needs, and its `python3.11` package fails Builder's checks; Ubuntu
  24.04 ships Python 3.12, which works. The Linux installers now accept whatever `python3` is
  already on the machine once it is 3.11 or later, so on Debian 12 and Ubuntu 24.04 nothing extra
  gets installed. Ubuntu 22.04 still installs, unsupported, the same way any platform not on this
  list does.
- **The one-line installer now asks which permission mode your crews' sessions run in, and whether
  they start with remote control on.** It recommends `auto`, and also offers `bypassPermissions`,
  which runs every tool call without asking; remote control defaults to off. `--permission-mode` and
  `--remote-control` set either one without answering the prompts, and running the installer again
  shows your current settings as the default. Your answers land in a new file, `co-launch.env` in
  `/usr/local/etc/convivy`, which `co` (the command that starts a crew's session) reads; keeping the
  defaults on a fresh install writes nothing there.
- **Creating your GitHub App now starts from a name unique to your install**, instead of the same
  fixed name every install tried first. GitHub App names must be unique across all of GitHub, so a
  second install, or a reinstall, used to collide with the first and force you to edit the name by
  hand on GitHub's form.

### Updating

- **`builder-update --shape two` and `--shape three` now move a two- or three-account install to a
  later release**, the same as `--shape single` already did. `builder-install --update` is the one
  front door for all three shapes; it never guesses which shape your machine runs, so you always
  name it with `--shape`.
- **Updating no longer stops in preflight over write-better's clone**, for most installs.
  `builder-install` now leaves this clone on its local `main` branch at the pinned commit, and
  `builder-update` moves it forward by fast-forwarding `main`. An install made by an older installer
  left that clone on a detached commit instead, so its first update under this release still stops
  in preflight; see "Upgrading from 0.7.0 or 0.7.1" below for the one command that fixes it.
- **Updating now actually finishes**, instead of rolling back on every run. The update's final check
  used to always fail; it now reads the Library's progress correctly, checks against the release
  you are actually moving to, and waits for a job that is still restarting instead of treating it as
  down. See "Upgrading from 0.7.0 or 0.7.1" below if you are moving from one of those releases.

### The three-account install

- **The three-account install, where reviews run as a separate `reviewers` account, now finishes on a real machine.** Through 0.7.1 it had only been
  tested against throwaway setups and stand-in account tools; for this release it ran start to
  finish on a stock Debian 12 machine, with the operator (Builder's word for you) plus an
  `agents`/`reviewers` pair for each entity you register.
- **The three-account install's merge rule now blocks three ways around it**: GitHub's auto-merge, a
  merge-queue rule, and a person-owned account standing in for one of the two required accounts.
  None of those three can substitute for the two GitHub rulesets `github-gate` has you import.

### The Bosun

- **A dispatched run now checks out and holds its own library card for the work item it runs on**,
  rather than sharing one credential with every other run. A library card is what a run uses to
  reach the Library, Builder's record of a project's state and history, for the rest of its work;
  see "Known limits of this release" below for what a crashed run leaves active.
- **Crossing a project's hard spending limit now revokes every library card active on that
  project**, on top of ending each run already underway there.
- **A dispatch with no work item named now respects its project's spending limits too**, closing a
  gap where only a dispatch tied to a work item was checked.
- **The model gateway, which meters what each AI request costs, can now cap what each caller
  spends**, set at the moment its credential is minted, rather than only enforcing a whole
  project's limit.

### Agents

- **Interactive sessions now commit as their crew, using a minted GitHub token, instead of your own
  GitHub login.** This is the same route a dispatched run already used to reach GitHub. If your own
  GitHub login is still signed in on the machine where sessions run, sign it out; anything running
  as your account can still use it.
- **Builder's commands now run under any Python 3.11 or later already on the machine**, instead of
  refusing unless the interpreter is named exactly `python3.11`.
- **A pull request a reviewer is still working on is now held.** A reviewer is the agent that reads
  a pull request for mistakes and posts a verdict; nothing, including an automatic merge, treats the
  pull request as ready until the hold clears.
- **`agentctl gateway-rotate-master` rotates the model gateway's master key.**

### The Library

- **Deck's Approve, Decline and model-choice buttons can now carry a proof signed by a Touch ID
  press on your Mac**, which the Library checks before accepting one of those three acts.
  [After the install](after-installing.md#approving-from-deck-with-a-touch-id-press) walks through
  making a signing root once and enrolling each Mac's own certificate. The proof is required
  wherever Deck's own Library credential has been narrowed; see "Known limits of this release" below
  for where that is.
- **Each project now has a theme, matching the colour Deck already shows for its crew.** Deck sets
  it, the Library stores it, and Orient draws each project's page in it.
- **A crew's knowledge reads can now be scoped to part of the Reference Room**, with `sudo
  agentctl crew-scope`, and the Library enforces that scope itself on every Reference Room read.
- **Each project's ledger can now carry its own subscription spending cap**, apart from its gateway
  cap.
- **A knowledge-document save you sign is now verified, committed and pushed by the Library
  itself.** Orient's editor sends your save through a new document service, which the two- and
  three-account installs place and start; the single-account install still saves in Orient's own
  process, where Orient already runs as you.
- **The Archives now back themselves up to a separate device on a schedule**, with a monthly check
  that the backup is readable.

### Orient

- **An existing two- or three-account install can now move Orient onto its own account.** Through
  0.7.1, Orient ran as the `agents` account, with its control database, both of its Library
  credentials and its own configuration all sitting under `agents`' own home. `sudo
  migrate-orient-account --shape two|three --deploy-signals-bound` moves Orient to its own account,
  created if it isn't already there, rotates both Library credentials rather than carrying them
  over, and turns on Orient's signed document saves. A fresh two- or three-account install puts
  Orient on its own account from the start.
- **Every registered project now has its own page on Orient, drawn in its crew's Deck theme**,
  showing what it is running now, its recent spend, its CI duration by repository, its weekly
  velocity, its changelog and release notes, and the marketing documents it has. A Projects index
  lists every one, each opening its own site.
- **A pull request is now marked ready only once both reviewers have approved its current head
  commit**, rather than any earlier commit either one saw.
- **The security, spending, velocity, cost-performance, activity and knowledge-base pages now read
  their reports from the Library**, instead of a local file Orient wrote itself. The Chart House,
  the part of the Library that holds the state of every project, now says plainly when a project
  has no finished runs yet, rather than reading as empty.

### Deck

- **The cockpit can now merge and close a pull request directly**, each confirmed with a dialog,
  with the row updating at once instead of waiting for the next poll. This is in Deck, the desktop
  application where you pilot each project hands-on. It offers Merge on a repository with no CI once
  reviews pass, reads GitHub's own merge-conflict refusal as a conflict rather than a generic
  failure, and merges with whichever of your linked GitHub accounts can actually push to that
  repository.
- **A pull request a reviewer has put on hold now shows as Held in the cockpit, with no Merge
  button**, and the approval ladder reads each reviewer's latest verdict at the current head
  commit, the same one the merge gate itself checks.
- **Deck's setup pane can now create your GitHub App itself**, forwarding that step's page over
  Deck's own connection and opening it in your browser, so creating the App needs only the click on
  GitHub.
- **A successful setup creates the steward, the first session you talk to after installing
  Builder, on that host.**
- **Deck now holds one connection open per Library host, kept alive by a heartbeat**, rather than
  opening a new one for each request.

### Upgrading from 0.7.0 or 0.7.1

- **If your install was made by the 0.7.0 or 0.7.1 installer, run one command before updating.**
  Those installers left write-better's clone on a detached commit, and `builder-update`'s preflight
  refuses a clone that isn't on `main`:

  ```bash
  git -C ~/src/write-better checkout -B main
  ```

  On a three-account install, run the same command again in the `agents` account's own clone.
- **A single-account install cannot update in place to 0.8.0.** 0.8.0 adds two backup jobs that run
  only where the Library and Orient have their own accounts; a single-account install has neither,
  so `builder-update` fails and rolls back to the old release with every job running again. Use the
  route below instead; a later release fixes the update itself.
- **An install made by the 0.7.0 or 0.7.1 installer may have its clones and its running services on
  different releases**, if a newer release came out after you installed. `builder-update` refuses to
  move such an install, since a clone and its running copy name different commits. To move it to
  0.8.0 anyway, or to move any single-account 0.7.x install, check out the release by hand in all
  five clones, then run the one-line install again:

  ```bash
  for r in shipwright agent-platform library convivy-orient convivy-deck; do git -C ~/src/$r fetch --tags origin && git -C ~/src/$r checkout v0.8.0; done
  ```

  The install still verifies the release's signature and runs the Library's migrations as usual.
  This route was tested on two single-account installs of 0.7.1 on Debian 12, one whose services
  were already on 0.8.0 and one wholly on 0.7.1. It has not been run on a two- or three-account
  install. Installs made from 0.8.0 on do not need this; the installer pins every
  service to the release it verified, so clones and services never drift apart.
- **Move a 0.7.0 install straight to 0.8.0; do not stop at 0.7.1.** Updating to 0.7.1 itself always
  rolled back, from the bugs this release's "Updating" section above fixes.

### Known limits of this release

1. **Once the library-card work ships, a dispatched run will not be able to read or present a
   library card or a crew's operational credential, with one gap.** The `agentctl` command a
   dispatched run executes is a symbolic link into a working tree that an agent running under the
   same account could edit, so such an agent could change what later dispatches run. Fixing that is
   its own piece of work.
2. **The library-card protection above covers only a crew running under its own account.** A crew
   that does not yet have one keeps using its current, shared credential.
3. **Enabling a model provider beyond Anthropic and OpenAI needs an administrator.** DeepSeek,
   Moonshot, Xiaomi and Z.ai ship switched off; `sudo /opt/builder/libexec/model-provider enable
   <provider>` turns one on (`disable <provider>` and `list` are also available), records who did it
   and when, and restarts the model gateway. The two- and three-account installs place this tool;
   the single-account install does not, so it alone cannot enable any provider beyond Anthropic and
   OpenAI.
4. **A run that crashes or is killed leaves things open longer than it should.** Its library card
   stays active until the Individuator, the component that turns a role into a working agent, next
   restarts; its lease on its work item stays active until that lease expires on its own.
   Separately, anything running as Orient's own account can sign for any allowed person and can read
   every knowledge document with no person's token, and the text of a knowledge-base search is
   recorded in the Archives at a level ordinary agent credentials for that product can read, once it
   has passed the usual filtering.
5. **On an install made with `--no-github-app`, a newly registered crew has no CI checks set up**,
   and registration now only warns about this instead of refusing outright as it did through 0.7.1.
   Connecting the GitHub App afterward does not fill them in automatically; someone has to set them
   by hand, in the install's registry file, and load that file with `load_project_registry.py
   --replace`. Compare that file against the Library's live data first; a stale file will overwrite
   live rows.
6. **A Touch ID press is required for Deck's Approve, Decline and model-choice buttons only on the
   two- and three-account installs.** Those installs narrow what Deck's Library credential can do on
   its own, so a signed proof is required there. The single-account install's credential keeps full
   access, so those three actions work there without a Touch ID press.

## 0.7.1, 2026-11-13

### Installing

- **`builder-install --github-app-port <n>` fixes the port the GitHub App setup step serves its
  page on.** Without it, the step picks any free port, which a tool driving the install over SSH
  cannot know in time to forward. Deck uses this to forward the port over its own connection and
  open the page, so creating the App needs only the click on GitHub. A value that isn't a port from
  1 to 65535 refuses before anything is installed.
- **The two- and three-account installs can now enable a model provider beyond Anthropic and
  OpenAI.** DeepSeek, Moonshot, Xiaomi and Z.ai ship switched off; `sudo
  /opt/builder/libexec/model-provider enable <provider>` turns one on, `disable <provider>` turns
  it back off, and `list` shows the state of each. The install places this tool but enables nothing
  itself. The single-account install does not place it.

### The three-account install

- **Each entity now gets its own `agents` and `reviewers` account**, created as part of the
  install, instead of one shared pair for everyone the install registers.

### Backend jobs

- **The `orient-github-capture` job is gone.** Orient no longer captures GitHub activity itself, so
  the job had nothing left to run; it was off by default. If you had switched it on, remove it
  yourself, since the updater and the uninstaller no longer know about it. Its label is
  `com.convivy.orient-github-capture`.
  - On the single-account install, on a Mac, run `launchctl bootout gui/$(id -u)/com.convivy.orient-github-capture`
    and delete `~/Library/LaunchAgents/com.convivy.orient-github-capture.plist`. On Linux, run
    `systemctl --user disable --now com.convivy.orient-github-capture.timer` and delete that timer
    and its `.service` from `~/.config/systemd/user`.
  - On the two- and three-account installs it ran as a system job. On a Mac, run
    `sudo launchctl bootout system/com.convivy.orient-github-capture` and delete
    `/Library/LaunchDaemons/com.convivy.orient-github-capture.plist`. On Linux, run
    `sudo systemctl disable --now com.convivy.orient-github-capture.timer` and delete that timer
    and its `.service` from `/etc/systemd/system`.

## 0.7.0, 2026-11-08

### Installing

- **The one-line installer now installs what it can, instead of only naming what's missing.** It
  installs `git`, Python 3.11, Claude Code and, on a Mac, `tmux`, using `apt-get` on Linux (with
  `sudo`) and Homebrew on a Mac, bootstrapping Homebrew itself when an administrator is at the
  keyboard. It still names what it has no route to install: an account with no administrator
  rights and no Homebrew already there, and signing in to Claude Code, which stays something you do
  yourself.
- **Builder's commands are now found over a plain SSH connection, not only inside an interactive
  session.** The install adds `~/.local/bin` to `PATH` in `~/.bashrc` (bash) or `~/.zshenv` (zsh),
  the files a non-login command reads; without this line, a tool running a Builder command by name
  over SSH could not find it. The same line also adds `/opt/homebrew/bin`, so a Mac finds
  Homebrew's `tmux` too.
- **The install now creates the credential Deck needs to approve, decline and set a model from the
  cockpit.** Without it, a fresh install failed at those three actions. This form of the credential
  is temporary; a later release requires its own Touch ID press for each of the three instead.
- **Orient's Writing Desk now finds draft posts on a fresh install.** The install grants Orient's
  own credential the permission it needs to see drafts; updating an existing install grants it too,
  by replacing that credential once.
- **Builder's releases are signed, starting with this one.** `release-signers` carries the key that
  signs each release, held in a Secure Enclave that cannot export it and confirmed for every
  signature. Run
  `builder-install --verify 0.7.0` to check a release yourself: it checks the release's signature
  against that key, every clone's commit against what the release names, and the published
  archive's checksum, fetching what it needs itself if you point it at nothing. The one-line install
  from the site now runs this same check before any installer, including when installing 0.7.0
  itself. The Homebrew copy checks itself the same way; a copy installed before 9 November 2026
  stops with `could not check` before any installer runs, so run `brew update` and then `brew
  reinstall convivybuilder/tap/builder` to replace it.
- **An install can now actually add a crew.** Before this release, no install had a credential able
  to write the crew registry, so creating a crew always refused. The Library now mints a credential
  for exactly that, on a fresh install and on an update.
- **Builder gets an updater.** `builder-update --shape single` reports what moving to a later
  release would do, asks you to confirm, then stops every job, backs up the database, installs the
  release, starts everything again, and checks itself before finishing, undoing everything on any
  failure. `--rollback` finishes an update that stopped partway. It checks the release the same way
  `--verify` does, so an install made before this release has no key yet to check against. `--shape
  two` and `--shape three` both refuse for now; only the single-account shape can update.
- **`install-jobs` can report, stop and start Builder's background jobs by hand** (`--running`,
  `--stop [LABEL...]`, `--start LABEL...`). This is the same piece the updater uses to stop
  everything before moving a release and start it again after.
- **The installers can now target a release explicitly.** Pass `--release vX.Y.Z` to
  `install-backend` or `stand-up-backend`, or a release tag to `install-payload`, and each checks
  out exactly that tag instead of always tracking `main` or `stable`.
- **Builder gets an uninstaller for every account shape.** `bin/uninstall-builder` already removed a
  single-account install; it now removes the two-account and three-account shapes too, each tested,
  including the knowledge index the `agents` account builds for itself on both shapes. The
  two-account install itself still refuses to finish setting up at this release, so there is nothing
  yet to uninstall on that shape.
- **What was called the two-account install is now called the three-account install**, since the
  count now includes you, the operator. The name "two-account install" moves to a plain `agents`
  account with no separate `reviewers` account; the account-provisioning tools already know this
  shape, but `stand-up-backend --shape two` still refuses until the rest of it is built.
- **`builder-install --shape three` runs every step of the three-account install in order**,
  checking first that you have administrator rights and a supported platform (Debian 12, Ubuntu
  22.04 or macOS 26). It clones the release a second time, into the `agents` account's home, and
  checks that clone against the same signed release manifest before anything reads it. At this
  release it had been tested only against throwaway setups and
  stand-in account tools, not yet on a real machine.
- **`builder-install --shape two` runs the same steps, minus everything the three-account shape's
  review needs**: no `reviewers` account, no review launcher, no approver key. It was tested the
  same way as shape three, not yet on a real machine either. This shape's merge rule, which would
  let through only a pull request the operator merges, is not in this release, so merge each pull
  request yourself, from another device, through GitHub's own web page, until it ships.
- **The one-command server install now creates your GitHub App itself, as its last step**, instead
  of leaving that for afterward. Open the address it prints and click **Create GitHub App**, or
  paste the redirect's address at the terminal if you're over SSH. `--no-github-app` skips this
  step.
- **The single-account install's "Enforced" merge mode is gone.** "Instruction only" remains, where
  your agents' own instructions are what stop them from merging. "Deterministic", a mode where GitHub
  itself refuses an agent's merge, is designed and documented, but still waits on a rehearsal before it ships.
- **Every service's Python dependencies now install from a hash-locked lockfile**, instead of a
  plain list of names and versions, so an install never puts in place a package whose hash
  doesn't match the one the lockfile pins.
- **`install-payload` now refuses a local branch that's behind its own origin.** Pointed at a
  `--ref` naming a local branch, it fetches and compares first, instead of installing whatever that
  branch last happened to hold.
- **Each install now has its own configuration repository.** Setting up the backend creates
  `install` inside the Builder root, a git repository with no remote, to hold an install's other
  non-secret configuration separately from the clones an update replaces.
- **A crew, product or person your install registers is your own data.** It lives only in that
  install's own configuration and Reference Room, Builder's name for what many call a knowledge
  base, never in a Builder release, so the release build does not scan for those names.
- **The laptop install now sets up the SSH configuration Deck's crew sidebar reads**, so the
  sidebar is no longer empty after a laptop install. This needs three things already set up on the
  laptop: the server's private-network address in your operator configuration, an SSH host alias
  for the server, and a mounted share of the account that runs your crews. If one is missing, Deck
  still installs, the install finishes and names what's left to do, and running it again is safe.
- **The knowledge index is no longer silently empty after a fresh install.** `agentctl kb sync`
  asks the Library for the project registry; running it before the Library was ready used to refuse
  every document and leave the index empty, with no retry. The install and the updater now run it
  only once the Library is answering.
- **The install now also sets up `bubblewrap` and `socat` on Linux**, which a dispatched session's
  sandbox needs; without them, a session refused to start. The three-account install now runs this
  step too.
- **Each crew now gets its own credentials for the work queue, the list of every work item across
  your projects.** The work-queue tools use only a crew's own credential now, with no shared one to
  fall back on. The install and every update mint a pair for each registered crew; `new-crew` mints
  one for a new crew, and you can mint one by hand with `mint-crew-ops-credentials`.
- **A dispatch can now start on an install with no GitHub connected.** It used to stop, asking for
  a GitHub App and a Library credential that such an install never has.

### The Bosun

- **A usage hold now follows you when you switch accounts.** It used to keep reading the account
  you switched away from, holding every dispatch until that old account's usage window reset. Each
  run now records which account it bills, and a held run re-checks every five minutes, so
  switching accounts releases the hold within one interval.
- **Codex's ChatGPT-subscription usage now gets its own ledger lane**, so it is never added
  together with Claude's subscription usage into one spending figure.
- **The daily run digest now flags two more problems**: a run whose reservation was reclaimed
  while it was held, and one whose GitHub token failed to re-mint after a hold. Both used to pass
  through unflagged.
- **A run's cost now always reaches the spend ledger when it finishes**, dated to the day it
  actually finished. It used to sometimes go missing.

### Agents

- **A killed run's lease on its work item is now released too.** Only a run that finished on its
  own used to release its lease; a run that was killed left its work item stuck checked out.
- **GitHub tokens are now minted from one place for every action**, with a log of every mint that
  only you can read. The same change fixed a detached `agentctl spawn` crashing while minting its
  token, and `pr-ready`/`auto-ready` losing the access they need partway through an outage.
- **A dispatched run's sandbox is tighter.**
- **Reviewers run under their own allow-list**, separate from a coder's.
- **`agentctl spawn --trial` now keeps a trial run's own commits and pull-request text out of what
  its own model reads.**
- **`kb_update` and `kb_create` can now create a brand-new document**, where before they refused
  when the Library had no record of it yet. The Library can also reclaim a checkout a dead session
  left behind, instead of refusing everyone else on it.
- **Reasoning replies show their thinking again, and DeepSeek is billed at its real peak rate.** Each
  model also now reports its real Claude Code context window.
- **Claude Sonnet 5.5's cached token reads are now billed at their real rate**, $0.10 per million
  tokens.
- **A coder can now be dispatched on Claude Haiku 5.5**, with `agentctl spawn --model haiku-5-5`.
- **A dispatched run can now build a Swift package.**
- **`agentctl close-orphaned-runs` now closes only the runs you name, and records why each one
  died**, instead of also closing runs beyond the ones you gave it.
- **A run that died before its process id was recorded now reads as dead**, instead of stuck.
- **A run's own record stays in place while the dispatch that started it is still finishing**,
  instead of appearing to vanish for a moment.
- **A declined work item no longer counts toward the work still waiting on you.**
- **A run's record now includes the review verdict it received, and which pull request it went
  to.**
- **A reviewer's verdict now posts to the pull request from your own GitHub App**, rather than
  from whichever token happened to run the review.
- **`agentctl spawn --pr N --review-sha S` now pins a review to one specific commit of the pull
  request**, rather than always its latest.
- **Registering a new crew no longer fails.** `new-crew` now tells the agent to give the registry
  the crew's home directory as a path under the Builder root, instead of a full path the registry
  used to refuse.
- **Builder no longer creates child sessions nested under a crew.** `new-subcrew` now refuses and
  sends the request to `new-crew` instead, which starts a new crew with an empty session list.
  Grouping related crews is now something you do in Deck, not something session names encode.
- **A crew's session can now start on a Linux server where `tmux` isn't already running.**
  `session-agent start` now starts `tmux` itself there; before, it called macOS's `launchctl`, so
  a session could not start on a fresh Debian install. macOS is unchanged.
- **`rollover`, `handoff-pickup` and `handoff-leave` now ship as installed skills.** They hand a
  session's state to the one that resumes it, and the install links all three automatically, so a
  session handing off work always finds its counterpart ready.
- **The handoff skills no longer describe a queue drain that doesn't happen.** `handoff-leave`,
  `handoff-pickup` and `write-bead` now say a released work item returns to open, where any session
  can take it.
- **`apps_crew` is a new, optional setting in your install's configuration**, documented in
  `agent-platform`'s example configuration file. Leaving it out is fine; an install with no apps
  crew doesn't set it.

### The Library

- **The projects registry now lives in one table in the Library, never a file on any machine.**
  The install seeds that table once, carrying forward any crews an earlier release registered.
  After that, a crew registers directly with the Library, and every reader asks the Library
  instead of reading a local copy. Updating an install made before this release grants it the
  credential it needs for this automatically, the first time it runs.
- **`kb apply` now checks with the Library before committing a document write**, and creating a
  brand-new document needs no checkout first.
- **An agent now joins the Library's roster automatically once its definition is in the
  knowledge repository**, with no separate registration step.
- **`root-ca enroll <host>` now sets up a new machine's certificate automatically**: it pulls the
  certificate request over SSH, signs it once you confirm, and registers the machine, instead of a
  manual certificate exchange.
- **The Library's mutual-TLS listener, which accepts only a client holding a certificate it
  trusts, can now bind to a network address, not only the machine's own loopback address**, for a
  server reached from another machine. Its plain, unencrypted
  listener now refuses to bind anywhere but loopback.
- **A draft post in Orient's Writing Desk is now readable only by someone Orient has specifically
  granted draft access**, not by anyone who can already read published posts.

### Orient

- **A fresh install has no way to log in to Orient's pages yet.** Orient, Builder's view of the
  whole system for understanding what's happening rather than doing things, learns who is visiting
  from Cloudflare Access or from its own Tailscale network, and the install sets up neither, so
  every page refuses you. The command to set this up does not exist yet.
- **A project's page now shows its live Course (the route mapped out to its goal) and epics (the
  pieces of work that make it up), its changelog and release notes, and its recent
  knowledge-document commits**, each scoped to who may see it.
- **Two pages are new: a project list and past runs**, both reachable from navigation, plus
  **/model-comparison**, which groups finished runs by agent and model.
- **/tech-debt is rebuilt on the Library's own corrections queue**, where work that arrives
  outside the plan, such as a defect found along the way, is tracked.
- **A page served from a saved copy now says so**, with a visible banner, instead of looking
  current.
- **Project tables now show the display name and aliases from your own install's registry**,
  rather than a fixed list.
- **A proposed epic can now be declined or re-proposed.**
- **Writing Desk posts and their revisions now copy into the Archives**, Builder's record of what
  happened, including a post with no recorded author.
- **A ledger now shows its subscription lane beside its gateway total**, instead of just one of
  the two.

### Deck

- **The cockpit now lists a project's sessions alongside its dispatched runs**, each with its own
  working-on line, falling back to its last dispatch when there's nothing newer; that line no
  longer names a bare work-item id.
- **Each epic shows its reference key beside its title.**
- **The right column's tabs are now ordered Cockpit, Slate, Shell, Local.** The Slate is where a
  crew's session leaves questions it needs you to answer, and where you leave notes for it.
- **The pre-install check and the installer both now run through your login shell**, and Deck no
  longer trusts a stale SSH connection that only looks alive.
- **The cockpit can now decline a proposed epic directly.**
- **The cockpit's Sessions panel now shows who is attached to each session.**
- **Closing anything opened from the cockpit returns you to what opened it.**
- **Served crews now list in the same order on the rail and in Settings**, instead of two
  different orders.
- **Unpinning a served crew keeps it unpinned**, and a running crew that isn't pinned stays listed
  under START rather than moving to Other Sessions.
- **The START picker's popover now draws on Builder's own background.**

### This site

- **[An install checklist](install-checklist.md)** lists every step you do by hand, across the
  whole install, as one page of checkboxes.
- **[Supported setups](supported-setups.md)** lists the operating systems, processors and account
  shapes Builder installs on.

## 0.6.3, 2026-10-16

### The Library

- **A background job that archives old signals no longer fails when the Library is busy.**
  Signals are observations worth keeping that aren't yet a piece of work, and this job moves old
  ones out of the Library's main database into a separate cold-storage one. If the Library was
  writing at the same moment, the job used to end with a "database is locked" error; it now waits
  for a bounded time and finishes once the write is done.

### Jobs

- **The `ci-result-fetch` job is gone.** It ran a script the Library no longer has, so a machine
  that had turned it on would see it fail every run. A fresh install never started it; moving to
  this release does not remove a copy you turned on yourself, so turn that off by hand.

## 0.6.2, 2026-10-15

### Installing

- **A Mac can now install with Homebrew.** `brew install convivybuilder/tap/builder` installs
  Builder's installer, pinned to this release, along with Python 3.11 and `tmux`. Then run
  `builder-install`, or `builder-install --role laptop` on the laptop you work from. Each release
  updates the Homebrew formula, so `brew upgrade` brings the installer to the newest release.
  [Installing Builder](installing.md) covers both the Homebrew and the one-line `curl` install.
- **The laptop install now asks only for what Deck needs**: `git`, Python 3.11, and `swift` from
  Apple's Command Line Tools. It used to refuse a laptop without Claude Code or `tmux`, which only
  the server actually runs.

### Spending limits

- **The Bosun now enforces both of a project's spending limits.** The Library decides what each
  project may spend. When a project crosses its soft limit, the Bosun refuses to start an agent
  for any of that project's work items and records why, so `agentctl status` names the limit as
  the cause. When a project crosses its hard limit, each agent already running on that project
  ends its run once it notices, checking no more often than once every 20 seconds and only between
  steps, so it can finish a long-running command, such as a build, before it stops.

### Work items and the Course

- **A work item filed under the wrong project can now move**, with everything under it and all of
  its history. Before this release it had to be closed and filed again.
- **A re-approved epic now returns to its old place on the Course**, rather than the end, when
  nothing but new epics has moved since it was demoted.
- **A work item can now carry a short description**, up to 25 characters, for places with no room
  for a full title, such as Deck's compact view of the Course.

### Orient

- **Each page now shows only the projects its viewer may see**, and a viewer who may see none
  gets a page that says so.
- **A table in a Reference Room document can now be edited as it appears**, cell by cell, the way
  a paragraph can. The Reference Room holds your project's canonical knowledge; many systems call
  this a knowledge base.
- **Build-plan documents in the Reference Room can now be browsed.**

### Agents

- **A run now ends with every process its agent started**, so nothing an agent left running in
  the background outlives the run.
- **A crew's repository can now live under a GitHub owner other than your main one.** An agent
  working in it gets its GitHub token from your GitHub App's installation on that owner.

### This site

- **[Choosing a tool](choosing-a-tool.md)** is new. It compares the tools for building software with
  AI agents, Builder among them, and is linked from the top of every page.

## 0.6.1, 2026-10-13

These notes begin with 0.6.2. GitHub shows every change 0.6.1 made to the installer and the
documentation in [a comparison of the two releases](https://github.com/convivybuilder/shipwright/compare/v0.6.0...v0.6.1).

## 0.6.0, 2026-10-10

The first public release.
