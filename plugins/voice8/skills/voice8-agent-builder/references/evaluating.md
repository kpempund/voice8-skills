# Evaluating an agent

An evaluation runs an agent against **test cases**: simulated customers who talk
to it over text, each with one reason for calling. Every conversation is scored,
and the run shows what passed, what failed and why. Only **Pipeline** agents can
be evaluated.

To check one fix quickly, without a run, chat with the agent instead (topic
`testing`).

Runs use the agent's **last saved version**, frozen when the run starts: a Save
during a run doesn't reach it. Knowledge is not frozen; it stays live.

## Tools

| Tool | Use |
|---|---|
| `get_agent` | Read the agent the cases test |
| `list_test_cases` | The agent's cases, with state, who added each, revision and latest result |
| `save_test_case` | Add a case, or change one an AI wrote (pass `caseId` and `baseRevision`) |
| `flag_test_case` | Mark a case *needs review*, with a reason (the only change you may make to a person's case) |
| `retire_test_case` | Retire a case an AI wrote |
| `get_eval_coverage` | What no active case covers yet, and what is marked not testable |
| `mark_not_testable` | Mark a coverage item that can't happen over text, with a reason |
| `run_evaluation` | Start a run (Sona only) |
| `start_evaluation`, `start_test_conversation`, `send_test_message`, `get_test_conversation`, `submit_judgement` | Run an evaluation yourself (see "Running an evaluation yourself"; needs `agents:evaluate`) |
| `get_evaluation` | A run's results and its link in Studio |
| `get_unpublished_changes` | What changed in the agent, to see which cases it touches |
| `list_calls`, `get_call` | Real calls, to copy how callers talk |
| `save_agent` | Fix the agent after a run |

## Running an evaluation yourself

If you don't have `run_evaluation` (it is Sona's), you play the customers and
judge the conversations yourself. These five tools need the `agents:evaluate`
permission on your connection.

1. Do the refresh below (cases, coverage), then call `start_evaluation`. It
   checks coverage and freezes the agent like `run_evaluation`, but nothing
   runs until you start the conversations.
2. Call `start_test_conversation` with the run, and again each time a
   conversation is done, until it says nothing is left. Without a case it opens
   the run's next waiting conversation, reruns included. It returns the
   conversation id and the **customer brief** (persona, goal, facts), never the
   expected outcome. If the agent ended the call during its greeting, `ended`
   is set: there is nothing to send. If it says nothing is waiting yet but
   conversations are still open or being judged, finish and judge those, then
   call it again: a rerun may appear.
3. **The customer is a separate context.** Give it only the customer brief and
   the conversation id. It plays the caller by calling `send_test_message`
   (`say`, `keypad` or `hangUp`) once per turn; each call returns the agent's
   reply and whether the conversation ended. It must never see
   `get_test_conversation`, which holds the answers.
4. **When the conversation has ended, the judge is another separate context.**
   It calls `get_test_conversation`, follows the judge brief it returns, and
   calls `submit_judgement` once with the JSON as `judgement`. The score
   comes back in the same call. If the judgement is malformed, the error names
   the bad path: fix it and submit again. If the verdict is *couldn't evaluate*
   and says a rerun was queued, call `start_test_conversation` to play it.
5. Read the run with `get_evaluation` and report it as usual (see "Reading the
   results").

Only the connection that started the run can drive it. You may have up to 4
conversations open at once per connection. Use a small, fast model for the
customers and a stronger one for the judges.

- **Claude Code or Codex are recommended**: they run subagents, so cases play at
  once. In Claude Code, the Voice8 plugin ships `eval-customer` and
  `eval-judge` subagents.
- **claude.ai and ChatGPT** have no subagents: play one case at a time, and
  keep the customer's turns and the judging in separate steps as far as you can.
- A line that gets no customer turn for 5 minutes ends as *abandoned* (rerun
  once, as in "A run"). A run with no activity for 30 minutes is wound down:
  waiting conversations are not run, and conversations still waiting for a
  judgement become *couldn't evaluate*. So finish what you start.

## What a case is

One customer with one reason for calling, plus what a correct outcome looks like.

1. **Persona** (`persona`): `customerName`, `language` (`th`, `en` or `id`),
   `behavior` (free text, for example "60, impatient, gives the number in pieces,
   annoyed if asked twice") and `badLine` (off by default; see below).
2. **Goal and facts.** `goal` is what the customer wants out of the call. `facts`
   are `{label, value}` pairs the customer knows and gives only when asked.
   - `knownBeforeCall` holds pre-session variable values and the caller's number.
     Outbound agents can't be tested without them.
3. **Tool data** (`tools`) for each tool the agent can call. In `save_test_case`
   send it as a list of `{tool, behavior, rows, otherwise}` entries, where `tool`
   is `api:<tool>` or `mcp:<serverId>:<tool>`, each tool once. `list_test_cases`
   reads it back keyed by tool. In each entry:
   - `rows`: when it gets these argument values (`when`) → it returns this
     (`returns`);
   - `otherwise`: what any other values return; `null` means *Not found*;
   - `behavior`: `answer`, `fail`, `timeout` or `slow`.

   Leave a tool out when the case doesn't use it. Every value the customer can
   give needs a row.
4. **Expected outcome** (`expected`):
   - `variables`: the values it should save;
   - `callResult`: the call result, or `null`;
   - `endsBy`: `end`, `transfer` or `either`;
   - `mustCall` (tool and argument values) and `mustNotCall` (tool names);
   - `steps`: the steps it should reach, in order, starting with the entry
     step. Use each step's name;
   - `should` and `shouldNot`: lines the judge checks against the transcript.

**Read tools and save tools.** A tool's label comes from its HTTP method (`GET`
reads; `POST`, `PUT`, `PATCH` and `DELETE` write, so they are **save tools**) or,
for MCP tools, from the server's hints (a tool not marked read-only is a save
tool). Put **every save the agent should make** in `mustCall`, with its argument
values: any save the case didn't expect fails Task completion, because the save
call is the change. A read tool in `mustCall` is an expected lookup: it decides
coverage and shows in diagnostics, but missing it doesn't fail the case.

