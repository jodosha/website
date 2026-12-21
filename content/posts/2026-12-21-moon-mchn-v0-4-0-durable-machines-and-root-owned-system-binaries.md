---
title: "Moon MCHN v0.4.0: durable machines and root-owned system binaries"
date: 2026-12-21
description: |
  Moon MCHN deleted a machine's disk at every stop, and its default image let the session user replace the programs a root process would run.
  v0.4.0 keeps the disk until you delete the machine, and gives root its own system files, outside the Nix store.
tags:
  - moonmchn
  - microvm
  - security
  - ai
  - rust
  - nix
  - open source
keywords:
  - "Moon MCHN"
  - "MicroVM"
  - "Virtual Machine"
  - "AI Agents"
  - "Sandbox"
  - "Durable Machines"
  - "Ephemeral Machines"
  - "Privilege Escalation"
  - "PATH Hijacking"
  - "Static PIE"
  - "Nix"
  - "Zero Trust"
  - "Developer Security"
  - "Rust"
  - "Open Source"
---
Moon MCHN v0.4.0 makes machines (VMs) durable: `mchn stop` keeps a machine's disk, and only `mchn delete` removes it. It also hardens the default image: the system programs now belong to the administrator (root), where before they belonged to the user your code runs as.

Both are breaking changes. The upgrade steps are at the end of this post.

## Durable Machines

When I released [v0.1.0](/2026/11/09/moon-mchn-v0.1.0-native-microvms-for-ai-development/), this was the first limitation on my list: "The machines are ephemeral. `mchn stop` would delete the disk."

Let's say you start a machine named `dev`, clone a project and install a few packages. Up to v0.3.1, `mchn stop dev` deleted all of it.

With v0.4.0, **a machine keeps its disk until you delete it**:

```sh
mchn start dev                  # creates dev, or boots it again with its disk
mchn stop dev                   # powers it off; its disk stays
mchn delete dev                 # deletes it and its disk; --force while it runs
mchn start scratch --ephemeral  # a one-off machine; its stop deletes it
```

`--ephemeral` gives you the old behavior for one machine, like a browser's incognito window.

A durable machine keeps the disk (home directory and installed packages) and the image (even when its tag moves). Its settings follow `config.toml` at each start. `/tmp` doesn't survive a `mchn stop`.

## How File Ownership Protects Root

The second change is in the default image, the one that `mchn start dev` boots. It is about who owns the files in a machine.

A machine from the default image has two users. `root` is the administrator: it can read and change every file. `moonmchn` is the session user: `mchn shell` and `mchn exec` run as this user, and so does the agent you start there. **A session never runs as root**, and `moonmchn` has no password and no `sudo`.

File ownership keeps the two apart. A program such as `sh` or `chmod` is a file on the disk. The owner of a file can rewrite it, and the owner of a directory can replace the files in it.

A process that runs as root (init, the machine's first process) doesn't check who wrote the program it starts. **So whoever owns those files decides what root does.**

## Root's Files Belonged to the Session User

The default image ships Nix, so the session user can install packages without root:

```sh
nix profile add nixpkgs#ripgrep
```

For that to work, the session user owns `/nix/store`, the directory where Nix keeps every package. That's how a single-user Nix install works.

Here's the weakness: every program on the image's system path was a link into that store, `sh` included. `/bin/sh` pointed into `/nix/store`, and the store belonged to the session user.

Most programs are incomplete on disk: when they start, a loader adds shared libraries from other files, such as the C library. Every one of those files needs the same protection. For `sh`, they were in the store too.

So the session user could replace:

- `sh`, the shell that runs scripts, and the C library that `sh` loads.
- `env`, the program that `#!/usr/bin/env` scripts start with.
- `nix.conf`, which says where Nix downloads packages from, and which key must sign them.
- The CA (certificate authority) bundle, the list of authorities that HTTPS connections trust.

A root process that later ran or read one of them would get the session user's version.

`PATH` had a similar weakness. When a process runs `chmod`, the system looks for a file with that name in each directory of `PATH`, in order. It runs the first one it finds. This is the `PATH` that the image gave to every process, root's included:

```sh
PATH=/home/moonmchn/.nix-profile/bin:/bin
```

The first directory is in the session user's home. Let's say a rogue agent writes a file named `chmod` there. A root process that runs `chmod` would find that file first, **and run it as root**.

Nothing in Moon MCHN runs as root in a machine today, except for the init process.

## Moving Root's Files Out of the Nix Store

The default image now **fixes these security problems**, and gives root a system of its own:

1. **Root's files left the store.** `/bin` holds GNU coreutils and bash, which is also `sh`. `/etc` holds root's own copies of `nix.conf` and the CA bundle. None of them is a link into `/nix/store`, so the session user can't replace them.
2. **Each program is statically linked.** GNU coreutils and bash each carry all their code in one file: no loader, no library and no store path.
3. **Each program loads at a different address.** Static linking has a side effect: a plain static program sits at the same memory address in every process. Whoever exploits a memory bug in it already knows where its code is. So root's executables are built as static PIE (position-independent executable): the kernel loads them at a different address in each process.

The last change is in the shell. To move the cursor and recall history, a shell reads a description of your terminal from a file. By default, it also looks in places the user controls: `TERMINFO`, `TERMINFO_DIRS` and `~/.terminfo`.

In the default image, a root shell ignores those three places. It reads only `/usr/share/terminfo`, root's copy of ten common terminals. The session user keeps the three places, to add terminals of its own. This is a defense against [CVE-2023-29491](https://www.cve.org/CVERecord?id=CVE-2023-29491).

## Upgrade

Stop everything before you install, because v0.4.0 doesn't read the records of machines that an earlier version started:

1. Stop the daemon and every machine with the version you have now: `mchn daemon stop --force`. That version deletes each machine's disk as it stops it.
2. Install v0.4.0: `cargo install moonmchn-cli --locked`.
3. In `~/.config/moonmchn/config.toml`, delete each `[[mounts]]` entry whose `source` is a URL, such as `s3://bucket/prefix`.
4. Start the daemon: `mchn daemon start`.

Every machine you start after the upgrade is new, so it boots the new default image.

The default image no longer ships BusyBox: install the commands a machine needs with Nix, such as `nix profile add nixpkgs#gnugrep`.

The [CHANGELOG](https://github.com/galaxyloop-labs/moonmchn/blob/c3c4ade9b608689541cddbc05db0c60e4037e217/CHANGELOG.md) has the full list of changes.

## Zero Trust

**Moon MCHN treats every action from within a machine as if it came from malicious code.**

That code runs as the session user. In the default image, the session user owned the files that root would run, and its directory came first in root's `PATH`. A root process would have trusted the session user without knowing it.

When a root process runs in a machine, **every file it runs must belong to root**, and **root's directory must come first in its `PATH`**.

If you find any security problem, please report it privately, as [SECURITY.md](https://github.com/galaxyloop-labs/moonmchn/blob/main/docs/SECURITY.md) explains.
