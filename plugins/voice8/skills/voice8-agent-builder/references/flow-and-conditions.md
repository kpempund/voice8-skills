# Flow and conditions

## The shape

```json
{
  "entryNodeId": "start",
  "nodes": [
    { "id": "start",   "type": "agent-start",  "config": { "greetingMessage": "…" } },
    { "id": "verify",  "type": "instruction",  "config": {
        "name": "Verify caller",
        "description": "Confirm the person on the line is the customer.",
        "instruction": "…",
        "endCall": false, "transferToHuman": false, "keypadEntry": false } }
  ],
  "edges": [
    { "id": "e1", "source": "start",  "target": "verify" },
    { "id": "e2", "source": "verify", "target": "schedule",
      "condition": "The person has confirmed they are the customer the bot asked for." }
  ]
}
```

- Node ids are yours to choose: short, unique, lowercase. Leave positions out;
  the server places new nodes.
- `maxTurns` and `inputTimeoutSeconds` exist on the type but do nothing. Leave
  them out.

## What happens on a call

1. The call starts at the start node. The bot speaks the greeting **word for word**.
2. The call moves at once along the start node's **first** edge; that edge's
   condition is ignored. Give the start node exactly one edge.
3. In each step, the bot follows that step's instruction until the judge moves
   the call.
4. After **each caller turn**, the judge reads:
   - the step's **name**;
   - its **description** (shown as "Step Purpose") and the first 1,200
     characters of its **instruction**;
   - each outgoing **condition** (the first 400 characters, numbered in edge
     order);
   - the last 10 turns of spoken text, caller and bot.

   It picks a condition only if it is "indisputably met", with confidence of at
   least 0.6. If unsure, it picks none and the call stays.
5. The call moves at most once per caller turn. Errors and timeouts keep the
   call where it is.
6. Edges with an **empty condition** out of a step are never followed.
7. If no condition is met, the call **stays in the step**. There is no default
   or "else" edge.

### Timing

- **Pipeline:** the judge runs before the bot replies (within about 0.8 s), so
  the new step usually shapes that same reply. If the judge is slow, the new
  step takes over from the next reply.
- **Realtime:** the new step takes over from the caller's **next** turn. The bot
  answers once more under the old step.

Don't write steps that rely on switching in the middle of a reply.

## Designing steps

- **One step per goal**, in the order the call must reach them. For example:
  verify the person → collect the details → confirm → close. Three to seven steps
  is typical. A step can collect several values; the bot asks one at a time by
  itself.
- **Split into a new step when:**
  - different rules apply (before and after the caller's identity is confirmed);
  - a different switch is needed (End call, Transfer to human or Keypad entry is
    set per step);
  - the call branches;
  - you need a hard gate the bot can't skip.
- **Branch** with several edges out of one step. Each outcome gets its own
  edge, and each condition must exclude the others.
- **Plan the unhappy paths:** the wrong person answers, the caller refuses or
  isn't interested, the caller wants a person, or the caller asks something off
  topic. Off-topic questions are usually answered inside the step from knowledge,
  with no new step.
- **Final steps** have no outgoing edges and **End call** on. There, the bot may
  end the call once the step's work is done or the caller says goodbye.
  - In a step that **has** outgoing edges, End call only lets the bot hang up
    when the caller clearly wants to end. Finishing the step is not a reason.
  - With End call off, the bot says goodbye and waits for the caller to hang up.
- **Loops are fine.** An edge may go back to an earlier step, for example "the
  caller wants to change the date they gave".

## Writing conditions

The judge can only use what was said aloud in the last 10 turns.

| Do | Don't |
|---|---|
| "The caller has given a delivery date and a time slot, and agreed when the bot read them back." | "Delivery details collected." (Too vague: when is it done?) |
| "The bot has told the caller their identity check passed." | "verify_identity returned true." (The judge never sees tool results.) |
| "The caller says they are not the customer, or that they are answering for someone else." | "Wrong person." (Too vague.) |
| "The caller clearly says they don't want the parcel or asks to cancel the delivery." | "The caller mentions cancelling." (It fires on a question about cancelling.) |
| Refer to values in words: "the caller has given their policy number". | `@variable[PolicyNumber]` (Mentions are not expanded in conditions.) |

- **Include the bot's side when completion needs a confirmation**: "…and the
  bot has read it back and the caller agreed". Otherwise the call moves before
  the confirmation.
- **Keep each condition under 400 characters**; the judge reads no further.
- **Use the team's language**, Thai or English; the judge reads both. Quote
  typical caller words when they help, for example "(ใช่ / ค่ะ / ครับ / พูดอยู่)".
- **Make sibling conditions mutually exclusive.** If two could both be true,
  the judge may pick either.
- **Write the step's `description`** as the goal plus what "done" looks like.
  The judge uses it to read the conditions. It is never spoken.

### Branching on a lookup

Real example: a bank agent's verify step tells the bot to call
`verify_identity`. The edge condition is:

> verify_identity ตอบ verified=true **และบอทแจ้งผู้โทรแล้วว่ายืนยันตัวตนสำเร็จ**

The second half ("and the bot has told the caller the identity check succeeded")
is what the judge can actually see. To branch on a lookup, have the step
instruction make the bot say the outcome, then condition on that.
