---
title: "Squeezing the Balloon"
date: 2027-01-01 15:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Coding agents removed the old bottleneck of turning business rules into code. When teams keep optimizing code output anyway, the work backs up on PR review, domain experts, and operations."
---

On a recent engagement, we eliminated the coding bottleneck but delivery stalled out. Strong engineers who already wrote good code started shipping several times as much of it. Demos showed up weeks ahead of schedule, and pull requests arrived faster than anyone could keep up with. Then the work backed up behind two queues: operations staff asked to grade piles of candidate records on top of their day jobs, and senior engineers spending their week sifting through PRs. During our wrap-up, one of the engineers put it plainly:

> "If you think about it like squeezing a balloon, where does the air go? We managed to fill that balloon really full, and then: well, we're done, ops, you have this giant pile of things, and I need you to tell me about every single one of them and all of their different weirdos, and make sure you grade them all and go. Just, that's all of a sudden a lot."

Eliyahu Goldratt answered that question forty years ago in *The Goal*.[^goldratt-1984] Every system has a constraint that sets its real throughput: *"An hour lost at a bottleneck is an hour lost for the entire system,"* while *"an hour saved at a non-bottleneck is a mirage."* For decades, we ran software teams as if turning business rules into running code were the constraint. Coding agents squeezed that end of the balloon flat. Keep pushing code output without moving your attention to where the air just went, and the pressure lands on the people who verify whether the software is actually right: product owners, domain experts, QA, operations, and pull-request reviewers.

Pull-request review is the quietest part of that bulge, and it hits the highest-leverage engineers in the building. Before coding agents, typing speed paced the review queue. Staff and senior engineers spent part of their week reviewing human-paced diffs and the rest shaping boundaries, untangling hard bugs, and mentoring the team. Now anyone can open a 1,500-line pull request in an afternoon. Generated code reads cleanly even when it breaks an invariant, so the reviewer has to reconstruct intent from scratch line by line. Every hour your scarcest engineers spend proofreading generated glue is an hour they cannot spend on the architecture, checks, and domain conversations only they can lead.

That shift broke my own design notes twice. In 2023, I wrote up Rich Hickey's *[Design in Practice](/posts/design-in-practice-writeup/)*, whose six phases (`Describe → Diagnose → Delimit → Direction → Design → Dev`) made sense when writing code was the slow step, so thinking had to finish on paper before `Dev` started. In December 2025, I added a caveat there, and expanded it in *[Knowledge Work Gets a Reboot](/posts/knowledge-work-gets-a-reboot/)*, because LLMs made drafting plans and options cheap while verification stayed hard and non-ergodic mistakes still compounded. Even that update no longer goes far enough. Code itself is now cheap enough to treat as a probe. Once coding stops being the constraint, the hard work moves to figuring out what a messy domain actually requires, verifying it without burying the people who know the answers, and keeping artifacts that outlast any one implementation.

[![Squeezing the balloon across three stages: before coding agents pressure bulges in engineering; squeezing engineering narrow with coding agents forces the bulge into PR review, SMEs, and ops; moving with the constraint releases the pressure into one narrow subassembly at a time across a shared executable surface.](/assets/img/squeezing-the-balloon.svg)](/assets/img/squeezing-the-balloon.svg)

## Finish one subassembly before starting the next

The fastest way to stall after coding gets cheap is to build breadth before anyone verifies depth. On paper, turning two internal documents into eight automated workflows in a single sprint looks like progress. In practice, you just handed someone who already has a full-time job hundreds of thousands of ungraded records across eight half-finished operations and asked them to tell you what looks wrong.

Even when the review harness works technically, that handoff breaks down. One operation gets real attention. Seven sit untouched without real test cases. Engineers drift onto other tickets while waiting, and what started as a partnership quietly slips back into throwing work over a wall.

Herbert Simon explained why big-bang assemblies lose to staged ones in *"The Architecture of Complexity"* (1962) through the parable of two watchmakers, **Hora and Tempus**.[^simon-1962] Both make fine 1,000-part watches, and both get interrupted constantly by customers calling on the phone. Tempus builds his watch straight through. Every interruption knocks the unfinished assembly apart, so his odds of finishing without interruption are `(1 - p)¹⁰⁰⁰`, and he goes broke. Hora builds stable subassemblies of ten parts each, then combines ten of those, and so on. Each step only needs `(1 - p)¹⁰` uninterrupted time, so an interruption costs him minutes instead of everything. Simon later showed that **nearly decomposable** systems built from stable intermediate forms evolve orders of magnitude faster than monolithic ones.

