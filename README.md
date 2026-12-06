# CSC4801 — AI-assisted Software Engineering

The course website for **CSC4801: AI-assisted Software Engineering**. A static
site built for GitHub Pages, with no build step and no dependencies.

## Pages

| File | Purpose |
| --- | --- |
| `index.html` | Course introduction: title and logistics, teaching staff (`#staff`), and the full Tue/Thu schedule (`#schedule`) |
| `project.html` | Team project — daily audit standings |

## Structure

```
.
├── index.html  project.html
├── assets/
│   ├── css/style.css          # design system (tokens, layout, components)
│   ├── js/main.js             # mobile nav, scroll reveal, avatars, year stamp
│   ├── favicon-32.png         # browser tab icon — the university crest
│   ├── apple-touch-icon.png   # 180px home-screen icon (flattened on white)
│   ├── uni-logo.png           # in-page brand mark — the university crest
│   ├── source/                # original crest + school logo, unmodified
│   └── slides/*.pptx          # lecture decks (gitignored, see Notes)
├── .nojekyll                  # serve assets/ as-is (skip Jekyll processing)
└── README.md
```

Fonts load from Google Fonts; everything else is local.

## Updating the schedule

The schedule is a plain table in `index.html` — two rows per week sharing one
row-spanning week number. To post a deck after class, replace that session's
placeholder dash in the Slides column:

```html
<td class="sched__slides">&mdash;</td>
<!-- becomes -->
<td class="sched__slides"><a href="assets/slides/01_LLMs.pptx" download>&darr; Slides</a></td>
```

The Assessments column lists quiz dates alongside HW release dates and deadlines.
Project rows carry `class="is-project"` on the `<tr>`,
which draws a red left edge.

## Updating the leaderboard

Collect score requests over a full day: after the previous day’s 20:00 through
the current day’s 20:00 Beijing time (UTC+8). Include overnight requests; there
is no 08:00 morning cutoff. The start is exclusive and the end inclusive so
each request belongs to one daily collection window. Update the visible date
and the `datetime` value in `project.html` together.

Review all audit issues. Count a finding for the reporting team when the target
team confirms it, or when the report has been open for more than 25 hours after
filing without a triage decision. Use the rubric to determine its point value:
security and functional or performance bugs earn +2 each, and a valid repair
earns +2. There is no upper point cap; retain the full cumulative total.

Score a finding or repair only after the claiming team requests the score in
the issue body or a comment tagging `@Weaverzhu` or `@xyliu-cs`. Assign the
finding (attack) to the window when the reporting team first tags a TA to
claim it. Assign the repair (defense) independently using the repairing
team's own tagged request. If an edit first adds the tag or the score claim,
use the verified time of that edit. A repeat ping keeps the original window.
Confirmation or valid untriaged expiry for a finding, and merge to `main` for
a repair, determine eligibility at the cutoff. For example, an attack request
at 20:00:00 Beijing time falls in the window ending that day; a defense
request for the same issue at 20:00:01 falls in the next window.

Award finding credit to the team with the earliest eligible report of each root
cause. Later reports of the same root cause earn zero and should link to the
original. When a report is administratively refiled, record both links and
retain the original eligible filing time. A later confirmation or fix does not
award the finding credit again. Award repair credit once per distinct root
cause, even if several pull requests or commits contribute to the fix. Apply
the rubric to rejected reports. When a new report shows that a credited fix is
incomplete or incorrect and the report is confirmed, remove that team's 2
repair points and deduct a further 0.5 points.

Record each team's total audit points, credited distinct findings, and credited
repairs. Sort by points descending, give tied teams the same rank, and skip
the ranks occupied by the other tied teams.

For a disputed report, record the course requirement or the filing-commit team specification, the expected output, and the observed result. Evaluate the Finding and Repair independently. A Hold or duplicate earns zero. A final invalid report or incorrect repair claim incurs a 0.5 deduction once. A scope correction removes only the award and its success count. Date any later final ruling separately from the cutoff evidence.

