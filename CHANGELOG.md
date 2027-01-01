# Changelog

All notable changes to this profile README repository.

## [4.25.0] - 2027-01-01

Changed:

- The desktop GitHub, LeetCode and Credly cards use the flat style of the card actions (github-stats-card-action v1.4.0, leetcode-card-action v1.3.0, credly-badge-readme-action v1.6.0), so they match the rest of the page: flat tiles, 24px margins, and no shine sweeping over the badges
- The Credly card shows the five certifications and the six newest other badges, and counts the other ten. It drew all 21 before; the Credly profile behind the card still lists every one
- `scripts/vendor/` holds both renderers unchanged again. The local margin and color patches are gone, because the flat style has them
- The badge alt text runs newest first, in the order of the card

## [4.24.0] - 2026-12-31

Changed:

- orrery has a cover of its own: a YAML spec is read line by line and lands as a cloud diagram with a request running through it. It had the generic tech-list cover since it moved to the featured projects
- Zero-Downtime Deploys shows its blue-green scene again. The scene and the summary were keyed by the project's old name, so the renamed card had fallen back to the generic cover and a description cut with "..."
- Awesome Agent Skills, the second most-starred repo, joins the community tools, and the grid is three full rows of three again (it was eight cards since orrery left it)
- svg-forge, Claude Cost Optimizer, Claude Skills and Awesome Agent Skills each have a scene that shows what the tool does, where the three plugins shared one slash-command picture. `SCENES` in `scripts/cards/tools.py` maps a tool to its scene; every other tool keeps the picture of its kind
- Publications: reviews and talks sit side by side over the recognition list, which runs in two columns, so no panel is half empty. The phone card is unchanged
- The project, sample and tool grids line up with the full-width cards at every desktop window size (they sat 9 to 14px inside them), and the gap between rows matches the gap between cards. On a phone the tool cards take the full width, like every other card (270px before)
- Project, sample and tool covers sit on navy `#0e1b2e` instead of near-black, so the scenes stand out from the card
- Tech stack: all four lanes share one six-column grid, so tiles line up down the card
- GitHub and LeetCode cards keep the same 24px margin as the other cards. The language bar steps through the blue family in place of GitHub's yellow, pink, purple and green, and the desktop LeetCode bars are amber like the phone's
- Star and download chips on the tool cards match the ones on the project cards
- Community page: seven tools that had no kind or a cut description now have both

## [4.23.2] - 2026-12-31

Changed:

- One Agent Recipes card on the community page instead of two: claude-code-recipes and agent-recipes are one repo now, with recipes for any coding agent

## [4.23.1] - 2026-12-22

Changed:

- The hero and the current role on the career rail say Bengaluru; the 2024 internship stays Hyderabad
- The customer label table accepts Sep 2024 as well as Oct 2024, so the label holds when the portfolio's engagement dates follow the current resume

## [4.23.0] - 2026-11-14

The new look from the 4.22.0 pilot reaches every section of the page, and the hero's scene stands for the work as a whole instead of one tool.

New look on every section:

- Section headers carry a blue section number, the title and a mono subtitle; the header now marks the break between sections, so the ten divider images are gone. A header chip shows a datum only when no card below already shows it ("11 featured", "20 tools")
- Experience: a milestone rail ending on the current role opens into the customer rail. Each engagement is a flat panel with its dates, "Customer N", the sector in brackets, the role and two or three stack chips; green marks only the current role and the ongoing engagement. The phone card opens on a NOW panel, then runs one rail newest first
- Featured Projects: the AgentCore sample leads at full width (840) on its own row, with a request lane (a call for a tool the policy does not list is denied, then an allowed call goes through) and a release lane that ends with prod going live. The org governance card adds the management account the policies start from, and the SageMaker card waits on approval before deploy and retrains on drift
- Open Source: one summary card with four tiles and the merged ledger (newest six, "+N more" and the repos it also merged into) replaces the summary and merged cards; the review card lists repositories with their open PR counts and the community line
- Certifications: five validity rings with the months left and the expiry month, soonest first, plus the one previously earned certification. The phone badge card counts every Credly badge, the same as the gallery (21, 5 and 16), and draws the five certifications and five learning badges
- Publications: reviews, talks and recognition in two columns, 297px tall where it was 528
- Stack: one card with four lanes (cloud and IaC, CI/CD and platform, AI and agents, apps and data) of 31 monochrome tiles, one lane lit at a time; it replaces the stack and AI stack cards, drops ChatGPT and Gemini, and is 39.5 KB where the old one was over 100 KB
- Community tools: each cover carries its tool's name, so no two of the nine look the same, and every desktop card is the same height
- Coding stats: the GitHub and LeetCode phone cards and the competitive card are redrawn; competitive shows a TOP FINISHES ledger with place pills, and amber stays on LeetCode only
- Education, footer and buttons: degrees side by side; the footer's wave stops at the nine section numbers; only Resume is filled, the call-to-action buttons are outlined, and the "get this card" strips are slim link lines

Changed:

- The hero's scene is a platform hub where it was a Terraform run: a flat cloud labelled PLATFORM under the title "What I build and run", with six capabilities round it (automation, CI/CD, security, monitoring, MLOps, AI agents). While the core reads BUILDING, a signal runs out along each spoke, down the left side and then down the right, and each capability lights as its signal lands; once all six are up the core shows a green ok and LIVE. The still frame is the finished hub. The scene names no product or tool and shows no figure, and the alt text ends on one sentence that describes it. Both cards keep their sizes (840 x 336 and 320 x 513)
- The 2024 internship on the career rail reads "ProServe Intern" (was "ProServe DevOps Intern") at both widths and in the README alt text
- The README alt text of every header, sample card and the review card comes from that card's own label
- Helpers that two or more modules defined the same way moved to `scripts/kit.py` (`num`, `rect`, `keys`, `STAR`, `TICK`, `WELL`)

Removed:

- "MLOps SME program graduate" from the Publications card: any recognition line naming an SME program is left out. Other recognition lines stay
- `assets/svg/oss-merged*.svg`, `ai-stack*.svg` and `divider.svg`; the new `stack` module draws `stack*.svg`
- The `metrics.yml`, `monkeytype-readme.yml` and `refresh-gists.yml` workflows and the `metrics/` folder: nothing on the page used their output, and refresh-gists had failed for five weeks. The `monkeytype-readme` and `output` branches are untouched

