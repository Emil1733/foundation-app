# Commercial SEO Experiment - September 2026

## 2026-10-20 selective follow-up

See `docs/VISIBILITY-FOLLOWUP-2026-10-20.md` for matched-query evidence, live Schertz discovery checks, the scoped Allen legacy redirect repair, and the commercial-intent comparison. Treatment membership and public copy are unchanged. The next content intervention requires actual provider/evaluation/case evidence rather than additional generic prose. The redirect remains local until deployment is explicitly verified.

## 2026-10-15 shared form clarification

### Recrawl baseline and follow-up

The sitemap index was resubmitted October 15 at 04:07 UTC; the immediate response was pending with zero errors and warnings. Its index-level indexed count is not a reliable count of indexed child URLs. Inspection API checks found all seven priority URLs already indexed, with self-selected Google canonicals. Their last-crawl timestamps before the requests were:

| City | Last crawl (UTC) |
| --- | --- |
| Allen | September 7, 20:49:28 |
| Cedar Park | October 5, 07:23:10 |
| Lewisville | September 17, 14:37:19 |
| Katy | October 10, 11:53:36 |
| Cypress | October 10, 12:44:51 |
| Carrollton | August 21, 11:57:45 |
| Denton | July 27, 02:39:40 |

All dates above are 2026. Google accepted manual indexing requests for all seven cities on October 15. Cypress inspection initially returned a temporary Google error; a later inspection and request succeeded. Acceptance means queued, not recrawled or guaranteed inclusion/ranking. The control cities are included to refresh discovery of shared template changes, not to add them to the treatment registry.

Deployment: the shared form clarification shipped as `e0cbe9c`, and optional first-landing attribution shipped as `75aff9a`; both production deployments are verified. Service sitemap release dates now reflect October 15; soil-report dates remain October 2. Attribution on future submissions has cohort derived from the landing path on the server. Existing leads cannot be retroactively attributed with this system. All future analysis must distinguish referral category from verified organic attribution and consider the common city-form copy change. A real production submission with attribution has not yet been verified; mocked submission tests passed.

A short request-expectations section was added beside the city hero form across all commercial city pages, including treatments and controls. It explains possible professional follow-up and questions to ask before scheduling, without promising response times, a free evaluation, or an appointment. Titles, H1s, meta descriptions, treatment membership, and consent text remain unchanged. Treat this as a shared conversion intervention when comparing future lead outcomes. Production copy verified October 15.

Status: active implementation
Start date: 2026-09-17
Branch: `seo-foundation-implementation`
Primary template: `app/services/foundation-repair/[city]/page.tsx`
Treatment registry: `lib/commercialSeoTreatments.ts`

## Objective

Test whether making already-visible city pages more directly aligned with commercial `foundation repair [city]` intent improves organic CTR and ranking distribution without mass-rewriting the entire programmatic site.

This is deliberately a small cohort experiment. Do not add every city to the treatment registry until post-change GSC data is reviewed.

## Baseline

GSC export reviewed through 2026-09-15 showed:
- 145 total clicks
- 20,625 total impressions
- approximately 0.70% overall CTR
- impression-weighted average position approximately 13.19
- September 1-15 average daily position approximately 10.79

Several commercial pages had substantial impressions around positions 8-15 but little or no click-through.

## Treatment cohort

| City | Baseline impressions | Baseline position | Reason |
| --- | ---: | ---: | --- |
| Cedar Park, TX | 758 | 10.61 | Highest near-page-one opportunity and clean query match |
| Allen, TX 75002 | 543 | 10.38 | Strong impressions and near-page-one position |
| Schertz, TX | 688 | 12.00 | High impressions, within striking distance |
| Boerne, TX | 295 | 10.54 | Near-page-one test candidate |
| Lewisville, TX | 498 | 13.08 | Commercial visibility plus evaluation/distress query evidence |

Cedar Park is the primary readout URL.

Cedar Park query baselines:
- `cedar park foundation repair`: 436 impressions, position 10.68, 0 clicks
- `foundation repair cedar park tx`: 98 impressions, position 11.28, 0 clicks
- `foundation repair cedar park`: 73 impressions, position 11.01, 0 clicks

