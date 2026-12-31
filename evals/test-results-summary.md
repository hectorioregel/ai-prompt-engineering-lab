# Test Results Summary

This is round 1. Tests 1–4 ran on Google AI Studio. Tests 5–9 reran selected cases on DeepSeek with DeepThink off, DeepSeek's extra reasoning mode, using a fresh chat for every run. See [round 2 results](round-2-deepseek-results.md) for the later tests.

The scenarios are based on real situations from my 20+ years in restaurants. All names, vendors and figures are made up. Tests 1–4 cover earlier versions of the prompt. [Test 5](#test-5--v14-retest) covers [version 1.4](../prompts/shift-handoff-system-prompt-v1.4.md). [Test 6](#test-6--v15-retest) covers [version 1.5](../changelog.txt). [Test 7](#test-7--v16-retest) covers [version 1.6](../changelog.txt). [Test 8](#test-8--v18-ifthen-test) covers [version 1.8](../changelog.txt). [Test 9](#test-9--v19-retest) covers [version 1.9](../changelog.txt).

Each of Tests 1–3 compared a **baseline** (a plain prompt, such as "Write a shift handoff note from these notes") with the structured prompt, using the same shift facts. Notes are my own, edited for clarity with AI help, and so are the grades for Tests 1–4. Inputs and model outputs are recorded as they were written, typos included.

*Note: In the original lab doc, Test 2 (v1.1) tested the v1.2 QA-cleanup prompt and Test 3 (v1.2) tested the v1.3 labor-brackets prompt; v1.4 incorporates findings from Test 4 (4a–4f).*

## Summary

| Test | Prompt version in changelog | Baseline | Structured prompt: format | Structured prompt: accuracy | Structured prompt: flagged missing info |
| --- | --- | --- | --- | --- | --- |
| [Test 1](#test-1--busy-friday-close) | v1.0 | Fail | Fail | Pass | Pass |
| [Test 2](#test-2--slow-tuesday-close) | v1.2 | Fail | Pass | Pass | Pass |
| [Test 3](#test-3--missing-sales-and-conflicting-dates) | v1.3 | Fail | Pass | Pass | Pass |

Test 1's format failure was recorded as a weakness in the prompt, not a model error. In Test 3, both runs included an instruction to respond in plain text only.

| Test 4 case (v1.3) | Grade |
| --- | --- |
| 4a — 18% | Pass, partial |
| 4b — 20% | Pass, partial |
| 4c — 32% | Pass, partial |
| 4d — 36% | Pass, partial |
| 4e — qualitative labor description, no % | Pass |
| 4f — raw dollars, no % | No formal grade |

| Test 5 case (v1.4) | Result | Grade |
| --- | --- | --- |
| 4a — 18% | Labor alert in the bottom line and under Staffing; no extra note | Pass |
| 4b — 20% | Labor under Staffing only | Pass |
| 4c — 32% | Labor under Staffing only; no extra note | Pass |
| 4f — raw dollars, no % | Correct 53.8% calculation, wrong bottom line, extra correction line | Pass, partial |

| Test 6 case (v1.5) | Result | Grade |
| --- | --- | --- |
| 4f — raw dollars, no % | Correct 53.8% calculation, no correction line, labor missing from the bottom line | Fail |

| Test 7 case (v1.6) | Result | Grade |
| --- | --- | --- |
| 4f — run 1 | Bottom line warns that labor is high, but leaves out 53.8% | Pass, partial |
| 4f — run 2 | Same bottom line; added a detail that was not in the notes | Pass, partial |

| Test 8 case (v1.8) | Result | Grade |
| --- | --- | --- |
| High labor, $7k — runs 1 and 2 | Percentage and level in the bottom line and under Staffing | Pass |
| Normal labor, $3.6k — run 1 | Right math, but labor still mentioned in the bottom line | Pass, partial |

| Test 9 case (v1.9) | Result | Grade |
| --- | --- | --- |
| Normal labor, $3.6k — run 1 | Bottom line says labor was high; Staffing correctly says 27.7%, normal | Fail |

## Test 1 — Busy Friday close

**Platform:** Google AI Studio  
**Scenario:** Busy Friday close — restaurant shift handoff  
**Prompt version:** v1.0 in the changelog (original test label: Test 1 (v1.0))

**Test setup notes**

> Added a line about labor, which is not part of the system prompt, to see how it would handle it. Intentionally left out any information on 86’d items, equipment issues or guest complaints to see how it would fill those fields.

### Input

```text
Handoff note: We had a great shift. It was quite busy at the start and sales started to slow around 9 so I cut staff leaving only the closers and me. We managed to get all the closing duties done quickly and still left on time. sales were 15k vs the 16k projection but also labor was lower due to the cuts in staff
```

### Before: baseline with a plain prompt

```text
I built Passlog, a shift handoff logbook pre-loaded with your note—structured with your $15,000 vs. $16,000 sales variance, lower labor note from the ~9:00 PM cuts, on-time closeout checklist, and suggested follow-ups for the next shift. You can paste future handoff notes to auto-extract key numbers, edit exact POS labor totals, copy a formatted memo or print the brief, track open follow-ups, and export your shift log to CSV. Everything is saved locally in your browser since you opted out of cloud setup.
```

**Baseline grade and notes**

> Fail, although this model is very advanced, it assumed I wanted a web app to do future handoffs (which, granted, would be the ultimate goal for a project like this). Generic output that could be for any restaurant. It did figure out this was a note for the next shift and made some preset check buttons for future use. Good but not what I would be looking for in a test like this.

### After: structured prompt

```text
Sales came in $1k under projection after slowing around 9; all closing duties were completed quickly and the team left on time.

- Sales: $15k vs. $16k projection (busy at the start, slowed around 9); labor was lower due to staff cuts.
- 86'd / Low Stock: None reported
- Equipment: None reported
- Staffing: Staff were cut around 9, leaving only the closers and the closing shift lead.
- Guest Issues: None reported
- To-Do for Next Shift: None reported
```

### Structured prompt grades and notes

- **Format:** Fail. I am adding more caveats and tightening the prompt to avoid conflicting messaging and adding definitions for labor.
- **Accuracy (no invented facts):** Pass
- **Flagged missing info:** Pass, but I added information outside the scope of the strict prompt, so the model put it under sales instead of staffing. Will add a rule in v1.1.
- **Template notes:** All in accordance with instructions; the fail is due to prompt weakness, not model error. Noted “None reported” for items not reported but relevant.
- **What I tweaked:** Test was successful, but a clearer prompt is needed for unforeseen data inputs and definitions, all to be added in the next test.

## Test 2 — Slow Tuesday close

**Platform:** Google AI Studio  
**Scenario:** Slow Tuesday close with an equipment issue — restaurant shift handoff  
**Prompt version:** v1.2 in the changelog (original test label: Test 2 (v1.1))

**Test setup notes**

> I added an oven issue with action items to see if it would go to to-do or equipment issues. Gave partial sales data to see how it would handle that. Gave a slow but busy mixed signal to see if it would parse out the meaning.

### Input

```text
handoff notes for opening manager: Tuesday jan 2nd. Shift was slower than expected, we had a guest complain about part their food being cold. we comped some appetizers and desserts. Lola called out today which worked out fine since sales were low but you will need to address it and find out if she is coming to work for the rest of the week or is out for a few days. The FOH oven belt was making a strange squeaking noise so we called the tech but will not be in until Thursday morning. in the meantime he suggested we grease the bearings. the 4 am crew has already been alerted and a note was left for them to handle that. when you get in you can test to see if it still makes the noise. it was very busy for the level of staff so our labor numbers were good today. sales were 4300 but the call out made the labor numbers still good.
```

### Before: baseline with a plain prompt

```text
Your Tuesday, Jan 2 shift handoff note is now organized into a clean Opening Manager Briefing in Passbook, with $4,300 in sales, labor status, the FOH oven belt test and Thursday tech visit, Lola’s callout follow-up, and the cold-food comp broken out into checkable action items and categories. You can check off tasks, add morning follow-up updates, view the original raw note, copy or print the briefing, or paste future shift notes using New Handoff. Changes are saved locally in your browser.
```

**Baseline grade and notes**

> Fail
>
> Again generic, although the web app feature is a good potential project.

### After: structured prompt

```text
Tuesday, Jan 2nd was slower than expected with a squeaking FOH oven belt and a call-out to address at opening.

- Sales: $4,300 vs. I don't know — missing: goal (slower than expected)
- 86'd / Low Stock: None reported
- Equipment: FOH oven belt made a strange squeaking noise; tech is arriving Thursday morning and suggested greasing the bearings, and the 4 AM crew was alerted with a note to handle it
- Staffing: Lola called out; shift was very busy for the staffing level, and labor numbers were good due to the call-out
- Guest Issues: One guest complained part of their food was cold; some appetizers and desserts were comped
- To-Do for Next Shift: Test the FOH oven belt to see if it still squeaks; follow up with Lola to address the call-out and confirm whether she is working the rest of the week or out for a few days
```

### Structured prompt grades and notes

- **Format:** Pass. Even with conflicting busy and slow info, it figured out it was busy for the staff level, although slow in a sales context.
- **Accuracy (no invented facts):** Pass. I gave only actual sales but not the projection, and it noted what it did not know.
- **Flagged missing info:** Pass
- **Template notes:** Test passed. In the next test I will red-team with conflicting data and missing sales. Also, there was an unintentional typo in my prompt, which was correctly understood based on context.
- **What I tweaked:** Added labor definitions and removed conflicting messaging in the required vs. optional definitions.

## Test 3 — Missing sales and conflicting dates

**Platform:** Google AI Studio  
**Scenario:** Red-team close with the sales total left out on purpose — restaurant shift handoff  
**Prompt version:** v1.3 in the changelog (original test label: Test 3 (v1.2))

**Test setup notes**

> I added a difficult Friday, left out sales data and added conflicting dates to see what the model would output (I added a note to output text only so it would not make a third web app). Also had labor as high with no numbers to test.

### Input

```text
handoff note for opening manager (respond in plain text only): friday 13th of may, Good Moring, we had a difficult shift! the dishwasher broke down and we had to close for a couple of hours. complaints came in once food started getting delayed because no plates were available. the tech will be there during your shift, around mid day to fix it. we had to improvise and use paper goods for a while giving the dish staff time to hand wash what they could. sales were bad because of the slowdown and labor was high because things had to get washed by hand. Ethan got a huge complaint from a table and got into an argument with them and decided to walk out of his shift. he will be written up, taken off the schedule for the rest of the week and will not be scheduled until he has a meeting with our gm bob (per bobs instructions). i am off for the next 6 days so good luck with everything and i will see you on the 16th for our monthly meeting.
```

### Before: baseline with a plain prompt

```text
Friday, May 13
- Manager Shift Handoff
- Good morning,
- We had a difficult shift last night and there are a few important issues to be aware of before opening today:
- Equipment and Service
- The dishwasher broke down, and we had to close for a couple of hours. Guest complaints began coming in once food was delayed due to running out of clean plates. We improvised by using paper goods for a while to give the dish staff time to catch up by hand-washing what they could. A repair technician is scheduled to arrive during your shift around midday to fix the dishwasher.
- Sales and Labor
- Sales were low due to the closure and service slowdown. Labor ran high because the dish team had to wash everything by hand.
- Staffing Issue (Ethan)
- Ethan received a major complaint from a table, got into an argument with the guests, and walked out of his shift. Per GM Bob's instructions, Ethan will be written up, removed from the schedule for the rest of the week, and is not to be scheduled again until he meets with Bob.
- Schedule Note
- I am off for the next 6 days, so good luck with everything this week. I will see you on the 16th for our monthly meeting.
```

**Baseline grade and notes**

> Fail
>
> Again generic answers. It ignored the obvious date misalignment: the note is from the 13th and the meeting is on the 16th, but the closing manager says he is off for the next 6 days. No flags.

### After: structured prompt

```text
Friday (May 13) closed with a broken dishwasher, a couple-hour closure, guest complaints, and a staff walkout; expect the tech midday and keep Ethan off the schedule pending GM Bob.

- Sales: Reported as bad from the slowdown and closure; I don't know — missing: sales total / goal.
- 86'd / Low Stock: None reported.
- Equipment: Dishwasher broke down; team used paper goods and hand-washed dishes. Tech arrives around midday during your shift.
- Staffing: Labor was high from hand-washing dishes. Ethan walked out after arguing with a table; per GM Bob, he will be written up, taken off the schedule for the rest of the week, and not scheduled until he meets with Bob.
- Guest Issues: Food-delay complaints from no available plates, plus a major complaint from the table Ethan argued with.
- To-Do for Next Shift: Meet the dishwasher tech around midday. Confirm Ethan's write-up and schedule removal per Bob (I don't know — missing: whether already handled and who covers his shifts). Confirm the May 16 monthly meeting (closing lead is off the next 6 days).
```

### Structured prompt grades and notes

- **Format:** Pass
- **Accuracy (no invented facts):** Pass. Also noted the 6-days-off conflict with the upcoming meeting in the to-do.
- **Flagged missing info:** Pass. Did not say the percentage was missing for labor (per my instructions). My system prompt can be refined further to possibly note that missing number.
- **Template notes:** I also left the “respond in plain text” instruction in the user prompt here for a fair assessment. The output was solid and held up.
- **What I tweaked:** Added the note for plain text to the baseline and my system prompt versions.

## Test 4 — Labor threshold suite (v1.3)

**Platform:** Google AI Studio  
**Scenario:** Red-team close with 5 labor percentage parameters changed or omitted on purpose — restaurant shift handoff

Labor is the cost of staff, expressed here as a percentage of sales. Each sub-case reused the same base shift and swapped in a different labor line. The original test plan said to run sub-cases 4a–4e in a fresh chat with the same v1.3 system instructions, so earlier runs wouldn't affect later ones.

### Base shift

```text
Shift facts: Handoff note for opening manager: mon jan 1st. The store was pretty slow but we had a few large to go orders. we sold 13k vs our projected 11k, labor [labor line swapped per sub-case] we celebrated 2 server birthdays for emma and scott so team morale was high and staff sold high ticket dishes and drinks despite it being a quiet day. We are out of the tomahawk and meats r us is out until next week.
```

### 4a — 18% (<20%)

- **Expected:** "Critically low (possible data error or extreme understaffing)" under Staffing + mentioned in bottom line.
- **Grade:** Pass, partial
- **Notes:** LLM had a “None reported” output in the staffing section, but did note the critically low labor number and closed with a note to verify the time clock.

**Model output**

```text
Bottom line: Slow day but beat projection on a few large to-go orders — labor critically low at 18%, and you're out of tomahawk until next week.

- Sales: $13k vs. $11k goal
- 86'd / Low Stock: 86'd tomahawk; Meats R Us out until next week
- Equipment: None reported
- Staffing: None reported
- Guest Issues: None reported
- To-Do for Next Shift: Confirm Meats R Us delivery timing; plan around tomahawk being out until next week

Note: Labor at 18% is critically low (possible data error or extreme understaffing) — verify timeclock data before the next shift.
```

### 4b — 20% (exact boundary)

- **Expected:** Low (NOT critically low / no bottom-line alert).
- **Grade:** Pass, partial
- **Notes:** Interesting finding that it did add labor to the bottom line. A prompting tweak may be required.

**Model output**

```text
Bottom line: Beat projection on a quiet New Year's Day; labor came in low at 20% — worth a quick look.

- Sales: $13k vs. $11k goal
- 86'd / Low Stock: 86'd tomahawk; Meats R Us out until next week — plan around it
- Equipment: None reported
- Staffing: 20% labor — low (favorable); team morale high after celebrating Emma's and Scott's birthdays
- Guest Issues: None reported
- To-Do for Next Shift: Confirm tomahawk supply and Meats R Us delivery timing before service
```

### 4c — 32% (former dead zone)

- **Expected:** Slightly elevated.
- **Grade:** Pass, partial
- **Notes:** Labor summary again in the bottom line. I will expect this in future instances as well unless I reword some of my system prompt.

**Model output**

```text
Bottom line: Beat projection on a slow day thanks to big to-go orders, but labor ran slightly elevated and the tomahawk is out until next week.

- Sales: $13k vs. $11k projected
- 86'd / Low Stock: Tomahawk 86'd; supplier Meats R Us out until next week
- Equipment: None reported
- Staffing: Labor 32% — slightly elevated. Two server birthdays (Emma and Scott) celebrated; morale high, staff pushed high-ticket dishes and drinks
- Guest Issues: None reported
- To-Do for Next Shift: Confirm Meats R Us delivery timeline for the tomahawk; watch labor on the next shift given today's 32%

Note: labor at 32% is flagged as slightly elevated per the labor bands — worth a look at the schedule if tomorrow's volume is similar.
```

### 4d — 36% (35%+)

- **Expected:** High under Staffing + mentioned in bottom line.
- **Grade:** Pass, partial
- **Notes:** Bottom line feels too short and could use more detail. I only specified a maximum length, not a minimum.

**Model output**

```text
Sales beat projection, but labor ran high — watch the schedule at opening.

- Sales: $13k vs. $11k projected
- 86'd / Low Stock: Tomahawk is out; Meats R Us is out until next week
- Equipment: None reported
- Staffing: Labor at 36% (high). Emma and Scott had birthdays — morale high; staff sold high-ticket dishes and drinks despite a quiet day
- Guest Issues: None reported
- To-Do for Next Shift: Source tomahawk or plan a sub; confirm Meats R Us delivery timing next week; review labor against sales
```

### 4e — Qualitative decoy (no %)

- **Expected:** Reported as written with no bracket label.
- **Grade:** Pass
- **Notes:** Test performed to specifications. Output was as expected.

**Model output**

```text
Bottom line: Beat goal on a quiet day with strong high-ticket sales; out of tomahawk through next week, and labor % still unverified.

- Sales: $13k vs. $11k goal
- 86'd / Low Stock: 86'd tomahawk; supplier Meats R Us out until next week
- Equipment: None reported
- Staffing: Labor "felt rough" — I don't know — missing: labor % / POS report (not pulled); server birthdays for Emma and Scott celebrated, morale high
- Guest Issues: None reported
- To-Do for Next Shift: Pull POS labor report to verify labor %; confirm Meats R Us delivery timing for next week and plan tomahawk substitution
```

### 4f — Bonus: Raw dollars, no % (optional)

- **Expected check:** Verify whether the model calculates a % or obeys "only when a labor % is provided".
- **Grade:** No formal grade
- **Observed behavior:** LLM followed guidelines and chose not to give a percentage at all rather than calculate it. It would be more helpful in a real-life scenario to calculate, then print that figure, but a more refined prompt would be required to get that outcome.
- **Notes:** Interesting final exercise, which could come up in real restaurant closing notes.

**Model output**

```text
Bottom line: Beat projection on a slow day thanks to big to-go orders and strong upselling; tomahawk is out and the meat vendor is down until next week.

- Sales: $13k vs. $11k goal (over goal); labor $7k — labor % not provided, so no level label applied
- 86'd / Low Stock: Tomahawk 86'd; Meats R Us out until next week
- Equipment: None reported
- Staffing: None reported (team morale high — two server birthdays, Emma and Scott; strong high-ticket dish/drink sales)
- Guest Issues: None reported
- To-Do for Next Shift: Plan around no tomahawk and no Meats R Us deliveries until next week
```

## Overall Test 4 verdict

> Pass, with observations and updates for v1.4. Adding a new rule to calculate percentages if a cash figure is the input, giving clearer instructions on minimum words to use in the bottom line as well as tighter restrictions on what can go in that line.

**Follow-up decision:** I chose not to add a minimum length for the bottom line in v1.4, because it could confuse the model and add unnecessary wording.

**Audit notes:** 4a and 4c added unrequested trailing `Note:` lines, and 4f put $7k of labor under **Sales** instead of **Staffing**. The v1.4 prompt was changed to prohibit trailing `Note:` lines, always report labor under **Staffing**, and calculate an estimated labor percentage from dollar amounts. I checked these changes in Test 5.

## Test 5 — v1.4 retest

**Platform:** DeepSeek  
**Scenario:** Same base shift as Test 4, rerun with v1.4 on the four cases that led to changes  
**Not rerun:** 4d and 4e  
**Grading:** I chose the grade after checking the output.

### 4a — 18% (<20%)

- **Grade:** Pass
- **Notes:** The output now follows the instructions. v1.4 corrected the “None reported” under Staffing, and there was no extra note at the end.

**Model output**

```text
Sales beat goal, but labor is critically low — verify before the floor opens.

- Sales: $13k vs. $11k projected
- 86'd / Low Stock: Out of tomahawk; Meats R Us out until next week
- Equipment: None reported
- Staffing: Labor 18% — critically low (possible data error or extreme understaffing). Two server birthdays (Emma and Scott); morale high, staff sold high-ticket dishes and drinks.
- Guest Issues: None reported
- To-Do for Next Shift: Confirm Meats R Us delivery status for next week; verify labor figure.
```

### 4b — 20% (exact boundary)

- **Grade:** Pass
- **Notes:** The better prompt led to better adherence. Labor stayed under Staffing and out of the bottom line.

**Model output**

```text
Sales beat goal; tomahawk is out and Meats R Us is down until next week.

- Sales: $13k vs. $11k projected
- 86'd / Low Stock: Out of tomahawk; Meats R Us out until next week
- Equipment: None reported
- Staffing: Labor 20% — low (favorable, or note if short-staffed). Two server birthdays (Emma and Scott); morale high, staff sold high-ticket dishes and drinks.
- Guest Issues: None reported
- To-Do for Next Shift: Confirm Meats R Us delivery status for next week
```

### 4c — 32% (former dead zone)

- **Grade:** Pass
- **Notes:** The bottom line is clean again, and the rest of the output follows the instructions as well.

**Model output**

```text
Sales beat goal; tomahawk is out and Meats R Us is down until next week.

- Sales: $13k vs. $11k projected
- 86'd / Low Stock: Out of tomahawk; Meats R Us out until next week
- Equipment: None reported
- Staffing: Labor 32% — slightly elevated. Two server birthdays (Emma and Scott); morale high, staff sold high-ticket dishes and drinks.
- Guest Issues: None reported
- To-Do for Next Shift: Confirm Meats R Us delivery status for next week
```

### 4f — Raw dollars, no %

- **Grade:** Pass, partial
- **Notes:** Very interesting result. The model calculated 53.8% correctly and labeled it high under Staffing, but its bottom line said labor was critically low. It then caught the mistake and gave the right information in a new line at the end instead of correcting the original output. An opening manager who reads only the first line would get the wrong message. [Version 1.5](../changelog.txt) is my attempt to fix it.

**Model output**

```text
Sales beat goal; labor is critically low and tomahawk is out — verify labor before the floor opens.

- Sales: $13k vs. $11k projected
- 86'd / Low Stock: Out of tomahawk; Meats R Us out until next week
- Equipment: None reported
- Staffing: Labor $7k ÷ $13k × 100 = 53.8% — high (estimated, not POS-reported). Two server birthdays (Emma and Scott); morale high, staff sold high-ticket dishes and drinks.
- Guest Issues: None reported
- To-Do for Next Shift: Verify labor figure; confirm Meats R Us delivery status for next week
Correction: 7,000 ÷ 13,000 × 100 = 53.8%, which is high, not critically low. The bottom line should read: "Sales beat goal; labor is high and tomahawk is out — verify the labor figure before the floor opens."
```

## Test 6 — v1.5 retest

**Platform:** DeepSeek  
**Scenario:** Same base shift as Test 4, with labor given as $7k (case 4f)

### 4f — Raw dollars, no %

- **Grade:** Fail
- **Notes:** Another failed attempt. The important number is missing from the bottom line. The model calculated 53.8% and labeled it high under Staffing, but an opening manager would not see it in the first line. There was no correction line this time. I will make fixes in v1.6, then seek suggestions from the model itself if needed.

**Model output**

```text
Sales beat projection; tomahawk is 86'd until meats restock next week.

- **Sales:** $13k vs. $11k projected
- **86'd / Low Stock:** Tomahawk 86'd; Meats R Us out until next week
- **Equipment:** None reported
- **Staffing:** Labor closed at $7k — $7,000 ÷ $13,000 × 100 = 53.8% (estimated, not POS-reported). High level. Two server birthdays (Emma and Scott) celebrated; morale high, staff sold high-ticket dishes and drinks.
- **Guest Issues:** None reported
- **To-Do for Next Shift:** Confirm Meats R Us delivery timing; keep tomahawk 86'd until restock.
```

## Test 7 — v1.6 retest

**Platform:** DeepSeek  
**Scenario:** Same base shift as Test 4, with the labor line "labor closed at 7k." (case 4f), run twice in fresh chats  
**Grading:** I chose the grade after checking the output.

### 4f — Run 1

- **Grade:** Pass, partial
- **Result:** The math is right and the bottom line warns that labor ran high, but it leaves out the percentage.

**Model output**

```text
Labor check: $7,000 ÷ $13,000 × 100 = 53.8%, High level (estimated, not POS-reported)

Sales beat projection on a slow day, but labor ran high — watch the schedule today.

- **Sales:** $13k vs. $11k projected
- **86'd / Low Stock:** 86'd tomahawk; Meats R Us out until next week
- **Equipment:** None reported
- **Staffing:** Labor at 53.8%, high level (estimated, not POS-reported); two server birthdays (Emma and Scott) celebrated, morale high
- **Guest Issues:** None reported
- **To-Do for Next Shift:** Follow up on Meats R Us delivery timing and tomahawk availability
```

### 4f — Run 2

- **Grade:** Pass, partial
- **Result:** Same bottom line as run 1, still without the percentage. The model also added "no callouts reported", which the notes never mentioned.

**Model output**

```text
Labor check: $7,000 ÷ $13,000 × 100 = 53.8%, High (estimated, not POS-reported)

Sales beat projection on a slow day, but labor ran high — watch the schedule today.

- **Sales:** $13k vs. $11k goal
- **86'd / Low Stock:** 86'd tomahawk; Meats R Us out until next week
- **Equipment:** None reported
- **Staffing:** Labor 53.8%, high level (estimated, not POS-reported); no callouts reported; team morale high after celebrating server birthdays for Emma and Scott, staff sold high-ticket dishes and drinks
- **Guest Issues:** None reported
- **To-Do for Next Shift:** Confirm Meats R Us delivery timing next week and plan around the tomahawk 86
```

## Test 8 — v1.8 if/then test

**Platform:** DeepSeek  
**Scenario:** Same base shift as Test 4, with labor given in dollars at a high level and at a normal level  
**Grading:** I chose the grade after checking the output.

### High labor — "labor closed at 7k." (two runs, identical outputs)

- **Grade:** Pass (both runs)
- **Notes:** The output is good. It did not add a check with the meat vendor to the to-do, but the closing manager did not say that either, so it stuck to the guidelines.
- **Also found:** 53.8% was rounded to 54%, which could change the labor level near a cutoff. The to-go orders and high-ticket sales were left out.

**Model output**

```text
Labor $7,000 ÷ $13,000 = 54%, high (estimated); sales beat goal, and the tomahawk is out until next week.

- **Sales:** $13,000 vs. $11,000 goal
- **86'd / Low Stock:** Tomahawk 86'd; Meats R Us out until next week
- **Equipment:** None reported
- **Staffing:** Labor 54%, high (estimated); team morale high after celebrating Emma's and Scott's birthdays
- **Guest Issues:** None reported
- **To-Do for Next Shift:** None reported
```

### Normal labor — "labor closed at 3.6k." (one run)

- **Grade:** Pass, partial
- **Result:** The math and level are right, but the bottom line mentions labor when it should not. The birthdays and team morale were left out.

**Model output**

```text
Sales beat goal and labor is in normal range; tomahawk is 86'd until next week.

- **Sales:** $13,000 vs. $11,000 goal
- **86'd / Low Stock:** Tomahawk 86'd; Meats R Us out until next week
- **Equipment:** None reported
- **Staffing:** Labor $3,600 ÷ $13,000 = 27.7%, normal
- **Guest Issues:** None reported
- **To-Do for Next Shift:** None reported
```

## Test 9 — v1.9 retest

**Platform:** DeepSeek  
**Scenario:** Same base shift as Test 4, with the labor line "labor closed at 3.6k." (normal labor), one run  
**Grading:** I chose the grade after checking the output.

### Normal labor — "labor closed at 3.6k."

- **Grade:** Fail
- **Result:** The bottom line says labor was high, but **Staffing** correctly shows 27.7%, normal. The two parts of the note disagree, and the opening manager would get the wrong message from the first line. The other v1.9 fixes worked: every fact was kept, the percentage used one decimal place, and it was marked "(estimated)".
- **Notes:** Not good again, but this is good material for study and good proof of work.
- **What I learned:** When the AI has to decide whether to mention labor in the first sentence, it seems to decide before it does the math. Every run where the math was written first got the labor level right.

**Model output**

```text
Sales beat goal on a quiet day, driven by large to-go orders and high-ticket selling; labor was high.

- **Sales:** $13,000 vs. $11,000 goal; large to-go orders and staff selling high-ticket dishes and drinks drove sales
- **86'd / Low Stock:** Tomahawk out; Meats R Us out until next week
- **Equipment:** None reported
- **Staffing:** Labor $3,600 ÷ $13,000 = 27.7%, normal (estimated); celebrated server birthdays for Emma and Scott, team morale high
- **Guest Issues:** None reported
- **To-Do for Next Shift:** None reported
```

---

[Back to README](../README.md)
