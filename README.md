# boAt warranty replacement voice agent (Tara)

Sushmitha Sarlana, Section A, Roll no. 74. Mesa School Voice AI final build, 23 December 2026.

Mock API and mock data. Not affiliated with or endorsed by boAt.

## What it does

A customer calls about a faulty product. Tara verifies them, checks the warranty and books a free replacement pickup. Every call should end with a replacement number and pickup slot, or a ticket number and callback time.

- Platform: Bolna
- Agent ID: `23ea9935-a844-4c88-8aea-99851b8e6a43`

## Submission links

| Item | Link |
|---|---|
| Call Tara | https://sushmithasarlana-bit.github.io/boat-warranty-voice-agent/ |
| Pitch deck | https://claude.ai/artifact/WyjTjyXuLTUHUKWn1Yt2JL |
| One-pager (A4 PDF) | [Tara_one_pager_A4.pdf](Tara_one_pager_A4.pdf) |
| 1-minute recording of a real voice call | https://drive.google.com/file/d/1PfhOBRPIHktzK_m-omKzTodyHde5LvqF/view |
| Test log | [test-log.md](test-log.md) |
| Agent prompt | [agent-prompt.md](agent-prompt.md) |
| Tool definitions | [tools](tools) |

## Files

| File | What it holds |
|---|---|
| `agent-prompt.md` | Welcome message, full prompt, hangup prompt, Transfer Call text |
| `index.html` | The page where anyone can call Tara |
| `bolna-web-call.min.js` | Bolna web-call library v3 (MIT) |
| `tools/` | The 6 custom functions as JSON |
| `test-log.md` | Test calls, results, failures found and fixes |

## Architecture

```mermaid
flowchart LR
  A[Caller] --> B[Bolna]
  B --> C[Deepgram nova-3<br>speech to text]
  C --> D[gpt-5.4-mini<br>decides the reply]
  D --> E[ElevenLabs Turbo v2.5<br>text to speech]
  E --> A
  D <--> F[6 custom functions]
  F <--> G[Mesa sandbox API<br>/v1/d2c]
  D --> H[Transfer Call<br>human specialist]
```

## Tools

| Tool | Call | When |
|---|---|---|
| `verify_customer` | GET /d2c/customers | First, with phone and pincode |
| `get_order_status` | GET /d2c/orders | Caller asks where an order is |
| `check_warranty` | GET /d2c/warranty | Order and fault are known |
| `get_pickup_slots` | GET /d2c/pickup-slots | Only after eligible is true |
| `book_replacement` | POST /d2c/replacements | Only after a read-back and a clear yes |
| `raise_ticket` | POST /d2c/tickets | Before any transfer, or when stuck |

Changes from the class JSON:

- Each tool sends `X-Mesa-Soft-Errors: 1`, so a 404, 409 or 500 comes back as a reply the agent can read out.
- `order_id` is always sent to `raise_ticket`. It is empty when the order is not known.

## Set up

1. In Bolna, choose Agent Studio, then Build from scratch.
2. Paste the welcome message, prompt and hangup prompt from `agent-prompt.md`.
3. In the Tools tab, choose Write manually and paste each file from `tools/`.
4. Replace `PASTE_CLASS_KEY_HERE` with the class key. The key is left out of this folder on purpose.
5. Add Transfer Call with the text at the end of `agent-prompt.md`.

## Settings

| Setting | Value | Why |
|---|---|---|
| Model | gpt-5.4-mini, low reasoning, 250 tokens | GPT-4.1 mini leaves Bolna on 31 December 2026 |
| Voice | ElevenLabs Turbo v2.5, Anika | Customer-care voice |
| Transcriber | Deepgram nova-3 with product keywords | Hears Airdopes, Rockerz and Stone |
| Endpointing | 250 ms, with 150 ms linear delay | Cut from 400 and 300 after the first voice call had long pauses |
| Noise cancellation | On, 85% | Added after the noisy second voice call. The fourth call was still slow |
| Interruption | 2 words | A cough does not stop the agent |
| Call limits | Hang up after 15 s silence. The call page stops at 300 s | Controls cost |

## Known limits

- The sandbox date is fixed at 23 December 2026, so the prompt fixes it too.
- One early test chat ended when the model provider was overloaded. There is no fallback provider yet.
- Phone plus pincode is weak proof of identity. A real launch should add an OTP for high-value orders.
- Voice replies are slow: medians of 2.2 to 2.9 s and a worst pause of about 6.9 s over four measured calls. The transcriber is often late to finish the caller's sentence. We tried Deepgram Flux, but it could not connect and dropped 4 calls, so we went back to nova-3. There is no backup transcriber yet. Details in `test-log.md`.
- If a caller corrects the pincode straight after a second failure, she may check a third one. She shares nothing until it matches.
- If a caller asks for a ticket and names a second faulty product in one sentence, she may handle the product and skip the ticket.
- The sandbox does not save bookings, so a repeat call will not show an earlier test booking.

- Transfer Call is set up and gets called, but it fails on web calls ("unsupported transfer provider freeswitch") and is blocked in text chat. It needs a phone number, so the ring to a human is not proved. The caller is told to expect a callback instead.
- The key in `index.html` is a Bolna public widget key. It is meant for web pages, works only from this site and has call limits.

## AI use

Built with Claude, which helped write the prompt, set up Bolna, run the tests and draft the deck. The chat history is submitted separately.
