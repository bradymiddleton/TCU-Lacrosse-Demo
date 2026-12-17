# TCU Men's Lacrosse website: instructions for Claude

This repository is the TCU Men's Lacrosse website. It is a single static page (`index.html`) with photos in `img/` and videos in `video/`. There is no build step: whatever is in the `main` branch is what the site shows. GitHub Pages republishes within a minute or two of each push.

## Where the content lives

All content is in one JavaScript object, `const SITE = { ... }`, near the bottom of `index.html`, under the banner comment "SITE DATA". Change content there. Do not edit the layout, CSS or rendering code below it unless the person asks for a design change.

| To change | Edit in `SITE` |
| --- | --- |
| Games, scores, a new season | `seasons` (add a new year key, then set `currentSeason`) |
| Players | `roster`, `rosterYear`, `featured` (4 players on the home page) |
| News stories | `news` (newest first is automatic; `pin:true` keeps one on top) |
| Coaches | `staff`, `staffSeason` |
| All-conference honors | `honors` |
| Alumni spotlights and events | `alumni`, `alumniEvents` |
| Photos and videos | `gallery`, `videos`, `instagram`, `photos`, `heroImage` |
| Sponsors and supporters | `sponsors`, `supporters` |
| Links (LinkedIn, giving page, newsletter) and contact emails | `links`, `recruitingContacts`, `recruitingEmails`, `alumniEmail`, `sponsorEmail` |

Field formats are shown by the existing entries; copy one and change it. Roster stats: `s:[goals, assists, ground balls, caused turnovers]`, `fo:[won, lost]` for faceoff players, `gk:[goals against, saves]` for goalies. Dates are `"YYYY-MM-DD"`. Games use `ha:"H"` (home), `"A"` (away) or `"N"` (neutral), and `us`/`them` for the score; leave the score out for an upcoming game.

## Rules

- Never make up facts: no invented scores, stats, schedules, player details, quotes, alumni accomplishments or league affiliations. If something isn't provided, ask, or leave it out.
- Photos: resize to at most 1800 px on the long side and save as JPEG (quality about 80) in `img/` with a short lowercase-hyphenated name, such as `img/smith-vs-baylor.jpg`. If a player is off-center, add an entry to `SITE.focus` (CSS object-position, for example `"img/smith-vs-baylor.jpg":"60% 40%"`). Give a new photo a new file name instead of replacing an old one, so browsers don't show a cached copy.
- Videos: H.264 MP4, kept under about 25 MB, in `video/`. Each also needs a short muted preview (about 30 seconds, no audio, `-preview.mp4`) and a poster JPEG in `img/`.
- Keep the design as it is: TCU purple `#4d1979`, white and black, Barlow Condensed headings. Keep "Created by Lanai Works" in the footer.
- Keep the JavaScript valid: matching quotes, commas between entries. After editing, check that the page still loads and the changed section shows correctly.
- Commit with a short plain message describing the change, push to `main`, and give the person the site link.
