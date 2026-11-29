# Prompt library (all stages)

Every prompt used in the pipeline, in order. Placeholders are in `{BRACES}`. **Provenance:** V = owner's request (cleaned), R = reconstructed from the session, not run as one prompt. Final labels and categories: [codebook.md](codebook.md).

---

## 01 Extraction (V)
**Chats**
```text
From the mail connector, find every email from {SENDER}. Stop if the mailbox is not {EXPECTED_MAILBOX}.
Page through all results. Per record extract: received time, guest, channel, guest message, staff reply,
reply time, response time (stated, or computed and flagged), message ID. Write a summary plus one row
per record to a document in my Drive. Do not share it. Report record count and unparsed emails.
```
**Reviews**
```text
Parse the review pages I pasted into {SOURCE_DOC}: text, date, rating if present.
Keep the original text. Do not fabricate missing fields.
```
**Human decision:** copied the reviews by hand instead of scraping (site terms); reconnected the right mailbox.

## 02 Cleaning (R)
```text
Make {SOURCE_DOC} analytics-ready: one row per review / conversation / message with a unique ID.
Months as Mon'YY plus a sortable date key; blanks as "Not stated"; never invent missing values.
Build text_for_sentiment from the guest's own words only (no staff replies, system notes or filler);
keep case, "!!!" and emoji. Add keyword theme flags, a period summary with live formulas,
Data_Notes and a Cleaning_Log (step, column, change, reason). Redact card and confirmation numbers.
```
**Human decision:** set date formats; chats summarized by month, not year (only 7 weeks of data).

## 03 Sentiment and aspect tagging (V task, R format)
```text
Read each record in full and label it. Do not use star ratings as a substitute for the text.
Overall: Positive / Negative / Mixed / Neutral, with High / Medium / Low confidence and a one-line rationale.
Aspects: split into {CATEGORY_LIST}; one mention per distinct issue, never the same incident twice;
give category, sentiment, a short theme and the evidence wording. Chats: judge only the guest's words.
Add a category only if a theme recurs. Return JSON:
{"id","overall_sentiment","confidence","rationale","aspects":[{"category","aspect_sentiment","theme","evidence"}]}
```
**Human decision:** supplied the labels and the 11 starting categories.

## 04 Category merges (V)
```text
In {SHEET}, apply {MERGE_LIST} to every tab, chart and note. Count a record once per category;
if its mentions disagree, mark it Mixed. Recalculate with formulas, report before/after counts,
and confirm no old names remain.
```
**Human decision:** chose every merge and rename; kept the existing name for Customer Service.

## 05 Aggregation and dashboards (V)
```text
Per platform: count and % Positive / Neutral / Negative / Mixed, by time and by category,
as live formulas with charts that show the % values. Then rank problem areas by the NUMBER of
negative records and the most repeated negative themes, not by net sentiment.
```
**Human decision:** rejected net sentiment on small counts (2 chats showed -100%).

## 06 Validation (R, matrix V)
```text
Build a blind validation tab: one row per model (record, category) pair, rater dropdown
(Positive / Negative / Mixed / Neutral / Not mentioned), model labels hidden, a section for missed
categories. Formulas: precision, recall, sentiment agreement, Cohen's kappa, and a 3x3 confusion
matrix (Positive / Negative / Neutral) of human vs model. Write plain-language rating steps.
```
**Human decision:** an independent rater labelled blind; a suspected rater slip was flagged, not overwritten.

## 07 Anonymization (V)
```text
Make public COPIES of {SHEETS}; do not touch the originals or sharing. Replace hotel, brand, places,
guest and staff names, room numbers, emails, URLs and IDs with placeholders or pseudonyms
([HOTEL], Guest-01, TA-001). Reduce exact dates to month. Keep formulas working, re-check totals,
scan for leftovers and add an Anonymization_Notes tab with remaining risks.
```
**Human decision:** chose to publish; left the remaining risks (searchable review text, employer data) for the owner to decide.

## 08 Root-cause drill-down (V)
```text
For records tagged {ASPECT_A} or {ASPECT_B}, read {TEXT_COLUMN} and build a sub-topic codebook
with one-line definitions. Code each record once per sub-topic with sentiment and a short quote.
Summarize with formulas (count, negative / positive, % of aspect), rank, compare both sources,
state small-number caveats, and write it to a new tab with a bar chart.
```
**Human decision:** picked the two broadest problem areas and the text columns to read.
