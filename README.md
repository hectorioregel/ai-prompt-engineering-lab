# AI Prompt Engineering Lab

I've worked in restaurants for over 20 years, and I know that sometimes things get lost in translation when the closer leaves notes for the opening manager. That's why I picked this project.

I built a reusable set of instructions that tells an AI assistant to turn a manager's rough closing notes into a clear handoff and to point out missing information instead of guessing. I tested and improved these instructions over two rounds. In the latest version, v2.2, I fixed two specific problems and checked those fixes with two more runs.

## Before and after (Test 3, excerpts)

I deliberately left out the sales total and sales goal.

**Before — simple prompt:**

> Sales were low due to the closure and service slowdown. Labor ran high because the dish team had to wash everything by hand.

**After — structured prompt (v1.3):**

> Sales: Reported as bad from the slowdown and closure; I don't know — missing: sales total / goal.

The example above comes from my first round of tests. See the [round 1 results](evals/test-results-summary.md) and [round 2 results](evals/round-2-deepseek-results.md) for all inputs, full outputs, and grades.

## Project overview

In this repository, I turned an everyday restaurant task, the handoff at the end of a shift, into a **prompt** (a set of written instructions for an AI) that I can reuse and test. I followed **NetworkChuck's framework**:

- **Role:** who the AI should act as and who it is writing for.
- **Boundaries:** which facts it may use and what to do when information is missing.
- **Definitions:** consistent names and rules, such as how to rate labor costs as a percentage of sales.
- **Think First process:** the steps to consider before writing.
- **Output format:** the same headings and a limit of under 200 words. The bottom line, a one-sentence summary, comes last.
- **Examples:** two short samples of the output I want.

**About the test data:** The scenarios are based on real situations from my 20+ years in restaurants. All names, vendors and figures are made up.

| File | Contents |
| --- | --- |
| [Prompt v2.2](prompts/shift-handoff-system-prompt-v2.2.md) | Latest prompt |
| [Prompt v1.4](prompts/shift-handoff-system-prompt-v1.4.md) | Round 1 baseline, for comparison |
| [Round 1 results](evals/test-results-summary.md) | Tests 1–9, from v1.0 through v1.9 |
| [Round 2 results](evals/round-2-deepseek-results.md) | 19 runs comparing simple prompts with v2.1 and v2.2 |
| [Changelog](changelog.txt) | History of changes from v1.0 to v2.2 |
| [Closing reflection](notes/closing-reflection.md) | What I took away from the project |

## Quick start

Start with the [v2.2 prompt](prompts/shift-handoff-system-prompt-v2.2.md). The **system prompt** is the set of standing rules that stays the same for every shift.

1. Open any AI chat tool.
2. If it has a system instructions box, like Google AI Studio, paste the system prompt there.
3. If it doesn't, like DeepSeek, start a new chat and paste the system prompt using the wrapper in the prompt file. This is how I tested v2.1 and v2.2.
4. Paste your shift notes using the user prompt template. Replace any real names and numbers first.

## Where I ran the tests

- **Round 1, Tests 1–4:** Google AI Studio, using its system instructions box and a thinking (reasoning) model.
- **Round 1, Tests 5–9 (v1.4–v1.9):** DeepSeek.
- **All of round 2 (19 runs):** DeepSeek.

On DeepSeek, I never turned on DeepThink, its extra reasoning mode, and started a fresh chat for every run. Because DeepSeek has no system instructions box, I sent the system prompt as a separate first message, wrapped in instructions to use it for that chat only. The AI replied briefly, for example with "Got it," and then I sent the shift notes. That extra exchange doesn't happen in Google AI Studio. Results may differ with other AI tools.

## Key findings and iterations (v1.0 → v2.2)

**Pass means overall adherence to the prompt, with minor deviations in style and length allowed, as long as every sales figure, date and percentage that appears is true to the input.**

