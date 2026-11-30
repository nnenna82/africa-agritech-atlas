# Africa AgriTech Atlas

A living, searchable map of agricultural and infrastructure technology across all 54 African countries. Visitors learn who is building, who funds, who regulates, where countries lead or lag and why, and leave knowing **a real problem** and **who to talk to** about it.

Owner: Nnenna Madueke (solo project, MIT AI Builder Space). Plain-language explanations please: the owner is not a professional developer.

## Read these first

| File | What it is |
| --- | --- |
| `docs/01-product-spec.md` | What the site does, page by page |
| `docs/02-build-plan.md` | The phases and what "done" means for each |
| `docs/03-data-model.md` | Tables, fields and how they link |
| `docs/04-design-system.md` | Colors, fonts, components, map rules |
| `docs/05-score-method.md` | How countries are placed into five color groups |
| `docs/06-feedback-log.md` | What testers asked for, and what changed |
| `docs/07-user-test.md` | The 5-person Phase 2 test: tasks and results sheet |
| `docs/08-scheduled-updates.md` | The daily news and monthly freshness prompts, and how they write safely |
| `docs/09-owner-login.md` | How the owner logs in to /admin (email + password) |
| `docs/10-chat.md` | Ask the Atlas chat: limits, costs, how to switch it on |
| `prompts/` | Copy-paste prompts for each phase |
| `data/` | All Atlas content as JSON, one file per table |
| `supabase/schema.sql` | Starting database schema with access rules |
| `prototype/` | The working Cowork prototype (reference only) |
| `screenshots/` | How each page looks in the prototype |

## Tech stack

- **Next.js** (App Router, TypeScript) hosted on **Vercel**, deployed from GitHub
- **Supabase** for the database and, in Phase 3, the owner's login
- **Map:** `d3-geo` + `topojson-client` + `world-atlas` (Natural Earth outlines, public domain). Draw the 54 countries; show Western Sahara in grey, not clickable; add dots for Cabo Verde, São Tomé and Príncipe, Comoros, Mauritius and Seychelles if they are missing at that resolution
- No AI calls inside the app until Phase 5

## Rules

1. **Keys never go in code or chat.** Put them in `.env.local`, make sure `.env*` is in `.gitignore`, and use Vercel's environment variables for the live site.
2. **Commit before big changes, and commit when something works.** Push to GitHub at the end of every session.
3. **Ask before deleting files or data.**
4. **Data rules**
   - Every record keeps a source link and a `last_verified` date. Never invent or estimate data to fill a gap: show "Not enough data" instead.
   - People: public professional information only (name, role, organization, public links). Never store personal emails or phone numbers.
   - Records with `needs_review: true` stay visible but show a small "being checked" note.
   - News summaries are written in our own words and always link to the original article.
5. **Scores are shown as color groups, never as numbers.** Five groups, from Early stage to Leading, compared with other African countries (see `docs/05-score-method.md`). Underlying indicators (yields, electricity access) may show real values.
6. **Visitors can only read.** Only the owner can add, approve or delete records. Visitor suggestions go into a `suggestions` table with status `pending` (Phase 3).
7. **Every page must work on a phone** (about 400px wide), in light and dark mode, with keyboard focus visible.
8. Write copy in plain words, short sentences, no jargon without an explanation.

## Version 1 scope (Phases 0–2)

Home with clickable Africa map and Crop Journeys band · Africa → region → country pages with breadcrumbs and color groups · Gap map · People directory · The bar (I am a · Region → Country · Interested in) with "For you" and interest panels · News page with latest stories on Home.

Out of scope for v1: startups and funders directory, regulation tracker, Global page and the suggestion form (Phase 3); chat, downloads and accounts (Phase 5).

## How we work each session

The owner wants to be hands-off. Claude builds, tests and ships on its own, and only stops to ask when it must.

