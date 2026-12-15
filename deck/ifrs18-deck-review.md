# Deck Review Record – Output 3

Deck: `deck/ifrs18-deck.pptx` (16:9, 17 slides). Brief: `briefs/deck-brief.md` (commit `35784c1`).
Sources: final paper (`ba79733`) and final Manual (`4d51527`).

## 1. Grade history

| Graded area | Round 1 | Round 2 | Final (Round 3) |
|---|---:|---:|---:|
| Accuracy and consistency | 9.5 | 9.6 | **9.6** |
| Fit for the audit committee | 9.4 | 9.5 | **9.5** |
| Citations and source lines | 9.2 | 9.6 | **9.7** |
| Visual design and clarity | 9.2 | 9.5 | **9.5** |
| Completeness and flow | 9.5 | 9.6 | **9.6** |

ChatGPT's independent review scored Draft 2 at 8.7, 9.0, 8.5, 9.2 and 8.5.

## 2. Round 1 (Draft 1)

**How it was built.** A pptxgenjs script with its own theme (teal, amber and slate; Cambria headings, Calibri body), two layouts (light content, dark title), sections and speaker notes on every slide. Every slide was exported through PowerPoint as an image and inspected. The first render showed six layout faults, which were fixed and re-rendered:
- figures split from "Rs" and dates split across lines (non-breaking spaces added);
- a broken table header ("Reconciliatio-ns") on slide 11;
- a note overlapping the table on slide 11;
- the total line touching the cards on slide 6;
- titles centred (now left-aligned);
- a large gap on slide 9.

**Slides.**
1. Title
2. Purpose and asks
3. What IFRS 18 changes
4. When it applies
5. Restated statement of profit or loss (chart)
6. Where each line goes
7. WPPF and WWF
8. Loan covenant
9. Investor measures (MPMs)
10. Cash flows (chart)
11. Quarterly reports
12. New disclosures and controls
13. Implementation timetable
14. Key risks and open items
15. Decisions requested
16. Sources
17. Appendix: C3 reconciliation

### Pass-or-fail checks

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | 12–18 slides | Pass | 17 slides, including one appendix slide |
| 2 | Every figure matches the paper or Manual | Pass | Script extracted all slide, table and notes text: 140 distinct numbers; every one is in the paper or Manual except paragraph numbers (e.g. 122–123) and "slide 15" |
| 3 | Restated numbers reconcile; cash flows net to zero | Pass | 1,845 − 180 = 1,665; 1,665 + 255 = 1,920; 1,920 − 410 = 1,510; 1,510 − 450 = 1,060; +220 + 175 − 395 = 0 |
| 4 | Source line on every factual slide; sources slide | Pass | Slides 2–15 and 17 have source lines; slide 16 lists sources |
| 5 | No invented figures, dates or terms; covenant depends on the loan | Pass | Slide 8: "IFRS 18 does not change the contract by itself"; title says "depending on the loan wording" |
| 6 | Open-items slide | Pass | Slide 14, from paper §13 and Manual §13 |
| 7 | Decisions and next steps slide | Pass | Slide 15, five asks, labelled "Recommendation" |
| 8 | Speaker notes on every slide, about 20 minutes | Pass | Notes on all 17 slides; 2,299 words (within 2,200–2,800) |
| 9 | No overflow; minimum font sizes | Pass | All 17 renders inspected after fixes; smallest text 12 pt (source lines and title-slide footnote); body text 16–18 pt in cards and tables |
| 10 | File name | Pass | `deck/ifrs18-deck.pptx` |

### Evidence for the Round 1 grades

**Accuracy and consistency – 9.5.** Every figure and term matches the paper and Manual; open points (loan wording, Sindh Act applicability, written or oral briefings, tax effect, function splits) stay open.

**Fit for the audit committee – 9.4.** Governance focus, plain headlines that state the point, five clear asks. Some slides (7, 12) still carry more text than a committee slide needs.

**Citations and source lines – 9.2.** Pinpoint sources on every factual slide. The sources slide shortens several URLs to the domain (ifrs.org, icap.org.pk, srb.gos.pk) and omits IAS 8, IAS 28 and IAS 36 from the IFRS Foundation entry.

