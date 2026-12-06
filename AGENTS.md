# Made99: agent notes

Static archive of the 1999 Made site on bunny.net (details: [README.md](README.md)). Its framed
portal (`site/site.html`, OS-style window frames, `?os=` and `?device=` overrides) follows the
pattern of [Bomb98](../Bomb98) (`site/index.htm`): reuse it, do not redesign.

- Before modernising an old site, find what modern browsers dropped:
  `git grep -il "window.open\|<applet\|document.layers\|#include"`.
- `.shtml` pages must be previewed as HTML: use `npx http-server site`, not
  `python3 -m http.server` (it offers `.shtml` as a download and has no Range support).
