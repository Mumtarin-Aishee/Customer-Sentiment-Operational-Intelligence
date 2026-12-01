# Methodology: Tripadvisor reviews vs Kipsu guest chats

How each data source was collected, prepared, labelled and analysed, and why the methods differ. Category rules are in [`reproducibility/codebook.md`](reproducibility/codebook.md); prompts and versions are in [`reproducibility/versioned_prompts.md`](reproducibility/versioned_prompts.md).

## 1. Collection

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| Source | Public Tripadvisor listing for `[HOTEL]` | Kipsu chat notification emails | Public reviews vs private service messages |
| How collected | Review pages copied by hand into a document. Claude did not scrape, because the site's terms forbid it. | Claude read the emails through a mail connector | Platform rules and access |
| Records | 60 reviews (of about 230 on the listing) | 52 conversations · 140 emails · 167 messages | Tripadvisor limited by how many pages were copied |
| Period | Aug 2021 – Sep 2026 (5 years) | Late March – early May 2026 (7 weeks) | Very different time spans |
| Unit of analysis | One review | One conversation (email thread) | A chat holds many short messages |
| When written | After the stay | Just before or during the stay | Judgement vs real-time request |
| Star ratings | On the site but not captured (bubble images) | None exist | Neither dataset can be analysed by rating |

## 2. Preparation

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| Parsing | Pasted text split into one row per review; 60 unique review IDs | Each email thread extracted, then split into conversations and messages | Different raw formats |
| Dates | Review and stay month as `Mon'YY` text with sortable date keys | First message split into date and time; year and month columns added | Requested formats |
| Privacy | Hotel, brand, location, landmark, guest and staff names and room numbers replaced with placeholders; IDs → `TA-001` | Same, plus card details and confirmation numbers → `[redacted]`; IDs → `KP-001` | Chats contain private guest data |
| Sentiment input | Title + review text; line breaks and curly quotes normalised; capitals, `!!!` and emoji kept | The full guest side of each chat, read in order; staff replies used as context only | Chat sentiment sits in short replies |
| Excluded from scoring | Management responses, insider tips | `[PARENT BRAND]` auto-generated transfer notes (used for topic only, unless they quote the guest), staff and system messages | Only the guest's own voice is scored |
| Short messages | Not an issue (shortest review 85 characters) | Kept: "Thank you so much" and "Hello?" carry gratitude and impatience | Filler in reviews, signal in chats |

## 3. Sentiment method

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| Who labelled | Claude read each review in full against written rules | Claude read each conversation in full against written rules | Same approach on both |
| Why not a keyword score | Misreads lines like "hotel was ok, room was ok … will never go back" | Misreads polite requests as positive and "Hello?" as neutral | Context matters on both |
| Positive | Verdict positive; negatives absent or explicitly minimised | Guest thanks or praises something the hotel did (a polite "thanks" inside a request does not count) | Chats rarely give a verdict |
| Negative | Verdict negative; positives absent or token | Guest reports a room or service problem, or prolonged frustration | Same idea, adapted to chat |
| Mixed | Concrete praise and concrete complaints about the stay | A complaint and positive feedback in the same chat | Same rule |
| Neutral | Little hotel-specific evaluation | A request, question or information without judgement | Rare in reviews, typical in chats |
| Extra signal | Solicited-review flag (control variable); management response yes/no | `guest_waiting_signal`: the guest followed up ("Hello?", a repeated message) before a reply | What each channel can show |
| Confidence | High / Medium / Low per review | High / Medium / Low per chat; Low when only the brand's transfer note is available | Medium/Low rows are checked first |

## 4. Aspect-based method

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| Categories | 11 final categories (merged from 15) | 12 final categories (merged from 15) | Added only themes that recurred, then merged for operations |
| Aspect sentiment | Positive = praise, Negative = complaint, Mixed = both | Positive = thanked for how it was handled, Negative = problem reported, Neutral = a request about that area | Requests are the norm in chats |
| Double-count rule | One mention per distinct issue; the same incident is not counted twice | Same | Same rule |
| Record-category pairs | 247 | 75 | Reviews are longer and cover more areas |
| Not raised | All categories mentioned | Noise & Comfort, Overall Guest Experience | Chats focus on immediate needs |
| Drill-down | 22 sub-topics inside Facilities and Room Condition | Same codebook | Root causes inside the two broadest categories |

## 5. Emotion analysis (LX, sentence level)

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| Method | 454 review sentences. Each sentence was scored for emotion by the Linguistic eXtractor (LX), a model fine-tuned on writers' self-reported emotions (Ludwig et al., 2026, arXiv:2602.15312), and tagged with the aspect it is about. | 167 guest sentences (staff and system lines removed), scored and tagged the same way | Only the guest's own voice is scored in chats |
| Emotions scored | Anger, Discontent, Contentment, Joy (0/1); Trust, Commitment, Sentiment (−1/0/+1) | Anger, Discontent, Contentment, Joy (0/1); Trust, Sentiment (−1/0/+1) | LX returned no Commitment for chats; neither sentence-level run has a Worry score |
| Matrix cell | Share of sentences carrying that emotion, or the mean Trust and Sentiment score (−1 to +1), per aspect | Same | Same method on both |
| Courtesy sentences excluded | Greetings, thanks and IDs: 33 of 454 sentences | Greetings, thanks and IDs ("Thank you!", "Confirmation [redacted]"): 72 of 167 sentences | LX scores politeness as Contentment, so leaving them in would make chats look happier than they are (Kipsu Contentment falls from 25% to 4% once they are removed) |
| Rows shown | Only where n ≥ 7 sentences; grey italic rows have n < 10 | Same | Small cells change a lot with one sentence |
| Building vs Process | *Building* = the physical property (room condition including pests, housekeeping, facilities, noise). *Process* = how the hotel handles the guest (check-in, billing and reservations, room assignment, digital key, chat responsiveness). | Same grouping | Full grouping in [`03b_sentence_aspect_tagging.md`](reproducibility/03b_sentence_aspect_tagging.md) |

Sentence splitting rules: [`03a_sentence_segmentation.md`](reproducibility/03a_sentence_segmentation.md).

## 6. Analysis cuts

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| By time | By review year (monthly counts too small) | By month and by time of day | Different time spans |
| By rating | Not possible (no per-review ratings) | Not applicable (chats have no ratings) | Ratings missing on both |
| By segment | Trip type, solicited vs organic, management response | Staff reply recorded or not, waiting signal | Fields available in each source |

## 7. Limitations

| Dimension | Tripadvisor reviews | Kipsu guest chats | Why they differ |
|---|---|---|---|
| Coverage | 60 reviews; nothing before mid-2021 | 7 weeks of chats | Neither is a full history |
| Bias | Solicited reviews (23) may skew positive | A staff reply is visible only if a later guest message quoted it, so "no reply" is not proof of being ignored | Built into each source |
| Validation | Overall sentiment checked by a blind human rater on all 60; aspects on a 34% sample | Same on 51 chats; aspects on a 41% sample | Results in the README, section 4 |
| Emotion scores | Anger co-occurs with Discontent in 109 of 112 sentences; LX misses complaints written without emotion words | Short chat lines score weakly; sentence aspects tagged by one rater | LX is a model, not ground truth |
