# Agent settings

The bot's instructions are assembled in this order: who it is and its language
(with **Response style**), how to read numbers aloud, **Rules**, **Task overview**,
today's date, knowledge search tools, variables to collect, step abilities,
values known before the call, then the **current step**.

Who wins when they disagree:

1. **Rules** apply to every step and outrank everything else.
2. The **current step** decides what to do right now.
3. **Task overview** is the goal every step serves. On a conflict the step wins.
4. **Response style** shapes how the bot talks. It never overrides the others.

## Task overview (`taskOverview`)

The call's purpose, for the whole agent. Two to four sentences: who the bot is
talking to, why, and what a successful call ends with.

```
โทรหาลูกค้า Acme Express ที่มีพัสดุรอส่ง เพื่อนัดวันและช่วงเวลาที่ลูกค้าสะดวกรับพัสดุ
สายที่สำเร็จคือได้วันและช่วงเวลาที่ลูกค้ายืนยันแล้ว
```
(Call Acme Express customers who have a parcel waiting, to book a day and time
slot for delivery. A successful call ends with a day and slot the customer has
confirmed.)

Leave out tone (that's Response style) and always/never items (that's Rules).

## Rules (`rules`, up to 2,000 characters)

Hard always/never items that hold in every step, whatever a step says. Write
short bullets, each one testable on a transcript.

```
- ห้ามบอกหมายเลขพัสดุหรือรายละเอียดพัสดุกับคนที่ยังไม่ยืนยันว่าเป็นลูกค้า
- ห้ามสัญญาเวลาส่งที่ละเอียดกว่าช่วงเช้าหรือช่วงบ่าย
- ห้ามขอเลขบัตรประชาชน รหัสผ่าน หรือข้อมูลการเงิน
```
(Never give the parcel number or details to anyone who hasn't confirmed they
are the customer. Never promise a delivery time more precise than morning or
afternoon. Never ask for an ID card number, password or financial details.)

- **Belongs here:** privacy, identity checks before account data, promises the
  bot must never make, topics it must refuse.
- **Doesn't belong here:** flow logic ("after X ask Y" goes in a step) and
  anything the platform already enforces (see `writing-steps.md`).

## Response style (`responseStyle`, up to 2,000 characters)

How the bot sounds:
- its name;
- gender and pronoun (ดิฉัน or ผม);
- polite particle (ค่ะ or ครับ);
- tone and formality;
- how to address the caller;
- how much to say.

The platform adds none of these.

```
ชื่อมะลิ ผู้หญิง แทนตัวเองว่าดิฉัน ลงท้ายด้วยค่ะ เรียกลูกค้าว่าคุณตามด้วยชื่อ
สุภาพ เป็นกันเอง กระชับ ไม่ใช้ศัพท์เทคนิค
```
(Name Mali, female, refers to herself as ดิฉัน, ends sentences with ค่ะ,
addresses customers as คุณ plus their name. Polite, friendly, concise, no
jargon.)

Keep it consistent with the greeting: same name, same particle.

## Greeting

The greeting lives on the start node, not in Settings. See `writing-steps.md`.

## Language (`language`)

`th`, `en` or `id`; the default is `th`. The bot speaks it by default and
switches if the caller clearly speaks another language. Write bot-facing text in
this language. When the greeting or steps move to another language, offer to
change this setting with them.

## Name, description and picture (`labels`)

These go inside `labels` in `save_agent`'s changes, not at the top level:
`{"labels": {"name": "Clinic booking", "description": "Books dental check-ups"}}`.
Send only the ones you change.

- `name` (1–120 characters) is shown in Studio.
- `description` (up to 2,000 characters) is for the team only. The bot never
  sees it.
- `avatarId` is the agent's picture in Studio: `a1` to `a8` are the built-in
  ones. Change it only when asked.
- None of them needs Publish.

## Voice engine and voice — change only when asked

| Setting | Values |
|---|---|
| `engineMode` | `realtime`: one speech-to-speech model, lowest latency, most natural turn-taking. `cascade` (call it **Pipeline**): separate speech-to-text, language model and text-to-speech, each chosen |
| Realtime | `realtimeModel`, `voice` |
| Pipeline | `cascadeSttProvider`, `cascadeModel` / `cascadeLlmBackend` / `cascadeLlmLocation`, `cascadeTtsProvider`, `cascadeVoice`, `cascadeTtsModel`, `cascadeTtsPrompt` (voice style or design, up to 500 characters, never read aloud), `cascadeTtsSpeakingRate` |

These change latency, cost and how the bot sounds. If the person asks, explain
the trade-off and let them choose. Tool errors list the valid values.

## Transfer to a person — Studio only

`transferNumber` and `transferCarrier` are where callers go when a step with
**Transfer to human** on transfers them. You can read them but not change them.
If a step needs transfer and the number is empty, tell the person to set it in
Studio → Settings → Transfer to a person.

## Call time limit

- `maxCallMinutes`: whole minutes from 1 to 120, or `null` for no limit.
- `timeLimitInstruction` (up to 1,000 characters): what to do when time is up,
  in plain words. Mentions are not expanded here. Example: `ขอโทษที่ใช้เวลานาน
  แจ้งว่าจะให้เจ้าหน้าที่โทรกลับ แล้วกล่าวลา` ("Apologise for the time taken,
  say a staff member will call back, then say goodbye").
- If left empty, the bot apologises, says goodbye and hangs up. The call always
  ends about 30 seconds after the limit, whatever the text says.

## Waiting sound (`thinkingSound`)

On by default. If the caller has waited 2 seconds for a reply, a soft keyboard
sound plays until the bot speaks. Set it to `false` only if the person asks.

## Call results (`callResults`, up to 20)

After each call, a model reads the call and picks the **one** result that fits.
Analytics shows it and can filter by it.

- Each result has `{ name, description }`: the name up to 60 characters, the
  description (up to 500) saying "when a call counts as this".
- `none` is reserved, and names must be unique ignoring case.
- Cover the main outcomes, and make them mutually exclusive.
- The bot doesn't see these during the call, so they never change how it behaves.

```json
[
  { "name": "นัดส่งสำเร็จ", "description": "ลูกค้ายืนยันวันและช่วงเวลารับพัสดุแล้ว" },
  { "name": "ไม่รับพัสดุ", "description": "ลูกค้าบอกชัดเจนว่าไม่ต้องการรับพัสดุหรือขอยกเลิกการจัดส่ง" },
  { "name": "ไม่ใช่ลูกค้า", "description": "ผู้รับสายไม่ใช่ลูกค้าที่ต้องการติดต่อ" },
  { "name": "ขอคุยกับเจ้าหน้าที่", "description": "ลูกค้าขอคุยกับเจ้าหน้าที่และถูกโอนสาย" }
]
```
(The four results: delivery booked; customer declined the parcel; not the
customer; customer asked for a staff member and was transferred.)

## Read-only for you

**API tools, pre-session lookup and MCP servers** are set up in Studio. Read them
with `get_agent` to know which tool names a step can use and which values arrive
before the call. Secret values are hidden.
