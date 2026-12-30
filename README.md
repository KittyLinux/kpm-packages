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
recipe and opens it here. Or with kpm:

```
kpm dev setup
kpm dev login
kpm dev make
```

`kpm dev make` asks about your app, writes the recipe, builds it on your computer so you can try it, and opens the pull
request. [The manual](https://kittylinux.github.io/kittylinux/docs-kpm.html#publish-your-own-app)

GitHub checks and builds it in a clean system. A maintainer reads it, and then everyone can install it.

## Your app belongs to you

The line `# GitHub: your-name` at the top of a `PKGBUILD` names its owner. A check refuses changes from anyone else, except
the KittyLinux team. The other lines there make the store page:

```
# Maintainer: Your name
# GitHub: your-name
# App: My App
# Category: Games
# Icon: https://example.org/icon.png
# Screenshot: https://example.org/one.png
```

## Rules

- The app must be legal to download and share. No cracks, no cheats, no malware.
- Downloads come from the app's own website or repository, over `https`, with a real checksum. No `SKIP`
  except for git sources, and those need a fixed `#tag=` or `#commit=`.
- No `sudo`, no `pacman`, and nothing that writes outside `$srcdir` and `$pkgdir`.
- One folder per package, named after it, with an up-to-date `.SRCINFO`.
- Not already in the Arch or KittyLinux repositories.
- You are the maintainer: update it when the app updates. Recipes that stay broken are removed.

To bring a new version: `kpm dev update`.

## A bad recipe?

Something dangerous: [report it privately](https://github.com/KittyLinux/kpm-packages/security/advisories/new).
Something broken: [open an issue](https://github.com/KittyLinux/kpm-packages/issues).

The recipes are [0BSD](LICENSE): do what you like with them. The apps have their own licences.
