# Variables and knowledge

## Variables

```json
{ "name": "DeliveryDate", "type": "date", "kind": "session",
  "description": "วันที่ลูกค้าสะดวกรับพัสดุ ภายใน 7 วันนับจากวันนี้" }
```
(The description reads: the day the customer can take delivery, within 7 days
from today.)

| Field | Notes |
|---|---|
| `name` | Letters and digits, starts with a letter, up to 60 characters (`^[A-Za-z][A-Za-z0-9]*$`). Use CamelCase English: `CustomerName`, `PolicyNumber`. At most 100 variables |
| `type` | `string`, `number` or `date`. Dates accept either day order and Buddhist years, and are stored as `yyyy-mm-dd` |
| `kind` | `pre-session` or `session`. Always set it; without it, a variable the greeting mentions counts as Pre-session and any other as Session |
| `description` | Up to 200 characters. The bot and the extractor see it, so say what the value is and any limits |
| `format` ("Must match") | Up to 200 characters. A value that doesn't match is refused rather than saved. See below |

### Pre-session: known before the call

- **Sources:** the call form, a batch CSV row, the pre-session lookup, or test
  values.
- **Behaviour:** the bot sees these under "KNOWN BEFORE THE CALL". It uses them,
  never asks for them, and never changes them.
- **Must be filled when used.** A Pre-session variable that appears in the
  greeting or a step must be filled for every call, otherwise the call is
  refused. Only use one if every call will have it.
- **`CallerNumber` is built in.** It is the caller's number in national form
  (`0XXXXXXXXX`), and the bot never says it unless asked.

### Session: collected during the call

- **How the bot sees them:** listed as `- Name (type): description [must match: format]`.
- **How values get saved:** after each caller turn, an extractor model reads the
  last 6 turns and fills in the values the caller gave. In Pipeline mode the bot
  also saves values itself. You never write saving instructions.
- **Asking for them:** name the field in words in the step that collects it, for
  example "ask for a convenient date (DeliveryDate)". Don't use
  `@variable[DeliveryDate]` there; see `writing-steps.md`.
- **After the call:** saved values appear in the call log's `variables` and go
  to webhooks.

### Must-match rules (`format`)

| Rule | Example | Meaning |
|---|---|---|
| Pattern | `AE[0-9]{8}` | The whole value must match (case-insensitive) |
| Thai phone | `0[0-9]{8,9}` | |
| List | `เช้า\|บ่าย` or `Economy\|Business` | One of these values, saved in the list's spelling |
| Thai ID | `@thai-citizen-id` | 13 digits with a valid check digit |

- For dates, use `type: "date"` instead of a rule.
- Keypad entry saves digits only into a variable that has a rule.
- A broken pattern means no check at all, so keep patterns simple.

## Knowledge

Each knowledge source attached to an agent becomes **its own search tool** for
the bot. The source's **description** tells the bot when to search it.

| Field | Notes |
|---|---|
| `name` | Up to 100 characters, unique within the agent, no `]`. Used in `@knowledge[Name]` |
| `description` | Up to 300 characters: what's inside and when to search it. "Delivery fees, branch pickup, opening hours, returns" beats "FAQ" |
| `type` | `text` (pasted, editable), `markdown` (a .md file, editable), `pdf` (uploaded file; replace it by uploading a new one). Don't create Google Sheet sources: they are being removed |

### How the bot uses it

When any knowledge is attached, the bot must **search before answering** about
prices, policies, hours, product details or eligibility. It answers only from
what it finds, and says plainly when something isn't there. So:

- **Put every fact callers may ask about in knowledge**, not in step
  instructions.
- **Short fixed facts a step needs to say** can stay in the step, for example
  "parcels are held for 7 days".
- **`@knowledge[Name]` in a step points that step's searches at one source.**

### Writing knowledge that searches well

- **One topic per section**, with a clear heading. A search returns pieces, not
  the whole file.
- **Keep each fact together with its conditions and exceptions**, in the same
  paragraph or Q&A.
- **Q&A pairs in callers' words work well**, in the language callers use:
  `## ค่าส่งเท่าไร` ("How much is delivery?").
- **Prefer short sentences over wide tables.** A table cell cut out of its row
  means nothing.
- **Use separate sources for separate subjects**, such as fees, policies and
  branches, so each description stays precise.
- **Size limits:** PDFs up to 50 MB, Markdown up to 5 MB, and at most 200,000
  characters of text are kept per source. Scanned image-only PDFs are refused.

### Tools

| Want to | Tool | Notes |
|---|---|---|
| See what's attached | `list_knowledge` | |
| Read or download | `get_knowledge` | Text and Markdown come back as text. PDFs come back as extracted text plus a `downloadUrl`; Markdown also gets one |
| Add text or Markdown | `add_knowledge` | Content inline. It attaches to the draft |
| Edit text or Markdown | `edit_knowledge` | Saves a new version into the draft |
| Add a PDF | `start_pdf_upload`, then `curl --upload-file`, then `finish_pdf_upload` | Only where you can run commands (Claude Code, Codex). In Claude Desktop or ChatGPT, give the person the Studio knowledge page link, or convert the document to Markdown and say that you did |
| Replace a PDF | The same upload steps, with `finish_pdf_upload(…, replacesSourceId)` | The new file takes the old source's place and name in the draft |

- Every change goes into the **draft**. Publish makes it live on calls.
- You can't delete or detach knowledge, only replace it. If something should be
  removed, tell the person to remove it in Studio.
- Add knowledge **before** saving steps that mention it, so the mentions resolve.
