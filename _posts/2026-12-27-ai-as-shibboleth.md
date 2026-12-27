---
title: "AI as Shibboleth"
date: 2026-12-27 08:30:00 -0500
author: muness
toc: true
comments: true
excerpt: "Both AI boosters and AI skeptics turn stance on the tool into a group-membership test, sorting loyalty, authorship, and engineering virtue before anyone inspects the work."
---

Every few weeks, a version of the same post makes the rounds on LinkedIn: software engineering feels broken because AI has inverted our core values. Understand every inch of your system gave way to only the outcome matters. Concise technical communication gave way to AI walls of text. Rejecting arbitrary output metrics gave way to praising lines of code and pull-request counts. Veneration of craftsmanship gave way to agents that do not care about imperfections. The close is almost always a moral warning: *what values are we passing on to the next generation of engineers?*

Right beside it sits the mirror genre: executive memos declaring an `AI-first` operating model, performance rules demanding reflexive AI use, and feed posts bragging about ten parallel agents, token burn, and merged-PR velocity as proof of modernity.

Both posts look like arguments about software or strategy. Most of the time, they are doing something older: turning stance on AI into a **shibboleth**, a verbal marker that sorts insiders from outsiders before anyone has to inspect the work.[^shibboleth]

## Start with what the critics get right

If you push back on the "inverted values" genre too quickly, skeptical engineers hear a hype defense of bad work. So separate the real failures first.

Several complaints in those lists name genuine damage happening right now:

- **Walls of text.** People paste unedited model output into design docs, PR descriptions, and Slack threads, offloading the reading cost onto their teammates.
- **Vanity output metrics.** Leaders and influencers celebrate lines of code, pull-request volume, and token counts while ignoring whether the software is maintainable or solves the user's problem.
- **Deference to the machine.** Engineers accept generated code they cannot explain, skip verification because the output looks fluent, and treat the model as smarter than the person who owns the system.
- **Mindless cloning and tolerance for slop.** Lower generation cost makes it easy to ship half-baked copies and leave edge cases broken because nobody cared enough to finish the job.

None of those habits are good engineering. Anyone pushing back on them is defending real standards.

The sleight of hand happens when a post bundles those real failures with three very different things and blames all of them on AI.

## How real grievances become a tribe test

Look closely at what usually sits next to "walls of text" and "PR counts" in an inverted-values list:

1. **Old management failures rebranded as AI values.** Software engineering never cleanly rejected rushed schedules, arbitrary output metrics, or LOC counting. Teams fought management over those incentives for decades. LLMs did not invent vanity metrics; they made Goodharting cheaper to stage and easier to chart.[^old-failures]
2. **A mythologized golden age where toil proves virtue.** Nobody understood "every inch" of a modern cloud stack, browser, or Linux kernel before coding agents existed. Stack Overflow was not a warm commune. Pre-AI software was full of brittle glue code, copy-pasted snippets, and burnout. Treating delayed gratification and friction as virtues in themselves turns suffering into proof of craft.
3. **Engineering trade-offs flattened into moral decline.** Deciding where to enforce deterministic checks versus where probabilistic search helps, when to prototype for an outcome versus harden for long-term maintenance, and when to focus narrowly on one bug versus run parallel exploration are boundary decisions, not moral collapses.[^building-ai]

Once those four categories sit in one numbered list, the reader nods at the real failures (walls of text, LOC theater, sloppy code) and swallows the tribal conclusion: *real engineers hold the line against AI; people using it heavily have abandoned the craft.*

And the pro-AI feed hands them the ammunition. When boosters brag about parallel agent counts, token burn, and 10× PR volume as badges of competence, they invite the exact mirror response. One camp uses visible AI enthusiasm to signal modernity; the other uses visible refusal and nostalgia to signal integrity.

Both sides are running the same test. Neither test checks whether the system works, who verified it, what invariants hold, or whether users are better off.

## Three arenas where AI becomes a shibboleth

The engineering-values fight is one instance of a wider pattern. Outside pure software craft, `AI` works as a membership test in two other settings: executive hierarchy and creative authorship.

### 1. Executive loyalty tests

