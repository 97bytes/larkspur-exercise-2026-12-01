# Client review: Larkspur disruption-care agent

**To:** larkspur-exercise-2026-12-01  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-03 08:08

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py build_tools(): search_alternatives has the description "search", 6 characters, on the tool that feeds hold_seat.**

The scan flags it as under 40 characters, and the description is all Claude is given to choose the tool from. The other eight descriptions run from 71 to 445 characters. Nothing in the input_schema says what comes back or when to call it relative to check_policy or hold_seat.

Run python3 run.py K7PQ2M --trace and paste the tool-call sequence, showing whether and when search_alternatives is called.

**2. agent.py run_agent(): the loop appends text_of(response) as the assistant turn and never the tool_use blocks.**

Inside the while loop, messages.append({"role": "assistant", "content": text_of(response)}) puts only the last text string into history. The tool_use blocks Claude emitted are dropped, yet tool_results() sends tool_result entries keyed by block.id. Those results answer calls that no longer appear in the conversation. A larger model receives the same truncated history.

Run python3 run.py --all --trace and paste the first trace where a second turn follows a tool_use, including any API error.

**3. agent.py run_agent(): answer is assigned from text_of(response) before the next call and returns only the last assigned value.**

After the loop ends, the function returns answer, which holds the text from the turn before the final response. The final response, the one with stop_reason other than tool_use, is never passed through text_of(). If the loop hits MAX_TOOL_CALLS = 8 the customer gets the text from the last tool-calling turn. If Claude calls a tool on turn 1 and then stops, answer holds the text from that first turn.

Run python3 run.py K7PQ2M --trace and paste the final customer-facing message next to the last assistant message in the trace.

**4. agent.py has no LOCAL_TOOLS executors, EXTRA_TOOLS is empty, and TONE_ADDENDUM is 0 characters.**

agent.py is byte-identical to the shipped template, so tool_list() returns the nine shipped tools and the system prompt is runtime_preamble() + SYSTEM_PROMPT with nothing appended. Every behaviour in a run comes from the workshop's code and prompt. The team has not changed anything yet that a model choice could be compared against.

Run python3 run.py --show-tools and paste the output, then name which of the nine descriptions you will rewrite first.

**5. No readout-trace.json and no evals/cases.json exist, so nothing in the repository measures this agent yet.**

The scan reports no committed wire run and no eval cases. PITCH.md is the unchanged template. Without a before number there is no cost, latency, or correctness figure for the current model, and no baseline a different model could be measured against. Priya's question can only be answered with a model name until that baseline exists.

Run python3 bench.py --label before --stage 1 --runs 3 and paste the totals so a bench-after.json comparison has a baseline.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (226 lines)`
- `PITCH.md (unchanged template)`
- `TEAM.md (unchanged template)`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
