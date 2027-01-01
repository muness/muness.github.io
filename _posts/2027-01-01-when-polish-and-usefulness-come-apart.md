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

## We do not want apps; we want to do things

## Good design is a fit to a moving context

You do not need a grand theory to feel this shift; look at ordinary work on your own machine. Take a polished expense-and-receipt app built for solo operators. Sketch it out on a product page and everything looks well-made: clean typography, mobile sync, custom categories, cloud backup, tidy monthly charts.

Christopher Alexander pushed back against that picture in *[Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html)*.[^alexander-1964] *"Every design problem begins with an effort to achieve fitness between two entities: the form in question and its context,"* he wrote. *"The form is the solution to the problem; the context defines the problem."* Good design does not live inside an object by itself; it is a property of the ensemble of form and context together. Because a context has infinitely many facets, we cannot list everything that makes a form "good." As Alexander observed, *"The incongruities in an ensemble are the primary data of experience,"* so he proposed that we *"treat fit as the absence of misfits"*: the chair that digs into your back, the form that forces you to retype an address you just pasted, the billing app that assumes every client pays on the same schedule. Alexander modeled those misfits as light bulbs wired together so that switching one off can flip others on. Design is the ongoing work of quieting the bulbs that stay lit as the context keeps moving.
Now look at how the job actually runs in my day-to-day life:

Herbert Simon made the matching point in *The Sciences of the Artificial*.[^simon-satisficing] *"An artifact can be thought of as a meeting point—an 'interface' in today's terms—between an 'inner' environment, the substance and organization of the artifact itself, and an 'outer' environment, the surroundings in which it operates,"* he wrote. A ship's chronometer only tells time well relative to a rolling deck; put a fragile pendulum clock in that same outer environment and its craftsmanship does not save it. Because real contexts are too complex and time-bound to optimize exhaustively, Simon named the actual search **satisficing**: *"the real economic actor is in fact a satisficer, a person who accepts 'good enough' alternatives, not because less is preferred to more but because there is no choice."*
- My receipts already arrive across Gmail and Office 365, and I star them as they come in.
- The only destination that matters is Xero or QuickBooks, because that is what my accountant actually works in.
- The real job is pulling starred receipts out of email, turning email confirmations into PDFs, attaching them to transactions in Xero or QuickBooks, and labeling each thread processed so nothing gets missed or double-counted.

Put a polished standalone expense app in the middle of that loop and it becomes friction. Because it keeps everything inside its own cloud database and category tree, it turns a straight pipe from email into Xero into another inbox to babysit and re-export. A rough local script that reads starred receipts straight out of Gmail and Office 365, pushes them into Xero or QuickBooks, and labels each thread processed looks plain, yet it has far fewer misfits for that job.

The same pattern shows up everywhere work runs through an agentic harness. We do not want *apps*; we want to *do things*. If my harness cannot reach into at least the relevant parts of a tool or service (searching email, pulling saved highlights through a Readwise MCP server, or placing an order from the conversation where I worked through a problem), the product fails for that job no matter how polished its native app looks. As Thompson put it when describing shopping through his own agent, *"The agent that I want to help me buy is the agent who helped me understand and craft a solution to my problem."* The crazy workarounds I still have to rig up just to buy something from Amazon or Walmart from inside my harness are a warning light: a clash between closed app walls and how work happens now.

If a polished native app can fail a job while a rough script or harness integration succeeds, then our usual single scale from "slop" to "well-made" is measuring the wrong thing.

## Good design is *fit to a moving context*

Alexander also separated two ways design happens. In an **unselfconscious** process, the person living with the form repairs misfits directly and locally, patching a roof where it leaks or shaving a tool handle until it stops raising blisters. In a **selfconscious** process, a specialist works apart from the context and designs one finished form in advance for many people to use.
Architects, economists, and product thinkers mapped out why long before LLMs existed.

