<p align="center">
  <a href="https://github.com/norepfy/pi-buff"><img src="assets/pi-footer.svg" width="96" height="96" alt="pi-footer"></a>
</p>

<h1 align="center">pi-footer</h1>

<p align="center">
  <a href="README.zh.md">简体中文</a> · <a href="https://github.com/norepfy/pi-buff">pi-buff</a>
</p>

Keep the active model visible in Pi's interactive footer—single line with usage stats when wide, automatically wrapping without dropping fields when narrow.

## Install

```sh
pi install --local npm:pi-buff-footer
```

Or from Git: `pi install --local git:github.com/norepfy/pi-footer`. Use one source (`pibuff` uses Git); before switching, remove the old source in its original scope first.

Restart Pi or run `/reload`; the footer activates automatically. Resize the terminal to see the layout adapt.

- **User-wide install:** omit `--local`.
- **Uninstall:** run `pi remove --local npm:pi-buff-footer` (or `pi remove --local git:github.com/norepfy/pi-footer` for Git) with the same scope.
- **Local development:** install a trusted checkout with `pi install --local /absolute/path/to/pi-footer` and keep that directory in place.
