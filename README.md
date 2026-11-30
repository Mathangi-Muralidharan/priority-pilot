# Why is deciding what *not* to build so hard?

**PriorityPilot** · a product case study in feature prioritization

🔗 **Try it:** https://mathangi-muralidharan.github.io/priority-pilot/ · 📄 **Docs:** [PRD](docs/PRD.md) · [Research](docs/user-research.md) · [Backlog](docs/backlog.md) · [Interview guide](docs/interview-guide.md)

![PriorityPilot ranked backlog with scores, requesters, statuses and assumptions](docs/screenshot-backlog.png)

> **In one line:** I set out to build a tool that scores features. One user interview showed me that scoring wasn't the hard part, alignment was, so I rebuilt the product around making the reasoning behind every score visible.

---

## 1. The problem

Every product team has more ideas than capacity. Frameworks like RICE (Reach × Impact × Confidence ÷ Effort) exist to rank them, and a spreadsheet can do the math.

So I started with a simple brief: *build a better tool for scoring features.*

Then I asked a product manager how they decide what to build next, and what's hardest about it:

> "The actual scoring can be fairly straightforward, but understanding the customer problem, validating the data, and getting engineering, design, sales, and leadership aligned can take much longer. The hardest decisions are usually the ones where two options both have a strong case."
> — Product Manager (anonymous)

They added that "a spreadsheet is often enough if the criteria and assumptions are clear," and that when an important customer pushes for a feature, the answer is often to "test it or defer it" rather than say yes or no.

That changed the problem I was solving:

| | |
|---|---|
| **What I assumed** | PMs need a faster way to score features. |
| **What I learned** | Scoring is easy. People disagree because they can't see the assumptions behind a score, close calls get decided by whoever argues hardest, and stakeholder requests compete with data with no shared way to talk about it. |
| **New problem statement** | PMs need a way to make prioritization assumptions and trade-offs **transparent**, so decisions are easier to explain, challenge, and defend. |

## 2. Why I cared

In manufacturing, I saw how decisions about what to fix first, which line or which project, were often settled by whoever pushed hardest rather than by shared criteria. As I move into tech product management, I wanted to understand how product teams handle the same problem, and whether a tool could make the reasoning visible instead of the loudest voice.

## 3. What I built

I treated this like a real product cycle, using AI tools to move fast on research, writing, and code so I could spend my time on decisions.

**Discovery → definition → design → build**

1. **Discovery:** asked a PM open questions over LinkedIn, then followed up on the pain points. Notes in [user-research.md](docs/user-research.md).
2. **Definition:** wrote a one-page [PRD](docs/PRD.md) with goals, success metrics, scope, and what I chose *not* to build, with reasons.
3. **Design:** sketched [wireframes](docs/wireframes.png). Every field that came from research is marked in blue.
4. **Build:** vibe coded a working web app (plain HTML, CSS, and JavaScript; no backend, free to host), and tracked the work as [GitHub Issues](https://github.com/Mathangi-Muralidharan/priority-pilot/issues?q=is%3Aissue) with acceptance criteria.

**Every feature traces back to something I heard:**

| What I heard | What I built |
|---|---|
| "I start with the problem, not the feature." | A **"Problem it solves"** field on every item |
| "A spreadsheet is often enough if the criteria and assumptions are clear." | **"Why this score?"** notes, shown in the table and the shared summary |
| A stakeholder pushes for a feature while the data points elsewhere | A **"Requested by"** tag, so the source of each request is visible |
| "We agree to test it or defer it" | **Decision status:** Prioritize, Test, Defer, Rejected |
| "Two options both have a strong case" | **Compare** two features side by side, criterion by criterion |
| Priorities have to be explained to others | **Share summary:** one click turns the ranking and its reasoning into text for Slack or email |
| "The framework matters more than the tool" | **RICE, ICE, and MoSCoW**, plus CSV import/export and no login |

![Value vs. Effort chart](docs/screenshot-chart.png)

## 4. One hard decision: should PMs be allowed to override the score?

This was the trickiest design question in the project.

**The case for blocking overrides:** the whole point of a framework is to stop rankings from being decided by opinion. If anyone can drag an item to the top, the score becomes decoration.

**The case for allowing them:** the PM I spoke to described choosing a stakeholder's request over what the data suggested, *sometimes on purpose*. Real decisions include context a formula can't capture: a contract renewal, a strategic bet, a dependency. A tool that forbids that just gets abandoned for a spreadsheet.

**What I chose:** allow overrides, but **never silently**. Moving an item adds a visible badge ("Overridden · score says #3"), the shared summary calls it out, and "Reset to score order" is always one click away.

**Why:** the problem I'm solving is *transparency*, not *purity*. An override that everyone can see turns a hidden judgment call into a conversation. Frameworks inform; PMs decide.

**What I gave up:** a ranking that's guaranteed to match the formula, and a simpler interface.

Smaller decisions I made along the way:
- **No accounts, browser storage only.** Lets me test the core idea for free and fast. The cost is that data lives on one device, so I added CSV export.
- **No AI-suggested scores.** It would be a flashy feature, but it would hide exactly the assumptions this product exists to expose.
- **Chart quadrants split at the median,** not fixed thresholds, so every backlog gets its own reference point whether its numbers are big or small.

![Comparing two features side by side](docs/screenshot-compare.png)

## 5. The result

**What exists today**
- A working, free, live product: RICE/ICE/MoSCoW scoring, a value vs. effort chart, visible overrides, side-by-side comparison, a share summary, and CSV import/export.
- 13 user stories shipped and 4 on the roadmap, each linked to its research source in [GitHub Issues](https://github.com/Mathangi-Muralidharan/priority-pilot/issues?q=is%3Aissue).
- Scoring math checked against hand calculations in an automated browser test, plus testing on desktop and phone, light and dark mode.

**What I learned**
- **One conversation can be worth more than a week of building.** My first interview didn't refine my idea; it replaced the problem statement.
- **The hard part of a framework is trust, not arithmetic.** Most of the features that matter have nothing to do with the formula.
- **Building with AI changes where the effort goes.** Code took hours, not weeks, so the real work was deciding what to build and what to leave out.

**What's not proven yet (honestly)**
- My findings rest on one PM interview. Before building anything new, I wrote [hypotheses for four kinds of PMs](docs/user-research.md#hypotheses-to-validate-not-interview-data) (big tech, B2B SaaS, startup, AI/technical) and an [interview guide](docs/interview-guide.md) to test them.
- No one outside my own testing has used the app yet. User testing results will go in [feedback.md](docs/feedback.md).

**What's next**
- **v1.1:** changes based on user testing.
- **v2:** stakeholder voting on scores, a shareable read-only link, and sending "Test" items to an A/B test planner to design the experiment.

| Goal | How I'll measure it | Target |
|---|---|---|
| Fast to use | Time to score and rank 10 features | Under 5 minutes |
| Assumptions are visible | Share of features with a "why this score?" note | 60%+ |
| Easier to explain decisions | "Easier to explain priorities than my current tool" (1–5) | Average 4+ |

---

<details>
<summary><strong>Run it yourself</strong></summary>

No install needed: download the repo and open `index.html` in a browser. It runs on any static host (GitHub Pages, Vercel, Netlify). Data stays in your browser.

</details>

Built by **Mathangi Muralidharan**, product management portfolio project.
