# GNGE weekend picker

One page for picking the GNGE weekend. Each guy gets his own link (no login), marks Yes, Maybe or No for every summer weekend, and everyone can see which weekends work best. Separate from HandiTrack.

## Setup (one time)

1. **Google Form.** Make a new form with two short-answer questions, in this order: `Player` and `Answers`. Turn off "collect email addresses" and sign-in. In Responses, link it to the existing HandiTrack spreadsheet. It adds its own tab, so HandiTrack keeps working.
2. **Sheet sharing.** The HandiTrack sheet is already viewable by link, so nothing to change.
3. **Get the entry ids.** In the form, open ⋮ > Get pre-filled link, type anything in both boxes, click Get link and copy it. The link contains `entry.<number>=` for each question.
4. **Fill in CONFIG** at the top of `index.html`: `sheetId` (the long id in the sheet's address), `sheetTab` (the response tab's name, usually `Form Responses 1`), `formAction` (the form's address ending in `/formResponse`), and the two entry numbers.
5. **Must-have guys.** Never stored in the code. Add them only to your private link: `?admin=1&m=CODE,CODE`.
6. **Publish.** Make this repo public, then Settings > Pages > Deploy from branch `main`, folder `/`.

Until step 4 is done the page runs in demo mode with made-up answers and saving is off.

## Links

- Everyone's results: `https://mullerysf.github.io/gnge-weekend/`
- A guy's own page: `...?p=CODE` (codes are in CONFIG)
- All personal links to copy: `...?admin=1`

Anyone with a guy's link can mark for him, so keep the links in the group.

## Picking the weekend

Best weekends ranks must-have guys first (fewest must-haves out), then the most yeses. Set `mustHaveFirst: false` to rank by headcount first. When the deciders pick, set `lockedWeekend` to that Friday, like `2027-07-16`.
