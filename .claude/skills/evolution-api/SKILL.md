---
name: evolution-api
description: WhatsApp transport for AppNutri's automations via Evolution API — sending texting (confirmations, reminders, follow-ups, questionnaire + food-diary links) and receiving inbound messages that feed the AI agent. Use when working on any WhatsApp automation, n8n workflow that texts patients, or the inbound-reply flow. Covers apikey auth, instance setup, sendText/sendMedia endpoints, the messages.upsert webhook and payload parsing, and how it wires into n8n + the Supabase automation RPCs (register_incoming, get_due_reminders, message_log). Triggers: Evolution API, WhatsApp API, sendText, sendMedia, webhook, messages.upsert, instance, Baileys, apikey, WhatsApp automation, reminder, follow-up.
---

# Evolution API — WhatsApp transport for AppNutri

Evolution API is an open-source REST API for WhatsApp (v2). In AppNutri it is the **transport layer only**: it sends and receives WhatsApp messages. The brains live elsewhere — **n8n** orchestrates, the **Supabase RPCs** hold the automation state, and **`message_log`** records every message. This skill is how those three talk to WhatsApp.

Backends: **Baileys** (free, WhatsApp-Web/multi-device — the MVP default) or the official **Meta Cloud API**. Same REST surface either way.

Full endpoint + event catalog and error handling: **[reference.md](reference.md)**.

## Configuration (deployment)

Three values, kept as env/config (never hard-code, never commit):
- **Base URL** — where Evolution API is hosted (e.g. an EasyPanel service).
- **Global API key** — the `AUTHENTICATION_API_KEY`; used for instance-level calls (`/instance/*`).
- **Instance token (`hash`)** — returned when the instance is created; used for messaging (`/message/*`).

Auth is always the HTTP header **`apikey: <key>`** (+ `Content-Type: application/json`). There is no Bearer scheme.

## Core operations (exact)

Instance name is a path segment; `{{base}}` is the base URL.

**Create instance** (global key):
```
POST {{base}}/instance/create
{ "instanceName": "appnutri", "integration": "WHATSAPP-BAILEYS", "qrcode": true,
  "webhook": { "url": "https://n8n.../webhook/whatsapp-in", "byEvents": false,
               "base64": false, "events": ["MESSAGES_UPSERT", "CONNECTION_UPDATE"] } }
```
Response contains `hash` (save it — the instance token) and `qrcode.base64` (scan to connect).

**Connect / QR** `GET {{base}}/instance/connect/appnutri` · **State** `GET {{base}}/instance/connectionState/appnutri` → `instance.state` ∈ `open|connecting|close`.

**Set/replace webhook** later: `POST {{base}}/webhook/set/appnutri` with body `{ "webhook": { "enabled": true, "url": ..., "byEvents": false, "base64": false, "events": [...] } }`.

**Send text** (instance token):
```
POST {{base}}/message/sendText/appnutri
{ "number": "5521999999999", "text": "Oi, Marina! 🍃 Confirma sua consulta amanhã às 14h?", "delay": 1200 }
```

**Send media** (image/video/document — pure base64 **or** a URL, never a `data:` prefix):
```
POST {{base}}/message/sendMedia/appnutri
{ "number": "5521999999999", "mediatype": "image", "mimetype": "image/png",
  "media": "https://.../plano.pdf", "fileName": "plano.pdf", "caption": "Seu plano 💚" }
```

**Number format:** digits only, country code first, **no `+`, no punctuation** — the same shape as `clients.telefone` (`55` + DDD + number). A WhatsApp JID is `<number>@s.whatsapp.net` (groups end `@g.us`).

## Inbound webhook (the reply flow)

Evolution POSTs to the configured URL. The event we care about is **`messages.upsert`** (`MESSAGES_UPSERT`). Shape:
```json
{ "event": "messages.upsert", "instance": "appnutri",
  "data": { "key": { "remoteJid": "5521999999999@s.whatsapp.net", "fromMe": false, "id": "3EB0..." },
            "message": { "conversation": "confirmado!" },
            "messageTimestamp": 1709550600, "pushName": "Marina" },
  "sender": "5521999999999", "server_url": "...", "apikey": "..." }
```
Extract: **number** = `data.key.remoteJid` without `@s.whatsapp.net`; **text** = `data.message.conversation` **or** `data.message.extendedTextMessage.text` (quoted replies). See [reference.md](reference.md#message-content-by-type) for media/button/list message shapes.

**Guards (must apply, or you get loops and junk):**
- Ignore `data.key.fromMe === true` — those are our own outgoing echoes (Evolution emits `SEND_MESSAGE` for them too).
- Ignore JIDs ending `@g.us` (groups) and `@newsletter`.
- WhatsApp-ad clicks arrive as `remoteJid` ending `@lid` with `pushName` null — don't try to match those to a patient.

## How it wires into AppNutri (the automation model)

**Outbound (scheduled, n8n Cron → Evolution):**
- *Reminders*: `Supabase.get_due_reminders()` → for each row `sendText` → `Supabase.mark_reminder_sent(p_appointment_id, p_kind, p_body)`. `p_kind` ∈ `confirm_24h | confirm_1h`.
- *Follow-ups*: `Supabase.process_followups_tick(p_days_silent)` → for each row `sendText` → `Supabase.advance_followup(p_followup_id, p_body)`.

**Inbound (Evolution webhook → n8n → AI → Evolution):**
1. n8n **Webhook** node receives `messages.upsert`; apply the guards above; extract number + text.
2. `Supabase.register_incoming(p_phone, p_body)` — logs the inbound `message_log` row (`direction='in'`, `kind='reply'`) and matches the patient (uses `find_client_by_phone`). This RPC already exists.
3. **AI Agent** node interprets intent (confirmar / remarcar / dúvida / parar) with the Supabase RPCs as tools — `confirm_appointment(p_appointment_id, p_result)`, `advance_followup`, `find_client_by_phone`.
4. Reply with `sendText`; the reply is recorded in `message_log` (`direction='out'`, `kind='manual'` or `'system'`).

`message_log` columns: `direction` ∈ `in|out`; `kind` ∈ `confirm_24h | confirm_1h | followup | manual | reply | system`. Keep to this vocabulary — it's a DB `CHECK`.

**n8n options:** there is a community **Evolution API node**; either use it or a plain **HTTP Request** node (headers `apikey` + JSON body above). Build/manage these workflows through the `n8n-mcp` MCP server (consult the n8n skill pack first, per CLAUDE.md).

## Gotchas (also in reference.md)

- **Echo loop:** not filtering `fromMe` re-processes your own sends → duplicate replies. Filter first, always.
- **Media base64 must be raw** — strip any `data:...;base64,` prefix.
- **State before send:** if `connectionState` isn't `open`, sends fail silently-ish; check on schedule and surface a "reconnect" signal to the owner.
- **One instance per clinic number.** Multi-tenant sending later means multiple instances (or the Cloud API) — design the base/token as per-owner config, not a global constant.
- **Secrets:** base URL, global key and instance token are credentials — store in n8n credentials / env, never in the repo (same rule as the keys already in `.mcp.json`).
