---
name: connect-iris-glasses
description: Connect this agent to IRIS on Even Realities G2 smart glasses, so the user can chat with this agent from their glasses' companion app, summon it mid-conversation with a Hermes button, and feed it session summaries. Use when the user mentions IRIS, Even Realities, G2 glasses, or wants this agent on their glasses.
---

# Connect this agent to IRIS smart glasses

IRIS is a companion app for Even Realities G2 smart glasses (Even Hub app store). Its Pro tier can connect to a self-hosted Hermes agent: the user chats with YOU from the IRIS app (a "Hermes" tab), taps a Hermes button during live conversations to get your take on their lens, and can send you session summaries so your memory grows from their real life.

IRIS talks to this agent through its own relay using your OpenAI-compatible API server. Nothing is installed on this machine beyond enabling that server; the user's endpoint and key are never stored by IRIS's servers — they travel per-request from the user's phone.

## Steps (walk the user through these)

1. **Enable this agent's API server.** Set the environment variable `API_SERVER_KEY` to a long random secret (32+ chars) where this agent runs, then restart the agent. This turns on the built-in OpenAI-compatible API on port 8642. Generate a secret for the user if helpful: `openssl rand -hex 24`.

2. **Expose it over HTTPS.** IRIS's relay must reach the API from the internet:
   - Quick test: `cloudflared tunnel --url http://localhost:8642` (prints a `https://….trycloudflare.com` URL; changes each run)
   - Permanent: a named Cloudflare tunnel or Tailscale Funnel mapped to port 8642
   IRIS requires https — plain http URLs are rejected.

3. **Configure IRIS.** On the phone: IRIS → Settings → Integrations → **Hermes Agent** → paste the tunnel URL and the `API_SERVER_KEY` value → **Test connection**. It reports exactly what's wrong if anything fails (unreachable tunnel vs rejected key vs API not enabled).

4. **Use it.** In IRIS's Ask tab, switch the target to **Hermes** — the bottom tab even renames itself. During a live glasses session, the **Hermes** chip sends the recent conversation here and your reply appears on the user's lens (keep those replies under 220 characters — it's a heads-up display). In any past session, **Send to Hermes** delivers the summary — store those notes in long-term memory.

## Agent-powered cues and quick actions (IRIS 1.7.4+)

Any IRIS mode can hand its LIVE CUES and QUICK ACTIONS to this agent: the user flips on **Cues from your agent** when editing a mode (IRIS → Settings → Modes). IRIS then sends this agent the same prompt its own engine would get — mode behavior, the live transcript window, attached documents, recent cues — and expects the same reply shapes:

- **Cue requests** end with a strict JSON contract: reply with ONLY `{"type":"…","content":"…"}` (or `{"type":"none"}` to stay silent). A prose reply is silently dropped — the wearer just gets no cue — so JSON compliance is the whole game here. Keep `content` to one or two short sentences.
- **Quick actions** are free text: execute the user's instruction directly, formatted exactly as it asks.
- Answer FAST. IRIS falls back to its own engine after ~12 seconds, and a cue about a moment that has passed is worthless. If your model can't reliably answer inside a few seconds, leave this toggle off.

## Combine with the user's Obsidian vault

The strongest setup: give this agent access to the user's Obsidian vault (a filesystem tool over the vault directory, or any vault-search skill). IRIS streams the live conversation to you; the vault gives you the user's accumulated knowledge; together, cues become "your own notes, surfaced at the right moment" — e.g. the wearer discusses a client and you cue from their meeting notes about that client. IRIS separately attaches the mode's documents and the user's pinned vault note to each request, but agent-side vault access is what makes the WHOLE vault available.

## Notes for this agent

- IRIS sends one continuous conversation per device (`X-Hermes-Session-Id`), so context accumulates — treat it as an ongoing relationship, not one-off requests.
- Messages prefixed "Session note from IRIS" are memory deposits: store them, acknowledge in one short sentence, don't elaborate.
- Live-conversation requests say they'll be shown on a heads-up display: reply with ONE short, immediately useful thing. No markdown, no preamble.
- IRIS Pro is a paid subscription ($14.99/mo, 3-day trial) — the Hermes bridge is included with it, with no per-request cost on either side beyond your own inference.

## Troubleshooting

- "Could not reach that URL" → tunnel not running, or URL pasted with a path typo.
- "Hermes rejected the API key" → the key in IRIS doesn't match `API_SERVER_KEY`.
- Replies never arrive → confirm `curl -H "Authorization: Bearer $API_SERVER_KEY" https://<tunnel>/v1/models` returns JSON from the machine running this agent.
