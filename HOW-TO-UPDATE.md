# NW Bassmasters website: how it works

The site reads the season workbook directly. Nothing gets typed into the website.
After each tournament you save the workbook in Excel the way you do now, then
upload it in place of the old one. The schedule, AOY standings, results,
angler profiles and season stats all update on their own.

## What's in this folder

    index.html                  the website (one page)
    logo-reverse.png            club logo used on the site
    icon.png, icon-64.png       round icon (browser tab / phone home screen)
    images/                     photos for the Photos section
    data/season.xlsx            the season workbook (your v4.17), which the site reads
    data/club-info.xlsx         bios, contact info, dues, Facebook link, lake launches
    images/anglers/             angler photos (bios and winner spotlight)
    topo-light.svg, topo-dark.svg  lake-map background texture

## One-time setup: free hosting on GitHub Pages (about 15 minutes)

1. Make a free account at github.com.
2. Click **New repository**. Name it something like `nwbassmasters`, set it to
   **Public**, and click **Create**.
3. On the new repo page click **uploading an existing file**. Drag in everything
   inside this folder (keep the `images` and `data` folders as folders), then
   click **Commit changes**.
4. Go to **Settings → Pages**. Under "Branch" pick `main` and `/ (root)`, then
   click **Save**.
5. In about a minute your site is live at
   `https://YOUR-USERNAME.github.io/nwbassmasters/`.
   (You can point a custom domain such as nwbassmasters.com at it later, also
   under Settings → Pages.)

## After every tournament (about 1 minute)

1. Enter the results in the workbook as usual and **save it in Excel**.
2. **Rename the file to `season.xlsx`.** The site always looks for that exact name.
3. On GitHub open the `data` folder → **Add file → Upload files** → drag in
   `season.xlsx` → **Commit changes**. It replaces the old one.
4. Give it a minute or two, then refresh the site.

You can do this from your phone in a browser too.

## club-info.xlsx (bios, Join page, Facebook, lakes)

This second workbook holds things that rarely change. Fill in the yellow cells,
save, and upload it to the `data` folder the same way (keep the name
`club-info.xlsx`). Anything left blank just doesn't show.

- **Club tab:** Facebook link, contact name/email/phone, annual dues, an
  optional sign-up form link, "Who can join", "How to join" (one step per line)
  and meetings. Until the Facebook link is filled in, the site says "Facebook
  page coming soon". Once it's in, a Facebook button appears in the menu, the
  Join section and the footer.
- **Anglers tab:** hometown, home lake, go-to technique, favorite bait, boat,
  fishing-since year and a short bio for each angler. These show when someone
  taps an angler's name.
  - **Photos:** put a photo in `images/anglers/` named like `tyler-celli.jpg`
    (first-last, lowercase) and it shows up automatically on the angler card
    and popup. Or type a different file name in the Photo column. Square-ish
    photos look best.
- **Photos tab:** the photos in the "On the Water with the Club" strip, in
  order, with optional captions. Upload a photo into the `images` folder, add
  its file name here, and upload club-info again. Full-size phone photos look
  much sharper than the small copies the site uses now.
- **Winner spotlight:** each event's results open with a big card for the
  day's winner. It uses his photo from `images/anglers/` (same as the bio
  photo), so nothing extra is needed at weigh-in. No photo? It shows his
  initials.
- **Lakes tab:** drives the weather forecast and map link on the next-tournament
  card. The latitude/longitude I filled in are approximate lake locations.
  For a more exact forecast, right-click your launch ramp in Google Maps, click
  the numbers to copy them, and paste them in. Add a launch name to get a map
  link straight to the ramp. New lake on the schedule? Add a row with the same
  lake name used on the Setup tab (without the #).

## Weather forecast

The next-tournament card shows the forecast for each tournament day (high/low,
wind and gusts, chance of rain) once the event is within about two weeks.
Before that it shows current conditions at the lake. It comes from Open-Meteo,
a free weather service, so there's nothing to sign up for.

## Calendar buttons

"Add schedule to my calendar" (schedule section) downloads every event as one
calendar file that opens on iPhone, Android and Outlook. The next-tournament
card also has a one-tap Google Calendar link.

## Club records and past seasons

Records (biggest largemouth and smallmouth, heaviest one-day bag, most wins,
most AOY titles, most days fished) and the season-by-season table build
automatically from every season the site can find.

- At the end of each season, upload a copy of the finished workbook as
  `data/season-2027.xlsx` (use that season's year), then start the new year's
  workbook as `season.xlsx`.
- Have older seasons in the same workbook format? Add them as
  `season-2026.xlsx`, `season-2025.xlsx` and so on, and they count toward the
  records right away. (The site looks back up to 15 years.)
- A season's AOY title counts once every scheduled event in it has been fished.

## Past Seasons archive

The **Past Seasons** section (and Club Records) reads every `season-YYYY.xlsx`
in the `data` folder. `season-2023.xlsx` through `season-2026.xlsx` were converted from the club's
tournament sheets and final AOY for those years. Older seasons kept in that old one-sheet-per-
tournament format need converting the same way, so send those files to Claude
rather than uploading them directly. From 2027 on, just upload the finished
season workbook as `season-2027.xlsx` and it joins the archive automatically.

## Good to know

- **Save in Excel (or Google Sheets → Download → .xlsx) before uploading.** The
  site reads the totals Excel calculates and stores when it saves. A file that
  was never opened and saved after editing won't have up-to-date numbers.
- **Keep the sheet names and layout from v4.17** (Setup, AOY, AOY Race, Money
  Summary, WDFW Summary, T1–T11). Renaming events, changing dates, adding
  anglers or changing payouts is all fine. The site finds the tables by their
  column headers, so small layout changes usually won't break it.
- **Club Anglers** comes straight from the roster on the Setup tab. Add or
  remove a name there and the site follows.
- **Day 1 / Day 2** labels come from the Setup dates: back-to-back days at the
  same lake are tagged automatically.
- **New season:** upload the new workbook as `season.xlsx`. The year and events
  come from the Setup tab.
- **Money stays internal.** The site shows entry fees and dues for new members,
  but not winnings, payouts, money totals or who has paid dues.
- **Photos:** the photos here are small (300–400 px). For sharper ones, upload
  the full-size originals into `images/` with the same file names.
- **Opening index.html straight from your computer** won't load the workbook,
  because browsers block that. The page offers an "Open the workbook here" link
  so you can still preview a file locally.
- To use a different file name, change `DATA_FILE` near the top of the script
  in `index.html`.