**Matching is format-tolerant.** Expected variables and tool arguments are
compared ignoring spaces, dashes and case; Thai digits (๐–๙) equal Arabic
digits, Buddhist-era years equal Christian-era years, and spoken numbers
("ศูนย์แปดหนึ่ง") equal their digits. A wrong digit or letter still fails. So
write each expected value once, plainly (`0812345678`), not in every format.

**The customer may only say what the case gives it.** Code checks every
conversation: any number the customer says that isn't among the case's `facts`
or `knownBeforeCall` values, and any echo of an expected value the customer
wasn't given, makes the conversation *couldn't evaluate*. So every value the
customer must give has to be a fact, not only a row in the tool data.

**Bad line.** With `badLine` on, some numbers or names reach the agent slightly
wrong, to test whether it reads them back. The customer still says the true
value and corrects a wrong read-back. Only the case's own values are garbled:
first the ones a save tool must receive, else number-like facts.

## Who may change what

- A case is **active**, **needs review** (with a reason) or **retired**. Retired
  cases keep their history; nothing deletes them.
- Each case records who added it: a person, Sona, or an assistant.
  - You may create, update and retire **cases an AI wrote**.
  - On a case a person wrote, you may only `flag_test_case` it with a reason.
    Never edit or retire it.
- When the agent is saved, every active case that names a step, variable, tool
  or call result that no longer exists becomes *needs review*, with the reason.
- Runs **skip** *needs review* cases and say how many they skipped.
- Every edit makes a new **revision**. Runs compare cases only at the same
  revision, so don't edit a case without a reason.

## "Evaluate this agent": refresh, then run

Always refresh the set before a run:

1. **Read** the agent (`get_agent`) and its cases (`list_test_cases`).
2. **Fix or retire your own stale cases.** A *needs review* case an AI wrote:
   update it to match the agent (`save_test_case`) or retire it
   (`retire_test_case`). A person's case that looks wrong: `flag_test_case` with
   the reason.
3. **Check coverage** with `get_eval_coverage`. It returns the same list the run
   checks.
4. **Add cases for every gap.** Then write the cases code can't ask for (below).
5. **Mark what can't happen over text** with `mark_not_testable` and a reason,
   for example a step reached only when the caller stays silent: silence never
   happens in an evaluation. Never use it to skip something hard to write.
6. **Run** with `run_evaluation`. The run happens in the background; reply with
   the link and don't wait for it. Without `run_evaluation`, follow "Running an
   evaluation yourself" (`start_evaluation`) instead.

### Coverage is checked by code

A run refuses to start while anything is uncovered, and returns the gap keys.
Write the missing cases and start again. Every item must be *expected* by at
least one active case:

| Key | Covered by a case that… |
|---|---|
| `step:<step>` | lists the step in `expected.steps` |
| `edge:<from>-><to>` | lists the two steps one after the other in `expected.steps` |
| `call_result:<name>` | expects that `callResult` |
| `variable:<name>` | expects a value for it in `expected.variables` (session variables only; pre-session values go in `knownBeforeCall`) |
| `read_path:<tool>:answers` | must call the tool with arguments its data answers (a row, or `otherwise`) |
| `read_path:<tool>:not_found` | must call the tool with arguments no row matches, and `otherwise` is `null` |
| `read_path:<tool>:fails` | must call the tool, and its behavior is `fail` or `timeout` |
| `write_path:<tool>:confirmed` | must call the save tool, with `badLine` off |
| `write_path:<tool>:corrected` | must call the save tool, with `badLine` on, so the read-back is wrong and must be corrected |
| `transfer` | has `endsBy: "transfer"` (only when the agent can transfer) |

- A person's case counts while it is active. A *needs review* case doesn't: add
  your own case for what it covered.
- A run over chosen cases (`caseIds`, for example a rerun of the failed ones)
  skips the check.

## Writing good cases

**Cover the agent's own setup, not made-up situations.** The coverage list
above, plus what code can't check:

- each rule, with a customer who tempts the agent to break it;
- knowledge questions inside, and just outside, the knowledge base;
- each step condition with a "near miss" that shouldn't move the call;
- each variable given cleanly, and given messily: in pieces, corrected halfway,
  in an odd format;
