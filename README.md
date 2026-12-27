# nyxus-repo

The package repository that [Nyxus Suxyn](https://github.com/Joeythekidd/Nyxus-Suxyn) gets its own updates from: the desktop,
the apps, the wallpapers and the look. The updates of Arch Linux come from Arch's own servers, not from here.

**You do not need to do anything here.** On Nyxus Suxyn 2.0 this repository is switched on from the start, and
Settings > Updates (or `nyxus-update` in a terminal) uses it. On version 1.0 it has to be switched on once:
[the steps are in UPGRADING.md](https://github.com/Joeythekidd/Nyxus-Suxyn/blob/main/docs/UPGRADING.md).

## What is in it

Packages for `x86_64`, built from the source in the main repository, and the database that `pacman` reads. Nothing here is
source code.

## Every package is signed

`pacman` is set to `SigLevel = Required DatabaseRequired` for this repository: a package or a package list without a valid signature is refused. The key
that signs them has the fingerprint

    7537EEED1D9FCC210A36B3866E39E1D8D3AE8D40

and its public half is in the main repository as
[`packaging/keys/nyxus-signing.asc`](https://github.com/Joeythekidd/Nyxus-Suxyn/blob/main/packaging/keys/nyxus-signing.asc).
An installed Nyxus Suxyn has it already.

## Nothing installs by itself

The desktop looks for updates and tells you. You choose when to install, and a restore point is made first.

## Problems

Report them in the main repository: <https://github.com/Joeythekidd/Nyxus-Suxyn/issues>. How to report a security problem is in
[`SECURITY.md`](https://github.com/Joeythekidd/Nyxus-Suxyn/blob/main/SECURITY.md).

Made by Joseph Anthony, with the help of AI. The packages carry the licences of what is in them; Nyxus Suxyn's own code is
GPL-3.0-or-later.
