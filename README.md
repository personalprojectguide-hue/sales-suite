# Sales Suite

> Cold emails, follow-ups, proposals, and objection handling. Close more deals.

A multi-tool AI suite with 5 tools, powered by Groq.

---

## Setup

```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

Rename `.env.example` to `.env` and add your Groq key (get one free at https://console.groq.com).

```bash
uvicorn main:app --reload
```

Open **http://localhost:8000**

---

## Tools included

- **Sales Email Sequence Writer** — Sales emails that close deals
- **Sales Objection Handler** — Turn every no into a yes
- **Proposal Writer** — Proposals that win business
- **B2B Cold Outreach Sequence** — Book meetings with your dream clients
- **Discovery Call Script** — Run discovery calls that convert

Built with [Deplo](https://deplo.app) · Powered by [Groq](https://console.groq.com)
