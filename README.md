# <img src="icon.svg" width="38" height="38" alt="" align="top"> InboxIQ MVP

**Version 1.0, December 2026.** This repository holds the minimum viable product: the smallest version that lets someone go from email numbers to a next step. New features belong in the [main InboxIQ repository](https://github.com/souvik-bose17/inboxiq).

**Which email campaign should you fix first?** InboxIQ finds the weak step in each campaign, explains it and helps rewrite the email.

[![Short preview of InboxIQ. Click to watch the full demo video.](docs/demo-preview.gif)](https://souvik-bose17.github.io/inboxiq-mvp/demo.mp4)

**[Open the live site](https://souvik-bose17.github.io/inboxiq-mvp/)** | **[Watch the demo video](https://souvik-bose17.github.io/inboxiq-mvp/demo.mp4)** (1 min 11 s, captions, no sound) | [Product documents](docs/README.md)

## Start here

| If you have | Open |
|---|---|
| 1 minute | [The demo video](https://souvik-bose17.github.io/inboxiq-mvp/demo.mp4) |
| 2 minutes | [The live site](https://souvik-bose17.github.io/inboxiq-mvp/). Choose "Start the 1-minute tour" |
| 5 minutes | [Product brief](docs/01-product-brief.md) and [competitor scan](docs/03-competitor-scan.md) |
| 10 minutes | [PRD](docs/05-prd.md) and [case study](docs/10-case-study-and-retrospective.md) |

## What it does

1. **Ranks campaigns** by how far their weakest step is below your usual rate.
2. **Shows where people dropped off**, what to do next and what the numbers can't tell you.
3. **Suggests subject lines, preview text, changes and one test** with an AI model.
4. **Reads your own CSV report** in your browser, without uploading it.
5. **Checks a domain's** SPF, DKIM, DMARC and MX records.
6. **Shows its own real usage**, even when it's small.

## What makes this the MVP

It answers one question, "Which email should I fix first?", from start to finish. Anything that didn't help answer it was left out. See [MVP scope](docs/00-mvp-scope.md).

## What is real and what isn't

| Real | Not real |
|---|---|
| Calculations, ranking, CSV reading and domain lookups | The tea shop and its 12 campaigns are made up |
| AI suggestions, usage counts and feedback, through a [small helper](worker/README.md) | It isn't connected to any email tool and can't send email |
| | No user result or revenue gain has been measured |

If the AI is unavailable, you see a saved example or a template, and it says so.

This is a working prototype, not a production service. A real product would need email tool connections, security and privacy reviews, monitoring and testing with users.

## How it works

```mermaid
flowchart LR
  V[Visitor's browser] --> S[Website on GitHub Pages]
  V -->|brief, events, feedback| W[Helper on Cloudflare Workers]
  W --> AI[Open AI model on Workers AI]
  W --> DB[(D1 database: counts and feedback)]
  V -->|public records| DNS[DNS over HTTPS]
  F[Your CSV file] -->|read locally| V
```

Written rules find the problem, so the same numbers always give the same answer. The AI only helps with writing, and its output is checked before it's shown. [How each number is worked out](docs/05-prd.md#how-each-rate-is-worked-out).

## Run it

You need Node.js 22 or later.

```
git clone https://github.com/souvik-bose17/inboxiq-mvp
cd inboxiq-mvp
npm install
npm test
npm start
```

Then open http://localhost:8080. The public helper only answers the live site, so a local copy shows the saved examples. To run your own, follow [worker/README.md](worker/README.md).

## Folders

| Folder | What's in it |
|---|---|
| `app/` | The website's code. Calculations are in `engine.js` |
| `data/` | Sample campaigns |
| `docs/` | Product documents |
| `worker/` | The Cloudflare helper |
| `test/` | Automatic tests |

The MVP and the main site share one Cloudflare helper, so their usage counts are combined.

## Next

1. Connect one email tool, read-only
2. Save fixes and compare the next send
3. Follow domain records over time

Released under the [MIT License](LICENSE).
