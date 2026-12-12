# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added: Norwegian public-sector pack (started)
- **`norge/README.md`** (in Norwegian Bokmål): status of the AI Act in Norway as of 2026-11-24, written for public bodies that use AI. Covers EEA status, the KI-loven timeline, the open omnibus consultation (deadline 2026-12-11), supervision, and the new Public Administration Act (adopted but not in force; §§ 11 and 12 on automated decisions). Separates what applies now (GDPR) from what is coming, lists small first steps, and includes a watchlist and an eight-row source register (NO-01 to NO-08).
- The README path table and EEA note link to the new page.
- CI: the header and staleness checks accept `Sist oppdatert` for Norwegian documents, and `norge/` is in the 120-day legal tier.
- **`norge/kombinert-dpia-fria.md`** (draft, CC0): one template covering a GDPR DPIA (Art. 35) and an AI Act FRIA (Art. 27). Each section shows which requirement it covers. FRIA parts are marked optional until the AI Act applies in Norway. Seven-row source register (DF-01 to DF-07); Art. 27 and Arts. 35–36 checked against the official texts on 2026-12-12.

### Changed (2026-12-12 status refresh)
- `norge/README.md`: status as of 2026-12-12. The omnibus consultation closed on 11 Dec and is "Under behandling"; no new KI-loven consultation or bill found; the new Public Administration Act is still not in force.
- `risk-classification.md`: the Art. 5 watchlist row reviewed. The new prohibitions apply from 2026-12-02, and the Commission's consultation on a draft guidelines addendum runs until 2027-01-08 (new source row RC-19).

### Changed (staleness backlog cleared)
- Reviewed all 13 files flagged as overdue and bumped their dates. Content fixes:
  - `obligations-by-role.md`: FRIA may cross-reference the DPIA (Art. 27(4) as amended); pointer to the Art. 50 Code of Practice and guidelines.
  - `regulatory-watchlist-template.md`: starter rows refreshed (expired Art. 50(2) grace-period row removed; harmonised-standards row added; Norway pointer).
  - `agents/CLAUDE.md`: rules to apply the amended AI Act and to check EEA status before assuming national application.
  - `agents/TASK-TEMPLATES.md`, `intake/use-case-template.md`, and `starter-pack/` (classification check, compliance gate, DPIA minimum): add the 2026 prohibitions, the narrowed safety-component test, post-2026 dates, Art. 50, FRIA, AI literacy, and public-body and EEA questions.
  - No content change needed: `recruitment-automated-decision-guidance.md`, `claim-source-register-template.md`, `agents/AGENTS.md`, `agents/OUTPUT-FORMAT.md`, `agents/SYSTEM-PROMPT.md`.

Earlier in this release, housekeeping: one clear entry point, a properly named intake demo, a current EEA status note, a clear statement of what this project is, and a full watchlist review.

### Added
- **"About This Project" section in README**, plus a stronger disclaimer: the toolkit is a voluntary, non-commercial contribution maintained by a non-lawyer, and its accuracy cannot be guaranteed. It replaces the former "Business Use" section.
- **CC0 1.0 public-domain dedication for `starter-pack/` and `outputs/`** (`LICENCE.md` in each), so templates can be copied into internal systems without attribution or share-alike conditions. The guidance stays CC BY-SA 4.0. README and CONTRIBUTING updated.
- Claim-to-source rows: RC-18 (EN 18286:2026, the first harmonised standard cited in the OJ, via Implementing Decision (EU) 2026/2274), A50-11 and A50-12 (final Art. 50 Code of Practice and Commission guidelines), DP-10 (Art. 27(4) and (5) as amended: a FRIA may cross-reference the DPIA).

