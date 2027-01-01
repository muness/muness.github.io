---
title: "Squeezing the Balloon"
date: 2027-01-01 15:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Coding agents removed the old bottleneck of turning business rules into code. When teams keep optimizing code output anyway, the work backs up on PR review, domain experts, and operations."
---

On a recent engagement, we eliminated the coding bottleneck but delivery stalled out anyway. Engineers who already wrote good code started shipping much more of it. Demos showed up ahead of schedule, and pull requests arrived faster than we could keep up with. Then the work backed up: operations staff asked to grade piles of candidate records on top of their day jobs, and senior engineers spending their week sifting through PRs.

During a wrap-up, one of the engineers said it, straight up:

> "If you think about it like squeezing a balloon, where does the air go? We managed to fill that balloon really full, and then: well, we're done, ops, you have this giant pile of things, and I need you to tell me about every single one of them and all of their different edge cases, and make sure you grade them all and go. That's, all of a sudden, a lot."

Eliyahu Goldratt answered that question in *The Goal*.[^goldratt-1984] Every system has a constraint that sets its throughput: *"An hour lost at a bottleneck is an hour lost for the entire system,"* while *"an hour saved at a non-bottleneck is a mirage."* For decades, we ran software teams based on the fact that turning business rules into code was the constraint. Coding agents have squeezed that end of the balloon flat. Keep pushing code output without moving your attention to where the air just went, and the pressure lands on the people who verify whether software is right: product owners, domain experts, QA, operations, and pull-request reviewers.

Pull-request review is the other side of that bulge, and it hits your senior engineers. Before coding agents, how fast a team could figure out and build a feature or change one paced the review queue. Staff and senior engineers spent part of their week reviewing human-paced changes and the rest shaping boundaries, untangling bugs, and mentoring. Now anyone can generate a pull request larger than a reviewer can hold in their head. Generated code looks right on a skim even when it breaks a business rule or edge case, so the reviewer still has to trace what the change does from scratch. Every hour senior engineers spend proofreading generated glue is an hour they cannot spend shaping system boundaries, writing tests that catch regressions, and leading domain conversations you want them leading.

Both bottlenecks appear because software design processes assumed writing code was the slow step. Rich Hickey's *[Design in Practice](/posts/design-in-practice-writeup/)* puts `Describe → Diagnose → Delimit → Direction → Design` on paper before `Dev` starts because getting code wrong used to be expensive. Even in [late 2025](/posts/knowledge-work-gets-a-reboot/), the shift looked like cheaper planning and drafting while verification stayed hard and non-ergodic mistakes (where one bad call compounds along your path instead of averaging out across trials) still hurt. Now, writing code itself is cheap. Once coding stops being the constraint, the hard work is figuring out what the business needs, proving the software does it without burying people who know the answers, and holding onto the rules and tests after you throw the code away.

[![Squeezing the balloon across three stages: before coding agents pressure bulges in engineering; squeezing engineering with coding agents forces the bulge into PR review, SMEs, and ops; moving with the constraint releases the pressure into one subassembly at a time with shared review and checks.](/assets/img/squeezing-the-balloon.svg)](/assets/img/squeezing-the-balloon.svg)

## Finish one subassembly before starting the next

Teams stall right after coding gets cheap when they build a pile of workflows before proving any single one works: on paper, turning internal specs into a batch of automated workflows at once looks like progress. In practice, you just handed a team who already have day jobs piles of ungraded records across half-finished operations and asked them to tell you what looks wrong.

Even when you build a review UI for ops, that handoff breaks down. One operation gets attention. The rest sit untouched without test cases. Engineers drift onto other tickets while waiting, and what started as a partnership slips back into throwing work over a wall.

Herbert Simon explained why big-bang assemblies lose to staged ones in *"The Architecture of Complexity"* (1962) through the parable of watchmakers **Hora and Tempus**.[^simon-1962] Both make 1,000-part watches, and both get interrupted by customers calling on the phone.

Tempus builds his watch straight through. Every interruption knocks the unfinished assembly apart, so his odds of finishing without interruption are `(1 - p)¹⁰⁰⁰`, and he goes broke. Hora builds stable subassemblies of ten parts each, then combines ten of those, and so on. Each step only needs `(1 - p)¹⁰` uninterrupted time, so an interruption costs him minutes instead of everything. Simon later showed that **nearly decomposable** systems built from stable intermediate forms evolve orders of magnitude faster than monolithic ones.

Kathy Sierra gives the human side of the same concept in *Badass: Making Users Awesome*.[^sierra-badass] Cognitive focus and willpower draw from a finite pool, so her rule for any tool or workflow is to *"make sure your users spend their scarce cognitive resources on the right things: context, not tool."* Sierra also maps how people build skill across zones: the **suck zone** (too confusing, so they quit), the **stuck zone** (comfortable on "auto mode," never getting stronger), and the **badass** path where mastery compounds.