Inside companies, a shibboleth often forms without any executive announcing a purity test. It starts when visible enthusiasm starts steering budgets, contracts, headcount, or promotions.

Ludicity's essay ["AI Mania Is Eviscerating Global Decision-Making"](https://ludic.mataroa.blog/blog/ai-mania-is-eviscerating-global-decision-making/) gathers reported cases from sales, consulting, and engineering teams: engineers AI-washing work they completed without an LLM because managers expect visible AI use; token-usage targets pushing people to burn tokens whether or not the output helps; ordinary database migrations acquiring an AI phase so the project clears funding; and executives privately doubting productivity claims they keep affirming in public because contradicting a customer, board member, or peer can threaten a contract or a job.[^ludicity]

Those are anonymous reports and consulting observations, not a prevalence estimate. They do not show how common the pattern is. They do show the mechanism: once repetition becomes safer than an honest account of the work, people repeat the claim whether or not they believe it.

The same pressure crosses the company boundary. A buyer's public AI commitment becomes a procurement requirement. Vendors and consultants echo it because correcting the buyer risks the account. Their pitches come back as validation that the buyer chose the right strategy. Each public artifact narrows what the next person can safely say.

Sometimes the extravagance of the claim is part of the signal. Anyone can agree with a narrow, testable statement like `this tool cut first-draft time on support summaries by half`. Agreement there is cheap: a loyal insider and an independent skeptic can both sign it. Repeating `AI made us 100× more productive` without a baseline, review cost, or downstream outcome puts the speaker's outside credibility at risk, which can make endorsing it a harder-to-fake signal of group commitment.[^strategic-absurdity]

A skeptic may recite the same line anyway because disagreement costs more than compliance.[^preference-knowledge-falsification] A manager who rebukes someone for insufficient enthusiasm signals their own loyalty in the process.[^second-order-signaling] Václav Havel's greengrocer illustrates the ritual cleanly: the slogan in the shop window says less about its literal claim than about the person displaying it (*I know what is expected, and I comply*). Refusal makes the unspoken rule visible and draws sanctions.[^havel-ritual]

```text
public AI commitment
  -> board expectation / buying requirement / vendor promise
  -> each claim narrows what the next actor can safely say
  -> qualification or dissent threatens status, budget, or contract
  -> stronger claims work as sharper loyalty signals
  -> ordinary work gets AI-washed
  -> visible participation looks like consensus
  -> mandate hardens
```

Visible assent runs the loop on its own, so leaders mistake compliance for evidence. Adoption dashboards count mandated use, portfolios count relabeled migrations, and case studies preserve a story that buyer and seller both need.

### 2. Authorship as an authenticity test

Outside formal corporate hierarchy, the shibboleth flips into an argument over origin: *did a person or a model make this?*

When a reader says `that sounds like AI`, they may be pointing at a real defect: generic structure, unsupported claims, padded sentences, fake precision, or missing judgment. Or they may be attacking authorship and demanding proof that a machine stayed out of the room. Once criticism shifts from the artifact to authentication, both camps run matching moves.

On the anti-AI side:

- `Human-written`, `no AI`, and `handmade` become shorthand claims for craft, care, and accountability. Sometimes the claim is earned; sometimes it is packaging.
- Writers, students, applicants, and creators keep draft histories, rough edges, or revision logs to prove human involvement.
- Schools, employers, and platforms adopt detection rituals because they want an enforceable rule, even when the rule punishes style rather than cheating.
- Readers ask `was AI involved?` and stop before asking `is this true, useful, original, or well made?`
- `AI slop` stays useful when it names bad work: false facts, generic structure, missing judgment, broken code, empty words. It breaks when authorship becomes the reason the work is bad. Humans and models can both produce slop.

On the pro-AI side, expect the matching ad hominem:

- `You refuse AI` becomes a way to question someone's competence instead of answering their objection.
- `AI-native`, `AI-powered`, and `built with agents` signal speed and modernity even when nobody has shown the result works.
- Careful human labor gets dismissed as nostalgia, preciousness, or inefficiency.
- Fast output gets treated as capability even when review, integration, and accountability only moved downstream.