### Changed
- **Full watchlist review (2026-11-02)** of every row past its review date in `risk-classification.md`, `dpia/ai-dpia-template.md`, and `gdpr/lawful-basis-decision-tree.md`. Each row records what was found and has a new review date. The Chapter III Section 5 question remains open.
- `article-50-transparency.md`: the "guidance awaited" note replaced with the final Code of Practice (10 June 2026) and the Commission guidelines, both marked non-binding.
- `dpia/ai-dpia-template.md`: the FRIA checklist row now notes that a FRIA may reuse this DPIA under the amended Art. 27(4).
- Phrasing around the 2 December 2026 dates (the new Art. 5 prohibitions; Art. 50(2) marking for pre-existing systems) changed from "has until" to "applies from", so it stays accurate after that date.
- **README now opens with a "Choose Your Path" table** routing users to the chat-tool prompt, the Claude Code intake, workspace use, the knowledge base, or the starter pack. The duplicate "Start Here" steps and the separate Launch Prompts section were folded into it.
- **`source-update/` renamed to `claude-code-intake/`.** The folder holds the guided Claude Code intake and the Norwegian municipality triage example; the old name hid both. Internal references and the header/staleness script exemptions were updated. The triage example is now linked from README's Worked Examples.
- **README EEA scope note replaced** with a dated status: the AI Act is not yet incorporated into the EEA Agreement, and Norway aims to present a national AI law in spring 2027. Sourced to EFTA EEA-Lex and regjeringen.no.
- `eu-ai-act/risk-classification.md`: overdue national-authority watchlist row reviewed and re-dated to 2027-01-15; claim-to-source rows RC-16 (EEA status) and RC-17 (Norwegian timeline) added.

## [0.5.0] - 2026-08-18

Adds the Article 50 transparency deep-dive and refreshes framing now that Article 50 is in force.

### Added
- **`eu-ai-act/article-50-transparency.md`**: dedicated guide to the transparency obligations, now the live AI Act duty. Breaks the four obligations down by duty holder (50(1) and 50(2) are provider duties, 50(3) and 50(4) are deployer duties), covers each exception, the "obvious from context" trap, the one surviving grace period (50(2) marking to 2 December 2026 for pre-existing systems), penalties under Art. 99(4)(g) at up to EUR 15M or 3% of worldwide turnover, a per-system compliance checklist, and a scenario map. Ten-row claim-to-source register, all verified against the Official Journal text.

### Changed
- Article 50 framing refreshed across the repo now that the obligation has been in force since 2 August 2026: README banner, `omnibus-2026-changes.md` (including the "What To Do Now" call to action), `risk-classification.md`, and `application-dates.md` moved from "about to bind" / future tense to "in force". Any gap is now framed as current exposure, not a deadline to prepare for.
- New guide cross-linked from README, `risk-classification.md` (limited-risk section), `application-dates.md`, and `omnibus-2026-changes.md`.
- Two regulatory-watchlist rows (`risk-classification.md`, `dpia/ai-dpia-template.md`) whose review dates had passed were re-dated and pointed at the new guide.

### Verification
- Article 50 and Article 99 text checked against the Official Journal text of Regulation (EU) 2024/1689. Omnibus amendments (Art. 1(20) on Art. 50(7), Art. 1(39)(b) on Art. 111(4), Art. 1(38)(c) on the small mid-cap fine cap) checked against CELEX 32026R1744.

## [0.4.1] - 2026-07-31