**Visual design and clarity – 9.2.** Consistent theme, native charts, one message per slide. Slides 7, 9 and 12 leave uneven white space at the bottom; there are no icons; some body text in cards is 16 pt rather than 18 pt.

**Completeness and flow – 9.5.** It follows the approved flow: change, timing, impact, preparation, risks, decisions. The speaker notes carry the talk.

### To fix in Round 2

1. Sources slide: full URLs with access dates, and the complete list of standards cited.
2. Balance white space on slides 7, 9 and 12; trim text on slides 7 and 12.
3. Raise body text in cards to 18 pt where it fits.
4. Consider simple icons in the badges for visual rhythm.

## 3. Round 2 (Draft 2)

### Changes

| Round 1 gap | Change |
|---|---|
| Sources slide shortened URLs | Slide 16 is now a table: source (body, date), the slides that cite it, and the full URL (all accessed 16 December 2026). It lists only sources the deck cites: IFRS 18; IAS 7, 12, 19 and 34; the IASB news release of 10 December 2026; the S.R.O.; ICAP's Reports of the Boards; the two Sindh Acts; the paper and Manual; and the assignment. The IASB 2024 press release was removed because no slide cites it. IAS 8, 28 and 36 are not cited in the deck, so they are not listed; the paper and Manual hold the complete lists. |
| Uneven white space; too much text on slides 7 and 12 | Slides 7 and 12: shorter bullets, smaller cards, and a full-width callout (slide 7: the Head of Tax's next step; slide 12: the data gap in the ledger). Slide 11: a "In practice" callout replaces a floating note. Slide 13: "Throughout" moved into a dark band. Slide 9: recommendation moved to the lower third. |
| Body text at 16 pt | All body text, card text and tables on slides 4, 6, 9, 11, 13 and 14 raised to 18 pt; slide 6 and 13 wording shortened so it fits. A script confirms no non-table text below 18 pt except source lines, slide numbers and the citation tags on slide 3 (12 pt). |
| No icons | Not added. Numbered badges, chevrons and the timeline already give each slide a visual element; icons would add decoration but no information. |

### Checks re-run

All ten pass-or-fail checks pass:
- **Figures.** 97 distinct numbers extracted from slides, tables and notes; every one appears in the paper or Manual.
- **Arithmetic.** Unchanged and reconciling: 1,845 → 1,665 → 1,920 → 1,510 → 1,060; cash flows net 0.
- **Speaker notes.** 2,299 words on all 17 slides.
- **Rendering.** All changed slides re-rendered through PowerPoint and inspected: no overflow, no split figures or dates, no overlaps.

### Evidence for the Round 2 grades

**Accuracy and consistency – 9.6.** Every figure verified by script; open points stay open; covenant tied to the loan wording.

**Fit for the audit committee – 9.5.** Less text per slide, each impact slide now ends with an owner, a next step or a recommendation, and slide 15 states five asks.

**Citations and source lines – 9.6.** Pinpoint source line on every factual slide; the sources slide gives body, date, full URL and access date, and maps each source to the slides that cite it.

**Visual design and clarity – 9.5.** Consistent layouts, 18 pt body text, balanced space, native charts. Slide 6's lower card area and slide 9's middle gap are still slightly open; not worth more text.

**Completeness and flow – 9.6.** Change and timing, impact, preparation, risks and decisions, in that order, with notes that carry a 20-minute talk.

All five areas are at 9.5 or above.

## 4. Round 3: response to the independent ChatGPT review

ChatGPT was given the brief, the paper, the Manual and Draft 2, not Claude's grades. It withdrew its first three findings itself after reading the whole Manual (the WPPF questions on slides 7 and 14 are correctly shown as open: Manual §6.2 and Could Not Verify item 5). Each remaining finding was checked against the paper, the Manual and the assignment.

| # | Finding (severity) | Decision | What was done, or why it was rejected |
|---|---|---|---|
| 1 | Covenant denominator lacks the lease-interest qualification (High) | **Accepted** | Paper §7 says the denominator would be 350 if "finance costs" excluded lease interest (60); Manual §9 step 3 asks the Treasurer to check it. Slide 8 now states that 410 includes lease interest and gives 350 as the alternative; notes and source line updated. No new minimum is calculated, because the paper does not give one |
| 2 | Basis B shown as the IFRS 18.118(b) subtotal without the impairment assumption (Medium) | **Accepted** | Paper §7 marks "no IAS 36 impairment in FY2026" as an assumption. Slide 9 row and notes now carry it |
| 3 | Slide 14 notes: "none of these items changes the figures" too broad (Medium) | **Accepted** | Notes now say the figures are FY2026 illustrations and some items could change amounts or ratios (for example the finance-cost definition) |
| 4 | Open items omit the tax effects of EBITDA reconciling items and the WPPF/WWF split (Medium) | **Accepted** | Both are in Manual §13 (items 5 and 9). Added to the slide 14 rows and notes |
| 5 | Timetable omits the Companies Act 2017 legal advice (Medium) | **Accepted** | Manual §3 Phase 1. Added to slide 13 |
| 6 | Sources slide abbreviates URLs (Low/Medium) | **Accepted** | Every source now has its own row and full URL. The table no longer fits one slide at 12 pt, so it runs over slides 16 and 17; the deck is now 18 slides, the brief's maximum |
| 7 | MPM wording: "written public communications" not used consistently; other criteria (Medium, first table) | **Accepted** | Slide 9 uses the full phrase in both rows; notes add that the other IFRS 18.117 conditions must also be met |
| 8 | WPPF statutory citation incomplete (Low, first table) | **Accepted** | Slide 7 source line now cites ss. 2(b), 2(d), 2(h) and 3(1)(b), as in the paper |
| 9 | Assignment page range differs between paper (pp. 5–7) and Manual (pp. 5–8) (Low, first table) | **Accepted in part** | Both ranges are right for their own documents (the paper also uses the assignment's KPMG summary; the Manual its required contents). The deck uses the assignment only for Saher's figures, which both documents place at pp. 6–7, so the sources slide now cites pp. 6–7 |
| 10 | Notes say the finance team "has adopted" the mapping (Low, first table) | **Accepted** | Manual §3 schedules formal approval for Jan–Mar 2027. Slide 6 notes now say the Financial Controller takes the mapping for approval then |
| — | Check 10 "Partial": repository location not established | **Rejected** | The file is committed at `deck/ifrs18-deck.pptx` (commits `76c2acc`, `1e25e92`). ChatGPT only had the attachment |
| — | SECP and Sindh Revenue Board PDFs could not be opened independently | **No change** | Not a defect in the deck. Both were downloaded and read for the paper (paper §12); ChatGPT records them as unverified, not disproved |

## 5. Final checks (Draft 3)

All ten pass-or-fail checks pass:
- **Slides.** 18 (16 main, a two-part sources list, one appendix).
- **Figures.** 98 distinct numbers in slides, tables and notes; every one appears in the paper or Manual.
- **Arithmetic.** 1,845 − 180 = 1,665; + 255 = 1,920; − 410 = 1,510; − 450 = 1,060; cash flows net 0.
- **Notes.** All 18 slides; 2,443 words (within 2,200–2,800).
- **Rendering.** Every changed slide re-rendered through PowerPoint and inspected; all tables end above the source line (lowest at 5.83 in on a 7.5 in slide); body text 18 pt, tables 16–18 pt, sources tables and source lines 12 pt.

## 6. Evidence for the final grades

**Accuracy and consistency – 9.6.** Every figure verified by script. The covenant now carries both contractual uncertainties (basis and finance-cost definition), and the 1,965 subtotal carries its impairment assumption, as in the paper.

**Fit for the audit committee – 9.5.** The covenant slide now shows the committee the full contractual risk; each impact slide ends with an owner, next step or recommendation.

**Citations and source lines – 9.7.** Pinpoint sources on every factual slide; complete individual URLs with access date; statutory sections match the paper; the assignment page range matches the figures it supports.

**Visual design and clarity – 9.5.** Consistent design and legible text. The sources list now takes two slides, and slides 9, 16 and 17 have some open space below their tables.

**Completeness and flow – 9.6.** The open-items slide now matches the Manual's Could Not Verify list for every Saher-specific item, and the timetable matches Manual §3.

All five areas are at 9.5 or above.