### Allen route correction

The GSC baseline URL was reported as `/services/foundation-repair/allen-tx-75002`, but the live `target_locations` record is keyed by slug `allen-tx`. The original treatment registry used `allen-tx-75002`, so the live database-backed Allen page did not receive the experiment variant.

On 2026-09-17 the treatment key was corrected to `allen-tx`. Keep the original GSC baseline numbers above for historical measurement context, but treat `/services/foundation-repair/allen-tx` as the active treatment route going forward. Do not interpret Allen's post-change window as starting before this correction.

## Control cohort

Do not add these pages to `COMMERCIAL_SEO_TREATMENTS` during the initial measurement window:
- Frisco, TX
- Richardson, TX
- Pflugerville, TX
- Carrollton, TX
- Denton, TX

These are directional controls, not a statistically randomized experiment.

## Treatment

Only treatment URLs receive the commercial-intent hero/metadata variant.

Changes include:
1. Title uses `Foundation Repair in [City], [State] | Evaluation & Options`.
2. H1 leads with `Foundation Repair in [City], [State]`.
3. Eyebrow frames the page as foundation repair guidance rather than making soil context the primary product.
4. Hero copy begins with homeowner symptoms such as cracks, sticking doors, and uneven floors.
5. Soil/geology remains an evidence layer below the commercial problem statement.
6. CTA remains a foundation evaluation request, avoiding unsupported promises such as `free`, `licensed engineer`, or guaranteed repair outcomes.
7. Structured data describes the URL as a WebPage about foundation repair. Foundation Risk Registry is no longer declared as the direct provider of foundation repair service unless that operating relationship is separately verified.
8. Invalid placeholder ZIP values such as `00000` are suppressed from visible copy.
9. Soil screening labels use the centralized classifier in `lib/soilRisk.ts`.
10. Soil-report pages contain a prominent contextual link to the matching commercial foundation-repair guide, in addition to breadcrumb navigation.
11. Treatment pages add a city-specific commercial decision section near the top of the body, while keeping all claims tied to observable symptoms, measurements, drainage, and mapped context.
12. Treatment pages add a dedicated `Foundation Repair Options in [City]` section and direct internal jump links to repair options and cost factors.

## Soil report role in the funnel

Soil reports rank for informational and long-tail queries and should support, not compete with, the commercial city page.

Intended relationship:

`soil / geology query -> city soil report -> foundation repair city guide -> property evaluation lead`

Implementation rules:
- the soil report explains mapped data and its limitations
- it does not claim mapped data diagnoses the property
- it links prominently to the matching foundation repair guide when the user is evaluating repair intent
- commercial city pages can link back to the soil report as supporting evidence
- a soil report without a usable soil record is not promoted in the sitemap

## Why the schema changed

The previous commercial template emitted `Service` structured data with Foundation Risk Registry as the `provider` of `Foundation Repair`. The verified product behavior is an information/evaluation/lead flow, not enough evidence to assert that the Registry itself performs repair work.

The implementation therefore uses `WebPage`, `Organization`, `FAQPage`, and `BreadcrumbList` entities. Do not restore provider/service assertions without documenting the real-world service relationship.

## Measurement

Primary measurement window: 4-8 weeks after deployment/index recrawl.

Compare treatment and control pages on:
- impressions
- average position
- CTR
- clicks
- top query mix
- leads submitted
- qualified leads
- revenue, when attribution is available

For Cedar Park specifically, monitor the three exact commercial query variants listed in the baseline section.

## Decision rules

Do not call the experiment successful from a few days of movement.

A useful positive signal is a sustained improvement in commercial-query position and/or CTR across multiple treatment URLs, with Cedar Park as the clearest case. If treatment pages improve while controls remain broadly stable, expand cautiously to the second wave. If rankings fall materially, inspect intent match, content loss, crawl/indexing, and SERP changes before rolling the treatment out further.

## Second wave candidates

If the first cohort produces a positive signal, review these next:
- Galveston
- Richardson
- San Marcos
- Frisco
- Buda

Do not automatically promote them. Use fresh GSC data at the time of the decision.

## Implementation notes

