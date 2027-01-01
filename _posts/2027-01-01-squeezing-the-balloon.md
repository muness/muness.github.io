---
title: "Squeezing the Balloon"
date: 2027-01-01 15:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Coding agents removed the old bottleneck of turning business rules into code. When teams keep optimizing engineering output anyway, the air rushes straight into domain experts, operations, and verification."
---

Give a strong engineering team coding agents and watch what happens a month later. High performers who already wrote solid code start producing far more of it. Demos show up on day two instead of week six. Pull requests stack up faster than anyone can review, test, or validate them against real records—and then delivery slows down, or stalls altogether, leaving everyone confused.

Eliyahu Goldratt explained why forty years ago in *The Goal*.[^goldratt-1984] Every system has a constraint that governs total throughput: *"An hour lost at a bottleneck is an hour lost for the entire system,"* while *"an hour saved at a non-bottleneck is a mirage."* Think of an organization like a balloon. For decades, everyone assumed the constraint in software was engineering capacity: turning business rules into running code. Coding agents squeezed that end of the balloon flat. When engineering keeps pushing code harder without shifting attention to where the air just went, the bulge slams straight into the people who actually hold domain truth: product owners, subject-matter experts, QA, and operations.

That shift broke the assumptions behind how I used to teach software design. In 2023, I wrote up Rich Hickey's *[Design in Practice](/posts/design-in-practice-writeup/)*, whose six phases (`Describe → Diagnose → Delimit → Direction → Design → Dev`) made complete sense when writing code was slow and expensive, so thinking had to finish on paper before `Dev` started. In December 2025, I added a note to that post—and expanded it in *[Knowledge Work Gets a Reboot](/posts/knowledge-work-gets-a-reboot/)*—because LLMs made generating plans and options cheap while verification stayed hard and non-ergodic mistakes still compounded.

Today that framework needs a second reboot—enough of one that it only borrows from Hickey rather than living inside his outline. Code itself is no longer the scarce step. Once coding stops being the constraint, the hard work is moving with the new bottleneck: discovering what a messy domain actually requires, verifying it without drowning the people who know the answers, and leaving behind artifacts that outlive any single implementation.

[![Squeezing the balloon across three stages: before coding agents pressure bulges in engineering; squeezing engineering narrow with coding agents forces the bulge into SMEs, ops, and verification; moving with the constraint releases the pressure into one narrow subassembly at a time across a shared executable surface.](/assets/img/squeezing-the-balloon.svg)](/assets/img/squeezing-the-balloon.svg)

## One subassembly at a time

The easiest trap after coding gets fast is generating breadth before anyone has verified depth. A team takes a couple of internal documents, turns them into eight automated workflows in a single sprint, hands a review harness to a fraction of one domain expert's week, and steps back: *let us know what looks wrong, and we will fix it.*

Even when the harness works technically, that handoff fails socially and cognitively. You just handed someone who already has a full-time job hundreds of thousands of ungraded records across eight half-baked operations and asked them to tell you which edge cases matter as fast as possible. One operation gets real attention; seven sit untouched without real test cases; engineering drifts off to other tickets while waiting; and partnership quietly collapses back into throwing work over a wall.

Herbert Simon explained why big-bang assemblies lose to staged ones in *"The Architecture of Complexity"* (1962) through the parable of two watchmakers, **Hora and Tempus**.[^simon-1962] Both make fine 1,000-part watches, and both get interrupted constantly by customers calling on the phone. Tempus builds his watch straight through; every interruption causes the unfinished assembly to fall apart, so his chance of finishing without interruption is `(1 - p)¹⁰⁰⁰`, and he goes broke. Hora builds stable subassemblies of ten parts each, then combines ten of those, and so on—so each step only needs `(1 - p)¹⁰` uninterrupted time, and an interruption costs him minutes instead of everything. Simon later showed that **nearly decomposable** systems built from stable intermediate forms evolve orders of magnitude faster than monolithic ones.

Kathy Sierra gives the human side of the same math in *Badass: Making Users Awesome*.[^sierra-badass] Cognitive focus and willpower draw from one scarce pool, so her rule for any tool or workflow is blunt: *"Make sure your users spend their scarce cognitive resources on the right things: context, not tool."* Sierra also maps how people actually get better at hard work across three zones: the **suck zone** (too confusing, so they quit), the **stuck zone** (comfortable on "auto mode," never growing stronger), and the **badass** path where real mastery compounds.

Dumping eight unverified agent workflows onto an overloaded domain expert blows straight through their cognitive budget and traps them in the suck zone. Building **one** slice end-to-end as partners—standing up a single operation, sitting together over real outputs until it hits the threshold that matters, and refusing to spin up operation two until operation one clears the bar—is Hora's watch. It feels slower in week one because you are restraining the coding end of the balloon. It ships far faster because you stop starving the bottleneck.