Kathy Sierra gives the human side of the same math in *Badass: Making Users Awesome*.[^sierra-badass] Cognitive focus and willpower draw from one finite pool, so her rule for any tool or workflow is blunt: *"Make sure your users spend their scarce cognitive resources on the right things: context, not tool."* Sierra also maps how people build skill across three zones: the **suck zone** (too confusing, so they quit), the **stuck zone** (comfortable on "auto mode," never getting stronger), and the **badass** path where real mastery compounds.

Handing eight unverified workflows to an overloaded domain expert, or dropping a 2,000-line generated diff on a staff engineer, burns straight through their focus and pushes everyone into the suck zone. Take **one** narrow slice end to end instead. Build one operation, keep the diff small enough to hold in one head, sit with the domain expert over real records until it clears the bar, and refuse to start operation two until operation one is done. It feels slower in week one because you are deliberately holding back the coding side of the balloon. It ships faster because you stop starving the bottleneck.

## Give teams a surface to argue through, and stop inventing grading chores

When work stalls at that handoff, somebody always says engineering and product need to talk more. Usually they are already talking. What they lack is a shared surface where both sides can inspect the same concrete failure.

Daniel Dennett's *Tower of Generate-and-Test* in *Darwin's Dangerous Idea* sharpens why.[^dennett-ddi] Blind Darwinian organisms test variants by dying in the world; Popperian creatures simulate internally so hypotheses die in their stead; and **Gregorian creatures** take a fourth leap: a *"Gregorian creature imports mind-tools from the (cultural) environment; these improve both the generators and the testers."* As Dennett puts it, *"Words and other mind-tools give a Gregorian creature an inner environment that permits it to construct ever more subtle move-generators and move-testers."*

Most teams attach coding agents as a 100x **move-generator** and leave their **move-tester** at 1x. Fixing that ratio takes four practical habits:

