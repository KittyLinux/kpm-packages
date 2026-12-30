# Community recipes for kpm

Recipes for apps that aren't in the KittyLinux or Arch repositories. **kpm**, the Kitty Package Manager,
builds them on your computer:

```
kpm search kitty
kpm install kitty-usb
```

Or ready-built, with plain pacman, after `kpm source add`:

```
sudo pacman -Syu kpm/kitty-usb
```

It works like the [AUR](https://aur.archlinux.org), with one difference: every recipe here is **read by a
person and built by a robot before it's added**. That catches a lot, but not everything. kpm shows you each
recipe before it runs, so have a look.

## Share a recipe

**The easy way:** fill in the form at [Publish your app](https://kittylinux.github.io/kittylinux/publish.html). It writes the
recipe and opens it here. Or by hand:

1. Install `base-devel` and `pacman-contrib`, then make a recipe:

   ```
   kpm new my-app
   cd my-app
   ```

2. Fill in the `PKGBUILD` ([how to](https://wiki.archlinux.org/title/PKGBUILD)), then:

   ```
   updpkgsums
   makepkg --printsrcinfo > .SRCINFO
   kpm check .
   makepkg -si
   ```

3. Fork this repository, put your folder in `packages/`, and open a pull request.

GitHub checks and builds it in a clean system. A maintainer reads it, and then everyone can install it.

## Rules

- The app must be legal to download and share. No cracks, no cheats, no malware.
- Downloads come from the app's own website or repository, over `https`, with a real checksum. No `SKIP`
  except for git sources, and those need a fixed `#tag=` or `#commit=`.
- No `sudo`, no `pacman`, and nothing that writes outside `$srcdir` and `$pkgdir`.
- One folder per package, named after it, with an up-to-date `.SRCINFO`.
- Not already in the Arch or KittyLinux repositories.
- You are the maintainer: update it when the app updates. Recipes that stay broken are removed.

To update a recipe, change `pkgver`, set `pkgrel=1`, run `updpkgsums` and
`makepkg --printsrcinfo > .SRCINFO`, and open a pull request.

## A bad recipe?

Something dangerous: [report it privately](https://github.com/KittyLinux/kpm-packages/security/advisories/new).
Something broken: [open an issue](https://github.com/KittyLinux/kpm-packages/issues).

The recipes are [0BSD](LICENSE): do what you like with them. The apps have their own licences.
