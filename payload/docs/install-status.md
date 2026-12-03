# What does not work yet

_Last checked against Builder 0.8.2, on 2026-11-29._

Every step on the install pages has been run on a Debian 12 or macOS 26 test machine, except what
this page lists. Where there is something to do in the meantime, each entry says what.

## Installing

- **The one command's GitHub App step has not been run on a test machine.** Near its end, the
  install pauses to create your GitHub App. Until that step has been tested, add `--no-github-app`
  to the install and create the App by hand, as [Connecting GitHub](connecting-github.md) shows.
- **On a Mac, the one command has not yet installed a published release from the site.** It has on
  Debian.
- **The manual steps on [Installing on a Mac](install-mac.md) have not been run on a clean Mac.**
  The one command has.
- **The two- and three-account installs do not install on Ubuntu 24.04 in this release.** On
  2026-11-29 a three-account install from this release's code on an Ubuntu 24.04 test machine
  stopped at the step that sets up agent-platform's shared area, which only those two shapes run.
  That step needs an interpreter named `python3.11`, and Ubuntu 24.04 ships Python 3.12 and no
  `python3.11`. The single-account install has not been rehearsed on Ubuntu 24.04 in this release.
  Debian 12 and macOS 26 are not affected. A later release fixes this.
- **The two-account install (`--shape two`) has been installed, but nobody has yet used it to write
  code.** On 2026-11-29 it was installed from the published 0.8.1 release on Debian 12 and macOS 26
  test machines, and from the published 0.8.0 release on Debian 12, each with `--no-github-app`,
  and each install finished. Nobody has yet seen a crew session on it commit a program, or a pull
  request it opened get reviewed. The single-account and three-account
  installs have been rehearsed end to end on Debian 12 and macOS 26 test machines. This release's
  three-account rehearsals ran with `--no-github-app`.
- **The two-account install's merge rule is not run end to end yet.** `github-gate --shape two`
  prints and checks the two GitHub rulesets it needs on `main`, one that refuses every update
  except a pull request the operator merges, but `stand-up-backend --shape two` does not yet
  point the install at them, so merge each pull request yourself, from another device, through
  GitHub's own web page, until it does.
- **On a Mac, nobody has yet seen the steward create a crew whose session writes code.** On Debian
  it has.
- **Orient fails its first start on a fresh install.** Its supervisor restarts it moments later, and
  it runs from then on. The error that first start leaves in Orient's log needs nothing from you.

## Working from a laptop

- **Deck's steps for adding a server have not been run against a real server and laptop.** [After
  the install](after-installing.md#meet-the-steward) gives them.
- **Deck does not notify you when the account that runs your crews is logged out.** Its Hosts window
  shows it.
- **Deck on a second Mac, reaching the first over SSH, has not been seen working.**

## Using Builder

- **Orient's pages refuse every visitor on a fresh install.** The install sets up no way to sign in
  to Orient, and the command that will is not built yet.
- **The Library approves every merge you start from Deck or Orient.** It does not yet stop a merge
  nobody reviewed. An agent's merge takes a separate path, which refuses anything your [agent
  policy](customizing.md#the-agent-policy) does not permit.

## Updating and removing

- **The updater has been rehearsed against one published release, and that update rolled back.**
  The single-account update was rehearsed on Debian on 2026-11-17, and the three-account update
  (`--shape three`) on Debian 12 and macOS 26 on 2026-11-19, both against rehearsal releases. So
  was a three-account rollback on macOS 26, which put the earlier release back with every job
  running. The two-account update (`--shape two`) has been rehearsed once, from a published 0.8.0
  install to 0.8.1 on Debian 12 on 2026-11-29, and it rolled back. An install from before
  0.7.0 moves once by the manual route in [After the
  install](after-installing.md#moving-to-a-later-release), to reach a signed release first.
  Nobody has yet carried an earlier install's registered crews forward through an update. Updating a
  two- or three-account install to 0.8.1 rolled back, and that rollback could not finish; 0.8.2
  fixes both, and the [release notes](release-notes.md) say how. A single-account install was
  not affected.
- **Rerunning `stand-up-backend --shape two|three` on an install from before the Library had its
  own service account moves the Library's data to that account and takes its old units, which
  still named `agents`, out of the supervisor, so the step right after writes the account's own
  fresh ones rather than refusing a unit it does not recognise. Seen on a Debian 12 rehearsal,
  not yet on a real adopter's machine.**
- **The uninstaller has been run only on test machines.** On 2026-12-01, from the code the next
  release carries, it removed all four setups (single-account with and without the administrator
  password, two-account, three-account) after an update on Debian 12, Ubuntu 24.04 and macOS 26
  test machines, and left only what [Removing Builder](after-installing.md#removing-builder) says
  it keeps. On this release it removes the partial Ubuntu 24.04 install the entry above describes.
  Nobody has yet run it on a machine in real use.

## Checking a release

**Only the release manifest is signed; the release tags and the `stable` branch are not.** The one
command checks every clone against the signed manifest before installing. If you cloned the
repositories yourself, check them with this, putting your release's version in place of `vX.Y.Z`:

```
curl -fsSL https://convivybuilder.org/install.sh | sh -s -- --verify vX.Y.Z
```