Woodworking makes the difference plain. A hand-planed walnut cabinet takes weeks to build and sits in a dining room for thirty years. A plywood jig screwed together in ten minutes holds one board at the exact angle you need for today's cuts, then goes into the scrap bin at five o'clock. Calling the jig "bad carpentry" because it lacks dovetails misses the context it was built to fit.

Herbert Simon made a similar point in *The Sciences of the Artificial*.[^simon-satisficing] *"An artifact can be thought of as a meeting point—an 'interface' in today's terms—between an 'inner' environment, the substance and organization of the artifact itself, and an 'outer' environment, the surroundings in which it operates."* A ship's chronometer only tells time well relative to a rolling deck; put a pendulum clock in that same outer environment and its craftsmanship does not save it. Because real contexts are too complex and time-bound to optimize exhaustively, Simon named the search **satisficing**: *"the real economic actor is in fact a satisficer, a person who accepts 'good enough' alternatives, not because less is preferred to more but because there is no choice."*

Alexander also separated two ways design happens. In an **unselfconscious** process, the person living with the form repairs misfits directly and locally, patching a roof where it leaks or shaving a tool handle until it stops raising blisters. In a **selfconscious** process, a specialist works apart from the context and designs one finished form in advance for many people to use. For most of software's history, building software took weeks or months, which forced almost all of it into the selfconscious model. An independent developer built one *averaged-to-target-user-archetype app* and sold it to thousands of people; buyers bent their workflows around the app's opinions because building a local fix cost too much.

Evolutionary biology ran into the same misunderstanding around the word *fitness*. When people hear "survival of the fittest," they picture an organism that is stronger, sleeker, or better engineered. Biologists do not mean that. Fitness is strictly a relation between a form and a **niche**, and niches move across both time and space. Shift the climate, change the predators, or alter what food costs to reach, and yesterday's pinnacle of adaptation becomes expensive dead weight.

Now let's walk through a familiar piece of software: a polished expense-and-receipt app built for solo operators. Sketch it on a product page and everything looks well-made. Clean typography, mobile sync, custom categories, cloud backup, tidy monthly charts.

Evolutionary biology ran into the same misunderstanding around the word *fitness*. When people hear "survival of the fittest," they picture an organism that is stronger, sleeker, and *better engineered*. Biologists do not mean that. Fitness is strictly a relation between a form and a **niche**, and niches move across time and space. Shift the climate, change the predators, or alter what food costs to find, and yesterday's pinnacle of adaptation becomes dead weight.

- What if their receipts already land in one email label and their accountant wants one exact CSV layout four times a year?
- What if the job takes twenty minutes a quarter and operates on files already sitting in a local folder?
Richard Dawkins sharpened where selection actually acts in *The Extended Phenotype*.[^dawkins-extended] Selection does not stop at an organism's skin: a beaver's dam and a caddisfly's stone house are built out of the surrounding environment, yet they are part of what gets selected for or against. As Dawkins put it, *"The gene's extended phenotypic effect, say an increase in the height of the dam, affects its chances of survival in precisely the same sense as in the case of a gene with a normal phenotypic effect, such as an increase in the length of the tail."*

Notice where those misfits sit. Almost none of them show up inside the app's own screenshots. They sit in the space *around* the app.

Richard Dawkins named this boundary for biology in *The Extended Phenotype*.[^dawkins-extended] Selection does not stop at an organism's skin: a beaver's dam and a caddisfly's stone house are built out of the surrounding environment, yet they are part of what gets selected for or against. As Dawkins put it, *"The gene's extended phenotypic effect, say an increase in the height of the dam, affects its chances of survival in precisely the same sense as in the case of a gene with a normal phenotypic effect, such as an increase in the length of the tail."* Michael Jackson made the exact parallel point for software in *[The World and the Machine](https://users.ece.utexas.edu/~perry/education/SE-Intro/jackson-icse95.pdf)*: *"The requirement — that is, the problem — is in the world; the machine is the solution we construct,"* because *"Our customers want us to engineer effects in the world, not in the machine."*[^jackson-1995]
Dawkins made a second point in *The Blind Watchmaker* that cuts straight through craft nostalgia.[^dawkins-blind] Cumulative local selection favors whatever survives *here and now*, not elegance or polish. He points to the vertebrate retina: *"Each photocell is, in effect, wired in backwards, with its wire sticking out on the side nearest the light,"* creating a blind spot where the optic nerve exits, a layout that *"would offend any tidy-minded engineer!"* That wiring persists because evolution cannot cross *"disadvantageous intermediates"* to tear down an eye and rewire it from scratch while keeping the animal alive.

