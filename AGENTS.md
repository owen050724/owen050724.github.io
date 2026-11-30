# Repository Handoff for Editing Agents

This repository is the source for Yeonoh Park's public academic security research website. Preserve its conservative disclosure posture, Jekyll architecture, and restrained research-oriented design.

## Stack and source files

- The site uses Jekyll, the Minima theme, Markdown/HTML, custom SCSS, and minimal vanilla JavaScript.
- Global metadata and theme configuration live in `_config.yml`.
- `_layouts/default.html` is the shared page shell.
- `_includes/head.html` preserves Minima metadata/assets and adds same-page language alternates; it owns the single HTML `head` element.
- `_includes/sidebar.html` owns desktop and mobile navigation markup.
- `assets/main.scss` owns the visual system and responsive behavior.
- `assets/site.js` owns progressive enhancement for the mobile drawer and the short hero typing effect.
- `_site/` is generated output. It is ignored by Git and must not be edited or committed.
- `AGENTS.md` is an internal editing handoff and is excluded from the generated public site.
- There is no custom deployment workflow in this repository. Do not change GitHub Pages deployment behavior without an explicit request.

## Route and content map

| Route | Source | Purpose |
| --- | --- | --- |
| `/` | `index.md` | Concise identity, key outcomes, and three representative works |
| `/vulnerabilities/` | `vulnerabilities.md` | Authoritative public vulnerability research record |
| `/vulnerabilities/<cve-id>/` | `vulnerabilities/<cve-id>/index.md` | Technical write-ups for the eight published findings |
| `/publications/` | `publications.md` | Academic publications, proceedings, and award certificate |
| `/research/` | `research.md` | Research interests and high-level methodology |
| `/honors/` | `honors.md` | Chronological awards and honors |
| `/about/` | `about.md` | Education, affiliations, and interests |
| `/contact/` | `contact.md` | Professional contact links and secondary social profiles |

Each of these routes has a Korean counterpart under `/ko/`, with source in the matching `ko/` path (for example, `ko/about.md` and `ko/vulnerabilities/<cve-id>/index.md`). Keep the existing English routes stable. Korean pages declare `lang: ko`, `locale: ko_KR`, and an explicit `/ko/` permalink.

Shared interface labels and navigation live in `_data/locales.yml`; the layouts derive same-page language links and localized route prefixes. The sidebar footer's KO/EN links must work without JavaScript, including on all eight write-ups. Keep localized navigation, breadcrumbs, return links, accessibility labels, and `hreflang` alternate links in sync. Do not auto-redirect visitors based on browser language.

When changing public content, update both language versions together. Preserve source snippets, external source URLs, IDs, metrics, severity attribution, and the distinctions between vendor claims, original observations, source review, and unexecuted tests. Korean internal content links should remain under `/ko/`; shared assets such as the certificate PDF retain their existing paths.

When adding or changing a route, update the shared sidebar once instead of copying navigation into pages. Preserve each page's explicit permalink and active-page `aria-current` behavior.

Published write-ups use `_layouts/writeup.html`. The eight current routes are `cve-2026-57590`, `cve-2026-66082`, `cve-2026-66084`, `cve-2026-71897`, `cve-2026-82872`, `cve-2026-81841`, `cve-2026-94609`, and `cve-2026-84677`. Link to them with `Technical write-up` before the external record links; internal links open in the same tab. Keep the Vulnerability Research sidebar item active with `aria-current="location"` on detail routes, and `aria-current="page"` on the index. Each write-up includes a breadcrumb and a return link to its existing record anchor. Do not add a separate sidebar menu for details.

Homepage Selected Work entries deep-link to stable detail anchors. Preserve the CVE/GHSA record IDs in `vulnerabilities.md` and the `messenger-based-local-ai-agent-security` publication ID, or update every inbound link in the same change.

## Public vulnerability facts

Treat `vulnerabilities.md` as the current public source of truth. At this handoff, the public summary is:

- 18 vendor-confirmed outcomes in the public tally
- 12 findings with CVE identifiers (published or reserved)
- 40 researched products/workspaces
- 1 conference paper award on the homepage outcome strip

