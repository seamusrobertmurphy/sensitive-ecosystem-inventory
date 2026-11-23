# Review protocol

Written 2026-09-28, before any query ran, for `sensitive-ecosystem-inventory`. Follows
`library-science/protocols/literature-review.md`. Frozen by the commit that adds it.
Nothing above "Deviations" is edited after that commit.

## Objectives

Approved by Seamus on 2026-09-28.

1. Measure how much of the 2012 sensitive ecosystem area was lost, fragmented or reduced since 2012, by ecosystem type.
2. Compare that loss rate with 1992-2002 (18.2%) and 2002-2012 (14.2%).
3. Split loss into logging/clearing against development, and protected against not.

## Questions

1. How has the loss of mapped natural ecosystems been measured from satellite change maps, and how has the area lost been estimated with its error from a reference sample? Population mapped natural or sensitive ecosystems, concept satellite change detection and sample-based area estimation, context ecosystem loss.
2. What rates of loss of natural or sensitive ecosystems have been reported on Vancouver Island and in the Coastal Douglas-fir zone? Population ecosystems of the Coastal Douglas-fir zone and east Vancouver Island, concept rate of ecosystem loss, context land conversion since the 1990s.
3. How much ecosystem loss has been attributed to forest harvest against development, and has protected status reduced it? Population natural ecosystems on protected and unprotected land, concept cause of loss and protected-area effectiveness, context ecosystem loss.
4. Novelty. Has a Sensitive Ecosystems Inventory already been reassessed a third time, or reassessed with satellite change maps? Population Sensitive Ecosystems Inventories in British Columbia, concept repeated disturbance assessment, context any.

## Adjudication

1. If a study reports that tree-loss maps detect the loss of non-forest ecosystems such as wetland or herbaceous rock outcrop as reliably as forest loss, the design keeps a single change map for every ecosystem type; otherwise non-forest types are assessed by the orthophoto sample alone, and the Methods says so.
2. If a study reports a rate of loss for east Vancouver Island or the Coastal Douglas-fir zone after 2012, the comparison in objective 2 is extended to that rate and the rate is cited beside the two earlier SEI periods.
3. If a study reports that protected status did not reduce ecosystem loss on east Vancouver Island, the expected direction for protected land in the attribute table is stated as contested and both sources are cited.
4. If an SEI has already been reassessed a third time or with satellite change maps, the manuscript is framed as an extension of that study rather than as the first such reassessment.

## Criteria

1. Document types admitted are peer-reviewed articles, reviews, chapters and conference papers, and agency reports or standards where they are the primary source of a method, threshold or data product.
2. Published 1993 to 2026, opening at 1993 because the Sensitive Ecosystems Inventory of East Vancouver Island and Gulf Islands began mapping in 1993.
3. English only.
4. Bears on at least one question, meaning satellite change detection or sample-based area estimation of ecosystem loss, rates of ecosystem loss on Vancouver Island or in the Coastal Douglas-fir zone, the cause of ecosystem loss or the effect of protected status on it, or reassessment of a Sensitive Ecosystems Inventory.

Exclusions use the codes in the protocol.

## Sources

1. `library-science`, searched with the `review-store` chunk.
2. Semantic Scholar bulk search, with the `review-semantic-scholar` chunk.
3. Grey literature sought by hand from the British Columbia Ecological Reports Catalogue (EcoCat), the BC Conservation Data Centre, Environment and Climate Change Canada and the Canadian Forest Service, for Sensitive Ecosystems Inventory reports and the national forest change data products.

Search terms are selected in `04.references/review/search-terms.csv`, from candidates the
`review-terms` chunk drew from the manuscript's title, subtitle and keywords, and committed
with this file. The queries are built from that selection by the `review-queries` chunk in
`01.manuscript/sensitive-ecosystem-inventory.qmd`.

## Deviations

1. On 2026-10-21 the search terms were replaced, as approved by Seamus that day, because the first run on 2026-09-28 returned 29 records and none of them reported a method for question 1 or a loss rate for question 2, since those papers did not use the phrase "ecosystem loss". Question 1 then searched "land change", "forest loss", "forest change" or "habitat loss" with "area estimation" or "accuracy assessment". Question 2 searched "Vancouver Island" or "Coastal Douglas-fir" with "habitat loss", "forest loss", "land cover change", "land conversion" or "ecosystem loss". Question 3 searched "protected areas" with "forest loss" or "habitat loss" and with "British Columbia" or "Canada". Question 4 was unchanged, and "disturbance assessment" and "change detection" were no longer searched. The first run's four output files were moved to `02.inputs/derived/archive/2026-09-28/`.
