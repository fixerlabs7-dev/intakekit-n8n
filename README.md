# IntakeKit — n8n template (free, MIT)

The open-source workflow that powers [IntakeKit](https://intakekit.com).
Self-host this if you already run n8n. Use the hosted version if you don't.

## What it does

A new client fills out your intake form. In ~30 seconds:

1. 🧠 Claude Haiku classifies them as `qualified | unqualified | wrong-fit | spam` with a one-line reason
2. 📧 Qualified leads get a branded email with your Cal.com booking link
3. 🔌 Your CRM webhook receives the structured intake JSON
4. 💬 Your Slack channel gets pinged
5. ❌ Spam and wrong-fit are filtered — they don't waste your time

## Setup (5 minutes)

### 1. Import the workflow
- Open n8n → **Workflows** → **Import from File**
- Pick `intakekit-workflow.json`

### 2. Set environment variables
In n8n's **Settings → Environment Variables**, add:

| Variable | Example | Required |
|---|---|---|
| `ANTHROPIC_API_KEY` | `sk-ant-...` | yes |
| `FIRM_NAME` | `Martinez Law` | yes |
| `FIRM_INDUSTRY` | `law` / `accounting` / `consulting` / `agency` | yes |
| `CAL_LINK` | `https://cal.com/martinez/intro` | yes |
| `CRM_WEBHOOK_URL` | your HubSpot / Pipedrive / Zapier webhook | recommended |
| `SLACK_WEBHOOK_URL` | Slack incoming-webhook URL | recommended |
| `RESEND_FROM_EMAIL` | `hello@yourfirm.com` (must be verified in Resend) | yes |

### 3. Configure the Resend SMTP credential
- n8n → **Credentials** → New → **SMTP**
- Host: `smtp.resend.com` · Port `465` · User: `resend` · Password: your Resend API key
- Save as `Resend SMTP`

### 4. Activate + grab the URL
- Toggle the workflow **active**
- Copy the Webhook URL (looks like `https://your-n8n.example.com/webhook/intake`)
- Make a form (Typeform, Tally, or HTML) that POSTs JSON to that URL with these fields:
  ```json
  {
    "name": "...",
    "email": "...",
    "phone": "(optional)",
    "case_type": "(optional)",
    "description": "...",
    "urgency": "low|medium|high|urgent"
  }
  ```

## Test it

```bash
curl -X POST https://your-n8n.example.com/webhook/intake \
  -H "content-type: application/json" \
  -d '{"name":"Test Client","email":"test@example.com","description":"I need help with a contract review for my small business.","urgency":"medium"}'
```

You should get `{"ok":true}` and see a Slack ping within 5 seconds.

## Cost to run

| Item | Monthly |
|---|---|
| n8n self-hosted (Hetzner CX11) | $4 |
| Claude Haiku (5,000 intakes) | $5 |
| Resend (5K emails) | $0 free tier |
| Total | **~$9/mo** |

## Want the hosted version?

If running n8n + a server isn't your thing, **[IntakeKit.com](https://intakekit.com)** is the same workflow as a $49/mo SaaS. Multi-tenant, RLS-isolated, no setup. You paste your Cal link and start receiving qualified leads.

## License

MIT. Use it, fork it, sell services around it. Stars appreciated 🌟

## Issues / PRs

[github.com/fixerlabs7-dev/intakekit-n8n](https://github.com/fixerlabs7-dev/intakekit-n8n)
