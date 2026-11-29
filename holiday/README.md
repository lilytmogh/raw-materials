# Holiday Art Market 2026 — enjoyrawmaterials.com/holiday

A standalone event page that lives inside the main Raw Materials site.

## Files

| File | What it is |
|---|---|
| `index.html` | The page: all styles and scripts are inside it |
| `og-image.png` | The 1200×630 image shown when the link is texted or shared |
| `holiday-art-market-2026.ics` | Calendar file for the "Apple Calendar" option |
| `rcil-logo.png`, `rm-plum.png` | Sponsor logos |

## Publish it

1. Copy this whole `holiday` folder into the root of the GitHub repo that serves enjoyrawmaterials.com, next to the site's main `index.html`.
2. Commit and push:
   ```
   git add holiday
   git commit -m "Add Holiday Art Market 2026 page"
   git push
   ```
3. Wait a minute or two for GitHub Pages to rebuild, then open https://enjoyrawmaterials.com/holiday/.

No build step or settings change is needed. GitHub Pages serves `holiday/index.html` at `/holiday/`.

## After it's live

- Check the link preview by texting the link to yourself. If it shows an old or blank preview, the app has cached it; it updates on its own within a day.
- On the main site, point the Holiday Art Market event card to `/holiday/` and update it to Lang-Carson Recreation Center, 11 AM–3 PM.
- Put the same date, time and place on Partiful, Instagram and the vendor form.

## Still to fill in (search the file for `[`)

- Raffle ticket price (FAQ)
- Parking, entrance, accessibility (Getting there)
- Table fee, application deadline, who should apply ("Want a table?")
- "Apply to vend" link: currently goes to enjoyrawmaterials.com/#events; swap in the Google Form link
- Maker cards: name, craft, price range, handle (lineup announced 12/10)
- Photos for Shop, Sip and Win
- `[Signed — Lily]` on the Raw Materials sponsor card

## Next year

Copy this folder to `holiday-2027` (or move this one to `holiday-2026` and put the new event at `holiday`), then update the dates, the `.ics` file and the link-preview image.
