# Babata — Free · Private · It Remembers

A professional, **100% free** AI chatbot in a **single HTML file**. It runs entirely in your browser, remembers you across sessions (Memory / Knowledge / Corrections), and grows with every chat. No server, no account, no bills.

---

## 1. Quick Start (2 minutes)

1. **Open `babata.html`** — double-click it, or host it (see §2).
2. **Get one free API key** (no credit card, ~1 minute):
   | Provider | Get key at | Free tier (approx., may change) |
   |---|---|---|
   | Groq | https://console.groq.com/keys | Very fast, generous per-minute limits |
   | OpenRouter | https://openrouter.ai/settings/keys | Free daily quota on `:free` models |
   | Google Gemini | https://aistudio.google.com/apikey | Free tier, high daily quota |
3. In Babata: **⚙ Settings → paste key → Save.** Chat.

## 2. Put it on the web (free, permanent)

- **GitHub Pages** (recommended): create a repo → upload `babata.html` → Settings → Pages → Branch: `main` → your link is `https://yourname.github.io/repo/babata.html`
- **Netlify Drop**: go to https://app.netlify.com/drop and drag the file in. Instant public link.
- **Or just open the file locally** — it works straight from your disk (`file://`) with all three providers.

## 3. The Mind (what makes it different)

| Layer | What it does |
|---|---|
| **Memory** | Auto-saves durable facts about you as you chat. Fully editable — open 🧠 Mind and view/edit/delete anything. |
| **Knowledge** | Durable notes it learns from conversations (not about you personally). |
| **Corrections** | Click **"Teach correction"** under any reply → it stores the mistake and never repeats it. |
| **Portable brain** | Sidebar ⬇ export = one JSON file with all chats + mind. Import it on any device/browser. **Keys are never exported.** |

Auto-memory uses one small extra API request per reply. Turn it off in Settings if you're on a tight daily quota.

## 4. Privacy model (honest version)

- Your API key and all data (chats, memory) stay in **your browser's local storage**.
- Messages go **only** to the AI provider you chose, over HTTPS.
- Nothing else is sent anywhere. There is no Babata server.
- Limit you must know: data lives in the browser — clearing browser data / incognito mode wipes it. **Export your brain regularly** (one click). That's why the export button exists.

## 5. Troubleshooting (all known failure modes)

| Symptom | Cause | Fix |
|---|---|---|
| "Free-tier limit reached" | Provider rate limit (429) | Babata auto-retries with a countdown; wait or switch provider/model |
| "Invalid API key" | Key wrong/expired | Re-copy from provider console |
| "Model unavailable" | Free model lists change often | Settings → Model → paste any current model ID (links provided), or pick another |
| Nothing remembered after reopening | Browser storage cleared / incognito | Re-import your brain file; avoid incognito |
| "Network problem" | Offline / firewall | Check connection |
| Answers are wrong | Normal LLM behavior | Use "Teach correction" — it adapts |
| Slow replies | Free tier = shared capacity | Try Groq (fastest) or a smaller model |

## 6. Keyboard & UI

- **Enter** = send · **Shift+Enter** = new line · **Esc** = close panels
- Dark/light theme, EN/اردو (full RTL), mobile responsive, voice input (Chrome/Edge), read-aloud, copy buttons, chat rename (double-click title), chat export/import, erase-all in Settings.

## 7. Honest limits

- The AI's core weights never change — "growth" means real memory + learned corrections + knowledge notes, not sci-fi self-improvement. No chatbot does more, whatever anyone claims.
- Curated model lists can go stale; that's why every provider has a custom-model field.
- Free tiers are shared capacity: occasional 429s are normal and auto-retried.

**v1.0 — single file, zero dependencies (one optional Google Fonts link for Urdu calligraphy that degrades gracefully offline).**
