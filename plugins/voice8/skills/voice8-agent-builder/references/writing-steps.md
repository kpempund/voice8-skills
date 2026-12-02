# Writing steps and the greeting

## What the bot receives for a step

In Pipeline mode:

```
# CURRENT STEP (<step name>)
This is what you are doing right now. Follow it for every reply until it changes. …
<your instruction, mentions filled in>
Before you reply: <platform reply rules>
Ending the call: allowed / NOT allowed in this step.      ← one line per switch
```

Realtime sends the same text as a `[STEP]` message. The bot also has the
agent-wide sections: language, Response style, Rules, Task overview, today's
date, the knowledge search tools, the variables to collect, and the values known
before the call.

## How to write an instruction

1. **First line: the goal of the step**, and any context the bot needs. For
   example, "ผู้โทรยืนยันตัวตนแล้ว ช่วยเรื่องบัญชีของเขา" ("The caller is verified;
   help with their account"). The bot doesn't know why it is in this step unless
   you say so.
2. **Then short bullets:**
   - what to ask or do, in what order;
   - how to handle the common turns (refuses, unsure, asks something else);
   - what is not allowed in this step;
   - what to do once the goal is met.
3. **Describe intent rather than scripting lines.** The bot phrases things
   naturally. Quote exact words only where the wording matters, such as a legal
   disclosure or a fixed offer.
4. **Name tools in plain text.** API tools by their name (`get_account_summary`);
   knowledge with `@knowledge[Name]`.
5. **Put the essentials in the first 1,200 characters.** The bot reads the whole
   instruction, but the judge reads only the first 1,200.

Weak:
```
ถามข้อมูลลูกค้า
```
Strong:
```
นัดวันและช่วงเวลาที่ลูกค้าสะดวกรับพัสดุ
- ถามวันที่สะดวก (DeliveryDate) ต้องอยู่ภายใน 7 วันนับจากวันนี้ ถ้าเกินให้บอกว่าเก็บพัสดุได้ไม่เกิน 7 วัน แล้วขอวันใหม่
- ถามช่วงเวลา (DeliverySlot): เช้า 9 ถึง 12 นาฬิกา หรือ บ่าย 13 ถึง 17 นาฬิกา
- ได้ครบสองอย่างแล้ว ทวนวันและช่วงเวลาให้ลูกค้ายืนยันหนึ่งครั้ง
- ลูกค้าถามค่าบริการหรือการรับเองที่สาขา: ค้นจาก @knowledge[คำถามที่พบบ่อย]
```
(The strong version: book a delivery day within the next 7 days (DeliveryDate)
and a morning or afternoon slot (DeliverySlot), read both back once for the
customer to confirm, and search the FAQ for questions about fees or pickup at a
branch.)

## Mentions

The Studio editor inserts these when someone types `@`. They are stored
literally in the instruction text.

| Write | On the call it becomes | Use it for |
|---|---|---|
| `@variable[CustomerName]` | The variable's **current value**, or nothing if it is empty | Values already known at this point: Pre-session values (`CustomerName`, `CallerNumber`) or values collected in an earlier step |
| `@knowledge[FAQ]` | the "FAQ" knowledge source | Pointing this step's searches at one source. If it finds nothing, the platform searches all sources |

- **Don't mention a value the step is collecting.** `@variable[DeliveryDate]` is
  empty until the date is captured, so "ask for @variable[DeliveryDate]" reaches
  the bot as "ask for ". Name it in words with the field name in brackets:
  "ถามวันที่สะดวก (DeliveryDate)" ("ask for a convenient date (DeliveryDate)").
- **Mentions work only in the greeting and step instructions.** In edge
  conditions, Task overview, Rules, Response style and the time-up text they stay
  as raw text. Refer to things in words there.
- **`{{name}}` does nothing in instructions.** It only works in API tools and the
  pre-session lookup.
- **Names must match exactly.** A mention of a variable or knowledge source that
  doesn't exist comes back as a `save_agent` warning.
- **Thai can run straight into a mention**: `คุณ@variable[CustomerName]` is fine.

## The greeting (start node)

- **It is spoken word for word**, even if long, so keep it to one or two short
  sentences. Say who is calling, from where, and why, in the agent's voice
  (name, ค่ะ/ครับ).
- **It may use `@variable[...]` for Pre-session values.** A Pre-session variable
  used in the greeting must be filled for every call, so call forms and batch
  files must supply it.
- **It often ends with the first question.** The first step then picks up from
  the caller's answer. Example:
  `สวัสดีค่ะ ธนาคารตัวอย่าง ใบเตยผู้ช่วยอัตโนมัติยินดีให้บริการค่ะ ขอทราบชื่อและนามสกุลของคุณลูกค้าด้วยค่ะ`
  ("Hello, Example Bank. I'm Baitoey, the automated assistant. May I have your
  full name, please?")

## Step switches

| Switch | On | Off (default) |
|---|---|---|
| `endCall` | The bot may hang up in this step: in a final step once the work is done or the caller says goodbye; otherwise only if the caller clearly wants to end | The bot says goodbye and waits for the caller to hang up |
| `transferToHuman` | When the caller **clearly asks for a person**, the bot says a short line and transfers to the agent's transfer number (set in Studio; if empty, transfers are refused) | The bot keeps the call and says it will help them itself |
| `keypadEntry` | The bot may ask the caller to type digits on the keypad, ending with #. The bot doesn't hear speech while they type | Keys pressed in this step are ignored |

- **Don't write the mechanics** (how to hang up, how to transfer, "press #
  when done"). The platform adds them. You may write *when* to offer:
  "if the caller is upset twice, offer to connect them to a staff member".
- **Keypad digits are saved only into a variable with a Must-match rule.** Name
  that variable in the step, by its bare name or a mention, so the platform
  knows where the digits go.
- **Transfer to human needs the transfer number.** If the agent has none, tell
  the person to set it in Studio → Settings → Transfer to a person.

## Leave these out — the platform already does them

- One question at a time, short sentences.
- Reading numbers, phone numbers, codes, dates and times aloud.
- Saying "one moment" before a lookup; answering only from knowledge; saying
  plainly when something isn't found.
- Saving collected values (no `<<<SAVE>>>` or similar).
- Handling silence, "wait a moment", and goodbyes.
- Writing English abbreviations in Thai script.

## Not added by the platform — write these yourself

The platform does **not** add:
- Thai polite particles, the bot's pronoun, name or gender. Put these in
  **Response style** and the greeting.
- Business facts. Put them in **knowledge**.
