---
title: "When Polish and Usefulness Come Apart"
date: 2027-01-01 12:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Fitness in evolution is not a quality score; it is a fit to a niche that moves in time and space. Software craft is running into the same ecological shift."
---

Every few weeks, a version of the same note turns up in developer feeds. Independent app makers look at recent quarters of revenue and notice fewer people willing to pay for well-made software. There will always be people who appreciate good design and a well-thought-out solution, they say, before asking the harder question: will those people still form a market large enough for independent developers to make a living from apps?

Take those numbers at face value. Something real is squeezing small commercial apps, and waving it away misses what shifted. The trouble starts with the diagnosis that usually rides alongside the numbers: treating "well-made software" as a fixed quality stamped onto an artifact that customers have suddenly stopped valuing.

Nobody argues against good design. The confusion starts when software people poured real care into stops paying for itself, and everyone reaches for a story about declining taste. What actually makes a design "good," and why does a well-made tool stop fitting the world it was built for?

This essay is aimed at that question. Before we jump to coding agents and app economics, it helps to look at how architects and evolutionary biologists settled a nearly identical confusion long before LLMs existed.

## Good design is a fit to a moving context

Before software architecture existed as a field, architects and economists mapped out why "good design" cannot sit on a single scale from sloppy to refined.

Christopher Alexander pushed back against that picture in *[Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html)*.[^alexander-1964] For Alexander, design does not live inside the object by itself. It is the **goodness of fit** between a **form** and the **context** around it. We are bad at listing everything that makes a form "good," and immediately good at noticing **misfits**: the chair that digs into your back, the form that forces you to retype an address you just pasted, the billing app that assumes every client pays on the same schedule. Alexander pictured those misfits as light bulbs wired together so that switching one off can flip others on. Design is the ongoing work of quieting the bulbs that stay lit as the context keeps moving.

Herbert Simon gave that kind of search a name in economics and design: **satisficing**.[^simon-satisficing] Under real limits of time, attention, and cost, you are not hunting for a global optimum. You are looking for a form that fits its context well enough to do the job.

Alexander also separated two ways design happens. In an **unselfconscious** process, the person living with the form repairs misfits directly and locally, patching a roof where it leaks or shaving a tool handle until it stops raising blisters. In a **selfconscious** process, a specialist works apart from the context and designs one finished form in advance for many people to use.

Woodworking makes the difference plain. A hand-planed walnut cabinet takes weeks to build and sits in a dining room for thirty years. A plywood jig screwed together in ten minutes holds one board at the exact angle you need for today's cuts, then goes into the scrap bin at five o'clock. Calling the jig "bad carpentry" because it lacks dovetails misses the context it was built to fit.

For most of software's history, building anything usable was expensive enough to force almost all of it into the selfconscious model. An independent developer built one general-purpose app, polished it for an averaged customer, and sold it to thousands of people. Buyers bent their workflows around the app's opinions because making a local jig for their own desk cost too much.

## Fitness is a niche, not a score

Evolutionary biology ran into the same misunderstanding around the word *fitness*. When people hear "survival of the fittest," they picture an organism that is stronger, sleeker, or better engineered. Biologists do not mean that. Fitness is strictly a relation between a form and a **niche**, and niches move across both time and space. Shift the climate, change the predators, or alter what food costs to reach, and yesterday's pinnacle of adaptation becomes expensive dead weight.

Now let's walk through a familiar piece of software: a polished expense-and-receipt app built for solo operators. Sketch it on a product page and everything looks well-made. Clean typography, mobile sync, custom categories, cloud backup, tidy monthly charts.

Let's vary the context around the person using it:

- What if their receipts already land in one email label and their accountant wants one exact CSV layout four times a year?
- What if the job takes twenty minutes a quarter and operates on files already sitting in a local folder?
- What if the app keeps everything inside its own cloud database and category tree, so every export still requires ten minutes of column renaming?
- What if another user needs live bank feeds, multi-currency rules, and audit logs across three bookkeepers?

