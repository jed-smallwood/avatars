# avatars

Droid avatars (and Jed), hosted so tools (Slack bots, docs, slides) can reference them by URL.

## Layout

One folder per droid: `r2d2`, `bb8`, `c1-10p`, `b2emo`, `k-2s0`, `c-3p0`. Each holds four variants:

| File | What | Size |
|---|---|---|
| `portrait.png` | Character portrait in a scene | 1024×1024 |
| `avatar.png` | Droid on a plain dark background | 1024×1024 |
| `avatar-512.png` | Resized from `avatar.png` (Slack profile photo size) | 512×512 |
| `avatar-60.png` | Small icon, resized from `avatar.png` (Slack message icon size) | 60×60 |

`k-2s0/portrait.png` and `c-3p0/portrait.png` are full-body portraits at 832×1248 (source size).

`jed/` holds a face-only caricature, so it has no `portrait.png`. The other three files are the same sizes as above.

Wide background scenes live in `background/`:

| File | What | Size |
|---|---|---|
| `droids-team.png` | R2-D2, BB-8 and C1-10P in a hangar with an X-wing | 1280×720 |
| `k-2s0_jedha.png` | K-2SO in the streets of Jedha | 1280×720 |
| `b2emo_ferrix.png` | B2EMO in the streets of Ferrix | 1280×720 |

## Referencing an image

```
https://raw.githubusercontent.com/jed-smallwood/avatars/main/<droid>/<file>
```

Example: `https://raw.githubusercontent.com/jed-smallwood/avatars/main/r2d2/avatar-60.png`

The repo must be public for Slack and other services to fetch these URLs.
