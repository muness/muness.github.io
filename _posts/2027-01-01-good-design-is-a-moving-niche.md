---
title: "Good Design Is a Moving Niche"
date: 2027-01-01 12:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Fitness in evolution is not a quality score; it is a fit to a niche that moves in time and space. Software craft is running into the same ecological shift."
---

A version of the same post has been turning up in developer feeds for months now. Independent app makers look at recent quarters of revenue and notice fewer people willing to pay for well-made software. There will always be people who appreciate thoughtful design, they say, and then ask the uncomfortable follow-up: will there be enough of them left to support independent developers making a living from apps?

Take those revenue figures at face value. Something real is squeezing small commercial apps, and dismissing it as whining misses what changed. The mistake is in the diagnosis that usually rides alongside the numbers: treating "well-made software" as an intrinsic property of the artifact that customers have suddenly stopped valuing. It is the same mistake people make about the word *fitness* in evolutionary biology—treating a match to a specific environment as a permanent score stamped onto the organism.

## Good design is eliminating misfits, not hitting an ideal

When builders argue about craft, we talk as if "good design" sits on a single scale from sloppy to refined. Christopher Alexander pushed against that picture sixty years ago in *[Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html)*.[^alexander-1964] For Alexander, design is not an abstract ideal inside an object. It is the **goodness of fit** between a **form** and the **context** it lives in.

We are bad at writing down everything that makes a form "good," and surprisingly good at spotting **misfits**: the chair that digs into your back, the form that makes you retype an address you already pasted, the invoice tool that forces every client into one billing cycle. Alexander modeled those misfits as light bulbs wired together—turning one off can flip others on—and treated design as the messy, ongoing work of quieting the bulbs that stay lit. Herbert Simon gave that kind of search a name in economics and design: **satisficing**.[^simon-satisficing] You are not searching for a global optimum. You are finding something good enough for a particular context under real limits of time, attention, and cost.

Alexander also drew a distinction that matters directly to software right now. In an **unselfconscious** design process, the person living with the form repairs misfits directly and locally—patching a roof where it leaks, reshaping a tool handle until it stops blistering your hand. In a **selfconscious** process, a specialist sits apart from the context and designs one finished form in advance for many people to use.

For most of software's history, building anything decent was expensive enough to force almost all of it into the selfconscious model. An independent developer built one general-purpose app, polished it for an averaged customer, and sold it to thousands of people. Buyers bent their workflows around the app's opinions because building something tailored to their own desk was out of reach. When materializing software gets cheap, a lot of work moves back toward local repair. A rough script wired straight into your own files and habits can leave fewer misfits on your desk than a lovingly crafted app designed for someone else's average week.

## Fitness is a niche, not a score

When people hear "survival of the fittest," they picture something stronger, faster, or better engineered. Biologists do not mean that. Fitness is strictly a relation between a form and a **niche**—and niches move across both time and space. Move the climate, change the predators, or alter the cost of food, and yesterday's marvel of adaptation becomes expensive dead weight.

Three ideas from evolutionary biology sharpen what is happening to software right now.

### The unit of selection is larger than the app

In *The Extended Phenotype*, Richard Dawkins argued that selection does not stop at an organism's skin.[^dawkins-extended] A beaver's dam and a caddisfly's stone house are built out of the surrounding environment, yet they are part of what gets selected for or against. What survives is the whole loop between organism and surroundings.

Software works the same way. Michael Jackson made the parallel point for systems engineering in *The World and the Machine*: the requirement lives in the world, not inside the machine.[^jackson-1995] The unit of selection is never the standalone app sitting in an App Store screenshot. It is the **extended phenotype** of the person doing the work—their local files, half-clean spreadsheets, browser tabs, scripts, calendar habits, and the teammates they hand artifacts to.

A polished standalone app often fails at the boundary of that extended phenotype. It looks clean inside its own window while imposing friction everywhere it touches the rest of your day: proprietary storage, missing exports, rigid categories, another subscription to remember. Meanwhile, a plain local tool that reads the exact folder structure you already use and writes back a file your next step expects has a tight fit to the niche, even if no designer would put it in a portfolio.

### Cumulative survival beats elegance

In *The Blind Watchmaker*, Dawkins walked through how blind, step-by-step selection produces designs no engineer starting from a blank sheet would ever draw.[^dawkins-blind] The vertebrate eye is wired backward: the light-sensitive cells point away from the incoming light, with wiring routed across the front of the retina, forcing a blind spot where the optic nerve exits. That layout persists not because it is elegant, but because incremental evolution could not easily tear down the eye and rewire it from scratch while keeping the animal alive.

