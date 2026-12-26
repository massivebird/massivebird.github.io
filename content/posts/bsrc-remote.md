+++
title = "Querying remote file systems with bsrc 0.4.x"
date    = 2026-02-27
updated = 2026-12-25

[extra]
repo_view = true
+++

With [bsrc](https://github.com/massivebird/bsrc) 0.4.x, you can now search through archives stored on other computers! So awesome!

For example, I often use my Linux computer to search through the massive game collection stored on my Windows PC:

```sh
# Providing remote credentials and Windows path
$ bsrc --remote bird@192.168.1.130 "pokemon" /H:/game-archive
```

In addition to remote queries, you can now define _presets_ to quickly search your favorite archives, local or remote.

```toml
# $HOME/.config/bsrc/presets.toml
[presets.remote_games]
host = "192.168.1.130"
user = "bird"
path = "/H:/game-archive/"
```

```sh
# Equivalent to the previous command, and way faster!
$ bsrc --preset remote_games "pokemon"
$ bsrc -p remote_games "pokemon"
```

I love these two features, and I learned a lot developing them. Here's a little backstory if you're interested!

## Motivation

The remote query feature was inspired by Windows being shitty. I couldn't figure out how to resize my PC's Ubuntu WSL partition (it was like 30 GB, mostly unused), so I had to uninstall it to free up storage. I lost access to `bsrc` in the process. I wondered: could I somehow search my game collection from another computer?

I wanted to avoid the hassle of encrypting/storing passwords. I knew that programs like `sftp` are built on top of the SSH protocol, so I looked into leveraging SSH public-key authentication mechanisms to establish a remote connection, and while deferring the password security to another program!

The problem was that, of course, I had no idea how to do that.

> Even if SSH protects passwords in transit, I'm still concerned about:
> 1. Passwords being stored in memory, possibly remedied by crates like [`secrecy`](https://crates.io/crates/secrecy).
> 2. Passwords typed as plaintext command arguments, visible in the user's command line history.
>
> I _could_ read an encrypted password from a file, but I'd rather not ask the user to do all that.
> Too much overhead, and atrocious marketing.

## Development

I first tried the [`remotefs-ssh`](https://crates.io/crates/remotefs-ssh) Rust crate. I managed to make fully functional remote queries, but only with plaintext password authentication; I couldn't find support for public keys.

I could have tried a different protocol or high level crate, but for some reason, I was determined to keep trying SSH. So I turned to the lower-level [`ssh2`](https://crates.io/crates/ssh2) crate, which `remotefs-ssh` is based on. The networking lingo was intimidating, but `ssh2` has great docs with code examples that carried me through it.

With `ssh2`, I finally achieved public key auth, and I didn't even lose much abstraction after switching dependencies. I'm glad I survived the scary, low-level mechanisms and learned some cool networking tech.