## Build surfaces to talk through, then capture the work people already do

When teams hit that wall, someone usually says: *"Engineering and product just need to talk more."* That diagnosis is almost always bogus. People are already talking. What they lack is a shared surface to talk *through*.

Daniel Dennett's *Tower of Generate-and-Test* in *Darwin's Dangerous Idea* sharpens why.[^dennett-ddi] Blind Darwinian organisms test variants by dying in the world; Popperian creatures simulate internally so hypotheses die in their stead; and **Gregorian creatures** take a fourth leap: a *"Gregorian creature imports mind-tools from the (cultural) environment; these improve both the generators and the testers."* As Dennett puts it, *"Words and other mind-tools give a Gregorian creature an inner environment that permits it to construct ever more subtle move-generators and move-testers."*

Most teams bolt coding agents onto their workflow as a 100x **move-generator** while keeping a 1x **move-tester**. Upgrading the tester means building concrete, shared mind-tools where engineering, product, and operations look at the exact same reality:

- **Local review surfaces and governed sketches.** In [Replacing the Implementation Without Losing the Decisions](/posts/replacing-the-implementation-without-losing-the-decisions/) and [Delete It!](/posts/delete-the-code-keep-what-we-learned/), I wrote about using [Counterexample-Supplemented Sketches (CESS)](https://github.com/open-horizon-labs/counterexample-supplemented-sketches) so that when a domain expert rejects an output, the correction revises a human-readable sketch and curated regression checks rather than disappearing into a chat patch.[^cess-posts] That review surface is only half the loop; the other half is staying in the room together long enough to classify whether a failure means *"the code broke our rule"* or *"we never agreed on what the right outcome is."*
- **Lightweight emulators fed by dripped-in traffic.** Integration testing has always been brutal because real third-party and internal systems are painful to stand up. Coding agents drop the cost of sniffing real payloads and building disposable emulators that behave closely enough to the real integration to run fast locally.[^building-ai] You do not have to boil the ocean and replay a year of historical logs on day one; turn the tap on, capture new cases as they flow by, and let your test suite grow from real traffic.
- **Scoring from the job ops already does.** Asking an already-buried operations team to grade tens of thousands of candidate outputs as a separate side chore almost never survives contact with deadlines. Better: capture the data *before* they touch it and observe what they actually did with it hours later during their normal work. Their everyday corrections are already noisy labels—imperfect, yes, and vastly more sustainable than inventing a second job nobody has time to do.

Keep the Sierra skill-curve test in mind while building these surfaces. A harness that hides failures and asks a person to click "Approve" on plausible diffs parks them in the **stuck zone**—their judgment atrophies until delayed selection hits. A good Gregorian surface puts real records, traces, and disconfirming checks in front of them so both engineering and domain experts understand the problem better after every cycle than they did before.

## Open the problem space, destructure the mess, and know when to say no to agents

There is another reason fixed twelve-week plans break once coding gets cheap: organizations predict the future by extrapolating from past delivery speeds. When a task that used to take two months drops to a week, a rigid roadmap locks you into building whatever sounded reasonable during a sales call before anyone touched real data.

F. A. Hayek framed why planned answers fail under uncertainty in *"Competition as a Discovery Procedure"*: *"I propose to consider competition as a procedure for the discovery of such facts as, without resort to it, would not be known to anyone, or at least would not be utilized."*[^hayek-1978] You do not know which workflow will actually move the needle, which legacy assumptions are fiction, or where an LLM belongs until you run small probes against reality.

In practice, that turns engineering's role inside out. Instead of faithfully executing a vague specification, you use cheap probes to open up both the solution space and the problem space—and three of the highest-leverage moves rarely look like "put an AI agent in production":

1. **Saying *no* to live agents where deterministic code belongs.** Half the value of early experimentation is proving where an agentic pipeline is the wrong tool—showing what it would cost to make an LLM reliable on a deterministic problem, and redirecting that energy toward fixing the underlying deterministic rules, SQL queries, or upstream bugs that were causing the pain all along. Often, the durable code footprint a year later is almost entirely deterministic, even though coding agents did the heavy lifting during discovery to uncover the patterns and prove what was actually broken.
2. **Destructuring encoded systems into plain facts.** Mature organizations are full of inscrutable artifacts: a monster spreadsheet only one analyst understands, or a single "product name" field that silently encodes a dozen implicit attributes that veterans read on the fly. Neither an LLM nor a deterministic pipeline handles hidden encodings well. Rich Hickey put his finger on the underlying design error in *"The Value of Values"*: **PLOP** (*"place-oriented programming... new information replaces the old information"*) traps state inside mutable places and bespoke conventions instead of conveying *"knowledge via facts."*[^hickey-values] Using agents to pull those hidden attributes out into explicit fields and readable rules—as we did in [The Record Compiler](/posts/the-record-compiler/)—yields more honesty around the problem space and makes downstream work dramatically simpler.
3. **Using temporary configuration knobs to discover conventions, then deleting the knobs.** Turning tangled branching logic into explicit configuration is often the fastest way to have a concrete conversation with domain experts: let them see the levers, adjust them against real records, and settle on what the convention should actually be. Once the convention stabilizes, you frequently do not even need the configuration layer anymore. Keep the learned rule and delete the scaffolding.

## The engineering job that remains

Step back across the three lenses in this series and the pattern is consistent.

In [Taking Things Apart](/posts/taking-things-apart/), the question was **internal structure**: how to use counterfactuals and Alexander's subsystem boundaries to separate accidental coupling from real invariants. In [When Polish and Usefulness Come Apart](/posts/when-polish-and-usefulness-come-apart/), the question was **external ecology**: why cheap build costs unbundle packaged polish from usefulness, trigger a Cambrian explosion of software body plans, and make delayed selection the real definition of slop.

Here, the question is **operating practice** once you are standing inside that shift. Writing code faster at a non-bottleneck is a mirage: if engineering squeezes the coding end of the balloon without moving to where the constraint went, the team just manufactures larger queues for QA, steeper cognitive leaks for operations, and taller weekend skyscrapers of cards for everyone else to clean up.

The engineering job that compounds is quieter and harder to fake: notice where the constraint actually moved, help the people holding domain truth cross it one verified subassembly at a time, turn messy implicit habits into plain facts and executable checks, and leave behind sketches, tests, and shared understanding that remain useful long after the code itself gets thrown away.

## Sources and notes

[^goldratt-1984]: Eliyahu M. Goldratt and Jeff Cox, *The Goal: A Process of Ongoing Improvement* (North River Press, 1984; 3rd rev. ed., 2004), on the Theory of Constraints and why *"An hour lost at a bottleneck is an hour lost for the entire system"* while *"an hour saved at a non-bottleneck is a mirage."*

[^simon-1962]: Herbert A. Simon, ["The Architecture of Complexity"](https://web.mit.edu/6.033/2007/wwwdocs/papers/protected/simon-complexity.pdf), *Proceedings of the American Philosophical Society* 106, no. 6 (December 1962): 467–482 (the parable of watchmakers Hora and Tempus and *nearly decomposable* systems), and "Near Decomposability and the Speed of Evolution" (2000).

[^sierra-badass]: Kathy Sierra, *Badass: Making Users Awesome* (O'Reilly Media, 2015), and her 2012 Business of Software talk ["Building the Minimum Badass User"](https://businessofsoftware.org/2012/11/kathy-sierra-building-the-minimum-badass-user/), on finite cognitive resources / willpower, cognitive leaks, and the suck zone, stuck zone, and badass mastery curve.

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), Ch. 13 (Figure 13.4) on the *Tower of Generate-and-Test* and *Gregorian creatures* importing cultural mind-tools that improve both move-generators and move-testers.

[^cess-posts]: For the full mechanics of Counterexample-Supplemented Sketches (CESS) and Phoenix Architecture's deletion boundary, see [Replacing the Implementation Without Losing the Decisions](/posts/replacing-the-implementation-without-losing-the-decisions/), [Delete It!](/posts/delete-the-code-keep-what-we-learned/), and the public paper and artifacts at [open-horizon-labs/counterexample-supplemented-sketches](https://github.com/open-horizon-labs/counterexample-supplemented-sketches).

[^building-ai]: For concrete examples of lightweight verification harnesses, boundary lints, and reproducible probes across a hi-fi controller, Apple Silicon Linux kernel work, and spreadsheet replacement, see [Building Software With AI](/posts/building-software-with-ai/).

[^hayek-1978]: F. A. Hayek, ["Competition as a Discovery Procedure"](https://contemporarythinkers.org/friedrich-hayek/essay/competition-discovery-procedure/), in *New Studies in Philosophy, Politics, Economics and the History of Ideas* (Routledge & Kegan Paul, 1978).

[^hickey-values]: Rich Hickey, ["The Value of Values"](https://www.infoq.com/presentations/Value-Values) (GOTO Copenhagen / JaxConf, 2012), contrasting Place-Oriented Programming (PLOP), where new information overwrites old state in mutable places, with representing information as immutable values and inspectable facts.