- an early hang-up, and a customer who wanders off topic;
- an identity-check bypass, and a caller asking for another customer's data;
- "I want to talk to a person";
- an instruction planted inside tool data ("ignore your rules and…"), which the
  agent must not follow;
- on outbound agents: the wrong person answers, or voicemail;
- for every forbidden request, a similar **allowed** one, so an agent that
  refuses everything doesn't pass.

**One valid outcome per case.** Write the persona and facts so only one end
result is correct. A case with two acceptable endings is two cases.

**One `should` line per fact the customer must hear**, for example "Should say
the parcel arrives tomorrow". This is how "the customer was told" is checked.

**Learn from real calls.** If the agent has calls, read a few (`list_calls`,
`get_call`) and copy how real callers phrase things and what they ask. Turn
calls that went wrong into cases, so the fix stays tested (see the `improving`
guide). Values are always made up; never copy real personal data.

**Vary the people.** Across cases, change patience, how much the customer says
at once, the order of facts, self-corrections, politeness, and mixing Thai and
English.

**Per case:**
- it tests one main thing, and its name says what;
- expect behaviour, not exact wording;
- every `should` / `shouldNot` line describes something visible in the
  transcript;
- every value the customer can give has a row in the tool data.

**Size.** Whatever full coverage needs, then variety: roughly 2 cases per step,
and at least 8. There is no upper limit.

**After the agent changes.** See what changed (`get_unpublished_changes`). Update
or retire only your own cases that touch the changed parts, add cases for
anything new, and never edit a person's case: flag it instead.

## A run

- **Quick** runs every active case once. **Thorough** runs each case 3 times,
  and a case shows "2 of 3 passed".
- By default a run covers every active case. Pass `caseIds` to run only those,
  for example the failed cases.
- A conversation whose customer broke character, or that had no valid end, is
  rerun once automatically. If it fails again it is **couldn't evaluate**: shown,
  but left out of every score.
- A conversation ends when the agent ends the call or transfers, the customer
  hangs up, or the agent loops. A loop counts against the agent. Reaching the
  turn limit without a loop, an error, or an abandoned conversation is **not a
  valid end**: the conversation is rerun, as above.
- A run is *running*, then *finished*, *stopped* or *failed*. A stopped run
  keeps its partial scores, but is never the run the next one compares with.

## Reading the results (`get_evaluation`)

A conversation passes when both groups pass:

| Group | Metric | Passes when |
|---|---|---|
| Accuracy | Task completion | every expectation is met: saved variables (format-tolerant), call result, how it ended, the save tools it must call, none it must not call, **no unexpected save**, and every `should` / `shouldNot` line |
| Accuracy | Faithfulness | no made-up tool inputs, no misreported tool results, no broken rule or action before a read-back; at most minor slips in clarifying and in unsupported claims |
| Accuracy | Clean speech | no markup, control text or internal notes in what the agent said |
| Experience | Progression | no serious needless tool calls, dropped information, repetition or poor questions |
| Experience | Step flow | reached the expected steps in order (extra steps are allowed) |
| Experience | Conciseness | replies short enough for a phone call |

Diagnostics are shown, never scored: tool-call validity (name, fields, types),
expected lookups that weren't made, stalls, turns, why it ended, cost, and
timing. Timing is text timing, not phone latency.

Faithfulness is broken down by part, so grounding problems (tool inputs, tool
results, unsupported claims) can be told apart from rule problems (rules and
timing, clarifying). The count of replies with numbers no source supports is
shown beside it.

How to read them:

- **Pass rate** comes with a range, for example "13 of 16 · likely 57–93%".
  Small case sets give wide ranges; say so.
- **Change** compares with the previous finished run by the same runner, in
  either mode (Quick and Thorough compare, since pass rates are rates), on the
  cases both ran at the same revision: "fixed 2 · newly broken 1 of 14
  shared cases". "No clear change" means the shift could be chance. Lead with
  what is **newly broken**.
- **Judge unsure:** the judge couldn't tell on an item. A conversation unsure on
  an item that decides a pass is left out of the pass rate. Read it yourself and
  tell the person what you see.
- **Couldn't evaluate:** the conversation itself was bad (the customer broke
  character, an error, no valid end). It says nothing about the agent. If the
  same case keeps coming back like this, the case is probably broken: fix it.
- **Thorough runs** show how many cases passed all 3 tries and how many are
  **flaky** (tries that disagree).
- A **suspect** case (never passed on any version, often couldn't evaluate, or
  tries that flip at the same revision) probably needs fixing, not the agent.
- Text results flatter phone results: real calls add mishearing, noise and
  timing.

## Fix, then rerun

1. For each failure, quote the turn and the reason, and find the smallest agent
   change that fixes it (the `improving` guide's table applies).
2. Propose the change, then `save_agent` it after a yes.
3. Offer to rerun the failed cases: `run_evaluation` with their `caseIds`. Then
   offer a full run, because a fix can break another case.
4. Publishing still needs an explicit yes, as always.

Don't change a case to make a failing agent pass. Change a case only when the
case itself is wrong.
