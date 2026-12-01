# Changelog: prompts and codebook

Dates are when the change was made (Nov 2026). "Provenance" says whether the stage's template is the owner's own request (cleaned up) or a reconstruction.

| Date | Stage | Version | Change | Reason | Provenance |
|---|---|---|---|---|---|
| 2026-11-16 | 01 Extraction (Kipsu) | v1 | Export guest-messaging notification emails to a Drive document | Start of pipeline | Verbatim request |
| 2026-11-17 | 01 Extraction (Kipsu) | v2 | Six-step brief: mailbox check, full pagination, field list, stated vs computed response time, no sharing | Connector had to be reconnected; make the output checkable | Derived from verbatim request |
| 2026-11-17 | 01 Extraction (Tripadvisor) | v1 → v2 | Scraping request replaced by manual copy-paste of review pages | Site terms forbid scraping | Verbatim request |
| 2026-11-17 | 01 Extraction (Tripadvisor) | v3 | More pages pasted, back to 2021 (60 reviews) | Wider coverage | Verbatim request |
| 2026-11-17 | 02 Cleaning (reviews) | v1–v3 | Parse; Mon'YY text plus sortable date key; "Not stated" for blanks; text_for_sentiment rules | Requested formats; sortable dates; explicit categories | Reconstructed from session; not run verbatim |
| 2026-11-17 | 02 Cleaning (chats) | v1 → v2 | Request reused review wording; built by-month summary and conversation/message tabs instead | Under three months of chats | Reconstructed from session; not run verbatim |
| not recorded | 02 Cleaning (chats) | v3 | include_in_sentiment, text_for_sentiment, sentiment_eligible | Keep only the guest's voice | Reconstructed (rules as logged) |
| 2026-11-18 | 03 Tagging | v1 | Tripadvisor: 4 labels, 11 owner categories, no double-counting, no star-rating shortcut | Owner's brief | Task verbatim; JSON template reconstructed |
| 2026-11-18 | Codebook | CB v1 | +4 emergent categories per dataset (15 each) | Recurring themes | Recorded in methodology |
| 2026-11-18 | 03 Tagging | v2 / v2.1 | Kipsu: chat-specific label rules; read the full guest side, not the filtered field | Chats are requests; filtered field dropped "Thank you" and "Hello?" | Derived (rules as recorded) |
| 2026-11-18 | 05 Aggregation | v1 | Distributions, aspect summary, charts | Owner's brief | Derived from verbatim request |
| 2026-11-19 | 05 Aggregation | v1.1 / v1.2 | Percent labels on charts; method-comparison workbook | Readability; compare sources | Verbatim request (comparison template reconstructed) |
| 2026-11-19 | 06 Validation | v1 | Validation strategy; blind-rater and scoring workbooks | Independent check | Reconstructed from session; not run verbatim |
| 2026-11-23 | Codebook | CB v2 | Tripadvisor merges: Wi-Fi & Tech → Facilities; Bathroom & Shower → Room Condition; Staff Friendliness → Customer Service; two renames | Fewer, operational categories | Verbatim request |
| 2026-11-23 | Codebook | CB v2.1 | Kept "Customer Service & Complaint Resolution" name | Owner's decision | Verbatim request |
| 2026-11-23 | 04 / 05 | fix | Summary rebuilt as formulas; LET/SUM → SUMPRODUCT bug fixed | Typed values had drifted; mixed labels were wrong | Recorded fix |
| 2026-11-24 | Codebook | CB v3 | Pest Infestation → Room Condition & Maintenance (both datasets) | Owner's request; trade-off documented | Verbatim request |
| 2026-11-24 | Codebook | CB v3.1 | Kipsu renames; Wi-Fi & Tech + Accessibility → Facilities | Align taxonomies | Verbatim request |
| 2026-11-24 | 05 Aggregation | v3 / v4 | Net sentiment by area → repeated negative themes and problem-areas chart | Net sentiment misleads on tiny counts (owner's catch) | Derived from verbatim request |
| 2026-11-24 | 06 Validation | v2 / v2.1 | In-sheet validation tabs with precision, recall, kappa; plain-language rating guide | Keep checks next to labels; usable by non-specialists | Reconstructed from session; not run verbatim |
| 2026-11-25 | 06 Validation | v3 | 3×3 confusion matrices | Show where disagreements are | Verbatim request |
| 2026-11-27 | 07 Anonymization | v1–v1.2 | Public copies, notes tabs, rounded shares, formula-based text field | Public release | Derived from verbatim request |
| 2026-11-29 | 08 Drill-down | v1 / v1.1 | 22-sub-topic codebook, coded rows, formula summary, charts | Root causes inside the two broadest categories | Derived from verbatim request |
| 2026-11-29 | Prompt library | v1 | This folder | Reproducibility for the GitHub repo | n/a |
| 2026-12-01 | 03a Sentence segmentation | v1–v1.2 | Split reviews and guest chat messages into sentences with stable IDs; guest-only Kipsu file; one name-like phrase masked | Input for LX emotion scoring | Rule-based script; see `03a_sentence_segmentation.md` |
| 2026-12-01 | 03b Sentence aspect tagging | v1 | Sentence-level aspects, sub-topics, courtesy flag and Building / Process grouping | LX scores sentences, not whole reviews | Model-coded; see `03b_sentence_aspect_tagging.md` |
| 2026-12-01 | 09 Emotion scoring | v1 | LX run on 454 review sentences and 167 guest chat sentences | Add emotional intensity to the aspect findings | Run by the owner in LX |
| 2026-12-01 | 10 Aspect × emotion matrix | v1 / v1.1 | Matrices and heatmaps; courtesy excluded; published rows limited to n ≥ 7 | Remove politeness bias and tiny-sample cells | Derived from verbatim request |