The eighteen outcomes in the public tally are thirteen identified representative outcomes plus five anonymous coordinated outcomes; each finding counts once regardless of CVE assignment or timeline milestones. The November 30 reconciliation compared the existing named cases and read-only local acceptance records: all five anonymous slots correspond to other reports, while the three ToolJet findings published November 9 were still in triage at the September 2 cutoff. They are distinct additional confirmed findings, not duplicates of the ToolJet DB finding. Their subsequent CVE assignment raises the CVE-bearing finding count from nine to twelve, without adding another three outcomes. At the user's request, the separate unpublished ToolJet accepted report has been removed from the cards, timeline, and public tally; this is a public presentation change, not a claim that its acceptance was revoked or that it was invalid. Keep the anonymous vendors and report identifiers private. Current representative wording must remain conservative:

- Dify, CVE-2026-59210: Accepted; fix shipped since 1.16.0 and remains in 1.17.0 based on release-lineage review and focused local verification; CVE reserved; advisory/CVE publication pending; Medium 6.3.
- Apache DolphinScheduler, CVE-2026-57590: Vendor confirmed with reporter credit; advisory and CVE published September 24 with Finder credit. Apache's advisory rates it Low without a numeric score, while CISA-ADP rates it High 8.1 (CVSS 3.1). Display both evaluations with their sources together; do not attribute the 8.1 score to Apache or NIST. Follow the published CVE Details: Apache lists versions before 3.4.3 as affected and recommends 3.4.3. Attribute this remediation claim to Apache without claiming independent runtime verification; do not publish private fix follow-up details.
- Apache DolphinScheduler, CVE-2026-66082: Previously counted reserved finding; advisory and CVE published October 8. Apache rates it Moderate without a numeric score; CISA-ADP rates it Medium 6.5 (CVSS 3.1). Display both with attribution. Apache lists versions before 3.4.3 as affected and recommends 3.4.3. Public scope is cross-project workflow release and schedule state changes. The write-up reviews the released 3.4.3 ownership and project write-permission checks in commit `a247ec5f940afee5fb4eb73004872231d67bc794`, not a patched-release runtime test. Original local 3.4.2 application records confirm changed ONLINE/OFFLINE states; earlier service checks used a development snapshot. Do not infer job execution, code execution, or an independent target-identifier discovery route. Publication changes status, not the finding count.
- Apache DolphinScheduler, CVE-2026-66084: Separate task-definition update-with-upstream finding, confirmed by the October 8 public advisory and CVE record; not part of the previously anonymous outcomes. Apache rates it Moderate without a numeric score; CISA-ADP rates it High 8.1 (CVSS 3.1). Display both with attribution. Apache lists versions before 3.4.3 as affected and recommends 3.4.3. Public scope is unauthorized cross-project task-definition and upstream-dependency modification. The released correction removes the obsolete API and service path in commit `ca9d7007f71c2fad17c37e723fd60fa6d565ba51`; do not describe a proposed ownership check as the actual patch. Original observations are from local 3.4.2; source review of 3.4.3 is not patched-release runtime verification. Do not expose private ownership-change variants or infer execution of modified task content.
- Apache DolphinScheduler, CVE-2026-71897: Separately submitted workflow batch-copy/batch-move report; vendor confirmation and publication established by Apache's September 29 advisory and CVE record. It is not a replacement for CVE-2026-66082 and was not part of the previously anonymous outcomes. Apache rates it Moderate without a numeric score; CISA-ADP rates it Medium 4.3 (CVSS 3.1). Display both with attribution. Apache lists versions before 3.4.3 as affected and recommends 3.4.3; do not claim an independently verified corrective diff or patched-release runtime test. Original local application evidence is from 3.4.2, while service-level checks used an earlier development snapshot. The public source excerpt is an existing authorization baseline, not the CVE's patch. Keep the public explanation within unauthorized cross-project workflow copy/move; do not publish private report details or infer an independent target-identifier discovery route.
- ToolJet, CVE-2026-82872 / GHSA-2jhv-482p-4php: Use only CVE-2026-82872 in public content, links, breadcrumbs, and metadata. Its official CVE record and the VulnCheck advisory directly reference this GHSA, and the CVE record credits `owen050724` as Finder. The canonical write-up URLs are `/vulnerabilities/cve-2026-82872/` and `/ko/vulnerabilities/cve-2026-82872/`; use the `cve-2026-82872` record anchor and retain the report's GHSA anchor. The old `cve-2026-73068` paths contain redirect-only pages to the corresponding language's canonical URL, with no old identifier in their visible text or destination links. Do not restore the old identifier, comparison note, source links, or index anchor in public content. Count this as one finding and keep the existing totals unchanged. Attribute Moderate 6.8 (CVSS 3.1) and the technical explanation to GHSA-2jhv-482p-4php. The source-verified fix is absent from `v3.20.206-lts` and present in the official August 4 `v3.20.207-lts` release; this remains a separate release-source observation, not the CVE record's affected-version claim or patched-release runtime verification.
- ToolJet, separate CVE-pending outcome: The user requested removal of the `Vendor-accepted security report` entry. Do not restore its card, September 2 acceptance timeline entry, or inclusion in the public tally. This removal does not establish rejection, invalidity, remediation, or publication. Keep its private advisory identifier, technical title, draft score, endpoints, and affected versions withheld.
- ToolJet advisories GHSA-69p8-5h7m-23cm, GHSA-fh59-qrp9-3r65, and GHSA-6c72-fxvv-xp9f correspond respectively to CVE-2026-137532, CVE-2026-137534, and CVE-2026-137535. All advisories were published November 9, 2026. VulnCheck published all three CVE records on November 26 at approximately 16:00 UTC (November 27 at 01:00 KST); each official CVE record directly references its GHSA and credits `owen050724` as Reporter. Use the official CVE records for identifier/status attribution even while the GHSA pages still show no known CVE. Place all three in the main Selected Vulnerability Research list immediately after the ToolJet DB record and before Grafana; do not restore a separate Additional Published ToolJet Advisories section. Keep the existing bounded one-line impacts; each entry links to NVD, CVE, its GHSA report, and the corresponding VulnCheck advisory. Preserve the GHSA and CVE anchors. Keep publication dates in the timeline, with no per-entry Credit metadata. These three findings are included once in the 18 public outcomes and 12 findings with CVE IDs. Do not restore the obsolete unreconciled/no-CVE notes. They do not yet have technical write-ups. If severity or version metadata is expanded later, keep GHSA and VulnCheck CNA claims distinct and do not imply independent patched-release runtime verification.
- Grafana, CVE-2026-81841: Accepted via Intigriti August 26; advisory and CVE published September 29. Current public Grafana/CNA severity is Medium 5.3 (CVSS 3.1); retain the original Intigriti Medium 4.3 only as an attributed historical acceptance rating. The $656 bounty was awarded; do not claim payout without evidence. Grafana lists 12.4.12, 13.0.10, 13.1.7, and 13.2.3 as fixed. The write-up reviews the released 13.2.3 authorization correction, not a new patched-release runtime test. Original proxy-mode observations establish current data-source metadata disclosure after pausing, not credentials or continued query access. Attribute the broader browser-access credential impact to the public vendor advisory. Preserve the `grafana` anchor and the added `cve-2026-81841` anchor.
- authentik, CVE-2026-94609 / GHSA-h6c5-mpvq-j4jc: Vendor validated on August 28 after a July 29 report and consolidated it into the canonical advisory, published September 9. The public advisory gives High 8.8 (CVSS 3.1), lists 2026.2.7, 2026.5.7, and 2026.8.2 as patched, and credits @owen050724 as Reporter. Independent patched-release verification has not been recorded. The original private report is not a separate CVE or additional vendor-confirmed outcome. Do not expose private advisory identifiers or unpublished report details.
- Jenkins, CVE-2026-84677: Published in the September 2 Jenkins security advisory as a stored XSS vulnerability in update-center2; affects 3.18.3 and earlier and is fixed in 3.18.4; public Medium 5.4; reporter credit published. Its official title, affected range, fixed release, and reporter attribution may be shown because the vendor advisory is public. Keep non-public report and patch details withheld.
- Proton: At the user's explicit request, the named status-only entry may state that a vulnerability was reported to Proton, the researcher is listed on its official Security Contributors page, and USD 200 was received. Link only to `https://proton.me/blog/protonmail-security-contributors`; this public page verifies contributor recognition, not the payment amount. Payment receipt is researcher-confirmed in the read-only local record. This is one of the previously anonymous outcomes, not an additional finding; it is included once in the current public total of 18, with thirteen identified cases and five anonymous cases. Keep the product, technical details, report identifiers, severity, CVE/remediation claims, and private correspondence withheld. Do not imply that the vulnerability is published or that separate vendor permission to disclose the bounty amount has been recorded.