Clears the first staleness review (issue #1). The five flagged files predated the Digital Omnibus.

### Added
- **`gdpr/lawful-basis-decision-tree.md`: new section on AI Act Article 4a as an Article 9(2)(g) route for bias detection.** Recital 9 of Regulation (EU) 2026/1744 states the basis is designed to satisfy Art. 9(2)(g) GDPR, treating bias detection and correction as a substantial public interest. Documents who can rely on it, the six cumulative conditions, and two points practitioners get wrong: it is a permission rather than a duty, and it is **available now** rather than deferred to December 2027, because Art. 4a sits in Chapter I and the recital explicitly enables preparatory work.
- Timing table in `gdpr/recruitment-automated-decision-guidance.md` separating what moved (AI Act high-risk, to 2027-12-02) from what did not (Art. 50, and all GDPR obligations).
- Note in the same file on why "a recruiter reviews the shortlist" often fails to make a decision non-automated under Art. 22.
- `dpia/ai-dpia-template.md`: rows for Art. 50 transparency, Art. 4a bias-detection conditions, and the Art. 30 GDPR record required by Art. 4a(1)(f).
- Worked example row and a "consensus is not verification" section in `resources/claim-source-register-template.md`, using the Art. 10(5) error as the case study.
- Starter watchlist rows for 2026 to 2027 in `resources/regulatory-watchlist-template.md`, plus rows for amending regulations and harmonised standards.

### Changed
- Art. 9(2)(g) row in the lawful basis table now points to Art. 4a.
- Recruitment and chatbot scenario rows carry post-Omnibus dates.
- Art. 27 FRIA row in the DPIA template now includes deployers of Annex III credit-scoring and life/health insurance pricing systems, which were missing.
- Claim-to-source registers and regulatory watchlists populated in all three legal files, replacing empty templates.
- Cross-references in the recruitment annex converted from plain text to working relative links.

### Verification
- All new claims about Regulation (EU) 2026/1744 checked against the Official Journal text (CELEX 32026R1744), including Recital 9 for the Art. 9(2)(g) linkage and the Art. 4a application date.

## [0.4.0] - 2026-07-31

Maintainability release. Makes staleness visible and gives readers a route to report it.

### Added
- `.github/ISSUE_TEMPLATE/outdated-legal-content.yml` requiring a primary-source citation, so reports arrive in a form that can be acted on directly.
- `.github/ISSUE_TEMPLATE/usability-or-gap.yml` for confusing, missing, or broken content, capturing which AI tool was used.
- `.github/PULL_REQUEST_TEMPLATE.md` with a separate checklist for legal-content changes.
- `.github/workflows/checks.yml`: verifies relative links resolve and every document carries a valid `Last updated` header, on push and pull request.
- `.github/workflows/staleness.yml`: monthly review check that files a tracking issue when content ages past 120 days for legal content or 270 days for everything else.
- Checks are stdlib-only Python in `.github/scripts/`, with no third-party actions beyond `actions/checkout`.

### Changed
- **`Last updated` headers added to 54 files and normalised on 3 more**, so 61 of 63 documents now carry one, up from 5. Each date is the file's actual last-commit date rather than a blanket stamp. `CHANGELOG.md` and `source-update/triage-summary.md` are exempt and carry their own dating.
- `SECURITY.md` rewritten as a scoped reporting policy with an in-scope/out-of-scope table, private reporting for secrets and personal data, and an explicit statement that legal inaccuracy is a content issue. `trust/SECURITY.md` keeps the operational guidance and now points to it, removing the duplication between the two.
- `CONTRIBUTING.md` gained a sourcing-discipline section for legal content, the CELLAR retrieval method, and instructions for running the checks locally.
- Stray UTF-8 BOMs removed from files that carried them.

### Known
- The staleness check immediately flags `gdpr/lawful-basis-decision-tree.md`, `gdpr/recruitment-automated-decision-guidance.md`, `dpia/ai-dpia-template.md`, and the two `resources/` templates as overdue. These have not been reviewed since February 2026 and predate the Digital Omnibus. The new Art. 4a bias-detection provision is directly relevant to the GDPR files.

## [0.3.0] - 2026-07-31

Regulatory currency release. Brings the legal core in line with Regulation (EU) 2026/1744 (Digital Omnibus on AI), in force 27 July 2026.

### Changed
- **`eu-ai-act/application-dates.md` rewritten.** Annex III high-risk obligations 2026-08-02 to **2027-12-02**; Annex I / Art. 6(1) 2027-08-02 to **2028-08-02**; AI regulatory sandboxes 2026-08-02 to **2027-08-02**. Art. 50 transparency confirmed **unchanged** at 2026-08-02.
- **`eu-ai-act/risk-classification.md` updated** for the amended dates, the two new Art. 5 prohibitions (CSAM and non-consensual intimate imagery, transitional deadline 2026-12-02), the narrowed "safety component" test for embedded AI, the Art. 10(5) bias-detection extension to deployers, retained Art. 49 registration, and widened AI Office supervision.
- Regulatory watchlist and claim-to-source register in `risk-classification.md` populated with real entries, replacing empty templates.
- Worked examples given explicit timing notes distinguishing the delayed high-risk deadlines from the live Art. 50 duty.
- `source-update/README.md` and `source-update/CLAUDE.md` corrected. Setup instructions referenced `intake/questions/v0.yml`, `intake/templates/`, and `evidence-packs/example-municipality/triage-summary.md`, none of which existed; the quickstart could not be followed as written.

### Added
- **`eu-ai-act/omnibus-2026-changes.md`** transition guide: what moved, what did not, and the Article 50 trap.
- **`eu-ai-act/obligations-by-role.md`** mapping provider, deployer, importer, distributor, authorised representative, and GPAI provider duties, including the Art. 25 role-shift rules. This file was referenced by `README.md` but had never existed.

### Removed
- `gitignore.md`, an internal trial-planning note naming a third party, committed to the public repo under a misleading filename.

### Verification
- **All regulatory claims in `eu-ai-act/` are primary-source verified** against the Official Journal texts of Regulation (EU) 2026/1744 (CELEX 32026R1744) and Regulation (EU) 2024/1689, checked 2026-07-31. The claim-to-source register now cites the specific amending provision for each claim.
- Two corrections were made where widely repeated secondary reporting diverged from the enacted text:
  - The bias-detection change is a **deletion of Art. 10(5) and insertion of a new free-standing Art. 4a**, not an extension of Art. 10(5). Art. 4a(2) reaches deployers and non-high-risk systems, on six cumulative conditions, and creates no obligation.
  - **Art. 49 was not amended.** The registration burden was reduced by deleting Annex VIII Section B points 7 and 9.
- Additional detail recovered from the enacted text and now documented: the deferral covers **Chapter III Sections 1, 2 and 3 only, expressly excepting Art. 6(5)**; Arts. 102-110 applied from **27 July 2026**; Art. 111(2) grandfathering was re-keyed to the date of application of Chapter III; Art. 111(1) and the 2030-12-31 Annex X deadline were **not** amended; Annex I Section A point 1 was deleted and machinery moved to Annex I Section B; Art. 75(1) gives the AI Office **exclusive** competence over same-undertaking GPAI-based systems and VLOP/VLOSE-integrated systems.

### Known open items
- Whether **Chapter III Section 5** (Arts. 40-49: standards, conformity assessment, certificates, registration) falls outside the deferral and therefore applies from 2026-08-02. This is an interpretation question, not a sourcing gap, and is flagged in `application-dates.md` and the regulatory watchlist.
- Retention periods and thresholds in `obligations-by-role.md` are simplified and not individually verified.

### Maintainer note
- EUR-Lex web pages return HTTP 202 with an empty body to automated clients. The Publications Office CELLAR endpoint is the reliable programmatic route: `curl -H "Accept: application/xhtml+xml" http://publications.europa.eu/resource/celex/32026R1744`

## [0.2.0] - 2026-02-17

### Added
- `HOW-TO-USE.md` with 3 usage modes (library, copilot, project-embed)
- `agents/` pack:
  - `agents/CLAUDE.md`
  - `agents/AGENTS.md`
  - `agents/SYSTEM-PROMPT.md`
  - `agents/OUTPUT-FORMAT.md`
  - `agents/TASK-TEMPLATES.md`
- `starter-pack/` controls:
  - `starter-pack/compliance-gate.md`
  - `starter-pack/dpia-minimum.md`
  - `starter-pack/ai-act-classification-check.md`
  - `starter-pack/claim-source-register.csv`
- `intake/use-case-template.md` for structured project intake

### Changed
- Updated `README.md` to surface AI integration and embed options

## [0.1.0] - 2026-02-17

### Added
- Initial release
- EU AI Act risk classification quick reference
- GDPR lawful basis decision tree for AI/ML processing
- DPIA template for AI systems
- README, CONTRIBUTING, and LICENCE files
