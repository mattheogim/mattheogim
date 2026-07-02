### Mattheo (Jae Min) Kim

**Building agents that resist the easy answer.** &nbsp;CS @ SFU · Vancouver, BC.

> LLMs collapse to agreement.
> I build tools that argue with their own conclusions before committing.

→ &nbsp;**[mattheo.vercel.app](https://mattheo.vercel.app)** &nbsp;·&nbsp; [mattheogim@gmail.com](mailto:mattheogim@gmail.com) &nbsp;·&nbsp; [LinkedIn](https://www.linkedin.com/in/mattheogim/)

---

One design rule runs through everything here: **the LLM proposes, deterministic code verifies.** Every number, ruling, and payout comes from seeded, replayable engines — the model only gets to coach and narrate.

#### 🛡️ Deterministic gates for LLM output

| | What it does | Status |
|---|---|---|
| **[overclaim-guard](https://github.com/mattheogim/overclaim-guard)** | Overclaim-conservative claim audit: a 7-stage pipeline flagging number inflation, causal upgrades, and hedge removal. LLM judgment sandwiched between deterministic guards. | 🟢 CI runs LLM-free |
| **[research-verification-system](https://github.com/mattheogim/research-verification-system)** | Multi-level paper-citation verification — L1 metadata, L2 claim ↔ source, cross-model reproducibility. | 🟡 In progress |
| **[decision-clearance](https://github.com/mattheogim/decision-clearance)** | Weekly design-change governance: falsifiable critiques, pre-registered changes, 5 role lenses. | 🟡 Framework |

#### 🎲 Deterministic engines + LLM coach

| | What it does | Status |
|---|---|---|
| **poker-coach** | No-Limit Hold'em fundamentals trainer: zero-install browser table with persona NPCs, a seeded TypeScript engine whose `verify` gate re-derives every hand from the action log, plus a Claude coaching loop. | 🔒 Release pending |
| **[TutorAgent](https://github.com/mattheogim/tutor-agent-portfolio)** | Upload notes → Socratic tutoring → ★ wrong-answer tracking → mock exams. A personal learning agent I use daily for my own courses. | 🟢 Daily use |

#### 🤖 Personal agent infrastructure

| | What it does | Status |
|---|---|---|
| **[furniture-agent](https://github.com/mattheogim/furniture-agent)** | Vancouver furniture research agent: taste analysis → wide collection → Tinder-style feedback → personalized recs. Paired with [market-radar](https://github.com/mattheogim/market-radar), a FB Marketplace scanner. | 🟢 Deployed |
| **[yt-playlist-transcripts](https://github.com/mattheogim/yt-playlist-transcripts)** | Extract entire YouTube playlists into clean markdown corpora — yt-dlp backend, raw segments preserved as sidecar, every video accounted for. | 🟢 CLI |
| **[galileii](https://github.com/mattheogim/galileii)** | Anti-friction conversational MCP scheduling assistant. BYOL. | 🟡 npm release soon |
| **[Legalize](https://github.com/mattheogim/legalize-exposure)** | US laws → regulations → obligations → industries → ETFs as a 7-layer ontology. Capital impact of regulatory change, not market prediction. | 🟢 Daily batch |
| **[Athena](https://github.com/mattheogim/meta-architect)** &nbsp;<sub>(meta-architect)</sub> | 17 agents collaborate on a shared blackboard to design software architecture from 13 perspectives — no central God-agent, evidence-graded decisions. | 🟡 Design phase |

---

<sub>📍 Vancouver, BC · CS @ Simon Fraser University · open to interesting conversations</sub>