## [4.22.0] - 2026-11-13

A review of the whole page and repo. The generator is split into a shared design kit and one module per card group, the bugs the review confirmed are fixed, and a new look is piloted on two surfaces only: the hero and the featured project cards. Every other card keeps its current look until the pilot is approved.

New look (pilot):

- The hero is one card where there were three (`hero`, `intro`, `profile-badges`): the greeting, the name, the exact AWS title, a line that rotates through the portfolio's taglines, the "Now:" line, the intro sentence and four proof cells (aws-samples, AWS certifications, LeetCode peak rating, years at AWS), each read from the data. Its scene is a Terraform run: one change passes plan, guardrails and apply and rolls out to the accounts, and one that is not compliant is denied at the guardrails. 840 x 336 on desktop and 320 x 513 on a phone, where the three old cards stacked to 927
- Each featured project card opens with an animated cover that shows what the project does, redrawn flat from the scene its portfolio page already uses (gallery, extension, ledger, predictor, blue-green, leaderboard, portfolio, MCP). Cards are 400 x 288 and 320 x 317, carry a LIVE marker or a SOURCE marker, and show a star chip from 10 stars. A project with no scene gets a generic cover built from its tech list, so a new portfolio entry cannot break the render

Removed from the page:

- The `intro` and `profile-badges` cards: their facts are in the hero. The profile view count is no longer drawn; a 1px copy of the counter stays after the footer, in a `<picture>` so GitHub does not link it. Followers and stars stay on the GitHub card at both widths
- The GitHub and LeetCode connect buttons: the page is already on GitHub and LeetCode has its own card. LinkedIn, Resume, Email and Portfolio stay
- The contribution snake image. `snake.yml` and the `output` branch are untouched
- CGPA and the division line on the education card: it shows the degree, the dates, the school and the city
- The program row on the Experience card's engagement rail. The rail shows customer engagements only, each titled "Customer 1", "Customer 2", "Customer 3" by start date, with its generic sector in brackets below ("(Global financial services)"); the portfolio data and `data.json` keep the program
- `scripts/update-credly-badges.py` (the pinned Credly action does that job and nothing called the script) and `assets/portfolio-screenshot.png` (nothing referenced it)

Added:

- Community tools show nine cards in three full rows (seven before): orrery, awesome-mcp-servers, claude-cost-optimizer, skillcheck, svg-forge, bedrock-multi-model-mcp, readme-kit, itr-agent and claude-skills. The two most-starred repos were missing from the page. The three card actions leave this row; each is still linked from the "get this card" strip under its card and listed on `COMMUNITY.md`
- A tool card shows a star chip from 10 stars and an `N/MO NPM` chip from 100 monthly downloads (api.npmjs.org, cached in `data.json`)
- Tool summaries no longer quote counts that go stale (plugins, recipes, tools), and the cost optimizer card drops its withdrawn savings range

Fixed:

- The phone Experience card showed a "Customer engagements" heading with no rows, and the desktop card read hard-coded rows. Both draw the customer engagements from the portfolio data, newest four
- The customer scrub and the validator guard only matched `Role - Client`; the portfolio writes `Role, Client`, so both were no-ops for the current data. Every engagement is now rebuilt from a fixed set of public fields whatever the separator. A customer's label always comes from the month table, never from the portfolio's wording; a month with no entry shows "AWS customer" and the render prints a warning. The validator passes only the table's labels, "AWS customer" and the public program names
- The line that names the AWS community ambassador count is rewritten to its public wording whatever shape the portfolio gives it, and the validator fails on the word "ambassador" anywhere outside that wording or a Credly badge title
- Every phone mono micro-label rendered in the sans font (a CSS `text{}` rule beat the attribute). The phone engine now sets the sans default on the root and the mono class on the label
- The open-source community line said 3 accepted answers on GitHub Community Q&A; it reads the count from the data (6 today) and leaves the clause out when there is nothing to count
- The "merged" and "open" open-source cards linked to a search that also matched unrelated pull requests; the links are now limited to the repositories on the card
- Certification counts disagreed (5 on the status card, 6 in the gallery heading). The Credly workflow sets `hide-expired`, so the gallery heading reads 5; the phone badge grid also leaves out badges named Retired
- The desktop merged list grew without bound (660px tall); it shows the newest six and a "+N more on GitHub" row, sharing one constant with the phone
- The open list caps each row's pull request numbers at three plus "+N" and sorts them as numbers
- The footer comet and its dot drifted apart during the loop; both ride one path
- The current role's ring pulsed before its stop appeared
- The Kick Start tile is derived from the contest list on both layouts, and the podium label reads "Top finishes" (the list includes a 4th place)
- The phone GitHub tiles are two columns of whole words, all counted over the past 12 months, with total stars and followers on a line of their own
- `certs-status.svg` carries `data-active-certifications` on its root for the validator
- The Publications card's panels read Reviews, Talks, and Programs and recognition, with recognition newest first (they were Publications & Reviews, Tech Talks and Recognition), and the section header's subtitle follows them: "reviews, talks and programs"
- The timeline's ticks no longer run through the engagement dates, and the SageMaker sample's packet no longer crosses its box labels (both were on the page before this release)
- Star and npm chips sit at one height across a row of tool cards, and a tool title with one long token wraps inside the card
- The certification status alt text is sentences, so the lapsed certification no longer reads as one of the active ones
- On the phone, a pull request title no longer leaves one word alone on its first line, and the education card never starts or ends a line on a separator dot

Generator:

