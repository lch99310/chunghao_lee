+++
title = 'About'
showDate = false
showReadingTime = false
showPagination = false
showAuthor = true
+++

## When AI makes the wrong call, I find out why.

I learned this work on factory lines, long before AI. Today I do it for AI at TikTok.

Hi, I'm **Chung-Hao (CH) Lee 李崇豪**, based in Sydney.

### Now: TikTok

AI models make a huge number of judgment calls every day, and some of them will be wrong. At TikTok I built the process and the platform that find those mistakes, trace each one to its cause, and send it to the team that can fix it. It has cut investigation time by about 56%. Its third generation, RCA Copilot, is an AI agent that does the first pass while people make the final call.

I also build the answer key. To know whether a model is right, you need cases where the right answer is already known. I built the AI pipeline that produces them, labeled at ~99% accuracy and used to test the models in production.

### How I got here

I started on a factory floor. At **Pegatron** in Suzhou I ran the line that built Google Home, about two million units a year, and learned that when a product fails, the obvious suspect is rarely the cause. At the **University of Maryland** I mapped where a semiconductor supply chain could break. At **Wistron**, one of Dell's main manufacturers, I brought AI onto the factory floor: models reading 20B+ machine records to catch failures early, saving $1.2M a year.

Different places, the same work: analysis to find out why, and process so the fix holds. **Product = Analysis + Process.**

### The machines underneath

AI also needs machines to run on. For the past two years I've been studying the data centres that house them — power, cooling, siting, cost and contracts — and writing it up as I go: the 14-part [Data Center 101](/tags/data-center-101/) series, a data-driven siting framework for Australia built at GovHack 2025, a [daily briefing](https://github.com/lch99310/My_Daily_Digest) I run on data-centre and grid news, and essays on the capital behind the build, starting with [Why Global Capital Is Betting on Sydney's AI Data Centers](/posts/sydney-ai-data-center-advantages/).

---

## Experience

### TikTok — Product Operation Manager, Model Operation (AI/ML)
*Sydney · 2025 – present*

I own Root Cause Analysis for TikTok's AI safety models — the process, the platform, the models that evaluate it, and the day-to-day operation that keeps production models improving.

#### RCA process + platform — built both from 0→1

- Designed the end-to-end RCA process from scratch: how issues surface, how the right cases are found, how root cause is analysed, and how each finding is routed to the owning team — algorithm, labeling, engineering, or policy — for the fix.
- Built the platform that operationalizes that process: consolidated data scattered across disconnected systems into one standardized workspace, unifying discovery, investigation, analysis, and issue hand-off in one place. Authored 15+ PRDs across Engineering, Data, Ops, and Policy.
- Cut end-to-end RCA time ~56% across the core team; 40+ active users, 10,000+ monthly queries, adoption spreading beyond RCA to adjacent functions.
- Third generation, RCA Copilot: an AI agent that plans the evidence it needs, retrieves it through purpose-built skills, and traces every model error to a single root cause — humans steering via human-in-the-loop. Evolved from human checklists → decision-tree attribution → agent platform.

#### AI model building + evaluation pipeline — from 0→1

- Built AI models from scratch to clean and validate data at scale (prompt engineering, multi-agent orchestration, agent-looping), producing the high-quality datasets used to evaluate production models.
- Stood up the team's first systematic, repeatable model-evaluation pipeline: 62 iterations at ~99% labeling accuracy over 13 batches.

#### RCA operation

- In the system's early days, ran RCA across every production model — broad coverage while the process was still forming.
- As the RCA platform matured and the operation scaled across the organisation, my scope focused to owning a high-priority safety model end-to-end in greater depth — raising that model's F1 score 38% (to 80%+) through multi-agent orchestration with an arbiter agent and describe-then-verify hallucination control.
- Established a recurring Product–Ops–Policy review that turns root-cause findings into owned fixes — a standing governance forum with named accountability, replacing case-by-case escalation with a systematic feedback loop from risk discovery to downstream ownership.

#### Story Sharing - Making "why did the model get this wrong?" answerable at scale

**The goal was never to analyse more cases. It was to make every analysis end in a fix that someone owned.**

When a model made a wrong call, the evidence for why sat in several disconnected systems, and a finding was only worth something if it reached the team that could act on it.

I started with the process, not the tool. First a checklist, so every investigation asked the same questions in the same order. Then a decision tree, so each case ended at one root cause instead of a list of possibilities. Only once the method held did I build the platform around it: one workspace for discovery, investigation and hand-off, with every finding routed to the team that owns the fix — algorithm, labeling, engineering or policy. The third generation, RCA Copilot, lets an AI agent do the first pass while people make the call.

