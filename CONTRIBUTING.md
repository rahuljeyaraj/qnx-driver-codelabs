<!--
SPDX-FileCopyrightText: 2026 Rahul Jeyaraj
SPDX-License-Identifier: Apache-2.0
-->

# Contributing to qnx-driver-codelabs

Thank you for helping. This file covers what may go in the repository,
how the code is written, how commits look, and how changes get merged.
Please read it before opening a pull request.

## Issues

- **Bugs:** open an issue with the bug form. It asks for the folder,
  the tag or commit, the SDP version, the board, the steps and what the
  check script printed.
- **A mistake in the codelab text:** open an issue here too, and say
  which codelab and which step.
- **Security problems:** never in a public issue. See
  [SECURITY.md](SECURITY.md).
- **Problems in QNX or the Raspberry Pi BSP:** report them to QNX
  through their own channels. An issue here may describe a workaround
  and link to that report.

## What may go in the repository

- **Nothing from the QNX SDP.** No QNX headers, libraries, or code
  copied from samples installed with the SDP. Source files only
  `#include` QNX headers. The SDP licence does not allow giving those
  files to others.
- **Code written for the codelabs.** It is new, small and written from
  scratch. No code copied from the QNX documentation, from GPL projects
  or from vendor code that is not open source.
- **The step files match the codelab text.** Each file in a `steps/`
  folder is byte for byte the code that the codelab shows at the end of
  that step. A change to a step file is also a change to the codelab.

## Code style

C code follows FreeBSD [style(9)](https://man.freebsd.org/cgi/man.cgi?query=style&sektion=9).
[.clang-format](.clang-format) is taken from `freebsd-src`, and CI checks
it with clang-format 18.1.8. Use exactly that release, because others
within 18.1 format some code differently.

```sh
pip install clang-format==18.1.8
clang-format -i path/to/file.c
```

The step files are not checked. They are laid out for a reader of the
codelab, so they keep the codelab's layout.

The points that matter most:

- Tabs 8 wide, 80 columns. Return type on its own line. Function opening
  brace on its own line. `return (x);`.
- `/* */` comments only.
- `snake_case` names. Macros and enum values are `UPPER_CASE`.
- Compare pointers with `NULL` and integers with `0` explicitly.
- No commented-out code and no `#if 0`.
- Code builds with `-Wall -Wextra` and no warnings.

Shell scripts run with the Pi's `/bin/sh`, so they use POSIX shell only.
CI checks them with ShellCheck.

## Comments

Comments describe the code as it is now. History belongs in commit
messages.

- Code comments tell the reader of the codelab what the code does, in
  plain English. In a step file, the numbered comments match the numbers
  in the codelab's pictures.
- In other files, comments explain **why**, not what the next line does.
- Full sentences in plain English. No names or dates in comments.

## Licence headers

Every file starts with an SPDX header:

```c
/*
 * SPDX-FileCopyrightText: 2026 Your Name
 * SPDX-License-Identifier: Apache-2.0
 */
```

The step files carry the licence line only, as the codelab shows them.
Their copyright is recorded in [REUSE.toml](REUSE.toml), and so is that
of files that cannot hold a comment. Check with `reuse lint` before you
push.

## Commits

Commit messages use the `area: summary` form used by FreeBSD, Linux and
Zephyr:

```
check: give the build command in the hint for a missing program

When ./hello was missing, the hint said to build it with make. Codelab 1
builds it with cc, and the reader has no Makefile in their folder.

Give the cc command from the codelab instead.

Tested on Raspberry Pi 4B, SDP 8.0 Quick Start image: removed hello and
ran check-codelab-1.sh; it printed the new hint.

Assisted-by: Claude:claude-opus-5-5
Signed-off-by: Your Name <you@example.com>
```

- **Areas:** `codelab-1` (a codelab's folder; later codelabs add
  `codelab-2` and so on), `steps` (step files), `check` (check scripts), `build`,
  `docs`, `ci`, `tools`.
- **Subject:** imperative mood, 72 characters or fewer, no full stop.
- **Body:** wrapped at 72 columns. It says what was wrong, why this is
  the fix, and how it was tested: on the Pi (board, SDP version), build
  only, or not applicable.
- **One logical change per commit.** Squash `fixup!` and
  work-in-progress commits before opening the pull request.
- **Trailers, in this order:**
  1. `Fixes: <12-char sha> ("subject")` when fixing an earlier commit
  2. `Closes: #n` or `Link: <url>`
  3. `Assisted-by:` when an AI tool helped
  4. `Signed-off-by:`

### Developer Certificate of Origin

Every commit is signed off under the
[Developer Certificate of Origin 1.1](https://developercertificate.org/).
The sign-off states that you have the right to submit the change under
the project's licence. Add it with `git commit -s`, or for a whole
branch:

```sh
git rebase --signoff main
```

The `Signed-off-by:` name and email must match the commit author. CI
rejects commits without it.

### AI assistance

AI coding tools may be used. A commit they helped with carries an
`Assisted-by:` trailer naming the tool and model, in the form
`AGENT:MODEL`, for example `Assisted-by: Claude:claude-opus-5-5`. This
follows the
[Linux kernel](https://docs.kernel.org/next/process/coding-assistants.html)
and [Zephyr](https://docs.zephyrproject.org/latest/contribute/guidelines.html)
conventions. Ordinary tools such as compilers, git and editors are not
listed. `Co-authored-by:` is not used for AI tools.

The person who signs off has reviewed and tested every line and is
responsible for the change, whoever or whatever typed it.

## Branches and pull requests

- `main` always passes CI. It is never force-pushed and its history is
  linear.
- Work on a short-lived topic branch with one topic, such as
  `fix/check-hint` or `part2/first`.
- Every change goes through a pull request, the maintainer's included.
  CI must pass before merging.
- Rebase on `main` to pick up new changes; do not merge `main` into your
  branch.
- Pull requests are merged with "Rebase and merge", so each commit lands
  on `main` as written.
- Fill in the pull request template: what and why, how it was tested,
  and the checklist.
- Changes a reader would notice get an entry under `Unreleased` in
  [CHANGELOG.md](CHANGELOG.md).

## Continuous integration

CI runs on every pull request and every push to `main`:

| Check | What it does |
|---|---|
| format | clang-format 18.1.8 `--dry-run --Werror` on changed C files outside `steps/`, or on all of them when `.clang-format` or the clang-format release changes |
| licence | `reuse lint` |
| commits | subject format, body present, `Signed-off-by:` present, no `fixup!` or `WIP` |
| spelling | `codespell` |
| shell | ShellCheck on the shell scripts |

CI cannot build the code, because the QNX SDP is not available on
public CI runners. The code in each folder is built and run on a
Raspberry Pi before it is merged, and its check script must pass.
