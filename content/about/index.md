+++
title = 'About'
showDate = false
showReadingTime = false
showPagination = false
showAuthor = true
+++

## AI makes mistakes. I find out why.

Long before AI, I worked on factory lines. That is where I learned to find out why things go wrong. Today I do the same for AI at TikTok.

Hi, I'm **Chung-Hao (CH) Lee 李崇豪**, based in Sydney.

### Now: TikTok

AI models make a huge number of judgment calls every day, and some of them will be wrong. To know which ones, you need an answer key: cases where the right answer is already known. At TikTok I build it. I break one fuzzy judgment into small, clear questions, have a team of AI agents answer them, and have people check a sample of each batch.

When a model gets one wrong, the next question is why. I led the design of the process and the platform that help trace mistakes to their cause and send them to the team that can fix them. The latest version adds an AI assistant that does the first round of digging, while people make the final call.

### How I got here

I started on a factory floor. At **Pegatron** in Suzhou I ran the line that built Google Home, about two million units a year, and learned that when a product fails, the obvious suspect is rarely the cause. At the **University of Maryland** I mapped where a semiconductor supply chain could break. At **Wistron**, one of Dell's main manufacturers, I brought AI onto the factory floor: AI that read 20B+ machine records to catch failures early, saving $1.2M a year.

Different places, the same work: analysis to find out why, and process so the fix holds. **Product = Analysis + Process.**

### The machines underneath

AI also needs machines to run on. I come to them from hardware manufacturing, where suppliers, process control and finding the cause of a failure were the daily work. For the past two years I've been studying the data centres that house them — power, cooling, where to build, cost and contracts — and writing it up as I go: the 14-part [Data Center 101](/tags/data-center-101/) series, a data-driven framework for where to build data centres in Australia, made at GovHack 2025, a public hackathon, a [daily briefing](https://github.com/lch99310/My_Daily_Digest) I run on data-centre and power-grid news, and essays on the capital behind the build, starting with [Why Global Capital Is Betting on Sydney's AI Data Centers](/posts/sydney-ai-data-center-advantages/).

---

## Experience

### TikTok — Product Operations Manager, Model Operation (AI/ML)
*Sydney · 2025 – present*

My work on TikTok's AI models has two connected parts: the evaluation data that shows whether a model is right, and the Root Cause Analysis (RCA) that explains why when it isn't.

#### AI agents + evaluation pipeline — from 0→1

- Built multi-agent AI systems from scratch to clean and validate data at scale (prompt engineering, multi-agent orchestration, agent loops), producing the high-quality datasets used to evaluate production models.
- Stood up the team's first systematic, repeatable model-evaluation pipeline, reaching ~99% labeling accuracy.

#### RCA process + platform — led both from 0→1

- Designed the end-to-end RCA process from scratch: how issues surface, how the right cases are found, how root cause is analysed, and how each finding is routed to the owning team — algorithm, labeling, engineering, or policy — for the fix.
- Led the design of the platform that puts that process to work: it consolidated data scattered across disconnected systems into one standardized workspace, unifying discovery, investigation, analysis, and issue hand-off in one place. Wrote its product requirements with Engineering, Data, Ops, and Policy.
- Investigation time fell by about 56%, and teams beyond RCA have started using it.
- Evolved through three versions — human checklists → decision trees → RCA Copilot, an AI agent that plans the evidence it needs, retrieves it through purpose-built skills, and helps trace an error to its root cause, with people steering and making the final call.

#### RCA operation

- In the system's early days, ran RCA across every production model — broad coverage while the process was still forming.
- As the RCA platform matured and the operation scaled across the organisation, my scope focused to owning one important model end-to-end in greater depth — improving its accuracy by having one AI agent describe what it sees, another decide, and an arbiter settle disagreements, which keeps the agents from making things up.
- Established a recurring Product–Ops–Policy review that turns root-cause findings into owned fixes — a standing governance forum with named accountability, replacing case-by-case escalation with a systematic feedback loop from risk discovery to downstream ownership.

#### Story Sharing - When the model wasn't the problem

**The goal was not a higher score. It was a score we could trust.**

An important model was making too many wrong calls. The obvious move was to tune the model and watch the score go up. I didn't start there, because the answer key we scored it against wasn't reliable yet. If the answers themselves are inconsistent, a rising score can simply mean the model has got better at copying the mistakes. You celebrate, then ship something worse.

