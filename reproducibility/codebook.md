# Codebook

This is the final taxonomy used for aspect tagging (stage 03), as consolidated in stage 04, plus the 22 sub-topics used for the root-cause drill-down (stage 08). Paste the relevant section into `{CODEBOOK}` or `{CATEGORY_LIST}` in the prompt templates.

## 1. Sentiment labels

### Overall sentiment, reviews (Tripadvisor)
| Label | Rule |
|---|---|
| Positive | Verdict positive; negatives absent or explicitly minimized ("only negative, as at any hotel"). |
| Negative | Verdict negative; positives absent or token concessions ("room appeared clean"). |
| Mixed | Concrete positives AND concrete negatives about the stay (2+ points on the weaker side, or one problem the guest treats as significant), whatever the lean. |
| Neutral | Little evaluative content about the hotel (factual, or about the trip). |

### Overall sentiment, chats (Kipsu)
| Label | Rule |
|---|---|
| Positive | The guest thanks or praises something the hotel did. A plain polite "thank you" inside a request does not count. |
| Negative | The guest reports a room or service problem, or shows dissatisfaction or prolonged frustration. |
| Mixed | A complaint and positive feedback in the same chat. |
| Neutral | A request, question or information without evaluation (expected to be the majority). |

A single "Hello?" nudge does not make a chat Negative; it is tracked separately as `guest_waiting_signal`. Prolonged waiting with repeated nudges does count as Negative.

### Aspect sentiment
- Reviews: Positive = praise, Negative = complaint, Mixed = both about the same aspect, Neutral = mentioned without judgement.
- Chats: Positive = guest thanked or praised how it was handled, Negative = problem reported, Neutral = a request or question about that area.
- **Combining rule**: if one review or chat has several mentions in the same category with different sentiments, the category counts as Mixed for that record. Neutral mentions are ignored when combining.
- **Double-count rule**: one mention per distinct issue. The same incident is not counted in two categories (a rude clerk during check-in counts once). Two genuinely different issues in one category are two mention rows, but one record in the category totals.

### Confidence
High / Medium / Low per record. Medium = borderline between two labels (for example Mixed vs Negative). Low = little or garbled hotel-specific text, or (Kipsu) only the system-written transfer note is available.

## 2. Aspect categories (final)

### Tripadvisor (11 categories)
| Category | Definition |
|---|---|
| Check-In/Check-Out | Check-in/out and arrival process, early check-in and late check-out |
| Housekeeping & Room Cleanliness | Cleaning and supplies, including common areas |
| Room Condition & Maintenance | Repairs, damage, size, in-room equipment, bathroom/shower design, pests (insects, bed bugs, mice) |
| Breakfast | Breakfast food, options and service |
| Customer Service & Complaint Resolution | Staff attitude and helpfulness; handling of problems, refunds and follow-up |
| Noise & Comfort | Noise, smells in the air, bed comfort, light |
| Hotel Facilities & Amenities | Elevators, gym, pool, parking, laundry, ice machine, accessibility, safety, TVs, digital check-in |
| Billing & Reservation Issues | Bookings, changes, cancellations, refunds, fees, payment policies |
| Overall Guest Experience | Stated verdict, recommendation or intent to return |
| Location & Convenience | Proximity to shopping, dining, transit, highways |
| Value for Money | Price versus quality |

### Kipsu (12 categories)
| Category | Definition |
|---|---|
| Check-in/Check-out | Check-in/out and arrival process, early check-in and late check-out requests |
| Housekeeping & Room Cleanliness | Cleaning and supplies (towels, linens, toiletries) |
| Room Condition & Maintenance | Repairs, damage, broken or missing in-room items, pests |
| Breakfast | Breakfast food and condiment requests |
| Staff Friendliness & Responsiveness | Reply speed and tone in chat; guest left waiting for a reply |
| Customer Service & Complaint Resolution | Handling of problems and follow-up on promised fixes |
| Noise & Comfort | Noise, smells, bed comfort, light (not raised in chats) |
| Hotel Facilities & Amenities | Digital key and brand app, accessibility and allergy requests, other facilities |
| Billing & Reservation Issues | Bookings, changes, cancellations, refunds, fees, payment details |
| Overall Guest Experience | Stated verdict about the stay (not raised in chats) |
| Room Assignment & Change Requests | Room moves, floor or bed-type requests, unhappy with assigned room |
| Location | Directions, transit and nearby places |

## 3. Drill-down sub-topics (stage 08)

A record counts once per sub-topic; one record can carry several sub-topics.

### Hotel Facilities & Amenities (11)
| Sub-topic | Definition |
|---|---|
| Elevator | Elevators slow, crowded or out of service. |
| In-room TV & electronics | TV, channels or other in-room electronics not working. |
| Digital key & brand app | Mobile key not issued, not working or not shareable; app self-service such as editing a stay or digital check-in. |
| Fitness centre | Gym equipment and its condition. |
| Parking & exterior | Ease of parking, parking-lot lighting and grounds. |
| Ice machine | Ice machine availability or condition. |
| Pool | Presence or absence of a pool. |
| Breakfast area capacity | Size or layout of the breakfast room (food quality is under Breakfast). |
| Accessibility & special needs | Accessible-room size or verification; allergy-friendly room requests. |
| Guest laundry | Guest laundry room. |
| Health & safety protocols | Safety measures and feeling safe in public areas (for example mask enforcement). |

### Room Condition & Maintenance (11)
| Sub-topic | Definition |
|---|---|
| Pests | Bed bugs, insects, ants or mice in the room. |
| Bathroom & shower design | Shower door and controls, sink and bathroom-door design; includes praise for walk-in showers. |
| Room size, view & layout | Room smaller or larger than expected, view, space and in-room equipment (fridge, microwave). |
| Wear & tear | Run-down, chipped, scratched or cracking surfaces and fittings. |
| Broken fixtures & in-room items | A specific item broken or missing: coffee pot, phone, lamp, door lock, pull-out bed, fixture. |
| Overall room quality | General praise or complaint about the room with no specific cause. |
| Plumbing & hot water | Clogged drains, leaks, non-working toilet, lukewarm water. |
| Modern / updated room | Recent renovation or modern decor. |
| HVAC / air conditioning | AC or heating not working (AC noise is under Noise & Comfort). |
| Water damage & mould | Visible water damage or mould. |
| Odour | Bad smell inside the room. |

Known boundary choice: in-room TVs sit under Facilities because the original "Wi-Fi & Technology" category was merged into Facilities. A stricter split would move them to Room Condition.
