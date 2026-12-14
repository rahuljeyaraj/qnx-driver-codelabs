<!--
SPDX-FileCopyrightText: 2026 Rahul Jeyaraj
SPDX-License-Identifier: Apache-2.0
-->

# qnx-driver-codelabs

The code for a series of beginner codelabs on QNX 8.0. Each codelab
teaches one thing about **resource managers**, the processes in user
space that do the job a device driver does on Linux. The reader builds
and runs everything on a Raspberry Pi.

The codelabs are for QNX's
[codelabs repository](https://github.com/qnx/codelabs). Codelab 1 is
offered there in [pull request 133](https://github.com/qnx/codelabs/pull/133),
with its text and the files it links to. This repository holds copies
of those files.

## Folders

Each codelab has its own folder. For each step that changes the code,
`steps/` holds the whole file as it is at the end of that step, so a
reader can compare their own file with it.

| Folder | Codelab | What it holds |
|---|---|---|
| [codelab-1/](codelab-1/) | Codelab 1, Write a QNX Resource Manager That Handles Read and Write | The resource manager `hello`, which registers `/dev/hello`, the step files, a check script and a Makefile |

## Links

Codelab 1 links to the files in QNX's repository, not to the copies
here. Those links work once the pull request is merged. Until then, use
the files in `codelab-1/`, which are the same. A change to a file here
must also be made in QNX's repository. A later codelab adds its own
folder.

## How the code was tested

CI checks the licences, the spelling, the commit messages and the shell
scripts. It can't build the code, because the QNX Software Development
Platform (SDP) isn't available on CI runners. The code in each folder
was built and run on a Raspberry Pi 4 Model B with the QNX SDP 8.0
Quick Start Target Image, and the folder's check script passed.

## Licence

Apache License 2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE). Every
file states its copyright and licence in SPDX form or in
[REUSE.toml](REUSE.toml), checked with [REUSE](https://reuse.software/).

The code is written from scratch for the codelabs. It contains no QNX
SDP files and no code from QNX's samples. It only includes QNX headers.

## AI assistance

The code and the text were written with help from an AI assistant,
Claude. The author reviewed and tested every line on the Pi. Commits
that had AI help carry an `Assisted-by:` trailer, as described in
[CONTRIBUTING.md](CONTRIBUTING.md).

## Contributing

Bug reports, questions and fixes are welcome. Read
[CONTRIBUTING.md](CONTRIBUTING.md) first. Report security problems
privately as described in [SECURITY.md](SECURITY.md). Everyone taking
part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
