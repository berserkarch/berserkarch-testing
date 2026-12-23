# berserkarch-testing

New versions of Berserk Arch packages, before they reach the stable repos
(`berserkarch-core`, `-extra` and `-aur`). They can break: use this repo on a
machine or VM you can afford to repair.

It holds only the packages under test, so it's often empty. A package leaves
when it's promoted to a stable repo or dropped.

## Turning it on and off

On Berserk Arch:

```bash
berserk testing enable
sudo pacman -Syu
```

`berserk testing disable` turns it off again. Packages you got from it stay
until the stable repos catch up; `sudo pacman -Syuu` goes back to the stable
versions right away.

## For the maintainer

- Promote by moving the same `.pkg.tar.zst` and `.sig` into the stable repo,
  without rebuilding.
- Run `make -B` in `x86_64/` after removing a package, or the old db stays.
- Publish with a push and `sync-mirror testing`.
