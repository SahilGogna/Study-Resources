# Forward Deployed Engineering: Scoping Guide

**ORU Masterclass with Adnaan Khan (KPMG AI Lab)**

Use this guide alongside the slide deck "FDE Scoping". The deck gives you the frames. This guide adds what Adnaan said around them, the examples he used, and the answers he gave to questions from the room.

---

## At a glance

- An FDE (forward deployed engineer) solves a real customer problem inside the customer's own environment, then makes sure people actually use the solution.
- Building is cheap now. Knowing what to build is the hard and valuable part.
- Scoping follows four questions, in order: **The Job, The Unknowns, The Test, The Proof**.
- Always start with a small, safe pilot. Never roll out to everyone at once.
- Evals are the most underrated skill in AI work. Learn them.
- The interview process for these roles is shifting toward case studies and live scoping simulations, not just technical rounds.

---

## 1. What is an FDE?

The term was coined by Palantir. Their idea: instead of just training customers, embed engineers inside the customer's company and have them adopt the product by building on top of it.

The deck sums up the role in three jobs:

1. **Deliver.** Solve a hard customer problem for real.
2. **Teach product.** So the next customer's win is repeatable.
3. **Teach research.** So the models get better at the hardest problems.

Adnaan's addition: **change management** is the part people miss. If nobody uses what you built, your time was wasted, however good the solution is.

### Two types of FDE roles in the market

| Type | What it looks like |
|---|---|
| **Product-side FDE** | Works at an AI company. Helps clients integrate the company's product into their systems and workflows, often with custom builds. |
| **Enterprise-side FDE** | Works inside a traditional company (KPMG hired about 10 recently). Tools like Codex, Claude Code and ChatGPT are already deployed, but few people know how to apply them to real processes and move work faster. |

Both types are in high demand. Traditional companies are hiring for these roles too, not only AI companies.

### Why this matters now

- Enterprise workflows are messy: many people involved, legacy systems, unclear ownership.
- Putting AI on top of a messy process makes the mess bigger and more expensive.
- Handing every employee an AI tool license is costly and creates security headaches. Someone has to work out where AI actually fits.

### A cautionary story: the $40,000 weekend

An intern on Adnaan's team ran an agent in "goal mode" (the agent keeps going until the task is done). The goal was a 100% match on a conversion task. A 100% match was not actually feasible. About 98% was reachable in a weekend. The run produced a **$40,000 bill over two days**.

Lesson: unclear success criteria plus an autonomous agent gets expensive fast. Scoping includes knowing what "done" realistically means.

---

## 2. Why scoping matters

> **Building is cheap now. Knowing what to build isn't.**
> Scope badly, and AI just helps you build the wrong thing faster.

You can build something in 15 minutes today. It will probably not be good, but it will be enough to start. That is exactly why the thinking before the building matters more than ever.

### Not every problem needs AI

- Traditional software is **deterministic**: same input, same output, every time.
- AI is **probabilistic**: the model predicts the next token, so outputs can vary.
- Many problems are better solved with a plain script. Part of an FDE's job is saying so.

Adnaan's blunt observation: **about 99% of the time, people don't know what problem they actually want solved.** They say "I want an agent for this" without having defined the problem.

---

## 3. What is good scoping?

Good scoping lands in the sweet spot where a problem is painful, valuable and feasible.

### The value formula

```
Value = Pain × Frequency × Impact × Feasibility
```

| Factor | The question to ask |
|---|---|
| **Pain** | Does it really hurt? |
| **Frequency** | Does it happen often? |
| **Impact** | Does the business care? |
| **Feasibility** | Can we actually do it? |

**Any zero makes the whole thing zero.** A painful problem that happens once a year, or a valuable one that is not feasible, is not a good first project.

### Field rules (from the deck)

1. **Start messy.** Sketch the workflow even if it is wrong. Fresh eyes are a strength.
2. **Ask the experts.** Show your sketch to the people who do the work and let them correct you.
3. **Measure, don't guess.** When people disagree, find something you can count.

Feeling lost is part of the job. Enterprises are messy, so scoping always starts in fog.