For the five remaining anonymous coordinated outcomes, expose only these aggregate ratings: High 7.1, Medium 6.1, Medium 5.7, Moderate without a numeric score, and one vendor rating pending. Do not identify their vendors or products publicly. A separate report submitted September 2 remains under vendor review and changes only the aggregate submission count; do not identify it or infer vendor confirmation. In the timeline, keep each date's event type explicit: DolphinScheduler CVE-2026-66082 and CVE-2026-66084 are October 8 advisory-publication dates; DolphinScheduler CVE-2026-71897 is a September 29 advisory-publication date; Grafana is a September 29 advisory-publication date and August 26 acceptance date; DolphinScheduler CVE-2026-57590 is a September 24 advisory-publication date; authentik is a September 9 advisory-publication date and August 28 vendor-validation date; Jenkins is a September 2 advisory-publication date; Dify has a September 2 fix-release verification; ToolJet's GHSA publication is dated August 7 and its source-verified fix release August 4; and the DolphinScheduler/Dify original entries are report-submission dates. Keep current status in the separate detail text.

If any metric changes, audit every occurrence across the homepage and vulnerability page so totals remain consistent.
The homepage Key Outcomes strip shows only the 12 findings with CVE IDs, 18 vendor-confirmed outcomes, and 1 conference paper award. The vulnerability page's Research Summary shows 18 vendor-confirmed outcomes, 12 findings with CVE IDs, and 40 products/workspaces in three columns. Submitted-report volume is not displayed. Keep the three new ToolJet reports grouped into two timeline events: November 9 advisory publication and November 26 (UTC) CVE publication. These are two milestones for the same three findings, not additional findings.

