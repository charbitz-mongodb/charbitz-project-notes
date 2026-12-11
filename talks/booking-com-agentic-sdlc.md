# From AI Coding to the Agentic SDLC: Booking.com's Journey Toward Autonomous Software Delivery

**Speaker:** Valerio Panzica, Senior Technical Product Manager, GenAI for Engineering & Developer Experience, Booking.com
**Event:** AI DevCon NYC 2026, published as the AI Native Dev episode [Models Aren't the Bottleneck Anymore](https://www.youtube.com/watch?v=ZOELVoy5hmc) (2026-12-08, 1:07:44)

The video has three parts:

| Part | Timestamps | Covered in |
|---|---|---|
| Interview with host Simon Maple | `01:30`–`35:20` | [From the interview](#from-the-interview) |
| Conference talk (25 slides) | `35:30`–`56:10` | Sections 1–10 |
| Audience Q&A | `56:10`–`66:40` | [Q&A](#qa) |

> Source note: checked on 2026-12-10 against the video's English auto-captions and the slides as shown on screen. Quoted slide text is reproduced as shown. Where the slide and the spoken figure differ, both are given.

## The talk in one paragraph

Booking.com describes AI-assisted engineering as three phases: **assist** (AI works with me), **delegate** (AI works for me) and **orchestrate** (AI works around outcomes). They are mostly in the delegate phase. Agents can already do the work, and "model capability is not the problem." The bottleneck is confidence that the work is "correct, safe, and aligned with our engineering standards." To build that confidence they invest in an ecosystem of five connected areas: context and service readiness, golden paths and guardrails, verification and recoverability, a common agent platform, and measurement and evidence. The operating model is "centralize the foundations, decentralize the innovation." The strategy is a learning loop: start small, measure and learn, strengthen the ecosystem, build confidence, grant more autonomy, and repeat.

---

## 1. Context and scale (`36:00`)

| Measure | Value |
|---|---|
| Room nights booked in 2025 (Booking Holdings) | 1.2B |
| Founded | 1996 (30th anniversary this year) |
| Engineers | ~4,000 |
| Merge requests | >400K |
| CI pipelines | 2.8M |

Because the company is 30 years old, it is "not starting from a blank page." Its complex legacy systems are being modernized, and AI is speeding that up. At this scale "every small improvement that we can do with AI can have a massive impact." The scale also creates the main challenge: "consistency and adoption."

## 2. Mission and vision (`37:00`)

**Mission, GenAI for Engineering:** *"Empower our engineers with emerging GenAI technologies to accelerate innovation."* The same slide lists the four measurement dimensions that return in Pillar 5: **Speed, Effectiveness, Quality, Impact**.

He called out three phrases from the mission. "Our engineers": the approach is human-centered, and AI gives engineers "superpowers." "Emerging GenAI technologies": the technology changes fast, so the approach has to keep adapting. "Accelerate innovation": go fast and keep a higher quality bar.

**Vision, the agentic SDLC (the "software factory"):** the human defines the intent and outcome, and execution is fully delegated to a set of agents. "The humans stay accountable but fully delegate execution to agents."

```mermaid
flowchart LR
    H(["Human owner / intent"]) --> P
    P["<b>PLAN</b><br/>Understand scope, risk<br/>and dependencies"] --> A["<b>ACT</b><br/>Create / change artifact,<br/>MR, config, tests"] --> V["<b>VERIFY</b><br/>Review / check quality,<br/>risk and compliance"]
    F(["Human approval / feedback"]) -.-> P
    F -.-> V
```

On the slide, the human approves and gives feedback at two points: on the plan and on the verification. Act has no human touchpoint.

## 3. The three-phase path (`38:30`)

```mermaid
flowchart LR
    P1["<b>ASSIST (Copilot)</b><br/>AI works <b>with</b> me<br/><br/>Engineers orchestrate the work<br/>and drive each step"]
    P2["<b>DELEGATE (Agent)</b><br/>AI works <b>for</b> me<br/><br/>Engineers define the outcome<br/>and delegate bounded tasks"]
    P3["<b>ORCHESTRATE (Agentic SDLC)</b><br/>AI works <b>around outcomes</b><br/><br/>Engineers are accountable<br/>for the result"]
    P1 --> P2 --> P3
    style P2 stroke-width:3px
```

In orchestrate, "I do something else and go back … still accountable for the result, but I don't take care about the execution at all." He was direct about progress: "We are not there yet. We are learning, but we are on the right track." In the interview he places Booking.com mainly in the delegate phase, with some teams still only in assist.

## 4. Assist: "Give engineers the best AI tools" (`40:00`)

```mermaid
timeline
    title Assist rollout (all stages backed by training, enablement and metrics)
    2023–2024 : Experiment : Started early : One tool : Early adopters / use cases
    2025 : Scaled adoption : Multiple tools : Cohort evaluation : Monthly → weekly users
    2026 : Consolidate : Focused list of tools : Tier-level cost control : Advanced use cases
```

- **2025:** running cohorts in parallel showed which tools worked for their engineers. The measurement goal moved from adoption to usage: "Are we able to create a habit in which people go back every day to AI?"
- **2026:** a much more focused tool list, cost control "at different levels" so that cost is balanced without stopping innovation, and a start on advanced use cases.
- **Throughout:** training and enablement, delivered with third-party vendors across business units, teams and locations. Metrics ran from day one, first adoption and then daily usage.

**Results (slide "Assist: Results")**

| | Result |
|---|---|
| We ship more | Increased MR throughput |
| Habits formed | ~90% weekly adoption |
| High satisfaction | CSAT on AI dev tools is 96/100, the best CSAT of any developer experience tool |

**"The unit of work changed: from writing code to delegating engineering work."**

## 5. Delegate: domain expertise lives in the teams (`42:30`)

**"Centralize the foundations. Decentralize the innovation."** The slide's aim is to "enable bottom-up innovation around repetitive, bounded, domain-specific work." In his words: "We as central team do not know all the specifics of a specific repository, of a specific task, of a specific technology stack."

```mermaid
flowchart BT
    SF["SHARED FOUNDATIONS"]
    SF --> M["Migrations"]
    SF --> C["Cleanup"]
    SF --> R["Code review"]
    SF --> K["KTLO"]
```

In each example, the domain team that owns the problem built the workflow.

### Modernizing thousands of legacy queries (`43:30`)

The work moves legacy DB queries in the Perl monolith to API platform calls.

```mermaid
flowchart LR
    U["Understand"] --> M["Migrate"] --> V["Validate"] --> G["Generate MR"] --> H["Human review"]
```

**~2 days** of engineering effort per MR before, **~20 min** of agent-assisted work per MR now.

### Feature and experiment cleanup (`44:30`)

Booking.com runs up to 1,000 experiments a day, and stale experiments and feature flags pile up in the codebase.

```mermaid
flowchart LR
    subgraph Before
        direction TB
        O["Old flag"]
        S["Stale check"]
        D["Dead branch"]
    end
    Before --> F["Find"] --> AS["Assess"] --> RM["Remove"] --> T["Test"] --> MR["MR"] --> CR["Clean, reviewable change"]
```

Estimated savings: **up to ~1 day** of engineering work per cleanup.

### Agentic code review (`45:30`)

```mermaid
flowchart LR
    MR["MR created"] --> SC["Security +<br/>software checks"] --> AF["Agent fixes"] --> PR["Pipeline reruns"]
    PR -- "check → fix → rerun" --> SC
```

**"Automate the mechanical checks. Keep human judgment."** A human still reviews every MR.

### Pilot: KTLO reduction (`46:00`)

The pilot covers dependency upgrades, security patching and routine remediation. The slide calls it "the bridge from individual tasks to connected workflows."

```mermaid
flowchart LR
    SL["Slack integration"] -.-> J
    J["Jira"] --> E["Execute"] --> V["Validate"] --> D["Deploy"]
```

The interview fills in the agent side. "Multiple agents … pick up these tickets, triage these tickets, plan and split this into executable tasks, execute it, validate this and deploy to production."

The lesson he drew: "if the task is very well defined, the context is very clear, the agent can go end-to-end without human intervention." The slide puts the **potential capacity opportunity at 30–40%** of engineering time.

## 6. The bottleneck is confidence, so build the ecosystem (`47:00`)

The slides build the argument in three steps: "They can do the work…", then "Model capability is not the problem.", then "The ecosystem builds the conditions for confidence."

> "Models are good enough for us. But the real bottleneck is the confidence that our work is correct, safe, and aligned with our engineering standards."

```mermaid
flowchart LR
    P1["01 Context &<br/>service readiness"]
    P2["02 Golden paths<br/>& guardrails"]
    P3["03 Verification &<br/>recoverability"]
    P4["04 Common<br/>agent platform"]
    P5["05 Measurement<br/>& evidence"]
    P1 & P2 & P3 & P4 & P5 --> C(["Autonomy increases with confidence"])
```

## 7. Pillars 1–3 (`48:30`)

### 1. Make the service legible to agents

```mermaid
flowchart LR
    SC["<b>SERVICE CONTEXT</b><br/>Explicit<br/>Discoverable<br/>Maintained"]
    SC --- A["Product intent"]
    SC --- B["Codebase & architecture"]
    SC --- C["Engineering standards"]
    SC --- D["Ownership & operating history"]
```

Slide footer: **"Engineers define intent and exercise judgment. Agents execute."** In the interview he adds that context is "something that we're still experimenting" with. Well-contained services with clear specifications are much easier to work with. The monolith is the hard case, and splitting it into domains, with a Software Context MCP, is the main response.

### 2. Make the safe path the easy path

Golden paths are "opinionated workflows that implement the Agentic SDLC" at a scale of "thousands of engineers."

```mermaid
flowchart LR
    subgraph B["Clear operating boundaries: which repositories, which systems, which network"]
        direction LR
        I["Intent"] --> P["Plan"] --> A["Act"] --> V["Verify"] --> O["Outcome"]
    end
```

The workflows are **customizable, composable and extensible**: "the golden path is the starting point, but the teams are the ones that really know how to use it for their specific use case." Slide footer: **"Know when to proceed, when to ask and when to stop."**

### 3. Verify the outcome. Recover safely.

| Establish confidence | Respond to failure |
|---|---|
| ✓ Automated tests | 01 Detect and contain |
| ✓ Security & policy checks | 02 Rollback or recover |
| ✓ Outcome verification | 03 Escalate and audit |

**"Less routine human review requires more automated evidence."**

## 8. Pillar 4: a common platform, Agent Fabric (`50:30`)

"As we empower bottom-up innovation, fragmentation was coming everywhere." Agent Fabric is the response: a "Centralized AI Agent & Tooling Ecosystem, unified, scalable, extensible" that centralizes all agents and tools for the whole community. It gives one place to monitor and control cost and security and to observe usage. It launched this year.

| Slide figure | What it is |
|---|---|
| **77+ MCPs** | Connect agents to internal systems and third-party tools (spoken: "more than 70") |
| **1,300+ skills** | "Executable tooling," created by the community in under six months |
| **614+ agents** | "Autonomous workflows," fully delegated tasks running in the cloud (spoken: "more than 600") |
| **209+ profiles** | "Tailored persona contexts," bundles of skills, MCPs and standards |

He used his own role as the example of a profile. A product manager doesn't have to search for what is useful; they start with a predefined set of skills for the job, which they can customize and extend.

**Multi-interface access.** Adoption grew beyond engineers to product managers and designers, who aren't used to a terminal.

| Interface | Slide description |
|---|---|
| CLI | Terminal-first command line tool for rapid local execution and automation |
| Website | Central portal for discovering, configuring and orchestrating Fabric |
| Desktop App | Always-on gateway tray app for seamless background AI integration; installed by default on every laptop |

The Q&A described the components and the order they were built in:

```mermaid
flowchart TB
    subgraph EXP["Experience (built on top)"]
        direction LR
        CLI["CLI"]
        WEB["Website"]
        APP["Desktop App"]
    end
    EXP --> G1 & G2 & G3
    G1["1. MCP gateway<br/>(built first, to stop<br/>teams re-creating MCPs)"]
    G2["2. Skill catalog<br/>+ easy install"]
    G3["3. Agent catalog<br/>+ agent runtime<br/>(which tasks run fully in the cloud)"]
    OBS["Observability & monitoring:<br/>cost, security, usage"]
    G1 & G2 & G3 -.- OBS
```

**Skill quality**, also from the Q&A. The catalog began fully open, which led to fragmentation and repeated skills. Two responses are underway. An **Evals platform** shows a skill's quality, scored "according to different evaluation criteria and judges," while users browse and before they install. A **skill development lifecycle** is still being rolled out:

```mermaid
flowchart LR
    E["Early experiment"] --> C["Used by the community"] --> G["Golden approved<br/>by the central team"]
```

## 9. Pillar 5: measure impact and earned trust (`53:00`)

"We are spending a lot of money. What is the return on investment for that?"

| Is AI creating value? (DX Core4 framework) | | Can we delegate more? (workflow-level evidence for autonomy) | |
|---|---|---|---|
| **Speed** | MR throughput / cycle time | **Task success** | Correct outcome |
| **Effectiveness** | Developer experience index | **Reliability** | Consistent performance |
| **Quality** | Change failure rate | **Intervention** | Exceptions and rework |
| **Impact** | Innovation ratio | **Recovery** | Safe rollback and escalation |

- **Effectiveness:** the DXI combines several inputs from a qualitative survey run periodically.
- **Impact:** how much engineer time goes back to new features and business problems, and how much less goes to toil.
- **Speed (Q&A):** MR throughput is the main proxy. Cycle time comes from Jira completion and lead time for changes, and they track "all the DORA metrics."
- **The trust column:** "If we start building this kind of metrics, we also start building the data that supports the confidence."

## 10. Strategy and takeaways (`54:30`)

"We cannot do it all at once."

```mermaid
flowchart LR
    A["<b>Start small</b><br/>Pilot teams<br/>Use cases"] --> B["<b>Measure and learn</b><br/>What worked?<br/>What broke?"]
    B --> C["<b>Strengthen the ecosystem</b><br/>Context<br/>Platform<br/>Verification"]
    C --> D["<b>Build confidence</b><br/>Better evidence<br/>Clearer boundaries"]
    D --> E["<b>More autonomy</b><br/>Delegate more<br/>Scale proven work"]
    E --> A
```

**3 things to take home**

1. **Experiment, measure, consolidate.** "The learning loop is the strategy. Start small and iterate."
2. **Centralize the foundations. Decentralize the innovation.** "Really leverage the creativity of your engineering community to unlock use cases that you'd never thought about."
3. **Increase autonomy as confidence increases.** "Really focus on the confidence, measure the confidence, build the confidence, and this will allow you to unlock the autonomy."

---

## Q&A

**Who defines golden paths, and where is the split between the platform and domain teams?** (`56:30`) They are building a workflow editor so that teams can create their own workflows. Golden paths are templates for the common cases: Jira to production, bug fixes, security patches, recovery from CI failure. They are still working out how to balance extensibility against standards. The general idea is "an underlying simple framework for them to customize and extend."

**How do you get engineers to share skills rather than keep knowledge to themselves?** (`58:00`) There was a lot of skepticism at the start. Two things helped:

- Continuous training and enablement, with champions in every business unit and location sharing best practices.
- Agent Fabric. One-click installs from the desktop app made skills easy to use. Creators were more motivated because "if it's on Fabric, it's an official skill."

**What are Agent Fabric's components?** (`60:30`) It began with an MCP gateway, because everyone was creating their own MCPs again and again, especially for third-party tools. Next came a skill catalog with easy install, then an agent catalog and agent runtime. Those are the three foundational components, with the CLI, web and local app experience built on top. The next step is building workflows for the orchestrate phase. Cost, security and usage are all monitored.

**How do you guarantee quality across 1,300 community skills?** (`62:30`) The answer is the Evals platform and the skill development lifecycle, described in Section 8.

**Product and design adoption, and velocity tracking?** (`64:30`) Product managers' use took off early this year, though engineering remains the main focus. He sees value in guidance on mapping a PRD to execution, and proficiency within product varies, so training and one-click experiences matter there too. For velocity, see the Speed row in Section 9.

## From the interview

This is a conversation with host Simon Maple, recorded the day after the talk. It covers several things the talk only touches on.

**Rollout and adoption** (`06:00`–`11:30`). Engineering is spread across Amsterdam, Manchester, India, China and Tel Aviv, and teams far from the central team in Amsterdam felt detached. The central team responded by running an AI week in India and visiting each location. Resistance was emotional as well as technical. Senior engineers rejected the tools after seeing them make mistakes, and others worried about their roles or missed writing code. Four things moved people:

- Reassurance that the strategy is human-centered and not about replacement.
- Champions in each business unit showing use cases relevant to that unit.
- Model improvements.
- Leadership support, with conversations grounded in adoption and usage metrics.

**Ticket to production today** (`12:00`). In the general case an engineer picks up the Jira ticket, works with AI tools and skills, and opens an MR. A human always reviews and approves the MR before CI/CD deploys to staging and then production. Zero-touch is limited to KTLO.

**Golden paths in practice** (`14:30`). They start from basic workflows that build standards into each phase: planning, implementation, review, deployment. A Tech Standards team in Central Tech writes the engineering guidelines, and the GenAI for Engineering team implements them as workflows. Rollout goes through engineering managers. "We are just very early in this space."

**Testing** (`19:30`). Booking.com historically relied heavily on A/B testing, and is now building a stronger testing culture. Agents are generating tests. The constraint is environments: without well-isolated environments, end-to-end testing is often manual in a large shared staging environment called DQS. Decoupling the monolith is also how they plan to fix this.

**The code review problem** (`21:30`). More AI-written MRs overloaded review, and the code review score in their DX survey dropped significantly in the March snapshot. They started a company-wide initiative with four parts:

- More agent checks in the pipeline.
- Skills that help authors make MRs easier to approve.
- A fix for the process. MRs were assigned to the owning team rather than to a person, so nobody knew who should review. They are now working to reduce pickup time.
- Identifying low-risk MRs that might not need the extra human step.

"AI accelerates or increases a problem that was already there. It's a problem of processes."

**Accountability shifts by phase** (`26:00`–`29:30`). The human reviewer is the one who approves, but the author has to put in enough effort to make the reviewer's job easy. In assist, the author carries the accountability, because they have the context and effectively review the change before asking for approval. In batch delegate work such as flag cleanup, responsibility moves to the team that owns the flags. "The more we increase autonomy, the more we will have this evolution."

**What blocks trust** (`30:00`–`33:30`). There are human blockers and technical ones:

- Human: emotional confidence in delegating fully, and regulation, compliance and security for critical services. They are working with security, legal and compliance on this.
- Technical: the infrastructure, not the models. That means a reliable CI/CD pipeline, observability, environments that can host and run agents remotely, agents that can work with the Perl monolith, and agent access to their vault.

**Advice** (`33:30`). Run a learning loop. Pick pilot teams that are comfortable with change and share what they learn. Combine a central team with AI teams in each business unit, which are closer to their unit's stack and problems.

---

## Reading notes

These are my connections between parts of the talk. The talk doesn't state them.

**The pillars and the loop are the same model.** Each strengthen-the-ecosystem item on the loop slide (context, platform, verification) is a pillar: 1, 4 and 3. "Measure and learn" is Pillar 5. "Clearer boundaries" in "build confidence" is the operating boundaries of Pillar 2. The five pillars are what the loop improves on each pass.

**Each trust metric has a pillar that moves it.**

| Trust metric (slide) | Pillar that improves it |
|---|---|
| Task success: correct outcome | 1. Context (agents act on legible service knowledge) |
| Reliability: consistent performance | 4. Agent Fabric (one runtime to observe and harden) |
| Intervention: exceptions and rework | 2. Golden paths ("when to proceed, when to ask and when to stop") |
| Recovery: safe rollback and escalation | 3. Verification and recoverability |

**The vision diagram already shows where humans step out.** Humans approve at Plan and at Verify. Pillar 3 ("less routine human review requires more automated evidence") is about replacing the Verify approval with evidence. Golden paths, with their rules for when to proceed, ask or stop, are about replacing the Plan approval with boundaries.

**Autonomy is granted per task class.** KTLO work moves to zero-touch first because it is well-scoped and easy to verify. Feature work still goes through human MR review. The phases describe a class of work, so different classes can be in different phases at once.

**The delegate use cases have the same shape.** Query migration, flag cleanup and KTLO are high-volume, repetitive and mechanically verifiable, and they already have an MR or CI check where the result gets accepted. That combination makes a task a good first candidate to delegate.

**Agent Fabric started with an MCP gateway.** They built the MCP gateway first, to deal with teams duplicating MCPs, and added the skill catalog, agent runtime, evals and lifecycle afterward.

**"Centralize the foundations" is a platform team's charter.** Agent Fabric, the skill lifecycle, Software Context MCPs and golden-path templates are internal developer platform work, and the approach puts agent enablement inside platform engineering.
