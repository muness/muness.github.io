---
title: "When Polish and Usefulness Come Apart"
date: 2027-01-02 08:30:00 -0500
author: muness
toc: true
comments: true
excerpt: "Fitness in evolution is not a quality score; it is a fit to a niche that moves in time and space. Software craft is running into the same ecological shift."
---

Every few weeks, a version of the same note makes the rounds on developer feeds: Independent app makers look at recent quarters of revenue and notice fewer people willing to pay for well-made software. There will always be people who appreciate good design and a well-thought-out solution, they say, before asking: will those people still form a market large enough for independent developers to make a living from apps?

The confusion starts when software people poured care into stops making money, and everyone explains it away with a story about declining taste, slop taking over. Before answering what makes a design "good," look at what moved under the indie developer's feet.

## We do not want apps; we want to do things

Take a polished expense-and-receipt app built for solo operators. Sketch it out on a product page and everything looks well-made: clean typography, mobile sync, custom categories, cloud backup, tidy monthly charts.

Now look at how the job runs in my day-to-day life:

- My receipts arrive across Gmail and Office 365, and I star them as they come in.
- The only destination that matters is Xero or QuickBooks, because that is what my accountant works in.
- The job is pulling starred receipts out of email, turning email confirmations into PDFs, attaching them to transactions in Xero or QuickBooks, and labeling each thread processed so nothing gets missed or double-counted.

Put a polished standalone expense app in the middle of that loop and it becomes friction. Because it keeps everything inside its own cloud database and category tree, it turns a straight pipe from email into Xero into another inbox to babysit and re-export. A rough local script that reads starred receipts out of Gmail and Office 365, pushes them into Xero or QuickBooks, and labels each thread processed looks plain, yet it has fewer misfits for that job.

