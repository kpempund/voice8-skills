# Testing a fix with a test chat

A test chat is a free-form text chat with the agent's **last saved version**.
You type as the customer and read what the agent says. Nothing is scored or
logged, and the agent never reaches a real API or MCP server.

Use it **after a fix**, to check that one behaviour changed. To prove the agent
overall, run an evaluation instead (topic `evaluation`). Only **Pipeline**
agents can be chatted with.

## Tools

| Tool | Use |
|---|---|
| `start_agent_chat` | Open a chat. Returns `chatId`, the agent's greeting and `unansweredTools` |
| `send_agent_chat` | Say a line as the customer (`say`, `keypad` or `hangUp`) and read the reply. With nothing, it only reads |
| `end_agent_chat` | Hang up and read it all: transcript, variables saved, call result, whether it transferred |

## The loop

1. Read the call or the problem. Find the caller's lines that led to it.
2. **Reproduce it first.** Open a chat and say the same lines. If the problem
   doesn't show, you are not testing the right thing yet.
3. Fix the agent and `save_agent`. A Save is needed: the chat reads the saved
   version, never unsaved edits.
4. Open a **new** chat. A chat keeps the version it opened with, so an old
   chat can't show your fix. Replay the same lines.
5. Compare the two transcripts. Say plainly what changed and what didn't.

## Playing the caller

- Write each line as a real caller would, in the agent's language.
- Keep a chat short: under about 10 lines. Stop once you have your answer.
- Always call `end_agent_chat` when you are done; each person may have only 2
  chats open. It is also how you read what the agent saved.
- Once `start_agent_chat` or a reply has `ended` set, the chat is over. Don't
  call `send_agent_chat` again. Call `end_agent_chat` to read it, and open a new
  chat to try again.
- If a reply seems cut short, call `send_agent_chat` with nothing to read the rest.

## Tool data

The agent's tools answer from what you give in `tools`, with the same keys and
shape as a test case's `tools` (see `evaluating.md`): `api:<tool>` or
`mcp:<serverId>:<tool>`, each with `behavior`, `rows` and `otherwise`. Give the
answers that fit the situation you are reproducing. A tool you leave out fails,
as on an outage, and is listed in `unansweredTools`. A key that isn't one of
the agent's tools is refused, and the answer lists the valid keys.

## When the fix holds

Offer to save the chat as a test case (`save_test_case`). The caller's lines
become the persona and goal, the variables and tool data carry over, and what
the agent should now do goes in `expected`. Don't save one without a yes.

## Limits

- 2 open chats per person; a chat lasts 15 minutes at most; 30 customer lines;
  5 minutes with no line ends it.
- It is text only. It can't show audio problems such as a cut-off, a mishearing
  or a slow reply.

## In Studio (Sona)

If your answer runs long, stop and carry on with the same chat in your next
answer; the card picks up there.