- **Move PR review up from raw diffs to invariants, traces, and checks.** Asking a staff engineer to proofread thousands of lines of fluent generated code wastes your scarcest reviewer. Put the burden back on the author and the harness: a pull request should cover one subassembly and arrive with the governing rule it preserves plus the trace or test that failed before and passed after. Senior engineers should spend their review budget judging boundaries, failure paths, and domain truth.
- **Put corrections into governed sketches, not chat threads.** In [Replacing the Implementation Without Losing the Decisions](/posts/replacing-the-implementation-without-losing-the-decisions/) and [Delete It!](/posts/delete-the-code-keep-what-we-learned/), I wrote about using [Counterexample-Supplemented Sketches (CESS)](https://github.com/open-horizon-labs/counterexample-supplemented-sketches) so that when a domain expert rejects an output, the correction updates a human-readable sketch and curated regression checks instead of disappearing into a chat patch.[^cess-posts] Building the review UI is only half the work. Engineering still has to stay in the room long enough to sort out whether a failure means *"the code broke our rule"* or *"we never agreed on what the right outcome is."*
- **Build disposable emulators from live traffic.** Integration testing has always been painful because real third-party and internal systems are slow and brittle to stand up. Coding agents make it cheap to sniff real payloads and build a local emulator that behaves closely enough to the real integration to run fast tests.[^building-ai] You do not need to replay a year of historical logs on day one. Turn the tap on for new cases as they flow by, and let real traffic grow the test suite.
- **Score from the job operations already does.** Asking an already-buried operations team to grade tens of thousands of candidate outputs as a separate side chore dies the first time a deadline hits. Capture the record *before* they touch it, then observe what they actually changed hours later during their normal work. Their everyday fixes are noisy labels, and they are imperfect, yet they are far more sustainable than inventing a second job nobody has time to do.

Watch out for Sierra's stuck zone here too. A harness that hides ugly cases and asks a reviewer to click "Approve" on fluent output trains people to rubber-stamp until a real production failure wakes everyone up. Ask a direct check after every review cycle: do both the engineer and the domain expert understand the domain rules better today than they did yesterday?

## Use cheap code to discover the problem, then simplify it

Fixed twelve-week plans break for a related reason. Organizations predict the future by extrapolating from past delivery speeds. When work that used to take two months drops to a week, a rigid roadmap locks the team into building whatever sounded plausible during a sales call before anyone touched real data.

F. A. Hayek framed why planned answers fail under uncertainty in *"Competition as a Discovery Procedure"*: *"I propose to consider competition as a procedure for the discovery of such facts as, without resort to it, would not be known to anyone, or at least would not be utilized."*[^hayek-1978] You do not know which workflow actually pays off, which legacy assumptions are wrong, or where an LLM belongs until you run small probes against real records.

When you use cheap probes to open up both the solution space and the problem space, three of the most valuable outcomes rarely look like putting an AI agent in production:

1. **Say *no* to live agents where deterministic code belongs.** Half the value of early experimentation is proving where an LLM is the wrong tool. Show what it would cost to make an agent reliable on a deterministic problem, then put that energy into fixing the SQL queries, deterministic rules, or upstream bugs causing the pain in the first place. Often the durable code still running a year later is almost entirely deterministic; coding agents earned their keep during discovery by interrogating legacy code, surfacing patterns, and proving what was actually broken.
2. **Unpack encoded fields into plain facts.** Mature organizations are full of inscrutable artifacts: a monster spreadsheet only one analyst can operate, or a single "product name" field that silently encodes a dozen attributes veterans read on the fly. Neither an LLM nor a deterministic pipeline handles hidden encodings well. Rich Hickey named the underlying design error in *"The Value of Values"*: **PLOP** (*"place-oriented programming... new information replaces the old information"*) traps state inside mutable places and bespoke conventions instead of conveying *"knowledge via facts."*[^hickey-values] Pulling those hidden attributes out into explicit fields and readable rules, as we did in [The Record Compiler](/posts/the-record-compiler/), forces more honesty around the problem space and makes everything downstream simpler.
3. **Use temporary config knobs to settle conventions, then delete them.** Turning tangled branching logic into explicit configuration gives domain experts concrete levers they can test against real records. Once everyone agrees on the convention, you often do not need the configuration layer anymore. Keep the settled rule and delete the scaffolding.

## Check where the air went

This piece sits beside two companion essays. [Taking Things Apart](/posts/taking-things-apart/) is about internal structure: finding the boundaries and invariants inside a system. [When Polish and Usefulness Come Apart](/posts/when-polish-and-usefulness-come-apart/) is about the market outside it: why cheap software breaks old bundles and where delayed selection turns shortcuts into slop.

This one is about what happens inside your own team once coding stops being the bottleneck. Writing code faster at a non-bottleneck buys you nothing if it buries your highest-leverage engineers in PR review, floods operations with ungraded queues, and leaves everyone staring at taller piles of unverified work.

Before you spin up the next agentic workflow, ask four blunt questions. Where is finished work actually waiting right now? Who owns deciding whether an output is right, and how much of their week do they really have? What can we finish as one verified subassembly before opening the second? And if we delete the generated code six months from now, which plain facts, sketches, and checks survive?

## Sources and notes

[^goldratt-1984]: Eliyahu M. Goldratt and Jeff Cox, *The Goal: A Process of Ongoing Improvement* (North River Press, 1984; 3rd rev. ed., 2004), on the Theory of Constraints and why *"An hour lost at a bottleneck is an hour lost for the entire system"* while *"an hour saved at a non-bottleneck is a mirage."*

[^simon-1962]: Herbert A. Simon, ["The Architecture of Complexity"](https://web.mit.edu/6.033/2007/wwwdocs/papers/protected/simon-complexity.pdf), *Proceedings of the American Philosophical Society* 106, no. 6 (December 1962): 467–482 (the parable of watchmakers Hora and Tempus and *nearly decomposable* systems), and "Near Decomposability and the Speed of Evolution" (2000).

[^sierra-badass]: Kathy Sierra, *Badass: Making Users Awesome* (O'Reilly Media, 2015), and her 2012 Business of Software talk ["Building the Minimum Badass User"](https://businessofsoftware.org/2012/11/kathy-sierra-building-the-minimum-badass-user/), on finite cognitive resources / willpower, cognitive leaks, and the suck zone, stuck zone, and badass mastery curve.

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), Ch. 13 (Figure 13.4) on the *Tower of Generate-and-Test* and *Gregorian creatures* importing cultural mind-tools that improve both move-generators and move-testers.

[^cess-posts]: For the full mechanics of Counterexample-Supplemented Sketches (CESS) and Phoenix Architecture's deletion boundary, see [Replacing the Implementation Without Losing the Decisions](/posts/replacing-the-implementation-without-losing-the-decisions/), [Delete It!](/posts/delete-the-code-keep-what-we-learned/), and the public paper and artifacts at [open-horizon-labs/counterexample-supplemented-sketches](https://github.com/open-horizon-labs/counterexample-supplemented-sketches).

[^building-ai]: For concrete examples of lightweight verification harnesses, boundary lints, and reproducible probes across a hi-fi controller, Apple Silicon Linux kernel work, and spreadsheet replacement, see [Building Software With AI](/posts/building-software-with-ai/).

[^hayek-1978]: F. A. Hayek, ["Competition as a Discovery Procedure"](https://contemporarythinkers.org/friedrich-hayek/essay/competition-discovery-procedure/), in *New Studies in Philosophy, Politics, Economics and the History of Ideas* (Routledge & Kegan Paul, 1978).

[^hickey-values]: Rich Hickey, ["The Value of Values"](https://www.infoq.com/presentations/Value-Values) (GOTO Copenhagen / JaxConf, 2012), contrasting Place-Oriented Programming (PLOP), where new information overwrites old state in mutable places, with representing information as immutable values and inspectable facts.
