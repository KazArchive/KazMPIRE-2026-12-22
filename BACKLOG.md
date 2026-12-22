# KazMPIRE discovery backlog

This is a collection of research, earlier decisions, operating obligations and ideas. Inclusion does not authorise implementation. Review each proposal against the current product vision before it returns to GitHub Issues. Preserve confirmed decisions unless explicitly revised.

[Browse by topic](#browse-by-topic) · [Legacy material](#original-live-application-backlog) · [Vouch research](#vouch-research)

## How to use this backlog

1. Start with the experience KazMPIRE should give someone. Look up related records by topic.
2. Compare the original intent, live behaviour and alternatives. Identify conflicts, costs and unanswered questions.
3. Agree on the scope and acceptance checks. Only then put committed work and its verified prerequisites into the active timeline.

**Snapshot taken 22 December 2026.** K numbers identify the original issues in iamkazng/KazMPIRE. States, labels, checkboxes and links below describe the earlier timeline. They do not indicate current readiness or completion. Technical dependencies are historical and need review before reuse.

## Decisions and obligations to retain

- **[K7](#k7)** covers production protection. Moving this record changes no branch rules.
- **K119 and K165–K170** preserve approved birthday perks. The larger-group pass still depends on profitability and owner approval.
- **K75, K76 and K105** retain Nearby Gems and Vouch. Their proposed mechanics remain open to review.
- **K46, K61 and K171–K179** preserve the two-source migration and customer continuity requirements. No data transfer or cutover is authorised here.
- **K131 and K132** preserve explicit exclusions. Archiving other items does not reject them.

## Browse by topic

[All archived issue titles](#previous-timeline-index)

- [Original live application backlog](#original-live-application-backlog) covers all 25 sections from the private repository.
- [Vouch research](#vouch-research) compares the reference product with the earlier ideas.

- [Application, identity and access](#application-identity-and-access) (15)
- [Delivery, migration and recovery](#delivery-migration-and-recovery) (14)
- [Outside, cinema and venue discovery](#outside-cinema-and-venue-discovery) (20)
- [Booking, settlement and refunds](#booking-settlement-and-refunds) (18)
- [Pocket, passes and account recovery](#pocket-passes-and-account-recovery) (17)
- [Entry, food and fulfilment](#entry-food-and-fulfilment) (12)
- [Guest help, communication and publishing](#guest-help-communication-and-publishing) (8)
- [Circle, hosting and trust](#circle-hosting-and-trust) (23)
- [Pools, Offers, Prices and local commerce](#pools-offers-prices-and-local-commerce) (11)
- [Celebrations and sharing](#celebrations-and-sharing) (12)
- [Backstage, brands and partners](#backstage-brands-and-partners) (13)
- [Expansion and native passes](#expansion-and-native-passes) (4)
- [Recorded exclusions](#recorded-exclusions) (2)
- [WordPress and live-site migration](#wordpress-and-live-site-migration) (9)
- [Previous timeline index](#previous-timeline-index) (1)

## Application, identity and access

<a id="k1"></a>

### K1 · Establish a reproducible KazMPIRE application build

K1 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Dependents**  [K49](#k49), [K6](#k6), [K3](#k3), [K2](#k2)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> A clean checkout starts locally, runs automated checks and produces a deployable build without production credentials. Document the commands and confirm failure stops deployment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-00 · package.json

<a id="k2"></a>

### K2 · Represent organisations, local time and money consistently

K2 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K1](#k1)

**Dependents**  [K175](#k175), [K58](#k58), [K10](#k10), [K4](#k4)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Round-trip a Lagos booking with its organisation, currency, integer minor units and local schedule. Reject mismatched ownership and preserve it through a migration.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-02 · DECISIONS §A2–4

<a id="k3"></a>

### K3 · Navigate Outside, Circle and Pocket on mobile and desktop

K3 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K1](#k1)

**Dependents**  [K152](#k152), [K134](#k134), [K127](#k127), [K57](#k57), [K56](#k56), [K40](#k40), [K17](#k17), [K16](#k16), [K15](#k15), [K14](#k14), [K13](#k13)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Switch rooms, reopen a detail and return to the previous scroll position with Back. Check day and night modes, focus, zoom, reduced motion and an unknown link. Keep the KazMPIRE mark legible.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live home · ROADMAP F-01, B-12 · BACKLOG lines 8,113–123,257,262–264,270–271

<a id="k4"></a>

### K4 · Sign in by email and return to the interrupted task

K4 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K2](#k2)

**Dependents**  [K170](#k170), [K119](#k119), [K114](#k114), [K64](#k64), [K63](#k63), [K50](#k50), [K39](#k39), [K38](#k38), [K23](#k23), [K5](#k5)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Verify one-time code and magic-link journeys, expiry, cancellation and sign-out. Preserve the selected outing without requiring an account to browse.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-02 · auth.repo.ts

<a id="k5"></a>

### K5 · Limit staff and partner actions by role and organisation

K5 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K4](#k4)

**Dependents**  [K162](#k162), [K154](#k154), [K107](#k107), [K40](#k40), [K24](#k24), [K20](#k20), [K9](#k9)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test founder, staff, gate and guest permissions with two organisations. A denied operation changes nothing. Audit every privileged change and verify revocation.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A3 · BACKLOG lines 11–14,55,104–108

<a id="k16"></a>

### K16 · Respect guest consent and tracking preferences

K16 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K3](#k3)

**Dependents**  [K170](#k170), [K119](#k119), [K129](#k129), [K123](#k123), [K120](#k120), [K61](#k61), [K53](#k53)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Compare essential-only, opt-in and withdrawn consent. Keep pass access available in all cases and verify optional tracking follows the current choice. Expose privacy, refund and support information.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live consent banner · ROADMAP F-07

<a id="k38"></a>

### K38 · Manage devices, account export and deletion

K38 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K4](#k4)

**Dependents**  [K154](#k154), [K61](#k61)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> List sessions, revoke another device and verify access ends. Test account export and deletion requests with retained booking obligations and a shared browser.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 34,39 · auth.repo.ts

<a id="k57"></a>

### K57 · Check navigation, product vocabulary and local copy

K57 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K3](#k3)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Review room names, guest actions, contextual hints, focus and long labels. Exercise copy checks on accepted and retired wording. Check a failed route and low-motion transitions.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A7, §A10–11 · BACKLOG lines 140–144,165–167,252,282

<a id="k63"></a>

### K63 · Link phone and WhatsApp sign-in to existing bookings

K63 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K4](#k4), [K61](#k61)

**Dependents**  [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test a new number, recovery, expiry and an identity already in use. Preserve existing passes and email access across linking and cancellation.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №24 · ROADMAP F-11

<a id="k64"></a>

### K64 · Link Google and Apple sign-in without splitting accounts

K64 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K4](#k4), [K61](#k61)

**Dependents**  [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Exercise both providers, denied consent and recovery. Require proof before merging identities, including relay addresses. Existing bookings remain accessible.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №24 · ROADMAP F-11

<a id="k127"></a>

### K127 · Evaluate the Lagos streetscape and room navigation concepts

K127 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K3](#k3)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare the road, curbs, room transitions, seasonal effects, compact dock and dismissible tips on a narrow screen. Check contrast, reduced motion, loading cost and navigation clarity.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 113–123,257,262–264,270–271,282

<a id="k134"></a>

### K134 · Review accessible controls outside checkout

K134 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K3](#k3)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Check saved-state announcements, target sizes, staff sign-in labels, search names and billboard motion with keyboard and screen reader. Record observed failures separately from untested cases.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №94

<a id="k152"></a>

### K152 · Keep discovery usable on weak connections

K152 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K3](#k3)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Measure first load on a throttled mobile connection, suppress heavy media in data-saving mode and test network errors, offline fallback, forbidden pages and retry limits.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 246 · ErrorBoundary.tsx

<a id="k154"></a>

### K154 · Review delegated device access for trusted teams

K154 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K5](#k5), [K38](#k38)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare explicit delegation with independent staff accounts. Require scoped permissions, audit, expiry and immediate revocation with no sharing of personal sign-in secrets.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 281

<a id="k162"></a>

### K162 · Verify access, payment and guest-data boundaries before release

K162 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K19](#k19), [K5](#k5)

**Dependents**  [K61](#k61)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Use isolated fixtures to check role restrictions, duplicate actions, payment reconciliation, private links and consented data retention. Record redacted outcomes and unresolved gaps.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP B-04 · DECISIONS §B

## Delivery, migration and recovery

<a id="k6"></a>

### K6 · Isolate preview deployments and rehearse rollback

K6 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K1](#k1)

**Dependents**  [K161](#k161), [K153](#k153), [K59](#k59), [K58](#k58), [K8](#k8)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Deploy a harmless preview, verify that production data is unaffected, then restore the previous build. Test old and new assets across the switch, missing files, offline reopen and bounded startup retry.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-08a/b · issue №80, issue №95, issue №103 · releases
>
> ### [Approved promotion policy](#k7)
> Automatically deploy isolated previews for eligible PRs. Run automated tests and build checks on every PR. Once stable checks exist, make them required on main before permitting production promotion. Test a failing check, a passing PR and an isolated rollback. Never give untrusted preview code production credentials.

<a id="k7"></a>

### K7 · Require owner-controlled promotion through pull requests

K7 · iamkazng · opened 2026-12-22 · completed · closed at capture · improvement

**Dependents**  [K8](#k8)

> A maintainer decision is needed. Record the answer here and review the linked work.
>
> ### Acceptance check
> Choose required reviews and checks for each protected branch, including emergency recovery. Confirm the decision against the actual deployment branches before enabling rules.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №13

**Comment by iamkazng · 2026-12-22T11:01:28Z**

> Owner approved on 22 December 2026 in the KazMPIRE planning conversation. Only the owner may merge to main, including an agent using owner authority with explicit approval for that merge. Use an owner-merged revert PR for emergencies. No direct pushes, force pushes, deletions or mandatory second reviewer. Active rulesets 30211135 and 30211137 were verified on main. GitHub cannot distinguish an agent sharing the owner’s credentials. No CI jobs or deployments exist yet. Require passing checks when available and isolate automatic previews under #6. Production promotion and rollback require explicit authorisation under #61.

<a id="k8"></a>

### K8 · Skip deployment for documentation-only edits

K8 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K7](#k7), [K6](#k6)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Prove an approved documentation-only edit skips the build while mixed edits, build inputs and unknown paths still run it. Keep repository checks active.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №38
>
> ### [Approved promotion policy](#k7)
> Documentation-only PRs still need a successful required check. Ensure a skipped deployment cannot leave the PR waiting indefinitely for a required result.

<a id="k46"></a>

### K46 · Define the WordPress and live-site migration scope

K46 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Dependents**  [K174](#k174), [K173](#k173), [K172](#k172), [K171](#k171), [K61](#k61)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Produce aggregate counts and unresolved categories for orders, contact permissions, payouts and historical host attribution. Preserve opt-outs. Document a reversible reconciliation test without changing live records.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №30 · BACKLOG lines 202,308–310
>
> ### Two independent sources
> List the records to retain, reconcile, exclude or review from WordPress and the current live application. Document the approved custodians, storage, retention and recovery requirements. This is the scope definition only. Source verification is tracked by #171 and #172, matching and privacy by #173 and #174, and the rehearsals and final transfer by #175 through #179. No production transfer is implied by closing this inventory task.

<a id="k47"></a>

### K47 · Preserve public discovery links and search metadata

K47 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K10](#k10)

**Dependents**  [K61](#k61), [K130](#k130)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Test representative legacy links, canonical URLs, sitemap, robots, structured facts and social previews. Avoid loops, private pages and invented times. Check a retired listing and a shared date.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 204–205,296,307 · app.ts

<a id="k48"></a>

### K48 · Bound catalogue, order and gate queries and clear expired records

K48 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K20](#k20), [K24](#k24), [K13](#k13)

**Dependents**  [K71](#k71), [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Measure representative large lists before and after pagination and expiry cleanup. Retain audit history, back-navigation state, valid legal links and authoritative checkout checks.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №22 · ROADMAP B-06

<a id="k49"></a>

### K49 · Check issue dependencies and resume interrupted work

K49 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K1](#k1)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Detect missing labels, inconsistent prerequisites and cycles. Reopen a simulated interrupted task, recompute readiness and verify the original request without duplicating work.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №32, issue №48–54, issue №56

<a id="k58"></a>

### K58 · Prove data recovery and reversible schema changes

K58 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K2](#k2), [K6](#k6)

**Dependents**  [K178](#k178), [K61](#k61)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Restore an isolated backup and compare counts and sample relationships. Run old and new clients during migration, exercise rollback and verify alerts on failure.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §B8–10 · BACKLOG lines 252

<a id="k59"></a>

### K59 · Keep cinema, meal and sponsored booking regression checks stable

K59 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K32](#k32), [K35](#k35), [K12](#k12), [K11](#k11), [K6](#k6)

**Dependents**  [K61](#k61)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Repeat isolated browser checks for date switches, mixed orders, sponsor retries and unavailable trailers. Bound startup time and retain useful failure output without guest data.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №20, issue №43, issue №45 · ROADMAP B-02, B-13

<a id="k60"></a>

### K60 · Check continuity for existing social and booking journeys

K60 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K36](#k36), [K35](#k35), [K53](#k53), [K56](#k56), [K37](#k37), [K28](#k28), [K34](#k34), [K55](#k55), [K51](#k51)

**Dependents**  [K61](#k61)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Walk through guest purchase, sponsored and reserved orders, host attribution, pass claim and installed access on preview. Record any intentionally retired behaviour and owner approval.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-09, F-16
>
> ### Evidence review before promotion
> For each changed journey, compare current owner decisions, documented defaults, actual implementation and observed outcomes. Record any conflict with its source and resolve it before treating that behaviour as accepted. Include an expired sponsor link, a partially paid Reserve, a multi-pass claim, a change in host tier and an offline redemption. Distinguish observed behaviour from proposed experiments.

<a id="k61"></a>

### K61 · Review evidence before switching the public application

K61 · iamkazng · opened 2026-12-22 · open at capture · improvement, ready-for-human

**Prerequisites**  [K178](#k178), [K38](#k38), [K33](#k33), [K40](#k40), [K23](#k23), [K43](#k43), [K47](#k47), [K161](#k161), [K162](#k162), [K29](#k29), [K44](#k44), [K16](#k16), [K58](#k58), [K46](#k46), [K59](#k59), [K60](#k60)

**Dependents**  [K179](#k179), [K65](#k65), [K64](#k64), [K63](#k63), [K62](#k62)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Check old links, consent, outstanding bookings, operational access, compatible assets and rollback rehearsal. List unresolved risks and obtain a separate release decision. This issue does not authorise a switch.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-08b · issue №30 · releases
>
> ### [Approved promotion policy](#k7)
> Only the owner or an agent explicitly authorised for that specific action may merge or promote to production or roll back. Verify required checks are enforced, zero second-person approvals are required, and the owner can use a revert PR for emergency recovery. No direct push, force push or deletion. Confirm actual deployment branch protections before enabling production.
>
> ### Migration readiness
> Require the two-source reconciliation and rollback evidence in #178 before approving any switch. Confirm active passes, guest access, suppression lists, outstanding obligations and writes arriving during cutover. A sign-off here does not itself migrate data. Use #179 to perform and verify the authorised change.

<a id="k71"></a>

### K71 · Assess database growth against measured workloads

K71 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K48](#k48)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare current query costs, latency and restore time against projected loads. Define a migration threshold and a rollback test before choosing another datastore.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №28 · ROADMAP F-14

<a id="k153"></a>

### K153 · Evaluate staged launch readiness and recovery criteria

K153 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K6](#k6)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Rehearse a limited rollout, expansion and hold decision against synthetic demand, fulfilment capacity and failure signals. Record stop conditions and rollback ownership.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 69,80–84,252

<a id="k161"></a>

### K161 · Keep preview validation and release evidence reproducible

K161 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K6](#k6)

**Dependents**  [K61](#k61)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Check a known release, isolated preview, build provenance and recovery instructions. Verify documentation-only changes preserve release evidence and no private diagnostic or obsolete build input is published.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №17, issue №38, issue №80, issue №95, issue №103 · releases

## Outside, cinema and venue discovery

<a id="k10"></a>

### K10 · Show available Lagos outings and hide empty categories

K10 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K2](#k2)

**Dependents**  [K157](#k157), [K83](#k83), [K75](#k75), [K72](#k72), [K50](#k50), [K47](#k47), [K44](#k44), [K39](#k39), [K17](#k17), [K14](#k14), [K13](#k13), [K12](#k12), [K11](#k11)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Render configured highlights, categories and dates. Distinguish sold out, upcoming, unavailable and stale inventory. Deduplicate cards and show a recoverable empty state.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Outside · ROADMAP F-03 · BACKLOG lines 17,80–84,249

<a id="k11"></a>

### K11 · Choose a film, cinema, date and screening

K11 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K10](#k10)

**Dependents**  [K156](#k156), [K80](#k80), [K79](#k79), [K77](#k77), [K59](#k59)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Compare two films across two dates. Each shows only its own upcoming times and hall. Handle a date with no remaining screenings and retain selection when opening details.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Outside · ROADMAP B-09, B-10 · issue №20

<a id="k12"></a>

### K12 · Separate Overnight Movies editions and their lineups

K12 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K10](#k10)

**Dependents**  [K82](#k82), [K81](#k81), [K59](#k59)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Switch between Nollywood and Hollywood editions and verify the date, films, venue, games and included refreshments follow the selection. Omit unconfirmed inclusions and stale copy.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP B-11 · BACKLOG lines 153,310,313

<a id="k13"></a>

### K13 · Search Lagos and resume browsing without losing filters

K13 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K3](#k3), [K10](#k10)

**Dependents**  [K76](#k76), [K48](#k48)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Search films, dates and venues, clear a no-result query, then return from a result. Reuse fresh catalogue data and recheck inventory at purchase.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Search Lagos · issue №22

<a id="k14"></a>

### K14 · Browse the Lagos billboard and play trailers accessibly

K14 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K10](#k10), [K3](#k3)

**Dependents**  [K78](#k78)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Navigate slides without autoplay, open and dismiss a trailer by keyboard, and recover when media is unavailable. Verify the correct title and poster on each slide.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live billboard · BillboardTrailerPlayer.tsx · issue №45

<a id="k15"></a>

### K15 · Show local conditions without blocking discovery

K15 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K3](#k3)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Open and dismiss the Lagos weather panel. Verify a delayed or unavailable weather service leaves search and room navigation usable.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live header · BACKLOG lines 263

<a id="k75"></a>

### K75 · Adapt venue, cinema and brand pages to their inventory

K75 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K10](#k10)

**Dependents**  [K112](#k112), [K97](#k97), [K84](#k84)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare showtimes, rentals, offers, menus and Nearby Gems. Hide empty sections and check transport, parking and accessibility information.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 58–60,139

<a id="k76"></a>

### K76 · Find Nearby Gems by area, occasion and budget

K76 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K13](#k13)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare corridor selection with coarse location, refusal and hidden home or work areas. Exercise mood, budget and month filters with no matches.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 19,24,166,197,221,230

<a id="k77"></a>

### K77 · Compare films and explore franchise watch orders

K77 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K11](#k11)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Check cast, soundtrack, related titles, consensus and viewing order. Distinguish audience scores from editorial opinion and verified facts.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 128,196,221,304

<a id="k78"></a>

### K78 · Review trailer metadata and recaps before publication

K78 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K14](#k14)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Use authorised sources, flag stale matches for review and test missing video with a poster-only fallback on slow connections.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 221

<a id="k79"></a>

### K79 · Offer spoiler-safe cinema and travel guidance

K79 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K11](#k11)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Prototype quiet breaks, content cues, credits alerts, streaming availability and travel estimates. Mark unknown timing and allow alerts to be disabled.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 220

<a id="k80"></a>

### K80 · Accept verified cinema schedules directly

K80 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K11](#k11), [K65](#k65)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test submission, editorial approval, last-verified time, guest corrections and withdrawal. Use authorised feeds only.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 221

<a id="k81"></a>

### K81 · Open additional dates and halls based on demand

K81 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K12](#k12), [K44](#k44)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate paid and waitlist thresholds, priority windows and pending hall confirmation. Never sell unconfirmed capacity.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 218

<a id="k82"></a>

### K82 · Run a ticket-holder film vote and pre-show games

K82 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K12](#k12), [K21](#k21)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Check one ballot per pass, transfers, cutoff, tied votes, public totals, cleared films, trivia and prize fulfilment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 219

<a id="k83"></a>

### K83 · Evaluate new outing formats and holiday schedules

K83 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K10](#k10)

**Dependents**  [K143](#k143)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare sports, rooftops, beach outings, group watch parties, mystery screenings and giveback events. Define quota, proof, kitchen availability and location reveal rules.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 18,69,222–223

<a id="k84"></a>

### K84 · Evaluate verified stays and overnight rest bundles

K84 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K75](#k75)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test interest, host verification, readiness, check-in limits, travel time and disclosed charges before offering day-rest or weekend packages.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 18,164,222,303

<a id="k96"></a>

### K96 · Assemble an outing before and after checkout

K96 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K17](#k17)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Add activities before, during and after an event. Show schedule conflicts, separate fulfilment owners and preserve the original pass when declining extras.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 27,173–176,228

<a id="k143"></a>

### K143 · Assess parent-managed school excursions

K143 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K83](#k83)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Review guardian authorisation, chaperone capacity, group arrival and cancellation with no child accounts. Require safeguarding review before any pilot.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 222

<a id="k156"></a>

### K156 · Compare quiet seating, group zones and table availability

K156 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K11](#k11)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test quiet and social preferences, accessible alternatives, group size and minimum spend. Prevent implied seat guarantees where inventory is unassigned.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 228

<a id="k157"></a>

### K157 · Collect interest in an unserved city

K157 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K10](#k10)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Switch between a supported city, an area and an unserved city. Keep existing bookings intact, offer optional notification and avoid showing fictional inventory.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 44,221

## Booking, settlement and refunds

<a id="k17"></a>

### K17 · Build a guest booking without a sign-in wall

K17 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K3](#k3), [K10](#k10)

**Dependents**  [K160](#k160), [K140](#k140), [K101](#k101), [K96](#k96), [K43](#k43), [K41](#k41), [K31](#k31), [K18](#k18)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Select a date and ticket quantity, edit guest details and inspect the full total before payment. Keep valid inputs on a date change, reject stale prices and identify missing fields accessibly.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-04, B-13 · BACKLOG lines 200,234,277

<a id="k18"></a>

### K18 · Hold inventory once and recover an expired checkout

K18 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K17](#k17)

**Dependents**  [K139](#k139), [K86](#k86), [K19](#k19)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Compete for the last seat, retry a submission and expire a hold. Only one order can win. Recheck price and availability before relocking, preserving valid guest choices.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-04 · orders.repo.ts · BACKLOG lines 200

<a id="k19"></a>

### K19 · Confirm payment once across supported payment methods

K19 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K18](#k18)

**Dependents**  [K168](#k168), [K162](#k162), [K136](#k136), [K93](#k93), [K43](#k43), [K36](#k36), [K35](#k35), [K28](#k28), [K26](#k26), [K21](#k21), [K20](#k20)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> When bank transfer is enabled show it alone. Verify the Paystack fallback when disabled. Pending and failed attempts issue nothing. Repeated confirmation records a single settlement.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A15 · issue №100 · ROADMAP B-03

<a id="k20"></a>

### K20 · Review manual orders, transfer approvals and reversals

K20 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K5](#k5), [K19](#k19)

**Dependents**  [K141](#k141), [K137](#k137), [K100](#k100), [K55](#k55), [K48](#k48), [K29](#k29)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Create an authorised manual booking, approve once, void, park and restore a record. Check inventory, payment state and audit history after each action, including a duplicate request.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · AdminView.tsx · orders.repo.ts · PR 112

<a id="k26"></a>

### K26 · Deliver receipts and track transactional message retries

K26 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K19](#k19)

**Dependents**  [K129](#k129), [K86](#k86), [K85](#k85), [K45](#k45), [K27](#k27)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Match a receipt to one paid order. Separate booking, recovery, reminder and commercial preferences. A delivery failure remains visible and a retry cannot duplicate a successful send.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A13 · BACKLOG lines 74–76,129

<a id="k27"></a>

### K27 · Verify the complete payment, receipt and physical entry journey

K27 · iamkazng · opened 2026-12-22 · open at capture · improvement, ready-for-human

**Prerequisites**  [K24](#k24), [K26](#k26)

**Dependents**  [K30](#k30)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Review authorised evidence for email access, settlement, receipt and one actual admission. Distinguish simulation from real evidence. Record only redacted outcomes and gaps. Do not initiate a payment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №16

<a id="k28"></a>

### K28 · Reserve an eligible outing and collect the remaining balance

K28 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K19](#k19)

**Dependents**  [K60](#k60), [K30](#k30)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Check the 10% deposit, eligibility exclusions, balance deadline, reminders and release of an expired hold. A deposit alone never grants entry. Repeated balance confirmation issues passes once.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A14 · BACKLOG lines 51,234,273,297
>
> ### Boundary cases from the legacy rules
> Check the default seven-day deadline against the 72-hour pre-event cutoff. Keep Offers and Payday ineligible. Count reserved passes, not orders, for the two-pass limit per guest and date and the 25% capacity limit. Test multi-pass and concurrent reservations, early recall versus normal expiry, repeat forfeitures and a late transfer. Keep the deposit out of host earnings and reject cashback on the deposit. Verify the approved refund or credit treatment for each expiry path. A deposit payment alone must never be interpreted as fully paid admission in migration.

<a id="k29"></a>

### K29 · Reconcile cancellations, late payments and refunds

K29 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K21](#k21), [K20](#k20)

**Dependents**  [K87](#k87), [K61](#k61), [K30](#k30)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test a cancellation before settlement, a late arrival after expiry and a refunded order. Match inventory and pass validity to each outcome and prevent double reimbursement.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP B-03 · issue №31

<a id="k30"></a>

### K30 · Reconcile Reserve, refunds and offline entry with operations

K30 · iamkazng · opened 2026-12-22 · open at capture · improvement, ready-for-human

**Prerequisites**  [K25](#k25), [K29](#k29), [K28](#k28), [K27](#k27)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Review separate, redacted evidence for deposits, balances, late payment, refunds and two-device sync. Record unknowns without moving funds or contacting guests.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №31

<a id="k35"></a>

### K35 · Let a sponsor pay for another guest’s booking

K35 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K19](#k19)

**Dependents**  [K60](#k60), [K135](#k135), [K59](#k59)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Reopen a Pay For Me link after expiry, recheck the total and complete each supported payment route in test mode. Preserve the intended beneficiary and make a settled link read-only.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP B-13 · BACKLOG lines 50 · issue №20, issue №94
>
> ### Separate expiry clocks
> The sponsor link expires at the earlier of order expiry and its configured lifetime. Default to six hours. A seat hold can expire first. Recheck availability for a valid link with an expired hold. Reject an expired link and never move the pass to the sponsor.

<a id="k43"></a>

### K43 · Verify checkout with keyboards, assistive technology and mobile browsers

K43 · iamkazng · opened 2026-12-22 · open at capture · improvement, ready-for-human

**Prerequisites**  [K19](#k19), [K17](#k17)

**Dependents**  [K61](#k61)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Record browser and device coverage for focus order, errors, date and quantity controls, zoom, screen-reader announcements and payment return. Separate automated results from manual evidence.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №39, issue №94

<a id="k86"></a>

### K86 · Evaluate consented checkout recovery messages

K86 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K18](#k18), [K26](#k26)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate abandonment, expired availability, frequency limits and return to checkout. Stop on purchase or withdrawal. Use test messages only.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 201

<a id="k100"></a>

### K100 · Review configurable fees, tax and settlement reporting

K100 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K20](#k20)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Reconcile sample fees, turnover, refunds and margin warnings. Require current professional review before activating any tax change.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 66,155,266,302

<a id="k135"></a>

### K135 · Follow a sponsor short link through a fresh browser

K135 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K35](#k35)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Open a valid link in a clean session, follow the redirect and assert the intended order and amount before simulated payment. Keep expired links distinct. Existing separate checks do not establish this whole journey.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №94, issue №20 · qa-browser.mjs · qa-e2e.mjs

<a id="k139"></a>

### K139 · Offer released seats to the next eligible guest

K139 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K18](#k18), [K44](#k44)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate a queue, time-limited first claim, simultaneous acceptance and expiry. Never oversell or imply availability to the next person before release.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 234

<a id="k140"></a>

### K140 · Poll a group about dates before a multi-date booking

K140 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K17](#k17), [K50](#k50)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Collect preferences privately, recheck capacity per date and display an itemised cart. A vote or abandoned cart must not grant entry.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 234

<a id="k141"></a>

### K141 · Help guests with transfers still pending at expiry

K141 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K20](#k20)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Model a transfer in flight, grace period, manual evidence review and late resolution. Confirm a receipt or refund exactly once and avoid premature admission.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 234

<a id="k160"></a>

### K160 · Compare scheduled pricing, group benefits and flexible passes

K160 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K17](#k17)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Show a fee-inclusive quote across a price boundary, changing guest count and an optional flexibility benefit. Explain deadlines and avoid implying insurance.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 234,277

## Pocket, passes and account recovery

<a id="k164"></a>

### K164 · Pocket · Verify the complete guest and account journey

K164 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K133](#k133), [K37](#k37), [K36](#k36), [K34](#k34), [K33](#k33), [K23](#k23)

**Sub-issues**  [K22](#k22), [K23](#k23), [K33](#k33), [K34](#k34), [K36](#k36), [K37](#k37), [K39](#k39), [K133](#k133)

> Track Pocket across devices, from guest access to recovery, order history, sharing, rewards, saved outings and offline use. See #163 for the wider timeline.
>
> ### Acceptance check
> Follow a test purchase from the original guest browser to a verified second device. Check order history, pass ownership, rewards and saved items, reconnect after offline use, then sign out on the shared device. Record any intentional differences from the legacy journey. Deferred ideas remain independent of this check.
>
> ### Evidence
> Live guest Pocket on 22 December 2026 · legacy snapshot `af3df6b` · PocketPanels.tsx, PocketAccountPanel.tsx, PocketRewardsPanel.tsx and legacy issue №77.

<a id="k21"></a>

### K21 · Issue one scannable pass per paid admission

K21 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K19](#k19)

**Dependents**  [K169](#k169), [K87](#k87), [K82](#k82), [K51](#k51), [K34](#k34), [K29](#k29), [K24](#k24), [K22](#k22)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> For a multi-guest order issue distinct passes once. Match the selected date, venue and edition, make fallback codes readable and refuse admission on an unpaid order.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-04 · BACKLOG lines 187,250,258,272
>
> ### Credential compatibility
> Use separate five-digit Pass Codes and Food Codes, preserving leading zeroes and schedule scope. Test old and new credentials with the correct station. Legacy schema comments disagree with the issuer and observed format. Neither code substitutes for an order reference or collection credential for a different service.

<a id="k22"></a>

### K22 · Open purchased passes as a guest on the original device

K22 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K21](#k21)

**Dependents**  [K90](#k90), [K89](#k89), [K37](#k37), [K33](#k33), [K23](#k23)

**Parent**  [K164](#k164)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Reopen Pocket after checkout, refresh and switch tabs. Distinguish guest access, signed-in access and unavailable data. Show the correct edition and support multiple passes without clipping.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №77 · BACKLOG lines 35,207,241,265

<a id="k23"></a>

### K23 · Recover a booking on another device

K23 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K4](#k4), [K22](#k22)

**Dependents**  [K177](#k177), [K164](#k164), [K61](#k61)

**Parent**  [K164](#k164)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Verify ownership through the booking email, reopen the right passes and retain the guest journey on cancellation. A different account cannot see the order.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A14 · PocketAccountPanel.tsx

<a id="k33"></a>

### K33 · Track orders through pending, paid and cancelled states

K33 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K22](#k22)

**Dependents**  [K164](#k164), [K61](#k61)

**Parent**  [K164](#k164)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Open an order from Pocket, check receipts and expiry, cancel an eligible pending order and confirm historical orders remain readable without exposing another guest’s data.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Pocket · BACKLOG lines 36,265

<a id="k34"></a>

### K34 · Share and claim individual passes safely

K34 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K21](#k21)

**Dependents**  [K177](#k177), [K164](#k164), [K158](#k158), [K88](#k88), [K60](#k60)

**Parent**  [K164](#k164)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Transfer one pass from a group, check recipient access and prior-holder invalidation, enforce the transfer cap and cutoff, and test recall and repeated claims. Display who retains meal entitlements.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A14 · BACKLOG lines 49,299
>
> ### Transfer boundaries
> Test the two-transfer lifetime limit and the two-hour pre-event cutoff. On claim, invalidate the prior credential, verify the new holder and preserve the original buyer’s receipt. Check Hangout attendance separately from consent to connect in My Circle.

<a id="k36"></a>

### K36 · Track earned cashback without stacking incentives

K36 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K19](#k19), [K24](#k24)

**Dependents**  [K60](#k60), [K164](#k164), [K142](#k142), [K54](#k54)

**Parent**  [K164](#k164)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Verify first and subsequent eligible passes, delayed credit after the event, reversal, expiry and display in Pocket. Exclude self-referral and incompatible rewards. Never present cashback as withdrawable cash.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A14 · BACKLOG lines 38,66,152,273
>
> ### Correct the timing and prove accrual
> The legacy decision uses 24 hours after the event, not the time of admission. Verify zero on the first direct pass, 1% on eligible additional passes and direct food orders, 90-day expiry, and reversal. Show the actual ledger credit and subsequent unlock in an isolated test. A read endpoint or a configured rate alone cannot establish that a credit was issued.

<a id="k37"></a>

### K37 · Keep passes available after installation and loss of signal

K37 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K22](#k22)

**Dependents**  [K164](#k164), [K60](#k60)

**Parent**  [K164](#k164)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Test Android install, iOS instructions, dismissal, offline reopen and reconnection. Show freshness and remove stale local data on sign-out or device cleanup.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-16 · BACKLOG lines 34,79

<a id="k39"></a>

### K39 · Save outings and restore the selected date

K39 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K10](#k10), [K4](#k4)

**Dependents**  [K133](#k133), [K94](#k94), [K85](#k85)

**Parent**  [K164](#k164)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Save two dates for one experience, revisit after login and remove one selection. Verify signed-out prompts and expired dates without silently substituting a different date.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Pocket · issue №94 · BACKLOG lines 37

<a id="k66"></a>

### K66 · Validate rotating pass protection with offline fallback

K66 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K25](#k25), [K24](#k24)

**Dependents**  [K70](#k70), [K69](#k69), [K68](#k68)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Check a changing pass online and offline, limited clock drift, accessibility fallback, replay rejection and reconciliation. Record rollout criteria before enabling the feature.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №26 · ROADMAP F-15

<a id="k87"></a>

### K87 · Evaluate date swaps and official pass re-release

K87 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K29](#k29), [K21](#k21)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare date and guest swaps against transfer limits, inventory and refund rights. Invalidate prior credentials after replacement.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 44,69,154

<a id="k88"></a>

### K88 · Gift a pass without exposing other bookings

K88 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K34](#k34)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Preview receipt, acceptance, expiry and cancellation. Explain how a gift differs from ordinary sharing and sponsor payment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 44,49

<a id="k89"></a>

### K89 · Compare stacked passes and a high-contrast scanner view

K89 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K22](#k22)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test multiple passes, glare, enlarged text, live status and accessible alternatives to swiping.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 35,207,241,250,265

<a id="k90"></a>

### K90 · Build a personal arrival schedule with travel reminders

K90 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K22](#k22)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test a multi-stop itinerary, opt-in reminders, rideshare handoff and changed start time without exposing guest location.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 44,139,241

<a id="k133"></a>

### K133 · Reconcile failed signed-in wishlist changes

K133 · iamkazng · opened 2026-12-22 · open at capture · bug, needs-triage

**Prerequisites**  [K39](#k39)

**Dependents**  [K164](#k164)

**Parent**  [K164](#k164)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> The legacy hook updates local state before checking the write response. Simulate rejected add and remove requests. Restore the last confirmed state or indicate an unsynced change, announce the result and preserve guest use.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №94 · useCatalog.ts lines 76–109

<a id="k142"></a>

### K142 · Compare cashback expiry, redemption and clawback rules

K142 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K36](#k36)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate credits earned on different dates, partial use, expiry and a refund. Explain available and reversed amounts with a reproducible ledger.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 234

<a id="k151"></a>

### K151 · Offer a private suggestion box in Pocket

K151 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K40](#k40)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Distinguish feedback from urgent help, show who receives it and let guests submit without publishing their details. Verify acknowledgement and moderation.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 241

## Entry, food and fulfilment

<a id="k24"></a>

### K24 · Admit guests once with a restricted gate scanner

K24 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K5](#k5), [K21](#k21)

**Dependents**  [K117](#k117), [K113](#k113), [K111](#k111), [K74](#k74), [K66](#k66), [K48](#k48), [K36](#k36), [K32](#k32), [K27](#k27), [K25](#k25)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Select the right schedule and scan a valid, duplicate, cancelled and wrong-date pass. Provide a manual fallback, clear results and no access to financial records.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-05 · BACKLOG lines 188,258

<a id="k25"></a>

### K25 · Reconcile offline admission across gate devices

K25 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K24](#k24)

**Dependents**  [K117](#k117), [K137](#k137), [K66](#k66), [K30](#k30)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Use two devices with a prepared manifest, disconnect, scan and reconnect. Record duplicate conflicts explicitly and repeat sync without duplicating attendance. Check stale data and staff navigation.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №31 · BACKLOG lines 79,188,244

<a id="k31"></a>

### K31 · Choose mixed meal quantities independently of ticket count

K31 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K17](#k17)

**Dependents**  [K92](#k92), [K32](#k32)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Order different dishes and proteins in one booking. Change dates and quantities, confirm stock and totals, and disclose unavailable options and substitutions before payment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A14 · BACKLOG lines 42,145

<a id="k32"></a>

### K32 · Separate entry, meal collection and refreshments

K32 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K24](#k24), [K31](#k31)

**Dependents**  [K167](#k167), [K158](#k158), [K138](#k138), [K91](#k91), [K59](#k59)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Verify each station accepts only its credential, handles partial and batch service and reconciles offline duplicates. Collecting food must never consume entry or vice versa.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 187–188,245,259,272 · ROADMAP B-13

<a id="k91"></a>

### K91 · Coordinate advance meal preparation and arrival

K91 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K32](#k32)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Model preorder cutoff, arrival cues, missed collection and substitution. Keep refreshments distinct and suppress prompts after fulfilment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 42,208,245,301

<a id="k92"></a>

### K92 · Evaluate comfort packs, shuttles and celebration extras

K92 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K31](#k31)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Show prices, availability, consent for public shoutouts and fulfilment ownership. Test revoked consent and refunds.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 145,209,236

<a id="k98"></a>

### K98 · Verify pickup and service completion separately from admission

K98 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K97](#k97)

**Dependents**  [K99](#k99)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Exercise delivery and service codes at the right and wrong stations. Retries cannot consume an entry pass.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 54,187,236,258

<a id="k101"></a>

### K101 · Protect confirmed guests when capacity falls

K101 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K17](#k17), [K9](#k9)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Reduce capacity below confirmed attendance. Stop sales, retain bookings and show the discrepancy to staff. Test disruption options and guest notification.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 251

<a id="k117"></a>

### K117 · Retain a verified attendance history for each guest

K117 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K25](#k25), [K24](#k24)

**Dependents**  [K123](#k123), [K121](#k121), [K118](#k118)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Reconcile online and offline check-ins once, distinguish purchases from attendance and ensure cancelled passes and unrelated guests never appear.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · gate.repo.ts · BACKLOG lines 229,285

<a id="k137"></a>

### K137 · Reconcile offline door sales and outage holds

K137 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K20](#k20), [K25](#k25)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test a walk-up sale, paused verification, printable fallback, an offline transfer and reconnect. Close the shift with a reviewable variance report and no duplicated admission.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 245

<a id="k138"></a>

### K138 · Track kitchen quantities, vendor stock and shift tasks

K138 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K32](#k32)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare ordered, prepared and collected packs by variant. Handle substitution, wastage and a late offline sync. Provide a station-specific opening and closing checklist.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 245

<a id="k158"></a>

### K158 · Evaluate transferring a meal separately from admission

K158 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K34](#k34), [K32](#k32)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate partial transfer, claim, recall and collection at different stations. Preserve exactly one collection right per purchased item.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 49

## Guest help, communication and publishing

<a id="k40"></a>

### K40 · Route guest help requests to a staff inbox

K40 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K3](#k3), [K5](#k5)

**Dependents**  [K151](#k151), [K61](#k61)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Send a test request, recover from failure without losing the draft, assign and resolve it in Backstage. Confirm staff access boundaries and guest feedback.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live support drawer · admin.repo.ts

<a id="k41"></a>

### K41 · Open Guest Guide without losing the booking

K41 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K17](#k17)

**Dependents**  [K42](#k42)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> From meal choice, payment and expiry states, open task help and return. Verify selections, remaining time and focus. Check publication separately from deployment.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №18 · ROADMAP F-17

<a id="k42"></a>

### K42 · Publish guest-facing changes separately from release records

K42 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K41](#k41)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Preview and publish the initial launch and patch summary, then withdraw it. Confirm unpublished entries, internal notes and technical details never appear publicly.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №19 · ROADMAP F-18

<a id="k44"></a>

### K44 · Collect waitlist interest and control launch visibility

K44 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K9](#k9), [K10](#k10)

**Dependents**  [K139](#k139), [K81](#k81), [K61](#k61), [K45](#k45)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Verify an unavailable listing can collect consented interest once, the launch gate respects settings on first paint, and only eligible recipients appear for an invitation preview.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP B-07, B-08 · BACKLOG lines 80–84

<a id="k45"></a>

### K45 · Check invitation delivery and retry history

K45 · iamkazng · opened 2026-12-22 · open at capture · improvement, ready-for-human

**Prerequisites**  [K26](#k26), [K44](#k44)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Compare consent records with redacted send results, duplicate suppression and failures. Record gaps without sending invitations or publishing recipient details.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №29

<a id="k85"></a>

### K85 · Notify guests about saved films and changed outings

K85 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K39](#k39), [K26](#k26)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Model new showtimes, delays and cancellations. Check channel consent, quiet hours, fallback, deduplication and opt-out.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 35,75–76,129,198,246

<a id="k129"></a>

### K129 · Evaluate opt-in lifecycle campaigns and conversion reporting

K129 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K26](#k26), [K16](#k16)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate event and seasonal messages, channel preferences, quiet hours, unsubscribe and deduplication. Check aggregate attribution for manual approvals and outbound links without sending campaigns.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 75–76,129,246,301

<a id="k130"></a>

### K130 · Evaluate authorised listings and evergreen discovery pages

K130 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K47](#k47)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Publish a test fixture in accessible HTML and structured data, then withdraw it. Check attribution, canonical links, crawler visibility and removal from authorised partner feeds.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 246,295–296

## Circle, hosting and trust

<a id="k50"></a>

### K50 · Create public or private Hangouts across several dates

K50 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K10](#k10), [K4](#k4)

**Dependents**  [K165](#k165), [K140](#k140), [K103](#k103), [K102](#k102), [K53](#k53), [K52](#k52), [K51](#k51)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> A signed-in host can create a private-by-default or public Hangout without buying a pass. Validate every date, show per-date capacity and preserve existing invitations on edits.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Circle · issue №58, issue №62, issue №66

<a id="k51"></a>

### K51 · Distinguish a free RSVP from ticketed Hangout admission

K51 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K21](#k21), [K50](#k50)

**Dependents**  [K60](#k60), [K54](#k54)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test free RSVP, Join & Get Pass and joining with an existing pass. Preserve date and edition through verification. Count only a valid matching pass once and handle cancellation.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №60, issue №64, issue №67, issue №74

<a id="k52"></a>

### K52 · Resolve permanent host handles and individual invitation links

K52 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K50](#k50)

**Dependents**  [K116](#k116), [K104](#k104), [K54](#k54)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Show only upcoming public Hangouts on the permanent host page. Preserve direct private invitations, attribution and social previews. Test a returning visitor, expired link and preview isolation.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №59, issue №69 · BACKLOG lines 205,315

<a id="k53"></a>

### K53 · Keep My Circle connections separate from attendance

K53 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K16](#k16), [K50](#k50)

**Dependents**  [K108](#k108), [K106](#k106), [K105](#k105), [K104](#k104), [K60](#k60)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Verify explicit consent before creating a connection. Check withdrawal and private visibility. Joining or claiming a pass alone must not publish attendance or create a connection.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live My Circle · DECISIONS §A14 · BACKLOG lines 29,50

<a id="k54"></a>

### K54 · Attribute eligible Host-to-Earn bookings and reverse invalid earnings

K54 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K36](#k36), [K52](#k52), [K51](#k51)

**Dependents**  [K55](#k55)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Compare Social and earning modes. Test self-referral, distinct payers, threshold crossings, late attribution and reversals against the recorded ladder. Explain the result to the host.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A14 · BACKLOG lines 151,237,298
>
> ### Verify the earning event
> Use distinct eligible paid accounts, not seats. Compare two accounts with three, including retroactive recalculation, no self-referral, the configured tier boundaries and cap, and a reversal below threshold. Apply the 30-day last-touch rule. At the qualifying threshold, exclude guest cashback and the host’s own ticket. Verify actual ledger postings once and the 24-hour post-event unlock. Compare against the recorded decision and current configuration, not an older research spreadsheet.

<a id="k55"></a>

### K55 · Review and reconcile host payout requests

K55 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K20](#k20), [K54](#k54)

**Dependents**  [K60](#k60)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Match each request to available earnings. Exercise approval, disputes, failed retries and reversal without creating duplicate payouts. Keep private payment data out of guest views.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · social.repo.ts · BACKLOG lines 163,298
>
> ### Payout eligibility
> Exercise the configured minimum withdrawal, refund and dispute limits, no-show thresholds and available versus pending balances. Test equality at each boundary and a failed payout retry. Use only synthetic funds.

<a id="k102"></a>

### K102 · Simplify Hangout discovery and host setup

K102 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K50](#k50)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Compare a feed of current plans with the creation flow. Keep date, host, count and one clear action visible. Explain earnings inside setup and verify the empty state.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 27,137,316

<a id="k103"></a>

### K103 · Delegate co-host duties and reuse recurring Hangout templates

K103 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K50](#k50)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Check invitation, revocation, date conflicts and cancellation of one occurrence. Cloning must not copy the previous guest list.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 226

<a id="k104"></a>

### K104 · Invite selected connections and share plans externally

K104 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K52](#k52), [K53](#k53)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare first-time and returning hosts. Preview selected recipients, external share destinations and cancellation without sending or revealing private attendance.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 159

<a id="k105"></a>

### K105 · Distinguish Vouch invitations from Sure Plug nominations

K105 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K53](#k53)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare public reading with consented contributions. Keep Vouch distinct from Sure Plug nominations. Evaluate invitations, vouching for a person, Gem, Sure Plug or stay host, and verified buyer feedback. Check duplicate Gem claims and revoked access. Retaining the name does not approve every proposed action.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 44,177–183

<a id="k106"></a>

### K106 · Preview profile visibility and optional stamps

K106 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K53](#k53)

**Dependents**  [K149](#k149), [K115](#k115)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare public, Circle and limited views before saving. Hide attendance, contacts and private activity by default and demonstrate withdrawal.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 29,279

<a id="k107"></a>

### K107 · Review community reports, appeals and disputed listings

K107 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K5](#k5)

**Dependents**  [K112](#k112), [K111](#k111), [K110](#k110), [K108](#k108)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Route price, fulfilment, spam, safety and location reports. Handle independent evidence, appeals, disputed payouts and temporary restrictions without public accusations.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 64,163,230

<a id="k108"></a>

### K108 · Evaluate mutual introductions at an outing

K108 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K107](#k107), [K53](#k53)

**Dependents**  [K155](#k155), [K109](#k109)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test opt-in intent tags, connection cards, silent decline, mutual messaging and blocking. Keep room visibility optional and never rate individuals publicly.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 27,160,227–228

<a id="k109"></a>

### K109 · Evaluate group travel and safe arrival check-ins

K109 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K108](#k108)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Review pickup privacy, driver eligibility, withdrawal, trusted contacts and distress exits. Test a cancelled journey without implying emergency response coverage.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 69,228,230

<a id="k110"></a>

### K110 · Explore moderated local discussions and reviews

K110 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K107](#k107)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare corridor and topic threads, reactions, cross-posting and reports. Require explicit approval before publishing a private review.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 30,161,227

<a id="k111"></a>

### K111 · Collect verified KazMPIRE Guide verdicts

K111 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K107](#k107), [K24](#k24)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test the four choices, issue reasons, duplicate prevention and distinctions across eligible entities. Separate public venue ratings from private interpersonal feedback.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 63,162,184,227

<a id="k112"></a>

### K112 · Report current conditions at a venue

K112 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K107](#k107), [K75](#k75)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test expiring reports on climate, power, sound, service and parking. Handle sparse reports, spam and appeals. Keep the retired rating name excluded.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 135,255

<a id="k113"></a>

### K113 · Explore quiet-hall pledges and discreet usher requests

K113 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K24](#k24)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Show etiquette before booking, route an assistance request to the right screening and restrict spoiler discussion to eligible attendees after the film.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 256

<a id="k114"></a>

### K114 · Evaluate student offers, campus activities and cinema screenings

K114 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K4](#k4)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare school email and alternate verification with minimum retention. Test student offers, hall representatives, group travel, competitions and pop-up screenings.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 22,231

<a id="k115"></a>

### K115 · Keep community standing independent of paid membership

K115 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K106](#k106)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare earned reputation, membership benefits and volunteer progression. Check that a purchase cannot buy rank and evaluate deferred Kpoints separately.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 44,65,146

<a id="k116"></a>

### K116 · Evaluate referrals, vanity links and downloadable QR cards

K116 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K52](#k52)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test attribution, conflicting aliases, export and revoked links. Detect self-referral and duplicate rewards without including a private entry credential.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 65,278

<a id="k149"></a>

### K149 · Review verified volunteer work and local opportunities

K149 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K106](#k106)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare a curated role with proof of completion, correction and optional profile display. Keep proposed product names and employment claims unapproved.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 65,167,236

<a id="k155"></a>

### K155 · Set time limits and consent rules for outing chats

K155 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K108](#k108)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare short-lived venue and match conversations, mutual opt-in, blocking, deletion and a documented dispute hold. Show retention to each participant.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 228

## Pools, Offers, Prices and local commerce

<a id="k56"></a>

### K56 · Keep Pools interest distinct from a funded group order

K56 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K3](#k3)

**Dependents**  [K93](#k93), [K60](#k60)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Show the interest form in Circle, deduplicate a repeated submission and confirm no contribution or balance is implied. Verify unavailable and success states.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Pools · DECISIONS §A14

<a id="k72"></a>

### K72 · Separate Offers and Prices early-access journeys

K72 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K10](#k10)

**Dependents**  [K74](#k74), [K73](#k73)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Distinguish a customer seeking a deal, a brand submitting one, a price reader and a contributor. Preserve intent without implying a live purchase or verified quote.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · Live Offers and Prices · BACKLOG lines 20–23,273,314

<a id="k73"></a>

### K73 · Publish local price references with freshness and evidence

K73 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K72](#k72)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare dated area prices, collect confirmations and flag stale or disputed entries. Separate price guidance from a purchasable offer.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 23,138,314

<a id="k74"></a>

### K74 · Evaluate Payday deals and Sure Plug slots

K74 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K24](#k24), [K72](#k72)

**Dependents**  [K95](#k95)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Simulate personal and nominated slots after admission, offer windows, bundles, fees and duplicate claims. Keep Reserve unavailable for offers.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 20–22,155,300

<a id="k93"></a>

### K93 · Split a shared order among contributors

K93 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K19](#k19), [K56](#k56)

**Dependents**  [K144](#k144), [K99](#k99), [K95](#k95), [K94](#k94)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Model custom splits, fees, simultaneous contributions, overfunding, expiry, downgrade and refunds. Tie funds to the order without storing a cash balance.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 28,156,235,259

<a id="k94"></a>

### K94 · Turn a saved outing into a group gift

K94 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K39](#k39), [K93](#k93)

**Dependents**  [K166](#k166), [K145](#k145)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test target amount, private contributors, caps, cancellation and recipient acceptance. Prevent unintended disclosure of balances.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 37,235

<a id="k95"></a>

### K95 · Unlock group deals at contribution thresholds

K95 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K74](#k74), [K93](#k93)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare immediate and scheduled purchases, countdown, public opt-in, missing contributors and tier changes. Require acceptance of revised terms.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 155–156,235,259

<a id="k97"></a>

### K97 · Offer venue stalls and fixed-price services

K97 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K75](#k75)

**Dependents**  [K98](#k98)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare package scope, travel charges, merchant limits, final-hour clearance and pickup versus delivery. Show cancellation terms.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 14,54,236

<a id="k99"></a>

### K99 · Evaluate group purchases of groceries and shared delivery

K99 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K93](#k93), [K98](#k98)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test allocation, a nominated supplier and rider, partial fulfilment, delivery confirmation and disputed handoffs.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 236

<a id="k144"></a>

### K144 · Evaluate all-or-nothing funding and sponsored admission

K144 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K93](#k93)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare a public target with recipient-private sponsorship, failed targets and refund evidence. Keep donor visibility opt-in and reconcile final use of funds.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 222

<a id="k145"></a>

### K145 · Explore event and wedding registries

K145 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K94](#k94)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test duplicate purchases, gift visibility, contribution limits and cancellation. Preserve the recipient’s other saved items as private.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 222

## Celebrations and sharing

<a id="k118"></a>

### K118 · Evaluate collectible stubs, edition passports and streaks

K118 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K117](#k117)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test qualifying scans, corrected history, retired credentials, optional public badges and post-show ballots. Avoid putting usable admission codes in collectibles.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 229

<a id="k119"></a>

### K119 · Offer birthday celebrations and group perks

K119 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K16](#k16), [K4](#k4)

**Sub-issues**  [K170](#k170), [K165](#k165), [K166](#k166), [K167](#k167), [K168](#k168), [K169](#k169)

> Members may opt in with birth day and month only. Never require a birth year or infer a date from other account data. Allow withdrawal and removal. Offer a personalised card, birthday wishlist with a contribution link and a birthday Hangout invitation.
>
> ### Eligibility and redemption
> Use the seven days before and after the birthday, including the birthday itself, in the local event calendar. Allow one annual benefit redemption per member across the window, including when it crosses New Year. No unrestricted cash or incompatible promotions. With three paying guests, offer a complimentary refreshment and, with consent and venue availability, a cinema screen shoutout. A larger group may qualify for a celebrant pass only after profitability is validated. Configure financial benefits in Backstage.
>
> ### Acceptance check
> Verify opt-in, withdrawal, date boundaries, duplicate claims and conflicting promotions. Check two versus three paying guests, cancelled tickets, unavailable screens and revoked consent. Keep complimentary admission disabled until the group threshold and economics are approved.
>
> ### Evidence
> Legacy BACKLOG lines 229 and 267 conflicted. The owner decision below resolves that conflict.

**Comment by iamkazng · 2026-12-22T11:01:30Z**

> Owner approved birthday perks on 22 December 2026 in the KazMPIRE planning conversation. The benefit is independent of collecting stubs and maintaining streaks in #118. Keep financial benefits configurable and validate group economics before enabling complimentary admission. This decision approves future scope only.

<a id="k170"></a>

### K170 · Manage birthday opt-in and annual eligibility

K170 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K16](#k16), [K4](#k4)

**Dependents**  [K167](#k167), [K166](#k166), [K165](#k165)

**Parent**  [K119](#k119)

> Part of #119. Store only day and month with explicit opt-in. Let members withdraw and delete the date. Check the inclusive seven-day window on either side in local time, including December–January, leap days and duplicate claims. Keep an annual redemption from being repeated by changing the date. Confirm the leap-day policy before release. See the [owner decision](#k119).

<a id="k165"></a>

### K165 · Create private birthday cards and Hangout invitations

K165 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K50](#k50), [K170](#k170)

**Parent**  [K119](#k119)

> Part of #119. Apply the consent, annual redemption and eligibility rules recorded in the [owner decision](#k119).
>
> ### Acceptance check
> Let opted-in members personalise a card and birthday invitation. Preview both, select recipients and cancel without sending. Exclude the stored birthday, private credentials and attendance list from shared content.

<a id="k166"></a>

### K166 · Share a birthday wishlist contribution link

K166 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K94](#k94), [K170](#k170)

**Parent**  [K119](#k119)

> Part of #119. Apply the consent, annual redemption and eligibility rules recorded in the [owner decision](#k119).
>
> ### Acceptance check
> Let an opted-in member select an outing and create or revoke a contribution link. Test private contributions, full funding, cancellation and refunds. Never expose unrelated saved items.

<a id="k167"></a>

### K167 · Redeem group birthday refreshments and optional cinema shoutouts

K167 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K9](#k9), [K32](#k32), [K170](#k170)

**Dependents**  [K169](#k169)

**Parent**  [K119](#k119)

> Part of #119. Apply the consent, annual redemption and eligibility rules recorded in the [owner decision](#k119).
>
> ### Acceptance check
> Configure eligible events in Backstage. Check the annual window and paid guest count at redemption. With three paying guests, provide a refreshment and offer a shoutout only with consent and venue availability. Check reversals, duplicate claims, withdrawal and incompatible promotions.

<a id="k168"></a>

### K168 · Validate the group threshold for complimentary celebrant admission

K168 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K19](#k19)

**Dependents**  [K169](#k169)

**Parent**  [K119](#k119)

> Part of #119. Apply the consent, annual redemption and eligibility rules recorded in the [owner decision](#k119).
>
> ### Acceptance check
> Model incremental revenue after ticket costs, refunds, refreshments, fees and displaced paid seats at several group sizes above three. Record the minimum profitable threshold or retain the disabled setting. Require owner approval before enabling complimentary admission.

<a id="k169"></a>

### K169 · Apply an approved complimentary birthday pass threshold

K169 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K21](#k21), [K167](#k167), [K168](#k168)

**Parent**  [K119](#k119)

> Part of #119. Apply the consent, annual redemption and eligibility rules recorded in the [owner decision](#k119).
>
> ### Acceptance check
> Keep the benefit disabled by default. Only enable for an approved profitable group size configured in Backstage. Check a group below, at and above the threshold, a refund and duplicate attempts. Preserve one annual redemption and prevent incompatible stacking.

<a id="k120"></a>

### K120 · Create privacy-safe story and square sharing templates

K120 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K16](#k16)

**Dependents**  [K122](#k122)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Preview pass stubs, roll calls, outing receipts, waitlist progress, deal and Pool cards, birthday goals, venue stamps, verdicts and sponsor requests. Strip credentials and allow redaction before export.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 87–96,130,242,259

<a id="k121"></a>

### K121 · Calculate eligibility for monthly and annual activity recaps

K121 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K117](#k117)

**Dependents**  [K122](#k122)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test local cutoff boundaries, sparse histories, corrected scans and voluntary activity. Compare the monthly cycle with the annual window, percentile suppression and four persona rules.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 96,285–286

<a id="k122"></a>

### K122 · Preview and share a private activity recap

K122 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K120](#k120), [K121](#k121)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Walk through five lightweight slides with low-data fallback. Hide money, venues and handles individually. Verify both export formats and a recap too small to share.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 287

<a id="k123"></a>

### K123 · Review morning-after photos and removal requests

K123 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K117](#k117), [K16](#k16)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Test attendee permission, changed consent, a removal request and an unrecognised guest. No public photo or automated message without the appropriate consent.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 69,96,229

## Backstage, brands and partners

<a id="k9"></a>

### K9 · Manage inventory and publishing in KazMPIRE Backstage

K9 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K5](#k5)

**Dependents**  [K167](#k167), [K159](#k159), [K128](#k128), [K101](#k101), [K65](#k65), [K44](#k44)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> An authorised operator edits a listing, schedule, capacity, price and add-on. Preview, publish, park and restore it with an audit trail. Keep a matching control for every public module.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · ROADMAP F-06 · BACKLOG lines 104–108,157,194,251,266

<a id="k62"></a>

### K62 · Prepare and review self-service Brand Studio placements

K62 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K61](#k61)

**Dependents**  [K148](#k148), [K124](#k124), [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> A brand drafts, previews and submits a placement with dates and inventory. Review, reject, resubmit, publish and expire it. Verify placement ownership and separate prototypes from live inventory.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №23 · ROADMAP F-10 · BACKLOG lines 157,211

<a id="k65"></a>

### K65 · Give venue, host and brand teams scoped dashboards

K65 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K9](#k9), [K61](#k61)

**Dependents**  [K150](#k150), [K147](#k147), [K146](#k146), [K126](#k126), [K80](#k80), [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Invite, change and revoke partner roles. Check catalogue, reporting and settlement visibility across two organisations. Provide an audit trail and a safe empty state.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №25 · ROADMAP F-12 · BACKLOG lines 11–14,43,104–108

<a id="k124"></a>

### K124 · Inspect billboard rotation and book a placement

K124 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K62](#k62)

**Dependents**  [K125](#k125)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare five formats, location and expiry, active rotation, deep links and availability. Check device parity, frequency and fallback when targeting data is absent.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 136,210,240,276

<a id="k125"></a>

### K125 · Evaluate off-platform media placements and reseller flyers

K125 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K124](#k124)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare physical inventory, walk-in radius, proof of fulfilment and branded reseller links. Exclude personal contact details from exports.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 136,172,252

<a id="k126"></a>

### K126 · Guide hosts through experience or service onboarding

K126 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K65](#k65)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare category choices, venue verification, stalled applications and team delegation. Require scoped, revocable access instead of shared credentials.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 11–14,280–281

<a id="k128"></a>

### K128 · Track source permissions and editorial terminology in Backstage

K128 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K9](#k9)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Review a source, permission, refresh cadence and owner. Show approved terminology, change history and a redacted handoff summary. Flag stale or unlicensed content.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 194,246,266

<a id="k136"></a>

### K136 · Measure weekly paid admissions consistently

K136 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K19](#k19)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare paid admissions with orders, deposits, duplicates, reversals and staff entries across a local week boundary. Reconcile aggregates without exposing individual bookings.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 185–189

<a id="k146"></a>

### K146 · Explore corporate bookings and private hall reservations

K146 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K65](#k65)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare a group request, quote, hall hold, final headcount, invoicing and cancellation. Restrict attendee details to authorised organisers.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 236

<a id="k147"></a>

### K147 · Test demand-led supplier requests and private partner broadcasts

K147 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K65](#k65)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare a buyer request, eligible vendor responses and selection. Protect contact information and evaluate opt-out and audit history.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 236

<a id="k148"></a>

### K148 · Evaluate sponsored premieres and product sampling

K148 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K62](#k62)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Separate disclosed sponsorship, available inventory, guest eligibility and redemption evidence. Reconcile sponsor reports without sharing guest identities.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 236

<a id="k150"></a>

### K150 · Evaluate a white-label partner offering

K150 · iamkazng · opened 2026-12-22 · open at capture · idea, needs-triage

**Prerequisites**  [K65](#k65)

> Candidate for review. Decide whether to adopt, revise or decline it before implementation.
>
> ### Acceptance check
> Compare tenant branding, support ownership, data portability, billing and exit requirements. Demonstrate isolation before proposing a pilot.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 236

<a id="k159"></a>

### K159 · Check per-experience settings across discovery and checkout

K159 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K9](#k9)

> Verify the outcome in the new application before closing.
>
> ### Acceptance check
> Toggle Reserve, sharing, sponsor payment, host earnings, rewards and optional extras separately. Verify the card, order and operator view agree while existing purchases remain valid.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · BACKLOG lines 157,210

## Expansion and native passes

<a id="k67"></a>

### K67 · Support a second city and currency without changing Lagos bookings

K67 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K48](#k48), [K65](#k65), [K64](#k64), [K63](#k63), [K62](#k62)

**Dependents**  [K70](#k70), [K69](#k69), [K68](#k68)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test two local catalogues, time zones, fees, settlement and refunds. Check city switching, local availability and retained historical currency for existing orders.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №27 · ROADMAP F-13 · BACKLOG lines 44

<a id="k68"></a>

### K68 · Provide native mobile entry and booking parity

K68 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K66](#k66), [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Compare web and native sign-in, booking recovery, sharing, revoked passes, offline presentation and deep links on both mobile platforms.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №28 · ROADMAP F-14

<a id="k69"></a>

### K69 · Add eligible passes to Apple Wallet

K69 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K66](#k66), [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test addition, date changes, transfer, cancellation and offline presentation. Reject invalidated copies at entry and retain a web fallback.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №28 · ROADMAP F-14

<a id="k70"></a>

### K70 · Add eligible passes to Google Wallet

K70 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K66](#k66), [K67](#k67)

> Check the legacy behaviour against the new application. Record any intentional differences.
>
> ### Acceptance check
> Test addition, date changes, transfer, cancellation and offline presentation. Reject invalidated copies at entry and retain a web fallback.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №28 · ROADMAP F-14

## Recorded exclusions

<a id="k131"></a>

### K131 · Preserve retired product directions and naming decisions

K131 · iamkazng · opened 2026-12-22 · not planned · closed at capture · idea, wont-build-or-fix

> Excluded by the recorded product decision. Preserve this boundary when reviewing related proposals.
>
> ### Acceptance check
> Keep stored cash balances, speculative savings, unsupported cover claims, unapproved scraping, verification bypasses, virtual-world gaming and superseded vocabulary outside the build. Keep deferred Kpoints distinct from exclusions.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · DECISIONS §A11 · BACKLOG lines 99,146

**Comment by iamkazng · 2026-12-22T10:50:40Z**

> Closed as an existing exclusion under the legacy editorial and product decisions. This records the boundary for future triage.

<a id="k132"></a>

### K132 · Retire the purchase requirement for hosting public Hangouts

K132 · iamkazng · opened 2026-12-22 · not planned · closed at capture · idea, wont-build-or-fix

> Excluded by the recorded product decision. Preserve this boundary when reviewing related proposals.
>
> ### Acceptance check
> Preserve signed-in hosting without a purchase, deposit or brand prerequisite. Ticketed admission still requires a valid pass.
>
> ### Evidence
> KazMPIRE legacy snapshot `af3df6b` · issue №62 · BACKLOG lines 226

**Comment by iamkazng · 2026-12-22T10:50:44Z**

> The hosting decision already permits public and private hosting without a purchase. See #50 for the retained behaviour and #51 for admission.

## WordPress and live-site migration

<a id="k171"></a>

### K171 · Verify WordPress history from a private snapshot of the confirmed site

K171 · iamkazng · opened 2026-12-22 · open at capture · improvement, ready-for-human

**Prerequisites**  [K46](#k46)

**Dependents**  [K176](#k176)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Identify the authorised private backup or active installation and its capture date. Verify site ownership, restore a copy privately with outbound messages disabled and inventory the actual plugins, tables and available history. Compare accounts, guest orders, event tickets, contacts, suppressed addresses, referrals and payout history. Record gaps and aggregate coverage only. A personal account export cannot establish completeness.
>
> ### Evidence
> WordPress cutover records and legacy operational review.

**Comment by iamkazng · 2026-12-22T11:20:06Z**

> The owner supplied the original site address in the migration conversation. The homepage and [public WordPress index](https://wp.kaz.ng/wp-json/) both returned the KazMPIRE site identity on 22 December 2026. The index advertises WooCommerce, Eventin, FluentCart, FluentBooking, FluentCRM and FluentAffiliate. These are inventory candidates only. Verify actual records, date coverage and overlap from an authorised private snapshot before #176. No customer records were accessed.

<a id="k172"></a>

### K172 · Map live KazMPIRE records and distinguish buyers from pass holders

K172 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K46](#k46)

**Dependents**  [K177](#k177)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Check the deployed schema against migrations. Inventory accounts and verified identities, guest orders, sponsors, line items, holds, passes, scans, transfers, refunds, Reserve, Hangouts, consent, wishlists, support, rewards and affiliate records. Track soft-deleted records, local-only data and pending writes. Document which tables remain in place and which need transfer. Reconcile counts by status privately.
>
> ### Evidence
> Live read-only inventory and legacy schema.

<a id="k173"></a>

### K173 · Define how to reconcile WordPress and live identities

K173 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K46](#k46)

**Dependents**  [K175](#k175)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Keep source system and original ID as a stable pair. Test a shared email, unverified or changed address, guest purchase, transferred ticket, deleted account and two distinct people with the same name. Never grant ownership by email match alone. Keep ambiguous records in a restricted review queue. Document proof of ownership and recovery before linking. Never import passwords, sessions, one-time codes or staff privileges by default.
>
> ### Evidence
> User migration request and legacy account recovery.

<a id="k174"></a>

### K174 · Preserve consent, opt-outs and deletion requests across both sources

K174 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K46](#k46)

**Dependents**  [K175](#k175)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Map purpose, channel, timestamp and proof separately for each consent. A booking, waitlist or existing account does not grant marketing consent. Suppress unknown and conflicting permissions until resolved. Verify deleted accounts stay deleted, minimise retained fields and test withdrawal after a rerun. Keep outbound messages off during migration.
>
> ### Evidence
> Legacy contact history and current privacy controls.

<a id="k175"></a>

### K175 · Build a repeatable migration with a private reconciliation report

K175 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K174](#k174), [K173](#k173), [K2](#k2)

**Dependents**  [K177](#k177), [K176](#k176)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Define a versioned field map, source IDs, transformation rules, exclusions and unresolved records. Use synthetic fixtures for both sources first. Compare in-place reuse of the live database with copying to a new target. Run twice and after interruption, proving no duplicated people, orders, payouts, redemptions or messages. Keep originals recoverable and produce a redacted exception report.
>
> ### Evidence
> Both sources and the approved target schema.

<a id="k176"></a>

### K176 · Rehearse importing WordPress accounts, orders and referrals

K176 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K175](#k175), [K171](#k171)

**Dependents**  [K178](#k178)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Use the authorised private copy. Match verified identities without inheriting admin rights. Preserve guest orders, original references, refunds, event rights, consent history, affiliate aliases and outstanding obligations where verified. Separate contact-only records from accounts. Prove an existing live order is not imported again. Quarantine unclear matches and reconcile all source rows.
>
> ### Evidence
> Legacy WordPress cutover and affiliate notes.

<a id="k177"></a>

### K177 · Rehearse retaining live bookings, pass ownership and account access

K177 · iamkazng · opened 2026-12-22 · open at capture · feature, needs-triage

**Prerequisites**  [K34](#k34), [K23](#k23), [K175](#k175), [K172](#k172)

**Dependents**  [K178](#k178)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Exercise the selected reuse or migration path on an isolated copy. Test guest-only lookup, verified recovery, sponsor versus recipient, changed holder, food versus entry, prior scans, expired and refunded rights, outstanding balances, offline sync, older links and encrypted fields. Verify an existing valid pass still works once, revoked passes remain invalid and no customer is notified or charged.
>
> ### Evidence
> Live application data model and guest flows.

<a id="k178"></a>

### K178 · Reconcile both sources and rehearse rollback before cutover

K178 · iamkazng · opened 2026-12-22 · open at capture · improvement, needs-triage

**Prerequisites**  [K58](#k58), [K177](#k177), [K176](#k176)

**Dependents**  [K61](#k61), [K179](#k179)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Compare expected and actual records by source, status and currency. Reconcile ownership, valid entitlements, amounts, consent, affiliate obligations and exceptions privately. Simulate writes during migration, drain or capture changes, repeat the final delta and prove rollback retains intervening bookings and scans. Block release on unexplained losses or duplicate rights. Record an explicit go or hold outcome.
>
> ### Evidence
> Migration rehearsals and recovery evidence.

<a id="k179"></a>

### K179 · Apply the approved migration and verify customer continuity

K179 · iamkazng · opened 2026-12-22 · open at capture · feature, ready-for-human

**Prerequisites**  [K61](#k61), [K178](#k178)

> Part of #46. Keep customer records, credentials, exports and private financial details out of GitHub.
>
> ### Acceptance check
> Only after explicit cutover approval, take a verified recovery point, bound concurrent writes, apply the validated changes once and reconcile the final delta. Verify sign-in, guest recovery, active tickets, scans, refunds and suppressions. Roll back on a failed invariant. Keep legacy data restricted until retention and disposal decisions are recorded. This issue alone grants no production write authority.
>
> ### Evidence
> Owner migration request and release review.

## Previous timeline index

This historical checklist preserves the issue states at capture. Follow each K link for the full entry.

<a id="k163"></a>

### K163 · KazMPIRE timeline · Map legacy work to GitHub dependencies

K163 · iamkazng · opened 2026-12-22 · completed · closed at capture · improvement, ready-for-agent

> The timeline is the set of **Blocked by** and **Blocking** links on each issue. The groups below are for finding work. An issue number does not set priority.
>
> **Start here** · #1 establishes the build and #46 inventories migration obligations. #7 records the approved promotion policy. #119 tracks birthday perks. Review the decision inbox (historical reference).
>
> **Reading the evidence** · The public guest journey was checked on 22 December 2026. The legacy implementation, release history and backlog were compared at `af3df6b`. Evidence references use legacy document lines and legacy issue numbers. An open feature describes work to assess or preserve in this repository. It does not establish a defect in production. Ideas require review, including when they have no blockers.
>
> **Follow a journey** · #17 → #18 → #19 → #21 → #24 → #25 follows a booking through offline entry. #27 and #30 distinguish real operational evidence from simulated checks. #61 is a release review, with no permission to cut over. #67 brings several independent expansion prerequisites together.
>
> **When something changes** · Check direct prerequisites and dependents, follow any further affected links, and record newly blocked, unblocked or obsolete work. Resolve outstanding decisions with a source. Keep private records out of public comments.
>
> ### Application, identity and access
> - [ ] [K1](#k1) · Establish a reproducible KazMPIRE application build
> - [ ] [K2](#k2) · Represent organisations, local time and money consistently
> - [ ] [K3](#k3) · Navigate Outside, Circle and Pocket on mobile and desktop
> - [ ] [K4](#k4) · Sign in by email and return to the interrupted task
> - [ ] [K5](#k5) · Limit staff and partner actions by role and organisation
> - [ ] [K16](#k16) · Respect guest consent and tracking preferences
> - [ ] [K38](#k38) · Manage devices, account export and deletion
> - [ ] [K57](#k57) · Check navigation, product vocabulary and local copy
> - [ ] [K63](#k63) · Link phone and WhatsApp sign-in to existing bookings
> - [ ] [K64](#k64) · Link Google and Apple sign-in without splitting accounts
> - [ ] [K127](#k127) · Evaluate the Lagos streetscape and room navigation concepts
> - [ ] [K134](#k134) · Review accessible controls outside checkout
> - [ ] [K152](#k152) · Keep discovery usable on weak connections
> - [ ] [K154](#k154) · Review delegated device access for trusted teams
> - [ ] [K162](#k162) · Verify access, payment and guest-data boundaries before release
>
> ### Delivery, migration and recovery
> - [ ] [K6](#k6) · Isolate preview deployments and rehearse rollback
> - [x] [K7](#k7) · Require owner-controlled promotion through pull requests
> - [ ] [K8](#k8) · Skip deployment for documentation-only edits
> - [ ] [K46](#k46) · Define the WordPress and live-site migration scope
> - [ ] [K47](#k47) · Preserve public discovery links and search metadata
> - [ ] [K48](#k48) · Bound catalogue, order and gate queries and clear expired records
> - [ ] [K49](#k49) · Check issue dependencies and resume interrupted work
> - [ ] [K58](#k58) · Prove data recovery and reversible schema changes
> - [ ] [K59](#k59) · Keep cinema, meal and sponsored booking regression checks stable
> - [ ] [K60](#k60) · Check continuity for existing social and booking journeys
> - [ ] [K61](#k61) · Review evidence before switching the public application
> - [ ] [K71](#k71) · Assess database growth against measured workloads
> - [ ] [K153](#k153) · Evaluate staged launch readiness and recovery criteria
> - [ ] [K161](#k161) · Keep preview validation and release evidence reproducible
>
> ### Outside, cinema and venue discovery
> - [ ] [K10](#k10) · Show available Lagos outings and hide empty categories
> - [ ] [K11](#k11) · Choose a film, cinema, date and screening
> - [ ] [K12](#k12) · Separate Overnight Movies editions and their lineups
> - [ ] [K13](#k13) · Search Lagos and resume browsing without losing filters
> - [ ] [K14](#k14) · Browse the Lagos billboard and play trailers accessibly
> - [ ] [K15](#k15) · Show local conditions without blocking discovery
> - [ ] [K75](#k75) · Adapt venue, cinema and brand pages to their inventory
> - [ ] [K76](#k76) · Find Nearby Gems by area, occasion and budget
> - [ ] [K77](#k77) · Compare films and explore franchise watch orders
> - [ ] [K78](#k78) · Review trailer metadata and recaps before publication
> - [ ] [K79](#k79) · Offer spoiler-safe cinema and travel guidance
> - [ ] [K80](#k80) · Accept verified cinema schedules directly
> - [ ] [K81](#k81) · Open additional dates and halls based on demand
> - [ ] [K82](#k82) · Run a ticket-holder film vote and pre-show games
> - [ ] [K83](#k83) · Evaluate new outing formats and holiday schedules
> - [ ] [K84](#k84) · Evaluate verified stays and overnight rest bundles
> - [ ] [K96](#k96) · Assemble an outing before and after checkout
> - [ ] [K143](#k143) · Assess parent-managed school excursions
> - [ ] [K156](#k156) · Compare quiet seating, group zones and table availability
> - [ ] [K157](#k157) · Collect interest in an unserved city
>
> ### Booking, settlement and refunds
> - [ ] [K17](#k17) · Build a guest booking without a sign-in wall
> - [ ] [K18](#k18) · Hold inventory once and recover an expired checkout
> - [ ] [K19](#k19) · Confirm payment once across supported payment methods
> - [ ] [K20](#k20) · Review manual orders, transfer approvals and reversals
> - [ ] [K26](#k26) · Deliver receipts and track transactional message retries
> - [ ] [K27](#k27) · Verify the complete payment, receipt and physical entry journey
> - [ ] [K28](#k28) · Reserve an eligible outing and collect the remaining balance
> - [ ] [K29](#k29) · Reconcile cancellations, late payments and refunds
> - [ ] [K30](#k30) · Reconcile Reserve, refunds and offline entry with operations
> - [ ] [K35](#k35) · Let a sponsor pay for another guest’s booking
> - [ ] [K43](#k43) · Verify checkout with keyboards, assistive technology and mobile browsers
> - [ ] [K86](#k86) · Evaluate consented checkout recovery messages
> - [ ] [K100](#k100) · Review configurable fees, tax and settlement reporting
> - [ ] [K135](#k135) · Follow a sponsor short link through a fresh browser
> - [ ] [K139](#k139) · Offer released seats to the next eligible guest
> - [ ] [K140](#k140) · Poll a group about dates before a multi-date booking
> - [ ] [K141](#k141) · Help guests with transfers still pending at expiry
> - [ ] [K160](#k160) · Compare scheduled pricing, group benefits and flexible passes
>
> ### Pocket, passes and account recovery
> - [ ] [K164](#k164) · Pocket · Verify the complete guest and account journey
> - [ ] [K21](#k21) · Issue one scannable pass per paid admission
> - [ ] [K22](#k22) · Open purchased passes as a guest on the original device
> - [ ] [K23](#k23) · Recover a booking on another device
> - [ ] [K33](#k33) · Track orders through pending, paid and cancelled states
> - [ ] [K34](#k34) · Share and claim individual passes safely
> - [ ] [K36](#k36) · Track earned cashback without stacking incentives
> - [ ] [K37](#k37) · Keep passes available after installation and loss of signal
> - [ ] [K39](#k39) · Save outings and restore the selected date
> - [ ] [K66](#k66) · Validate rotating pass protection with offline fallback
> - [ ] [K87](#k87) · Evaluate date swaps and official pass re-release
> - [ ] [K88](#k88) · Gift a pass without exposing other bookings
> - [ ] [K89](#k89) · Compare stacked passes and a high-contrast scanner view
> - [ ] [K90](#k90) · Build a personal arrival schedule with travel reminders
> - [ ] [K133](#k133) · Reconcile failed signed-in wishlist changes
> - [ ] [K142](#k142) · Compare cashback expiry, redemption and clawback rules
> - [ ] [K151](#k151) · Offer a private suggestion box in Pocket
>
> ### Entry, food and fulfilment
> - [ ] [K24](#k24) · Admit guests once with a restricted gate scanner
> - [ ] [K25](#k25) · Reconcile offline admission across gate devices
> - [ ] [K31](#k31) · Choose mixed meal quantities independently of ticket count
> - [ ] [K32](#k32) · Separate entry, meal collection and refreshments
> - [ ] [K91](#k91) · Coordinate advance meal preparation and arrival
> - [ ] [K92](#k92) · Evaluate comfort packs, shuttles and celebration extras
> - [ ] [K98](#k98) · Verify pickup and service completion separately from admission
> - [ ] [K101](#k101) · Protect confirmed guests when capacity falls
> - [ ] [K117](#k117) · Retain a verified attendance history for each guest
> - [ ] [K137](#k137) · Reconcile offline door sales and outage holds
> - [ ] [K138](#k138) · Track kitchen quantities, vendor stock and shift tasks
> - [ ] [K158](#k158) · Evaluate transferring a meal separately from admission
>
> ### Guest help, communication and publishing
> - [ ] [K40](#k40) · Route guest help requests to a staff inbox
> - [ ] [K41](#k41) · Open Guest Guide without losing the booking
> - [ ] [K42](#k42) · Publish guest-facing changes separately from release records
> - [ ] [K44](#k44) · Collect waitlist interest and control launch visibility
> - [ ] [K45](#k45) · Check invitation delivery and retry history
> - [ ] [K85](#k85) · Notify guests about saved films and changed outings
> - [ ] [K129](#k129) · Evaluate opt-in lifecycle campaigns and conversion reporting
> - [ ] [K130](#k130) · Evaluate authorised listings and evergreen discovery pages
>
> ### Circle, hosting and trust
> - [ ] [K50](#k50) · Create public or private Hangouts across several dates
> - [ ] [K51](#k51) · Distinguish a free RSVP from ticketed Hangout admission
> - [ ] [K52](#k52) · Resolve permanent host handles and individual invitation links
> - [ ] [K53](#k53) · Keep My Circle connections separate from attendance
> - [ ] [K54](#k54) · Attribute eligible Host-to-Earn bookings and reverse invalid earnings
> - [ ] [K55](#k55) · Review and reconcile host payout requests
> - [ ] [K102](#k102) · Simplify Hangout discovery and host setup
> - [ ] [K103](#k103) · Delegate co-host duties and reuse recurring Hangout templates
> - [ ] [K104](#k104) · Invite selected connections and share plans externally
> - [ ] [K105](#k105) · Distinguish Vouch invitations from Sure Plug nominations
> - [ ] [K106](#k106) · Preview profile visibility and optional stamps
> - [ ] [K107](#k107) · Review community reports, appeals and disputed listings
> - [ ] [K108](#k108) · Evaluate mutual introductions at an outing
> - [ ] [K109](#k109) · Evaluate group travel and safe arrival check-ins
> - [ ] [K110](#k110) · Explore moderated local discussions and reviews
> - [ ] [K111](#k111) · Collect verified KazMPIRE Guide verdicts
> - [ ] [K112](#k112) · Report current conditions at a venue
> - [ ] [K113](#k113) · Explore quiet-hall pledges and discreet usher requests
> - [ ] [K114](#k114) · Evaluate student offers, campus activities and cinema screenings
> - [ ] [K115](#k115) · Keep community standing independent of paid membership
> - [ ] [K116](#k116) · Evaluate referrals, vanity links and downloadable QR cards
> - [ ] [K149](#k149) · Review verified volunteer work and local opportunities
> - [ ] [K155](#k155) · Set time limits and consent rules for outing chats
>
> ### Pools, Offers, Prices and local commerce
> - [ ] [K56](#k56) · Keep Pools interest distinct from a funded group order
> - [ ] [K72](#k72) · Separate Offers and Prices early-access journeys
> - [ ] [K73](#k73) · Publish local price references with freshness and evidence
> - [ ] [K74](#k74) · Evaluate Payday deals and Sure Plug slots
> - [ ] [K93](#k93) · Split a shared order among contributors
> - [ ] [K94](#k94) · Turn a saved outing into a group gift
> - [ ] [K95](#k95) · Unlock group deals at contribution thresholds
> - [ ] [K97](#k97) · Offer venue stalls and fixed-price services
> - [ ] [K99](#k99) · Evaluate group purchases of groceries and shared delivery
> - [ ] [K144](#k144) · Evaluate all-or-nothing funding and sponsored admission
> - [ ] [K145](#k145) · Explore event and wedding registries
>
> ### Celebrations and sharing
> - [ ] [K118](#k118) · Evaluate collectible stubs, edition passports and streaks
> - [ ] [K119](#k119) · Offer birthday celebrations and group perks
>   - [ ] [K170](#k170) · Manage birthday opt-in and annual eligibility
>   - [ ] [K165](#k165) · Create private birthday cards and Hangout invitations
>   - [ ] [K166](#k166) · Share a birthday wishlist contribution link
>   - [ ] [K167](#k167) · Redeem group birthday refreshments and optional cinema shoutouts
>   - [ ] [K168](#k168) · Validate the group threshold for complimentary celebrant admission
>   - [ ] [K169](#k169) · Apply an approved complimentary birthday pass threshold
> - [ ] [K120](#k120) · Create privacy-safe story and square sharing templates
> - [ ] [K121](#k121) · Calculate eligibility for monthly and annual activity recaps
> - [ ] [K122](#k122) · Preview and share a private activity recap
> - [ ] [K123](#k123) · Review morning-after photos and removal requests
>
> ### Backstage, brands and partners
> - [ ] [K9](#k9) · Manage inventory and publishing in KazMPIRE Backstage
> - [ ] [K62](#k62) · Prepare and review self-service Brand Studio placements
> - [ ] [K65](#k65) · Give venue, host and brand teams scoped dashboards
> - [ ] [K124](#k124) · Inspect billboard rotation and book a placement
> - [ ] [K125](#k125) · Evaluate off-platform media placements and reseller flyers
> - [ ] [K126](#k126) · Guide hosts through experience or service onboarding
> - [ ] [K128](#k128) · Track source permissions and editorial terminology in Backstage
> - [ ] [K136](#k136) · Measure weekly paid admissions consistently
> - [ ] [K146](#k146) · Explore corporate bookings and private hall reservations
> - [ ] [K147](#k147) · Test demand-led supplier requests and private partner broadcasts
> - [ ] [K148](#k148) · Evaluate sponsored premieres and product sampling
> - [ ] [K150](#k150) · Evaluate a white-label partner offering
> - [ ] [K159](#k159) · Check per-experience settings across discovery and checkout
>
> ### Expansion and native passes
> - [ ] [K67](#k67) · Support a second city and currency without changing Lagos bookings
> - [ ] [K68](#k68) · Provide native mobile entry and booking parity
> - [ ] [K69](#k69) · Add eligible passes to Apple Wallet
> - [ ] [K70](#k70) · Add eligible passes to Google Wallet
>
> ### Recorded exclusions
> - [x] [K131](#k131) · Preserve retired product directions and naming decisions
> - [x] [K132](#k132) · Retire the purchase requirement for hosting public Hangouts
>
>
> ### WordPress and live-site migration
> Scope begins at #46. The live source cannot establish WordPress completeness. Both rehearsals must pass #178 before release review.
>
> - [ ] [K171](#k171) · Verify WordPress history from a private snapshot of the confirmed site
> - [ ] [K172](#k172) · Map live KazMPIRE records and distinguish buyers from pass holders
> - [ ] [K173](#k173) · Define how to reconcile WordPress and live identities
> - [ ] [K174](#k174) · Preserve consent, opt-outs and deletion requests across both sources
> - [ ] [K175](#k175) · Build a repeatable migration with a private reconciliation report
> - [ ] [K176](#k176) · Rehearse importing WordPress accounts, orders and referrals
> - [ ] [K177](#k177) · Rehearse retaining live bookings, pass ownership and account access
> - [ ] [K178](#k178) · Reconcile both sources and rehearse rollback before cutover
> - [ ] [K179](#k179) · Apply the approved migration and verify customer continuity

**Comment by iamkazng · 2026-12-22T10:53:25Z**

> Mapping completed on 22 December 2026. The 163 linked records include two closed exclusions and a Pocket parent with eight sub-issues. All 252 native dependencies were checked in both directions with no cycles. The checklist remains a navigation aid. Closing this mapping task leaves the individual product issues unchanged. Live checks were limited to guest browsing and checkout before submission. Staff, payment and entry outcomes require separate verification.

## Original live application backlog

The following 25 sections cover the legacy backlog at `af3df6b854fb66a35d04e387a6641dda7062413d`. The source is [KazArchive/kazmpire · BACKLOG.md](https://github.com/KazArchive/kazmpire/blob/af3df6b854fb66a35d04e387a6641dda7062413d/BACKLOG.md) (private). Contact details, internal locations and sensitive operational details have been omitted or summarised here. The original remains available to authorised readers.

Read these entries as historical proposals. Earlier names, prices, timings and eligibility rules may conflict with later decisions. Keep birthday perks, Nearby Gems and Vouch under their current names. References to issue numbers inside this section belong to the legacy application.

This guide groups the earlier issue references by their cited source lines. A reference shows overlap, not approval.

| Legacy section | Related records from the new project |
| --- | --- |
| [1. Navigation](#legacy-1) | [K3](#k3) |
| [2. Roles and organisations](#legacy-2) | [K5](#k5), [K65](#k65), [K97](#k97), [K126](#k126) |
| [3. Outside](#legacy-3) | [K10](#k10), [K72](#k72), [K73](#k73), [K74](#k74), [K76](#k76), [K83](#k83), [K84](#k84), [K114](#k114) |
| [4. Circle](#legacy-4) | [K53](#k53), [K93](#k93), [K96](#k96), [K102](#k102), [K106](#k106), [K108](#k108), [K110](#k110) |
| [5. Pocket](#legacy-5) | [K22](#k22), [K33](#k33), [K36](#k36), [K37](#k37), [K38](#k38), [K39](#k39), [K85](#k85), [K89](#k89), [K94](#k94) |
| [6. Checkout and operations](#legacy-6) | [K31](#k31), [K65](#k65), [K67](#k67), [K87](#k87), [K88](#k88), [K90](#k90), [K91](#k91), [K105](#k105), [K115](#k115), [K157](#k157) |
| [7. Pass sharing, group payments and Reserve](#legacy-7) | [K28](#k28), [K34](#k34), [K35](#k35), [K53](#k53), [K88](#k88), [K158](#k158) |
| [8. Entry and collection codes](#legacy-8) | [K5](#k5), [K97](#k97), [K98](#k98) |
| [9. Venue, cinema and brand pages](#legacy-9) | [K75](#k75) |
| [10. Ratings, moderation and progression](#legacy-10) | [K36](#k36), [K100](#k100), [K107](#k107), [K111](#k111), [K115](#k115), [K116](#k116), [K149](#k149) |
| [11. Experiments](#legacy-11) | [K83](#k83), [K87](#k87), [K109](#k109), [K123](#k123), [K153](#k153) |
| [12. Notifications](#legacy-12) | [K26](#k26), [K85](#k85), [K129](#k129) |
| [13. Offline use and launch readiness](#legacy-13) | [K10](#k10), [K25](#k25), [K37](#k37), [K44](#k44), [K153](#k153) |
| [14. Share cards](#legacy-14) | [K120](#k120), [K121](#k121), [K123](#k123) |
| [15. Exclusions](#legacy-15) | [K131](#k131) |
| [16. Staff and partner workspaces](#legacy-16) | [K5](#k5), [K9](#k9), [K65](#k65) |
| [17. Street layout and motion](#legacy-17) | [K3](#k3), [K127](#k127) |
| [18. Film watch orders and messages](#legacy-18) | [K26](#k26), [K77](#k77), [K85](#k85), [K120](#k120), [K129](#k129) |
| [19. Prototype findings](#legacy-19) | [K31](#k31), [K57](#k57), [K73](#k73), [K75](#k75), [K90](#k90), [K92](#k92), [K102](#k102), [K112](#k112), [K115](#k115), [K124](#k124), [K125](#k125), [K131](#k131) |
| [20. Social and commercial rules](#legacy-20) | [K9](#k9), [K12](#k12), [K36](#k36), [K54](#k54), [K55](#k55), [K57](#k57), [K62](#k62), [K74](#k74), [K76](#k76), [K84](#k84), [K87](#k87), [K93](#k93), [K95](#k95), [K100](#k100), [K104](#k104), [K107](#k107), [K108](#k108), [K110](#k110), [K111](#k111), [K149](#k149), [K159](#k159) |
| [21. Vouch, outings and operations](#legacy-21) | [K21](#k21), [K24](#k24), [K25](#k25), [K32](#k32), [K96](#k96), [K98](#k98), [K105](#k105), [K111](#k111), [K125](#k125), [K136](#k136) |
| [22. Earlier research](#legacy-22) | [K9](#k9), [K17](#k17), [K18](#k18), [K22](#k22), [K46](#k46), [K47](#k47), [K52](#k52), [K62](#k62), [K76](#k76), [K77](#k77), [K85](#k85), [K86](#k86), [K89](#k89), [K91](#k91), [K92](#k92), [K124](#k124), [K128](#k128), [K159](#k159) |
| [23. Discovery, social, commerce and design research](#legacy-23) | [K3](#k3), [K9](#k9), [K10](#k10), [K15](#k15), [K17](#k17), [K21](#k21), [K22](#k22), [K24](#k24), [K25](#k25), [K28](#k28), [K32](#k32), [K33](#k33), [K36](#k36), [K54](#k54), [K57](#k57), [K58](#k58), [K72](#k72), [K76](#k76), [K77](#k77), [K78](#k78), [K79](#k79), [K80](#k80), [K81](#k81), [K82](#k82), [K83](#k83), [K84](#k84), [K85](#k85), [K89](#k89), [K90](#k90), [K91](#k91), [K92](#k92), [K93](#k93), [K94](#k94), [K95](#k95), [K96](#k96), [K97](#k97), [K98](#k98), [K99](#k99), [K100](#k100), [K101](#k101), [K103](#k103), [K106](#k106), [K107](#k107), [K108](#k108), [K109](#k109), [K110](#k110), [K111](#k111), [K112](#k112), [K113](#k113), [K114](#k114), [K116](#k116), [K117](#k117), [K118](#k118), [K119](#k119), [K120](#k120), [K121](#k121), [K122](#k122), [K123](#k123), [K124](#k124), [K125](#k125), [K126](#k126), [K127](#k127), [K128](#k128), [K129](#k129), [K130](#k130), [K132](#k132), [K137](#k137), [K138](#k138), [K139](#k139), [K140](#k140), [K141](#k141), [K142](#k142), [K143](#k143), [K144](#k144), [K145](#k145), [K146](#k146), [K147](#k147), [K148](#k148), [K149](#k149), [K150](#k150), [K151](#k151), [K152](#k152), [K153](#k153), [K154](#k154), [K155](#k155), [K156](#k156), [K157](#k157), [K160](#k160) |
| [24. WordPress migration and previous audits](#legacy-24) | [K12](#k12), [K28](#k28), [K34](#k34), [K46](#k46), [K47](#k47), [K54](#k54), [K55](#k55), [K74](#k74), [K77](#k77), [K84](#k84), [K91](#k91), [K100](#k100), [K129](#k129), [K130](#k130) |
| [25. Copy and usability](#legacy-25) | [K12](#k12), [K52](#k52), [K72](#k72), [K73](#k73), [K102](#k102) |

<a id="legacy-1"></a>

### Legacy 1. Global Chrome & Navigation Candidates
- *(Graduated to `DECISIONS.md` §A7 & built in `F-01`: Floating Frosted Top Header and 3-Tab Floating Frosted Bottom Dock.)*

<a id="legacy-2"></a>

### Legacy 2. Role & Entity Model Candidates
- **Experience Creators / Hosts:** Individuals, brands, or KazMPIRE (`By KazMPIRE` / `KazMPIRE Original`) organizing and putting out experiences.
- **Host Venues:** Physical locations (cinemas, lounges, beaches, shortlets, galleries) with verified trading name, geo-coordinates, and venue confirmation status.
- **Hangout Hosts:** Users who start group coordination rooms in `Circle` (Social Hangout or Host-to-Earn Hangout, in-person or remote).
- **Event Vendors & Crew / Stalls / Brand Page:** Vendors + technical Crew hired for events; paid virtual or on-site Stalls; universal Brand Page managed in Brand Studio.

<a id="legacy-3"></a>

### Legacy 3. `Outside` Sub-Tab Candidates
- Highlights already curates discovery across categories. See release notes (legacy document).
- **Experiences:** Consider staycations, getaways, hotel packages and tours beyond the existing Overnight editions.
- **Movies:** Evaluate corridor filtering alongside the existing day and cinema selectors.
- **Offers:**
  - *Payday:* Monthly salary-week window (Wed of Payday Week → Mon after monthly Overnight Movies), 24h post-scan unlock of 2 0%-fee slots (1 personal + 1 Sure Plug), 100% upfront payment, outside-gate 4-digit Pickup OTP. *(UX fix: hide rules behind a 1-line contextual state machine.)*
  - *Students:* Curated student perks/offers (Google One, subscriptions, campus deals).
- **Prices:** Neutral reference lookup for Lagos outing & everyday/market prices (item/unit, range, market/location, timestamp + crowd-verified "Still accurate?" updates).
- **Supporting Discovery Mechanics:** `Nearby` & `Nearby Gems` (landmark/bus stop, spend tier, best time to go).

<a id="legacy-4"></a>

### Legacy 4. `Circle` Sub-Tab Candidates
- **Hangouts:** Group coordination rooms (`Public | Private` + `Mine`, occasion chips), `Who to Go Out With / Match Me`, `Build Your Outing` (`+ Before | + During | + After`). *(Cold-start fix: auto-seed from real ticket buyers post-checkout.)*
- **Pools:** Buyer-side shared carts/splits (split-bill, bulk/group deals, wishlist/gift pools, shared logistics) with countdown rules and no stored fiat float.
- **My Circle:** Private, ad-free connection feed (pass claims/purchases, opt-in check-in status, light hangout/gist updates). *(NDPA fix: default check-in sharing to opt-in.)*
- **Tribe:** Topic/corridor discussions & Gists (including post-rating takes/reviews), Bridge Rule, natural reactions.

<a id="legacy-5"></a>

### Legacy 5. `Pocket` Sub-Tab Candidates

- **Shared-device guest cleanup (suggestion only).** Consider letting a guest remove local access without cancelling a booking. Before approval, define recovery, offline copies and a warning for people without access to their booking email. Separate from signed-in logout and account deletion.
- **Passes:** Review coverage of live status updates for delays, doors opening, postponements and cancellations.
- **Orders:** Order/transaction history, including 24h Pending Payment orders (`Complete Payment` / `Cancel`, without locking scarce seats; atomic seat re-check before payment).
- **Wishlist:** Explore turning a saved item into a group Pool.
- **Rewards:** Non-withdrawable Cashback (90d expiry, 24h post-event unlock) + withdrawable Earnings (24h post-event unlock via Paystack Transfers ledger). No stored fiat wallet, no billboards.
- **Account:** Profile details, notifications, settings, session/logout controls.

<a id="legacy-6"></a>

### Legacy 6. Checkout, Ops & Deferred Candidates
- **Meal substitutions:** Review disclosure before purchase and the treatment of price differences at collection. Payment methods follow DECISIONS §A15 (legacy document). Meal prices come from the active catalog.
- **Staff access.** Compare a dedicated operations workspace with the existing role-based access model. Verify each role sees only its permitted work.
- **Deferred for Later:** Swap (`Swap Date` / `Swap With Guest`), `Gift Pass`, full `@vouchtag` rollout, `Journey Signals`, `Kpoints`, "Come to my city next" multi-city expansion.

---

<a id="legacy-7"></a>

### Legacy 7. Pass Sharing, Group Payments & Reserve Mechanics (Unapproved Candidates)
- **Share Pass:** Review whether meal packs can be split separately from eligible passes without creating duplicate collection rights.
- **Pay For Me:** Evaluate optional Circle membership after sponsorship with explicit consent. Existing sponsored payments leave passes with the buyer.
- For Reserve eligibility, recall and refunds, see DECISIONS §A14 (legacy document). Verify settlement separately before making customer promises.

<a id="legacy-8"></a>

### Legacy 8. Check-In / Handoff Codes & Portal Isolation (Unapproved Candidates)
- **Pickup OTP:** Consider a separate four-digit code for outside-gate, non-food handoffs after check-in. Entry and meal collection already use separate codes.
- **Portal Role Isolation:** Public Guest vs. Staff Gate Scanner (zero financial visibility) vs. Super Admin using one-time PIN code login.

<a id="legacy-9"></a>

### Legacy 9. Entity Detail Pages & Adaptive Catalogs (Unapproved Candidates)
- **Venue Page:** `Experiences | Offers | Rental | Gems`.
- **Cinema Page:** `Showtimes | Hall Rental | Nearby | Gems`.
- **Brand Page (Adaptive Catalog):** Dynamically adapts to `Menu`, `Services`, `Items`, or `Experiences & Spaces`, with optional physical address for mobile/service brands and `Venue Confirmed ✓` gating.

<a id="legacy-10"></a>

### Legacy 10. Ratings, Moderation, Progression & Share Cards (Unapproved Candidates)
- **4-Choice KazMPIRE Guide Scale:** `Not Worth It` (with issue chips) · `Worth the Stop` · `Worth the Traffic` · `Worth the Whole Day` (`New on KazMPIRE` badge until 5+ verified ratings).
- **Trust & Moderation:** 5-category reporting, Community Notes (3+ independent attendees + Submit Price Proof / Appeal).
- **Progression & Referrals:** 3 isolated progression tracks — **`Rank`** (`Standing`, never purchasable), **`Membership`** (`Pass Tier / Studio Plan`), and **`Tracks`** (`KazMPIRE Track`: `Event Volunteer / Check-In Marshal` → `Campus / Area Lead` → `City / Ops Associate` → `Core KazMPIRE Team`). `Give ₦500, Get ₦500` referral mechanics on a friend's first `₦10,000+` paid Pass (non-stacking with `3+` ticket Hangout payouts; DB-configured amounts), and 10 shareable 9:16 / 1:1 cards (with default PII, code, and Naira-balance masking).
- **Tax & PSP Guardrails:** Closed-loop non-withdrawable Cashback vs. Earnings settlement via licensed PSPs, plus **7.5% VAT on service fees** (DB-configured tax rate for multi-country portability).

<a id="legacy-11"></a>

### Legacy 11. Later-Phase / Open Experimental Candidates
- **Secret Location Reveal (`T-2h`)**, **Official Re-Drop**, **Safe Exit ("I Made It Home")**, **6 AM Morning-After Photo Drop**, **Wave 1 / Wave 2 / Wave 3** rollout cadence.

---

<a id="legacy-12"></a>

### Legacy 12. Lifecycle Notifications & Dual Senders (Unapproved Candidates)
- *(Dual senders + SES v2 graduated to `DECISIONS.md` §A13 & built in `F-07`; social/commercial lifecycle triggers `S-xx`/`C-xx`/`G-01` remain unapproved.)*
- **Transactional email.** Keep authentication, booking, payment and fulfilment messages separate from optional campaigns.
- **Social and commercial messages.** Review sender identity, consent, unsubscribe handling and delivery records separately for each purpose.

<a id="legacy-13"></a>

### Legacy 13. Offline Resilience, Zero Ghost Shells & 3-Wave Readiness Gates (Unapproved Candidates)
- **Offline Attendant Receipt Mirror:** Keeps pass/receipt views and check-ins resilient on weak mobile connections; deduplicates/syncs events on reconnect.
- **Zero Ghost Shells & Automatic Launch Readiness Gates:** Hide unready modules until thresholds are met (e.g., Stalls at `1+` live stall, public Pools feed at `3+` active public pools, Payday Sales showcase at `10+` verified offers).
- **3-Wave Rollout Playbook:**
  - *Wave 1:* Overnight Movies, Daytime Showtimes, Trailers, and seeded Hangouts.
  - *Wave 2:* Check-in scans + 24h post-event unlock of 2 Payday Sales slots + Sure Plug unlock.
  - *Wave 3:* Public Payday Sales showcase once `10–15+` verified offers are queued.

<a id="legacy-14"></a>

### Legacy 14. 10 Viral Cultural Share Cards (`9:16` Story + `1:1` Square, `@vouchtag` Attribution)
1. `"I'm Outside"` perforated Pass stub *(private check-in QR stripped)*
2. `"Who's Pulling Up?"` Hangout roll-call card
3. `Build Your Outing` route receipt (`Before • During • After`)
4. `"Help Unlock Saturday Night"` dependent date / waitlist progress card
5. `Payday Sales` `"Plug Unlocked"` flyer
6. `"1 Spot Left to Unlock Deal"` Pool countdown card
7. Birthday / Celebration Wishlist progress card
8. Midnight `"Checked In Outside"` venue stamp
9. `KazMPIRE Guide` street verdict quote card
10. Monthly `"Outside Wrapped"` / Standing card *(+ 6 AM morning-after photo drop with NDPA opt-out/removal)*

<a id="legacy-15"></a>

### Legacy 15. Explicitly Rejected / Excluded Items
- *(Moved to permanent law in `DECISIONS.md` §A11 — Single Home Per Concern.)*

---

<a id="legacy-16"></a>

### Legacy 16. Multi-Role Admin, Team Ops & Partner Workspace (Unapproved Candidate)
- **Need:** Separate control surfaces for: (1) Founder Super Admin, (2) Internal KazMPIRE Team (granular roles: Ops, Support, Finance, Gate Staff), (3) Experience Hosts (manage events & attendees/guests), (4) Host Venues, and (5) Payday Sales Merchants / Stalls.
- **Best-Practice Direction to Benchmark in `F-06` & `F-12`:**
  - **2 Surfaces, 1 Capability Engine** (never 5 separate codebases):
    1. **Internal Ops (`internal workspace`):** Founder + Internal Team with granular capabilities (Gate Staff sees scanner only, Support sees orders, Founder sees everything).
    2. **External Partner Workspace (`partner workspace` — e.g. *KazMPIRE Studio*):** One adaptive workspace for Hosts, Venues, Payday Merchants, and Brands — sidebar/modules adapt dynamically based on `organizationType` + capabilities.

---

<a id="legacy-17"></a>

### Legacy 17. Spatial "Road / Boulevard" Layout, Parallax & 3-Room Metaphor (Unapproved Candidate)
- **Concept:** "The Empire of Every City" — scrolling through `Outside` feels like walking/driving down a clean city avenue/boulevard, where the side margins ("Roadsides") create native, non-intrusive inventory for rented **Billboards** and **Roadside Stalls** (referencing `_archive/builds/Kazmpireroad-main`, `KazmpireGoogleKazspired-main`, and `KazmpireGoogle-main`).
- **Hero & 404 Continuity:** Reference `KazmpireGoogle-main`'s main hero billboard (directly after floating header, followed by the 5 sub-menus) and its 404 page; sustain the road journey metaphor in end-of-feed footers (*"You've reached the end of the road"*), empty states, and 404s.
- **Parallax & UX Guardrails (to benchmark in `F-01` & `F-10`):**
  - **Good:** Subtle, lightweight parallax (`prefers-reduced-motion` compliant) for atmospheric depth + clean between-section Roadside Stops on mobile & desktop.
  - **Bad:** Moving/parallaxing clickable stalls *behind* foreground cards (causes mis-taps, readability loss, and jank on budget Android phones).
  - **Desktop (`≥1280px`):** Centered clean white content lane ("the Road") + outer left/right margins ("Roadsides") hosting architectural, non-flashing Billboards & Stalls with clear `Sponsored` / `Stall` disclosure.
  - **Mobile (`<768px`):** No crushed side gutters — "Roadsides" translate into clean, full-width **"Roadside Stops"** spaced naturally between feed sections (e.g., every 6–8 items).
- **3-Room Physical Metaphor:**
  - **`Outside`** = **The City Avenue / Road** (open, crisp sunlit white boulevard, billboards & stalls along the way).
  - **`Circle`** = **The Lounge / Courtyard** (stepping off the road into a warmer, calmer social table with your people — zero billboards).
  - **`Pocket`** = **The Wallet / Wristband Sleeve** (pure distraction-free utility, tactile pass cards, zero ads, instant QR scan readiness).

---

<a id="legacy-18"></a>

### Legacy 18. Watch Orders, WhatsApp/Email Lifecycles & Viral Cultural Moments (Unapproved Candidates)
- **Watch Orders (Movie Social Hook):** Curated franchise/marathon viewing sequences (e.g., *Release Order* vs. *Chronological Order* vs. *"Watch Before Avengers: Doomsday"*) with progress checklists, runtimes, Overnight Movies tie-ins, and shareable progress cards.
- **WhatsApp & Email Notification Lifecycles:** Triggered lifecycle messaging across booking confirmation, T-24h / T-2h countdowns, `Doors Open` live alerts, 24h Pending Payment reminders, post-event 24h unlock alerts, and NDPA-compliant opt-out controls.
- **Lagos-Life Viral Cultural Share Moments:** Relatable, culturally resonant shareable moments/cards designed for organic WhatsApp Status, IG Stories, and X virality (expanding on Section 14).

---

<a id="legacy-19"></a>

### Legacy 19. Findings from an earlier product prototype
- **"Stay or Run" Live Venue Health Pulse (Cinema/Venue Detail):** Crowd-sourced 2-hour check-in verdict (*"Stay. The place is behaving · 100%"*) with 4 Lagos-native signals: **AC** (`Just right`), **Light** (`Gen steady`), **Sound & Screen** (`Clear`), and **Queue** (`11 mins`).
- **Digital LED Billboard Self-Serve & Walk-In Radius Mechanic (`Outside`):** Corridor-scoped LED banner (e.g. `MARYLAND MALL DIGITAL LED • LIVE`) with `Pause board` control, walk-in radius offers (`FOOD • 2 MINS WALK — Show this board at the counter for 15% off`), and an `OPEN SLOT` self-serve CTA (`Rent board • ₦15k/day — seen by 2,000+ moviegoers daily`). *(Note: keep billboard inventory strictly inside `Outside`, zero billboards in `Circle` or `Pocket`.)*
- **Dual-CTA Experience Cards (`Get ticket` + `Start a Hangout`):** Every discovery card pairs solo checkout with one-tap group planning directly on the card, plus `"Plan with friends"` on trailer cards.
- **"Price Police" Verified Group Promos (`Season Promos`):** Seasonal/Detty December group deals (e.g. *"Squad of 6+? Popcorn combo on the house"*) backed by mandatory **old-price proof** to eliminate fake discounts.
- **Venue Detail `Arrival` Sub-Tab:** Dedicated `Movies | Arrival | Nearby` tabs on venue pages so attendees can check arrival/logistics details before heading out.
- **High-Warmth Lagos-Native Microcopy Patterns:**
  - Hero: *"Good plans start outside. Find an experience. Go your own way, or bring your people."*
  - Trailers: *"Worth your evening? See what is showing before you settle the squad debate."*
  - Offers: *"Good things, close by."* / *"Your business. Your sure plug."*
  - Pocket: *"Ready when you are. Your account, passes and the people you're bringing."*
- **Overnight Add-On Upsell:** Physical comfort add-ons (e.g. *Blanket add-on* alongside *3 Movies + Spag & Turkey*) with transparent seat-count scarcity (*"Only 23 seats left"*).
- *(Excluded per Section 15: `Kpoints` appeared in the prototype's Pocket tab and was intentionally not imported.)*

---

<a id="legacy-20"></a>

### Legacy 20. Granular Mechanics & Figures from `App Social Feature Design` Chat (Unapproved Candidates)
- **Host-to-Earn Retroactive Hangout Ladder:** *(Graduated & locked in `DECISIONS.md` §A14: `3–10 = ₦500` → `41+ cap = ₦1,500/ticket`; `Social Hangout` follows direct `1%` cashback rules.)*
- **1% Cashback & Anti-Stacking:** *(Graduated & locked in `DECISIONS.md` §A14 for `F-09`.)*
- **Overnight commercial assumptions:** Validate proposed event hours, remittance, refund cutoff and fee caps against current configuration and approved terms. Earlier sample prices are historical.
- **Swap proposal:** Consider one swap per fully paid pass, invalidating the prior QR. Reserve and recall rules live in DECISIONS §A14.
- **3-Tier Payday Platform Fee Structure & 3 Offer Modes:** `0%` active cycle slots · `2.5%` alumni / Sure Plug off-window · `5%` standard off-window · `1.5% / 3%` stays/rentals. Modes: `Payday Discount (15%–20%+ off)`, `Payday Bundle / Freebie`, `Payday Group Pool` (`Ready Now` or scheduled `Pre-Order`).
- **Pool Timers:** `75%+` `Make Pool Public` boost; `48h` pool extension; `15-min` lock-in; incomplete pools refund to Pocket spend balance (or bank minus gateway fee).
- **9 Modular Experience Toggles & Brand Studio Ads:** Toggles: `Cashback`, `Hangout Spin-Off & Host Earnings`, `10% Reserve`, `Pay For Me`, `Gift Pass`, `Share Pass`, `Swap`, `On-Site Stall Rentals`, `Build Your Outing`. `3` ad channels (`Rent Billboard on KazMPIRE` [5-slide loop, Side/Roadside, Full Takeover], `Promote Brand / Promote Stall`, `Ad Marketplace`). Note: `My Circle` and `Pocket` are strictly ad-free; public `Tribe`/`Gists` can carry 5-ad Billboard / Promoted Stall slots.
- **Social, Trust & Discovery Micro-Mechanics:**
  - `Smart Invite Others` Drawer: `Your Circle` multi-select + 6 external share pills (`WhatsApp`, `IG/Snap Story Card`, `X`, `Campus / Dept`, `Church / Fellowship`, `Work / Office`) with cold-start elevation.
  - `Match Me`: 4 intent tags (`Plus-One`, `Group Table`, `Carpool`, `Networking`), per-event NDPA opt-in, silent `Side-Step`, mutual `Handshake`/`Hug` → 1:1 chat (`Blind Date` parked for V1).
  - `Tribe` natural reaction tags: `E Sweet`, `E Choke`, `E Loud`, `E get as e be`.
  - `KazMPIRE Guide` Gate: `5+` verified ratings AND `70%+` positive for distinction badge; 5 `Not Worth It` issue chips; **Rate the Cinema** (AC, screen, sound, seats, popcorn/hall).
  - `5-Category Trust Reporting`: `Fake Discount / Price Inflation`, `Non-Delivery / No-Show`, `Spam / Unauthorized Promo`, `Harassment / Safety`, `Wrong Location / Closed Spot` (pre-24h reports auto-hold merchant payout release).
  - `Stays` Readiness Gate: Early-access interest + `Vouch a Stay Host` until `3–5` verified properties onboard.
  - Keep Get Pass as the primary action and Start Hangout as the secondary action. Review official support channels and brand domains privately.
  - Universal Search capsule (`What`, `When`, `Who` + Lagos corridor chips), highway street-sign headers (`Check out [Area] →`), `85 / 10 / 5` color trigger map, `youtube-nocookie.com` trailers, and **Drawer vs. Page rule** (quick actions in bottom drawers preserving scroll; full entity pages inline).
- *(Quarantined / Unapproved variants noted: `Guest Services`, `Opportunities`, `Anywork`, `At the Door Right Now`.)*

---

<a id="legacy-21"></a>

### Legacy 21. Net-New Gems from Turns 1–330 of `App Social Feature Design` (Unapproved Candidates)
- **Offline `Ad Marketplace` (Off-Platform Media Buying):** Physical billboards/LEDs, print, radio/TV, BRT/transit, and influencer placements with upfront rate cards, **LASAA** structure permit & **ARCON** creative vetting badges, lead-time tags (`24–48h Print`, `7–14d Physical`), **Proof-of-Placement (PoP)** photo/tear-sheet verification before payout release, and auto-generated trackable KazMPIRE QR / short links.
- **2-Touch `Build Your Outing` Funnel & Host-Conflict Rule:**
  - *Pre-Checkout:* Compact `+ Before | + During | + After` strip directly between Pass quantity and `Pay Now` (zero extra steps for solo buyers).
  - *Post-Checkout:* Confirmation sheet shows QR stub + `"Complete Your Night Out"` 3 shortcut cards (Stalls, Nearby, Gems).
  - *Fulfillment Ownership:* `Before` & `After` (off-site) = Direct with KazMPIRE; `During` (in-venue / in-Stay) = **Host-Approved Only** (host's bundles, paid On-Site Stalls, or approved Event Vendors).
- **WeChat-Style 2-Key Social Unlock & `Vouch` vs. `Sure Plug` Split:**
  - `Outside`, Public Hangouts, Public Pools, Tribe, Public Gists, and Gems are **100% publicly readable** without login.
  - Social writes (`My Circle`, posting Gems/Gists, Gestures, Tribe) unlock via **(1) Buying/claiming a Pass** OR **(2) Vouch Invite**.
  - Separate **`Vouch Invite`** vs. **`Sure Plug Invite`** buttons in Pocket (Sure Plug routes vendor directly into Brand Studio; 2 complimentary Brand Page slots are a **one-time allowance per verified account** to prevent slot farming).
- **Canonical Community Grammar, 6 `@vouchtag` Actions & Gem Deduplication:**
  - Grammar: `Your Circle` (plural), `@vouchtag` / Name (named singular), `someone in Your Circle` / `a KazMPIREAN` (unnamed singular), `KazMPIREANs` (community), `Guests` (booking UI).
  - 6 Vouch Actions: `Onboard Person`, `Vouch KazMPIREAN`, `Vouch Gem`, `Vouch Sure Plug`, `Verified Buyer Vouch`, `Vouch Stay Host` + **"Claim This Gem"** loop (prevents duplicate orphan listings when a Brand Page already exists).
- **Exact 5 `"Not Worth It"` Issue Chips:** `Overpriced for value`, `Poor service / slow`, `Vibe / crowd missed`, `Sound / screening issue`, `Not as described`.
- **Ops, Hardware & Pre-Money Legal Gates:**
  - Historical launch prerequisites are covered by the release records (legacy document). Provider delivery and settlement still require operational evidence.
  - **4 Canonical Codes:** `Pass Code` (gate), `Food Code` (meal/stall), `Pin Code` (Admin/Staff one-time login), `4-digit Pickup OTP` (outside-gate non-food Meet-at-Event handoffs, zero KazMPIRE package custody).
  - **Door Scanner & `VenuePathwaysPanel`:** Independent `Entry ✓` & `Food Pack ✓` check-offs, offline rotating HMAC QR seed, audio/haptic feedback, `$0` Google Maps + on-demand `Live check` across 7 Lagos corridors, `.ics` calendar export, and **Group Block Seating** (center rows via 24h-cutoff headcount lock).
  - **Success measure and compliance.** Track paid experience passes per week. Review privacy, tax, company, trademark and commercial data licences with qualified advisers before implementation.

---

<a id="legacy-22"></a>

### Legacy 22. Net-New Gems from `_archive/`, Machine & Past Audits (Unapproved Candidates)
- **Canonical Glossary & Admin Glossary Tab (`GL-01`–`GL-28`):** Maintain a living vocabulary registry (filtered against Section 15 exclusions) surfaced in an Admin `Glossary` tab.
- **Discovery & Movie Social (`01_instacritic_audit.md`):**
  - Movie **"Bottom Line"** 2-sentence consensus + composite IMDb/RT/Metacritic score + *"Watch Outside in Lagos"* CTA.
  - **Lagos Outing Mood Chips** (`Date Night`, `Squad Reset`, `Mind-Bending`, `Nollywood Vibes`, `Thrilling`, `Hilarious`, `Payday Treat`).
  - **Wishlist-to-Lineup Triggered Alerts** (`Want to Watch` / `Want to Go` / `Attended` auto-notifying when a wishlisted movie joins an Overnight lineup).
- **Checkout CRO, Recovery & CRM Migration (`06_cro_growth_mechanics.md`):**
  - Verify that rechecking availability preserves form inputs when a seat hold expires.
  - **4-Touch Abandoned-Cart Recovery** (`T+15m` WhatsApp → `T+1h` Email → `T+6h` WhatsApp → `T+24h` Email via `kaz.ng/r/<token>`).
  - **Legacy FluentCRM Migration** (existing contacts/tags + `T+12h` post-event NPS loop routing `1–3★` directly to KAZ on WhatsApp for service recovery).
- **Edge SEO, `kaz.ng` Worker & Staging (`05_seo_aio_geo_aeo.md`):**
  - **Hono Edge `<head>` + JSON-LD** (`Event`, `MovieTheater`, `FAQPage`), Day-1 `noindex` fix + edge `301` redirect map, AEO 40–60 word answer blocks.
  - Verify attribution continuity for `?h=` across the existing `kaz.ng` redirect and social previews.
- **UI, Ops & Growth Gems:**
  - **Fixed-Height (`356px`) Dark Multi-Pass Sleeve** (`.pass-notch-cut`, `#FFFFFF` QR quiet zones, Vaul `"All Passes"` switcher) + **Fill Progress `%` Bars** (replacing raw seat counts).
  - **T-3h Pre-Order + `"15 Mins Away"` Lagos Traffic Prep Trigger** + **4-Stage `Food Code` Escrow Tracker** + **3-Layer Hybrid Stall Ranking**.
  - **Live Cinema Screen Birthday Shoutout** (`3+` Guests) + `"X Years as a KazMPIREAN"` anniversary card + **Geo-Fenced Temporary Venue Room**.
  - **Cross-Device Ad/Stall Parity (`GL-14`)**, **Daypart/Weather Ad Targeting**, **Cascade Disable** on per-Experience Admin toggles, **`Park, Never Delete` (`GL-19`)**, and **`bachs.io`** future `PaymentProvider` target.

---

<a id="legacy-23"></a>

### Legacy 23. Consolidated Net-New Candidates from Full Machine, Cloud, Lovable & AI Studio Scans (Unapproved)
> Historical research consolidated from earlier product experiments. These alternatives require review against later decisions.

#### 23A. Discovery, Cinema Intelligence & Overnight Experience
- **Demand-Gated Auto-Unlock & Sequential Hall Scaling:** Auto-open the next scheduled Overnight date at `25` paid passes on the prior date OR `25` unique waitlist entries (`24h` priority window); scale sequentially `Hall 1 (56) → "checking" (hall2_pending waitlist) → Hall 2 (112)` with band-only `"Last few spots"` scarcity and the **"No End Time Ever Published"** rule (`endDate` omitted in UI & JSON-LD).
- **Paid-Pass Movie #3 `"VS"` Midnight Duel & 8:00 PM Games Competition:** Public sees live `%` split, only paid Passes vote (`48h` cutoff, cinema-server pre-cleared, ballot transfers with shared pass, tie or paid-seat threshold unlocks a 4th movie) + head-to-head **8:00 PM Pre-Movie Games & Intermission Trivia** (`game_prizes` + in-app Games Leaderboard).
- **Pre-Cinema Street-Smarts:** **Safe Break (`"Pee or Hold Am"`)** 3-min quiet bathroom timestamps, **Plot-Twist / Jump-Scare Shield**, **Spoiler-Free Mid/Post-Credits Stinger Alerts**, **`₦10k Trap` 14-Day Streaming Sentinel** (Netflix/Prime arrival warning), **Bridge Clock** (true feature start minus 22–45m ads + Third Mainland/Lekki commute feasibility), and **After-Credits Extension Pass** (`15–20%` off nearby suya/chops spots).
- **Discovery & Movie Utilities:** Automated **YouTube + TMDB Trailer Pipeline** (poster facade zero-iframe bloat, 30d YouTube metadata refresh, editorial queue, Hero `"Watch Recap"` modal), **Direct Cinema Schedule Submission Portal** (`last-verified` + user error flag, zero scraping), **Two-Sided Hype Meter** (`"Lagos Says Confam. Critics Say Mid."`) & cinema-only **`"Worth the Hype"` vs. `"Just Noise"`** binary poll, **Side-by-Side Comparison Engine**, **Occasion-First Movie Finder**, **Budget-Bracket Filters** (`Free / Under ₦10k / Baller`), **Weekly `"Weekend Cheat Sheet"`**, **Explore by Month** mood strip, **Watch Order Accelerators** (`Essential Only`, bulk *"Mark up to Endgame watched"*, DB-configured Franchise Readiness Ranks + 9:16 card), **Dynamic Live-Supply City Switcher** (`City → Area + Optional Landmark`, max 2 levels), and **Silent Demand Capture** on unlaunched tabs (zero public counters).
- **Unified Non-Cinema Categories & New Formats:** `Play & Turf`, `Rooftops & Lounges`, `Beach & Open Air`, **`Night Stays & Rest Stops`** (`10 PM–11 AM` crash pads near overnight venues), **Group-Only Daytime & TV Series Watch Parties** (RSVP-first → pay on quota), **Secret Mystery Screenings**, **Giveback Hangouts** (receipt/photo proof), **Crowdfunded Tilt Pools** (all-or-nothing + public Budget Proof), **Sponsor a KazMPIREAN** (diaspora Free Pass Pool), **Experience / Wedding Registries**, **Kids & School Excursions** (off-peak Tue–Thu, zero child accounts, parent OTP, 1:8–10 chaperone lock), and **Cinema Crawls & Campus Runs**.
- **Holiday planning:** Consider a holiday schedule excluding the Dec 31 crossover, per-night kitchen availability and paid-only venue directions where appropriate. Check current venue disclosure rules before changing visibility.

#### 23B. Circle, Social, Campus & Trust
- **Brand hosting tools (unapproved).** Co-hosts and recurring templates remain ideas. The proposed purchase, deposit or brand requirement for public hosting was rejected in #62. See DECISIONS (legacy document).
- **6-Entity Rating Matrix & Rate-to-Gist Auto-Publish:** Rating a movie auto-publishes a Movie Gist + updates KazMPIRE Audience Score; extends across Movies, Experiences, Venues/Gems, Brands/Stalls, and Stays while banning public star ratings on individuals (private *"Would you hang out again?"* only).
- **Social & Match Upgrades:** Double-opt-in **Connect Cards** (`%` Match Score, niche tags), **"Who's In the Room"** opt-in avatar/vibe mix, **Neighborhood Convoy / Carpool Pickup Selector** (mandatory NIN driver vetting), **Cloneable Multi-Stop Night-Route Templates ("Vibe Rooms")**, **Squad Milestone Unlocks ("Squad Aura Meter")**, **VIP Lounge Table Minimum-Spend Slot Visualizer**, **Silent Cinema Buddy** toggle, **Seat-Neighbor Vibe-Zoned Seating** (`Quiet Cinephile`, `Hype Reactor`, `Campus Squad`), **6-Hour / 24-Hour / 72-Hour Auto-Archiving Venue & Match Chats** (with Dispute-Hold Retention), and **30-Day `@vouchtag` Quarantine**.
- **Identity, Loyalty & Retention:** **Collectible `"Director's Cut"` Torn-QR Stubs** + Stub Wall + Stub Bounty, **Edition Passport** (access-first loyalty), **Outside Streak** (with grandfathered OG CSV import), **7:00 AM `"birthday"` Protocol**, **Sunday 8 AM / 2 PM Two-Beat Post-Show Ritual** (**Dawn Survivor** badge + **Next-Date Ballot** with `₦500` comeback credit), **5 Category Leaderboards + Central Empire Roster**, and **`Spin a Movie Character`** identity.
- **4 Ironclad Privacy Walls & Empire Watch:** `2km` area fuzzing + Home/Work **Ghost Zones**, **`kaz.ng` email/contact relay** (`a private relay address`), **1-Tap Silent Distress Exit (`The Empire Watch`)**, **3-Strike Venue Accountability & Silent Due-Process** (24h counter-evidence window, neutral unlist notice, zero public shaming), **10-Sec Live Face/Shop Video Verification (`ID-Checked`) + 3-Report Auto-Hide**, and **Quarantined Cohort Contact Exchange Guardrails** (`50–100` cap, `KZ_` VCF prefix, 30d auto-purge, decoy leak-tracker, `<2%` report gate).
- **`More Campus` / `MoCampus` Student Layer:** Broad `More Campus` student-life filter/badge (`MoCampus` = cinema sub-initiative) with `.edu` + non-`.edu` manual/ID verification for Nigerian schools, **Hall Plugs**, **Campus Clash / Outside Cup**, **MoCampus Convoys**, and **MoCampus Pop-Up Screenings**.

#### 23C. Checkout, Payments, Pools, Stalls & Monetization
- **Checkout & Reserve Precision:** **Single Ticket + Stepper + Automatic Group Reward Perks** (replacing multi-tier group pricing), **Paystack Micro-Transaction Fee Waiver** (`<₦2,500`) & cap crossover math, **Monthly Midnight Anniversary Price Escalation**, **Paid Flex-Swap Pass (`Swap Shield`)** (`₦1,000–₦1,500`, framed as Flex Pass not insurance), **1 Free Self-Serve Postpone (`≥48h`)**, **Standalone `+ Add Food Pack`**, **Multi-Date Cart & Squad Availability Poll (`kaz.ng/poll/<id>`)**, **10-Min "In-Flight" Bank Transfer Grace + Payment Rescue Desk**, **10% Reserve Anti-Abuse Limits** (`25%` capacity cap, max `2`/event, `TOPUP_PENDING` 10-min KV soft-lock, hard-cost cinema seat guard `NYA-35`, `"Hold My Spot Till Payday"` drawer + scheduling-aware 30d Comeback Credit rollover, `3–5` business day Naira refund SLA), **Waitlist Queue Position + 15-Min First-Claim Hold**, **Ticket Rescue Market / Last-Minute Seat Sniper**, **Surprise Reveal on Friend Pass Claim**, **`"What Dey Inside"` Margin Shield**, and **Cashback FIFO Tranche Ledger** (scheduling-aware expiry clock + `25%–50%` redemption cap + Negative Clawback on refunds).
- **Pool Hardening:** Per-contributor Paystack fee-delta gross-up, **Paystack Virtual Account Numbers (VANs)** per Pool, serial overfunding lock, **Smart Tier Downgrade** on underfunded pools, and **AML/Mule Cap** (`₦250,000` max on Wishlist/Gift pools + 24h hold).
- **Stalls, Services, Freshare & B2B:** **Services Fixed-Package Standard ("No DM for Price")** + Lagos axis travel fees + **Service Completion Code**, **Final-Hour Stall `"Flash Clearance"` Drop** (30–50% off inside Venue Room), **Stall Delivery Mode Toggle** (`Venue Gate Drop-off` vs. `Pre-Event Delivery`), **2-Slot Area Merchant Rule**, **80/20 Real-Time Gate + 24h Audit Host Escrow Split**, **Freshare 2.0** (`Bring Your Plug`, `Bring Your Trusted Rider` + 4-digit Delivery PIN, 5-state bulk staples runbook, Meat Sharing), **Gate Runs** (`₦500` micro-bounty), **Expanded Outing Non-Food SKUs** (Shuttle, Early Lounge, Comfort Kit, Priority Beanbag, Breakfast Pack), **B2B Corporate Concierge & Private Hall Buyouts** (`15–300` guests), **Demand-First Reverse Marketplace**, **Studio Premiere Subsidies & FMCG Sampling**, **Privacy-Shielded B2B Broadcasts**, **Curated `/jobs` + `Roles → Anywork`** (Proof-of-Execution Street CV), and **KazWorks White-Label**.
- **Quarantined Conflict Resolved:** Host Hangout Ladder locked in `DECISIONS.md` §A14 (`3–10 = ₦500` → `41+ cap = ₦1,500/ticket`).

#### 23D. Outdoor Billboard Specs, Pocket & Viral Share Artifacts
- **5-Format Physical-Web Billboard Matrix:** `Overhead Masthead` (`1280×720`), `Expressway Bridge` (`970×240`, max 2/corridor), `Street Totem Pylon` (`400×600`), `Street Mupi Lightbox` (`600×450`), `Corner Directional Signpost` (`0 KB` text blade) + **0 KB Free Corridor Utility Signs**, **`Roadside Spot`** 1-of-1 naming, **3-Tier Hyper-Local Billboard Pricing** (`₦15k/₦45k/₦120k` + `"Presented by [Sponsor]"` offline passbook watermark), **5-Ad Billboard Inspection Drawer**, **Scroll-Pause Activation**, **`Save to Pocket` Ad Perks**, **Promoted Search (Cap = 1)**, **YouTube ToS Ad-CTA Guard**, and **Bolted Steel `DigitalGantryClock` + `GantryTrafficMatrix`**.
- **Pocket & Arrival Utilities:** **Apple Wallet-Style Stacked Swipeable Pass Deck**, **1-Tap QR "Scanner Boost" Mode** (`240×240px` `#FFFFFF` halo) + `30s` rotating QR, **`"My Night Run"` Personal Timetable** (T-15m vibration alarms), **1-Tap Rideshare Deep Links** (`"Kazmpire Carpark"` vs. Venue Entrance + `"Copy for Uber / Bolt"`), **Apple/Google Wallet Export**, **Private Suggestion Box** (`"Got an Idea for KazMPIRE?"` in `Pocket → Account`), and **6 Explicit Pocket Pass States**.
- **8 Additional Viral Share Cards (expanding §14):** *"Who Dey Drag Us Back?"* Squad Pressure Card, *"We Beat the Economy"* Thermal Receipt, *"Split the Difference"* Rebate Voucher, *"Borrow Me Confam"* 10-Min Proxy Pass, *"First 100 Witness"* & *"Cinema Landlord"* District Leaderboard, *"After-Party Roll Call"* Mosaic, *"Zero-Bar Survivor"* / *"Squad SOS"* Beacon, and *"God When?"* Bucket List Moodboard.

#### 23E. Ops, Compliance, SEO/AIO & Architecture
- **Door & Kitchen Ops:** **1-Tap Batch Refreshments Button** (`Mark All Checked-In as Refreshments Served`), **3-Station Door Authority Segregation** (`Door Entry`, `Food & Drinks`, `Refreshments` + `wrong_station` scan guard + `21:30` manifest cache + earliest-timestamp offline merge + duplicate-device alert), **Live Check-In Sales Continuation** (until `3:00 AM WAT` + auto-pause when no verifier online), **In-Check-In Pass Transfer Station-Sync Rule** (transfers stay `pending` when door phones are offline), **Offline `Pay at Door` Quick-Sale Logger**, **`+ Add Booking` Manual Backend Entry & Payment-Source Reconciliation**, **`"To Do Now"` Top Queue + Exact 4-Pack Vendor Tally**, **Built-In `"How to Use"` Crew Cheat Sheet**, **Soft-Delete Restore-Only Trash**, **Kitchen Meal Tally View** & **Vendor Stock Ledger**, **`Outage Holds` & `/closeout` Reconciliation**, **Printable Paper Manifest Fallback**, and **Guest Guide Operational Rules** (step-out re-entry protocol, daybreak stay-inside buffer until 6 AM, 72h birthday notice, power-bank/AC onboarding copy).
- **Admin, Growth & Compliance:** **Admin `Sources, Legality & API Requirements` Registry**, **Staging `Honest Phase Switcher`**, **`/review` QA Harness**, **Autonomous Marketing 5-Engine Cron** + **15-Min SMS Fallback** + **AWS SES Quiet Hours (`10 PM–8 AM WAT`)**, **6-Day Payday Week Messaging Cadence**, **Seasonal `"January Cliff"` Playbook (`Budget Plug & Earn Mode`)**, **Outbound Vendor Click-Redirect Analytics (`/redirect/:vendorSlug`)**, **Meta Server CAPI & Google Ads Offline Enhanced Conversions** on manual approvals, **AIO/GEO Discovery (`/llms.txt`, `/llms-full.txt`, AI-crawler `robots.txt` + WAF exemption)**, **`CinemasNG` (`cinemasng.com`) Funnel**, **Structured `kaz.ng` Vertical Short-Links** (`/m/`, `/o/`, `/c/`, `/p/`, `/s/`, `/@vouchtag`), **Billboard-Native Gantry System Screens (`404/403/500`)**, **Dark Reader Opt-Out**, **Network-Aware Data-Saver Degradation (`<600KB` 3G shell)**, **Strict `NULL` Credential Gate + `300s` Settlement Buffer + Zero Turnstile on Paid Checkout** (3-layer anti-spam on free public forms only), **NFVCB & NAFDAC Compliance Gates + `KazMPIRE Limited` Statutory Receipts**, **D1 → PostgreSQL Portability & Nightly D1→R2 Backups**, and **`media.kaz.ng` R2 CDN**.

#### 23F. Net-New Delta from T3 Deep Scanner
- **5-Tier Availability Spectrum, Card De-Duplication & Tagline Gate:** Exact 5 badges (`Booking Ongoing`, `Few Spots Left`, `Hall 1 Sold Out`, `Sold Out`, `Booking Hasn't Opened Yet`), **Card De-Duplication Law** (no edition numbers on public cards; rules live in modals), and **Tagline Gate** (`"The Empire of Every City"` unlocks publicly only at `>=2` active cities).
- **Pass display:** Evaluate a high-error-correction QR with a centred brand mark and test scan reliability. Meal quantities and collection follow DECISIONS §A14.
- **Ops & Integrity Guardrails:** **`No Public Surface Without Its 1:1 Admin Screen`** rule, **Capacity Drop Protocol** (lowering spots flips to `Sold Out`, never auto-cancels confirmed bookings, surfaces exact over-allocation), **Manual Pass Code Lookup Guard** (must verify Buyer/Guest Name or last-4-phone-digits in SQL `WHERE`), and **FCCPA §120 / Cinema Failure Protocol** (original-rail refunds first, fee waiver for qualifying emergencies, guest choice of `Free Rollover Pass` or full Naira refund on cinema power/cancellation incidents).
- **Growth & CI Hygiene:** **Reseller Co-Branded Flyer Generator (`kaz.ng/<slug>`)** (strips founder phone/IG so leads stay with reseller), **72-Hour Launch Tracker** (`H+0..H+71` go/extend/hold triggers), **`check-copy.mjs` CI Guard** (banned-term + zero-em-dash check), **90-day nightly D1→R2 encrypted backups + Backblaze B2 fallback**, and isolated `kaz-ecosystem` **AWS SES `eu-north-1` tenant**.

#### 23G. Net-New Delta from Chrome Lovable Scanner (All 17 Workspaces)
- **`Reality Check` Venue Pulse (5-Metric Upgrade & Anti-Spam):** Replaces retired `"Stay or Run"` with `Reality Check` (`Confam` / `Watch Out` / `Flop`) across **AC & Climate**, **Power / Gen**, **Audio & Screen**, **Queue & Service**, and **Parking & Security**; only attendees scanned in the last **4h** can submit 3s micro-reports, with **3h auto-decay** and auto-flip to `Watch Out` if **3+ reports** flag `Hot` within 20 mins.
- **`No-Gbege` Quiet Hall Etiquette Seal & In-Hall `Call Floor Usher`:** Pre-booking quiet-hall pledge (no calls/torches/voice notes) + discreet floor-usher alert button; **48h Post-Screening Spoiler Vault** unlocking at end-credits for verified ticket holders.
- **2D City-Block Grid, Curb Distinction & Single Dominant Energy Law:** Building-block multi-card rows separated by dashed road lines, `"Enter Street →"` / `"Turn Into Lane →"` corridor sub-pages, explicit curb split (`Left Curb: Roadside Stalls` vs. `Right Curb: Billboards + Nearby Gems`), **Single Dominant Energy Iron Law** (max 1 accent color per card), and **Indoor-Only Overnight Photography Guardrail** (never outdoor parks/tents).
- **Strict Credential Disambiguation & Split-Lane Offline Routing:** Never overlap `"Pass"` and `"Passcode"` (`Guest Pass` QR · `Admission Code` 4-digit · `Food Code` 4-digit · `Booking Reference` `KAZ-26D-7X9` · `Staff Pincode`); **Split-Lane Offline Routing** (`A–M` / `N–Z`) when door phones are isolated, **Event Lead 2-Tap Device Reassignment**, **`18+` Age Gate** checkbox + scanner ID prompt for nightlife/alcohol events, and **`.well-known/assetlinks.json`** (Android TWA) + **AES-GCM encryption at rest** for phone/NIN in D1 + **Strict Verified-Payment-Only Pixel Firing**.
- **Flaker Clause & `"Chairman Clear This Bill"` Viral Card:** Committed split shares cannot pull out within 12h of event; `Pay For Me` `"Chairman Clear This Bill"` card (`[Clear This Bill]` / `[Decline with Respect 😂]` + `Honourable Sponsor` plaque); **Post-Purchase 4-Step Onboarding** (`Locked In!` → Offline PWA install → Movie #3 Duel Vote → Pocket Pass) with token-based magic links to survive social in-app WebView cookie drops.

#### 23H. Net-New Delta from Google AI Studio (`one prototype`)
- **Pure Frosted Menus + Active-Label-Only Bottom Dock Morphing:** Neutral frosted glass for both top 5-tab pill bar and bottom 3-tab dock with zero colored pill fills (color comes strictly from 3D icons); only the active bottom-dock tab expands to show icon + label while inactive tabs collapse to icon-only (+ pass badge on Pocket).
- **Exact Floating Header, Anchored Weather Popover & Zero-Footer Shell:** Compact header `[Round K Logo + KazMPIRE] | [Search] [City + Live Temp] [Light/Dark]` (no clock/date, no consumer footer); tapping City+Temp opens an anchored Weather + City Switcher popover directly beneath the header; symmetrical floating WhatsApp + Back-to-Top buttons; **Single Pages vs. Drawers vs. Popovers Rule** (3 rooms + `/gate` + `/admin` are full pages; Search/Detail/Checkout/Pass/Legal/Install Guide are `vaul` drawers).
- **"Architectural Lagos Streetscape" Token Alternative & Theme+Date Card Identity:** Warm Concrete (`#F5F4F1`) / Tarmac (`#111110`) + `Plus Jakarta Sans` + `DM Sans` + `tabular-nums`; distinct artwork + **`Theme + Short Date`** badges (`Detty Dec · Dec 18`, `Action Night · Dec 19`, etc.) across 6 bookable (`58`-seat) + 6 waitlist dates.
- **Pocket `Transactions` Tab, Dark Wallet Sleeve Lips & Zero-Internal-Jargon Scrub:** Add DB-backed `Transactions` tab with `vaul` receipt drawer; `Food Included` vs `No Food` tag + quick `Order` action; visible **Owner Name + Event Title** on stacked dark wallet sleeve lips with `Previous / Next` + keyboard navigation; explicit **Zero-Internal-Jargon Scrub** banning dev strings (`"Phase 1"`, `"Sandbox"`, `"Zero login wall"`) from consumer UI + in-app `vaul` Legal Docs drawer.
- **Founder workspace and settlement controls.** Consider an internal decision library, handoff summaries, final cinema headcount after the refund cutoff, a margin check and a controlled host payout pilot. Verify all commercial terms privately.
- **Birthday perks.** Earlier research conflicted. K119 records the subsequent owner decision. See K165 through K170 for the details.

#### 23I. Net-New Delta from Google AI Studio (12 apps)
- **3-Layer Zero-Dependency Seasonal Snowfall (`<Snowfall />` + `snowfall_mode`):** Canvas flakes (`0.8–2.2px`, DPR capped at `1.5`, `IntersectionObserver` + `visibilitychange` pause, `prefers-reduced-motion` disable, `CLS = 0`) + 0ms JS static SVG snow-drift ridge & corner frost dendrites + Admin `snowfall_mode` (`auto` Dec 1–Jan 7 / `on` / `off`, returns `null` when inactive).
- **Streetscape, Pocket & Discovery Details:** `StreetDetailView` transit note + per-street stalls/hangouts (`Enter Street →` retiring `"See all"`); `Pockets` rented assets summary (`STL-LAG-XXXX` stall prefix alongside `KZM-LAG-XXXX` passes); `Saved` split into `Wishlist` + `Recently viewed`; Vatar-style floating top notifications + `~130–188 KB` gzipped JS mobile budget; ban third-party reference names in code (`AirbnbHeader` → `SiteHeader`).
- **Paid-to-Door & Ops Precision:** Explicit guest name+seat confirmation before issuing 1 physical hall tag + **clock-skew chronology flagging** across isolated door phones; **Authoritative Food Handover Owner (`Runners` model)** with stock-reconciled reassignment; **10:00 PM Batch Refreshments Fixed-Seat Snapshot** with individual skip/late correction; **Decoupled `Purchase Eligibility Identity`** (`one eligible purchase per verified order per destination`) + **Cloudflare Access verified JWTs** proposed to replace production staff PINs; **`393 × 851`** mobile viewport rule + explicit browser-local IndexedDB storage notice.
- **Quarantined Conflicts Flagged from `another prototype`:** Unified `Market` tab (`Food Prices` + `Payday Sales`) vs. `Offers | Prices`; flat `₦500`/extra ticket cashback vs. `1%` cashback; `10%–50%` Reserve range (OFF on ₦20k cinema seats) vs. `10%` flat; strict `parent_creator_id` / `venue_id` / `hangout_host_id` schema split + `Hangout Hosted by {Name} · Host is going` vs. `Remote host` labels.

#### 23J. Net-New UX Benchmark Gems from Reference Videos (`ref2.webm`, `ref3.webm` & `11.58.webm`)
- **Vatar Self-Serve Billboard Inspection & Booking Drawer (`ref2.webm`, `02:53`–`03:55`):** Tapping a billboard opens a modal showing all active rotating ads (`ON AIR · N ads take turns`) with direct CTAs, expiry dates, `Share link to this billboard` (deep-link), and `+ Add your ad to this board`; 1-screen self-serve booking (`2:1` banner upload → paste URL → Reach `Corridor / Lagos` vs `All Cities` → `₦ Naira` / `$ USD` toggle → upfront moderation policy notice → pay).
- **All-In Price Transparency Pill (`ref2.webm`, `00:19`–`00:22`):** Clear `Prices include all fees` pill + 1-time explainer modal (FCCPC trust signal for checkout).
- **Downloadable Referral QR PNG + Custom Referral Links (`ref3.webm`, `07:08`–`07:53`):** On `Refer a Host / @vouchtag`, let users **Save** a branded Referral QR code as a PNG + create up to 3 custom vanity referral slugs.
- **Profile Stamps & Full vs. Limited Privacy Preview (`ref3.webm`, `01:25`–`04:15`):** Toggleable **Outside Passport Stamps** on user profiles; **Profile Visibility Picker** (`Anyone` / `Your Circle & Hangouts` / `Hosts & Connections only`) with live **Full view vs. Limited view** preview card, plus `Blocked people`, `Request my personal data`, and `Delete my account` (NDPA 2023).
- **3D-Icon Host Onboarding Wizard (`ref3.webm`, `06:21`–`06:56`):** Clean 2-step card picker (`Experience` vs `Service` → 3D-icon category grid: *Food & Drink*, *Photography*, *Makeup*, *Catering*, *Chef*, *Massage*).
- **Multi-Account / Shared Device Access (`ref3.webm`, `03:30`–`03:49`):** **Device History** (active sessions with 1-tap `Log out`) + **Shared Access** (4-digit approval code to let a trusted team member log in on their device).
- **Ambient Top-Edge Shimmer & Individually Dismissible Quick-Start Rows (`11.58.webm`, `00:01`–`00:10`):** Soft animated stardust/shimmer gradient along the top rim of the active search/composer card (fading out when suggestions are cleared, `prefers-reduced-motion` safe) + stacked contextual starter rows with per-row `×` dismiss buttons.

#### 23K. `01_Outside_Wrapped` Detailed Spec (Monthly & Year-in-Review Recap)
- **Dual Cadence & Cutoff Rules:** **Monthly pulse** (triggers Monday closing each Overnight Movies → Payday Sales cycle; `>= 1` scanned Pass, Vouched Gem, or Hangout) + **Annual Year-in-Review** (`Dec 20–31`, cutoff `Jan 1 00:00 WAT`–`Dec 18 23:59 WAT`; `>= 2` scanned Passes or `>= 1` Pass + `>= 2` verified Circle/Gem/Pool actions).
- **Top-25%-Only Percentile Guard & 4 Named Personas:** Display percentile badges (`Top 5% Night Owls in Lagos`, `Top 10% Mainland Movers`) **only** when the user ranks in the **top 25%** so casual attendees aren't discouraged; assign 1 of 4 archetypes: `The Dawn Survivor` (3+ Overnight Movies to 6 AM), `The Table Captain` (2+ Hangouts hitting 3+ paid Guests), `The Street Compass` (3+ Vouched Gems/Guide ratings with helpful votes), or `The Outside Connector` (3+ friends onboarded via `@vouchtag` with paid Passes).
- **5-Slide Lightweight CSS/SVG Pacing, Privacy Toggles & Fallback:** Zero heavy video/WebGL (Data-Saver/2G safe) across 5 slides (Hook → Corridor Map → Taste & Outing → Crew & Impact → Persona & Final Flex); 1-tap toggle to hide Earnings, Cashback, specific venues, or friend handles before exporting `9:16` (WhatsApp/IG/Snap) + `1:1` (X) cards stamped with `kaz.ng/v/@vouchtag` (Give `₦500`, Get `₦500` on first `₦10,000+` Pass); 2-slide `"Your Next Chapter Outside"` starter fallback for 0–1 Pass users.


---

<a id="legacy-24"></a>

### Legacy 24. Net-New Findings from `_archive/research-and-audits/` & Live WordPress Audit (Unapproved Candidates)

#### 24A. Net-New Research Gems (`_archive/research-and-audits/`)
- **Automated Discovery Syndication Listings (`03_competitors_market.md` §3.3):** Syndicate free/limited "Discovery Listings" on `Tix.africa`, `Partyverse`, `TurnUp Lagos`, `TheDettyApp`, and `JaiyeTracker` pointing back to `kazmpire.com` while keeping 100% of checkout, fees, and CRM native.
- **Evergreen SEO Pillar Routes & HTML `<table>` AEO Fact Boxes (`05_seo_aio_geo_aeo.md`):** Dedicated evergreen SEO landing routes (`/overnight-movies-lagos`, `/lagos-cinema-showtimes`, `/deals/payday-sales-lagos`, `/guides/lagos-weekend-hangouts`, `/guides/midnight-movie-marathon-lagos`) with top-of-page TL;DR Fact Boxes and HTML `<table>` tier/meal comparisons for Google AI Overviews & LLM extraction.
- **Reserve-and-Dump Abuse Throttle (`07_feature_mechanics_benchmark.md` §1):** Users with `>= 3` 10% Reserve forfeitures within `60 days` are locked to full-pay-only for `30 days`; disallow applying Cashback to the initial 10% deposit (top-up only).
- **Host-to-Earn Anti-Wash-Buying & Dispute-Rate Clearance Gate (`07_feature_mechanics_benchmark.md` §4 & `04_economics_financial_model.md` §10.3):** At `event_end_at + 24h`, require `< 10%` refund/chargeback/complaint rate, `<= 30%` no-show rate on attributed passes, zero payout on same Paystack card fingerprint / device ID / bank account as the Host, and `₦5,000` min withdrawal + BVN/KYC name match + TIN/WHT tracking.
- **Pass Lifecycle Anti-Scalping Cap & T-2h Lock (`07_feature_mechanics_benchmark.md` §3):** Cap pass ownership transfers (Gift/Share claim) at **max 2 transfers per pass lifecycle**, hard-lock transfers at `T-2h` before doors open, and block `Food Code` redemption until parent pass is `CHECKED_IN`.
- **Multi-Account Payday Promo Farming Guard (`07_feature_mechanics_benchmark.md` §7):** Cap boosted Payday Sales offers at `1` per verified phone + Paystack card/bank fingerprint per cycle; enforce strict **no Cashback on Cashback** (earned only on net fiat paid).
- **Automated `T+48h` Post-Purchase Meal Upsell & `T+36h` On-Hold Auto-Cancel (`06_cro_growth_mechanics.md`):** Automated `T+48h` pre-event email/WhatsApp upsell targeting `Paid Guests` who checked out without a meal add-on, plus automated `T+36h` auto-cancel & seat release for unverified `On-Hold` orders.
- **VAT Turnover Threshold Auto-Toggle (`04_economics_financial_model.md` §10.3):** Track cumulative annual vatable turnover in Admin so `7.5% VAT` (`₦25M / ₦50M` Nigeria Tax Act small-business threshold) can be toggled cleanly when crossed.
- **Mainland Caution-Fee-Free Day-Rest Shortlet Bundles (`03_competitors_market.md` §3.4):** Negotiate caution-fee-free Mainland partner shortlets (Yaba/Surulere/Gbagada) bundled with Overnight Movies for post-8 AM rest or weekend group splits.
- **Movie Detail Cast Carousel & Soundtrack / Related Accordions (`01_instacritic_audit.md`):** Enrich movie detail sheets with Cast carousel and expandable `Related Movies` / `Soundtrack` / `Things to Know` accordions alongside "Watch Outside in Lagos".

#### 24B. Live WordPress (`kazmpire.com`) Cutover & Migration Findings
- **Legacy redirects.** Reconcile old store, account, host, event, registration, taxonomy and legal links with active destinations. Verify referral attribution, private pages, missing pages and redirect loops.
- **Affiliate continuity.** Reconcile historical host handles, attributed orders, opt-ins and payout obligations. Preserve valid referrals and reconcile conflicts privately. Follow K46 and K171 through K179.
- **Legacy reconciliation:** Verify order dispositions, contact consent and affiliate settlement in the restricted operational systems. Keep identities, payment amounts and analytics identifiers out of planning documents. Track verification in [#30](https://github.com/iamkazng/kazmpire/issues/30).
- **Legacy marketing proposals:** Verify current inclusions before considering any old ticket promises. Evaluate consent and opt-outs before reminders or abandoned-checkout follow-ups.

<a id="legacy-25"></a>

### Legacy 25. Post-Launch Copy & UX Polish (Logged Dec 15, 2026)
- **Overnight Movies Detail Drawer Description:** Temporarily removed the old "Doors open..." description paragraph from `CatalogDetailDrawer` ahead of `v1.0.0` launch; revisit post-launch with a concise, conversion-first 2-line version.
- **`Prices` vs. `Offers` Differentiation:** Build a live 2-column Lagos going-out price reference table on `Prices` (no waitlist form) to clearly separate it from `Offers`.
- **Host handles (#59, delivered with changes).** `kaz.ng/h/<handle>` lists upcoming public plans. The original root-level alias, redirect to one latest plan and automatic earnings attribution are outside this decision.
- **Declutter `Circle → Hangouts` Feed:** Keep `Circle → Hangouts` focused strictly on `+ Start a Hangout` CTA + clean live Hangout cards (title/date, host, going count, 1 CTA); move `Host-to-Earn` tier tables/explanations inside the `Start a Hangout` drawer.

## Vouch research

Research from 22 December 2026. These are ideas for discussion. No changes to the feature scope were approved through this comparison.

The [landing page](https://vouch.rsvp/), [public discovery](https://vouch.rsvp/discover), [privacy rules](https://vouch.rsvp/privacy) and [client code](https://vouch.rsvp/app.js) were reviewed. The public discovery results were empty and the signed-out payment flag was off. Authenticated and paid workflows were not tested. K numbers refer to the K records in this file.

### Ideas to consider

| Guest or host goal | What to explore | Existing context |
| --- | --- | --- |
| Understand what a Vouch means | Let someone confirm a specific claim and withdraw that confirmation. Separate a personal introduction from a recommendation or verified purchase. Avoid a single popularity score. | K105, K107, K115 |
| Find people with shared interests | Offer opt-in tags, local directories, visibility previews, small moderated rooms and rate limits. Test low participation and abuse reports before choosing a room size. | K106, K108, K110, K155 |
| Find Nearby Gems | Explore local recommendations by area and interest without disclosing exact locations or private visits. | K75, K76 |
| Join a private Hangout | Allow an organiser to review a request and optional answers. Keep approval, payment and admission separate. Show the minimum relevant information and support withdrawal. | K50, K51, K53, K139 |
| Follow a host, venue or cinema | Compare a followable calendar with individually saved dates. Test duplicate subscriptions, cancellations, revoked access and privacy-safe external calendar feeds. | K39, K52, K75, K85, K90 |
| Manage an outing | Explore scoped co-host access, template duplication, filtered guest lists and guest announcements with consent and delivery history. Keep attendee data out of copied events. | K65, K103, K104 |
| Share feedback | Keep private feedback to the host separate from public Guide verdicts. Confirm permission before publishing. | K107, K111 |
| Evaluate demand in another city | Compare invitations and city progress with actual venue readiness. Allow voluntary city selection and avoid copying a fixed signup threshold. | K67, K116, K157 |

### Boundaries to discuss

Avoid turning wealth badges, public attendance histories, personal popularity or forced registration into requirements. Retain guest checkout and separate consent to join My Circle. Vouch.rsvp is a research reference. Similar names do not establish a shared service or an integration.