Never:

- strengthen `Confirmed` into `Accepted`, `Fix recorded` into `Fixed`, or `Reserved` into `Published` without explicit newer vendor or publication evidence;
- convert pending status into confirmed status;
- invent CVSS scores, titles, affected endpoints, report IDs, exploit chains, PoC details, or release metadata;
- identify vendors or products behind the five remaining anonymous coordinated outcomes;
- treat researcher-proposed severity as vendor-final severity.
- infer validation, acceptance, a fix, or a CVE decision from private tracker assignment, sprint, priority, review, or credit-field metadata alone.

If a separate local `Vuln-analysis` repository is available, it is a read-only factual reference. Never modify, add, delete, rename, or generate files inside it, and never copy unpublished technical material into this public repository.
Some reference checkouts are partial clones: even history-reading Git commands can fetch missing objects and trigger maintenance. Prefer direct file reads or public upstream sources. If an exact local Git object must be read, disable lazy fetching and optional locks (`GIT_NO_LAZY_FETCH=1 GIT_OPTIONAL_LOCKS=0`) and automatic maintenance (`-c gc.auto=0 -c maintenance.auto=false`); stop if the object is unavailable. Do not run broad history walks in these reference checkouts.

## Publications, honors, and links

- The 2026 paper entry links to the conference proceedings/program-book notice at `https://dcs.or.kr/conference/summer2026/notice/article/1086` and the local certificate PDF.
- Do not restore the separate award-announcement link unless explicitly requested.
- Certificate source: `assets/documents/2026-kdcs-gold-prize-certificate.pdf`.
- The 2022 Busan Future Scientist Award links to its official Hall of Fame record at `https://www.fobst.org/kor/Ability/Ability0403.php?years=2022&idx=15305`.
- Preserve GitHub, LinkedIn, email, ToolJet NVD, authentik advisory, DolphinScheduler CVE/NVD, Discord, and Instagram links. Keep Discord and Instagram secondary to professional contact channels.
- On the vulnerability page, keep record titles as text. For each published CVE, place links in the `entry-links` row below its metadata in this order: NVD, CVE, then Vendor advisory when public; label the ToolJet GHSA link as its report. Do not add fix-release links or links to reserved or private records.
- For published vulnerability records, use the paragraph for a short public-advisory-backed explanation of the cause and impact. Keep chronology in the timeline and status, remediation, and severity in metadata. Do not display Credit metadata for published findings; their public sources remain linked. Keep unpublished records at approved status level only.
- Technical write-ups explain the public cause, expected boundary, impact, and remediation with primary-source links. Local reports are read-only corroboration, not permission to publish their private contents. Do not include private identifiers, correspondence, local filesystem paths, payloads, reproduction instructions, or operational exploit details. Distinguish vendor-reported fixes, source review, and runtime verification.
- Organize write-ups around the documented research question, interpretation of evidence, alternative explanations, and justified impact limits. Use case-specific narrative sections rather than an empty Proof of Concept section or a repeated generic report template. Distinguish the original research's recorded validation from any work done while editing the article; do not invent a first-discovery chronology. The private methodology may inform the reasoning, but keep its search heuristics, internal stages, tooling, prompts, and evaluation machinery out of public copy.
- External links opened in a new tab must use `target="_blank" rel="noopener noreferrer"`.
- Use Liquid `relative_url` for internal routes and assets. Encode `&` as `&amp;` in HTML query strings.
- Do not invent a direct paper PDF or proceedings item URL. The current conference page is a proceedings/program-book landing page.