Investigation time fell by about 56%, and the platform now serves 40+ users and 10,000+ queries a month, including teams outside RCA.

**A tool only scales a method that already works. Build the method first; then automate it.**

*TikTok Spot Bonus Award, 2025 Q4 — for independently leading the RCA platform with strong ownership and cross-functional delivery.*

---

### Wistron — AI Project Manager
*Taipei · 2022 – 2024*

- Worked inside a **global Tier-1 ODM for Dell** — the supplier side of the hardware supply chain.
- Led a three-phase industrial AI program for Dell laptop manufacturing (smart diagnosis → predictive forecasting → knowledge consolidation) across 6 cross-functional teams and **20B+ telemetry records, scaling to 40B+**; also deployed LLMs for log analysis at scale.
- Results: **70% faster debugging · 50% fewer return-to-repairs · $1.2M annual savings.**

---

### Pegatron — Factory Project Manager
*Suzhou · 2018 – 2020*

- Led a 15-person cross-functional team operating the **Google Home** manufacturing line — **2M AIoT units per year**.
- Owned end-to-end **SMT + FATP** process control on the factory floor.

#### Story Sharing - Restarting a line when you have no hold on the supplier

**The goal was to get the line running again. Replacing the supplier was never the way to do it.**

An optical module on a line I ran began failing the customer's cosmetic inspection, and we stopped shipping. Fixed cost accrued every day the line stood still.

The module supplier had been nominated by the customer and held no contract with us: no audit right, no information right, no obligation to explain itself. Our own line checked clean within a week, which put the cause inside a company I had no standing to compel.

A second source could not carry the volume in time. Whatever happened, the incumbent had to come back and supply properly, which meant what I needed was not a substitute — it was something that would make him move. I had nothing that could.

So I built one. I qualified a second-source module for real, alongside the customer's supply-chain team, and kept pressing for the process records. The qualification itself was the argument, and it never had to be said out loud. The change history came out: the supplier had switched adhesive vendors a month earlier, and the new adhesive outgassed during vacuum assembly and condensed inside the lens. He corrected it, supply stabilised, and the line restarted.

**When you have nothing that makes a counterparty move, build it. Leverage is manufactured before the conversation, not discovered during it.**

---

### University of Maryland — Supply Chain Analyst & Research Assistant
*College Park · 2020 – 2022*

- Owned the semiconductor portion of a supply-chain risk study, mapping single points of failure using public data only.
- Research became the **Springer-published** *MiLB → MLB promotion prediction model*, featured in *Maryland Today*.

*Earlier: Substitute Military Service at Taoyuan International Airport (2016 – 2017) — honorably discharged with a Ministry of the Interior certificate of merit.*

---

## Education

**MBA + MS Information Systems** — University of Maryland, College Park (2020 – 2022), Smith Fellow Scholarship
MBA major in Supply Chain Management; MS in Information Systems with a machine-learning focus — the two halves I still use together.

**BS + MS** — National Tsing Hua University, Taiwan

---

## Selected Achievements

- **TikTok Spot Bonus Award, 2025 Q4** — for leading RCA Copilot 0→1
- **Dell Outstanding Leadership & Execution Award, 2023** — presented to the Wistron AI Team for the programme I led, signed by Dell's SVP of Worldwide Procurement
- **Wistron Excellent Digital Transformation Project Award, 2023**
- **Springer-published research** — *Baseball Informatics: From MiLB to MLB Debut*; featured in *Maryland Today* · UMD Outstanding Graduate Student Award nomination, 2022
- **Impact Consulting Fellowship, 1st Place (2021)** · Hearst Data Competition, 3rd Place (2022) · Graduate Research Day, 2nd Place (2022)
- VP, Smith Masters Supply Chain Management Association & APICS

*Earlier: Scrum Master certified (2023) · NTHU Dean's List ×3*

---

## Also Built in Public

I tend to solve my own problems by building something, then open-sourcing it.

**[multi-lens-thinking](https://github.com/lch99310/multi-lens-thinking)** — a six-stage AI reasoning pipeline that routes a question through four parallel analytical lenses before answering.

**[WikiPolyDraft](https://github.com/lch99310/WikiPolyDraft)** — an open-source tool for AI-drafted Wikipedia translations. First article: Barangaroo, Sydney.

I also write about how humans and AI should divide the work — [Beyond the Interface: Designing a Common Language for Humans and AI](/posts/beyond-the-interface-designing-a-common-language-for-humans-and-ai/).

