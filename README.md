### Anas Nweiran

**Better systems are my goal, I help through the path of building with AI towards meaningful outcomes.**

Pharmacist by training. I build software with AI — research it, design it, and ship it end to end.
Based in Amman, working remotely.

Everything below is real and running. Nothing here is a screenshot.

→ **[anasnweiran.netlify.app](https://anasnweiran.netlify.app)** — open all four in the browser, right now.

---

#### What I've built

**[SignalCard](https://github.com/Umbra-XIII/signalcard)** — paste a science or tech article URL and get back a shareable card: a 15-second summary plus a 1–10 Substance Score that separates a real finding from hype.
*Node.js · 226 automated tests · runs fully offline with mock data, no API key needed to try it.*
Both the fetched page and the model's own output are treated as hostile — URL vetting, SSRF and injection defences, schema validation on everything that comes back.

**[GENOMIX](https://github.com/Umbra-XIII/genomix)** — a reference site for a molecular-genetics laboratory: 100 tests across 12 categories, every page generated from a single data source rather than hand-written.
*React · one `Category` and one `TestDetail` component produce all 118 pages.*
Verified in a headless browser across all 118: zero WCAG-AA contrast failures, one `h1` per page, no horizontal overflow at four widths, full keyboard navigation, and every animation switched off under `prefers-reduced-motion`.

**[LabStock](https://github.com/Umbra-XIII/labstock)** — a laboratory's scattered spreadsheets replaced by one dashboard: inventory, lot and expiry tracking, reorder flags, and a transaction log.
*A single HTML file. No build step, no server, no dependencies — open it and it works.*

**[AI Trading System](https://github.com/Umbra-XIII/ai-trading-system)** — a demo-first automated trading engine with Islamic-finance compliance built into the decision path: spot only, no leverage, no shorting, asset screening, and a Zakat calculator.
*Python · Flask · pytest.*
Every cycle runs market data → strategy signal → news kill-switch → compliance check → risk limits → position sizing → execution. It stays on the paper account until live mode is deliberately armed. No trading system guarantees profit, and nothing in it is financial advice.

---

#### How I work

I came to software from pharmaceutical analysis, where a wrong result is not a bug you patch later. That's most of what I carry over: assume the input is wrong until it proves otherwise, check the output against something real, and write down what you verified.

So the tests are there because I want to know when I've broken something. The accessibility numbers are there because I measured them, not because they sounded good. Where a claim is unproven, it says so.

I build with AI. It's how I move from an idea to a working product alone — and the reason the four things above exist rather than sitting in a notebook.

---

#### Reach me

**anas.ich96@gmail.com** · [LinkedIn](https://www.linkedin.com/in/anas-nweiran) · [Portfolio](https://anasnweiran.netlify.app)

Open to AI-engineering roles and freelance work, remote.