Handing a batch of workflows to a domain expert with a day job, or dropping a diff too large to hold in mind on a staff engineer, burns through their focus and pushes them into the suck zone. Take **one** slice end to end instead. Build one operation, keep the changes small enough to hold in mind, sit with the domain expert over production records until it clears the bar, and finish it before starting the next. It feels slower at first because you are holding back the coding side of the balloon. It ships faster because you stop starving the bottleneck.

## Speed up verification to match code generation

Working one subassembly at a time shrinks the pile, yet you still have to speed up verification itself. When work stalls at a handoff, somebody will say, "engineering and product need to talk more". Usually they are already talking. What they lack is a shared place where both sides can inspect failures.

Daniel Dennett's *Tower of Generate-and-Test* in *Darwin's Dangerous Idea* shows the wider imbalance.[^dennett-ddi] Darwinian organisms test variants by dying in the world; Popperian creatures simulate internally so hypotheses die in their stead; and **Gregorian creatures** take another leap: a *"Gregorian creature imports mind-tools from the (cultural) environment; these improve both the generators and the testers."* As Dennett puts it, *"Words and other mind-tools give a Gregorian creature an inner environment that permits it to construct ever more subtle move-generators and move-testers."*

Many teams speed up their **move-generator** with coding agents while leaving their **move-tester** unchanged. Closing that gap takes habits that scale verification:

