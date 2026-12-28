# claude-desktop

Repackages Anthropic's official Linux `.deb` (beta, Debian/Ubuntu only) for Void.
Local package on the `claude-desktop` branch; not submitted upstream.
The app doesn't update itself on Linux, so new versions come from bumping this template.

## Bumping the version

1. Get the newest version and both checksums. The signature must verify; if it
   doesn't, stop and find out why. Run from any directory:

   ```sh
   (
   set -e
   d=$(mktemp -d); trap 'rm -rf "$d"' EXIT; cd "$d"
   export GNUPGHOME="$d/gnupg"; mkdir -m700 gnupg
   b=https://downloads.claude.ai/claude-desktop
   r=$b/apt/stable/dists/stable
   curl -fsS -O "$b/key.asc" -O "$r/Release" -O "$r/Release.gpg"
   gpg -q --import key.asc
   gpg --status-fd 1 --verify Release.gpg Release 2>/dev/null |
     grep -q 'VALIDSIG 31DDDE24DDFAB679F42D7BD2BAA929FF1A7ECACE' ||
     { echo "BAD SIGNATURE"; exit 1; }
   for a in amd64 arm64; do
     curl -fsS -o "$a" "$r/main/binary-$a/Packages"
     s=$(sha256sum "$a" | cut -d' ' -f1)
     grep -q "^ $s .*main/binary-$a/Packages\$" Release ||
       { echo "BAD CHECKSUM: $a index"; exit 1; }
     v=$(sed -n 's/^Version: \([0-9.]*\)$/\1/p' "$a" | sort -V | tail -n1)
     echo "$a $v $(awk -v RS= -v f="_${v}_$a.deb" 'index($0, f)' "$a" |
       sed -n 's/^SHA256: //p')"
   done
   )
   ```

2. In `template`, set `version`, `revision=1` and both checksums
   (amd64 is `x86_64`, arm64 is `aarch64`). Both must be the same version.
3. Build and lint:

   ```sh
   ./xbps-src -I pkg claude-desktop   # add -f to rebuild the same version
   xlint srcpkgs/claude-desktop/template
   ```

   `-I` skips the dependency step. Without it, xbps-src compiles qemu from source
   whenever Void's repo has a newer qemu than this branch's template. Packages
   land in `hostdir/binpkgs/<branch>/nonfree`.

4. Check what upstream changed (next section).
5. Commit as `claude-desktop: update to <version>.`
6. Installing needs the user's sudo password, so give them the command:

   ```sh
   sudo xbps-install -u --repository=/mnt/ssd/void-packages/hostdir/binpkgs/claude-desktop/nonfree claude-desktop
   ```

   They then have to quit and reopen the app.

## What to check after a bump

Unpack the `.deb` that xbps-src already downloaded, from the repo root, into an
empty scratch directory (`$x`). Don't run anything from it.

```sh
deb=$(ls hostdir/sources/claude-desktop-*/*_amd64.deb | sort -V | tail -n1)
ar p "$deb" control.tar.xz | tar -xJ -C "$x"
ar p "$deb" data.tar.xz | tar -xJ -C "$x"
grep -E '^(Depends|Recommends)' "$x/control"
grep -aoE '/usr/(share/(OVMF|AAVMF)|libexec|bin)/(OVMF|AAVMF|virtiofsd|qemu-system)[A-Za-z0-9_.-]*' \
  "$x/usr/lib/claude-desktop/resources/app.asar" | sort -u
ls "$x/usr/lib/claude-desktop/resources/bin/ccd"
```

- **Depends:** compare with `depends` in the template. Linked libraries are
  picked up automatically; only add ones that are loaded at runtime.
- **postinst:** we don't run it. `do_install` copies the parts that matter (MIME
  types, GNOME search provider). The rest is apt and AppArmor setup. Look for
  new steps.
- **Paths:** they should still be the ones listed under Cowork.
- **ccd:** as of 20.3155.1 this file doesn't exist. If it appears, the postinst
  links it as `/usr/bin/ccd`, so the template should too.

## Things we learned

- **`InRelease` fails to verify** (seen with 20.3155.1), while `Release` +
  `Release.gpg` is good and has the same text. Use the detached signature.
- **`create_wrksrc=yes` is required.** The `.deb` has a single top-level `usr/`,
  which xbps-src would otherwise use as the source root, breaking `vcopy usr /`.
- **Keep everything in `/usr/lib/claude-desktop`.** The app and its desktop files
  expect that path.
- **Cowork** runs tasks in a QEMU/KVM VM and only looks in fixed places:
  - `/usr/bin/qemu-system-x86_64`
  - `/usr/libexec/virtiofsd` or `/usr/bin/virtiofsd`. The bundled copy is only
    used on Ubuntu 22.
  - `/usr/share/OVMF/OVMF_CODE_4M.fd`, plus `OVMF_VARS_4M.fd` next to it (it
    swaps `CODE` for `VARS` in the name).
- **Void names that firmware differently** (`x64/OVMF_CODE.4m.fd`), and
  `edk2-ovmf` makes `/usr/share/OVMF` a link to `/usr/share/edk2`. So the template
  puts its links in `/usr/share/edk2`. Never create `/usr/share/OVMF` as a
  directory. aarch64 needs no links.
- **Host tools:** this machine has no `bsdtar` or `zstd`, so `.xbps` files can't be
  unpacked directly. List them with
  `xbps-query -i --repository=hostdir/binpkgs/claude-desktop/nonfree -Rf claude-desktop`.

## Runtime setup (not part of the package)

- **Window managers such as dwm:** Electron doesn't recognise the desktop, so the
  app can't store some secrets safely. Start it with
  `--password-store=gnome-libsecret`; here a wrapper in
  `~/.local/bin/claude-desktop` does that.
- **Open file limit:** `virtiofsd` can only raise its limit to the hard limit,
  4096 by default. Raise it in `/etc/security/limits.d/`, then log in again.
- **Missing from dmenu:** `rm ~/.cache/dmenu_run`. The cache goes stale if the
  clock was ahead when it was written.
