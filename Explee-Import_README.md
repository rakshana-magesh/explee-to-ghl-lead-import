# Explee Lead Import to GoHighLevel

An n8n workflow that checks Explee for new prospect replies every 12 hours and creates or updates the matching contact in GoHighLevel, with phone numbers and company details pulled from the reply itself.

![n8n canvas](docs/canvas.png)

**Status:** Live at Renegade Insurance. This repo has a sanitized copy of the workflow: API keys, credential names and internal IDs are removed.

---

## The problem

- Prospects who replied to outreach in Explee had to be copied into the CRM by hand, which is easy to forget and slow to do.
- Useful details, such as a phone number, usually sit in the email signature, not in a field.
- A lead that isn't in the CRM can't be followed up, so a reply could sit unworked.

## Why I prioritised this

Replies are the warmest leads in the pipeline, so the delay between a reply and a CRM record was the most expensive gap. It was also repetitive and rule-based, which makes it ideal to automate.

## How it works

```mermaid
flowchart LR
  A[Schedule: every 12 hours] --> B[Explee API: inbox, needs reply]
  B --> C[Split out contacts]
  C --> D[Fetch full conversation, throttled with retries]
  D --> E[Code: keep real replies, extract phone and email from signature]
  E --> F[Split out replies]
  F --> G{Reply already processed?}
  G -- no --> H[Create or update GHL contact with fields and tags]
  H --> I[Log reply in data table]
```

1. A schedule trigger calls the Explee inbox API for conversations that need a reply (50 per run).
2. Each conversation is fetched one at a time, with a short delay between requests and automatic retries.
3. A code step keeps only genuine replies, removes quoted email history, and extracts phone numbers (labelled mobile or office numbers first) and emails from the signature.
4. Each reply is checked against a data table of processed reply IDs, so nothing is added twice.
5. New replies create or update the GHL contact: name, email, phone, agency name, work phone, LinkedIn URL, lead source, the reply text, campaign ID and tags.
6. The reply ID is saved to the data table.

## Design decisions

- **Idempotency.** A processed-replies table means the workflow can run as often as needed without creating duplicates.
- **Throttling and retries** so one slow response doesn't break the whole run.
- **Strip quoted history** before extracting contact details, so numbers from an older email in the thread aren't picked up by mistake.
- **Prefer labelled numbers** (mobile, direct) over the first number found.

## Outcome

Every new Explee reply reaches the CRM automatically, enriched with contact details, without anyone copying and pasting.

**Impact:** [add your measured result here, for example leads imported per week or manual minutes saved. Delete this line if you don't have a number.]

## Setup

1. Import `workflow.json` into n8n.
2. Add your Explee API key in an n8n credential (header auth), not in the node.
3. Connect your GoHighLevel credential and map the custom field IDs to your own fields.
4. Create a data table with columns: reply_id, contact_email, reply_date, processed_at, status.
5. Set your Explee project ID in the first request.

## Limitations and next steps

- Only the first 50 conversations are read per run. Adding pagination would cover larger inboxes.
- The phone pattern is built for US numbers.
- Only the latest reply's details are extracted. Storing every reply in the notes would give fuller context.
- The note field currently takes a single reply body.

## Tech

n8n, Explee API, GoHighLevel API, JavaScript (regex parsing), n8n data tables