For the December 2026 closeout, original audit reports and linked repair PRs
with regression evidence merged to main were due Dec 4 at 20:00 Beijing time.
The instructor ruled that repairs submitted as direct commits earn zero.
Eligible score requests tagging either TA were collected through Dec 6 at
20:00 Beijing time. Findings use defender confirmation or the valid 25-hour rule.

### Recorded snapshots

- [Dec 6, 2026 final audit ledger](audits/2026-12-06.md) — closeout score requests supplementing PR #12. [Machine-readable data](audits/2026-12-06.json).

- [Dec 5, 2026 final audit ledger](audits/2026-12-05.md) — PR #11 baseline and final confirmations and score requests through Dec 5 at 20:00 Beijing time. Finding filings and complete repairs closed Dec 4 at 20:00. [Machine-readable data](audits/2026-12-05.json).

- [Dec 4, 2026 audit ledger](audits/2026-12-04.md) — PR #8 baseline, reviewed Dec 3 20:00–Dec 4 20:00 Beijing requests, and newly eligible prior holds. Includes separate attack/repair decisions, fix-evidence review, and duplicate-root reconciliation. [Machine-readable data](audits/2026-12-04.json).

- [Dec 3, 2026 audit ledger](audits/2026-12-03.md) — PR #7 baseline and reviewed Dec 2 20:00–Dec 3 20:00 Beijing requests tagging either TA. [Machine-readable data](audits/2026-12-03.json).
- [Dec 2, 2026 audit ledger](audits/2026-12-02.md) — PR #5 baseline plus all reviewed Dec 1 20:00–Dec 2 20:00 Beijing requests tagging `@Weaverzhu` or `@xyliu-cs` (including the 11 Dec 1 post-20:00 rollovers, 3 Dec 1 edited repair tags, and 4 reconciled Nov 30–Dec 1 overnight repair requests), with filing-time specification review, itemized historical corrections and separate post-cutoff adjudications. [Machine-readable data](audits/2026-12-02.json).
- [Dec 1, 2026 audit ledger](audits/2026-12-01.md) — PR #3 baseline plus the reviewed Dec 1 batch tagging `@xyliu-cs`, corrected on Dec 2 to include the two overnight requests under the Nov 30 20:00–Dec 1 20:00 Beijing window, with prior awards deduplicated. [Machine-readable data](audits/2026-12-01.json).

## Design

GitHub Primer light theme on a neutral base: white canvas, `#F6F8FA` alt fills,
hairline `#D1D9E0` borders, `#1F2328` ink, and 6px radii. Inter carries both
display and body; JetBrains Mono carries labels, dates, and data. The university
crest serves as both the favicon and the in-page brand mark, set 38px tall with a
hairline divider before the course title.

Color comes from Primer's syntax palette and is spent the way an editor spends it
— to mark a *kind* of thing, never as decoration. Accents (`--syn-*`) stay
saturated enough to read as small text; their paired fills (`--tint-*`) are
deliberately faint, roughly 8–10% of the accent over white, because a hue that
reads as a quiet hint on a badge turns garish across a large area. Color is always
redundant with a text label, and every text/background pair clears WCAG AA.

## Teaching staff

- **Jinsheng Ba** — Instructor
- **Xiaoyuan Liu** — Teaching Assistant
- **Tong Zhu** — Teaching Assistant
- **Haoyi Yu** — Undergraduate TF
- **Geyu Liu** — Undergraduate TF

## Publishing to GitHub Pages

1. Push this folder to the repository's default branch.
2. In **Settings → Pages**, set the source to that branch, root (`/`).
3. The `.nojekyll` file ensures the `assets/` directory is served unmodified.

## Notes

- **Lecture decks** — `assets/slides/` is gitignored, so the decks are not
  published yet. Drop that rule from `.gitignore` when you are ready to commit
  them, then fill in the Slides column week by week.
- **Calendar dates** — generated from a Tue/Thu meeting pattern starting the week
  of Sep 7, 2026 (first class Sep 8, last Dec 17), excluding CUHK-Shenzhen's
  National Day recess (Oct 1–7). The official course site is authoritative if a
  date differs.
- **Location** — still `TBD`, flagged with a `.tpl` badge in the overview.
