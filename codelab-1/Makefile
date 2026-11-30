# SPDX-FileCopyrightText: 2026 Rahul Jeyaraj
# SPDX-License-Identifier: Apache-2.0
#
# Builds hello from steps/hello-c1-17.c, the code that Codelab 1 ends with.
#
# On the Pi (the Quick Start image has cc):           make
# On a computer with QNX SDP 8.0 (after qnxsdp-env):  make CC="qcc -Vgcc_ntoaarch64le"

CFLAGS ?= -Wall -Wextra -O2

hello: steps/hello-c1-17.c
	$(CC) $(CFLAGS) -o $@ steps/hello-c1-17.c

clean:
	rm -f hello

.PHONY: clean