The treatment registry is intentionally separate from the page template. This prevents city-specific SEO decisions from becoming scattered conditional statements throughout JSX and gives future maintainers one auditable place to see which URLs are in the experiment.

Any change to treatment membership, title/H1 wording, CTA, internal funnel links, or measurement window should be documented here in the same commit or PR.

### 2026-09-18 treatment refinement

After the soil-data migration and null-rendering audit were completed, the five treatment pages were strengthened without changing the control cohort. The treatment title now uses the tighter `Foundation Repair [City], [State] | Evaluation & Options` pattern, the hero explicitly includes comparing repair options and contractors, each treatment city receives a short city-specific decision paragraph, and the shared city template exposes dedicated repair-options and cost-factor sections. No new treatment cities were added.

### 2026-09-18 internal-link treatment

The homepage featured-city block was aligned with the five treatment URLs. Cedar Park, Allen, Schertz, Boerne, and Lewisville now receive direct homepage links with the neutral anchor label `Foundation Repair Guide`. Frisco and Richardson were removed from that featured block because they are controls in this experiment. They remain discoverable through the normal site architecture; this change avoids giving control URLs the same deliberate homepage authority boost as the treatment cohort.

The ordinary dynamic service-area grid was not reordered or filtered. This keeps the intervention narrow and auditable rather than changing the broader sitewide link graph.

### 2026-09-18 soil-report and nearby-link audit

The soil-report to commercial-page funnel was audited after the treatment homepage-link change. Soil reports already contained two contextual links to their matching commercial city page, so no extra sitewide links were added. Treatment reports now receive a visually distinct blue commercial-guide callout while controls keep the standard callout, preserving treatment membership without changing destination architecture.

Soil-report rendering now reuses `hasUsableSoilRecord`, so blank or `unknown` map-unit records cannot render an indexable-looking soil article. The commercial city template now uses the same helper for soil-report availability and hero fallback text, preventing `unknown` from appearing as a meaningful soil name.

Nearby-city links remain based on the precomputed geographic relationship table rather than treatment membership. This avoids artificially routing every nearby page toward treatment URLs and contaminating the experiment. Invalid, negative, or non-numeric stored distances are now rejected before rendering.

### 2026-09-18 conversion and trust cleanup

The shared crack/symptom interaction was renamed from `Geological Risk Simulator` to `Foundation Symptom Guide`. Diagnostic language, the simulated soil-analysis spinner, and the artificial 1.5-second calculation delay were removed. Selecting a symptom now shows the existing cautious interpretation immediately.

The mapped-soil block is labeled `Mapped Soil Context`, and the lead action now says `Continue to Evaluation` rather than `Get Report`. This keeps the interaction useful for conversion while making clear that the component organizes observable symptoms and mapped context rather than performing a property diagnosis.

### 2026-09-18 experiment contamination audit

A template-level audit found one treatment feature that had escaped the treatment guard: the dedicated `Foundation Repair Options in [City]` section was rendering on every city page even though the experiment specification describes it as treatment-only. The section is now gated by `getCommercialSeoTreatment(slug)`, while the shared cost planner remains available to all city pages.

The treatment registry still contains exactly Cedar Park, Allen, Schertz, Boerne, and Lewisville. Frisco, Richardson, Pflugerville, Carrollton, and Denton remain outside the registry. Homepage featured links remain limited to the five treatment cities; the ordinary service-area grid and geographically precomputed nearby-city links remain neutral.

### 2026-09-18 sitewide trust and claims audit

The homepage and locations directory were reviewed for language that could imply authority, diagnosis, engineering work, or direct structural repair beyond the verified product behavior. The locations page no longer calls the Registry a `National Geological Authority` or claims that it provides `forensic evaluation and permanent structural stabilization`. Its metadata and hero now describe local soil/foundation guides, mapped context, evaluation guidance, and repair options.

Homepage labels were also tightened. `Geological Risk`, `How We Audit Your Risk`, `The Forensic Difference`, `Geological Report`, and `forensic soil analysis` style language were replaced with plain mapped-soil and soil-report wording. Dynamic report cards no longer state `Why Foundations Fail` or promise an engineering breakdown. The remaining em dash in the Registry research-guidance citation was removed.

