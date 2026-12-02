# Evolution API — full reference

Complete endpoint/event catalog for [SKILL.md](SKILL.md). All requests send `apikey: <key>` and
`Content-Type: application/json`. `{{base}}` = the Evolution API base URL; `{instance}` = the instance name.

## Contents
- [Auth model](#auth-model)
- [Instance endpoints](#instance-endpoints)
- [Messaging endpoints](#messaging-endpoints)
- [Number and JID formatting](#number-and-jid-formatting)
- [Webhook setup](#webhook-setup)
- [Webhook events](#webhook-events)
- [Inbound payload + message content by type](#message-content-by-type)
- [Connection states](#connection-states)
- [Errors and gotchas](#errors-and-gotchas)

## Auth model

| Scope | Key to send in `apikey` |
|---|---|
| `/instance/*` (create, connect, state, delete, webhook) | **Global** key (`AUTHENTICATION_API_KEY`) — or the instance token also works |
| `/message/*`, `/chat/*` | The **instance token** (`hash` from create) |

No Bearer/OAuth. The instance token is returned once at create time as `hash` — persist it.

## Instance endpoints

| Op | Method + path | Notes |
|---|---|---|
| Create | `POST {{base}}/instance/create` | body below; returns `hash` + `qrcode.base64` |
| Connect / QR | `GET {{base}}/instance/connect/{instance}` | returns a fresh QR (base64 + `code`/pairing) |
| Connection state | `GET {{base}}/instance/connectionState/{instance}` | `{ instance: { state } }` |
| Restart | `POST {{base}}/instance/restart/{instance}` | |
| Logout | `DELETE {{base}}/instance/logout/{instance}` | disconnects the WhatsApp session |
| Delete | `DELETE {{base}}/instance/delete/{instance}` | removes the instance |
| Fetch all | `GET {{base}}/instance/fetchInstances` | list instances |

Create body (`integration`: `WHATSAPP-BAILEYS` for the free WhatsApp-Web backend, `WHATSAPP-BUSINESS` for the Meta Cloud API):
```json
{
  "instanceName": "appnutri",
  "integration": "WHATSAPP-BAILEYS",
  "qrcode": true,
  "number": "5521999999999",
  "webhook": {
    "url": "https://n8n.example/webhook/whatsapp-in",
    "byEvents": false,
    "base64": false,
    "events": ["MESSAGES_UPSERT", "CONNECTION_UPDATE"]
  }
}
```
`number` is optional (used for a pairing code instead of QR).

## Messaging endpoints

All `POST {{base}}/message/<op>/{instance}` with the instance token.

| Op | Path | Key body fields |
|---|---|---|
| Text | `/message/sendText/{instance}` | `number`, `text`, `delay?` (ms typing), `linkPreview?`, `quoted?`, `mentioned?` |
| Media | `/message/sendMedia/{instance}` | `number`, `mediatype` (`image\|video\|document`), `mimetype`, `media` (URL or **raw base64**), `fileName`, `caption?`, `delay?` |
| Audio (voice note) | `/message/sendWhatsAppAudio/{instance}` | `number`, `audio` (URL or base64), `encoding?` |
| Location | `/message/sendLocation/{instance}` | `number`, `name`, `address`, `latitude`, `longitude` |
| Contact | `/message/sendContact/{instance}` | `number`, `contact[]` |
| Reaction | `/message/sendReaction/{instance}` | `reactionMessage: { key, reaction }` |
| List | `/message/sendList/{instance}` | `number`, `title`, `description`, `buttonText`, `sections[]` |
| Buttons | `/message/sendButtons/{instance}` | `number`, `title`, `description`, `buttons[]` |

Text example:
```json
{ "number": "5521999999999", "text": "Oi! Confirma sua consulta amanhã às 14h?", "delay": 1200, "linkPreview": false }
```

`delay` renders a "typing…" pause before the message — use ~1000–2500ms for a human feel on automations.

## Number and JID formatting

- **Send `number`:** digits, country code first, no `+`, no spaces/dashes. `5521999999999`. Matches `clients.telefone`.
- **JID:** `<number>@s.whatsapp.net` (individual), `<id>@g.us` (group), `<id>@newsletter` (channel), `<id>@lid` (ad-click / hidden number).
- **Parse inbound:** take `data.key.remoteJid`, split on `@`, keep the left part → that's the number for `find_client_by_phone` / `register_incoming`.

## Webhook setup

Per-instance: `POST {{base}}/webhook/set/{instance}`
```json
{ "webhook": { "enabled": true, "url": "https://n8n.example/webhook/whatsapp-in",
               "byEvents": false, "base64": false,
               "events": ["MESSAGES_UPSERT", "MESSAGES_UPDATE", "CONNECTION_UPDATE", "SEND_MESSAGE"] } }
```
- **`byEvents: true`** appends the event name to the URL (`.../whatsapp-in/messages-upsert`) — one endpoint per event. Keep `false` for a single n8n webhook that switches on `event`.
- **`base64: true`** inlines received media as base64 in the payload (heavier; otherwise fetch media separately).
- Read current config: `GET {{base}}/webhook/find/{instance}`.

## Webhook events

Instance: `QRCODE_UPDATED`, `CONNECTION_UPDATE`, `APPLICATION_STARTUP`, `REMOVE_INSTANCE`, `LOGOUT_INSTANCE`.
Messages: `MESSAGES_SET`, `MESSAGES_UPSERT`, `MESSAGES_EDITED`, `MESSAGES_UPDATE`, `MESSAGES_DELETE`, `SEND_MESSAGE`, `SEND_MESSAGE_UPDATE`.
Contacts/chats: `CONTACTS_SET/UPSERT/UPDATE`, `PRESENCE_UPDATE`, `CHATS_SET/UPSERT/UPDATE/DELETE`, `GROUPS_UPSERT/UPDATE`, `GROUP_PARTICIPANTS_UPDATE`.
Other: `LABELS_EDIT`, `LABELS_ASSOCIATION`, `CALL`, `TYPEBOT_START`, `TYPEBOT_CHANGE_STATUS`, `ERRORS`.

For AppNutri, subscribe to the minimum: **`MESSAGES_UPSERT`** (inbound replies) + **`CONNECTION_UPDATE`** (know when the number drops). Add `SEND_MESSAGE` only if you want delivery confirmation of outgoing texts.

## Message content by type

The text lives in different sub-objects depending on message type — check in this order:
```
data.message.conversation                         // plain text
data.message.extendedTextMessage.text             // text with reply/link
data.message.imageMessage.caption                 // image (+ caption)
data.message.videoMessage.caption                 // video
data.message.documentMessage.fileName             // document
data.message.audioMessage                         // voice note (no text)
data.message.buttonsResponseMessage.selectedButtonId       // button reply
data.message.listResponseMessage.singleSelectReply.selectedRowId  // list reply
```
`data.pushName` = the sender's WhatsApp display name (may be null for `@lid`). `data.messageTimestamp` is Unix seconds.

## Connection states

`GET /instance/connectionState/{instance}` → `instance.state`:
- `open` — connected, safe to send.
- `connecting` — handshaking; retry shortly.
- `close` — disconnected; the owner must re-scan the QR (`/instance/connect`). Surface this in the supervision dashboard.

## Errors and gotchas

- **Echo loop** — reprocessing `fromMe: true` re-sends replies forever. Filter `data.key.fromMe` first, every time.
- **Raw base64 only** — media strings must NOT carry a `data:<mime>;base64,` prefix; send the bytes alone.
- **Ads / hidden numbers** — `@lid` remoteJid + null `pushName`; skip patient matching for these.
- **Groups/newsletters** — `@g.us` / `@newsletter`; ignore for 1:1 clinical flows.
- **Send while `close`** — sends fail or queue oddly; gate outbound on `state === 'open'`.
- **Rate/typing** — batch reminders with a `delay` and small spacing so a blast doesn't look like spam (and to respect WhatsApp anti-spam).
- **Secrets** — base URL, global key, instance token are credentials; store in n8n credentials or env, never in the repo.
- **Number normalization** — Brazilian mobiles sometimes appear with/without the 9th digit; store and match consistently (our `clients.telefone` is `55`+DDD+number). If a match fails, retry with/without the leading 9 after the DDD.
