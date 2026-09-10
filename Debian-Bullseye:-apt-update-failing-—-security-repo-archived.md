## TL;DR

Debian has archived the `bullseye-security` repository. On all containers running Infinite OS `<=0.3.2` with Debian 11 (Bullseye), `apt update / apt upgrade` now fail because the InRelease file for the security suite is expired. The fix is to point APT at [archive.debian.org](http://archive.debian.org/) and drop the security suite from `sources.list`.

Affected: all Infinite OS versions `<= 0.3.2.`

## Symptoms

```bash
Reading package lists... Done
E: Release file for http://security.debian.org/debian-security/dists/bullseye-security/InRelease
is expired (invalid since 2d 18h 15min 24s). Updates for this repository will not be applied.
```

`apt update` may partially succeed (main + bullseye-updates), but anything depending on a full refresh — including update/upgrade flow — crashes.

## Cause

Bullseye moved to LTS/archive handling: Debian stopped publishing to [security.debian.org/debian-security](http://security.debian.org/debian-security) `bullseye-security` and the last InRelease file passed its validity window. APT treats an expired release file as untrusted and refuses to use that repository.

## Fix

Run inside the container:

```bash
sed -i.bkp 's|http://deb.debian.org/debian|http://archive.debian.org/debian|; /security\.debian\.org/d' /etc/apt/sources.list
```

This does two things:

1. Rewrites [deb.debian.org](http://deb.debian.org/) → [archive.debian.org](http://archive.debian.org/) (the archived Bullseye mirror).
2. Deletes any [security.debian.org](http://security.debian.org/) lines (the archived suite no longer serves valid metadata).

Then verify:

```bash
apt update
```

Expected result: repositories resolve against [archive.debian.org](http://archive.debian.org/), no `E: Release file` ... is expired error, ending with All packages are up to date. (or the normal upgrade prompt).

## Notes / caveats

- [archive.debian.org](http://archive.debian.org/) repositories carry no Valid-Until expiry, so this won't recur — but it also means no further security updates for Bullseye through this repo. The real long-term fix is migrating containers to Infinite OS to version `>=0.3.3`.
- Packages pinned to suites that no longer exist (e.g. anything installed from `bullseye-security`) keep their current versions; that's expected.
- If a container still fails after the sed, check for extra source files on `/etc/apt/sources.list.d/` and remove/comment matching entries.
