# Installing on Linux, with administrator access

This page is for a Debian or Ubuntu account that can install software for the whole machine,
which on Linux means it can use `sudo`; [Installing Builder](installing.md#words-these-pages-use)
explains `sudo` and how to check. On a Mac, follow [Installing on a Mac](install-mac.md). For a Linux
account that cannot, follow [Installing on Linux, without administrator access](install-linux-without-sudo.md).

It has been tested on Debian 12. On Ubuntu 24.04 it has been tested only as far as the package step.

**The one-command install installs `git`, Python 3.11 and Claude Code itself**, asking for your
`sudo` password once; [Installing Builder's one-command section](installing.md#the-one-command)
says exactly what it installs. This page is the manual route, one command at a time, which still
needs those in place first.

Before you begin, do everything in [Before you start](installing.md#before-you-start): Claude Code
signed in, and the six repositories cloned into `~/src`.

## Run the install

Run these three commands in order, from your home directory, which is where a new terminal window
starts. Type each line, press Return, and wait for it to finish before typing the next. The list
under the commands says what each one does. The first asks for your password, because it uses
`sudo`.

```
sudo python3 ~/src/shipwright/bin/provision-backend
sh ~/src/shipwright/bin/install-payload
python3 ~/src/shipwright/bin/stand-up-backend --shape single --seed-registry --activate
```

Then log out and back in, or open a new login shell, so the commands the install linked are on your
`PATH`. Check with:

```
command -v co agentctl
```

which prints two paths under `~/.local/bin`. Those two lines are how you know the install worked:
`co` and `agentctl` are two of Builder's commands, and the shell has found both.

**What each command does:**

1. `provision-backend` installs the system packages Builder needs: `zsh`, `lsof`, `tmux`, `curl`,
   `gnupg`, Python 3.11, Python's venv support, `getfacl` from the `acl` package, and `bubblewrap` and
   `socat`, which a dispatched session's sandbox needs. It checks each one by running it, and
   changes nothing that is already present.
2. `install-payload` puts the steward, its skills and your knowledge repository in place. On a
   first install, it names the folder where you meet the steward as it places the steward there.
3. `stand-up-backend --shape single --seed-registry --activate` installs Builder as your own account,
   the single-account shape, which is the one these steps install. `--seed-registry` starts your projects registry, the list
   of your projects, from Builder's seed, because the source repositories carry the registry of the
   crews that build Builder, which is not yours. It writes `operator.json`, the file that names
   you as the operator, into the settings folder `~/.config/convivy`, unless you already have one.
   It places Builder's backend, links its commands and the two writing skills, registers the tools
   a session uses to reach the Library, and installs and starts the background services. Before the Library first starts, it creates the Library's
   database and two credentials Orient uses to reach the Library. It prints what each step did and
   ends with `every step reported success (6 of 6 ran)`.

**Run the first command as root only this once, before any crew exists.** A crew's session runs as
your account and can edit the files in `~/src`, so a later `sudo` run of that code would run
whatever a session changed as root. After the first install, install a package a newer release needs
with `sudo apt-get install` yourself, and run `provision-backend` without `sudo` and with
`--no-install`, which checks each package and names what is missing without installing anything.

The other two commands are safe to run again. A second run changes only what is missing or out of
date, and it never replaces a credential: it prints `skipped … since … exists` for each one already
there.

## What the installers print that these pages do not ask you to do

The installers print more steps than these pages give. You can leave every one of them alone. None
of them is needed to meet the steward and build a first crew:

- **A credentials file for the LLM gateway**, `~/.config/convivy/llm-gateway.env`. The gateway is
  a local service that lets agents use models from providers other than Anthropic. It is off by
  default, and nothing on these pages uses it.
- **Checks such as `bin/register-mcp --check` and `bin/provision-backend --check`**, and a pointer to
  `bin/install-jobs --help`. `stand-up-backend` has already run the steps these check, and printed
  what each one did.
- **`claude mcp get ops`**, which asks whether the work-queue tools can reach what they need.
- **A note about invoking the declaration tools explicitly with `python3.11`.** It prints only on
  a machine whose own `python3` is older than 3.11, such as an unsupported Ubuntu 22.04 box. On
  Debian 12 and Ubuntu 24.04, `python3` is 3.11 or later already, and the note does not print.

## Updating

Move to a later release with:

```
curl -fsSL https://convivybuilder.org/install.sh | sh -s -- --update --shape single
```

[Moving to a later release](after-installing.md#moving-to-a-later-release) says what that does,
and what it refuses.

## Next

Go on to [After the install](after-installing.md), which shows what the install put where and takes
you to the steward and your first crew. If a step refused, find its message under [When something
goes wrong](installing.md#when-something-goes-wrong).