- `scripts/kit.py` is the shared design system: palette, type scale, one 12 s page clock, poster-safe entrance helpers, chips, tiles and text measuring
- `scripts/cards/` holds one module per card group (`hero`, `chrome`, `career`, `samples`, `projects`, `oss`, `tools`, `stats`). Each exposes `render(data, ctx)` and returns `{file name: svg}`; it reads no files and makes no requests. `stack.svg` and `ai-stack.svg` have no module yet and are kept as committed
- `scripts/render-svgs.py` loads the data, builds one context, runs the modules and writes the pages: 2,977 lines to 1,639. It stops when a listed module is missing or two modules return the same file. `--data-only` refreshes `data.json` and `icons.json` and stops
- `scripts/mobile_cards.py` is the phone layout engine (1,088 lines to 505); the phone cards live beside their desktop twins in the modules. It also holds the rules the renderer and the validator share: `cert_status()`, `cert_issuer()`, the customer label table and the public program names
- `scripts/preview.py <module>` renders one module into `.scratch/preview/`
- Simple Icons are pinned to 16.37.0 and cached in `assets/svg/icons.json`, so an offline render needs no network
- `validate-readme.py` fails when a "Customer N (...)" line names anything but a sector from the label table, and also checks every SVG for external references, scripts and bad animation timing, relative link targets, long dashes and emojis (escaped as entities too), Markdown-syntax links in the generated pages, and the counts a visitor reads (active certifications, AWS certifications, years at AWS) in card text and alt text; it warns when the data snapshot is stale
- A hero tagline longer than 40 characters prints a warning at render time; the card steps its size down and never cuts a word in half
- Counts shortened with K or M round down, so a chip never shows more than the source has
- The test suite grows to 422 tests, one file per module

Repo:

- `AGENTS.md` lists the regenerate, test and confidentiality rules for AI assistants
- `.gitignore` covers `.scratch/`, `output/` and `tmp/`; the unused `*.backup-*` pattern is gone
- Imgbot skips `assets/svg/`, which is generated
- The Credly gallery (`assets/credly-badges.md` and `certs.svg`) no longer lists the expired Terraform Associate badge, which follows from `hide-expired`
- `data.json` no longer stores the profile view count
- The 4.19.0 entry below no longer spells out the internal community acronym

Known and unchanged:

- The page is about 6% taller on a phone. Summing every README image at the 309px column a 390px phone shows gives 13,207px on 4.21.1 and 13,983px now: the hero saves about 400px, and the two extra tool cards, the project covers and the engagement rows that were missing add more
- The career rail's last stop reads "ProServe (Cloud Consultant)", as before; the hero carries the full title
- The merged card counts 13 contributions and its link lists 12 pull requests: the 13th is a co-authored commit, which a pull request search cannot show
- The AWS sample diagrams keep 10px node labels on a phone
- `certs.svg`, `certs-mobile.svg` and `stack.svg` are over svg-forge's 100 KB budget because they embed badge and icon images; `github.svg` animates each heatmap cell

## [4.21.1] - 2026-11-13

- The Credly workflow pins credly-badge-readme-action v1.5.0 (was v1.4.0). That release adds the opt-in `include-other` input for badges on a profile's Other tab; this profile has none and leaves it off, so the badge section and the certifications card are unchanged

## [4.21.0] - 2026-10-25

Ports the parts of the unpushed 2026-10-11 `feat/svg-pass` branch that still apply to the current cards.

- Card entrances are poster-safe. Each element's own attributes now hold the finished frame, and its entrance runs from 0 s, holding the start value until its turn, so a still render shows the whole card. That covers link previews, print and any viewer that skips SMIL. Before, every entrance group, career rail and node rested hidden, so a still render showed an empty frame. In browsers the motion is unchanged, and seeking the timeline gives every group hidden at 0.05 s and shown by 3 s
- The phone cards' line draws no longer flash: their resting value was the finished line, so each line showed drawn, vanished when its draw began, then drew in
- The hero's spoke dots, desktop and phone, wait on their start node, and the footer's comet starts where its wave starts. Before, the spoke dots sat in the hero's top-left corner until they began, and the comet showed there in any still render
- The rotating hero and footer lines show their first line in a still render, not an empty slot
- The career timeline reveals in about 1.4 s instead of 5.4 s. Each stop follows the last by 120 ms, so the engagements show before most visitors scroll past
- The AWS Organizations card names its OUs as the sample writes them: Root, Security, Workloads with Production and Non-Production, and Sandbox. The labels are 10px on desktop and phone. The phone tree uses 88px OU boxes, and its SCP chip pins to the Workloads box's corner
- Contrast:
  - Accent box outlines in the three AWS sample diagrams use `#3b82f6` (4.3 to 4.7:1 on their blue tint; 2.4 to 2.6:1 before), so svg-forge's validator now reports nothing on them.
  - The divider dot uses `#4696f9`, which reads on both GitHub themes.
  - The hero's MCP ring is solid `#2563eb`.
  - The light section headers' sweep uses the same deeper blues as their kicker, desktop and phone.
- The GitHub stats, LeetCode and Credly cards get the same text floor upstream. Their actions now draw every label at 10.5 px (github-stats-card-action v1.3.0, leetcode-card-action v1.2.0, credly-badge-readme-action v1.4.0; they were 7.5 to 10 px):
  - `scripts/vendor/` carries the two new renderers, with the GitHub copy's one `repo_stars` line kept.
  - The Credly workflow is pinned to v1.4.0.
  - `certs.svg` is rendered with it: 840 x 507 instead of 450, since each badge label gets one more line.
  - `github.svg` and `leetcode.svg` keep their 840 x 340 and 840 x 270 sizes.
- Not ported:
  - the refreshed data snapshot, which was two weeks old
  - the dark and light footer pair (4.20.0 gave the footer its own card)
  - the 3x2 connect grid (the buttons were redrawn at 128px in 4.15.0)
  - one row of four "get this card" segments, which would show each segment at 74px on a phone

## [4.20.0] - 2026-10-25

- Worked With is removed: with customers shown only by generic label, it repeated the career rail's engagements and roles. Its two employer logos (`assets/logos`) go with it, and the render workflow no longer watches that folder
- Highlights is removed: each of its four counts (customer engagements, AWS samples, talks and publications, ambassador) is already listed in full on the career rail, the Featured Projects cards or the Publications card
- The "Data refreshes" card is removed from the end of the page; the refresh dates stay in `data.json` and on the phone cards' "Updated" lines
- The Publications card drops its AWS samples panel, since Featured Projects shows every sample as a card; publications and talks sit side by side and recognition runs across the card
- The phone "Get this card" strips shrink from a full card (126px tall in the 320px card) to a link line and a hint (72px)
- The phone layout now applies below 1012px, not 600px. From 768px to 1011px GitHub's profile sidebar leaves the README 383 to 626px wide, so an 840px card was shown at 0.46 to 0.75x and its 10px labels at 4.6 to 7.5px. Tablets get the phone cards scaled up instead. The page is taller there (18,435px at an 820px iPad window, from 8,809px), but its smallest labels read at about 15px instead of 5px
- The phone card is now the `<img>`, and a `(min-width: 1012px)` source swaps in the desktop card. Clients that ignore `<picture>`, such as GitHub's mobile app, now get the phone layout instead of an 840px card
- Larger text:
  - Desktop micro-labels go from 10px to 10.5px.
  - The AWS sample diagrams' node labels go from 8px to 10px, with tighter tracking so "MCP CLIENT" still fits its box, and their subtitles from 9px to 10.5px.
  - On the phone cards, micro-labels go from 10.5px to 11.5px, section labels from 11px to 12px, pills from 10px to 11px, and the hero graph labels from 8.5px to 10.5px.
