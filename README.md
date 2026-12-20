# Photo Date Fixer — مصلّح تواريخ الصور

A single-page, offline tool that restores the real dates of photos that got stamped with the wrong date (e.g. the day they were transferred to a new phone).

It matches each wrong-dated photo against a backup (TeraBox, old phone, WhatsApp/Messenger folders…) **by how it looks** (perceptual hashing, so resized or recompressed copies still match), takes the original date from the backup copy, and writes it into a fixed copy of the photo as EXIF `DateTimeOriginal`.

## How the real date is found (in order)
1. EXIF date inside the backup copy
2. Date/time in the file name — `IMG-20230512-WA0003`, `Screenshot_20220830-101112`, `20240110_083333`, `FB_IMG_1612345678901` (epoch ms)…
3. The original on-phone date from a `terabox-dates*.txt` file placed in a backup folder (lines of `name|size|unix-seconds`, exported from TeraBox's file list — downloads lose the original modified time)
4. The backup file's modified time (marked "review")

When several backup copies match, the earliest reliable date wins. Weak matches are flagged for review with side-by-side thumbnails.

## Videos
Videos (MOV/MP4) are matched by a frame and their length. For TikTok videos with no copy in the backup, the date comes from the TikTok video id stored in the file (the id encodes when the video was posted). Dates are written into the video's `mvhd/tkhd/mdhd` times and its QuickTime creation date.

## Use
1. Open `index.html` in Chrome or Edge (no install, nothing is uploaded).
2. Pick the wrong-dated folder, then one or more backup folders.
3. Compare, review, then pick an empty output folder. You get:
   - `fixed/` — photos with the real date written inside
   - `not_found/` — the rest, with their current (wrong) date written in, so they return to the same place
   - photos in the folder that aren't on the wrong day are left out (their date is already fine)
   - `report.csv` — every photo, its date, and where it came from

Originals are never modified.

## Putting them back on an iPhone
Don't rely on Photos' *Merge duplicates*: when two copies have different dates it may keep the wrong one. Instead delete the wrong-dated day from the library (it goes to Recently Deleted for 30 days), then import `fixed/` and `not_found/` (e.g. via iCloud Photos).