The same pattern shows up everywhere work runs through an agentic harness (the agent setup wired into your tools and files). We do not want *apps*; we want to *do things*. If my agent cannot reach into at least the relevant parts of a tool or service (searching email, pulling saved highlights through Readwise's connector, or placing an order from the conversation where I worked through a problem), the product fails for that job no matter how polished its native app looks. Ben Thompson has been tracing this inversion across consumer and enterprise software: *"Agents are the ultimate Aggregators; they reveal apps as a means, not an ends,"* he wrote, arguing that *"There is zero defensibility from burying essential functionality in a user interface"* and that *"All software is going to be headless, whether it wants to be or not."*[^thompson-apps] Describing shopping through his agent, he put it more directly: *"The agent that I want to help me buy is the agent who helped me understand and craft a solution to my problem."* The workarounds I have to rig up to buy from Amazon or Walmart inside my agent setup are a warning light: a clash between closed app walls and how work happens now.

If a polished native app can fail a job while a rough script or agent integration succeeds, then our usual single scale from "slop" to "well-made" is measuring the wrong thing.

## Good design is *fit to a moving context*

Long before LLMs existed, Christopher Alexander pushed back against treating good design as an intrinsic property of an object in *[Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html)*.[^alexander-1964] *"Every design problem begins with an effort to achieve fitness between two entities: the form in question and its context,"* he wrote. *"The form is the solution to the problem; the context defines the problem."* Good design does not live inside an object; it is a property of form *and* context together.

Because a context has infinitely many facets, we cannot list everything that makes a form "good." As Alexander observed, *"The incongruities in an ensemble are the primary data of experience,"* so he proposed that we *"treat fit as the absence of misfits"*: the chair that digs into your back, the form that forces you to retype an address you just pasted, the expense app that forces a detour outside the ledger your accountant uses.

Herbert Simon made a similar point in *The Sciences of the Artificial*.[^simon-satisficing] *"An artifact can be thought of as a meeting point—an 'interface' in today's terms—between an 'inner' environment, the substance and organization of the artifact itself, and an 'outer' environment, the surroundings in which it operates."* A ship's chronometer only tells time well relative to a rolling deck; put a pendulum clock in that same outer environment and its craftsmanship does not save it. Because real contexts are too complex and time-bound to optimize exhaustively, Simon named the search **satisficing**: *"the real economic actor is in fact a satisficer, a person who accepts 'good enough' alternatives, not because less is preferred to more but because there is no choice."*

Alexander also separated two ways design happens. In an **unselfconscious** process, the person living with the form repairs misfits directly and locally, patching a roof where it leaks or shaving a tool handle until it stops raising blisters. In a **selfconscious** process, a specialist works apart from the context and designs one finished form in advance for many people to use. For most of software's history, building software took weeks or months, which forced almost all of it into the selfconscious model. An independent developer built one app aimed at an average buyer and sold it to thousands of people; buyers bent their workflows around the app's opinions because building a local fix cost too much.

That setup made it easy to mistake the packaged app for the goal. Kathy Sierra cut through that habit in *Badass: Making Users Awesome*.[^sierra-badass] *"The answer doesn't live in the sustainably successful products or services,"* she wrote. *"The answer lives in those who use them."* In her Superset Exercise, she asks product builders to look past the app and ask what bigger activity it serves: *"Your thing is a subset of some bigger, more compelling thing."* Nobody wants to admire an expense tracker's settings menu or spring animations; they want clean quarterly books in twenty minutes so they can get back to their work.

Sierra's companion warning checks DIY hubris: cognitive processing and willpower draw from the same scarce pool, so every clumsy interaction, forced choice, or half-broken workaround creates **cognitive leaks** that drain the user before they get to the work.[^sierra-badass] A rough local script only beats a calm, well-designed app when the maintenance burden it adds is smaller than the friction it removes. Once babysitting your glue costs more willpower than the task, software that takes the thinking off your head wins again. For individual tools, free clones now show up in hours, so calm UX only turns into a paying subscription when someone also owns the ongoing maintenance and edge cases underneath it.

## Fitness is a niche, and software hit a Cambrian explosion

Evolutionary biology ran into the same misunderstanding around the word *fitness*. When people hear "survival of the fittest," they picture an organism that is stronger, sleeker, and *better engineered*. Biologists do not mean that. Fitness is a relation between a form and a **niche**, and niches move across time and space. Shift the climate, change the predators, or alter what food costs to find, and yesterday's pinnacle of adaptation becomes dead weight.

Richard Dawkins sharpened where selection acts in *The Extended Phenotype*.[^dawkins-extended] Selection does not stop at an organism's skin: a beaver's dam and a caddisfly's stone house are built out of the surrounding environment, yet they are part of what gets selected for or against. As Dawkins put it, *"The gene's extended phenotypic effect, say an increase in the height of the dam, affects its chances of survival in precisely the same sense as in the case of a gene with a normal phenotypic effect, such as an increase in the length of the tail."*

Put Dawkins and Sierra side by side and the unit of selection for software is unmistakable. It is never the standalone app in an App Store. It is the user's **extended phenotype** (their inboxes, accounting ledger, email labels, local scripts, agent setup, and handoffs) and whether the system *makes them more capable in the world* without draining their cognitive budget or hijacking their attention.[^taking-apart]

Not every clash at that boundary is an innocent misfit, though. Dawkins pushed the extended phenotype further in his chapters on parasites, manipulation, and **arms races**: *"An animal's behaviour tends to maximize the survival of the genes 'for' that behaviour, whether or not those genes happen to be in the body of the particular animal performing it."* When Amazon or Walmart make checkout hostile to an agent, they are not clinging to old craft; their closed storefronts are competing systems built to steer your behavior toward ads, upsells, and lock-in. The friction is an arms race over whose loop controls the transaction.

Evolution also explains why software looked so uniform for so long. In *The Blind Watchmaker*, Dawkins cuts through craft nostalgia.[^dawkins-blind] Cumulative local selection favors whatever survives *here and now*, not elegance or polish. He points to the vertebrate retina: *"Each photocell is, in effect, wired in backwards, with its wire sticking out on the side nearest the light,"* creating a blind spot where the optic nerve exits, a layout that *"would offend any tidy-minded engineer!"* That wiring persists because evolution cannot cross *"disadvantageous intermediates"* to tear down an eye and rewire it from scratch while keeping the animal alive.

Biology pays a steep penalty for starting over. Until recently, software paid a form of that penalty too, so the industry settled into a narrow set of body plans: packaged desktop apps, SaaS dashboards, and selfconscious mobile apps whose build cost was spread across years and thousands of users. When coding agents drop development cost, you stop having to pay for ten years of durability on a three-week problem.[^delete-it]

The result looks like the **Cambrian explosion** in biology: a sudden shift in the environment that produces a burst of wildly different body plans at once.[^cambrian] What makes software good did not change. *Making users awesome* still matters. What changed is how many forms can get you there: throwaway scripts, personal agents, headless CLIs, and easy-to-modify personal tools wired into your setup, alongside durable shared systems.

The anxiety around "well-made software" comes from mistaking one format losing its monopoly for quality collapsing. A Cambrian explosion is noisy by nature. Strange, rough forms show up everywhere, many brittle variants die off as soon as real use catches up with them, and a smaller set endure because they hold up under the hard constraints of their niche.

## Slop is what breaks later, not an aesthetic

Ship rough scripts, forget craft, and let whatever survives win? No. We use words like *well-made* and *slop* as if every piece of software faced the same consequences when something breaks.[^shibboleth] It does not.

| Kind of tool | How to recognize it | What happens when something breaks |
| --- | --- | --- |
| **Personal tool, fast feedback** | One person builds and runs the tool on their own data, sees the result immediately, and owns any cleanup. | You spot the mistake on the next run, fix it in minutes, or delete the script. |
| **Shared system, late failure** | Output crosses time, teams, accounts, or external systems, and failures hide behind happy paths. | The tool looks fine in a demo while reality sends the bill weeks later to customers, teammates, or auditors. |

Watch what happens when you compare two rough, "AI-slopped" tools side by side.

In a personal tool with fast feedback, suppose you throw together a twenty-line script to pull starred receipts or convert a quarterly bank export for your accountant. You check the row count and totals against your statement, spot any mismatch immediately, and tweak or delete the script when you are done. Calling that script "slop" because it lacks a settings screen or polished error dialogs confuses polish with usefulness. Demanding packaged-app polish there is solving a misfit nobody had.

In a shared system where failures show up late, cheap generation creates the opposite danger: *illusions of fit*. Before coding agents, building a fragile house of cards still took months of work, so reality usually knocked it over while it was small. Now a CEO can build a **skyscraper of cards** over a weekend—clean screens, happy-path demos, green badges—and inflict it on customers, developers, marketers, and support teams on Monday morning, while broken permissions, silent corruption, and unmaintainable coupling wait weeks or months to fail.[^premature-commitment]

Part of why that illusion worked is that surface polish used to be a costly signal. When software was expensive to build, a clean interface and tidy presentation correlated with effort, experience, and someone having worked through the hard cases underneath, because faking polish without doing that work was rarely worth the trouble. Cheap generation broke that correlation: form is now nearly free whether or not any coherent understanding sits behind it. People transfer credibility from form to substance, so polished software on weak foundations gets trusted, funded, and shipped faster than rough software would have in the past.

Whenever you judge whether *slop* is harmless or dangerous, ask:

> **When a misfit slips into this software, how fast does reality hit back, and who pays for it?**

That question separates craft habits left over from an older market from hard guarantees that still bite no matter how cheap code gets. Daniel Dennett gives us vocabulary for that distinction in *Darwin's Dangerous Idea*.[^dennett-ddi] Dennett separates **skyhooks** from **cranes**: *"Skyhooks are miraculous lifters, unsupported and insupportable. Cranes are no less excellent as lifters, and they have the decided advantage of being real."* A skyhook is a standard assumed to sit above history and use; a crane is a mechanism built from below on what works. Dennett also distinguishes **forced moves** (*"In chess, when there is only one way of staving off disaster, it is called a forced move"*), noting that the reasons behind a move *"can be deep or shallow."* Deep forced moves follow from hard constraints of physics, mathematics, or logic; shallow ones are historical lock-ins that feel necessary only because things have always been built that way.

Treating packaged-app polish as a timeless standard of quality treats craft as a skyhook, mistaking a shallow historical habit for a law of nature. Custom visual polish, universal preference panes, and tidy CRUD screens for common utilities existed because users could not build their own glue. **Deep forced moves** do not disappear when the environment shifts. If software moves money, enforces permissions, coordinates across people, or fulfills commitments to outside systems, the world still imposes hard guarantees: idempotency, authentication, explicit ownership, records of what happened, and checks at the boundary.[^taking-apart]

Dennett borrows Karl Popper's line about testing ideas safely before acting on them, building checks that *"permits our hypotheses to die in our stead."*[^dennett-ddi] Learning by letting bad attempts fail in the real world works fine when the failure is a broken parser on your laptop. It is reckless when the failure is a double-wired payment or corrupted data in a vendor system.

That clarifies what **slop** is. Slop is not "looks rough" or "lacks polish." **Slop is unexamined misfit, especially when the bill arrives late or lands on someone else.**[^value-post]

## Where craft still has a niche

If rough scripts work in personal niches and packaged apps are losing their moat, what still pays the rent? When developers talk about "well-made software" losing its market, they bundle different kinds of craft together. Let's tease them apart:

- **Polish that compensated for high build cost.** Thin CRUD apps, personal utilities, and averaged wrappers whose main moat was "writing this yourself takes three months." That niche is shrinking, and scolding buyers about taste will not bring it back.
- **High-consequence guarantees buyers do not want to own.** Accounting, payments, security, backups, privacy, regulated workflows, and multi-party coordination all fail late and expensively. Building something that looks like a billing system is getting cheaper every year. Maintaining a system for edge cases, reconciliation, liability, and ongoing checks when bank APIs or tax rules change is not. Buyers pay so they do not carry that risk.
- **Hard-won problem framing.** A user can only build a local fix for corner cases they know. In gnarly domains (audio routing, financial modeling, clinical scheduling, diagnostics), much of the craft is knowing *which* mistakes hurt before the user runs into them, and shaping the tool around those trade-offs. What people pay for there is accumulated domain judgment, not polish.
- **Tools built to work with the rest of your setup.** Apps that lock data inside closed worlds now compete with users' scripts, workflows, and agent setups. Tools built around plain files (thank you, Obsidian for rescuing our personal notes!), inspectable formats, clean CLIs, stable APIs, tool connectors (like MCP), and predictable boundaries become *more* valuable when users assemble their glue, because they slot into the user's environment instead of fighting it.

Dig into an investment into craft from the niche's point of view:

> **Does this craft stop something from breaking, or polish something buyers stopped paying for?**

The takeaway? What looks like the market rejecting good design and adopting slop is the market unbundling it, breaking the iPhone-era bundling of polish with usefulness. Ben Thompson traces that pattern to Clayton Christensen's **Law of Conservation of Attractive Profits**: *"when modularity and commoditization cause attractive profits to disappear at one stage in the value chain, the opportunity to earn attractive profits with proprietary products will usually emerge at an adjacent stage."*[^conservation-profits] Value did not vanish when packaged apps broke apart; it moved to where the pieces get stitched back together: toward the agent setup holding your context on one side, and toward products that carry the cost of late failures, spare your attention, bring hard-won domain judgment, or work cleanly with the rest of your setup on the other.

The craft that matters is learning to read the niche you are in, and knowing which misfits are cheap to live with and which ones will cost your customers, teammates, or business.

## Sources and notes

[^thompson-apps]: Ben Thompson, ["Apps, Agents, and Aggregation"](https://stratechery.com/2026/apps-agents-and-aggregation/) (Stratechery, September 28, 2026), ["iOS and AI, The App Inversion, AI Abstraction"](https://stratechery.com/2026/ios-and-ai-the-app-inversion-ai-abstraction/) (December 9, 2026), ["AI Computers"](https://stratechery.com/2026/ai-computers/) (December 14, 2026), and ["Skydive, The Transition Period, Claude Widgets"](https://stratechery.com/2026/skydive-the-transition-period-claude-widgets/) (December 16, 2026).

[^alexander-1964]: Christopher Alexander, *Notes on the Synthesis of Form* (Harvard University Press, 1964), pp. 15 and 26, on form-context fit, misfits as primary data, and the contrast between unselfconscious and selfconscious design processes. For Alexander's hundred-light-bulb convergence model on why complex systems must adapt in independent subsystems, see [Taking Things Apart](/posts/taking-things-apart/) and my 2005 notes in [On Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html).

[^simon-satisficing]: Herbert A. Simon, *The Sciences of the Artificial* (MIT Press, 1969; 3rd ed., 1996), pp. 6–7 on artifacts as an interface between inner and outer environments and p. 29 on satisficing; see also "Rational Choice and the Structure of the Environment," *Psychological Review* 63, no. 2 (1956): 129–138.

[^sierra-badass]: Kathy Sierra, *Badass: Making Users Awesome* (O'Reilly Media, 2015), prologue and pp. 33–34 ("The Superset Exercise"), on making users capable inside the larger context they care about, and on cognitive leaks / scarce cognitive resources (also developed in her 2012 Business of Software talk, ["Building the Minimum Badass User"](https://businessofsoftware.org/2012/11/kathy-sierra-building-the-minimum-badass-user/)).

[^dawkins-extended]: Richard Dawkins, *The Extended Phenotype: The Gene as the Unit of Selection* (Oxford University Press, 1982; rev. ed. 1999), on animal artifacts such as beaver dams and caddisfly houses, and Ch. 4 and 12–13 (p. 233) on arms races and manipulation of host behavior by competing replicators.

[^taking-apart]: For Michael Jackson's parallel framing (*The World and the Machine*), Alexander's light-bulb coupling model, and how to separate accidental coupling from necessary guarantees using counterfactuals before reality hits back, see [Taking Things Apart](/posts/taking-things-apart/).

[^dawkins-blind]: Richard Dawkins, *The Blind Watchmaker* (Longman / W. W. Norton, 1986), on cumulative local selection, disadvantageous intermediates, and the backward-wired vertebrate retina.

[^delete-it]: On keeping the decisions, hard rules, and checks while treating code itself as disposable when circumstances shift, see [Delete It!](/posts/delete-the-code-keep-what-we-learned/).

[^cambrian]: In paleobiology, the Cambrian explosion (~539–520 million years ago) marks the geologically rapid diversification of most major animal body plans (phyla) as shifting ecological and developmental constraints opened new regions of design space; see ["The Cambrian explosion"](https://www.cell.com/current-biology/fulltext/S0960-9822(15)00498-4), *Current Biology* (2015), and Dennett's discussion of the Cambrian Explosion and Burgess Shale body plans in *Darwin's Dangerous Idea* (1995).

[^shibboleth]: On how calling work `AI slop` turns engineering judgment into a tribal marker instead of inspecting what failed and who owns it, see [AI as Shibboleth](/posts/ai-as-shibboleth/).

[^premature-commitment]: On how cheap generation and polished demos accelerate premature commitment, and how teams reorganize around the shifted bottleneck once code gets cheap, see [Squeezing the Balloon](/posts/squeezing-the-balloon/), my December 2025 note on [Design in Practice: A Writeup](/posts/design-in-practice-writeup/), and [Knowledge Work Gets a Reboot](/posts/knowledge-work-gets-a-reboot/).

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), p. 75 on *skyhooks* versus *cranes*, pp. 128–129 on deep versus shallow *forced moves* in Design Space, and p. 375 on *Popperian creatures* (quoting Karl Popper).

[^value-post]: On why the failures labeled "AI slop" usually start earlier, with bad framing, implicit assumptions, and missing boundaries, see [AI Changes What Counts as Value in Software Creation](/posts/ai-changes-what-counts-as-value-in-software-creation/).

[^conservation-profits]: Ben Thompson, ["Netflix and the Conservation of Attractive Profits"](https://stratechery.com/2015/netflix-and-the-conservation-of-attractive-profits/) and ["Aggregation Theory"](https://stratechery.com/2015/aggregation-theory/) (Stratechery, 2015), quoting Clayton M. Christensen and Michael E. Raynor, *The Innovator's Solution* (Harvard Business School Press, 2003).