- **Move PR review up from raw diffs to rules, traces, and checks.** Asking a staff engineer to proofread piles of generated code wastes their time. Put the burden on the author and the test setup: a pull request should cover one subassembly and show what changed, why it matters, and the trace or test that failed before and passed after. Senior engineers should spend review time checking system boundaries, edge cases, and whether the behavior matches how the business works.
- **Put corrections into reviewed sketches, not chat threads.** In [Replacing the Implementation Without Losing the Decisions](/posts/replacing-the-implementation-without-losing-the-decisions/) and [Delete It!](/posts/delete-the-code-keep-what-we-learned/), I wrote about Agentic Synthesis using [Counterexample-Supplemented Sketches (CESS)](https://github.com/open-horizon-labs/counterexample-supplemented-sketches) so that when a domain expert rejects output, the correction updates a human-readable sketch and saved regression checks instead of disappearing into a prompt tweak.[^cess-posts] Building the review UI is not enough: engineers and domain experts still have to look at failed cases together to tell the difference between a bug in the code and a disagreement over what the right answer is.
- **Build disposable emulators from live traffic.** Integration testing has long been hard because third-party and internal systems are slow, brittle, or impossible to stand up locally. Coding agents make it cheap to sniff payloads and build an emulator that behaves closely enough to the integration to run fast tests.[^building-ai] You do not need to replay historical logs upfront. Turn the tap on for incoming cases, and let live traffic grow your test suite.
- **Score from work operations already does.** Asking an operations team to grade candidate outputs as a side chore fails when a deadline hits. Capture the record *before* they touch it, then observe what they change during their normal work. Their everyday fixes are noisy labels, and they are imperfect, yet they are more sustainable than inventing a side-gig they don't have time for.

Watch out for Sierra's stuck zone here too: a harness that hides edge cases and asks a reviewer to click "Approve" on generated output trains people to rubber-stamp until a production failure wakes everyone up. Check after a review cycle: do both the engineer and the domain expert understand the domain rules better today than they did yesterday?

## Use - cheap - code to discover the problem, then simplify it

Once coding gets cheap, long-range roadmaps break too. Organizations extrapolate from past averages, and average task duration tells you very little about the distribution. Many tasks take less time than planned; a few take nearly forever. Coding agents stretch that spread even further, collapsing work that used to take months into days while the domain unknowns still stall. Locking a team to a roadmap commits everyone to building whatever sounded plausible during planning.

F. A. Hayek framed why planned answers fail under uncertainty in *"Competition as a Discovery Procedure"*: *"I propose to consider competition as a procedure for the discovery of such facts as, without resort to it, would not be known to anyone, or at least would not be utilized."*[^hayek-1978] You do not know which workflow pays off, which legacy assumptions are wrong, or where a model belongs until you run experiments against production records.

When you use cheap code to explore both the problem and the solution, the payoffs often don't involve putting an AI agent in production:

1. **Say *no* to live agents where deterministic code belongs.** Much of the value of experimentation is proving where an LLM is the wrong tool. Show what it costs to make an agent reliable on a deterministic problem, then put that energy into fixing the SQL queries, deterministic rules, or upstream bugs causing the pain. Often the code still running later is deterministic. *Systems* solve the same problem back to back, after all; coding agents earn their keep during discovery by reading legacy code, surfacing patterns, and proving what was broken.
2. **Unpack encoded fields into plain facts.** Organizations accumulate hard-to-read files and fields: a spreadsheet only one analyst can operate, or a "product name" field that encodes attributes only veterans know how to read on the fly. Neither an LLM nor a deterministic pipeline handles hidden encodings. Rich Hickey named the design error in *"The Value of Values"*: **PLOP** (*"place-oriented programming... new information replaces the old information"*) traps state inside mutable places and local conventions instead of conveying *"knowledge via facts."*[^hickey-values] Pulling hidden attributes out into explicit fields and readable rules forces clarity around the problem space and makes everything downstream simpler.
3. **Use temporary config knobs to settle conventions, then delete them.** Turning branching logic into configuration gives domain experts levers they can test against production records. Once everyone agrees on the convention, you often do not need the configuration layer anymore. Keep the settled rule and delete scaffolding.

## "You are creating excess inventory, which is against the goal"

In *The Goal*, Goldratt warns that *"activating a non-bottleneck to its maximum is an act of maximum stupidity"*: push a non-bottleneck harder than the constraint can handle, and *"you are not increasing productivity. On the contrary, you are doing exactly the opposite."* You pile up excess inventory. In software, that inventory is unreviewed PRs and ungraded queues burying your senior engineers and operations staff.

Before you spin up an agent workflow, ask yourself: Where is finished work waiting? Who owns deciding whether output is right, and how much of their time do they have? What can we finish as one verified subassembly before starting another? And if we delete the generated code later, which facts, sketches, and checks survive?

*This essay is a companion to [Taking Things Apart](/posts/taking-things-apart/) (internal boundaries and rules that cannot break) and [When Polish and Usefulness Come Apart](/posts/when-polish-and-usefulness-come-apart/) (how cheap software breaks market bundles and where delayed selection turns shortcuts into slop).*

## Sources and notes

[^goldratt-1984]: Eliyahu M. Goldratt and Jeff Cox, *The Goal: A Process of Ongoing Improvement* (North River Press, 1984; 3rd rev. ed., 2004), on the Theory of Constraints: *"An hour lost at a bottleneck is an hour lost for the entire system,"* *"an hour saved at a non-bottleneck is a mirage,"* and (pp. 215–216) why *"activating a non-bottleneck to its maximum is an act of maximum stupidity"* that creates *"excess inventory, which is against the goal."*

[^simon-1962]: Herbert A. Simon, ["The Architecture of Complexity"](https://web.mit.edu/6.033/2007/wwwdocs/papers/protected/simon-complexity.pdf), *Proceedings of the American Philosophical Society* 106, no. 6 (December 1962): 467–482 (the parable of watchmakers Hora and Tempus and *nearly decomposable* systems), and "Near Decomposability and the Speed of Evolution" (2000).

[^sierra-badass]: Kathy Sierra, *Badass: Making Users Awesome* (O'Reilly Media, 2015), and her 2012 Business of Software talk ["Building the Minimum Badass User"](https://businessofsoftware.org/2012/11/kathy-sierra-building-the-minimum-badass-user/), on finite cognitive resources / willpower, cognitive leaks, and the suck zone, stuck zone, and badass mastery curve.

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), Ch. 13 (Figure 13.4) on the *Tower of Generate-and-Test* and *Gregorian creatures* importing cultural mind-tools that improve both move-generators and move-testers.

[^cess-posts]: For the full mechanics of Counterexample-Supplemented Sketches (CESS) and Phoenix Architecture's deletion boundary, see [Replacing the Implementation Without Losing the Decisions](/posts/replacing-the-implementation-without-losing-the-decisions/), [Delete It!](/posts/delete-the-code-keep-what-we-learned/), and the public paper and artifacts at [open-horizon-labs/counterexample-supplemented-sketches](https://github.com/open-horizon-labs/counterexample-supplemented-sketches).

[^building-ai]: For concrete examples of lightweight verification harnesses, boundary lints, and reproducible test suites across a hi-fi controller, Apple Silicon Linux kernel work, and spreadsheet replacement, see [Building Software With AI](/posts/building-software-with-ai/).

[^hayek-1978]: F. A. Hayek, ["Competition as a Discovery Procedure"](https://contemporarythinkers.org/friedrich-hayek/essay/competition-discovery-procedure/), in *New Studies in Philosophy, Politics, Economics and the History of Ideas* (Routledge & Kegan Paul, 1978).

[^hickey-values]: Rich Hickey, ["The Value of Values"](https://www.infoq.com/presentations/Value-Values) (GOTO Copenhagen / JaxConf, 2012), contrasting Place-Oriented Programming (PLOP), where new information overwrites old state in mutable places, with representing information as immutable values and inspectable facts.
