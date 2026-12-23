---
name: fable-playbook
description: Rules for working in this fork of pop-os/cosmic-epoch, the COSMIC superproject of git submodules - reading component source at the right version, tracing a COSMIC bug to its component, building a sysext, and the upstream ban on LLM-made contributions. Use for any work in this repository, and before proposing anything to a pop-os repository.
---

# Fable playbook: cosmic-epoch (fork)

This is a personal fork of the superproject that pins every COSMIC component. It holds no component
code of its own: a `justfile`, a few release scripts, and about 30 submodules that point at `pop-os`
repositories. It is most useful as a map and as a source of truth for how a given COSMIC version
behaves. It is rarely the right place for a fix.

## The rule that decides everything else

**Upstream refuses LLM-made contributions.** `.github/PULL_REQUEST_TEMPLATE.md` (2026-09-30) asks the
author to confirm that a pull request has no LLM-generated code, comments or description, and
`scripts/policy-update.sh` copies the same template to the component repositories. So:

- Never open a pull request, issue or comment on a `pop-os` repository, and never draft one to be
  pasted there.
- Never tick that checkbox for the fork's owner.
- What you can give is evidence: the component, the file and line, the commit, the log, the steps
  that reproduce it. The owner then writes the fix and the report in their own words.
- Work that stays in this fork is not covered by that policy. Keep it out of any branch meant for
  upstream.

## Which place to look

| The question | Where it is answered |
|---|---|
| A shortcut, its action name, or a key that does nothing | `cosmic-settings-daemon` (the config types and the defaults) and `cosmic-comp` (what runs) |
| Windows, workspaces, tiling, outputs | `cosmic-comp`, and `cosmic-randr` for display settings |
| The panel, the dock, an applet | `cosmic-panel` and `cosmic-applets` |
| Login and lock screen | `cosmic-greeter` |
| A settings page that saves nothing | `cosmic-settings` for the page, then the component that reads the key |
| A widget that looks or behaves wrong in several apps | `libcosmic`, which is not a submodule here |
| How to collect logs, attach a debugger, or profile | `docs/DEBUGGING.md` |

## Read the version that is running

The pins here are the state of one day, and a distribution package is another. An answer from the
wrong version is the most likely mistake in this repository.

1. Get the installed version from the machine, for example `pacman -Q cosmic-comp`. If nobody can run
   it, ask, or state which version you read.
2. A fresh clone has empty submodule directories. Fetch only the one you need:
   `git submodule update --init cosmic-comp`. A cloud session may not be allowed to reach `pop-os`:
   try one before you plan around it, and say so if it is refused.
3. Check out the matching tag or commit inside the submodule. Releases are tagged `epoch-<version>`.
4. Quote the file, the line and the commit with every claim about behaviour.

Look at the code that reads a setting, not only at the type that defines it. A value can parse, be
saved, and still be ignored.

## Where the usual fix is the wrong one

| Situation | The move that looks right | What to do here |
|---|---|---|
| A component has a bug | Commit a fix in the submodule and move the pin | The pin would point at a commit that exists nowhere else. Report the evidence. A private patch needs a fork of that component |
| `git status` shows a submodule as changed | Add it with the rest | Leave it out. `git add -A` here moves pins by accident: add files by name |
| Pins are old | Run `git submodule update --remote` and commit | Sync this fork from upstream instead. Its maintainers move the pins |
| A script in `scripts/` seems to do the job | Run it | Do not. `tag.sh`, `version-update.sh` and `policy-update.sh` are for the maintainers: they force-push to the component repositories, and the last two open pull requests |
| You want to know if it builds | Run `just build` | That builds every component. Build the one that matters: `just cosmic-comp/build-release` |
| You want to try a build | Run `just install` | It writes under `/usr/local` with no uninstall. `just sysext` makes a removable image in `cosmic-sysext/` |
| `just clean` before a retry | Run it | It deletes every `target/` directory, so the next build starts from nothing |

## Branches

- `master` follows `pop-os/cosmic-epoch`. This `.claude/` directory is the one thing on it that
  upstream does not have, so a sync from upstream makes a merge commit. That is expected.
- Start a branch that the owner may send upstream from upstream's `master`, not from this one.
- A pull request opened here must have this fork as its base. GitHub offers the upstream repository
  first, so read the base before you create one.

## What proves a claim

| The claim | It is proven when |
|---|---|
| "COSMIC does X" | You read it in the source at the version in question, or saw it on a machine with that version. Say which |
| "This component causes the bug" | The log of that component shows it, or a run without the component does not have it |
| "It builds" | `just <component>/build-release` ended with status 0, and you read that status and not the one of a pipe |
| "The fix works" | Someone logged in to a session that runs it. A build is not a run |

Mark the rest as "plausible". When a cause surprises you, test the dull explanation first: another
version, a stale user config that overrides the default, a session that was not restarted.

## The report

Start with the answer or with what the owner must do. Give the version you read, separate what you
ran from what you read, and list what you did not check. A full build takes far longer than the
reading does, so give the two times apart.

## Keeping this file current

Fitted on 2026-12-23 to Opus 5.6 and Sonnet 5.6. Audit it at the next model release, and read the
pull request template again before you rely on the rule above: upstream can change it. General
advice such as "double-check your work" is left out on purpose, because the models do it unprompted.