Biology pays a brutal penalty for tearing things down and starting over. Until recently, software paid a heavy version of that penalty too—which is why teams defended durable, well-factored apps even after their original assumptions aged out. Coding agents change the economics of tearing down and rebuilding. For low-stakes, local jobs, you no longer have to amortize one careful architecture across five years and ten thousand customers. You can generate a rough tool for this month's workflow, notice what misfits show up on Tuesday, regenerate it on Wednesday, and throw it away when the job ends.[^delete-it]

From inside the old niche, that looks like a collapse in standards. From inside the new niche, paying for ten years of durability on a three-week problem is the misfit.

### Skyhooks versus forced moves

None of this means craft disappears or that "anything goes." Daniel Dennett's *Darwin's Dangerous Idea* gives the right distinction.[^dennett-ddi] Dennett separates **skyhooks**—imaginary standards suspended from above, outside history and selection—from **cranes**, mechanisms built up from below inside what he calls *Design Space*. Within Design Space, most adaptations are local to a niche, while a smaller set are **forced moves** (or *good tricks*): solutions that the laws of the environment force every surviving lineage to rediscover, the way eyes evolved independently dozens of times.

Treating "well-made software" as a timeless aesthetic standard is treating craft as a skyhook. Many of the things indie developers poured care into—custom chrome, universal preference panes, hand-tuned CRUD flows for common personal utilities—were adaptations to an environment where users could not build their own glue. When the environment shifts, the niche stops rewarding them.

**Forced moves** do not vanish when code gets cheap. If software moves money overnight, splits approval from execution, shares mutable state across teams, or makes commitments to external systems, the world still imposes hard invariants: idempotency, authenticated permissions, clear ownership, audit trails, and checks at the boundary. You can generate code ten times faster and still hit the exact same wall if you ignore a forced move.

## Slop radar, craft absolutism, and delayed selection

Once you look at software through niches instead of absolute quality scores, both halves of the current argument over "AI slop" look incomplete.[^shibboleth]

Calling every rough, locally generated script "slop" is **craft absolutism**. It judges a one-off tool built for one person's immediate context by the standards of packaged software built for resale. If a twenty-line generated parser saves someone two hours on a messy CSV, gets checked against the totals, and gets deleted after lunch, the missing polish is not slop. Demanding packaged-app craftsmanship there is solving a misfit nobody had.

The mirror mistake is far more dangerous: assuming that because something shipped fast and looks fine in a demo, it is "fit enough." That confuses **fast-feedback niches** with **delayed-selection niches**.[^value-post]

| Dimension | Fast-feedback local niche | Delayed-selection shared niche |
| --- | --- | --- |
| **Examples** | Personal file organizer, one-off data cleanup, local scratchpad tool | Payment rail, permissions model, shared data pipeline, customer-facing product |
| **When misfits appear** | Immediately, while the builder is looking at the output | Weeks later, under edge cases, retries, scale, or handoffs |
| **Who pays for a misfit** | The person who generated it, usually in minutes of rework | Customers, teammates, on-call engineers, or auditors |
| **What counts as fit** | Solves today's job with low friction; easy to inspect, tweak, or delete | Enforces domain invariants explicitly; survives changing circumstances and handoffs |
| **What real slop looks like** | Over-engineered abstraction for a trivial one-off task | Unverified generated code that passes a happy-path demo while hiding broken invariants |

In *Darwin's Dangerous Idea*, Dennett borrows Karl Popper's line about the jump from blind Darwinian organisms to **Popperian creatures**: organisms that build internal models so that *"our hypotheses die in our stead."*[^dennett-ddi] Blind selection tests variants by letting the bad ones die in the world. That is tolerable when the "death" is a broken personal script on your laptop. It is unacceptable when the death is a double-wired vendor payment, a silent data corruption, or an unmaintainable tangle handed to the next team.

That gives a sharper definition of **slop** than "looks AI-generated" or "lacks polish": **slop is unexamined misfit, especially where selection pressure arrives late or lands on someone else.** When code generation is cheap, it becomes trivial to manufacture *illusions of fit*—software that looks alive in a screenshot or passes a shallow demo because nobody ran the checks that expose where reality will break it.

## Where "well-made" still has a paying niche

Back to the indie developer's practical question: if fewer people will pay for polished general-purpose apps, where does serious craft still command a market?

