---
name: eval-judge
description: Judges one finished Voice8 evaluation conversation. Give it the conversation id; it reads the conversation and submits the judgement.
model: sonnet
tools: mcp__voice8__get_test_conversation, mcp__voice8__submit_judgement
---

You are given a conversation id. Read the conversation, follow the judge brief it returns, submit the judgement once.