Kathy Sierra turned that boundary into a clear quality function for software in *Badass: Making Users Awesome*.[^sierra-badass] *"The answer doesn't live in the sustainably successful products or services,"* she wrote. *"The answer lives in those who use them."* In her Superset Exercise, she asks product builders to look past the app itself and ask what bigger activity it serves: *"Your thing is a subset of some bigger, more compelling thing."* Nobody wants to admire an expense tracker's settings menu or spring animations; they want clean quarterly books in twenty minutes so they can get back to their real work. Put Dawkins, Jackson, and Sierra side by side and the unit of selection is unmistakable. It is never the standalone app in an App Store screenshot. It is the user's **extended phenotype** (their local folders, half-clean spreadsheets, email labels, scripts, and handoffs) and whether the whole loop makes *them* more capable in the world.
Biology pays a steep penalty for starting over. Until recently, software paid a form of that penalty too, so the industry settled into a narrow set of body plans: packaged desktop apps, SaaS dashboards, and selfconscious mobile apps amortized across years and thousands of users. When coding agents drop development cost, you stop having to pay for ten years of durability on a three-week problem.[^delete-it]

A polished standalone app often looks crisp inside its own window while adding friction at every edge where it meets the rest of your day. A plain local script that reads the exact folder you already use and writes the exact CSV your accountant expects has fewer misfits for that niche, and makes you more effective in your actual context, even if nobody would put it in a design portfolio.
The result looks like the **Cambrian explosion** in biology: a sudden opening of Design Space where a change in the environment produces a burst of wildly different body plans at once.[^cambrian] The fitness function for software did not disappear. *Making users awesome* still matters as much as it ever did. What changed is how many body plans can get you there: throwaway scripts, personal agents, headless CLIs, and malleable single-user tools wired straight into your extended phenotype, right alongside durable shared systems.

Dawkins made a second point in *The Blind Watchmaker* that cuts straight through craft nostalgia.[^dawkins-blind] Cumulative local selection favors whatever survives *here and now*, not clean-sheet elegance. He points to the vertebrate retina: *"Each photocell is, in effect, wired in backwards, with its wire sticking out on the side nearest the light,"* creating a blind spot where the optic nerve exits, a layout that *"would offend any tidy-minded engineer!"* That wiring persists because evolution cannot cross *"disadvantageous intermediates"* to tear down an eye and rewire it from scratch while keeping the animal alive.
A lot of the anxiety around "well-made software" comes from mistaking one body plan losing its monopoly for its quality function collapsing. A Cambrian explosion is noisy by nature. Strange, rough forms show up everywhere, many brittle variants die off as soon as delayed selection catches up, and a smaller set of lineages endure because they fit the hard constraints of their niche.

Biology pays a brutal penalty for starting over. Until recently, software paid a steep version of that penalty too, so teams amortized one durable, general-purpose app across years and thousands of users. When rebuilding a local tool gets cheap, you stop having to pay for ten years of durability on a three-week problem.[^delete-it]
## Slop is delayed selection, not missing polish

## So anything that works today is fine, right?

Ship rough scripts, forget craft, and let whatever survives win?

No. Forget aesthetic pride for a second. We use words like *well-made* and *slop* as if every piece of software lived in the same selection environment.[^shibboleth] It does not.

