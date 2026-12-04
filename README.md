# Trip Docs Checker

A free, private web app for checking student trip paperwork from Chapperone reports against your student roster.

**Privacy:** The app runs entirely in your web browser. PDFs, student names, parent emails and insurance details never leave your device. GitHub only hosts the empty app, and nothing you enter is ever sent to GitHub or anywhere else. Data is saved in the browser you use (localStorage), separately for each device and browser.

> Never commit rosters, backups (`.json`), reports or exports to this repository. It is public.

## What it does
- Handles multiple trips, each with its own roster, nicknames and form list.
- Reads Chapperone task-report PDFs of any size (100+ pages is fine) and learns who turned in each form, plus each student's parents and their emails.
- Matches report names to your roster, including nicknames and alternate spellings, and remembers every match you make.
- Shows a Review screen for photo pages (insurance cards, signed forms) with a best-guess student for each page, using the student's name, a parent's name, the last name, or the report order.
- **Insurance-card backs are set aside automatically.** After a medical-card report loads, the app reads each card photo on your device in the background (about 3–5 seconds per photo). It sets aside backs and blank pages, so only fronts need checking. Anything set aside can be reviewed under *Set aside* and switched back to Front.
- Reading the card also finds names printed on it (student or parent), the insurance company and the member ID (via tesseract.js, on your device).
- Tracks parent signatures (default: 2 per form) from report "completed by" entries plus the signatures you tick.
- Shows a status grid, a still-missing list with parent emails to copy, and a printable / save-as-PDF summary.
- Generates a Google Apps Script to check the boxes in your Google Sheet, and can download a CSV.
- Lets you download a backup and restore it on another computer or iPad.

## Put it on GitHub Pages (one time, about 5 minutes)
1. On github.com click **+ → New repository**. Name it e.g. `trip-docs`, choose **Public**, check **Add a README**, click **Create repository**.
2. Click **Add file → Upload files**, drag in `index.html` (and this `README.md`), and click **Commit changes**.
3. Go to **Settings → Pages**. Under *Build and deployment* choose **Deploy from a branch**, branch **main**, folder **/(root)**, and click **Save**.
4. After about a minute, the page shows your link: `https://YOUR-USERNAME.github.io/trip-docs/`. Bookmark it on your PC, Mac, iPad and iPhone.

To update the app later, upload the new `index.html` the same way. Your saved trips are not affected.

## Using it
1. **New trip.** Choose "Standard 6 Chapperone forms" (sheet columns C–H) or copy another trip's setup.
2. **Roster & forms.** Paste student names from your sheet, one per line. Add nicknames after `=`, for example `Amy McClure = Charlotte McClure, Charlotte`.
3. **Upload PDFs.** Drop in the full Chapperone reports. Each file is matched to a form by its title. If one isn't, pick the form from the list.
4. **Roster & forms → unmatched names.** Confirm the suggested matches (for example *Finn Allen → Fin Allen*).
5. **Review pages.** Check each photo's student and page type (front/back), then click **Confirm**. Use *Confirm all shown* once a screen looks right.
6. **Overview / Still missing.** Tap any box for details, notes, or to mark it yourself. Then print, or copy the parent emails.
7. **Google Sheet.** Copy the script into *Extensions → Apps Script* and run `updateFromTripDocs`.

Repeat steps 3–7 whenever parents upload more. Your previous confirmations are remembered.

## Rules for "complete"
| Rule | Complete when |
|---|---|
| Turned in on the report | Student is listed under *Turned In* |
| On any loaded report | Student appears on any Chapperone report |
| Photo must be confirmed | A page is confirmed as the front of the card (or a document page). Card backs never count. |
| Needs parent signatures | The required number of different parents signed (report "completed by" + your ticks) |
| I check it by hand | You mark it in the Overview |

## Notes
- Uses pdf.js 3.11.174 (cdnjs) and, only when you click *Read text*, tesseract.js 5.1.1 (jsdelivr). These download the program code only; your files are processed locally.
- Clearing your browser's site data deletes your trips, so download a backup now and then. Keep backups private.
- Works in current Chrome, Edge, Safari (Mac, iPhone, iPad) and Firefox.
