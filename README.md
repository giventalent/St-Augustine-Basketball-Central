# St. Augustine Basketball Option C — Hybrid Digital + Print

This package implements the approved Option C design: an ESPN-style scrolling digital newsletter is the primary parent experience, with an optional four-page printable edition generated from the same content.

## Included

- `index.html` — public digital-first Game Center and latest scrolling newsletter.
- `newsletters/2026-11-22/index.html` — archived scrolling digital edition.
- `newsletters/2026-11-22/print.html` — optional four-page printable edition.
- `data/archive.json` — version 2 archive manifest with both digital and print links.
- `publisher.html` — private browser publisher that creates both formats from one set of fields.
- `assets/` — the original 12 supplied images, unchanged.
- `source-backup.html` — the supplied original file, preserved as a backup.

## Parent experience

1. Parents land on the mobile-friendly scrolling newsletter.
2. The score strip and team dashboard show both covered games and the next game.
3. Recaps, compact no-crop galleries, announcements, and the archive are on one continuous page.
4. Photos open in a full-screen viewer.
5. **Print 4-Page Edition** opens the keepsake layout, which can be printed or saved as PDF.
6. The “Let’s G🏀 Eagles!” footer remains on digital and print editions.

## Use the private publisher

1. Open `publisher.html` locally in current Microsoft Edge or Chrome.
2. Enter edition details, game scores, recaps, highlights, announcements, and the next game.
3. Upload only approved JPG, PNG, or WebP photos. Each photo is resized to 1600 pixels, re-encoded, and can be assigned to Game 1 or Game 2.
4. Edit each photo caption and accessible description directly in the publisher.
5. Check the **Digital** and **Print outline** previews.
6. Select **Save Draft** and export a JSON backup.
7. Select **Download Digital Edition** to create `index.html`.
8. Select **Download 4-Page Edition** to create `print.html`.
9. Put both files in the same dated archive folder, for example `newsletters/2026-12-06/`.
10. Update `data/archive.json` and the public homepage archive card when adding a new edition.

Keep `publisher.html` and JSON backups in a private repository or on your computer. Do not upload them to the public website.

## Publish the included website

1. Back up the current GitHub repository.
2. Upload `index.html`, `assets/`, `data/`, and `newsletters/`, preserving the folder structure.
3. Do not upload `publisher.html` to the public repository.
4. Commit the changes and wait for GitHub Pages to refresh.
5. Test the homepage and both archived links on a phone and desktop.
6. Open `print.html`, select **Print / Save PDF**, and confirm exactly four letter-size pages in print preview.

No GitHub credentials are included, and the package makes no unattended repository changes.
