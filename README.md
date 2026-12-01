# AI-Assisted Voice-of-Customer Analytics: Hotel Reviews and Guest Chats with Human-in-the-Loop Validation

Turning two messy guest-feedback sources (public reviews and private guest-messaging chats) into an analytics-ready, human-validated dataset that tells a hotel what to fix first, and how strongly guests feel about it.

**Stack:** Claude (LLM as annotator) · Linguistic eXtractor (LX; Ludwig et al., 2026) for sentence-level emotion · Excel (live formulas, charts) · Gmail / Google Drive connectors · human blind validation · confusion matrix for result evaluation

## Contents

1. [Business situation](#1-business-situation)
2. [Data sources & Privacy](#2-data-sources--privacy)
3. [Findings: Overall Sentiment × Aspect × Emotion (LX)](#3-findings)
4. [Model Evaluation](#4-model-evaluation)
5. [Reproducibility](#5-reproducibility)
6. [How I worked with AI](#6-how-i-worked-with-ai)
7. [Limitations](#7-limitations)
8. [Repository structure](#8-repository-structure)
9. [References](#9-references)

---

## 1. Business situation

`[HOTEL]` is a 3-star, mid-range, limited-service hotel (100–150 rooms) belonging to a national brand. It sits in a suburb of a major US city, next to a large regional shopping mall and major highways, and serves business travellers, families and event visitors.

**The problem.** Its public rating is 3.3 out of 5, below what guests expect from the brand. The reviews are split: about half rate it 4–5 and about a third rate it 1–2. Management sees complaints only one at a time, scattered across a review site and a guest-messaging inbox, with no consistent way to answer:

- What exactly do guests complain about, and how often?
- Is it getting better or worse?
- Which problems should operations fix first?
- Do guests raise different issues during the stay (chat) than after it (public review)?

### Business questions

1. How satisfied are guests overall, and how has that changed over time?
2. Which services or touchpoints cause the most dissatisfaction?
3. What are the root causes behind the main complaint areas?
4. Which recurring complaints deserve the highest operational priority?
5. What separates positive from negative experiences?
6. How intensely do guests feel about each problem, and does that differ between private chat and public reviews?

---

## 2. Data sources & Privacy

| | Tripadvisor reviews (public) | Kipsu guest chats (private) |
|---|---|---|
| What it is | Reviews guests post after their stay | Text messages guests send the front desk before or during their stay, through the brand app and web chat |
| How collected | Review pages copied by hand into a document (the site's terms forbid scraping) | Chat notification emails read through a mail connector |
| Volume | 60 reviews (of about 230 on the listing) | 52 conversations · 140 emails · 167 messages |
| Sentence level (for LX) | 454 sentences (421 after removing courtesy sentences) | 167 guest sentences (95 after removing courtesy sentences); staff replies excluded |
| Period | Aug 2021 – Sep 2026 | Late March – early May 2026 (7 weeks) |
| Fields | Title, text, review and stay month, trip type, management response, solicited-review flag | Guest and staff messages, timestamps, response time, follow-up nudges |
| Data type (original source) | Unstructured text | Unstructured conversational text |
| Data privacy | Hotel name, brand, location, landmarks, guest and staff names and room numbers redacted; review IDs → `TA-001`; listing totals withheld | Hotel name, brand, location, guest and staff names and room numbers redacted; conversation IDs → `KP-001` |

> **Remark:** Context data: datasets in [`1_dataset/`](1_dataset/), [`2_sentiment_and_aspect_analysis/`](2_sentiment_and_aspect_analysis/), [`3_validation/`](3_validation/) and [`4_emotion_analysis_lx/`](4_emotion_analysis_lx/), with the codebook at [`1_dataset/codebook.md`](1_dataset/codebook.md). Sentence-level LX outputs (one row per sentence with emotion scores) are the two `Emotional Matrix_Linguistic Extractor_*.csv` files in `1_dataset/`.

### Privacy

This is real hotel data. Before anything was shared:
- the hotel, brand, location, guests, staff, room numbers and original IDs were replaced with placeholders (`[HOTEL]`, `Guest-01`, `TA-001`, `KP-001`…);
- exact dates were reduced to month;
- a regex scan confirmed that no identifiers were left.

The published datasets contain anonymized review and chat text. Review wording is otherwise verbatim, so a sentence searched on the review site may still lead back to the original review. The sentence-level LX outputs in `1_dataset/` repeat the same anonymized text split into sentences, so the same caveat applies.

---

## 3. Findings

A mid-range suburban hotel (`[HOTEL]`), seen through two channels.

### Overall Sentiment

![Tripadvisor reviews sentiment mix: Positive 43.3%, Mixed 18.3%, Neutral 3.3%, Negative 35.0%](images/sentiment_tripadvisor.svg)

![Kipsu guest chats sentiment mix: Positive 15.4%, Mixed 1.9%, Neutral 67.3%, Negative 15.4%](images/sentiment_kipsu.svg)

**Two things the split tells us**
- **Reviewers are polarized, not lukewarm.** Only 3% of reviews are neutral: guests either love the stay (43%) or have a bad one (35%), so fixing the problems behind the bad stays will move the rating.
- **Most Kipsu chats are routine requests, not complaints.** Two in three chats are simple asks like early check-in or towels; the 15% that are negative, mostly guests left waiting for a reply, are where the front desk should act.

### Aspect × Emotional Intensity (Sentence-level, LX)

**Method.** Reviews and guest chat messages were split into sentences. Each sentence was scored for emotion by the Linguistic eXtractor (LX), a model fine-tuned on writers' self-reported emotions ([Ludwig et al., 2026](#9-references)), and tagged with the aspect it is about. Each cell shows the share of sentences carrying that emotion, or the mean Trust and Sentiment score (−1 to +1).

- **Courtesy sentences excluded:** greetings, thanks and IDs ("Hello?", "Thank you!", "Confirmation [redacted]"). LX scores politeness as Contentment, so leaving them in would make chats look happier than they are (Kipsu Contentment falls from 25% to 4% once they are removed).
- **Rows shown only where n ≥ 7** sentences; grey italic rows have n < 10.
- **Building vs Process:** *Building* = the physical property (room condition including pests, housekeeping, facilities, noise). *Process* = how the hotel handles the guest (check-in, billing and reservations, room assignment, digital key, chat responsiveness). Full grouping in [`03b_sentence_aspect_tagging.md`](reproducibility/03b_sentence_aspect_tagging.md).

![Tripadvisor aspect × emotion heatmap: courtesy excluded, n ≥ 7](images/heatmap_tripadvisor_lx.png)

![Kipsu aspect × emotion heatmap (guest messages only): courtesy excluded, n ≥ 7](images/heatmap_kipsu_lx.png)

**Key findings**
1. **Pests are the most severe issue.** Tripadvisor (n=15 sentences): 60% Anger, 93% Discontent, Trust −0.47, against a baseline of 26% Anger and 41% Discontent across all review sentences (n=421).
2. **Process issues are the angriest public complaints but calm in chat.** In reviews, process issues show 37% Anger and Trust −0.27 (n=52), led by Billing & Reservation (50% Anger, n=28) and Room Assignment (lowest Trust −0.50, n=14). In chats, the process group shows only 3% Anger (n=65), and check-in (n=21), early check-in (n=10) and billing (n=24) carry almost no emotion. Room Assignment is the exception in chat (39% Discontent, n=18). This is a pattern across channels, not proof that individual guests escalate.
3. **Room Condition is negative in both channels:** 31% Anger in each, with 60% Discontent in reviews (n=75) and 77% in chats (n=13), the highest Discontent in the chat data.
4. **Annoyance is not outrage.** Bathroom & shower design is frequent in reviews (n=28) with 57% Discontent but only 18% Anger.
5. **Strengths:** Breakfast (88% Contentment, Sentiment +0.52, n=25) and Location (Sentiment +0.52, lowest Anger at 2%, n=44).

Matrices behind the heatmaps: [`4_emotion_analysis_lx/`](4_emotion_analysis_lx/).

### Over time

![Positive share of reviews by year: 2021 69%, 2022 40%, 2023 19%, 2024 14%, 2025 0%, 2026 82%](images/positive_share_by_year.svg)

### What do we fix first?

![Tripadvisor aspect sentiment sorted by negative reviews: Overall Guest Experience 21, Room Condition & Maintenance 16, Hotel Facilities & Amenities 10, Customer Service 9, Noise & Comfort 8, Housekeeping 6, Billing 6, Check-in 4, Breakfast 2, Location 0, Value 0](images/aspects_tripadvisor.svg)

![Kipsu aspect sentiment sorted by negative chats: Staff Responsiveness 12, Room Condition & Maintenance 4, Room Assignment 3, Hotel Facilities & Amenities 3, Housekeeping 3, Billing 2, Customer Service 2, Check-in 0, Breakfast 0, Location 0](images/aspects_kipsu.svg)

### Reviews vs chats: what each channel tells you

| | Tripadvisor reviews | Kipsu chats |
|---|---|---|
| Channel-wise top pain points | Room Condition & Maintenance, Hotel Facilities, Customer Service | Staff Responsiveness, Room Condition & Maintenance |
| Common biggest problems | Room condition & maintenance is a top pain point in both channels. Service responsiveness (Customer Service in reviews, Staff Responsiveness in chats) is the second shared theme. | |
| Drill-down: Facilities and Room Condition | Pests and broken fixtures | Digital-key problems (frequent, but emotionally flat) |
| Emotional signature (LX) | Process issues bring anger and lost trust; building issues bring discontent | Emotion is concentrated in room condition and housekeeping; process requests are calm |

### So what for management

1. **Pests and maintenance are the reputation risk.** They show up in both channels, in reviews they are always negative, and pests carry the strongest emotion of any issue (93% Discontent, 60% Anger).
2. **Recover process issues during the stay.** Refunds and wrong-room assignments arrive as calm requests in chat but are the angriest public complaints. A same-day fix is cheap; a 1-star review is not.
3. **Digital-key problems are almost invisible in public reviews** but are the most common facilities request in chat (5 of 7 facilities chats). Fixing them is a quiet operational win.
4. **Chat response time is the biggest service gap** guests experience during the stay.

> Why counts and not "net sentiment"? A -100% net score from 2 conversations looks like the worst area but isn't. The dashboards rank problem areas by the **number** of negative records and repeated themes instead. LX adds intensity: counts show **how often** a problem occurs, emotion shows **how much it hurts**. Priority uses both.

---

## 4. Model Evaluation

**Model evaluation:** how accurately did Claude identify guest sentiment, complaints and service areas?

### Scope

- **Overall sentiment:** every record was checked (60 reviews, 52 chats).
- **Aspects** (which service area a comment is about, and its sentiment): a blind sample. That is 84 of 247 Tripadvisor review-area pairs (34%) and 31 of 75 Kipsu chat-area pairs (41%). The datasets are small, so a large share was checked.

### Validation strategy: a blind rater workbook

- An independent human rater labelled the records in an Excel workbook, using the same codebook as Claude and without seeing Claude's labels. The public version is [`3_validation/sentiment_aspect_validation.xlsx`](3_validation/sentiment_aspect_validation.xlsx). It has the sentiment checks for both datasets, the confusion matrix and the aspect checks.
- In Excel, `IF` marks each record as a match (1) or not (0), and `COUNTIF` turns the matches into agreement rates and sentiment counts by year.
- For aspects, the rater confirmed or rejected each area Claude tagged (Claude's columns hidden) and added any area Claude missed.

### Results

| | Tripadvisor | Kipsu |
|---|---|---|
| Overall sentiment matches the rater | **88%** (53 of 60) | **82%** (42 of 51 rated) |
| Cohen's kappa, overall sentiment (agreement beyond chance) | 0.82 | 0.61 |
| Aspect precision / recall | 92% / 93% | 84% / 87% |
| Aspect sentiment agreement | 94% (kappa 0.85) | 81% (kappa 0.69) |

### Confusion matrix: overall sentiment

Rows = human rater, columns = Claude; the diagonal is agreement.

**Tripadvisor (60 reviews)**

| Rater ↓ · Claude → | Positive | Mixed | Neutral | Negative | Total |
|---|---|---|---|---|---|
| Positive | **26** | 3 | 1 | 0 | 30 |
| Mixed | 0 | **6** | 0 | 1 | 7 |
| Neutral | 0 | 1 | **1** | 0 | 2 |
| Negative | 0 | 1 | 0 | **20** | 21 |
| Total | 26 | 11 | 2 | 21 | 60 |

**Kipsu (51 rated chats)**

| Rater ↓ · Claude → | Positive | Mixed | Neutral | Negative | Total |
|---|---|---|---|---|---|
| Positive | **3** | 0 | 0 | 0 | 3 |
| Mixed | 0 | **0** | 0 | 0 | 0 |
| Neutral | 4 | 1 | **32** | 1 | 38 |
| Negative | 0 | 0 | 3 | **7** | 10 |
| Total | 7 | 1 | 35 | 8 | 51 |

**What the matrices show**
- **Reviews:** Claude never mixes up Positive and Negative. Its misses are around Mixed: three reviews the rater called Positive, Claude called Mixed, because it counted minor complaints.
- **Chats:** Claude read four polite "thank you" chats as Positive where the rater saw routine requests (Neutral). It also labelled three frustrated chats as Neutral that the rater saw as Negative.
- At the aspect level, Claude's main slip in chats is reading some neutral requests as complaints. Neutral recall there is 69%.

### How the aspect check counts hits and misses

- **TP (true positive):** Claude and the rater both tag the same area.
- **FP (false positive):** Claude tags an area the rater says is not there.
- **FN (false negative):** the rater finds an area Claude missed.

Precision = TP / (TP + FP) shows how often Claude's tags are right. Recall = TP / (TP + FN) shows how much of what is really there Claude catches.

### Emotion scoring (LX): what was and wasn't validated

- **LX emotion scores were not checked against human labels.** They are used descriptively, to compare intensity across aspects and channels.
- **Sentence-level aspect tags** were coded by Claude against the codebook, reading each sentence in its review or chat context. No second rater checked them.
- **A spot-check of the LX output found three patterns:**
  - Anger fires together with Discontent in 109 of 112 review sentences, so it behaves like "strong discontent" rather than a separate emotion.
  - It misses complaints described without emotion words (for example, "the current one has dirt and stains on it").
  - It scores polite "thank you" lines as Contentment, which is why courtesy sentences are excluded.

---

## 5. Reproducibility

**All prompts in one file: [`reproducibility/versioned_prompts.md`](reproducibility/versioned_prompts.md).**

| # | Stage | Done by |
|---|---|---|
| 01 | Extraction | Reviews copied by hand (scraping is against the site's terms); chats read from email by the LLM |
| 02 | Cleaning | LLM parsing and cleaning rules |
| 03 | Sentiment & aspect tagging | LLM as annotator against written rules |
| 03a | Sentence segmentation | Rule-based script (regex), with an exact-rebuild check |
| 03b | Sentence-level aspect tagging | Claude, coding each sentence against the codebook; Building / Process grouping |
| 04 | Codebook & category merges | Human decisions, applied and re-checked by the LLM |
| 05 | Aggregation & dashboards | Spreadsheet formulas |
| 06 | Validation & evaluation | Blind human rater, formula metrics, confusion matrices |
| 07 | Anonymization | LLM redaction plus regex leftover scan |
| 08 | Root-cause drill-down | LLM coding with a 22-sub-topic codebook |
| 09 | Emotion scoring | LX, run by me on the sentence-level files (guest sentences only for Kipsu) |
| 10 | Aspect × emotion matrix & heatmaps | Courtesy sentences excluded; rows with n ≥ 7 shown |

- [`reproducibility/codebook.md`](reproducibility/codebook.md): label rules, the final categories for each dataset and the drill-down sub-topics.
- [`reproducibility/03a_sentence_segmentation.md`](reproducibility/03a_sentence_segmentation.md) and [`reproducibility/03b_sentence_aspect_tagging.md`](reproducibility/03b_sentence_aspect_tagging.md): sentence splitting rules, sentence-level aspect tagging and the Building / Process grouping.
- [`reproducibility/CHANGELOG.md`](reproducibility/CHANGELOG.md): every prompt and codebook version, dated, with the reason for each change.
- Each prompt is marked **verbatim**, **derived** or **reconstructed from session**, so you know exactly what was run.

---

## 6. How I worked with AI

1. **I collected the data by hand, not by scraping.** Tripadvisor's terms forbid scraping, so I copied the review pages manually. Claude only parsed and cleaned what I collected, and it read the guest-chat emails through a mail connector.
2. **I chose the aspects; AI applied them.** I picked the service areas to score from the hotel's business KPIs: room condition, cleanliness, check-in, service response and facilities. Claude then labelled overall sentiment and aspect sentiment for every review and chat (112 records), against a written codebook.
3. **I checked overall and aspect sentiment separately, for each dataset.** An independent rater blind-scored overall sentiment for every record, and aspects on a sample: 34% of Tripadvisor and 41% of Kipsu review-area pairs. Claude matched on 88% of reviews and 82% of chats, with aspect precision and recall of 92%/93% and 84%/87%.
4. **The check showed where to trust AI and where not.** Reviews were reliable. In chats, Claude read some polite requests as positive or negative, so Kipsu sentiment counts are treated with more caution.
5. **I anonymized every dataset before publishing.** Hotel, brand, location, landmark, guest, staff and room details became placeholders (`[HOTEL]`, `[GUEST]`, `[ROOM]`), IDs became `TA-001` and `KP-001`, and listing totals were withheld. A final scan confirmed no identifiers remained.
6. **I used a research-validated model as a second lens.** I fed sentence-level data to LX, a model trained on writers' self-reported emotions, and tested a hypothesis I wrote in advance: room condition and pests drive anger and discontent. The data supported it most strongly for pests.

---

## 7. Limitations

- **Small samples.** 60 reviews and 52 chats. Percentages built on 4–26 items move a lot when one item changes.
- **Single property, mismatched timelines.** Tripadvisor reviews span 2021–2026, while the Kipsu conversations cover only 7 weeks (late March to early May 2026).
- **Out of scope.** No claims about revenue, churn or retention. The data contains no bookings or spend, so the analysis does not pretend to measure them.
- **Emotion analysis (LX) is descriptive.**
  - LX scores were not validated against human labels, and the sentence-level aspect tags come from a single coder.
  - Anger and Discontent largely overlap (109 of 112 review sentences), so Anger reads as "strong discontent".
  - LX misses complaints described without emotion words, and scores politeness as Contentment (handled by excluding courtesy sentences).
  - LX was trained on product and service reviews, not hotel chats, so some domain shift is likely.
  - Rows with fewer than 7 sentences are hidden, and rows under 10 are shown in grey.

---

## 8. Repository structure

```
├── README.md                          ← you are here
├── LICENSE
├── 1_dataset/                         ← cleaned, anonymized reviews and chats, plus the codebook
├── 2_sentiment_and_aspect_analysis/   ← overall and aspect-based sentiment
├── 3_validation/                      ← blind human check and confusion matrices
├── 4_emotion_analysis_lx/             ← aspect × emotion matrices (LX, sentence level)
├── images/                            ← charts used in this README (SVG, PNG heatmaps)
└── reproducibility/                   ← versioned prompts, sentence-level methods, codebook and changelog
```

---

## 9. References

Ludwig, Danaher, Yang, Du, Lin, Abedin & Grewal (2026). *Extracting Consumer Insight from Text: A Large Language Model Approach to Emotion and Evaluation Measurement.* arXiv:2602.15312. https://arxiv.org/abs/2602.15312
