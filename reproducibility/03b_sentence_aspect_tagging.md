# 03b Sentence-level aspect tagging (for the LX Aspect × Emotion matrix)

## Purpose
LX scores emotions **per sentence**, but the earlier aspect tags (`aspects_mentioned`) apply to the whole review or chat. To build an Aspect × Emotion matrix, each sentence needs its own aspect. This stage tags every sentence that LX scored and assigns it to a Building or Process group.

## Inputs and outputs
| | Input (LX output, read-only) | Output |
|---|---|---|
| Tripadvisor | `Emotional Matrix_Linguistic Extractor_Tripadvisor.csv` (454 sentences) | `datasets/sentence_level/lx_aspect_emotion/tripadvisor_sentences_lx_aspects.csv` |
| Kipsu | `Emotional Matrix_Linguistic Extractor_Kipsu.csv` (167 guest sentences) | `datasets/sentence_level/lx_aspect_emotion/kipsu_sentences_lx_aspects.csv` |

The script adds four columns: `sentence_aspects`, `sentence_sub_topics`, `aspect_group` and `is_courtesy`. Multiple values are separated by `; `.

## Method
**Provenance: model-coded, not a prompt run.** The coding was done by Claude in a session on 2026-12-01.

1. A keyword pass suggested tags. It was too noisy to use: for example, "front desk" matched "desk" (room layout) and "phone" matched broken fixtures.
2. The model then read every sentence (621) with its review or chat context and wrote the final tags by hand into a tag list (`sentence_id → codes`).
3. A script joined the tags to the LX output on `sentence_id`. It found 0 untagged sentences and 0 duplicate IDs.

No second rater checked the sentence tags. Treat them as one coder's judgement, in the same way as the stage 08 drill-down.

## Rules
- **Codebook.** Use the final aspect categories and the 22 drill-down sub-topics from [`codebook.md`](codebook.md). Also add:
  - `Early check-in` and `Late check-out` as sub-topics of Check-in/Check-out;
  - `Staff Responsiveness (chat waiting)` for "Hello?"-style nudges in chats;
  - `None / Courtesy`.
- **Multi-label.** A sentence gets every aspect it is about, for example "Friendly staff, clean rooms, and the breakfast was amazing" → Customer Service, Housekeeping, Breakfast.
- **None / Courtesy.** Greetings, thanks, "Yes", IDs and confirmation numbers, chat menu labels ("Room request"), trip narrative with no hotel content, and fragments. It is never combined with another aspect.
- **Context.** A sentence is read inside its review or chat. "Can you have someone bring one up?" is Housekeeping because the guest asked for a blanket in the line before.
- **Boundary choices.**
  - Dirty items (toilet, towels, blanket) count as Housekeeping. Broken or worn items count as Room Condition.
  - Physical key cards handed out at check-in count as Check-in/Customer Service. Only mobile or digital keys and app self-service (including digital check-in) count as `Digital key & brand app`.
  - In reviews, staff praise counts as Customer Service, following the earlier Tripadvisor merge.
  - A plain "Hello" is courtesy. "Hello?" sent after an unanswered message is `Staff Responsiveness`.

## Building vs Process grouping
| Group | Aspects / sub-topics | Logic |
|---|---|---|
| **Building** | Room Condition & Maintenance (incl. pests), Housekeeping & Room Cleanliness, Hotel Facilities & Amenities (except digital key), Noise & Comfort | Physical problems: "fix the building" |
| **Process** | Check-in/Check-out (incl. early check-in, late check-out), Billing & Reservation, Room Assignment & Change Requests, Digital key & brand app, Staff Responsiveness | Service steps: "fix the process" |
| Other | Customer Service & Complaint Resolution, Breakfast, Overall Guest Experience, Location, Value | Neither building nor process |

A sentence can be in both groups. For example, "a different room on the highway side" via the digital key is both Process (digital key, room assignment) and Building (noise).

## Matrix
For each source and each row (baseline, group, aspect, sub-topic), the matrix shows:
- `n` sentences;
- the percentage with Anger, Discontent, Contentment and Joy = 1;
- mean Trust and mean Sentiment (−1/0/1).

There are two versions:
- `all`;
- `excl_courtesy`, which drops None/Courtesy sentences. In Kipsu, 38 of 72 courtesy sentences carry Contentment = 1, so leaving them in makes chats look more positive than they are.

Short sentences that carry an aspect ("Bed Bugs!!!", "Clean hotel.") are kept in both versions. There are 34 in Tripadvisor and 7 in Kipsu, and dropping them would remove real complaints. Rows with n < 10 are flagged `small_n`.

## Version history
| Version | Date | Change | Why |
|---|---|---|---|
| v1 | 2026-12-01 | Sentence-level tags for 454 + 167 sentences; Building/Process grouping; matrices and heatmaps | Stage 2 of the LX Aspect × Emotion matrix |
| v1.1 | 2026-12-01 | Published matrices and heatmaps filtered to courtesy-excluded rows with n ≥ 7 | Hide rows too small to read as rates |
