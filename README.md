# pacmatic2

A small `pacman` wrapper that does the two things the old pacmatic was good at:

1. Prints Arch news you have not read yet, and waits, before a full upgrade.
2. Lists `.pacnew`, `.pacsave` and `.pacorig` files afterwards and offers to
   merge them with `pacdiff`.

The 2015 upstream is unmaintained, its download host is gone, and the AUR
package was deleted. This is a new script, not a continuation of that source.
It does not summarize the arch-general mailing list. The installed command is
still `pacmatic`, and the package conflicts with the old `pacmatic` package.

## Install

```sh
makepkg -si
```

Or, without packaging:

```sh
install -Dm0755 pacmatic ~/.local/bin/pacmatic
install -Dm0644 _pacmatic ~/.local/share/zsh/site-functions/_pacmatic
```

Dependencies: `pacman`, `bash`, `curl`, `python`, `pacman-contrib` (for
`pacdiff`). `python-html2text` is optional and only changes how news is
rendered.

Then upgrade with `pacmatic -Syu` instead of `pacman -Syu`. If every post in
the feed was already shown, it says so and continues without asking. Declining
the prompt does not mark the posts as read.

## State

The newest news guid you have been shown is stored in
`${XDG_STATE_HOME:-~/.local/state}/pacmatic/seen`. Delete that file to see the
current feed again. `PACMATIC_ASSUME_YES=1` continues an upgrade when the
news feed cannot be fetched, which is the non-interactive case; otherwise a
terminal is required for that prompt. `PACMATIC_NO_PACDIFF=1` prints the
pacnew list without running `pacdiff`.

## Notes

News is fetched only for an upgrade (`-Syu`, `-Suy`, `-Su`, `-Syyu`, `-Syuy`,
`-Suyy`). Other pacman operations are passed straight through, and pacnews are
still reported afterwards. If the news feed cannot be fetched, the upgrade
asks before continuing instead of failing open. The feed is always taken over
HTTPS from `https://archlinux.org/feeds/news/` unless `PACMATIC_FEED` says
otherwise.

## License

GPL-2.0-or-later. The original pacmatic was marked `GPL` with no version and
shipped no license text; this rewrite is licensed separately.