1. Start fresh. Read this file and the build plan.
2. Build the whole phase (or the whole task asked for), one feature at a time, without waiting for approval between features.
3. Test everything yourself before calling it done: phone width (about 400px), light and dark mode, keyboard focus, and the live site after each deploy.
4. Commit when something works and push as you go. Pushing to `main` updates the live site.
5. **Only stop and ask the owner** before deleting files or data, or when something involves keys, passwords or money (accounts, paid plans, spending limits). Never ask for keys in chat.
6. At the end, report back in plain words: what was built, anything blocked, and exactly what to check on a phone.
7. Before ending: update the **Progress** section below.

## Progress

- [x] Phase 0: Set up (skeleton site live on Vercel)
- [x] Phase 1: Data in Supabase, Home map, Africa → region → country pages (live site reads from Supabase since 23 Nov)
- [x] Phase 2: Gap map, People, the bar, For you and interest panels, Crop Journeys band, News (built 23 Nov; the owner chose to skip the 5-person test for now, `docs/07-user-test.md` is ready if wanted later)
- [ ] Phase 3: Startups and funders, Regulation, Global page, suggestions with approval (all built 23 Nov; owner logged in and rejected a test suggestion on 24 Nov; still to do: approve one real suggestion from someone else and see it appear)
- [ ] Phase 4: Launch checks, README, scheduled updates (all done 23 Nov; "done" once the owner shares the link with first real users)
- [ ] Phase 5: Chat, downloads, accounts, more deep dives (built 24 Nov: Learn page with saved progress, PDF downloads, chat built but off until keys are added, 10 deep dives waiting for approval on /admin)

Notes from the last session (23 Nov 2026): **Data is now in Supabase.** Project `africa-agritech-atlas`, ref `jaexggkukamqyhxtbwlw` (URL `https://jaexggkukamqyhxtbwlw.supabase.co`, not a secret). Ran `supabase/schema.sql`, `seed-1.sql`, `seed-2.sql` through the Management API SQL endpoint (`POST https://api.supabase.com/v1/projects/jaexggkukamqyhxtbwlw/database/query`). Row counts match `data/README.md` exactly (54 / 139 / 76 / 54 / 70 / 68 / 24 / 20 / 1, suggestions 0). The cloud credential for `api.supabase.com` works for this project, but cannot list projects or read API keys, so always use the ref above.

Added `grant` lines at the end of `schema.sql`: new Supabase projects no longer give the visitor role (`anon`) table access by default, so without them visitors got "permission denied". Tested as `anon`: can read all content tables; cannot insert, update or delete; cannot read suggestions; can only add a suggestion with status `pending`. `OWNER_EMAIL` in the policies is still a placeholder (fill in during Phase 3 when login is added).

**Live site confirmed on Supabase (23 Nov):** Vercel already had `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` set for all environments; after the owner redeployed, `/`, `/africa` and `/country/NGA` show `data-source="supabase"`. Checked `/`, `/africa`, `/countries`, `/country/KEN` at 400px in light and dark: all load, no page errors, no sideways scroll. Next session: start Phase 2.

Vercel deploys from `main`: work on the session branch, then fast-forward `main` to publish.

**Phase 2 built (23 Nov, second session):** the bar (`components/BarControls.tsx`, choices saved in the browser via `lib/bar.ts`, key `atlas_bar`), `/gaps`, `/people`, `/news`, For you + interest panels + latest 3 news on Home (`components/HomePanels.tsx`), "My interest" map colors and region fading on the Home map, Crop Journeys gold menu button, band on Home and crop cards on country pages. Crop Journeys is served from `public/crop-journeys.html` (a copy of `prototype/crop-journeys.html` with a doctype, viewport and a "Back to the Atlas" link) so visitors do not need a Claude login. Role, segment and crop lists live in `lib/chain.ts`. The bar's Interested in is the same as the Gap map's "Part of the chain" filter; News keeps its own segment filter (spec). Tested at 400px and 1280px, light and dark, keyboard focus: no page errors, no sideways scroll.

Data notes: only 18 of 68 gaps have `evidence_source`, `opportunity` and `who_is_working`; the other 50 name their source inside the evidence text. Startups, Organizations, Regulation, Global and Learn pages are not in the menu yet (Phase 3). Next: run the 5-person test, log results as Round 3 in `docs/06-feedback-log.md`, then tick Phase 2.