| Kind of niche | How to recognize it | What happens when a misfit slips through |
| --- | --- | --- |
| **Fast-feedback local niche** | One person builds and runs the tool on their own data, sees the result immediately, and owns any cleanup. | You spot the misfit on the next run, fix it in minutes, or delete the script. |
| **Delayed-selection shared niche** | Output crosses time, teams, accounts, or external systems, and failures hide behind happy paths. | The tool looks fine in a demo while reality sends the bill weeks later to customers, teammates, or auditors. |

Watch what happens when you compare two rough tools side by side.

In a fast-feedback local niche, suppose you throw together a twenty-line script to pull starred receipts or convert a quarterly bank export for your accountant. You check the row count and totals against your statement, spot any mismatch immediately, and tweak or delete the script when you are done. Calling that script "slop" because it lacks a settings screen or polished error dialogs is **craft absolutism**. Demanding packaged-app polish there is solving a misfit nobody had.

Now suppose a team throws together an expense-approval tool for a forty-person company over a weekend. Look at how it behaves on Friday afternoon:

Every screen looked alive. Nothing crashed. Over the next two months, retried webhooks double-post reimbursements, an unauthenticated route leaks payroll notes, and a quiet schema tweak drops tax codes until quarter-end close.
Whenever you judge whether roughness is harmless or dangerous, ask:

> **When a misfit slips into this software, how fast does reality hit back, and who pays the bill?**

Daniel Dennett gives the right vocabulary for this split in *Darwin's Dangerous Idea*.[^dennett-ddi] Dennett separates **skyhooks** from **cranes** inside *Design Space*: *"Skyhooks are miraculous lifters, unsupported and insupportable. Cranes are no less excellent as lifters, and they have the decided advantage of being real."* A skyhook is a standard or force assumed to hover above history and selection; a crane is a mechanism built from below on earlier adaptations. Inside Design Space, Dennett also distinguishes what he calls **forced moves** (*"In chess, when there is only one way of staving off disaster, it is called a forced move"*), noting that the reasons behind a move *"can be deep or shallow."* Deep forced moves follow from hard constraints of physics, mathematics, or logic; shallow ones are historical lock-ins that feel necessary only because of the path a lineage happened to take.
Daniel Dennett gives us the vocabulary for this split in *Darwin's Dangerous Idea*.[^dennett-ddi] Dennett separates **skyhooks** from **cranes** inside *Design Space*: *"Skyhooks are miraculous lifters, unsupported and insupportable. Cranes are no less excellent as lifters, and they have the decided advantage of being real."* A skyhook is a standard or force assumed to hover above history and selection; a crane is a mechanism built from below on earlier adaptations. Inside Design Space, Dennett also distinguishes **forced moves** (*"In chess, when there is only one way of staving off disaster, it is called a forced move"*), noting that the reasons behind a move *"can be deep or shallow."* Deep forced moves follow from hard constraints of physics, mathematics, or logic; shallow ones are historical lock-ins that feel necessary only because of path dependence.

Treating packaged-app polish as a timeless standard of quality treats craft as a skyhook, mistaking a shallow historical adaptation for a law of nature. Custom chrome, universal preference panes, and tidy CRUD screens for common utilities existed because users could not build their own glue. **Deep forced moves** do not disappear when the environment shifts. If software moves money, enforces permissions, coordinates across people, or makes commitments to outside systems, the world still imposes hard invariants: idempotency, authentication, explicit ownership, audit trails, and checks at the boundary.[^taking-apart]

Dennett also borrows Karl Popper's line about the jump from blind Darwinian organisms to **Popperian creatures**: organisms that build an inner selective environment that, as Popper put it, *"permits our hypotheses to die in our stead."*[^dennett-ddi] Blind selection tests variants by letting bad ones die in the world. That is fine when the death is a broken parser on your own laptop. It is reckless when the death is a double-wired payment or silent data corruption handed to someone else.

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

The craft that matters is learning to read the niche you are in, and knowing which misfits are cheap to live with and which ones will eventually cost your stakeholders.