These are sitewide trust clarifications rather than additions to the commercial treatment. Treatment and control membership are unchanged.

### 2026-09-18 lead-generation positioning calibration

After the trust-claims audit, the homepage and locations directory were recalibrated so Foundation Risk Registry still presents as a foundation-repair-focused service rather than an informational soil-data publication. Unsupported authority, engineering, diagnosis, and direct structural-stabilization claims remain removed.

The homepage now leads with foundation problems, warning signs, repair options, and a property-specific evaluation. Soil data remains the evidence and differentiation layer. The locations directory now uses `Foundation Repair Service Areas` and `Foundation Repair Help Near You`, with symptom-led copy that directs homeowners toward getting help. This preserves commercial lead intent without claiming that the Registry itself is an engineering firm or the contractor performing structural repairs.

### 2026-09-18 technical SEO and lead-funnel audit

A follow-up architecture audit found that state directory pages were linked from the locations hub but were absent from the XML sitemap. The 16 supported state hubs are now explicitly included with weekly change frequency while existing city-service and usable-soil-report filtering remains unchanged.

State hubs were also aligned with the foundation-repair lead positioning. Unsupported `Geological Authority` and `forensic evaluation` wording was removed, while foundation repair, warning signs, evaluation steps, and repair options remain prominent. Remaining em dashes in state pagination labels were replaced with hyphens.

The evaluation intake was reviewed for promise-to-action consistency. The step-two button no longer says `Verify Soil Data` because advancing the form does not itself perform a soil verification. It now says `Continue to Contact`. Contact-step copy now explains that a foundation professional can follow up about property concerns and evaluation options, and the loading state uses plain `Loading Evaluation Form...` wording instead of the more technical `Initializing Intake Protocol...`.

### 2026-09-19 lead funnel and policy consistency audit

The evaluation funnel was reviewed against the actual server-side submission behavior and lead fields. The homeowner-facing intake now emphasizes a foundation evaluation or repair next step rather than presenting the form as a technical soil-analysis workflow. The property-location explanation no longer promises a parcel-specific USDA lookup, and the intake label is now `Foundation Evaluation Request`.

The privacy policy was reconciled with the current lead workflow. Outdated claims about generated PDF forensic reports, geological-shift updates, proprietary forensic models, guaranteed AES-256 storage language, a fixed 30-day anonymous address cache, and a dedicated Data Protection Officer were removed. The policy now describes the information the form actually collects: property details, contact details, symptoms/notes, and limited request metadata. Provider sharing remains disclosed.

The Terms intellectual-property section was also corrected so it no longer claims ownership of unspecified `forensic analysis algorithms` or PDF report layouts. These changes improve trust and disclosure consistency without weakening the foundation-repair lead-generation path.

### 2026-09-19 final branch audit cleanup

The full implementation branch was compared against `master` and the highest-risk runtime areas were re-reviewed: city rendering, soil reports, sitemap/indexability, USDA/API handling, treatment isolation, nearby links, and the evaluation funnel. A source-level escaped newline was found immediately before the shared cost planner in the city template and was replaced with a real newline. This had not prevented the previous validated build but was cleaned up to keep the source unambiguous.

The dynamic city intro fallback was also corrected so missing PI data no longer has any path to the phrase `A unclassified map classification`. Missing classification now receives explicit no-PI wording. Repository searches found no remaining occurrences of the previously removed `forensic`, `Geological Authority`, `permanent structural stabilization`, `100% accuracy`, `AES-256`, `Data Protection Officer`, simulated diagnostic, or `Get Report` language.

PR #1 was updated to reflect the implementation that is actually present rather than the obsolete initial checklist. The PR remains draft and no merge to `master` was performed.

### 2026-09-19 sitewide service-page conversion pass

A sitewide conversion-copy pass was applied through the shared service-page template and shared components rather than editing city pages individually. The goal is to preserve the scalable programmatic architecture while making the homeowner path clearer: identify a foundation concern, understand what it may mean, and request an evaluation.

