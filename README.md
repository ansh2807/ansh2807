<p align="center">
  <img src="assets/hero.svg" alt="Ansh Kalra — DRAG · security researcher, tool maker, creative technologist" width="100%">
</p>

<p align="center">
  <a href="#-selected-work"><img src="https://img.shields.io/badge/▸_selected_work-70e4b4?style=for-the-badge&labelColor=0b1014&color=0b1014" alt="Selected work"></a>
  <a href="#-how-i-build"><img src="https://img.shields.io/badge/▸_how_i_build-0b1014?style=for-the-badge&labelColor=0b1014&color=0b1014" alt="How I build"></a>
  <a href="https://www.instagram.com/im_drag_/"><img src="https://img.shields.io/badge/@im__drag__-0b1014?style=for-the-badge&logo=instagram&logoColor=70e4b4&labelColor=0b1014" alt="Instagram"></a>
</p>

---

> **Cybersecurity-minded builder.** I make tools for people who want more control over their software and data — self-hosted auth, document workflows, local media tools, and evidence-backed intelligence. I care about the interface as much as what runs behind it.

<br>

### `$` one click, and I'll tell you more &nbsp;<sub>▾</sub>

<details>
<summary><b><code>whoami</code></b></summary>

<br>

I'm **Ansh Kalra**, building under the name **DRAG**. I sit at the seam between three things most people keep separate: **security**, **systems**, and **design**. I like taking something intimidating — an auth server, a malware sample, a broken PDF, a raw video — and turning it into something a normal person can actually use.

If it can be self-hosted, reverse-engineered, or made beautiful, it has my attention.

</details>

<details>
<summary><b><code>cat security.md</code></b></summary>

<br>

The part of the craft I keep coming back to:

- **Reverse engineering & malware analysis** — pulling apart binaries and samples to understand how they really work.
- **Offensive tooling & red-team craft** — building and studying the tools attackers use, so the defensive side is grounded in reality.
- **Authentication & licensing systems** — signing, device binding, session enforcement, and the failure modes that actually get exploited.
- **Web & application security** — finding the logic flaws, not just the obvious ones.
- **CTF** — because there's no faster way to learn than a scoreboard.

I build security *into* things from the first commit, rather than bolting it on later.

</details>

<details>
<summary><b><code>ls ~/builds</code></b></summary>

<br>

Real, shipped software — not slideware:

- **[BlueRed](https://github.com/ansh2807/project-bluered)** — voice-first Windows AI assistant that switches between GPT, Gemini and Claude by task and credit budget.
- **[Keyforge](https://github.com/ansh2807/keyforge)** — self-hosted software licensing & authentication (Ed25519-signed, Argon2id, SDKs for 5 languages).
- **[PDF Studio](https://github.com/ansh2807/pdf-studio)** — a full browser PDF editor with a self-hosted engine; nothing leaves your server.
- **[Scribe Studio](https://github.com/ansh2807/scribe-studio)** — local transcription with Indic-language routing, plus a video editor & target-size compressor.
- **[Omniscope](https://github.com/ansh2807/omniscope)** — creator & web intelligence that shows its formulas and fabricates nothing.

The through-line: **you own the keys, the data, and the machine.**

</details>

<details>
<summary><b><code>cat creative.md</code></b></summary>

<br>

The other half of the brain. I treat the interface as part of the engineering, not decoration:

- Motion graphics, animated SVG, and scroll-driven interfaces.
- A design-system-first approach — the covers on these repos are hand-built, not badge services.
- The belief that a tool people *enjoy* using is a tool people actually keep.

**Creative intelligence** = making complex systems feel obvious.

</details>

<details>
<summary><b><code>uptime</code></b></summary>

<br>

Currently: shipping and hardening the four tools above, sharpening the security side, and refining the DRAG visual language. Always open to interesting problems at the intersection of **security × systems × design**.

</details>

---

## ▸ Selected work

<table>
<tr>
<td width="50%" valign="top">

### 01 / [BlueRed](https://github.com/ansh2807/project-bluered)
**Say it. It's done.**

A voice-first Windows assistant that routes every request between GPT, Gemini and Claude by task and credit budget — offline wake word, background research & coding agents, WhatsApp, email, and memory.

`TypeScript` · `Electron` · `Multi-model routing`

</td>
<td width="50%" valign="top">

### 02 / [Keyforge](https://github.com/ansh2807/keyforge)
**Your software. Your keys.**

Licensing, authentication, device control, and Ed25519-signed client responses — all on your own infrastructure.

`TypeScript` · `Next.js` · `PostgreSQL`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 / [PDF Studio](https://github.com/ansh2807/pdf-studio)
**A better home for your documents.**

Browser-based PDF editing with a self-hosted engine for OCR, conversion, redaction, and password recovery.

`React` · `Python` · `Docker`

</td>
<td width="50%" valign="top">

### 04 / [Scribe Studio](https://github.com/ansh2807/scribe-studio)
**Every voice. Every frame.**

Local transcription with Indian-language routing, media editing, and target-size compression — no cloud.

`React` · `Python` · `FFmpeg`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 05 / [Omniscope](https://github.com/ansh2807/omniscope)
**Follow the evidence.**

Creator & website intelligence with inspectable sources, scored dimensions, and shareable reports.

`Python` · `FastAPI` · `Playwright`

</td>
<td width="50%" valign="top">

### 06 / [Creative UI](https://github.com/ansh2807/creative-ui)
**Interfaces with a point of view.**

A frontend design skill with motion effects, project starters, and visual checks.

`JavaScript` · `Design systems` · `Motion`

[See it in motion →](https://ansh2807.github.io/creative-ui/)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 07 / [PhantomResume](https://github.com/ansh2807/phantom-resume)
**See the document behind the resume.**

Resume prompt-injection toolkit for controlled ATS testing. Explore metadata, hidden text, images, QR codes, audio, and font channels with local verification and PDF export.

`Python` · `DOCX / PDF` · `ATS research`

</td>
<td width="50%" valign="top">

### 08 / [Aether](https://github.com/ansh2807/aether)
**The task survives when the model does not.**

A deterministic orchestrator for multi-agent AI work, with persistent checkpoints, structured handoffs, provider failover, and artifact verification behind an OpenAI-compatible endpoint.

`Python` · `Multi-agent orchestration` · `30+ providers`

</td>
</tr>
</table>

## ▸ How I build

**Security in the design.** &nbsp;Authentication, permissions, and data boundaries get attention from the first commit — not the last.

**Control over the stack.** &nbsp;I gravitate toward software people can run on their own infrastructure, with clear choices about every external service.

**Craft at the surface.** &nbsp;Typography, motion, and interaction should make a tool easier to understand and better to use.

---

<p align="center">
  <sub><b>ANSH KALRA / DRAG</b> · Built with intent. · <a href="https://www.instagram.com/im_drag_/">@im_drag_</a></sub>
</p>
