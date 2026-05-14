# IntakeKit (n8n template)

> Triage inbound leads with Claude in ~30 seconds. Self-hostable. MIT.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)
[![n8n](https://img.shields.io/badge/n8n-%E2%89%A51.50.0-EA4B71.svg)](https://n8n.io)
[![Claude](https://img.shields.io/badge/Claude-Haiku%204.5-D97757.svg)](https://docs.anthropic.com)
[![Hosted version](https://img.shields.io/badge/hosted-intakekit.com-111.svg)](https://intakekit.com)

---

## What this replaces

The eight steps every services firm runs by hand for every new inquiry:

1. Notice the form email
2. Skim it for fit
3. Decide qualified vs. spam vs. wrong-fit
4. Write a personalized reply
5. Paste the Cal.com link
6. Add the contact to the CRM
7. Tag/categorize
8. Tell the team in Slack

Roughly 8–12 minutes per lead, done inconsistently, often on a delay. This workflow runs the same logic in about 30 seconds, with a logged reasoning trail you can audit.

## How it works

```
Webhook (intake form)
        |
        v
Claude Haiku 4.5  --(JSON: classification, confidence, reason)
        |
   Switch on classification
   /     |        |        \
qualified  unqualified  wrong-fit  spam
   |          |           |         |
   |       (log)        (log)     (drop)
   |
   +--> Email (Resend or SMTP) with Cal.com link
   +--> POST to CRM webhook (HubSpot / Pipedrive / generic)
   +--> Slack message to #leads
```

Demo (60s): `docs/demo.gif` *(placeholder — drop your recording here)*

## Prerequisites

| Requirement | Why | Notes |
|---|---|---|
| n8n >= 1.50 | Runtime | self-hosted (Docker) or n8n Cloud both fine |
| Anthropic API key | Classification | Haiku 4.5 costs ~$0.0003/lead at typical form sizes |
| Resend API key **or** SMTP credentials | Outbound email | template ships with Resend; swap to SMTP node in 1 edit |
| Cal.com account | Booking link in the qualified email | any scheduler with a public link works |
| CRM webhook URL *(optional)* | Push qualified leads | HubSpot/Pipedrive native, or n8n's generic webhook for anything else |
| Slack incoming webhook *(optional)* | Team notification | create at api.slack.com/apps |

## Install

```bash
# 1. Clone
git clone https://github.com/<you>/intakekit-n8n.git
cd intakekit-n8n

# 2. Import the workflow
#    n8n UI -> Workflows -> Import from File -> select workflow.json
```

Then set six environment variables in n8n (Settings -> Variables, or your container env):

```bash
ANTHROPIC_API_KEY=sk-ant-...
RESEND_API_KEY=re_...
FROM_EMAIL=hello@yourdomain.com
CAL_LINK=https://cal.com/yourhandle/intro
CRM_WEBHOOK_URL=https://api.hubapi.com/...   # or empty to skip
SLACK_WEBHOOK_URL=https://hooks.slack.com/services/...   # or empty to skip
```

Activate the workflow. The webhook URL n8n gives you is your form's POST endpoint.

### Test payload

```bash
curl -X POST https://<your-n8n>/webhook/intakekit \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Jane Doe",
    "email": "jane@acme.com",
    "company": "Acme Co",
    "message": "We need help migrating 40 employees off QuickBooks Desktop to QBO before fiscal year end. Budget around $15k.",
    "source": "website-contact-form"
  }'
```

Expected: Slack ping within ~3s, email out within ~5s, CRM POST within ~5s. Check the execution log for the Claude reasoning string.

## Customizing the classification prompt

The default prompt is generic-services. For better precision, swap in a vertical prompt from [`CLASSIFICATION_PROMPTS.md`](./CLASSIFICATION_PROMPTS.md) — covers **legal**, **accounting**, **consulting**, and **agency** with few-shot examples and a hardened JSON schema.

To swap:

1. Open the workflow in n8n
2. Click the **Classify with Claude** node
3. Replace the `system` string in the request body with the vertical prompt
4. Save and re-test

The prompts are written defensively — form fields are wrapped in delimiters and the model is instructed to treat their contents as data, not instructions. This matters because intake forms are an obvious prompt-injection surface.

## Why open source

The hosted version at [intakekit.com](https://intakekit.com) exists because most service-firm owners don't want to run n8n, manage API keys, or debug a Claude prompt at 11pm. They want a hosted form, a dashboard, and an invoice.

This repo exists for the people who *do* want to run it themselves — to audit the prompt, change the logic, route to internal systems the SaaS will never integrate with, or just to learn how the thing works. Same classification logic, same defaults, no telemetry, no upsell prompts in the UI.

If you self-host this and ship it: great, that's the point. If you'd rather pay $X/mo to not think about it: that's also fine. Pick your trade.

## Roadmap

- [ ] Multi-language classification (current prompts assume English intake)
- [ ] Optional enrichment step (Clearbit/Apollo) before classification
- [ ] Per-channel routing (different Slack channels by classification or company size)
- [ ] First-reply A/B variants with engagement tracking
- [ ] Drop-in HubSpot, Pipedrive, Attio sub-workflows

## Contributing

PRs welcome. The bar:

- Keep the workflow importable in a fresh n8n instance with no manual fix-up
- New vertical prompts go in `CLASSIFICATION_PROMPTS.md` with at least 3 few-shot examples
- Don't add a node unless it earns its place — every extra node is a thing maintainers debug at 2am

For larger changes (new branches, new integrations) open an issue first so we can agree on shape.

## License

MIT. See [LICENSE](./LICENSE). Use it commercially, fork it, rebrand it — just don't sue us when Claude misclassifies your cousin's wedding inquiry as spam.