So before touching the model, I fixed the answer key. First, I broke one big judgment into a few smaller questions, each with a clear standard, so two people, or two AI agents, were far more likely to agree. Second, I separated seeing from deciding: one agent only describes what is visible, with no rules in mind, and a second makes the call from that description. A judge that didn't write the description can't invent details to support a conclusion it has already reached. Third, I put people where they matter: instead of re-checking everything, we reviewed a sample of each batch and looked for the mistakes that kept coming back.

The model's accuracy (F1) rose 38%, to above 80%. The more valuable result was the loop itself: the team could now tell whether an improvement was real, explain why it happened, and repeat the method on the next model.

**What looks like a model problem is often a measurement problem. Check the ruler before you tune the machine.**

- *TikTok Spot Bonus Team Award, 2026 Q3*
- *TikTok Spot Bonus Award, 2025 Q4 — for leading the design and rollout of the RCA framework.*

---

### Wistron — AI Project Manager
*Taipei · 2022 – 2024*

- Worked inside **one of Dell's main contract manufacturers** — the supplier side of the hardware supply chain.
- Led a three-phase industrial AI program for Dell laptop manufacturing (smart diagnosis → predictive forecasting → knowledge consolidation) across 6 cross-functional teams and **20B+ machine data records, scaling to 40B+**; also deployed LLMs for log analysis at scale.
- Results: **70% faster debugging · 50% fewer return-to-repairs · $1.2M annual savings.**

---

### Pegatron — Factory Project Manager
*Suzhou · 2018 – 2020*

- Led a 15-person cross-functional team operating the **Google Home** manufacturing line — **2M smart-home devices per year**.
- Owned process control end to end, from circuit-board assembly (SMT) to final assembly and testing (FATP).

#### Story Sharing - Restarting a line when you have no hold on the supplier

**The goal was to get the line running again. Replacing the supplier was never the way to do it.**

A camera part on a line I ran began failing the customer's visual inspection, and we stopped shipping. Fixed cost accrued every day the line stood still.

The part's supplier had been nominated by the customer and held no contract with us: no audit right, no information right, no obligation to explain itself. Our own line checked clean within a week, which put the cause inside a company I had no standing to compel.

A backup supplier could not carry the volume in time. Whatever happened, the incumbent had to come back and supply properly, which meant what I needed was not a substitute — it was something that would make him move. I had nothing that could.

So I built one. I lined up a backup supplier and tested its part for real, alongside the customer's supply-chain team, and kept pressing for the process records. The backup itself was the argument, and it never had to be said out loud. The change history came out: the supplier had switched to a different glue a month earlier, and the new glue gave off vapour during assembly that fogged the inside of the lens. He corrected it, supply stabilised, and the line restarted.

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

- **TikTok Spot Bonus Team Award, 2026 Q3**
- **TikTok Spot Bonus Award, 2025 Q4** — for leading the design and rollout of the RCA framework
- **Dell Outstanding Leadership & Execution Award, 2023** — presented to the Wistron AI Team for the programme I led, signed by Dell's SVP of Worldwide Procurement
- **Wistron Excellent Digital Transformation Project Award, 2023**
- **Springer-published research** — *Baseball Informatics: From MiLB to MLB Debut*; featured in *Maryland Today* · UMD Outstanding Graduate Student Award nomination, 2022
- **Impact Consulting Fellowship, 1st Place (2021)** · Hearst Data Competition, 3rd Place (2022) · Graduate Research Day, 2nd Place (2022)
- VP, Smith Masters Supply Chain Management Association & APICS

*Earlier: Scrum Master certified (2023) · NTHU Dean's List ×3*

---

## Also Built in Public

I tend to solve my own problems by building something, then sharing it in public.

**[Engram](/portfolio/engram/)** — a memory system for my AI: a second AI reviews important answers before I see them, scripted checks run before saving, and a mistake that comes back moves up to a stricter check.

**[From 40 MW to usable capacity](/portfolio/data-center-contract-case-study/)** (in Chinese) — a commercial reading of a public data-centre contract filed with the US SEC.

**[multi-lens-thinking](https://github.com/lch99310/multi-lens-thinking)** — a six-stage AI reasoning pipeline that routes a question through four parallel analytical lenses before answering.

**[WikiPolyDraft](https://github.com/lch99310/WikiPolyDraft)** — an open-source tool for AI-drafted Wikipedia translations. First article: Barangaroo, Sydney.

I also write about how humans and AI should divide the work — [Beyond the Interface: Designing a Common Language for Humans and AI](/posts/beyond-the-interface-designing-a-common-language-for-humans-and-ai/).