Notice where those misfits sit. Almost none of them show up inside the app's own screenshots. They sit in the space *around* the app.

Richard Dawkins named this boundary for biology in *The Extended Phenotype*.[^dawkins-extended] Selection does not stop at an organism's skin. A beaver's dam and a caddisfly's stone house are built out of the surrounding environment, yet they are part of what gets selected for or against. Michael Jackson made the parallel point for software in *[The World and the Machine](https://users.ece.utexas.edu/~perry/education/SE-Intro/jackson-icse95.pdf)*: the requirement lives in the world, not inside the machine.[^jackson-1995] The unit of selection is never the standalone app in an App Store screenshot. It is the **extended phenotype** of the person doing the work: their local folders, half-clean spreadsheets, browser tabs, scripts, calendar habits, and the people they hand files to.

A polished standalone app often looks crisp inside its own window while adding friction at every edge where it meets the rest of your day. A plain local script that reads the exact folder you already use and writes the exact CSV your accountant expects has fewer misfits for that niche, even if nobody would put it in a design portfolio.

Dawkins made a second point in *The Blind Watchmaker* that cuts straight through craft nostalgia.[^dawkins-blind] Cumulative local selection favors whatever survives *here and now*, not clean-sheet elegance. The vertebrate eye is wired backward: the light-sensitive cells point away from the incoming light, with wiring routed across the front of the retina and a blind spot where the optic nerve exits. That layout persists because incremental evolution cannot easily tear down an eye and rewire it from scratch while keeping the animal alive.

Biology pays a brutal penalty for starting over. Until recently, software paid a steep version of that penalty too, so teams amortized one durable, general-purpose app across years and thousands of users. When rebuilding a local tool gets cheap, you stop having to pay for ten years of durability on a three-week problem.[^delete-it]

## So anything that works today is fine, right?

Ship rough scripts, forget craft, and let whatever survives win?

No. Forget aesthetic pride for a second. We use words like *well-made* and *slop* as if every piece of software lived in the same selection environment.[^shibboleth] It does not.

| Kind of niche | How to recognize it | What happens when a misfit slips through |
| --- | --- | --- |
| **Fast-feedback local niche** | One person builds and runs the tool on their own data, sees the result immediately, and owns any cleanup. | You spot the misfit on the next run, fix it in minutes, or delete the script. |
| **Delayed-selection shared niche** | Output crosses time, teams, accounts, or external systems, and failures hide behind happy paths. | The tool looks fine in a demo while reality sends the bill weeks later to customers, teammates, or auditors. |

Watch what happens when you compare two rough tools side by side.

First, suppose you throw together a twenty-line script to turn your quarterly bank export into your accountant's CSV columns. You check the row count and totals against your bank statement, email the file, and delete the script after lunch. Calling that script "slop" because it lacks a settings screen or polished error dialogs is **craft absolutism**. Demanding packaged-app polish there is solving a misfit nobody had.

Now suppose a team throws together an expense-approval tool for a forty-person company over a weekend. Look at how it behaves on Friday afternoon:

- The upload form accepts receipts cleanly.
- Managers click "Approve" and see a green badge.
- The export produces a ledger file that opens in Excel.
- Everyone in the demo nods and ships it on Monday.

Every screen looked alive. Nothing crashed. Over the next two months, retried webhooks double-post reimbursements, an unauthenticated route leaks payroll notes, and a quiet schema tweak drops tax codes until quarter-end close.

Whenever you judge whether roughness is harmless or dangerous, ask:

> **When a misfit slips into this software, how fast does reality hit back, and who pays the bill?**

Daniel Dennett gives the right vocabulary for this split in *Darwin's Dangerous Idea*.[^dennett-ddi] Dennett separates **skyhooks** (imaginary standards suspended from above, outside history and selection) from **cranes** (mechanisms built up from below inside *Design Space*). Most traits in Design Space are local adaptations to a particular niche. A smaller set are **forced moves**, or *good tricks*, that the environment pushes every surviving lineage to rediscover, the way eyes evolved independently dozens of times.

