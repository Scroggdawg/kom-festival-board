# handoff-176-letters — For a Claude in Chrome session: read five FilmFreeway listings and finish the cover letters

## Why this exists
FilmFreeway answers the cloud session with 403 (Cloudflare "Just a moment..."). It blocked every listing, including the four addresses Luke supplied on 8 Dec 2026. The letters are drafted in the Claude Doc "KILLER OF MEN — Festival Cover Letters" (https://claude.ai/artifact/9nVQYD1sJTrgzwqQDBFzmC). What they still lack is on the FilmFreeway listings. Luke's own Chrome gets past the bot check.

## Before you start
- Read `handoffs/handoff-175-letters.md` (what was done) and `handoffs/HARNESS-epk.md` (standing rules). Commit by explicit path only. Never run git add -A, git stash or git reset.
- Load the Chrome tools first (the `chrome-browser` skill, then one ToolSearch `select:` call for the `mcp__claude-in-chrome__*` tools). Work in a new tab in the session's own tab group.
- **Read only.** On FilmFreeway, do not click Submit, Save, Like, Follow or anything else that changes Luke's account. Do not pay, submit or message anyone. If a page wants a login to show something, note it and move on.

## Step 1: read the listings
Open each listing. Read every tab it has (usually Overview, Dates & Deadlines, Categories & Fees, Rules & Terms, Awards & Prizes, Festival Organizers, Venue), using `get_page_text` on each.

| Festival | Listing |
| --- | --- |
| Catalina Film Festival | https://filmfreeway.com/CatalinaFilm |
| Flickers' Rhode Island IFF | https://filmfreeway.com/RIFilmFest |
| Nashville Film Festival | https://filmfreeway.com/NashFilm |
| Newport Beach Film Festival | https://filmfreeway.com/NewportBeachFilmFestival (the site's Submit page links here; Luke has not confirmed it) |
| American Pavilion Emerging Filmmaker Showcase | https://filmfreeway.com/AmericanPavilionEmergingFilmmakerShowcaseattheCannesFilmFestival |

Also try https://www.catalinafilm.org/ in Chrome. It returned a server error (500) to the cloud session.

## Step 2: save what you read
Write one file per festival in `research/filmfreeway-2026-12/<slug>.md` (slugs: `catalina`, `riiff`, `nashville`, `newport`, `american-pavilion`). Each file holds the listing text as the page gives it, tab by tab, under the URL and the date read. Do not summarize at this step. From that text, pull out:

1. The dates and venue of the next edition.
2. Every deadline, with its date and the fee for each category. Mark the short, student and graduate tiers.
3. Rules: the premiere requirement, the runtime limit, the completion-date window, who counts as a student (does a graduated thesis qualify?), and any rule on screening in the U.S. or the state first.
4. Categories and awards, including any student, BIPOC or social-justice award, and Academy or BAFTA qualifying status if the listing shows a badge.
5. Named people with their titles: festival director, programmers, submissions contact.
6. Fee waiver or discount policy, if stated.
7. For American Pavilion only: whether the 2027 call is open at all. Its website now forwards to United Rentals.

Commit the five files by path and push. These are public listing text; they hold no consultant's name.

## Step 3: fill the doc
Load the docs skill, then read the doc. Change only these parts, and change no other words. Facts come only from the listings you read. Cite each listing in its section's "Pages opened" line.

- **Catalina and American Pavilion:** replace the bracketed festival sentence in each letter with one true, specific line from the listing. Fill "What the festival values" and "The personal angle", and address the letter to a named programmer if the listing gives one. If American Pavilion's call is closed or gone, say so at the top of its section and leave the letter alone.
- **All five:** resolve the bracketed premiere lines against the listing's premiere rule. Fill the open-questions table with deadlines, fees, the category to enter and the premiere status.
- Keep each letter to one page or less. The festival run is stated exactly as it stands now; add no new laurels.
- The run's facts that only Luke can settle are still open: who signs, Betine vs Uwhubetine, Reel Black Men, the B.E.S.T. award names, and the date and venue of the AFI FEST Showcase screening. Do not guess at any of them.

## Step 4: close
Write `handoffs/handoff-177-letters.md` (check that the number is free first). List what you read, what was blocked, and what changed in the doc. Commit it by path, push, and copy it to `$HOME/Google Drive/My Drive/KILLER OF MEN/HANDOFFS/`.

---
**Timestamp:** 2026-12-08 · **Lane:** `letters` · **Continues:** handoff-175-letters.md · Duck turn (writing the handoff only).
