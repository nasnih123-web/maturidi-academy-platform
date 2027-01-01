<div align="center">

# Maturidi Academy — Platform Copy

### A diverged working copy kept only until its fixes are selectively ported to the main repository

**This is not the product, not the canonical source, and no longer a mirror.**

[فارسی](README.fa.md) · **English**

</div>

> ## ⚠️ Status: diverged working copy — do not deploy from this repository
>
> This repository is **not** the canonical source for Maturidi Academy, and it is **no longer a mirror** of it.
>
> The two histories diverged on **23 November 2026**, and both sides now contain work the other does not have.
>
> For development, deployment, and contributions, use the main repository only:
>
> **[nasnih123-web/maturidi-academy](https://github.com/nasnih123-web/maturidi-academy)**
>
> This copy is kept only until its fixes have been selectively ported and verified in the main repository, after which it will be archived.
>
> **Do not deploy, release, or build officially from this repository. Do not start new work here.**

Clone the main repository, not this copy:

```bash
git clone https://github.com/nasnih123-web/maturidi-academy.git
```

This README is a status and reconciliation document. It is intentionally not a product guide and not an installation guide. Product, development, and deployment documentation belong in the main repository.

---

## Contents

- [Why this copy still exists](#why-this-copy-still-exists)
- [Divergence between the two repositories](#divergence-between-the-two-repositories)
- [What this copy contains](#what-this-copy-contains)
- [The five applications](#the-five-applications)
- [Shared packages](#shared-packages)
- [Infrastructure](#infrastructure)
- [Documentation](#documentation)
- [Tools, tests, and continuous integration](#tools-tests-and-continuous-integration)
- [Unique work in this copy: 15 merged fix pull requests](#unique-work-in-this-copy-15-merged-fix-pull-requests)
- [Open dependency pull requests](#open-dependency-pull-requests)
- [Synchronisation rules](#synchronisation-rules)
- [Selective porting, then archival](#selective-porting-then-archival)
- [Status of each part](#status-of-each-part)
- [Known issues, limitations, and unknowns](#known-issues-limitations-and-unknowns)
- [Licence](#licence)
- [Last review](#last-review)

---

## Why this copy still exists

This repository was created on GitHub on 25 November 2026 as a working copy of the Maturidi Academy codebase. The initial copy point in the imported history was the merge of main-repository pull request #205, covering the Quran children section:

```text
6a2edbd
```

On 26–27 November 2026, fifteen fix pull requests were merged into this copy. Those fixes were never ported back to the main repository. Deleting or archiving this repository now would put that work out of reach, so the copy is retained as a read-only record until every fix has either been selectively ported and verified in the main repository or explicitly dropped.

Three consequences follow from that role:

1. **Nothing here is current product state.** The head of this copy is frozen at 27 November 2026. The main repository continued into December 2026 without this copy.
2. **Nothing here affects the live site.** Merges in this copy do not, and never did, change the deployed product.
3. **Nothing new belongs here.** New features and new fixes are made in the main repository. The only expected changes in this copy are README status updates during porting and the eventual archival.

Repository facts, as reviewed on 1 January 2027:

- Full name: `nasnih123-web/maturidi-academy-platform`
- Visibility: public
- Fork: no
- Default branch: `main`
- Created: 25 November 2026
- Stars: 0
- Forks: 0
- Archived: no
- Licence file: none

---

## Divergence between the two repositories

| Item | This platform copy | Main repository |
|---|---|---|
| Repository | `nasnih123-web/maturidi-academy-platform` | [`nasnih123-web/maturidi-academy`](https://github.com/nasnih123-web/maturidi-academy) |
| Role | Diverged working copy | Canonical source |
| `main` head | `9e1690c70993bf0f42fb61496e0ebf293a27e296` | `ba8aa752` |
| Head date | 27 November 2026 | 16 December 2026 |
| Unique commits | 45 unique commits | 2 unique December commits |
| Unique pull requests | 15 merged fix pull requests, not ported | December mushaf work, absent here |
| Deploy from here | **No — forbidden** | Yes |
| New work | **None** | All development |
| Eventual fate | Archive after selective porting | Continues as the product repository |

### Divergence details

- The two histories are recorded as diverging on **23 November 2026**. Because this repository itself was created on GitHub on 25 November 2026, that divergence is in the imported histories, not in activity on GitHub.
- The two heads differ in **76 files**: 60 files differ on both sides, 10 files exist only in this copy, and 6 files exist only in the main repository.
- The working tree of this copy contains **6,970 files** and is about **245 MB**. Most of that size is fonts and web public data, not code.
- An earlier audit recorded **21 branches** for this repository. That count was not re-verified in the 1 January 2027 review, so it should be treated as an audit figure, not a freshly confirmed one.
- Neither side can simply overwrite or fast-forward the other. Both sides contain work the other lacks, so reconciliation has to happen change by change.
- At the root, this copy has **27 entries** and the main repository has **25**. The two root entries that exist only here are:

```text
.gitleaks.toml
OPENBOT_PROMPT.md
```

- The environment example and the bootstrap scripts in this copy are larger than their counterparts in the main repository and are not identical to them. They must not be assumed to be current.
- The root README, changelog, and hifz reports were the same size in both repositories at review time. Sameness of size does not make this copy current; its head still predates the December work in the main repository.

### Unique work in the main repository that is absent here

The main repository moved on after this copy froze. In particular, the following December 2026 mushaf work is **not** in this copy:

- **Pull request #212** — authentic Uthmani mushaf and 3D book page-flip across the public, hifz, and children sections.
- **Pull request #214** — page-flip fix, hifz translation reveal, and desktop mushaf and toolbar polish.

Anyone reading this copy to understand the current Quran reader, hifz experience, or children section will be reading a November snapshot that the main repository has already superseded.

---

## What this copy contains

This is a complete five-application monorepo snapshot, not a partial slice. That completeness is exactly why it must be labelled clearly: it looks like the product, but it is a frozen, diverged copy of it.

Main root directories:

```text
apps/
packages/
infra/
docs/
tools/
tests/
.github/
```

Main root files:

```text
.env.example
.env.prod.example
.gitleaks.toml
.gitleaksignore
.nvmrc
CHANGELOG.md
README.md
RELEASE_NOTES.md
THIRD_PARTY_NOTICES.md
OPENBOT_PROMPT.md
bootstrap.sh
bootstrap.ps1
docker-compose.yml
docker-compose.prod.yml
```

Five hifz final reports also sit at the root, totalling about 215 KB:

```text
HIFZ_PHASE1_FONT_FINAL_REPORT.md
HIFZ_TARTEEL_COMPLETION_FINAL_REPORT.md
HIFZ_TARTEEL_COMPLETION_ROUND2_FINAL_REPORT.md
HIFZ_TARTEEL_PARITY_FINAL_REPORT.md
HIFZ_TARTEEL_REDESIGN_FINAL_REPORT.md
```

Those reports are frozen historical documents as of 27 November 2026. They are not a reference for the product's current state, and their fate needs a separate decision (see [Known issues](#known-issues-limitations-and-unknowns)).

---

## The five applications

### 1. Backend API

Path:

```text
apps/api/
```

- A FastAPI backend in Python.
- Contains models, modules, database migrations, seed data, and a background worker.
- Has a separate deployment file per work queue: AI, analytics, critical, media, notifications, and Telegram.
- Carries its own test suite in the same directory.
- Most of this copy's unique fixes live in this application and have not yet been ported.

The **23 backend modules** present are:

```text
activity
admin
api_keys
articles
auth
calculators
content
fatwa
finance
home
library
lms
meta
places
projects
quran
social
sync
telegram
users
videos
voice
widgets
```

In plain terms, they cover activity, administration, API keys, and articles; authentication, calculators, content, and fatwa; finance, home, library, and learning management; meta, places, projects, and Quran; social, sync, Telegram, and users; and videos, voice, and widgets.

Seed files present:

```text
seed.py
seed_calculators.py
seed_demo_content.py
seed_fatwa.py
seed_social.py
```

**Status:** frozen at 27 November 2026; unique fixes awaiting selective porting.

### 2. Web

Path:

```text
apps/web/
```

- A trilingual Next.js web application with locale routing.
- Contains components, fonts, translation messages, middleware, and the manifest file.
- The unique social, guest, calculator, and manifest fixes in this copy live in this application.
- The December 2026 mushaf work from the main repository is not in it.

The **34 web page routes** present are:

```text
adhan
articles
community
demo
donate
fatwa
feed
forgot-password
guidelines
inheritance
learn
library
login
miras
mosaref
offline
offline-settings
pages
places
privacy
profile
quiz
quran
register
reset-password
scholar
search
tasbih
terms
verify
verify-email
videos
voice
zakat
```

In plain terms: adhan, articles, community, donations, fatwa, feed, guidelines, inheritance, learning, library, login and registration, offline mode and offline settings, places, privacy, profile, quiz, Quran, scholar pages, search, tasbih, terms, verification, videos, voice, and zakat.

**Status:** frozen at 27 November 2026; superseded in the main repository by the December mushaf work.

### 3. CRM / admin panel

Path:

```text
apps/crm/
```

- A React and Vite admin panel.
- It is the real content entry point for the platform, not a presentational shortcut.
- The audit recorded that it has no automated tests.

The **34 panel pages** present are:

```text
Adhan
Analytics
ApiKeys
Appearance
Articles
Branding
Builds
Calculators
Clusters
Connections
ContentControl
Dashboard
Events
Fatwa
FatwaSubmissions
Finance
LMS
Login
MediaManager
Moderation
MyNotifications
Notifications
Places
Projects
Quran
Roles
Security
Settings
Staff
Sync
Telegram
User360
Videos
Voice
```

**Status:** frozen at 27 November 2026; no automated tests recorded.

### 4. Mobile

Path:

```text
apps/mobile/
```

- A React Native and Expo mobile application.
- Has its own cloud-build configuration and assets.
- The audit recorded that mobile tests do not run in continuous integration.

The **12 mobile screens** present are:

```text
AdhanScreen
AuthScreen
FatwaScreen
HifzScreens
HomeScreen
LibraryScreens
ListenScreen
LmsScreens
QuranScreens
SettingsScreen
SocialScreen
TasbihScreen
```

**Status:** frozen at 27 November 2026; no store-signed release is claimed for it.

### 5. Desktop

Path:

```text
apps/desktop/
```

- A Tauri desktop shell with its native folder and its own tests.
- Has a separate build workflow.

**Status:** frozen at 27 November 2026; no signed release is claimed for it.

---

## Shared packages

```text
packages/design-tokens/
packages/ui-web/
packages/ui-native/
packages/README.md
```

- The design-tokens package holds colour, geometry, motifs, and visual configuration.
- The web UI and native UI packages are kept separate from business logic.
- That separation is deliberate, so the interface can be rebuilt without touching logic or data.

**Status:** frozen at 27 November 2026; the same structure as the main repository at the copy point.

---

## Infrastructure

```text
infra/backup.sh
infra/backup/
infra/clamav/
infra/metabase/
infra/minio/
infra/monitoring/
docker-compose.yml
docker-compose.prod.yml
bootstrap.sh
bootstrap.ps1
```

- Backup, upload antivirus, analytics, object storage, and monitoring configuration.
- One-command local bootstrap scripts for Linux and Windows.
- This infrastructure is **not deployed from this copy and must not be**. The files here are a frozen snapshot, not a live environment.
- The main site has been offline since 11 December 2026 after the hosting trial credit ran out. That outage is unrelated to this copy and is not fixed by anything in it.

**Status:** frozen configuration and documentation; not a live environment.

---

## Documentation

```text
docs/DEPLOYMENT.md
docs/MFA_GUIDE.md
docs/README.md
docs/RUNTIME_SUPPORT_MATRIX.md
docs/SECURITY_REPORT.md
docs/engineering-contract.md
docs/page-map.md
docs/performance-budget.md
docs/phase5-web-api-contract.md
docs/settings-schema.md
docs/adr/
docs/audit/
docs/audit-v2/
docs/audits/
docs/calculators/
docs/installation/
docs/operations/
docs/ops/
docs/quran/
docs/security/
docs/testing/
```

- **51 architecture decision records**, from product phases to security hardening.
- Quran and hifz documentation is extensive, spanning dozens of files.
- Three overlapping audit folders and two operations folders exist. The audit recorded that overlap as documentation debt.
- Security and operational reports, including live addresses, sit in this public repository. Whether they stay public needs a separate decision; this README does not settle it.
- The internal prompt file at the root of this public repository, `OPENBOT_PROMPT.md`, **must not be ported to the main repository**.

**Status:** frozen and historical. For the product's current state, see the main repository.

---

## Tools, tests, and continuous integration

Workflows and dependency configuration present:

```text
.github/workflows/ci.yml
.github/workflows/desktop.yml
.github/workflows/mobile.yml
.github/dependabot.yml
```

Tools and root tests present:

```text
tools/ci/
tools/dev/
tools/golden/
tools/check_ruff_baseline.py
tools/ruff_baseline.json
tests/load/
tests/perf/
```

Recorded state, with its limits stated plainly:

- The audit recorded **3 workflows** and **9 continuous-integration jobs**.
- The backend has **133 test files** and about **1,398 statically counted test functions**.
- Backend coverage was assessed as strong, but **no coverage percentage was measured**. No percentage is claimed here.
- Web and mobile tests **do not run in continuous integration**.
- The admin panel has **no tests**.
- The root test folder covers only load and performance.
- In the 1 January 2027 review, **no test was run** and current continuous-integration greenness was **not checked**. The figures above are static counts or audit quotations, dated to that review.

---

## Unique work in this copy: 15 merged fix pull requests

All fifteen pull requests below were merged into this copy on **26–27 November 2026**. As of the last review on **1 January 2027**, **none of them has been ported to the main repository**. Porting status is pending for every one of them.

They are listed by category, with their exact titles.

### Security and continuous-integration gates

- `#11 security: wave-1 audit report + web security headers (S-02)` — wave-1 security audit report and hardened web security response headers.
- `#25 ci: gitleaks full-history secret scan as blocking gate (D-7)` — full-history secret scanning enforced as a blocking continuous-integration gate.

### Audit documents

- `#12 docs(audit): phase-0 web/CRM audit with reproducible bug list` — web and admin-panel audit with a reproducible bug list.
- `#17 docs(audit): backend audit - telegram, media/subtitle pipeline, payments review` — backend audit covering Telegram, the media and subtitle pipeline, and payments.

### Web social, guest access, and backend social output

- `#13 fix(web): align social client with the real Track-1 wire + guest gate` — aligns the web social client with the real wire format and adds the guest gate.
- `#16 fix(web): skip client sync round for guests` — guests no longer trigger a client sync round.
- `#20 feat(api): enrich PostOut with author.display_name + group_name (W-10)` — post output enriched with the author's display name and the group name.

### Calculators and web manifest

- `#14 fix(web): resolve ICU templates client-side on zakat/miras (t.raw)` — translation templates resolved client-side on the zakat and inheritance calculator pages.
- `#15 fix(web): single PWA manifest source` — the web app manifest generated from a single source of truth instead of duplicated copies.

### Windows development machines

- `#18 test(api): make suite runnable on Windows dev machines` — backend test suite made runnable on Windows development machines.
- `#21 fix(dev): bootstrap + tools survive non-UTF8 Windows consoles (W-08)` — bootstrap and tools survive non-UTF-8 Windows consoles.

### Database and demo data

- `#19 fix(api): reconcile model<->migration drift (DONE_CRITERIA row 21)` — divergence between the ORM models and the database migrations reconciled.
- `#23 feat(api): flag-controlled demo content seed, deletable (supervisor decision)` — demo content seed controlled by a flag and cleanly deletable.

### Finance and performance

- `#22 fix(api): rate-limit /finance/donate and /finance/donate/manual (F-1)` — rate limiting on the donation routes.
- `#24 perf(api): batch the 9 N+1 hotspots from the D-6 audit (A-1..A-9)` — the nine repeated per-row query hotspots batched.

### Honest caveats from the second-round review

Porting must not treat these fifteen as unquestionably finished work. The second-round review, which happened **after** merging rather than before it, recorded the following:

- Several findings remain open and are recorded by identifier in the internal documents.
- The demo-data guard covers production only, not staging.
- One fix's combined query has no limit.
- The Windows test suite went green, but backup and restore did not run on Windows.
- Payment sandbox flags default to on; forgetting to switch them off would send production payments to the sandbox.

Each fix therefore needs re-verification against the main repository's current head during porting, not a blind copy.

---

## Open dependency pull requests

As of 1 January 2027, **12 pull requests are open** in this repository, and **all 12 are from the dependency bot**. No human pull request is open. That is consistent with the rule that no new work happens here.

| Pull request | Update | Area |
|---|---|---|
| `#2` | `@types/node` 24.19.2 → 26.6.6 | `apps/web` |
| `#3` | `typescript` 5.9.3 → 7.0.2 | `apps/web` |
| `#6` | `@types/node` 24.19.2 → 26.6.6 | `apps/crm` |
| `#7` | `typescript` 5.9.3 → 7.0.2 | `apps/crm` |
| `#8` | `redis` 5.3.1 → 8.2.0 | `apps/api` |
| `#29` | `expo/expo-github-action` 8 → 9 | mobile workflow |
| `#30` | `actions/setup-java` 4 → 6 | workflows |
| `#31` | `actions/checkout` 4 → 7 | workflows |
| `#35` | crm-minor-patch group, 11 updates | `apps/crm` |
| `#36` | web-minor-patch group, 5 updates | `apps/web` |
| `#42` | mobile-minor-patch group, 14 updates | `apps/mobile` |
| `#43` | python-minor-patch group, 15 updates | `apps/api` |

Disposition:

- **These are not merged in this copy.** Dependency maintenance belongs in the main repository, where the product actually lives.
- Five of them are major-version upgrades and must not be merged anywhere without review.
- The audit recorded nine green, one mixed, and two red. The red Redis upgrade (`#8`) and the Python group (`#43`) in particular must not be merged without review.
- The recommended disposition in this copy is to **close** them, not merge them, as part of the porting-and-archival path below.
- The open count changes as the dependency bot runs. The figure of 12 is dated to 1 January 2027; the standing rule — open dependency pull requests are not merged here — does not change.
- One discrepancy is recorded for honesty: the head commit message says six major-upgrade pull requests were closed or rejected, yet five of them were still seen open at review time.

---

## Synchronisation rules

These rules govern this copy until it is archived:

1. **No new feature work happens in this copy.** All development goes to the main repository.
2. **Fixes do not land here either.** A product fix is made in the main repository; once ported, the corresponding change here is marked as ported.
3. **The only expected changes here** are README status updates as porting progresses, and the eventual archival.
4. **Dependency pull requests are not merged here.** They are closed here and handled, if still relevant, in the main repository.
5. **No deployment, release, or official build** is made from this copy.
6. **`OPENBOT_PROMPT.md` is not ported** to the main repository.
7. Until archival, treat this repository as a **read-only record** of work awaiting porting.

---

## Selective porting, then archival

The agreed path out of the diverged state is selective porting followed by archival. The branch as a whole will **not** be merged across, and neither side will overwrite the other.

1. Re-apply each of the 15 fixes separately, on a fresh branch taken from the main repository's current head.
2. Verify each fix against the main repository's continuous integration before merging it there.
3. Do not merge this copy's branch as a whole, blindly.
4. Decide the database-migration change (`#19`) and the demo-data change (`#23`) separately, since they affect deployed data.
5. Port audit reports with updated status, not in their stale November form.
6. Correct the repository description from "mirror" to the diverged status, and keep the divergence banner at the top of this README.
7. Close the open dependency pull requests here and delete surplus branches.
8. Once every fix is either ported or explicitly dropped, archive this repository.
9. Deletion, if it happens at all, comes only after a further confidence period and explicit confirmation.

**Current state of that path, as of 1 January 2027:** step 1 has not started, none of the 15 fixes has been ported, and archival has not happened.

---

## Status of each part

| Part | Status |
|---|---|
| Backend API and 23 modules | Frozen 27 November 2026; unique fixes awaiting porting |
| Trilingual web (34 routes) | Frozen 27 November 2026; no December mushaf work |
| CRM / admin panel (34 pages) | Frozen 27 November 2026; no automated tests recorded |
| Mobile (12 screens) | Frozen 27 November 2026; no store-signed release claimed |
| Desktop | Frozen 27 November 2026; no signed release claimed |
| Shared packages (3) | Frozen 27 November 2026 |
| Infrastructure and Docker | Frozen configuration; not deployed, must not be deployed from here |
| Documentation and 51 decision records | Historical; three overlapping audit folders |
| Backend tests | 133 files, about 1,398 test functions; not run in the 1 January 2027 review |
| Continuous integration | 3 workflows, 9 jobs recorded; current greenness not checked |
| 15 fix pull requests | Merged here 26–27 November 2026; none ported as of 1 January 2027 |
| 12 dependency pull requests | Open as of 1 January 2027; close here, do not merge |
| Licence | No licence file; no licence claimed |
| Repository description | Still says "mirror"; incorrect, needs correction |
| README on GitHub before this revision | Main repository's product README; no divergence banner |
| Deployment | Forbidden from this copy |
| Archival | Not done; after selective porting |

---

## Known issues, limitations, and unknowns

### Known issues that need decisions

- **Stale "mirror" description.** The GitHub repository description still calls this repository a mirror of the main repository. That is no longer true and misleads anyone who finds the repository first. It should be corrected to the diverged status when this README is published, for example: "Diverged working copy of Maturidi Academy — fixes pending porting to maturidi-academy; do not deploy."
- **Product README without a banner.** Before this revision, the README shown on GitHub was the main repository's product README, with no mention of this copy's role. A reader could reasonably mistake this copy for the product.
- **`OPENBOT_PROMPT.md` must not be ported.** An internal prompt file sits at the root of this public repository. It is not product code, it does not belong in the main repository, and the porting path explicitly excludes it.
- **Reports need a separate decision.** Security reports, operational reports, audit folders, live addresses, and the five root hifz final reports sit in this public repository. Whether they remain public, move, or are removed is a separate decision from porting the 15 fixes, and it has not been taken yet.
- **Documentation overlap.** Three audit folders (`docs/audit/`, `docs/audit-v2/`, `docs/audits/`) and two operations folders (`docs/operations/`, `docs/ops/`) overlap. That overlap is recorded documentation debt.
- **Test gaps.** The admin panel has no tests; web and mobile tests do not run in continuous integration; backend coverage was assessed as strong but never measured as a percentage.
- **Review caveats on the 15 fixes.** Open findings, a production-only demo-data guard, an unlimited combined query, untested Windows backup and restore, and payment sandbox flags that default to on are all recorded above and must be handled during porting.
- **Dependency discrepancy.** The head commit message says six major-upgrade dependency pull requests were closed or rejected, yet five were still open at review time.

### Limitations of this document

- Divergence figures — 45 unique commits, the 23 November 2026 divergence date, and the 76-file head difference — come from the earlier audit and were not recomputed commit by commit in the 1 January 2027 review.
- The branch count (21), file count (6,970), and size (about 245 MB) are likewise audit figures.
- Test counts are static counts. No test was run and no runtime behaviour of any feature in this copy was exercised for this README.
- Current continuous-integration greenness was not checked.

### Unknowns

- Whether any of the 15 fixes was manually re-applied in the main repository under a different commit cannot be confirmed from this copy alone. Porting must check the main repository's current code, not assume absence.
- The decision on keeping security and operational reports in the public repository is still open.
- The licence decision is still open. Until it is taken, this repository has no licence file and this README grants no rights.

---

## Licence

This repository contains **no licence file**, and this README makes **no licence claim** and grants no permission to use, copy, modify, or distribute the code. If a licence decision is taken, it will be recorded in the main repository first.

---

## Last review

Last reviewed: **1 January 2027**.

Heads and dates, root contents, application and module inventories, and the title and state of all 43 pull requests in this repository (12 open, 31 closed) were verified directly on that date. Divergence figures, branch and file counts, and test counts are audit figures from the same review cycle and are labelled as such above.

Until selective porting is complete, treat this repository as a frozen, diverged record — and do all real work in **[nasnih123-web/maturidi-academy](https://github.com/nasnih123-web/maturidi-academy)**.