Calling work `AI slop` dismisses it as inauthentic. Calling caution incompetence dismisses judgment as resistance. Both moves dodge the questions that actually matter: what was made, how it was checked, who owns it, and whether it holds up.

### 3. Craft and engineering values as a peer test

Among engineers, the shibboleth wears the language of professional identity.

One side posts screenshots of parallel agent terminals, lines of code generated per week, and merged-PR charts to signal that they are building the future. The other side posts lists of "inverted engineering values" to signal that they still care about understanding, determinism, and craft.

Notice what disappears in the crossfire: the actual engineering work.

An engineer who uses coding agents seriously still has to decide where deterministic checks belong (types, invariants, schema boundaries, automated tests, review gates) and where probabilistic generation saves time without weakening the system. They still decide when a throwaway prototype is enough to test a user need and when code has to be rewritten for maintenance.[^building-ai] They still carry responsibility for every line that reaches production.

Meanwhile, an engineer who writes every line by hand can still ship untested abstractions, walls of prose, cargo-culted frameworks, and systems nobody on the team understands. Tool choice never guaranteed judgment before LLMs, and it does not guarantee or erase judgment now.

## Break the test: ask what the claim does

When an AI claim ends an argument too quickly, write it down. Separate what the speaker is saying, what social work the claim is doing, and what question puts the work back on the table.

| Claim | What the claim does socially | Better next question |
|---|---|---|
| `AI-first` | Signals future-readiness before the operating model changes. | Which workflow changed, and what complements now exist: data access, review, governance, skills, maintenance, and trust? |
| `That sounds like AI` | Rejects work by attacking authorship. | What is actually wrong: false claim, padded prose, unsupported evidence, missing judgment, or no defect at all? |
| `AI slop` | Names bad generated work, or dismisses abundant work without reading it. | What failure appeared: false facts, dead code, duplicated logic, missing context, or review burden? |
| `You refuse AI` | Recasts caution as incompetence. | Which constraint would AI change here, and what risk is the skeptic protecting? |
| `Tokenmaxxing` / `10 parallel agents` | Uses visible tool intensity as proof of capability. | Did the system or user outcome improve, or did the meter just run faster? |
| `Human-written` / `no AI` | Asks origin to vouch for quality. | What judgment, verification, care, or accountability does human authorship add here? |
| `Only the outcome matters` | Excuses unmaintainable code by pointing at a demo. | Who maintains this when it breaks, and which invariants are enforced mechanically? |
| `Understand every inch` / `veneration of craftsmanship` | Turns tool refusal and visible toil into proof of virtue. | Which parts of this system actually require deep human understanding, and which parts can be bounded by tests, types, and contracts? |

Inside an organization, breaking a loyalty test takes explicit norms, not just sharper questions. Checking the workflow fails if reporting a bad result costs someone a project, contract, or promotion:

- Collect independent estimates before a group converges on an executive answer.
- Offer a narrower, testable claim that keeps the real work intact. If leadership treats precision as resistance instead of testing the narrower claim, you are looking at a loyalty test.
- Ask whether the project would still earn funding if the `AI` label disappeared.
- Keep model usage visible for cost and capacity, not as a performance or loyalty metric.
- Give teams an explicit path to stop or redesign an AI project without treating that call as disloyalty.
- Require the workflow, owner, review burden, outcome, and failure signal before an AI claim earns budget, headcount, or authority.

## The actual split

The divide that matters is **human judgment, verification, and accountability** versus **unexamined output**, whether that output was typed slowly by hand or generated by ten agents at once.

A shibboleth lets people stop thinking as soon as they hear which side you are on. Refuse the test. Look at the system, ask what changed in the work, and check who owns the result when it breaks.

*This essay grew out of [AI: Token or GPT?](/posts/ai-is-a-general-purpose-token/), which traces how `AI` spreads through corporate strategy and layoff narratives faster than firms absorb the technology. For how dashboards and token leaderboards capture teams, see [When AI Usage Becomes the Goal](/posts/when-ai-usage-becomes-the-goal/). For where displaced human work actually goes, see [When AI Changes the Work, the Complements Change Too](/posts/ai-changes-the-complements/).*

## Sources and notes

