<!--
SPDX-FileCopyrightText: 2026 Rahul Jeyaraj
SPDX-License-Identifier: Apache-2.0
-->

# Codelab 1, Write a QNX Resource Manager That Handles Read and Write

In Codelab 1 you write `hello`, a resource manager that registers the
pathname `/dev/hello`. `cat /dev/hello` reads a greeting from it, and
`echo` writes a new text that the next `cat` prints.

| File | What it is |
|---|---|
| `steps/hello-c1-5.c` to `steps/hello-c1-17.c` | `hello.c` as it is at the end of each step that changes it. The number is the step's number in the codelab. |
| `check-codelab-1.sh` | A script that checks six things your resource manager should do, and prints PASS or FAIL for each |
| `Makefile` | Builds `hello` from `steps/hello-c1-17.c`, the code the codelab ends with |

## Starting here?

If you want the finished resource manager without doing the codelab,
copy this folder to the Pi and build it there. The QNX 8.0 Quick Start
image has `cc` and `make`.

```sh
make
sh check-codelab-1.sh
```

The script starts and stops `hello` itself, with `sudo`. It stops at
once if something has already registered `/dev/hello`, so stop any
other `hello` first. It ends with:

```console
6 passed, 0 failed
```

If a line says FAIL, the line under it gives a hint about where to look.