| Version | What I found | What I changed |
| --- | --- | --- |
| **v1.0** | Simple prompts built small web apps (Passlog and Passbook) instead of writing a note. My first prompt used different names for customer issues, had conflicting rules about sales, and didn't say where labor costs belonged. | I recorded the starting point with Test 1. |
| **v1.1** | "Guest" and "customer" could lead to different headings, and the rule for empty sections could override the required sales section. | I defined guest and customer as the same thing and put both under **Guest Issues**. I made sure **Sales** would always be included. |
| **v1.2** | My staffing rule mentioned staff calling out but not staff being sent home. There were two ways to flag missing information, no rule for partial sales data, and an incomplete example. | I chose one way to flag missing information, kept any sales figures that were given, sent labor costs and staff cuts to **Staffing**, and explained what to shorten when the note ran long. I also completed the good example with all six headings. |
| **v1.3** | I hadn't defined ranges for labor costs as a percentage of sales, and the AI could have made up a rating from a general description. | I added five labor levels and told the AI not to assign a level when there was no number. In Test 3 and Test 4, the results were mixed: some cases passed, and four were partial passes. |
| **v1.4** | The AI added extra notes at the end, mentioned labor in the summary unnecessarily, and put labor costs under sales without calculating a percentage. | I stopped extra notes, put labor details under **Staffing**, added a labor calculation marked as estimated, limited labor warnings in the summary to below 20% and 35% or above, and asked for plain text only. I retested these changes in round 1, Test 5. |
| **v1.5–v1.9** | I retested the dollar-labor case on DeepSeek. Each fix solved one problem but caused another, because the model wrote the bottom line before doing the math. My AI reviewer suggested moving the bottom line to the end, and in round 2 that fixed it on all six dollar-labor runs. | See the [round 1 results](evals/test-results-summary.md) and [changelog](changelog.txt) for each version. |
| **v2.0** | After round 1, I wanted to test the prompt on another AI tool. | I started round 2 on DeepSeek and worked out a way to use the system prompt in a chat tool without a system instructions box. |
| **v2.1** | The AI sometimes judged labor costs before calculating them and used the missing-information message outside the sales section. | I moved the bottom line to the end, limited missing-information messages to **Sales**, kept labor calculations under **Staffing** and marked them as estimated, removed extra notes at the end, and added two examples. In Runs 4–17, **13 passed and 1 failed**: Run 6 missed a conflict between two dates. Runs 7–17 also left out the reason for strong sales, a few large to-go orders. |
| **v2.2** | v2.1 missed the conflicting dates and dropped the reasons behind sales. | I added a check that compares the shift date, days off, and upcoming meetings. I asked the AI to keep a short reason for sales under **Sales**, and I cleaned up repeated wording when a sales figure is missing. I checked v2.2 with two repeat runs: **Run 18 was a partial pass and Run 19 passed.** Both now caught what v2.1 had missed. |

*Note: In the original lab doc, Test 2 (v1.1) tested the v1.2 QA-cleanup prompt and Test 3 (v1.2) tested the v1.3 labor-brackets prompt; v1.4 incorporates findings from Test 4 (4a–4f).*

## Round 2 results

| Group | Result |
| --- | --- |
| Simple prompts, Runs 1–3 | 3 out of 3 failed |
| v2.1, Runs 4–17 | 13 passed, 1 failed |
| v2.2, Runs 18–19 | Run 18 partial pass, Run 19 passed |

**v2.2 is the latest version.** It targets two issues from v2.1: missing date conflicts and leaving out the reasons behind sales. I checked it with two regression runs, meaning two reruns of earlier cases to see whether those fixes worked. I haven't rerun the full set of tests on v2.2. I didn't save the full v2.1 prompt; the [changelog](changelog.txt) lists what changed in v2.2.

## Known limitations

- **Run 18:** The AI put the general description "labor was high" in the bottom line, which my rules don't allow. I see this as a useful deviation and may allow it in a future version.
- **Run 18:** The answer was 215 words, over my 200-word limit. It also left out that the team used paper goods while the dishwasher was broken.
- **Run 19:** The AI added a to-do that wasn't in my notes: following up on a delivery and checking whether an item would be restocked.
- AI answers are based on probabilities, so the same input can produce different results. Please check important figures such as sales and labor costs.
- When labor is given in dollars, the calculated percentage is marked **(estimated)**. I'd like to connect this to a real tool or calculator later, in Week 8 or after.
- I tested a small set of shifts and graded the answers myself.

## AI-assisted workflow

AI helped me brainstorm and structure the system prompt, reviewed my test results, and helped me organize and edit the files in this repository. I ran every test myself on DeepSeek and Google AI Studio, and the grades, observations and conclusions are my own. Some changes were my idea, such as including the full AI outputs and keeping the reasons behind sales in the handoff. Sections marked 'AI-assisted review' were written with AI and checked by me.

## Course context

This is my Week 4 project in a 13-week journey learning applied AI and AI agents: foundations in Weeks 1–4, followed by Stanford CS329A in Weeks 5–13.

## Glossary

- **Handoff note:** a summary left by the closing manager for the team working the next shift.
- **86'd:** restaurant slang for an item that has sold out.
- **FOH:** front of house, the staff and areas that serve customers.
- **Baseline:** the result from a simple prompt, used for comparison.

## License

[MIT License](LICENSE), Copyright (c) 2026 Hector Oregel.
