# Photo credits — ICU TaskLog media layer

All images are licensed under the Pexels License (free for commercial use, modification allowed, attribution not required but recorded here). Everything is processed locally with ImageMagick and bundled in `public/photos/`, so the offline nurse flow never depends on a CDN.

No patient identifiers appear in any image: no faces, no wristbands, no patient records. The monitor photo is only used as a 48 px thumbnail, where its digits are not legible.

## Source photographs

Originals are kept in `assets/photos-src/` for regeneration. They are **not** shipped in `public/`, so they are not in the bundle.

| Source | Photographer | License | Shipped as |
|---|---|---|---|
| [Black chairs on a dark hallway](https://www.pexels.com/photo/black-chairs-on-a-dark-hallway-10450996/) | Pexels contributor | Pexels License | `a-banner.jpg` |
| [Close-up of gloved hand writing on clipboard](https://www.pexels.com/photo/close-up-of-gloved-hand-writing-on-clipboard-39901223/) | Pexels contributor | Pexels License | `b-banner.jpg`, `b-thumb.jpg` |
| [Close-up of white sheets on bed](https://www.pexels.com/photo/close-up-of-white-sheets-on-bed-15410912/) | Pexels contributor | Pexels License | `c-banner.jpg` |
| [Hospital monitor displaying heart rate](https://www.pexels.com/photo/hospital-monitor-displaying-heart-rate-6291261/) | Pexels contributor | Pexels License | `d-thumb.jpg` |
| [Bright hospital corridor with windows](https://www.pexels.com/photo/bright-hospital-corridor-with-windows-37036967/) | Pexels contributor | Pexels License | `e-hero-portrait.jpg`, `e-banner.jpg` |
| [Faceless doctor with pills in hands](https://www.pexels.com/photo/faceless-doctor-with-pills-in-hands-4021811/) | Pexels contributor | Pexels License | `f-thumb.jpg` |

## Processing

- Hero portrait 1280×1600, banner 1600×500, thumb 480×480 — each crop matches the box it is rendered in.
- Duotone: grayscale, then a `#08121f` → `#cdeee7` colour lookup table, so the photo sits inside the ink/teal palette instead of fighting it.
- Progressive JPEG, quality 82, metadata stripped. Shipped weight is about 490 KB for all eight files.

Regenerate with:

```bash
convert <src> -gravity center -crop 1600x500+0+0 +repage -colorspace gray \
  \( -size 256x1 gradient:'#08121f-#cdeee7' \) -clut -strip -interlace Plane -quality 82 <out>.jpg
```

## Placement

Only pages that always render for a signed-in user carry a photo. Empty states that the route guard redirects away from (`/tasks`, `/handover`, `/summary` with no shift) intentionally have none.

| Page | File | Why there |
|---|---|---|
| `/login` left hero panel | `e-hero-portrait.jpg` | first impression |
| `/shift-start` banner | `e-banner.jpg` | start of shift |
| `/handover` banner | `b-banner.jpg` | writing the handover |
| `/summary` banner | `c-banner.jpg` | end of shift |
| `/me` profile card | `f-thumb.jpg` | profile header |
| `/privacy` banner | `a-banner.jpg` | static info page |
| `/review-deferred` empty state | `b-thumb.jpg` | routine empty state |
| `/head/units` empty state | `d-thumb.jpg` | routine empty state |

Photos never appear inside dense working lists (`/tasks` rows, `/plan`, `/head/shifts`, `/head/shift`, `/head/export`, `/head/review`) or inside forms.
