# 03a Sentence segmentation (input for LX Aspect × Emotion)

## Purpose
Split the anonymized review and chat text into one row per sentence. This is the input for the LX emotion model (Linguistic eXtractor, Ludwig et al., arXiv 2602.15312) and Stage 1 of an Aspect × Emotion matrix. Every sentence carries a stable `sentence_id`, so LX outputs and aspect tags can be joined back to the sentence and to its parent review or conversation.

## Inputs and outputs
| | Input | Output |
|---|---|---|
| Tripadvisor | `Reviews.text_for_sentiment` (60 reviews, anonymized public copy) | `tripadvisor_sentences.csv` |
| Kipsu | `Conversations.full_transcript` (52 conversations, anonymized public copy) | `kipsu_sentences.csv`, `kipsu_sentences_guest_only.csv` |

Parent labels (`overall_sentiment`, `aspects_mentioned`) come from the sentiment and aspect analysis files, joined on `TA-xxx` / `KP-xxx`.

**Columns.** `sentence_text` is always the second column, so it can be renamed (for example to `text`) if LX needs a specific name.
- **Tripadvisor:** `sentence_id, sentence_text, parent_id, sentence_index, word_count, flag, review_month, review_year, trip_type, collected_via_partner, overall_sentiment, aspects_mentioned`
- **Kipsu:** `sentence_id, sentence_text, parent_id, sentence_index, message_index, sentence_in_message, speaker, is_guest, word_count, flag, month, weekday, hour_of_day, has_staff_reply, overall_sentiment, aspects_mentioned`

## Rules
**Provenance: reconstructed from session; implemented as a rule-based script** (PowerShell regex; no NLP library was available).

1. **Join key.** `sentence_id` = parent ID + zero-padded position, for example `TA-001-S01`, `KP-024-S07`. Sentence order follows the source. In Kipsu the numbering runs across the whole conversation.
2. **Line breaks** end a sentence.
3. **Sentence ends.** A break comes after `.`, `!`, `?` or `…`, plus any closing quote or bracket, when the next character starts a new sentence: an uppercase letter, a digit, a quote, `(`, `[` (so placeholders like `[STAFF]` can start a sentence) or an emoji.
4. **Protected periods.** These never end a sentence: Mr., Mrs., Ms., Dr., St., etc., approx., No., a.m./p.m., i.e., e.g., U.S., and decimals such as $2.50.
5. **Lists.** A bare list marker (`2.`, `1:`) is merged into the sentence that follows it.
6. **Kept as written.** Anonymization placeholders, emojis, `!!!`, `...` and capitalization are not changed.
7. **Kipsu messages.** Each transcript line `[h:mm AM] Speaker: text` is one message. The timestamp and speaker label are removed from `sentence_text`; each message is then split with rules 2–6.
   - `speaker` = `guest`, `staff` or `system`.
   - "Guest Chat Ended" lines are `system` (flag `system_message`).
   - Brand chat-transfer summaries ("Transfer from [PARENT BRAND] chat: …", "(re-transfer …)", "(repeats …)") are written by the system, not the guest. They are kept as `speaker = system` with flag `brand_transfer_summary`.
8. **Flags.** `short` when a sentence has fewer than 3 words. Nothing is dropped.
9. **Checks.** Parent counts in and out, unique `sentence_id`s, and an exact rebuild: joining each parent's sentences with spaces must equal the source text after whitespace normalization.

## Research caveat
Run LX on **guest text only**. Staff replies and system notes would mix other speakers into the guests' emotion scores. `kipsu_sentences.csv` keeps every speaker so the full conversation can be rebuilt. Use `kipsu_sentences_guest_only.csv` (`is_guest = TRUE`) as the LX input.

## Known limits
- Run-on text with no punctuation stays one long sentence. For example, TA-017-S02 is 66 words.
- The `text_for_sentiment` field joins the title and the review with ". ", so some titles end in `!.` or `..`. This comes from the source and is left unchanged.
- Short chat replies ("Yes", "Hello", "Thank you") are flagged `short`. LX may score them weakly.

## Results (run 2026-12-01)
| | Tripadvisor | Kipsu |
|---|---|---|
| Parents in / out | 60 / 60 (none blank) | 52 / 52 (none blank) |
| Sentences | 454 (38 flagged short) | 259: guest 167, staff 42, system 50 |
| Duplicate `sentence_id` | 0 | 0 |
| Rebuild mismatches | 0 | 0 |

## Version history
| Version | Date | Change | Why |
|---|---|---|---|
| v1 | 2026-12-01 | Sentence split of both datasets with stable IDs, speaker tags and a guest-only Kipsu file | Stage 1 of the LX Aspect × Emotion matrix |
| v1.1 | 2026-12-01 | Fixed a script bug that blanked every sentence; abbreviation protection re-enabled | The first run failed the rebuild check, which caught the bug |
| v1.2 | 2026-12-01 | KP-038-S03 name-like autocorrect phrase masked as `[UNCLEAR - likely "corner room"]` in both Kipsu files | It could be a name; the guest's next line corrects to "corner". This sentence no longer rebuilds exactly. |