Treating packaged-app polish as a timeless standard of quality treats craft as a skyhook. Custom chrome, universal preference panes, and tidy CRUD screens for common utilities were adaptations to an environment where users could not build their own glue. **Forced moves** do not disappear when the environment shifts. If software moves money, enforces permissions, coordinates across people, or makes commitments to outside systems, the world still imposes hard invariants: idempotency, authentication, explicit ownership, audit trails, and checks at the boundary.[^taking-apart]

Dennett also borrows Karl Popper's line about the jump from blind Darwinian organisms to **Popperian creatures**: organisms that build internal models so that *"our hypotheses die in our stead."*[^dennett-ddi] Blind selection tests variants by letting bad ones die in the world. That is fine when the death is a broken parser on your own laptop. It is reckless when the death is a double-wired payment or silent data corruption handed to someone else.

That sharpens what **slop** actually is. Slop is not "looks rough" or "lacks polish." **Slop is unexamined misfit, especially where selection pressure arrives late or lands on someone else.**[^value-post]

## Where craft still has a paying niche

Great theory. Does any of that pay the rent if users can assemble their own tools in an afternoon?

Fair enough. When developers talk about "well-made software" losing its market, they bundle very different kinds of craft together. Let's tease them apart:

- **Polish that compensated for high build cost.** Thin CRUD apps, personal utilities, and feature-averaged wrappers whose main moat was "writing this yourself takes three months." That niche is genuinely shrinking, and scolding buyers about taste will not bring it back.
- **High-consequence invariants buyers do not want to own.** Accounting, payments, security, backups, privacy, regulated workflows, and multi-party coordination all sit in delayed-selection niches. Building something that looks like a billing system is getting cheaper every year. Carrying the edge cases, reconciliation, liability, and ongoing checks when bank APIs or tax rules change is not. Buyers pay so they do not have to absorb that selection pressure themselves.
- **Hard-won problem framing.** A user can only build a local fix for misfits they already know how to name. In gnarly domains (audio routing, financial modeling, clinical scheduling, diagnostics), half the craft is knowing *which* misfits matter before the user hits them and encoding those distinctions into a model that makes hard calls legible. What people pay for there is accumulated domain judgment, not chrome.
- **Tools shaped for the user's extended phenotype.** Apps that lock data inside closed worlds now compete head-on with users' own scripts and workflows. Tools built around plain files, inspectable formats, clean CLIs, stable APIs, and predictable boundaries become *more* valuable when users assemble their own glue, because they slot into the user's environment instead of fighting it.

Inspect any craft investment from the niche's point of view:

> **Are you protecting an invariant the domain punishes people for breaking, or polishing a trait the niche stopped rewarding?**

The takeaway? What looks like the market rejecting good design is the market unbundling it, breaking the iPhone-era bundling of polish with usefulness. Craft that existed mainly to offset the old cost of building software is losing ground. Craft that carries delayed-selection risk, surfaces non-obvious misfits, or composes cleanly with the world around it is stepping into a clearer niche.

## A misfit radar

Whenever you are deciding how much craft to put into software, or tempted to dismiss someone else's rough tool as slop, you need questions to reach for.

| Question | How to ask it | What it exposes | Trap it catches |
| --- | --- | --- | --- |
| **Niche scope** | Is this for one person this week, a team this quarter, or ten thousand strangers over five years? | Expected lifespan and who has to live with the form. | Building packaged-app durability for a disposable jig, or vice versa. |
| **Extended phenotype** | What files, workflows, exports, and handoffs outside the window decide whether this works? | Where the real unit of selection lives. | Polishing the app interior while imposing friction at every boundary. |
| **Selection delay** | If a misfit slips through, do I see it on this run or does someone else discover it months later? | Fast-feedback versus delayed-selection risk. | Treating a smooth demo as proof of fitness in a high-consequence domain. |
| **Risk owner** | Who pays when circumstances shift: the builder, the user, or a third party? | Whether accountability stays with the person making the trade-off. | Offloading maintenance and failure cost onto teammates or customers. |
| **Forced move vs. habit** | Strip away familiar polish: which invariants still break if dropped? | Domain constraints versus stranded craft habits. | Defending skyhook aesthetics while missing real boundaries. |
| **Rebuild cost** | What happens if we keep this plain today and regenerate it when the context moves? | Whether upfront durability is earning its keep. | Paying biological-style path-dependency costs on software that could be rebuilt. |

