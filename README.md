# Family Expenses

A page for tracking family spending in one Excel file. It runs in Chrome on Android, reads bank and card statements on the phone, and works without internet after the first visit.

**Open it:** https://buvanasivaguru.github.io/family-expenses/

## What it does

- Imports statements: PDF (also password-protected or scanned), Excel, CSV or a screenshot.
- Adds cash and other expenses by hand.
- Saves everything into one Excel file that you choose, with a tab for each month, a dashboard and charts.
- Files each entry under a category. When you choose a category for a new name, it remembers that name for next time.
- Skips entries that are already in the file, and combines two people's copies.

## First use

1. Open the link in Chrome on your phone.
2. Tap **Create my tracker** to download a blank Excel file, or skip this if you have one.
3. Tap **Use one I already have**, choose the file, and allow Chrome to edit it.

For quick access, use Chrome's menu and **Add to Home screen**.

## Every week or month

1. Tap **Open my tracker**.
2. Tap **Choose statement**, then **Read statement**.
3. Type which bank or card it is. Use the same name every time, so repeats are recognised.
4. Check the list, choose any missing categories, and tap **Add**.

Close the tracker in Excel before you add entries here.

## Remembered names

When you choose a category, a **Remember** box shows the name it will look for, such as `karigalan`. Edit the name, or untick the box for a one-time payment. The names are stored on the **Settings** sheet of your Excel file, under "If the description contains", where you can change or delete them. They travel with the file.

## Two phones

Each person links their own copy of the Excel file. To bring them together, tap **Choose their copy** and pick the other person's file. Only entries you don't have are listed.

## Your data

- Statements, passwords and the Excel file are read on your phone. The page has no server, and its security policy blocks it from sending data anywhere.
- This project is public and holds only the empty page. **Never upload statements or your Excel tracker here.**
- If one is uploaded by mistake, deleting it is not enough, because GitHub keeps old versions. Make the project private or delete it straight away, and treat the contents as seen by others.

## What it can't do

- Read every bank's layout. Always check the list, and compare the totals with the statement.
- Read scans perfectly. Check amounts from pictures with extra care.
- Save into the same file on browsers without that feature. It needs Chrome 132 or newer on Android. Elsewhere it downloads an updated copy.

## Files

| File | Purpose |
|---|---|
| `index.html` | The whole page, with its libraries and a blank tracker inside |
| `sw.js` | Keeps the page on the phone for offline use |
| `manifest.webmanifest`, `icon.png` | Name and icon for the Home screen |

Built with [PDF.js](https://github.com/mozilla/pdf.js), [SheetJS](https://sheetjs.com) and [Tesseract.js](https://github.com/naptha/tesseract.js) (Apache 2.0), and [fflate](https://github.com/101arrowz/fflate) (MIT).