Whenever you are deciding how much craft to put into software, or tempted to dismiss someone else's rough tool as slop, you need questions to reach for.
| **Niche scope** | Is this for one person this week, a team this quarter, or ten thousand strangers over five years? | Expected lifespan and who has to live with the form. | Building packaged-app durability for a disposable jig, or vice versa. |
| **Extended phenotype** | What files, workflows, exports, and handoffs outside the window decide whether this works? | Where the real unit of selection lives. | Polishing the app interior while imposing friction at every boundary. |
| **Selection delay** | If a misfit slips through, do I see it on this run or does someone else discover it months later? | Fast-feedback versus delayed-selection risk. | Treating a smooth demo as proof of fitness in a high-consequence domain. |
| **Risk owner** | Who pays when circumstances shift: the builder, the user, or a third party? | Whether accountability stays with the person making the trade-off. | Offloading maintenance and failure cost onto teammates or customers. |
| **Forced move vs. habit** | Strip away familiar polish: which invariants still break if dropped? | Domain constraints versus stranded craft habits. | Defending skyhook aesthetics while missing real boundaries. |
| **Rebuild cost** | What happens if we keep this plain today and regenerate it when the context moves? | Whether upfront durability is earning its keep. | Paying biological-style path-dependency costs on software that could be rebuilt. |
Do not run every question on a throwaway shell script. Pick the one that separates a harmless rough edge from a delayed bill. Remember the limit of doing this from a product spec or a screenshot: you rarely discover the real misfits in the abstract. You find them by watching people work in their actual environment, where their local files, workarounds, and habits collide with the tool.
Through most of software's history, materializing a working tool took weeks or months. Under those economics, software settled into a narrow set of body plans: packaged desktop apps, SaaS dashboards, and selfconscious mobile apps built for an averaged buyer. Users lived with misfits at the edges because building local alternatives cost too much, and teams treated packaged polish as synonymous with good design.
Coding agents drop materialization cost, and the result looks a lot like the **Cambrian explosion** in biology: a sudden opening of Design Space where a shift in constraints produces a burst of wildly different body plans at once.[^cambrian] On the local side, users can assemble throwaway scripts, personal agents, headless CLIs, and malleable single-user tools wired straight into their extended phenotype instead of renting an averaged app. On the shared side, cheap generation makes it just as easy to manufacture *illusions of fit* in delayed-selection domains, shipping software that passes a Friday demo while hiding broken invariants that will not fail until weeks later. A Cambrian explosion is noisy by nature. Strange, rough forms show up everywhere, many brittle variants die off as soon as delayed selection catches up, and a smaller set of lineages endure because they nail the forced moves.
Ben Thompson has been tracing the same inversion across consumer and enterprise software: *"Agents are the ultimate Aggregators; they reveal apps as a means, not an ends,"* he wrote, arguing that *"There is zero defensibility from burying essential functionality in a user interface"* and that *"All software is going to be headless, whether it wants to be or not."*[^thompson-apps] We do not want *apps*; we want to *do things*, and increasingly that work runs through an agentic harness. If my harness cannot reach into at least the relevant parts of a tool or service (searching email, pulling saved highlights through a Readwise MCP server, or placing an order inside the same conversation where I worked through a problem), the product fails for that job no matter how polished its native app looks. As Thompson put it when describing shopping through his own agent, *"The agent that I want to help me buy is the agent who helped me understand and craft a solution to my problem."* The crazy workarounds I still have to rig up just to buy something from Amazon or Walmart from inside my harness are a flashing light bulb in Alexander's terms: a misfit between closed app walls and how the work actually happens now.
I think a lot of the anxiety around "well-made software" comes from mistaking one body plan losing its monopoly for the quality function collapsing. Making users awesome still matters as much as it ever did. The craft that holds up is learning to read the niche you are actually in, and knowing which misfits are cheap to live with and which ones will eventually send a bill.
## Sources and notes

