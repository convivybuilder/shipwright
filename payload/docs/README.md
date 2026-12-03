# Convivy Builder

Builder is a way to build software, or any project, with a crew of AI agents that can read what
your project is for, what it has decided and what has happened so far. Your first conversation is
with the steward, which asks what you want to build and sets up a crew to build it with you.

An AI agent is an AI model, such as Claude, given a role and the tools it may use, and put to work
on a task. The steward is the first one you meet, and it explains each part of Builder when your
work reaches it, so you can start without having written a program before.

Builder is free and open source, under the Apache 2.0 licence. Its current release is 0.8.1,
published on 2026-11-27, and [Installing Builder](installing.md) takes you through installing it.
The rest of this site describes Builder as it is designed to work.

## New in 0.8.1

0.8.1 fixes reviews on the three-account install, which 0.8.0 refused every time, and makes a few
smaller changes the [release notes](release-notes.md) list.

- **Do not update a two- or three-account install to 0.8.1 with `builder-update`.** The update
  rolls back and cannot finish rolling back; the next release fixes both. A fresh install of 0.8.1
  does not run the update, so it is not affected, and neither is a single-account install.
- **Reviews work again on a three-account install.** Builder now records the GitHub account the
  approver App is installed on, so each review can be posted.
- **Each review starts with a one-line summary** of its verdict, the commit reviewed and the round
  of review it was.
- **`github-gate --ruleset` prints a rule that only an owner of your GitHub organisation may merge
  into `main`**, and `github-gate --check` confirms it is there.

## New in 0.8.0

0.8.0 is a big release. The [release notes](release-notes.md) list every change; these are the
ones you will notice first.

- **The three-account install finishes on a real machine.** Each entity you register gets its own
  pair of accounts, one its agents work in and one its reviewers work in.
- **`builder-install --update` now takes two- and three-account installs**, as well as
  single-account ones; name the shape you installed with `--shape`. A single-account install
  cannot update in place to 0.8.0 itself: the update stops at its restart step and puts the install
  back on its old release. The release notes' "Upgrading from 0.7.0 or 0.7.1" gives the route that
  works.
- **An agent now works under a library card for the one work item it was given.** Crossing a
  project's hard spending limit takes every card on that project away at once.
- **The Library itself verifies, commits and pushes a knowledge document you sign and save**, and
  Deck's Approve, Decline and model-choice buttons can carry a proof signed with a Touch ID press.
- **Deck's cockpit can merge and close a pull request**, and its setup pane can create your
  GitHub App and then the steward.
- **Orient gives every project its own page**, drawn in the colour Deck already shows for its crew.

## Install Builder

Builder runs its sessions on a server that stays on, and you work from Deck on your laptop.
[Installing Builder](installing.md) explains that layout and how to clone the repositories, then
sends you to the page for your server:

- **[Installing on Linux, with administrator access](install-linux.md)**
- **[Installing on Linux, without administrator access](install-linux-without-sudo.md)**
- **[Installing on a Mac](install-mac.md)**

Builder's source is public, in the [convivybuilder organisation on
GitHub](https://github.com/convivybuilder): [shipwright](https://github.com/convivybuilder/shipwright),
[agent-platform](https://github.com/convivybuilder/agent-platform),
[library](https://github.com/convivybuilder/library),
[convivy-orient](https://github.com/convivybuilder/convivy-orient),
[convivy-deck](https://github.com/convivybuilder/convivy-deck) and
[write-better](https://github.com/convivybuilder/write-better).

## Start here

These pages assume you have never seen Builder. Read them in this order if you are new, or go
straight to the one you need.

- **[Why Builder](why-builder.md)** explains what goes wrong when people build with AI today, and
  what Builder does about it.
- **[Choosing a tool](choosing-a-tool.md)** compares the tools for building software with AI
  agents, Builder among them, and names the cases where another tool will serve you better.
- **[Tips from Builder's author](jays-tips.md)** collects advice on working with Builder day to
  day.
- **[Glossary](glossary.md)** explains, one at a time, the words Builder uses.
- **[How Builder works](how-builder-works.md)** shows how the parts fit together.
- **[Documentation](documentation.md)** covers getting started and guides for particular jobs.
- **[Customizing Builder](customizing.md)** shows how to change what your agents are told and
  what they may do.
- **[Forking Builder](forking.md)** shows how to run your own copy of Builder and take its later
  changes by choice.
- **[On the horizon](on-the-horizon.md)** describes what Builder will do next.