**Phase 3 built (23 Nov, third session):** `/startups` (with funders and funding climate), `/organizations`, `/regulation` (newest first), `/global` (Africa's median is computed from `countries.json`; comparison countries and the four key figures come from the prototype's `GLOBAL` block, now in `lib/global.ts`), `/suggest` and a "Suggest an addition or correction" box at the end of list and country pages, and `/admin` (not in the menu, hidden from search engines).

Owner login and approvals: `supabase/phase3.sql` (already run on the live database) adds a private `owners` table, `is_owner()` and `review_suggestion()`. All "owner write" rules now use `is_owner()` instead of the OWNER_EMAIL placeholder. The owner's email is in the `owners` table only, never in the code (the owner agreed to this on 23 Nov). Approving copies the record into its table (an addition gets a new id ending in `-s<number>`; a correction changes only the filled-in fields and adds the new source link), sets `last_verified` to today, then `app/admin/actions.ts` refreshes the site's cache (tag `atlas`) after checking the owner's login. Tested in SQL inside a rolled-back transaction: visitors can only add pending suggestions with an http(s) link; strangers who log in see nothing and cannot edit; only the owner can approve.

**Owner action needed (Supabase dashboard, cannot be done from Claude's connection):** Authentication → URL Configuration: set Site URL to `https://africa-agritech-atlas.vercel.app` and add `https://africa-agritech-atlas.vercel.app/**` to Redirect URLs. Without this the login email link may point to localhost. Supabase's built-in email sender allows only a few emails per hour, which is fine for one owner.

**Phase 4 (23 Nov, fourth session):** Safety check passed. RLS is on for all 11 tables. Tested on the live site with the public key: visitors can read the 9 content tables; reading suggestions or owners, writing, deleting, and calling review functions are all refused; inserting a suggestion works only as pending. Only the publishable key is in the site's JavaScript; no secret keys in the code or the full git history. Supabase security advisor: the remaining notes are intended (owners has no policies so nobody can read it; is_owner/review_suggestion are callable by logged-in users but only act for the owner). `is_owner()` is no longer callable by logged-out visitors. Added safety headers (`next.config.ts`), `robots.txt` (blocks /admin), `sitemap.xml`, link-preview image (`public/og.png`). Full sweep of every page (incl. all 54 countries) at 400px in light and dark in a fresh browser, with axe accessibility checks: fixed the small header logo tap target, small "Read at" news links, and un-underlined links on /countries. README written with screenshots in `docs/images/`.

Scheduled updates: `supabase/phase4.sql` (run on the live database) adds `add_news(jsonb)` and `flag_for_review(table, id, note)`, callable only by the admin connection, not by visitors or logged-in users. Prompts are in `docs/08-scheduled-updates.md`. The monthly check never edits records: it flags them and sends correction suggestions to /admin.

Test data: suggestion 16 ("TEST from Claude: please reject") is left pending for the owner to try /admin; suggestion 18 (a second test) is already rejected. The owner had not logged in to /admin yet on 23 Nov.

**Scheduled updates are on (23 Nov):** two Claude Code cloud scheduled tasks, each starting a fresh session in this environment (which has the api.supabase.com connection): "Atlas daily news round-up" (`trig_01LQ3BYGRpcEgcDP1CCHvp92`, daily 06:40 UTC) and "Atlas monthly freshness check" (`trig_01Gc8KhA8vEt5uQ92WwCXgFK`, 1st of the month 03:17 UTC). Both follow `docs/08-scheduled-updates.md`, so edit that file to change what they do. First daily run tested on 23 Nov: added 3 stories (FMO/Seed Co, AfDB/Sterling Bank, Sierra Leone AgriConnect). Next: owner logs in to /admin, rejects test suggestion 16, shares the link. Then Phase 5.

**Owner login fix (23 Nov):** the owner's email provider's security scanner (Microsoft IP addresses, seen in auth.sessions) opened the one-time login links first, so the owner saw "Email link is invalid or has expired". /admin now logs in with the emailed code (`verifyOtp` with the code), or with a link to `/admin?token_hash=…` that only logs in when the owner presses "Log in". `components/AuthRedirect.tsx` forwards login links that land on other pages to /admin. Needs the Magic Link email template change described in `docs/09-owner-login.md` (owner does it in the Supabase dashboard).

**24 Nov:** the owner logged in to /admin (through an emailed link opened before the scanner reached it) and rejected test suggestion 16 from the page; confirmed in the database (both test suggestions now rejected, none pending). The Magic Link email template change in `docs/09-owner-login.md` is still recommended so future logins use a code.

**Owner password login (24 Nov):** Supabase's free plan locks the email templates unless custom SMTP is set up, so the code-in-email plan was dropped. The owner chose a password instead: /admin now logs in with email + password (`signInWithPassword`); the emailed link stays as a backup ("No password yet? Email me a login link"); a "Set or change your password" box (`updateUser`) shows once the owner is logged in. The owner sets the password themselves; Claude never sees it. See `docs/09-owner-login.md`.

**Phase 5 (24 Nov, fifth session):** owner decisions: chat with hard limits; learning progress saved in the browser (no accounts); 10 deep dives chosen by Claude, sent to /admin for approval.
- `/learn`: 12-week roadmap with tick boxes (localStorage key `atlas_learn`), how groups work, known weak spots (CAADP count computed from data), glossary. In the menu.
- Downloads: "Download profile as PDF" on country pages and "Download this journey as PDF" in Crop Journeys (print layout in `globals.css` `@media print`; Crop Journeys builds a full write-up of the chosen crop).
- Chat `/ask` + `/api/ask` (see `docs/10-chat.md`): Anthropic SDK with `PARLEY_BASE_URL`, model `claude-opus-5-5` at low effort, server-side refusal fallback (retries without it if the gateway rejects it), answers only from Atlas records found by word matching (`lib/ask.ts`). Hard caps in Supabase (`supabase/phase5.sql`): daily/monthly spend from real token costs, 10 questions per visitor per day, saved answers for a week. Hidden until `PARLEY_API_KEY` and `SUPABASE_SECRET_KEY` are set in Vercel. Tested locally against a stand-in server (limits, cost, saved answers, fallback retry); never tested against real Parley yet.
- Deep dives: researched Uganda, Senegal, Zambia, Malawi, Mozambique, Zimbabwe, DR Congo, Cameroon, Tunisia, Burkina Faso. The research agents could not open web pages (network blocked) and ran out of web searches, so every record was confirmed from search results only and Burkina Faso and DR Congo are thin. 219 suggestions are pending on /admin (note "Deep dive: <Country> …"), 22 organizations without a source link were left out, and 3 dates without a source were removed. /admin now has a Group filter and "Approve all in <country>"; approving the country summary (record_type `countries`, owner only) marks the country as a deep dive.

**Source check of the deep dives (30 Nov):** the owner turned the cloud environment's network access to Full, and five checker agents opened all 219 source links. Each pending suggestion's note now ends with `[Source check 30 Nov 2026: VERDICT: reason]`, shown as a colored line on /admin. Results: 86 SUPPORTED, 75 PARTLY, 55 UNREACHABLE (bot checks, dead links, certificate errors), 3 NOT SUPPORTED (#38 Agrix Tech founder, #159 Tunisia dam bulletins, #199 Uganda irrigation policy link). Country summaries are never marked SUPPORTED (their sources back only part of them). "Approve the N confirmed in <country>" on /admin only publishes SUPPORTED items. Known wrong facts to fix before approving include #85 (Agro-Sol is running again), #98 (PEDSA II 2022-2030), #149 (rice contract signed with CIRIZ, not SAED), #139 (ISRA seed figure), #162 (silos by 2027), #180/#200 (article from 2026). Nothing approved yet. The owner may set network access back to its previous level.