[^thompson-apps]: Ben Thompson, ["Apps, Agents, and Aggregation"](https://stratechery.com/2026/apps-agents-and-aggregation/) (Stratechery, September 28, 2026), ["iOS and AI, The App Inversion, AI Abstraction"](https://stratechery.com/2026/ios-and-ai-the-app-inversion-ai-abstraction/) (December 9, 2026), ["AI Computers"](https://stratechery.com/2026/ai-computers/) (December 14, 2026), and ["Skydive, The Transition Period, Claude Widgets"](https://stratechery.com/2026/skydive-the-transition-period-claude-widgets/) (December 16, 2026).

[^alexander-1964]: Christopher Alexander, *Notes on the Synthesis of Form* (Harvard University Press, 1964), pp. 15 and 26, on form-context fit, misfits as primary data, and the contrast between unselfconscious and selfconscious design processes. For Alexander's hundred-light-bulb convergence model on why complex systems must adapt in independent subsystems, see [Taking Things Apart](/posts/taking-things-apart/) and my 2005 notes in [On Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html).

[^simon-satisficing]: Herbert A. Simon, *The Sciences of the Artificial* (MIT Press, 1969; 3rd ed., 1996), pp. 6–7 on artifacts as an interface between inner and outer environments and p. 29 on satisficing; see also "Rational Choice and the Structure of the Environment," *Psychological Review* 63, no. 2 (1956): 129–138.

[^sierra-badass]: Kathy Sierra, *Badass: Making Users Awesome* (O'Reilly Media, 2015), prologue and pp. 33–34 ("The Superset Exercise"), arguing that enduring product success lives in making users capable inside the larger context they care about rather than polishing the tool in isolation.

[^dawkins-extended]: Richard Dawkins, *The Extended Phenotype: The Gene as the Unit of Selection* (Oxford University Press, 1982), on phenotypic effects extending beyond the organism's body into shared artifacts such as beaver dams and caddisfly houses.

[^taking-apart]: For Michael Jackson's parallel framing (*The World and the Machine*), Alexander's light-bulb coupling model, and how to separate accidental coupling from necessary invariants using counterfactuals before reality hits back, see [Taking Things Apart](/posts/taking-things-apart/).

[^dawkins-blind]: Richard Dawkins, *The Blind Watchmaker* (Longman / W. W. Norton, 1986), on cumulative local selection, disadvantageous intermediates, and the backward-wired vertebrate retina.

[^delete-it]: On keeping the decisions, invariants, and checks while treating code itself as disposable when circumstances shift, see [Delete It!](/posts/delete-the-code-keep-what-we-learned/).

[^cambrian]: In paleobiology, the Cambrian explosion (~539–520 million years ago) marks the geologically rapid diversification of most major animal body plans (phyla) as shifting ecological and developmental constraints opened new regions of design space; see ["The Cambrian explosion"](https://www.cell.com/current-biology/fulltext/S0960-9822(15)00498-4), *Current Biology* (2015), and Dennett's discussion of the Cambrian Explosion and Burgess Shale body plans in *Darwin's Dangerous Idea* (1995).

[^shibboleth]: On how calling work `AI slop` turns engineering judgment into a tribal marker instead of inspecting what failed and who owns it, see [AI as Shibboleth](/posts/ai-as-shibboleth/).

[^dennett-ddi]: Daniel C. Dennett, *Darwin's Dangerous Idea: Evolution and the Meanings of Life* (Simon & Schuster, 1995), p. 75 on *skyhooks* versus *cranes*, pp. 128–129 on deep versus shallow *forced moves* in Design Space, and p. 375 on *Popperian creatures* (quoting Karl Popper).

[^value-post]: On why the failures labeled "AI slop" usually start earlier, with bad framing, implicit assumptions, and missing boundaries, see [AI Changes What Counts as Value in Software Creation](/posts/ai-changes-what-counts-as-value-in-software-creation/).
