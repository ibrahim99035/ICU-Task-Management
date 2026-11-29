# Photo credits — ICU TaskLog media layer

All images are licensed under the Pexels License (free for commercial use, modification allowed, attribution not required but recorded here). Every image was cropped and duotone-processed locally with ImageMagick and is bundled in `public/photos/` — nothing is loaded from a CDN, so the offline nurse flow is unaffected.

No patient identifiers appear in any image: no faces, no wristbands, no patient records, and no readable patient screens. The monitor screen in `d-monitor.jpg` is only used as a 48 px thumbnail, where its digits are not legible.

| Source photo | Photographer | License | Used as |
|---|---|---|---|
| [Black chairs on a dark hallway](https://www.pexels.com/photo/black-chairs-on-a-dark-hallway-10450996/) | Pexels contributor | Pexels License | `a-corridor-night.jpg` (`/head/shift` right column banner) |
| [Close-up of gloved hand writing on clipboard](https://www.pexels.com/photo/close-up-of-gloved-hand-writing-on-clipboard-39901223/) | Pexels contributor | Pexels License | `b-banner.jpg`, `b-thumb.jpg`, `b-hands-writing.jpg` |
| [Close-up of white sheets on bed](https://www.pexels.com/photo/close-up-of-white-sheets-on-bed-15410912/) | Pexels contributor | Pexels License | `c-banner.jpg`, `c-thumb.jpg`, `c-linen.jpg` |
| [Hospital monitor displaying heart rate](https://www.pexels.com/photo/hospital-monitor-displaying-heart-rate-6291261/) | Pexels contributor | Pexels License | `d-thumb.jpg`, `d-monitor.jpg` |
| [Bright hospital corridor with windows](https://www.pexels.com/photo/bright-hospital-corridor-with-windows-37036967/) | Pexels contributor | Pexels License | `e-hero-portrait.jpg`, `e-banner.jpg`, `e-dawn-corridor.jpg` |
| [Faceless doctor with pills in hands](https://www.pexels.com/photo/faceless-doctor-with-pills-in-hands-4021811/) | Pexels contributor | Pexels License | `f-thumb.jpg`, `f-med-tray.jpg` |

## Processing

- Sources downloaded at `w=1600` JPEG, then centre-cropped to hero portrait (1280×1600), banner (1600×500) and thumb (480×480).
- Duotone: grayscale, then a `#08121f` → `#cdeee7` colour lookup table. This keeps the photo inside the ink/teal palette instead of fighting it.
- Output is progressive JPEG at quality 82, metadata stripped. Total shipped image weight is about 440 KB.

## Where each image appears

| Placement | File |
|---|---|
| `/login` left hero panel | `e-hero-portrait.jpg` |
| `/shift-start` top banner | `e-banner.jpg` |
| `/handover` right column banner | `b-banner.jpg` |
| `/summary` banner above the stat cards | `c-banner.jpg` |
| `/me` profile card background | `f-thumb.jpg` |
| `/tasks` empty state | `c-thumb.jpg` |
| `/handover` empty state | `b-thumb.jpg` |
| `/head/units` empty states | `d-thumb.jpg` |
| `/head/shift` left column banner | `c-linen.jpg` |
| `/head/shift` right column banner | `a-corridor-night.jpg` |
| `/review-deferred` empty state | `b-hands-writing.jpg` |
| `/privacy` right column banner | `e-dawn-corridor.jpg` |
| `/summary` empty state icon | `d-monitor.jpg` |
| `/summary` right column banner | `f-med-tray.jpg` |

Photos never appear inside dense working lists (`/tasks` rows, `/plan`, `/head/shifts`, `/head/export`, `/head/review`) or inside forms.