### How Adnaan starts a scoping conversation

- Ask: **What does good look like to you?**
- Ask for measurable KPIs to compare against.
- Pin down the **inputs** and the **expected outputs**.
- **Whiteboard first, no computers.** Write the problem down with everyone in the room so all stakeholders get on the same page. People are often surprised to learn a problem is bigger, or different, than they thought.
- Ask about the output format, not the tool. The answer might be a CSV, an Excel file or a dashboard. It does not have to be an agent.

---

## 4. The method: four questions, in order

| # | Step | Question | Notes |
|---|---|---|---|
| 1 | **The Job** | What outcome do they really need? | Not the tool they asked for. |
| 2 | **The Unknowns** | What could change the plan? | Find it before you build. Look for dependencies on other systems or organizations. |
| 3 | **The Test** | What is the smallest safe pilot? | Small enough to learn fast. |
| 4 | **The Proof** | How do we know it worked? | One win metric, plus one thing that must not get worse. |

### Why a pilot, always

You cannot roll a solution out to everyone in one go. Things will break in production. You don't know what users will do, and you don't know what the model will produce. Start small, learn, then widen.

---

## 5. Worked example: Skyway Airlines

**The CTO's request:**

> "When a flight is delayed, every passenger who'll miss a connection should land with a new itinerary and a clear update."

It sounds clear. But nobody could answer three things: **Who counts? What is "better"? Who approves?**

### Questions the room raised

- What is the current process?
- How often does this happen?
- How frequent are the connecting flights?
- What availability will there be, and how do we prioritize premium and business-class passengers?

### Questions Adnaan pushed people toward

- **What does "clear" mean, and clear for whom?** The passenger, the pilot, the operations team, the next leg of the journey? "Clear" means different things to different people.
- **What are the guardrails?** Nobody had asked about data privacy, safety or approvals yet.
- Will an itinerary on landing actually make passengers happier? We don't know yet.

### What three interviews revealed

| Stakeholder | What they said | So... |
|---|---|---|
| **Engineering** | "Passenger data can't leave our systems." | We can't automate everything. |
| **Product** | "We have a hunch, not evidence." | We don't know yet what makes people happy. |
| **Operations** | "A delay doesn't always mean a missed connection." | A human approves each change. |

### Reframing the request

- **What they asked for:** Auto-rebook every delayed passenger.
- **The real job:** Restore confidence, without making things worse.

### The first pilot

1. **Protect.** Hide passenger details before any data leaves their systems.
2. **Assist.** AI suggests a new route. Operations approves it before anyone is told.
3. **Learn.** A quick AI survey shows which recovery actually feels better.

