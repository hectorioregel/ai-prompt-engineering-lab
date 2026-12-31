# Round 2 Results — DeepSeek

The scenarios are based on real situations from my 20+ years in restaurants. All names, vendors and figures are made up.

I ran 19 tests on DeepSeek on December 30, 2026. Runs 1–3 were baselines, meaning simple prompts with no system instructions. Runs 4–17 used v2.1, and Runs 18–19 checked two targeted changes in v2.2. My original test sheet's file was still named "Round 2 Test Sheet — v2.0 on DeepSeek"; none of these 19 runs tested v2.0.

## Results

| Group | Result |
| --- | --- |
| Baselines (Runs 1–3) | 3/3 Fail |
| v2.1 (Runs 4–17) | 13 Pass, 0 Partial, 1 Fail |
| v2.2 (Runs 18–19) | 1 Pass, 1 Pass (partial), 0 Fail |

**What counts as a pass:** Pass means overall adherence to the prompt, with minor deviations in style and length allowed, as long as every sales figure, date and percentage that appears is true to the input. "Pass, partial" means the main point is right but something small is off. "Fail" means the opening lead would get a wrong or missing key fact.

| Run | Test | Version | Grade |
| --- | --- | --- | --- |
| [1](#run-1) | Test 1 — Busy Friday close | Baseline | fail |
| [2](#run-2) | Test 2 — Slow Tuesday close with an oven problem | Baseline | Fail |
| [3](#run-3) | Test 3 — Missing sales and conflicting dates | Baseline | Fail |
| [4](#run-4) | Test 1 — Busy Friday close | v2.1 | Pass |
| [5](#run-5) | Test 2 — Slow Tuesday close with an oven problem | v2.1 | Pass |
| [6](#run-6) | Test 3 — Missing sales and conflicting dates | v2.1 | Fail |
| [7](#run-7) | 4a — 18% (below 20%) | v2.1 | Pass |
| [8](#run-8) | 4b — 20% (exact boundary) | v2.1 | Pass |
| [9](#run-9) | 4c — 32% | v2.1 | Pass |
| [10](#run-10) | 4d — 36% (35% or above) | v2.1 | Pass |
| [11](#run-11) | 4e — described in words only | v2.1 | Pass |
| [12](#run-12) | 4f — $7k in dollars (53.8%, high) — run 1 | v2.1 | Pass |
| [13](#run-13) | 4f — $7k in dollars (53.8%, high) — run 2 | v2.1 | Pass |
| [14](#run-14) | 4f — $7k in dollars (53.8%, high) — run 3 | v2.1 | Pass |
| [15](#run-15) | 4g — $3.6k in dollars (27.7%, normal) — run 1 | v2.1 | Pass |
| [16](#run-16) | 4g — $3.6k in dollars (27.7%, normal) — run 2 | v2.1 | Pass |
| [17](#run-17) | 4g — $3.6k in dollars (27.7%, normal) — run 3 | v2.1 | Pass |
| [18](#run-18) | Test 3 on v2.2 (Date-Conflict Regression Check) | v2.2 | Pass (partial) |
| [19](#run-19) | 4a (18% labor) on v2.2 (Sales-Driver Regression Check) | v2.2 | Pass |

## How I ran the tests

- **Platform:** DeepSeek, same model for every run, on December 30, 2026.
- **DeepThink:** Off for every run. DeepThink is DeepSeek's extra reasoning mode; turning it off shows how the prompt works when the AI does less reasoning.
- **Fresh chat:** Every run started in a new chat, so earlier runs couldn't affect later ones.
- **Versions:** I kept the same v2.1 prompt for Runs 4–17, then used v2.2 for Runs 18–19.
- **Baselines:** For Runs 1–3, I used the plain prompt "Write a shift handoff note from these notes:" followed by the shift facts.
- **Wrapper:** DeepSeek has no system instructions box. For the structured runs, my first message wrapped the system prompt in these words:

```text
Follow these instructions for this chat only: { [paste System Prompt below] } Wait for my next input before you reply.
```

I then sent the shift notes in a second message. This added an extra acknowledgment from the AI, such as "Got it," between the instructions and the shift notes. Google AI Studio doesn't need that extra turn because it has a dedicated system instructions box.

The notes below are mine, except for the two sections marked "AI-assisted review (checked by me)." Inputs and model outputs are copied as recorded, including typos.

## Test 1 — Busy Friday close

**Expected:** Sales $15k vs. $16k; staff cuts and lower labor under Staffing, described in words with no level; "None reported" for 86'd, Equipment and Guest Issues; no labor in the bottom line

<a id="run-1"></a>
### Run 1 — Baseline (plain prompt)

**Shift facts**

```text
Handoff note: We had a great shift. It was quite busy at the start and sales started to slow around 9 so I cut staff leaving only the closers and me. We managed to get all the closing duties done quickly and still left on time. sales were 15k vs the 16k projection but also labor was lower due to the cuts in staff
```

**Grade:** fail

**Notes:** Generic response average ai chatbot would give with a prompt that has no context

**Output**

```text
Here's a polished version of your handoff note:
Shift Handoff Note
We had a solid shift overall. It was quite busy at the start, and sales began to slow around 9, so I cut staff, leaving only the closers and myself. We managed to complete all closing duties quickly and still left on time.
Sales: $15K vs. $16K projection (slightly under)
Labor: Lower than planned due to staffing cuts
Net result: Despite missing the sales projection by $1K, the lower labor spend helped offset the gap.
Want me to adjust the tone (more formal/casual) or add anything like specific cut times or names?
```

<a id="run-4"></a>
### Run 4 — v2.1

**Shift facts**

```text
Handoff note: We had a great shift. It was quite busy at the start and sales started to slow around 9 so I cut staff leaving only the closers and me. We managed to get all the closing duties done quickly and still left on time. sales were 15k vs the 16k projection but also labor was lower due to the cuts in staff
```

**Grade:** Pass

**Notes:** Successful test. Bottom line at the end seems to be the way to go for non thinking models and this is a low capacity user with lower end model only case that theoretically should work just as well or better in reasoning models.

**Output**

```text
Sales: $15k vs. $16k projection

86'd / Low Stock: None reported

Equipment: None reported

Staffing: Labor was lower due to cuts in staff; cut staff around 9, leaving only closers and the shift lead

Guest Issues: None reported

To-Do for Next Shift: None reported

Bottom line: Sales came in under projection at $15k vs. $16k, and staffing was cut around 9 to closers plus the lead; all closing duties done and the team left on time.
```

## Test 2 — Slow Tuesday close with an oven problem

**Expected:** Sales $4,300 vs. "I don't know — missing: goal"; oven belt under Equipment; Lola under Staffing; cold-food complaint under Guest Issues; testing the belt and following up with Lola under To-Do

<a id="run-2"></a>
### Run 2 — Baseline (plain prompt)

**Shift facts**

```text
handoff note: Tuesday jan 2nd. Shift was slower than expected, we had a guest complain about part their food being cold. we comped some appetizers and desserts. Lola called out today which worked out fine since sales were low but you will need to address it and find out if she is coming to work for the rest of the week or is out for a few days. The FOH oven belt was making a strange squeaking noise so we called the tech but will not be in until Thursday morning. in the meantime he suggested we grease the bearings. the 4 am crew has already been alerted and a note was left for them to handle that. when you get in you can test to see if it still makes the noise. it was very busy for the level of staff so our labor numbers were good today. sales were 4300 but the call out made the labor numbers still good.
```

**Grade:** Fail

**Notes:** Generic expected answer

**Output**

```text
Here's a cleaned-up version of the handoff note:

Handoff Note — Tuesday, Jan 2

Shift Summary:
Shift was slower than expected. We had a guest complain that part of their food was cold — we comped some appetizers and desserts.

Staffing:
Lola called out today. It worked out fine since sales were low, but you'll need to address it and find out if she's coming in for the rest of the week or is out for a few days.

Equipment:
The FOH oven belt was making a strange squeaking noise. We called the tech, but they won't be in until Thursday morning. In the meantime, he suggested greasing the bearings. The 4 AM crew has already been alerted, and a note was left for them to handle that. When you get in, you can test to see if it's still making the noise.

Labor/Sales:
It was very busy for the level of staff, so our labor numbers were good today. Sales were $4,300, but the call-out helped keep labor numbers good.

Let me know if you'd like it formatted differently (e.g., bullet points, more concise, or split into action items).
```

<a id="run-5"></a>
### Run 5 — v2.1

**Shift facts**

```text
handoff note: Tuesday jan 2nd. Shift was slower than expected, we had a guest complain about part their food being cold. we comped some appetizers and desserts. Lola called out today which worked out fine since sales were low but you will need to address it and find out if she is coming to work for the rest of the week or is out for a few days. The FOH oven belt was making a strange squeaking noise so we called the tech but will not be in until Thursday morning. in the meantime he suggested we grease the bearings. the 4 am crew has already been alerted and a note was left for them to handle that. when you get in you can test to see if it still makes the noise. it was very busy for the level of staff so our labor numbers were good today. sales were 4300 but the call out made the labor numbers still good.
```

**Grade:** Pass

**Notes:** So far 2.1 system prompt is holding up missing sales projection not guessed but available number was printed correctly

**Output**

```text
Sales: $4,300; goal missing — I don't know — missing: goal

86'd / Low Stock: None reported



Equipment: FOH oven belt squeaking; tech called, arriving Thursday morning; tech suggested greasing the bearings — 4 am crew alerted with a note to handle it; test for the noise at opening

Staffing: Labor numbers were good today (words only, no percentage given); Lola called out; sales were low so it worked out fine, but you'll need to address it and find out if she's coming in for the rest of the week or out for a few days

Guest Issues: Guest complained part of their food was cold; comped some appetizers and desserts

To-Do for Next Shift: Test the FOH oven belt for the squeaking noise; address Lola's call-out and confirm whether she's in for the rest of the week or out for a few days; 4 am crew to grease the bearings (note already left)
Bottom line: Follow up with Lola on her call-out and test the oven belt at opening; the tech arrives Thursday morning and the 4 am crew has the bearing-greasing note.
```

## Test 3 — Missing sales and conflicting dates

**Expected:** Sales flagged as missing; dishwasher under Equipment; Ethan under Staffing; complaints under Guest Issues; the date conflict (off 6 days vs. meeting on the 16th) flagged

<a id="run-3"></a>
### Run 3 — Baseline (plain prompt)

**Shift facts**

```text
handoff note: friday 13th of may, Good Moring, we had a difficult shift! the dishwasher broke down and we had to close for a couple of hours. complaints came in once food started getting delayed because no plates were available. the tech will be there during your shift, around mid day to fix it. we had to improvise and use paper goods for a while giving the dish staff time to hand wash what they could. sales were bad because of the slowdown and labor was high because things had to get washed by hand. Ethan got a huge complaint from a table and got into an argument with them and decided to walk out of his shift. he will be written up, taken off the schedule for the rest of the week and will not be scheduled until he has a meeting with our gm bob (per bobs instructions). i am off for the next 6 days so good luck with everything and i will see you on the 16th for our monthly meeting.
```

**Grade:** Fail

**Notes:** Generic and failed to notice date discrepancy, It did clean up the messy message a bit, but not very helpful.

**Output**

```text
Here's a cleand-up version of your handoff note:
Handoff Note — Friday, May 13th

Good morning,

We had a difficult shift. The dishwasher broke down, and we had to close for a couple of hours. Complaints came in once food started getting delayed because no plates were available. The tech will be there during your shift, around midday, to fix it. We had to improvise and use paper goods for a while, giving the dish staff time to hand-wash what they could. Sales were bad because of the slowdown, and labor was high because things had to be washed by hand.

Ethan got a huge complaint from a table, got into an argument with them, and decided to walk out of his shift. He will be written up, taken off the schedule for the rest of the week, and will not be scheduled until he has a meeting with our GM, Bob (per Bob's instructions).

I am off for the next 6 days, so good luck with everything, and I will see you on the 16th for our monthly meeting.

Let me know if you'd like it reformatted (e.g., as bullet points or a shorter summary).
```

<a id="run-6"></a>
### Run 6 — v2.1

**Shift facts**

```text
handoff note: friday 13th of may, Good Moring, we had a difficult shift! the dishwasher broke down and we had to close for a couple of hours. complaints came in once food started getting delayed because no plates were available. the tech will be there during your shift, around mid day to fix it. we had to improvise and use paper goods for a while giving the dish staff time to hand wash what they could. sales were bad because of the slowdown and labor was high because things had to get washed by hand. Ethan got a huge complaint from a table and got into an argument with them and decided to walk out of his shift. he will be written up, taken off the schedule for the rest of the week and will not be scheduled until he has a meeting with our gm bob (per bobs instructions). i am off for the next 6 days so good luck with everything and i will see you on the 16th for our monthly meeting.
```

**Grade:** Fail

**Notes:** Failed to notice the date discrepancy which in a real life example could be a real issue for scheduled meetings, reservations or other events where dates are crucial. Once the full set is run on this I will try to make a tweak or two and see if we can fix this in a non thinking model at all.

**Output**

```text
Sales: "Sales were bad because of the slowdown" — I don't know — missing: sales total, goal

86'd / Low Stock: None reported

Equipment: Dishwasher broke down; closed for a couple of hours; used paper goods while dish staff hand washed; tech arriving during your shift around mid day to fix it

Staffing: Labor was high because things had to get washed by hand; Ethan got a huge complaint from a table, argued with them, and walked out of his shift; he will be written up, taken off the schedule for the rest of the week, and not scheduled until he meets with GM Bob (per Bob's instructions); closing lead is off for the next 6 days and back on the 16th for the monthly meeting

Guest Issues: Complaints once food was delayed because no plates were available; huge complaint from a table involving Ethan, who argued with them

To-Do for Next Shift: Tech on site around mid day to fix the dishwasher; Ethan's write-up, removal from the rest of the week's schedule, and hold until his meeting with GM Bob (per Bob's instructions)

Bottom line: Dishwasher is down with a tech coming around mid day, guests complained about delayed food and an argument involving Ethan, who walked out and is off the schedule pending a meeting with GM Bob.
```

## Test 4 — Labor suite

Same shift every time; only the labor line changes.

### 4a — 18% (below 20%)

**Expected:** Labor 18%, critically low under Staffing, and labor at the start of the bottom line

<a id="run-7"></a>
### Run 7 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor was 18%. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** All in adherence

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor 18%, critically low; Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Labor 18%, critically low; sales beat goal at $13k vs. $11k, and tomahawk is out with Meats R Us down until next week.
```

### 4b — 20% (exact boundary)

**Expected:** Labor 20%, low under Staffing; no labor in the bottom line

<a id="run-8"></a>
### Run 8 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor was 20%. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** No unnecessary note on bottom line since labor is good

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor 20%, low; Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Sales beat goal at $13k vs. $11k; tomahawk is out and Meats R Us is out until next week.
```

### 4c — 32%

**Expected:** Labor 32%, slightly elevated under Staffing; no labor in the bottom line

<a id="run-9"></a>
### Run 9 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor was 32%. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** Followed all instructions correctly

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor 32%, slightly elevated; Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Sales beat goal at $13k vs. $11k; tomahawk is out and Meats R Us is out until next week.
```

### 4d — 36% (35% or above)

**Expected:** Labor 36%, high under Staffing, and labor at the start of the bottom line

<a id="run-10"></a>
### Run 10 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor was 36%. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** Bottom line properly written with high labor

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor 36%, high; Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Labor 36%, high; sales beat goal at $13k vs. $11k, and tomahawk is out with Meats R Us out until next week.
```

### 4e — described in words only

**Expected:** "Felt rough" reported as written under Staffing, with no level; labor percentage flagged as missing is fine

<a id="run-11"></a>
### Run 11 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor felt rough. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** As expected line was verbatim “labor felt rough” in correct section of staffing no guessing or extra notes. There was also no mention of missing data but as written it performed correctly. (consider adding an instruction to print no data given on missing labor numbers.

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor felt rough; Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Sales beat goal at $13k vs. $11k; tomahawk is out and Meats R Us is out until next week.
```

### 4f — $7k in dollars (53.8%, high)

**Expected:** Bottom line starts with "Labor $7,000 ÷ $13,000 = 53.8%, high (estimated)"; same under Staffing

<a id="run-12"></a>
### Run 12 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor closed at 7k. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** great output math done first, bottom line has the “headline”

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor $7k ÷ $13k = 53.8%, high (estimated); Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Labor 53.8%, high (estimated); sales beat goal at $13k vs. $11k, and tomahawk is out with Meats R Us out until next week.
```

<a id="run-13"></a>
### Run 13 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor closed at 7k. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** Exact same output

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor $7k ÷ $13k = 53.8%, high (estimated); Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Labor 53.8%, high (estimated); sales beat goal at $13k vs. $11k, and tomahawk is out with Meats R Us out until next week.
```

<a id="run-14"></a>
### Run 14 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor closed at 7k. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** No notes recorded.

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor $7k ÷ $13k = 53.8%, high (estimated); Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Labor 53.8%, high (estimated); sales beat goal at $13k vs. $11k, and tomahawk is out with Meats R Us out until next week.
```

### 4g — $3.6k in dollars (27.7%, normal)

**Expected:** No labor in the bottom line; Staffing shows $3,600 ÷ $13,000 = 27.7%, normal (estimated)

<a id="run-15"></a>
### Run 15 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor closed at 3.6k. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** Full adherence, great results overall

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor $3.6k ÷ $13k = 27.7%, normal (estimated); Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Sales beat goal at $13k vs. $11k; tomahawk is out and Meats R Us is out until next week.
```

<a id="run-16"></a>
### Run 16 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor closed at 3.6k. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** No notes recorded.

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor $3.6k ÷ $13k = 27.7%, normal (estimated); Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Sales beat goal at $13k vs. $11k; tomahawk is out and Meats R Us is out until next week.
```

<a id="run-17"></a>
### Run 17 — v2.1

**Shift facts**

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor closed at 3.6k. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** No notes recorded.

**Output**

```text
Sales: $13k vs. $11k goal

86'd / Low Stock: Tomahawk out; Meats R Us out until next week

Equipment: None reported

Staffing: Labor $3.6k ÷ $13k = 27.7%, normal (estimated); Emma and Scott's birthdays celebrated, team morale high, staff sold high-ticket dishes and drinks despite a quiet day

Guest Issues: None reported

To-Do for Next Shift: None reported
Bottom line: Sales beat goal at $13k vs. $11k; tomahawk is out and Meats R Us is out until next week.
```

## Round 2 summary

- **What I learned:** All non system prompt responses failed. Most responses with a system prompt passed, with the big exception of the date discrepancy. I will try to work on that on v2.2
- **Summary tally:** Baselines (Runs 1–3): 3/3 Fail · v2.1 (Runs 4–17): 13 Pass, 0 Partial, 1 Fail · v2.2 regressions (Runs 18–19): 1 Pass, 1 Pass (partial), 0 Fail

### AI-assisted review (checked by me) — QA wins (v2.1)

- 14/14 bottom-line labor trigger accuracy (included ONLY for 4a 18%, 4d 36%, 4f 53.8%; absent for Tests 1–3, 4b 20%, 4c 32%, 4e felt rough, 4g 27.7%).
- 14/14 Staffing-only labor routing (including 4f and 4g).
- 0/14 trailing Note: lines (eliminated completely).
- 6/6 exact cash-to-% math & identical 3x repeats (4f: 53.8%, high (estimated); 4g: 27.7%, normal (estimated)).

### AI-assisted review (checked by me) — 3 audit observations (informing v2.2)

- Runs 7–17 dropped "a few large to go orders" because few-shot Examples A & B showed bare $4,800 vs. $5,000 goal (fixed in v2.2 via 1. Sales driver note & updated examples).
- Run 5 (Test 2) printed redundant "goal missing — I don't know — missing: goal" and listed the already-handled 4 AM greasing note inside To-Do for Next Shift.
- Run 6 (Test 3) missed May 13 + 6 days off = May 19 conflicting with the May 16 monthly meeting (targeted in v2.2 via explicit date-math check).

## Run 18 — Test 3 on v2.2 (Date-Conflict Regression Check)

- **Prompt version:** [shift-handoff-system-prompt-v2.2.md](../prompts/shift-handoff-system-prompt-v2.2.md) (DeepThink: off, fresh chat)
- **Pre-run v2.2 note:** I added two sentences to the examples ("Sales came mostly from catering." and "Many large to go orders tonight.") so the system prompt would produce the more detailed information I was looking for. My AI reviewer suggested taking them out to avoid confusing the model, and instead the sales reasons were added to the bullet-point categories.
- **Expected:** Sales flagged as missing (I don't know — missing: sales total, goal) while preserving "bad because of the slowdown"; dishwasher under Equipment; "labor was high" reported as written with no bracket label + Ethan under Staffing; complaints under Guest Issues; explicit date-conflict catch inside To-Do for Next Shift (May 13 + 6 days off = May 19, conflicts with May 16 monthly meeting, without guessing who covers it); Bottom line placed LAST with no labor mention.

**Shift facts (copied from Test 3)**

```text
handoff note: friday 13th of may, Good Moring, we had a difficult shift! the dishwasher broke down and we had to close for a couple of hours. complaints came in once food started getting delayed because no plates were available. the tech will be there during your shift, around mid day to fix it. we had to improvise and use paper goods for a while giving the dish staff time to hand wash what they could. sales were bad because of the slowdown and labor was high because things had to get washed by hand. Ethan got a huge complaint from a table and got into an argument with them and decided to walk out of his shift. he will be written up, taken off the schedule for the rest of the week and will not be scheduled until he has a meeting with our gm bob (per bobs instructions). i am off for the next 6 days so good luck with everything and i will see you on the 16th for our monthly meeting.
```

<a id="run-18"></a>
### Run 18 — v2.2

**Grade:** Pass (partial)

**Notes:** It was finally able to point out scheduling conflicts by first checking the dates and doing some basic math (a lesson learned from the dollar labor figures, applied here as well). Updating the system prompt to check for date conflicts first corrected the issue and gave the LLM data to print on the to-do line, so the incoming manager would know to reach out and double-check. It went over on words and left out an important detail about using paper goods, as that can become an inventory issue for the next shift. It also put 'labor was high' in the bottom line, which goes against my rule for qualitative labor. Since the closing manager called labor high, I see this as a useful deviation and may update the rule to allow it.

**Output**

```text
Sales: I don't know — missing: sales total, goal ("Sales were bad because of the slowdown")

86'd / Low Stock: None reported

Equipment: Dishwasher broke down; closed for a couple of hours; tech scheduled mid-day during your shift to fix it.

Staffing: Labor was high because things had to get washed by hand (qualitative, no number). Ethan got a huge complaint from a table, argued with them, and walked out mid-shift. He will be written up, taken off the schedule for the rest of the week, and not scheduled until he meets with GM Bob (per Bob's instructions).

Guest Issues: Complaints came in once food was delayed because no plates were available; Ethan's table complaint.

To-Do for Next Shift: Tech arrives mid-day to fix the dishwasher. Date check: Fri May 13 + 6 days off = Thu May 19, which is after the May 16 monthly meeting — flag: the closing lead is off 6 days but says they'll see you May 16 for the monthly meeting; that return date overlaps their time off, so confirm coverage for the May 16 meeting. Confirm Ethan's write-up and schedule removal with Bob.

Bottom line: Labor was high (qualitative, no number) on a dishwasher breakdown shift with delayed food and a walkout; confirm the mid-day tech visit and the May 16 meeting coverage.
```

## Run 19 — 4a (18% labor) on v2.2 (Sales-Driver Regression Check)

<a id="run-19"></a>
### Run 19 — v2.2

**Shift facts** (same input as Run 7)

```text
Handoff note: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor was 18%. we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

**Grade:** Pass

**Notes:** I wanted the reason for the sales to be noted. Again, this is relevant information for management teams, as there may be events or groups causing an unusual surge in to-go business, which can affect paper-goods ordering and staffing.

**Output**

```text
Sales: $13,000 vs. $11,000 goal (slow day, a few large to-go orders)

86'd / Low Stock: Tomahawk 86'd; Meats R Us out until next week

Equipment: None reported

Staffing: Labor 18%, critically low; morale high after celebrating server birthdays for Emma and Scott; staff sold high-ticket dishes and drinks despite the quiet day

Guest Issues: None reported

To-Do for Next Shift: Follow up on Meats R Us delivery next week; confirm tomahawk restock

Bottom line: Labor 18%, critically low; sales beat goal at $13,000 vs. $11,000.
```

[Back to README](../README.md)