- The three AWS sample diagrams get 320px phone layouts. Each is the same diagram on a tighter grid (AgentCore's lanes use four 68px boxes), with the title and tags wrapped. On a 390px phone their 10px labels show at 9.6px instead of 7.5px
- The community tool phone cards are drawn at 270px, the width the README shows them at. Before, a 320px card was shrunk to 0.84x, so its 10.5px chips showed at 8.9px
- Contrast fixes:
  - Light-theme header kickers use `#1d4ed8` (2.54:1 before).
  - The hero's location line and the AgentCore diagram's dim labels reach 4.5:1.
  - The footer sits on its own card, since its white text was 1.10:1 on GitHub's light page.
  - svg-forge's validator now reports no text contrast failures (SV021, SV022) on any README image.
- The SageMaker card's quality-gate flash and drift dot play again. Their keyTimes ended at 0.52 and 0.92 instead of 1, so browsers dropped both animations
- The OSS and competitive chips use 10.5px text and wrap onto as many rows as they need. Before, a chip that did not fit was dropped without notice
- Tech stack icon paths are rounded to one decimal: 0.1 units of the 256 viewBox is 0.02px at the drawn 44px. stack.svg goes from 139 KB to 106 KB, and from 50 KB to 34 KB gzipped. A 3x raster of each version differs by a mean of 0.03/255 per channel
- Page height, measured on GitHub's markdown API output laid out at GitHub's column widths (74 images to 71):
  - desktop at a 1280px window: 9,485px to 8,989px
  - phone at a 390px window: 15,331px to 14,249px

## [4.19.0] - 2026-10-24

- Customers are never named on the profile, whatever the portfolio data says: the renderer swaps each customer engagement for a generic label picked by its start month ("Global financial services customer", "Financial market infrastructure customer", "Enterprise customer"; "AWS customer" for a month with no label), on every fresh snapshot and on the cached `data.json`, so no customer name is stored in this repo either. The career rail and the Worked With card wrap the labels to fit on desktop and phone, the rail card grows if a label ever needs a third line, and the three customer logos are removed from `assets/logos`
- The recognition line that used the internal community acronym reads "5x AWS community ambassador"
- `validate-readme.py` fails when a customer engagement carries anything but a generic "... customer" label, or when the internal community acronym appears in the SVG text
- Highlights show public figures that no other card repeats, each counted from the portfolio data: AWS customer engagements, published AWS samples, talks and publications, and the AWS community ambassador count. A figure with no data behind it is left out instead of falling back to a fixed number, and no customer score or metric is drawn
- The footer, desktop and phone, adds "Personal projects and opinions are my own and do not represent Amazon or AWS." to the card and its alt text
- A contribution typed as a talk lands in the Tech Talks panel even without a "Tech Talk:" prefix
- Older changelog entries reworded so they no longer name customers or quote their metrics

## [4.18.1] - 2026-10-24

- The Merge Dependency PRs workflow downloads the Microsoft package config with `wget --max-redirect=0`, so a redirect can no longer downgrade it to HTTP (SonarCloud `githubactions:S6506`)

## [4.18.0] - 2026-10-19

- A third AWS sample card leads the Featured Projects row: AgentCore Harness Agent with Governed MCP Tools (published 2026-10-19, MIT-0). Its diagram shows a default-deny Cedar gate on AgentCore Gateway blocking one MCP call and allowing the next to the 9 tools, `ask_architect` handing the request to the harness with its 3 skills and memory, and a release lane where a version reaches PROD only after an evaluation passes
- The highlights card falls back to 3 published AWS samples when the portfolio data is unavailable; the live count still comes from the portfolio

## [4.17.0] - 2026-10-18

- orrery leads the community cards on the profile, ahead of the six already there
- Re-rendered from live data: the portfolio now lists 20 community tools (orrery, svg-forge, agent-brain and Shared Workflows are new), so COMMUNITY.md and the "See all" count follow

## [4.16.0] - 2026-10-16

- Phone layouts are back, redesigned around the desktop look: `<picture>` picks a 320px card below 600px for 47 of the 72 images, with mono micro-labels, flat bordered tiles and the same motion (blocks fade and rise in order, accents pulse, a shine sweeps each card, the career rail and rating chart draw in)
- The hero keeps its node graph and rotating lines; the profile card shows 2x2 tiles and status pills; worked-with shows the company logos; certifications show the 22 Credly badge images in a grid; the tech stack and AI tools keep their icon marquee and logo tiles; GitHub gets a 20-week heatmap and a language bar
- At a 390px viewport the README's GitHub page is about 16,000px tall instead of the first phone version's 25,700px: merged and open PR lists show the newest 6 and 5 with a "+N more on GitHub" line, labels and metadata are compact, and the AWS sample cards use their desktop diagrams, which read well at phone width
- Long repository names wrap after `/`, `-`, `_` or `.` instead of between letters

## [4.15.0] - 2026-10-14

- Project and tool cards wrap naturally at numeric widths, contact buttons are larger and small text is bigger
- Featured projects and upstream contributions now follow experience; publications and the closing card link to the portfolio
- Upstream PR links use public GitHub search, and the cards say "open PRs" and "repos with merges"
- A certification status card separates active certifications from previously earned ones, and a freshness card shows when each source last refreshed; both fade in line by line; unsupported runtime and model-training claims removed
- GitHub stats and LeetCode cards are drawn from the vendored v1.1.0 / v1.0.1 renderers, so they and the hero and profile badges share one fetch; `--offline` regenerates from the checked-in data
- `scripts/validate-readme.py` replaces the PowerShell/yq validator (`validate-profiles.ps1` now calls it): image references, links, usernames, the configured role, years at AWS from `career.start_date` and the active certification count; `validate-profiles.yml` also runs on pull requests and fails when the committed output differs from a re-render
- The LeetCode badge keeps its last value when a response omits it, and every certification count uses one expiry rule on the UTC date
- The Credly workflow has its own concurrency group, so a queued render can no longer cancel it, and dispatches the renderer after a badge change

## [4.14.1] - 2026-10-14

- Drop ai-code-translator from the dependency-PR merge list in `scripts/merge-dependency-prs.ps1`; the repo (a fork of mckaywrigley/ai-code-translator) is being deleted
- Offline renders keep the full alt text of cards they reuse from the cache (`stack.svg`, `ai-stack.svg`); they wrote the short fallback, so the "README matches the renderer" check failed on every scripts/ PR

## [4.14.0] - 2026-10-14

- Current AWS title is now "ProServe (Cloud Consultant) - DevOps/MLOps" on the hero, the hero alt text, the "worked with" AWS tile and the career timeline, matching `profiles.yml`, the portfolio and the resume
- "Worked with" tiles show up to 3 role lines (the AWS title lost "- DevOps/MLOps" at 2), and no line starts with the hyphen
- Career timeline titles wrap instead of running off the card, and every node drops its org and city by the same amount so the row stays aligned

## [4.13.3] - 2026-10-11

- GitHub stats card on github-stats-card-action v1.1.0: every contribution-calendar level and language swatch now reaches WCAG 3:1 on the card, so quiet days no longer vanish (80 contrast errors to 0)
- LeetCode card on leetcode-card-action v1.0.1: the rating axis labels reach 4.5:1 (were 3.18:1)
- Certifications card on credly-badge-readme-action v1.2.0: the 22 badges are inlined as WebP, so certs.svg drops from about 381 KB to about 121 KB

## [4.13.2] - 2026-10-10

- Highlights card: one tile's label corrected so it no longer overstated what it measured
- Profile badges: the certification pill counts only unexpired industry certifications from the portfolio's expiry dates (Credly keeps expired badges) and names the issuers, so it reads "5x AWS" now that the Terraform Associate expired on 2026-09-10; the Credly count stays as the fallback

## [4.13.1] - 2026-10-10

- Highlights card: a tile with no source data behind it is replaced
- Career rail: one engagement ends Nov 2025, not Dec 2025
- Re-render picks up the portfolio data fixed on 2026-10-10: the new intro line, 48 projects, GeeksforGeeks 500+, and the updated publications list

## [4.13.0] - 2026-09-27

- Alt text carries each card's content: the README and COMMUNITY.md reuse the label every card is rendered with, so screen readers and search read the career steps, customers and titles, highlight numbers, certification names, publications, stack, OSS projects, GitHub and LeetCode numbers and education instead of a bare title
- Community tool cards name their stack and, above 10, their stars in the label and alt text
- The career rail starts at the 2018 BCA and every stop reads the same way: what (degree or role), then where (school or company), then the city ("BCA / DAVV / Indore, India", "MCA / NIT Warangal / Warangal, India", "Cloud Consultant / AWS / Hyderabad, India"); the education card adds the same city and country after the school
- One wording for the current AWS title across the profile, matching the portfolio and resume: "Cloud Consultant (DevOps/MLOps)" on cards and the hero, "Cloud Consultant (DevOps/MLOps), AWS Professional Services" in the hero label and alt text (was "DevOps/MLOps Cloud Consultant", "ProServe (Cloud Consultant) - DevOps/MLOps" and "Cloud Consultant, AWS Professional Services")
- Credit request for reuse: the script header, the generated README comment and a new `AGENTS.md` ask anyone adapting the design, and any AI assistant helping them, to keep the MIT notice and a "Profile design adapted from Sagargupta16" line

## [4.12.2] - 2026-09-26

- Customer engagements on the career rail show the title held there instead of the stack: "DevOps Consultant, AWS" or "Lead DevOps Consultant, AWS", the same titles as the Worked With card

## [4.12.1] - 2026-09-26

- Dropdowns removed. On GitHub a `<details>` block draws a disclosure triangle and a white focus box that no SVG can hide, so projects are back to showing all 8 cards, and community shows its top six plus a "See all 16 community tools" button
- New generated page `COMMUNITY.md`: every community tool card in the same style, with a "Back to profile" button; the render workflow commits it with the README

## [4.12.0] - 2026-09-26

- Projects and community show a first set of cards and a "Show N more" SVG button that opens the rest in place (a `<details>` block whose summary image sits in `<picture>`, so GitHub does not link the image to itself)
- Resume moves into the connect row under the intro: LinkedIn, Resume, Email, Portfolio, GitHub, LeetCode; the separate "Download resume" button is gone
- Worked With uses each employer's real logo (AWS from Wikimedia Commons, Ikarus 3D from its site), stored in `assets/logos` and drawn white so they read as one set
- Project and tool cards use one-line summaries written for the card, so no description ends in "..."; version numbers are gone from the copy, and a tool shows its stars only from 10 up
- Repetition removed: Highlights keeps four headline figures (certifications, merged PRs and LeetCode each have their own card), the Worked With header drops its figures, competitive programming shows the best LeetCode contest rank instead of the badge, and the terminal card is removed
- Section 08 is now Coding Stats; section 03 is Publications, Talks and Recognition; section 04's subtitle no longer repeats section 01's
- Smaller fixes: the Ikarus-3D title matches the portfolio (Software Developer Associate, intern), education reads "CGPA 8.38, First Division with Distinction", the TriNIT podium gets its year, "GET THESE OPEN-SOURCE CARDS", list rows wrap onto a second line instead of cutting a PR title, a single word no longer wraps onto its own line, Kiro loses its placeholder letter, and the footer points to sagargupta.online
- The workflow no longer installs Pillow (nothing downloads images at render time now) and re-renders when a logo changes
- Credly workflow pinned to credly-badge-readme-action v1.1.1, whose card labels drop the word "Badge": the Claude partner badge reads "CLAUDE PARTNER / CLAUDE CODE" instead of "CLAUDE PARTNER / BADGE CLAUDE"

## [4.11.0] - 2026-09-26

- Sections reordered for a reader who scans the top of the page: intro, connect buttons, experience, certifications, publications, projects, tech stack, open source, community, GitHub stats, education, terminal, footer. Certifications move up from last to second, the connect buttons move up under the intro (their own section header is gone), and open source now comes before community
- Publications and education get their own numbered sections instead of sitting inside Experience
- Community shows six cards (the four card actions, skillcheck, claude-skills) and a "See all 16 community tools" button; the other tool cards are still generated
- The terminal card moves from the top to just above the footer

## [4.10.0] - 2026-09-25

- "Get this card" strips under the GitHub stats, LeetCode, open-source and certifications cards. Each is a slim animated SVG linking to the Quick start of the public action that makes that kind of card (github-stats-card-action, leetcode-card-action, oss-contributions-card-action, credly-badge-readme-action), so visitors can add the same card to their own profile. The cards keep their existing links

## [4.9.0] - 2026-09-24

- Worked With card replaces the engagements list: one tile per company with its logo (monogram where no sharp logo exists), the company name and the title held there. The MLOps SME program is no longer listed as an engagement, on the card or on the timeline rail
- Publications, talks and recognition are split into four panels: AWS samples, publications, tech talks, recognition
- Credly badges in two groups: 6 industry certifications and 16 learning and partner badges (the Claude partner badge included), up to 8 per row
- Badges are downscaled to twice their drawn size before inlining (Pillow in the workflow): certs.svg 728 KB to about 310 KB
- Credly sync fixed: its commit step waited for an output the action never sets, so it had never committed. It now commits on git diff, and the parser reads either heading format the updater writes

## [4.8.0] - 2026-09-24

- The whole README is now generated by `scripts/render-svgs.py` as a sequence of SVGs: no plain Markdown text is left, so every section renders at the same scale on desktop and phones
  - New cards: `intro.svg`, `engagements.svg`, `publications.svg`, `education.svg`, `oss.svg` (merged count, projects, their combined stars), `oss-merged.svg`, `oss-review.svg`, `competitive.svg` (GeeksforGeeks, HackerRank, Kick Start, contest podiums), one `project-*.svg` per featured project, one `tool-*.svg` per community project with live stars, `connect-*.svg` buttons, `cta-*.svg` buttons and `profile-badges.svg`
  - Cards sit side by side as linked images instead of tables, so GitHub draws no grid lines
  - `certs.svg` now shows all Credly badges, grouped into industry, professional and learning
  - Profile views are read daily from the komarev counter and shown as a pill; a 1px copy of the counter keeps visits counted
- Credly: the badge block moved to `assets/credly-badges.md`, a data file the Credly workflow now writes (`readme-path`), and the SVG is drawn from it
- Removed: the typing-speed section, the detailed GitHub metrics section, the Holopin image (658 KB, too heavy to embed), and the shields.io badges
- Retired `update-star-badges.yml` and its script: stars and followers now come from the GitHub API on each render
- Contribution snake recolored to the blue palette used everywhere else

## [4.7.0] - 2026-09-24

- The portfolio (brand/portfolio-react `data/*.json`) is now the single source of truth for the parts of this README that change: the daily render reads it from the portfolio's main branch
  - Career timeline engagements and the engagement list: client, dates and stack from the AWS entry's projects
  - Publications, talks and recognition from `internal_contributions` and `internal_achievements`, with AWS sample links matched to the portfolio's aws-samples projects
  - Highlights: published AWS samples, ambassador count and merged contributions
  - Terminal hero: the published samples list
- Open-source tables generated from `open_source_contributions`, with every open PR re-checked live on each run: a PR that merges moves to the merged table and the under-review count follows, even before the portfolio is updated
- Generated regions sit between `<!-- ENGAGEMENTS -->`, `<!-- PUBLICATIONS -->`, `<!-- OSS-MERGED -->` and `<!-- OSS-REVIEW -->` markers; edit the portfolio, not these blocks

## [4.6.0] - 2026-09-24

- The README is now fully self-hosted: every third-party widget is replaced by an SVG rendered by `scripts/render-svgs.py`
  - `hero.svg` replaces the capsule-render wave header and the typing banner: name, rotating taglines, a live status pill and an animated architecture constellation
  - `github.svg` replaces streak-stats, github-readme-stats and top-langs: last-year contributions, commits, PRs, stars, followers, an animated contribution calendar, current and longest streak, and top languages. Data comes from the GitHub GraphQL API with the workflow's GITHUB_TOKEN
  - `leetcode.svg` replaces the leetcard widget: the full contest rating history drawn as an animated line with the peak marked, plus badge, percentile and solved counts by difficulty
  - `certs.svg` shows the industry certifications from the Credly block as floating badges; the full workflow-owned Credly block now sits in a collapsed section below it
  - `ai-stack.svg` replaces the AI shields badges: Claude Code, Kiro, Codex, Amazon Q, Amazon Bedrock, MCP, GitHub Copilot, Cursor, Gemini, ChatGPT
  - `footer.svg` replaces the footer heading, typing banner and capsule wave
- Career timeline reworked: the top rail ends on the full-time DevOps/MLOps Cloud Consultant role at AWS Hyderabad, which expands into its customer engagements and the MLOps SME program
- Client metrics removed (accounts onboarded, setup time, control counts)
- SageMaker Image Classification MLOps sample dated 2026 (repository created 2026-07-29), not 2025

## [4.5.0] - 2026-09-24

- Custom animated SVGs, self-hosted in `assets/svg/` and generated by `scripts/render-svgs.py` (stdlib only), re-rendered daily by the new `render-svgs.yml` workflow:
  - Terminal hero under the intro: whoami, the two published AWS samples, and a live LeetCode line (badge, rating, percentile, contests, solved)
  - Two animated architecture cards at the top of Featured Projects, one per AWS sample, matching the portfolio's cover scenes
  - Section headers with dark and light variants for the seven main sections, replacing the emoji `##` headings
  - Scrolling tech-stack strip (two rows, 44 icons inlined from skillicons.dev) replacing the five static icon rows
  - Divider pulse replacing `divider.gif` in all six places
- Experience section, new and first: an animated career timeline (NIT Warangal 2021 to the current engagement in 2026), a highlights card (AWS samples, merged-contribution and certification counts read from this README, live LeetCode badge), collapsible engagement details, publications and talks, and education. Every figure is taken from the resume and portfolio data
- Intro rewritten in the portfolio's own words; competitive programming line now adds GeeksforGeeks, HackerRank, Google Kick Start and hackathon podiums; portfolio link count corrected 28+ -> 45 projects
- LeetCode stats corrected to the live profile: Knight -> Guardian, peak 2025 -> 2166, Top 3% -> Top 2% (live topPercentage 1.11%), in the typing banner, the badge and the Competitive Programming line

## [4.4.8] - 2026-09-23

- Featured Projects: added both published AWS samples as the top two rows. aws-samples/sample-aws-terraform-org-governance (published 2026-09-23; 6 policy types and 15 delegated-admin services counted from the Terraform) and aws-samples/sample-sagemaker-image-classification-mlops, which the README had never listed (13 modules, counted from the live tree)

## [4.4.7] - 2026-09-14

- hashicorp/terraform-provider-aws #48389 dropped from Under Review: closed unmerged 2026-09-08. Count corrected 11 -> 10, and the bedrockagentcore additional_params clause removed from the row description
- Audited every Under Review row and all 25 portfolio contribution entries against live GitHub state: #48389 was the only stale one, the other 10 open PRs and 12 merged results all verified accurate

## [4.4.6] - 2026-09-04

- LeetCode peak rating corrected 2007 -> 2025 (beaten at Weekly Contest 515; 2007 is now the second-best result). Badge, alt text, and the Competitive Programming line all updated
- LeetCode percentile 5% -> 3% (live topPercentage 2.3%) in the typing animation and the stats line; problems solved 1200+ -> 1300+ (live 1301); contests 100+ -> 105+
- modelcontextprotocol/servers #4470 dropped from Under Review: closed 2026-09-03 as superseded by upstream #4658, which shipped the same git_log schema fix. Count corrected 12 -> 11; summary repo list updated (modelcontextprotocol out, terraform-aws-modules in)
- claude-skills description corrected: 16 plugins, not 18. Dropped the agent/hook/command sub-counts, which were all wrong and go stale on every plugin change
- Audited and left unchanged: 11 merged PRs all verified still merged, deploy-guide's 37 guides / 12 platforms / 14 frameworks / 6 databases confirmed against the repo, LeetCode Predictor's 244K+ training records confirmed, 6 industry certs matches the Credly block, Experience 2+ Years matches career.start_date 2024-08

## [4.4.5] - 2026-09-01

- expressjs/multer #1426 merged 2026-08-29: moved from Under Review to the merged-PR table (maxCount no longer consumed by fileFilter-skipped files)
- Under Review count corrected 13 -> 12; summary repo list updated (multer out, le-git-graph in)

## [4.4.4] - 2026-08-13

- aws-ia/terraform-aws-vpc v4.8.0 added to the merged table: root-caused the Cloud WAN attachment-replacement bug, fix co-authored in commit 489899c7 (merged via #184)
- Under Review table synced to live state: dropped awslabs/mcp #4076 (auto-closed as stale 2026-08-05), added expressjs/multer #1426 and aws-ia/terraform-aws-bedrock #172; count corrected 12 -> 13

## [4.4.3] - 2026-07-13

- axios/axios #11059 merged 2026-07-13: added to merged-PR table as top row (synthesize AxiosError message from AggregateError on dual-stack connection failures; 109K-star project)

## [4.4.2] - 2026-07-09

- lucide-icons/lucide #4512 merged 2026-07-09: added to merged-PR table (8th upstream merge; Vue Icon kebab-case icon-node prop fix)

## [4.4.1] - 2026-07-09

- awslabs/agent-plugins #212 merged 2026-07-08: moved from Under Review to the merged-PR table (7th upstream merge)
- Under Review count updated to 12 (all 12 live-verified open on 2026-07-09)

## [4.4.0] - 2026-07-06

- Restructure: Featured Projects now leads (was below OSS); Open Source demoted to a compact section at the bottom
- Featured Projects: add Kalchar (production client site, kalchar.co.in) at top and Portfolio (portfolio-react); reorder to lead with live products (Kalchar, Ledger Sync, GitScope, Portfolio)
- Community Projects renamed to "Community & Developer Tools" with a one-line positioning intro; sits between Featured Projects and Open Source
- Open Source: merged-PR table kept visible; Under Review + community impact collapsed into a details block
- deploy-guide row updated to 37 guides (12 platforms, 14 frameworks, 6 databases) after v1.1.0

## [4.3.0] - 2026-07-05

- Under Review table refreshed against live PR state: drop anthropics/skills #940 (closed unmerged 2026-07-04, superseded by upstream restructure), add 3 new PRs from 2026-07-04 (awslabs/agent-plugins #212, modelcontextprotocol/servers #4470, awslabs/mcp #4076), expand terraform-provider-aws row to all 5 open PRs
- LeetCode Predictor: 121K+ -> 244K+ contest records per canonical FACTS.md; drop stale MAE figure
- Resume download link fixed to canonical releases/latest/download/resume.pdf form
- Strip en/em dashes from prose and Credly badge names; update-credly-badges.py now normalizes dashes so weekly regeneration cannot reintroduce them

## [4.2.0] - 2026-07-04

- Drop hardcoded star counts from OSS contribution tables (repo names age better; counts drifted)
- Group MCP/agent tooling in Community Projects: move SelfHub up from Featured Projects
- Add "AI Agents & MCP" line to the hero typing animation
- Remove retired AWS Knowledge: Architecting badge; update-credly-badges.py now skips any badge with "Retired" in its name so regeneration cannot reintroduce it
- update-star-badges.py: fail loudly if badge regexes stop matching, so stale counts cannot linger silently
- Remove duplicate resume artifacts (root sagar_resume.pdf, resume/ directory, resume-sync.yml); the latex-resume release link is the single source of truth
- Remove stale "updated ..." HTML comment at README bottom (one-off leftover, nothing regenerates it)

## [4.1.0] - 2026-06-11

Credibility and first-impression pass, informed by hiring research (Ladders eye-tracking, Schweitzer trust studies): no claim may exceed live data, strongest proof in the first screen.

- Fix inflated LeetCode claim in 3 places: "2000+ Contest Rating" -> "Knight | Peak 2007" / "Top 5%" (live rating is ~1880; peak 2007.04, top 5.07%)
- Fix cert badge "AWS | 6 Industry Certs" -> "Certified | 6x AWS/Terraform" (5 AWS + 1 HashiCorp; matches resume wording)
- Move Open Source Contributions section above Featured Projects (strongest hire signal was 40% down a 10,000px page)
- Drop stale "Under Review" entries that were closed unmerged (aws-cdk #37601/#37602, python-sdk #2446 closed as duplicate)
- Fix LeetCode Predictor description: "LSTM-based, 85%+ accuracy, MAE < 15" -> "Dense-NN, 121K+ records, test MAE 7.84" (matches repo README)
- Remove flaky shields.io dynamic followers/stars hero badges (intermittent "UNABLE TO SELECT NEXT GITHUB TOKEN FROM POOL" render)
- Add dark/light `<picture>` variants to both typing SVGs (pale-aqua text was near-invisible in light mode)
- Trim overlapping stats widgets: remove trophies row and activity graph (streak + rank cards + leetcard remain)
- Unify AI-tools badge row to for-the-badge style
- metrics.yml: copy `/metrics_renders` output into `metrics/` before commit -- every generate step uses `output_action: none`, so the commit step had found nothing to commit since 2026-02-07 (section frozen at "Last updated 5 Feb 2026")
- refresh-gists.yml: fall back to PERSONAL_ACCESS_TOKEN when GIST_TOKEN is unset (5 consecutive weekly failures since 2026-05-10 with empty GH_TOKEN)
- profiles.yml: career.start_date corrected to 2024-08 (FTE start per resume)

## [4.0.3] - 2026-04-25

- Actually fix Credly badges rendering vertically on GitHub profile page -- root cause was GitHub's `js-gh-image-fallback` class forcing `display:block` on any `<img>` directly inside an `<a>`. Solution: wrap each `<img>` in a `<picture>` element, which bypasses the sanitizer class entirely and renders via GitHub's `<themed-picture data-catalyst-inline="true">` wrapper. Verified via GitHub's markdown API before pushing.

## [4.0.2] - 2026-04-25

- Attempt to fix Credly badges rendering vertically -- emitted all anchors on a single line inside `<p align="center">`. Did not work; GitHub still forced block layout via the `js-gh-image-fallback` class on sanitized images.

## [4.0.1] - 2026-04-25

- Fix Credly badges rendering vertically on GitHub profile page -- switch from `<div align="center">` + `&nbsp;` to `<p align="center">` with newline-separated anchors (updater script + README regenerated)

## [4.0.0] - 2026-04-05

- Replace resume-versioning workflow with `resume-sync.yml` (auto-syncs from latex-resume releases weekly)
- Remove `resume/upload/` mechanism and old `resume-versioning.yml` workflow
- Localize divider GIF to `assets/divider.gif` (was external GitHub user-upload URL)
- Add dark/light mode `<picture>` blocks for all stats widgets (trophies, streak, stats, langs, activity graph)
- Convert metrics SVG references from absolute GitHub URLs to relative paths
- Extend `validate-profiles.ps1` with role title, experience years, and certification count checks
- Remove closed step-functions#79 from Under Review section
- Update LICENSE year to 2022-2026
- Add CLAUDE.md for Claude Code guidance

## [3.3.0] - 2026-03-28

- Add GitScope Chrome extension to featured projects table

## [3.2.1] - 2026-03-25

- Add cloudposse/terraform-aws-tfstate-backend #197 to Merged PRs
- Add terraform-aws-dynamodb-table #117, step-functions #79, Bedrock #172 to Under Review
- Replace em dashes with hyphens for consistency

## [3.2.0] - 2026-03-23

- Remove unnecessary config files (.editorconfig, .dockerignore, .nvmrc, .prettierrc, .python-version, SECURITY.md)
- Remove .github/CODEOWNERS, FUNDING.yml, PR template (solo repo)
- Remove notes/ directory (30 study notes) and journal.md
- Add Community Impact section (Forem selfhost contribution)
- Move airflow #63109 to Merged PRs
- Rewrite CHANGELOG with proper versioning

## [3.1.0] - 2026-03-17

- Update Open Source section: Feast #6081 moved to Merged
- Add Terraform provider-aws #46867 and tokemon #13 to Under Review
- Add portfolio screenshot for awesome-dev-portfolios submission
- Point resume download badge to latex-resume GitHub Release

## [3.0.0] - 2026-03-06

- Major redesign: replace "Recent Activity" with Open Source Contributions section (Merged + Under Review tables)
- Switch to working GitHub trophy/stats widget instances
- Update role to "ProServe (Cloud Consultant) - DevOps/MLOps" at AWS
- Add Ledger Sync live demo link to featured projects
- Release resume v1.0.4 and v1.0.5

## [2.4.0] - 2025-10-04

- Introduce `profiles.yml` as single source of truth for all usernames and URLs
- Add `validate-profiles.yml` workflow (consistency checks on push)
- Add `snake.yml` workflow (contribution graph animation)
- Major README layout overhaul: reorganize sections, update tech stack visuals, enhance certifications presentation

## [2.3.0] - 2026-02-24

- Implement automated Credly badge updates via `update-credly-badges.yml`
- Custom Python script fetches badges from Credly API, categorizes into Industry/Professional/Knowledge
- Harden all workflows with error handling
- Add `validate-profiles.yml` CI for README accuracy
- Add MIT License
- Add resume PDF and resume-versioning workflow

## [2.2.0] - 2025-08-23

- Add GitHub Metrics section with 30+ auto-generated SVGs
- Create `metrics.yml` workflow (runs every 2 days)
- Metrics include: languages, achievements, calendar, habits, LeetCode performance

## [2.1.0] - 2025-08-08

- Add resume versioning system with GitHub Actions
- `resume-versioning.yml` auto-detects version bump from commit messages
- Creates versioned PDFs in resume/versions/

## [2.0.0] - 2025-07-25

- Major overhaul: add automation infrastructure
- Add Credly badge integration (pemtajo/badge-readme)
- Add `merge-dependency-prs.yml` workflow for batch Renovate PR merging
- Refactor README: update personal intro, enhance projects, reorganize skills
- Update role, remove phone number from contact info
- Implement semantic versioning for resume (v1.0.0)

## [1.1.0] - 2024-12-17

- Add 30 technical study notes (algorithms, AWS, Docker, FastAPI, Go, K8s, ML, Python, React, Terraform, etc.)

## [1.0.1] - 2024-03-01

- Add MonkeyType typing speed stats workflow (daily SVG generation on `monkeytype-readme` branch)

## [1.0.0] - 2022-05-31

- Initial profile README creation
- Tech stack badges (skillicons.dev)
- GitHub stats widgets (streak, trophies, activity graph)
- Featured projects and social links
- LeetCode stats card