| | |
|---|---|
| **Boundary** | 4 weeks, 1 hub, domestic flights, simple cases only |
| **Win** | Passengers rebooked before landing (Adnaan's example target: around 95%) |
| **Guardrail** | Zero harmful rebookings (for example, people sent the wrong way or luggage misplaced) |

Adnaan noted this mirrors a real airline project he has worked on.

---

## 6. The scoping game: Asterion Dynamics

**The brief from the VP of Engineering:**

> "Our embedded-systems business needs to grow, but our core software is holding us back. Engineers are frustrated. Maybe AI could help?"

**Your mission:** work out what you need to learn before recommending a first project.

### Good questions raised in the session

- What does "growth" look like here?
- How exactly is the current software holding the business back?
- What are the engineers' frustration points?
- What does good look like?
- Which pain point should AI focus on?
- What do you expect AI to solve, and what level of risk and involvement do you want?
- What are the top three features engineers are asking for?

### Round 1: Meet Evan (Senior Engineering Manager)

Evan is in the weeds on how work really happens. Try asking:

- Where do engineers lose the most time?
- How often does it happen, and to how many people?
- What does it cost the business?
- What have you already tried?

### Round 2: Meet Mira (Senior Staff Engineer, Embedded Runtime & Positioning)

Mira knows the technical workflow. Try asking:

- Walk me through that workflow, step by step.
- What must never break?
- What data or code can we actually use?
- How would you measure "better"?

### The 30-second pitch

Fill in four blanks:

> **THE JOB:** We'll help *who* with the real job *what*.
> **THE TEST:** First, we'll test the smallest pilot *what*.
> **THE WIN:** It works if *this metric* improves...
> **THE GUARD:** ...and *this* doesn't get worse.

### Debrief questions

1. Which question changed your scope the most?
2. What risk is still left? (Adnaan noted risk was under-covered in the room.)
3. Is this the smallest test that still convinces?

### A note on asking questions

The host and Adnaan both stressed that asking questions is one of the most important parts of an FDE's job. Don't hold back. Adnaan's view: it is better to ask a clumsy question than to build something useless.

---

## 7. Bad AI ideas: spot what went wrong

Each of these technically "works" and still fails the customer. For each one, ask: **what went wrong, the job, the metric or the guardrail?**

| Company | Goal | Terrible idea | What went wrong |
|---|---|---|---|
| Toy company | Reach more customers | An AI that emails every parent on Earth, every day | The metric (reach) is met, but the guardrail (customer goodwill) is destroyed |
| Theme park | Fewer complaints about ride waits | An AI that shows shorter (fake) wait times | Gaming the metric. Trust and the real job (shorter waits) are ignored |
| Online retailer | Reduce product returns | An AI that auto-rejects every return request | Returns drop, but the customer's actual problem is unsolved |

**Lesson:** a metric can be hit while the real job is missed. That is why every pilot needs a guardrail metric.

---

## 8. From scoping to building

After scoping, you build. Adnaan described two build paths:

1. **Use existing tools and redesign the workflow around them.**
2. **Build custom solutions:** agents, web apps, skills and so on.

The choice depends on what you have access to, what the customer wants and what success looks like to them.

---

## 9. Evals: the skill to learn

Adnaan's strongest advice: **if there is one area of AI to learn properly, learn evals.** There are not enough people who understand them, and they are central to how AI products work.

### What are evals?

Traditional software has tests because outputs are deterministic. AI outputs are probabilistic, so you need a different way to check quality. Evals (evaluations) measure how close an AI system's behavior is to what you want, and help **reduce drift** between expected and actual output. You can never eliminate it fully.

Example: you build a chatbot and it must never give your competitors' information. An eval checks that, across many conversations.

### One common approach

1. Work with a domain expert to build a **golden dataset**: examples of what good output looks like.
2. Compare your AI tool's outputs to that dataset.
3. With 10 to 100 outputs, you can review by hand.
4. With thousands, write scripts, including **LLM-as-judge** setups where another model scores the output.

---

## 10. Taking it to production

A question from the room: evals work in testing, but production adds new variables. What do people miss?

### Adnaan's approach: staged rollout, like normal software

His team built an agent to produce consulting decks that meet the firm's branding and quality standards:

1. Start by **building skills**, as many as needed, and bundle them into a plugin.
2. Release to a **pilot of about 25 people** from different parts of the business, whose only job is to test edge cases. This surfaced around **100 issues** the team would not have found otherwise.
3. Fix and refine, then widen to **50**, then **100**.
4. Keep running **continuous evals** and **review traces** (the record of what the model did and why) to find places to make behavior more deterministic.

### Make the predictable parts deterministic

Rather than having the model write slide code from scratch each time, the team built **deterministic components for about 300 slide templates**. The slide engine just picks the right one. Result: roughly **20% lower cost** and faster output.

### Another cost example

Adnaan was using Claude to edit videos, and most usage went to Claude reviewing its own work frame by frame. He moved the "is this frame correct?" check to a cheaper decision API. The projected API cost dropped from about **$197 to $48**.

**Takeaway:** use the model where judgment is needed, and use deterministic or cheaper tools where the task is predictable.

---

## 11. Handling data and security concerns

Companies want AI but are nervous about exposing data. Adnaan's experience:

- **Many people formed their opinion of AI from early tools** (2022 to 2023), which were much weaker. That impression stuck.
- **Most people, including executives, have never gone beyond the chat window.** Few have tried desktop apps, agentic harnesses like Codex or Claude Code, or computer use (the model operating your computer for you). Once people see what current tools can do, their view changes.
- **Security teams are defensive by design.** Their default is to block first and enable later.
- **A sandbox helps.** The KPMG AI Lab acts as a siloed space where people can experiment without security locking everything down. Security completes its risk analysis in parallel, and proven ideas get rolled out more widely.

---

## 12. Proof of value: examples from the session

Quantified wins are how FDEs measure success.

| Project | Before | After |
|---|---|---|
| Financial risk management software | $300,000 per year license | Replaced with three skills built in Codex |
| Researching 60,000 companies | 4 interns for 4 weeks (about 4 months of effort) | About 15 minutes, by connecting the data platform's MCP to Codex or Claude Code |
| Consulting deck generation | Inconsistent output | Standards-compliant output, roughly 20% cheaper |

On measuring his own success, Adnaan said it varies by project, and time saved is a big factor. Each day looks different because one big problem usually breaks down into smaller ones.

---

## 13. Breaking into FDE roles

### What the role is

Adnaan's description: a **Venn diagram of a product manager, a consultant and an engineer**, doing all three at speed. It also involves business development and process redesign.

### Pay (as Adnaan described what he is seeing in the market)

- Some AI-lab FDE roles reportedly pay in the **$300K to $400K** range.
- In Toronto, he is seeing roles from roughly **$120K to $130K and above**.
- Many startups are hiring for these roles.

These are his observations, not guarantees. Check current job postings yourself.

### Minimum skills to put on a resume

- A working understanding of **how AI works** and its core concepts.
- Familiarity with **MCP, CLI and APIs**.
- **Python**, enough to build and debug.
- Hands-on experience with tools like **Codex and Claude**, and what you can build with them. You don't need to know how to train models.
- Anything you'd put on a PM resume: scoping problems, building solutions, shipping things, **whatever you've built, no matter how small**.

### The interview process Adnaan is seeing

1. **Technical round:** basic Python.
2. **Take-home case study:** build a solution to a problem you or your friends face, using whatever tools you like, and show it.
3. **Live simulation:** you get on a call with a team that has a real problem. They won't hand you the scope. You have to scope it, build while on the call, and get them to adopt it.

**How to prepare:** practice scoping real problems out loud, build small projects that solve real workflow pain, and be ready to explain your questions and trade-offs, not only your code.

---

## 14. Take this home: from fog to a plan

Three moves:

1. **Job.** Find the business problem and the outcome people really need.
2. **Evidence.** Agree on the metric, the users, the workflow and who decides.
3. **Pilot.** Only what must be true now. Everything else waits for phase two.

> **Scope the job before the solution.**

---

## Quick reference

**Scoping checklist**

- [ ] Can I state the real job, not just the requested tool?
- [ ] Do I know who counts, what "better" means and who approves?
- [ ] Have I interviewed engineering, product and operations (or their equivalents)?
- [ ] Do I know the data and security boundaries?
- [ ] Is the pilot small, time-boxed and safe?
- [ ] Do I have one win metric and one guardrail metric?
- [ ] Do I have evals ready to check quality?
- [ ] Is there a plan for getting people to actually use it?

**Questions to keep handy**

- What does good look like to you? How would we measure it?
- What are the inputs, and what output do you expect?
- Where does the time go today? How often? For how many people? At what cost?
- What have you already tried?
- Walk me through the workflow, step by step.
- What must never break?
- What data or code can we actually use?
- What could change this plan?
- Who approves, and who is affected?

---

## Practice prompts

1. Pick a workflow problem at your own company or in your life. Write the four-step scope (Job, Unknowns, Test, Proof) in 30 seconds.
2. Take the Skyway example and write three more stakeholder questions the room did not ask.
3. Think of a "terrible AI idea" for a business you know. Name whether it fails on the job, the metric or the guardrail, then fix it.
4. Build a small golden dataset of 10 examples for any chatbot or prompt you use, and check how consistent the outputs are.

---

## Credits

Session led by **Adnaan Khan**, KPMG AI Lab, as a masterclass for the ORU community. Adnaan shared the slide deck for community learning. Please keep it within the community and do not redistribute it elsewhere.