Do not run every question on a throwaway shell script. Pick the one that separates a harmless rough edge from a delayed bill. Remember the limit of doing this from a product spec or a screenshot: you rarely discover the real misfits in the abstract. You find them by watching people work in their actual environment, where their local files, workarounds, and habits collide with the tool.

## Why this matters - more than ever

I left coding agents until the end on purpose. None of this depends on AI: Alexander, Simon, Dawkins, Jackson, and Dennett laid out these constraints long before LLMs. Fitness in software was always relative to a niche. What changed is how fast the niche just moved.

Through most of software's history, materializing a working tool took weeks or months. Under those economics, selfconscious specialist apps held a wide, forgiving niche. Users lived with misfits at the edges because building local alternatives cost too much, and teams treated packaged polish as synonymous with good design.

Coding agents drop materialization cost, and both sides of the ecological shift show up at once. On the local side, users can build throwaway jigs wired straight into their extended phenotype instead of renting an averaged app. On the shared side, cheap generation makes it easy to manufacture *illusions of fit* in delayed-selection domains, shipping software that passes a Friday demo while hiding broken invariants that will not fail until weeks later.

I think a lot of the anxiety around "well-made software" comes from treating fitness as something you stamp onto a product once and hope the market keeps rewarding. Fitness never worked that way. The craft that holds up is learning to read the niche you are actually in, and knowing which misfits are cheap to live with and which ones will eventually send a bill.

## Sources and notes

[^alexander-1964]: Christopher Alexander, *Notes on the Synthesis of Form* (Harvard University Press, 1964), on form-context fit, misfits, the light-bulb model, and the contrast between unselfconscious and selfconscious design processes. My 2005 notes on the book are in [On Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html).

[^simon-satisficing]: Herbert A. Simon, "Rational Choice and the Structure of the Environment," *Psychological Review* 63, no. 2 (1956): 129–138, and *The Sciences of the Artificial* (MIT Press, 1969; 3rd ed., 1996), on bounded rationality, satisficing, and design as an interface between an inner and outer environment.

[^dawkins-extended]: Richard Dawkins, *The Extended Phenotype: The Gene as the Unit of Selection* (Oxford University Press, 1982).

[^jackson-1995]: Michael Jackson, ["The World and the Machine"](https://users.ece.utexas.edu/~perry/education/SE-Intro/jackson-icse95.pdf), *Proceedings of the 17th International Conference on Software Engineering (ICSE)* (1995): 283–292.

[^dawkins-blind]: Richard Dawkins, *The Blind Watchmaker* (Longman / W. W. Norton, 1986), on cumulative selection and the backward-wired vertebrate retina.

[^delete-it]: On keeping the decisions, invariants, and checks while treating code itself as disposable when circumstances shift, see [Delete It!](/posts/delete-the-code-keep-what-we-learned/).

[^shibboleth]: On how calling work `AI slop` turns engineering judgment into a tribal marker instead of inspecting what failed and who owns it, see [AI as Shibboleth](/posts/ai-as-shibboleth/).

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), on *Design Space*, *skyhooks* versus *cranes*, *forced moves / good tricks*, and *Popperian creatures* (citing Karl Popper's remark on letting hypotheses die in our stead).

[^taking-apart]: For how to separate accidental coupling from these necessary invariants and test them with counterfactuals before reality hits back, see [Taking Things Apart](/posts/taking-things-apart/).

[^value-post]: On why the failures labeled "AI slop" usually start earlier, with bad framing, implicit assumptions, and missing boundaries, see [AI Changes What Counts as Value in Software Creation](/posts/ai-changes-what-counts-as-value-in-software-creation/).
