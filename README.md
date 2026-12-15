# Noir Curtains

An animated desktop wallpaper for Windows: flowing black curtains with white edges
cover the right side of the screen. Click the hanging pull-cord and they glide open
to reveal the picture behind, and click it again to close them.

## Use it

1. Install [Lively Wallpaper](https://github.com/rocksdanister/lively) (free, Microsoft Store).
2. Download this repo.
3. In Lively, click **+**, choose **Browse** and pick `index.html`.
4. In Lively **Settings → Wallpaper**, turn on mouse input so the pull-cord can be clicked.

## Use your own picture

Replace `wallpaper.jpg` with any image. To move or resize the curtains, change the
settings at the top of the script in `index.html`:

| Setting | What it does |
|---|---|
| `AREA_LEFT` / `AREA_RIGHT` | Where the curtains start and end (fractions of the screen width) |
| `FOLDS` | Number of folds in each drape |
| `OPEN_TOP_W` / `OPEN_BOT_W` | How wide each drape is when open, at the top and at the bottom |
| `SWAG_LOOPS` | Number of draped loops across the top |

The curtains remember whether they were open or closed.

## Files

- `index.html`: the whole wallpaper (HTML canvas, no libraries)
- `wallpaper.jpg`: the picture behind the curtains