The shared trust strip now emphasizes property-specific help, foundation repair guidance, clear next steps, and local USDA soil context. The symptom tool now uses homeowner-oriented language such as `What This May Mean` and a consistent `Request a Foundation Evaluation` CTA. The former `Foundation Repair Scope Planner` is presented as `What Should You Do Next?`, while its cautious decision logic remains unchanged.

The global service-page hero and final CTA copy were strengthened to connect common symptoms directly to an evaluation request without claiming an online diagnosis or guaranteed repair need. Treatment-city hero copy was updated through the existing treatment registry, with treatment membership and the control cohort unchanged. No new cities were added to the commercial SEO treatment.

### 2026-09-19 global brand/header redesign

The global navigation was redesigned around a custom inline SVG FoundationRisk structural monogram and a restrained engineering/home-services visual system. The prior generic shield icon, pulsing status dot, `Registry 2026`, and `Live Data` treatments were removed because they made the brand read more like a software dashboard than a premium foundation service.

The new brand system uses a dark architectural header, a white/blue FOUNDATIONRISK wordmark, the descriptor `Foundation Evaluation & Repair`, simpler navigation typography, and a single high-contrast evaluation CTA. The logo is implemented as vector markup in `components/BrandLogo.tsx`, so it stays sharp at desktop and mobile sizes without a raster asset dependency. The top utility bar and global content offset were adjusted to match the new 76px navigation height.

This is a global presentation change only. It does not alter city treatment/control membership, service-page SEO copy, lead validation, soil data, or production database state.


### 2026-09-19 cinematic service hero background

The shared foundation-repair city template now supports a generated cinematic house-at-dusk hero asset at `/foundation-hero-generated.webp`. The image is treated strictly as a decorative background. All headings, location copy, CTA text, links, and the live soil widget remain real HTML/UI above the image.

Layered navy overlays protect contrast across desktop and mobile, including a stronger left-side gradient behind the primary copy and a bottom fade into the page. The live soil widget receives a restrained translucent frame so it remains visually separated from the photograph without being replaced by image content.

The image is intentionally referenced as a local first-party asset rather than a third-party stock-image URL. Until that binary asset is present in `public/foundation-hero-generated.webp`, the existing slate background remains the visual fallback.

### 2026-10-02 selective city differentiation

The five existing treatment pages now include an individually written property-context section based on each page's stored USDA/NRCS map unit. Cedar Park, Allen, Schertz, Boerne, and Lewisville receive distinct explanations and evaluation priorities tied to their recorded soil name, slope range, drainage context, and Plasticity Index. The section renders only when the current map-unit symbol still matches the reviewed record, preventing stale editorial copy from appearing after a data change.

Treatment metadata descriptions were also differentiated to reflect the same city-level evidence. Titles, H1s, CTAs, treatment membership, homepage links, and the control cohort remain unchanged. No content was generated for the remaining city inventory, and Frisco, Richardson, Pflugerville, Carrollton, and Denton remain untouched controls.

### 2026-10-02 cross-state title disambiguation

A full inventory check found 365 city names shared by more than one state, covering 823 location records. Standard service-page titles now use `[City], [State] Foundation Repair | Evaluation`, and soil-report titles use `[City], [State] Foundation Soil Risk Guide`. This removes same-city title collisions while keeping the location and primary search intent near the beginning of each title.

The five commercial treatment titles already contained city and state, so their title pattern remains unchanged. Canonicals, URLs, H1s, descriptions, treatment membership, and page content are unaffected by this title-only correction.

### 2026-10-02 GSC-selected second wave

A separate seven-city cohort was selected from finalized September 1-30 GSC data after a query-level review. The original five treatments and all five directional controls remain unchanged. The second wave is labeled explicitly in `lib/commercialSeoTreatments.ts` so later analysis can separate it from the September 17 cohort.

