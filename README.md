# avatars

Droid avatars, hosted so tools (Slack bots, docs, slides) can reference them by URL.

## Layout

One folder per droid: `r2d2`, `bb8`, `c1-10p`, `b2emo`. Each holds four variants:

| File | What | Size |
|---|---|---|
| `portrait.png` | Character portrait in a scene | 1024×1024 |
| `avatar.png` | Droid on a plain dark background | 1024×1024 |
| `avatar-512.png` | Resized from `avatar.png` (Slack profile photo size) | 512×512 |
| `avatar-60.png` | Small icon, resized from `avatar.png` (Slack message icon size) | 60×60 |

Group pictures live in `team/`:

| File | What | Size |
|---|---|---|
| `droids-team.png` | R2-D2, BB-8 and C1-10P in a hangar with an X-wing | 1280×720 |

## Referencing an image

```
https://raw.githubusercontent.com/jed-smallwood/avatars/main/<droid>/<file>
```

Example: `https://raw.githubusercontent.com/jed-smallwood/avatars/main/r2d2/avatar-60.png`

The repo must be public for Slack and other services to fetch these URLs.