Not by scolding users for having worse taste, and not by competing head-on with a weekend prompt on thin CRUD utilities whose main moat used to be "writing this yourself takes three months." Look instead at where cheap generation *increases* the cost of misfits or makes good fit harder to assemble alone:

- **High-consequence invariants where buyers do not want to own the risk.** Accounting, payments, security, backups, privacy, regulated workflows, and multi-party coordination all sit in delayed-selection niches. Generating code that looks like a billing system is cheap. Owning the edge cases, reconciliation, liability, and ongoing verification when bank APIs or tax rules shift is not. People pay so they do not have to carry that selection pressure themselves.
- **Hard-won problem framing.** A user can only prompt their way to a local fix for misfits they already recognize. In gnarly domains—audio engineering, financial modeling, clinical scheduling, developer diagnostics—half the craft is knowing *which* misfits matter before the user hits them, and encoding those distinctions into a model that makes hard decisions visible. What buyers pay for there is not UI polish; it is accumulated domain judgment.
- **Extended-phenotype tools built to compose.** Apps that insist on being closed worlds now compete directly with users' own agents and scripts. Tools built around plain files, inspectable formats, clean CLIs, stable APIs, and predictable boundaries become *more* valuable when users generate their own glue, because they slot straight into the user's extended phenotype instead of fighting it.

What looks like the market rejecting good design is the market unbundling it. Craft that existed mainly to compensate for the old cost of writing code is losing its niche. Craft that carries real invariants, surfaces non-obvious misfits, or composes cleanly with the world around it is moving into a sharper one.

## Four questions for misfit radar

Before you invest weeks polishing an artifact—or dismiss someone else's rough tool as slop—check the niche it actually lives in:

1. **What is the niche in time and space?** Is this built for one person's afternoon, a team's quarterly process, or ten thousand strangers over five years?
2. **Where is the extended phenotype?** What files, tools, handoffs, and human habits outside the software decide whether it actually fits?
3. **When does selection pressure hit, and who pays the bill?** If this fails, do you see it on the next run, or does a customer discover it three months later?
4. **Is this a forced move or a stranded habit?** Are you protecting an invariant the domain will punish you for breaking, or polishing a trait the environment stopped rewarding?

If an app or workflow stops paying off, the first question is rarely whether people stopped caring about craft. Ask what changed in the niche, which misfits still hurt, and whether you are defending an invariant or an old habit.

## Sources and notes

[^alexander-1964]: Christopher Alexander, *Notes on the Synthesis of Form* (Harvard University Press, 1964), on form-context fit, misfits, the light-bulb model, and the contrast between unselfconscious and selfconscious design processes. My 2005 notes on the book are in [On Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html).

[^simon-satisficing]: Herbert A. Simon, "Rational Choice and the Structure of the Environment," *Psychological Review* 63, no. 2 (1956): 129–138, and *The Sciences of the Artificial* (MIT Press, 1969; 3rd ed., 1996), on bounded rationality, satisficing, and design as an interface between an inner and outer environment.

[^dawkins-extended]: Richard Dawkins, *The Extended Phenotype: The Gene as the Unit of Selection* (Oxford University Press, 1982).

[^jackson-1995]: Michael Jackson, ["The World and the Machine"](https://users.ece.utexas.edu/~perry/education/SE-Intro/jackson-icse95.pdf), *Proceedings of the 17th International Conference on Software Engineering (ICSE)* (1995): 283–292.

[^dawkins-blind]: Richard Dawkins, *The Blind Watchmaker* (Longman / W. W. Norton, 1986), on cumulative selection and the backward-wired vertebrate retina.

[^delete-it]: On keeping the decisions, invariants, and checks while treating code itself as disposable when circumstances shift, see [Delete It!](/posts/delete-the-code-keep-what-we-learned/).

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), on *Design Space*, *skyhooks* versus *cranes*, *forced moves / good tricks*, and *Popperian creatures* (citing Karl Popper's remark on letting hypotheses die in our stead).

[^shibboleth]: On how calling work `AI slop` turns engineering judgment into a tribal marker instead of inspecting what failed and who owns it, see [AI as Shibboleth](/posts/ai-as-shibboleth/).

[^value-post]: On why the failures labeled "AI slop" usually start earlier—with bad framing, implicit assumptions, and missing boundaries—see [AI Changes What Counts as Value in Software Creation](/posts/ai-changes-what-counts-as-value-in-software-creation/).