## Design and accessibility invariants

- Keep the desktop sidebar restrained and persistent; use the drawer below the existing `899px` breakpoint and preserve the supporting `640px` and `390px` responsive rules.
- Navigation must remain usable without JavaScript. The document starts with `no-js`, and `assets/site.js` changes it to `nav-enhanced` only after drawer initialization succeeds.
- Preserve Escape-to-close, focus trapping/restoration, background `inert`/`aria-hidden`, scroll locking, destination-click close behavior, and 44px mobile targets.
- Preserve visible focus styles, logical heading order, one primary `h1` per page, meaningful landmarks, and `prefers-reduced-motion` handling.
- Keep ordinary content free of horizontal scrolling at approximately 1440px, 1024px, 768px, and 390px.
- Prefer typography, whitespace, and separators over additional cards, gradients, badges, or animation.

## Editing and validation workflow

1. Inspect `git status` and the relevant source files before editing. Preserve unrelated user changes.
2. Edit Jekyll source only; never use `_site/` as an input or commit it.
3. Compare vulnerability wording against the current public source before and after changes.
4. When the local bundle is available, run:

   ```sh
   bundle exec jekyll build
   ```

5. Verify all seven main routes and the eight write-up routes in both languages (30 routes), same-page KO/EN switching, internal links, the certificate PDF, page titles, active navigation, and mobile drawer behavior, including without JavaScript. Also verify both legacy ToolJet URLs redirect to the corresponding canonical detail page without requiring JavaScript.
6. Run at minimum:

   ```sh
   git diff --check
   git status --short
   git ls-files '_site/**'
   ```

   The final command should produce no output.

`Gemfile.lock` currently pins `github-pages` 232 and the `x86_64-linux-gnu` platform. The local Apple Silicon/Ruby 4 environment may not install that historical toolchain cleanly. Do not regenerate the lockfile merely to make a local preview work, and do not commit temporary preview builders, dependency directories, logs, or generated HTML as a workaround.
