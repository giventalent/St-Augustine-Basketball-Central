# St. Augustine Basketball Platform — Option C

This package adds an archive-safe newsletter workflow. Parents see professional basketball game cards (opponent, score, date, and featured photograph) and can open each original four-page edition.

## Included

- `index.html` — public basketball homepage and newsletter archive.
- `publisher.html` — private browser-based publisher and archive editor.
- `data/newsletters.json` — archive manifest. Existing entries are merged, never replaced wholesale.
- `newsletters/2026-11-21-st-gregory-olph/` — the supplied newsletter rebuilt as a permanent four-page edition, with full photographs shown without face-cropping.

## Safe deployment

1. Extract the ZIP.
2. Upload `index.html`, `logo.png`, `data/`, and `newsletters/` to the public GitHub Pages repository, preserving the folder structure.
3. Keep `publisher.html` private (for example, on your laptop or in a private repository). Do not place tokens in the public repository.
4. Enable GitHub Pages from the repository's `main` branch and root folder.

## Publishing a new edition

1. Open `publisher.html` in Edge or Chrome.
2. Choose **Create new** and complete the four-page form.
3. Add a featured photograph and gallery photographs.
4. Confirm photo permissions and review the preview.
5. Enter the public repository owner, repository name, branch, and a fine-grained token limited to that repository's Contents read/write permission.
6. Select **Publish / Update Newsletter**.

The publisher creates `newsletters/<permanent-slug>/index.html`, saves the structured edition in `newsletter.json`, uploads its images, and merges a card into `data/newsletters.json`. It uses one atomic Git commit, so the archive and edition update together.

## Editing an archived edition

1. Connect to GitHub and choose **Load from GitHub**.
2. Select **Edit this edition** on the archive card.
3. Make corrections and preview them.
4. Select **Publish / Update Newsletter**.

The permanent slug is locked after publication. Only that edition and its manifest entry are updated; all other editions remain unchanged.

## Security and student privacy

- The GitHub token stays in page memory and is never written to a file, backup, or browser storage. Close the publisher to clear it.
- Keep `publisher.html`, JSON backups, and tokens private.
- Confirm school approval and photo permissions before every publication.
- Full photographs use `object-fit: contain` so heads and faces are not cropped.