| City | September impressions | Average position | Query evidence |
| --- | ---: | ---: | --- |
| Katy, TX | 323 | 17.23 | Multiple direct `foundation repair katy` variants and cracked-foundation intent |
| Cypress, TX | 231 | 12.82 | Multiple direct `foundation repair cypress` variants |
| Cleburne, TX | 177 | 11.15 | Concentrated `foundation inspection cleburne` demand |
| Sugar Land, TX | 153 | 17.27 | Multiple direct `foundation repair sugar land` variants |
| Mesquite, TX | 27 query-visible impressions | 10.59 | Concentrated `mesquite foundation inspection` demand |
| Fort Gaines, GA | 42 page impressions | 5.05 | Direct `foundation repair in fort gaines, ga` demand |
| Ellaville, GA | 41 | 5.05 | Direct `foundation repair in ellaville, ga` demand |

Each page has a usable stored soil record. Its description and property-context section were written individually from the recorded map-unit name, slope range, drainage class, and Plasticity Index. Map-unit-symbol guards prevent that editorial copy from rendering if the underlying record changes.

### 2026-11-11 initial-cohort title CTR test

Fresh finalized GSC data through November 9 was compared in matched 20-day windows (October 21-November 9 versus October 1-20). Sitewide clicks increased from 94 to 122 (+29.8%) and impressions from 9,970 to 14,900 (+49.4%), while CTR moved slightly lower (0.9% to 0.8%) and average position improved slightly (10.2 to 10.0).

The original five treatment pages gained visibility and improved weighted average position, but still recorded no clicks in the page-filtered comparison. Their combined impressions increased from 798 to 1,317 (+65.0%) and weighted average position improved from about 12.6 to 10.0. Allen and Lewisville showed the clearest visibility gains; Cedar Park also grew but remained around page two. The untouched controls improved by a similar amount, so the data does not prove that the earlier copy changes caused the lift.

The next intervention is intentionally limited to the five existing initial treatments: Cedar Park, Allen, Schertz, Boerne, and Lewisville. Their title order changes from `Foundation Repair [City], [State] | Evaluation & Options` to `[City], [State] Foundation Repair | Evaluation & Options`, matching the city-first pattern already used by the untouched control titles and the dominant local query wording. Descriptions, H1s, body copy, controls, second-wave pages, canonicals, and URLs remain unchanged so any CTR movement can be attributed more cleanly to title presentation.

This is a measurement test, not a conclusion. No further copy expansion is planned until at least two to four weeks of post-deployment GSC data are available and the pages have enough impressions to compare CTR fairly. Sugar Land, Katy, and Cypress remain separate second-wave observations; their weaker or declining positions do not justify changing the initial cohort in this test. The discovered-but-not-indexed backlog (2,144 URLs) is also a separate crawl/indexing workstream and is not being altered by this title test.

### 2026-12-15 snippet conversion follow-up

The November 12-December 8 GSC comparison showed that the city-first title test increased visibility for some treatment pages but did not generate clicks: Cedar Park reached 724 query-filtered impressions at average position 9.0 with 0 clicks; Allen fell to 59 impressions at position 20.8 with 0 clicks; Lewisville held 615 impressions at position 10.2 with 0 clicks. A live Cedar Park SERP review also showed competing service results leading with concrete action signals such as a phone number, review evidence, or an inspection/estimate offer. FoundationRisk cannot claim those benefits without a verified provider, so the next test uses truthful action-oriented descriptions instead.

Only the five initial treatment descriptions change. They now retain the local soil evidence while ending with a clear request to `request a property evaluation before choosing a scope`. Titles, H1s, body copy, controls, second-wave pages, URLs, canonicals, and provider claims remain unchanged. This isolates the description/CTA effect from the prior title-order test. No `free inspection`, warranty, rating, phone number, or contractor identity is being invented.

The following high-impression pages were deliberately excluded:

- Fort Worth has no usable soil record and remains indexable only through its documented GSC exception.
- Greeley impressions were dominated by engineered-plan intent that the site does not provide.
- Austin and other lower-position pages were not added merely because they had impressions; the first second-wave batch stays small enough to review manually.
- Frisco, Richardson, Pflugerville, Carrollton, and Denton remain untouched controls.

The second wave receives the same truthful commercial treatment structure as the initial cohort: a natural `Foundation Repair in [City], [State]` H1, concise commercial title, page-specific meta description, symptom-led hero, evaluation CTA, repair-options section, and a manually reviewed local evidence section. It does not add contractor, engineering, free-inspection, diagnosis, or guaranteed-outcome claims.