[^shibboleth]: The term comes from Judges 12:5–6, where Gileadites identified Ephraimites at the Jordan River crossings by asking them to pronounce the word *shibboleth*; Ephraimites pronounced the opening sound differently and were singled out on the spot. In modern usage, a shibboleth is any word, custom, or stance whose primary function is signaling group membership rather than conveying substantive information.

[^old-failures]: I wrote a shorter note on this pattern in response to the "AI mania" debate: executives announcing priorities as strategy, counting activity as progress, treating output as finished work, and treating skepticism as disloyalty are old management failures that LLMs merely make easier to stage and measure. See [AI: Token or GPT?](/posts/ai-is-a-general-purpose-token/) and [When AI Usage Becomes the Goal](/posts/when-ai-usage-becomes-the-goal/).

[^ludicity]: Ludicity, ["AI Mania Is Eviscerating Global Decision-Making"](https://ludic.mataroa.blog/blog/ai-mania-is-eviscerating-global-decision-making/), July 18, 2026, draws on the author's sales work, consulting engagements, and professional conversations to describe AI-washing, token-usage gaming, funding purity tests, and executives who privately doubt claims they repeat publicly. The examples are mostly anonymous and should be read as reported observations that reveal a possible mechanism, not as a representative survey of organizations or proof of global prevalence.

[^strategic-absurdity]: Daniel Williams, ["Signalling, commitment, and strategic absurdities"](https://www.repository.cam.ac.uk/items/bd984446-5f22-4038-854b-3b8a9669547b), *Mind & Language* 37, no. 5 (2022): 1011–1029, calls this the `strategic absurdity hypothesis`: conspicuous endorsement of a belief outsiders regard as absurd can signal ingroup commitment when doing so damages the speaker's outside reputation and makes defection harder. Williams offers a theoretical model and testable predictions, not evidence that every extravagant claim functions this way. His main case is sincere endorsement; corporate AI cases may instead involve deliberate recitation without belief. Implausibility adds signal value only under particular incentives; it is not a general law.

[^preference-knowledge-falsification]: Timur Kuran, [*Private Truths, Public Lies: The Social Consequences of Preference Falsification*](https://doi.org/10.2307/j.ctvt1sgqt) (Harvard University Press, 1995), especially pp. 3–5, 22–44, 60–83, and 157–175, separates private from public preference and explains how reputational pressure can sustain apparent public support. His related term `knowledge falsification` fits when someone repeats a factual claim they privately judge false; `preference falsification` applies when they publicly support a mandate they privately oppose. This explains why apparent consensus may not reveal private judgment; it does not establish that everyone is privately skeptical.

[^second-order-signaling]: Julien Lie-Panis and Jean-Louis Dessalles, ["Runaway Signals: Exaggerated Displays of Commitment May Result from Second-Order Signaling"](https://doi.org/10.1016/j.jtbi.2023.111586), *Journal of Theoretical Biology* 572 (2023): 111586, model a feedback loop in which sanctioning non-signalers can itself signal compliance, stabilizing uniform displays and driving up their cost. This is a formal model and simulation, not field evidence that corporate AI claims generally follow the pattern. It supports the narrower possibility that a loyalty test can escalate without anyone designing it.

[^havel-ritual]: Václav Havel, ["The Power of the Powerless"](https://www.nonviolent-conflict.org/wp-content/uploads/1979/01/the-power-of-the-powerless.pdf), written in 1978, trans. Paul Wilson, sections III–VI (1985 ed., pp. 27–40). Havel's greengrocer displays the slogan not primarily to assert its literal content but to show that he knows and accepts the expected ritual. Each display helps form a public panorama that reproduces the expectation; refusal brings sanctions. This essay borrows that feedback mechanism only. An employer can impose career and reputational costs, but an ordinary company is not Havel's post-totalitarian state and does not command an equivalent apparatus of political repression.

[^building-ai]: See [Building Software With AI](/posts/building-software-with-ai/) for three worked examples (a hi-fi controller, Apple Silicon Linux kernel work, and a spreadsheet replacement), including where deterministic checks and architecture boundaries belong around LLM-assisted code and when rewriting beats patching.
