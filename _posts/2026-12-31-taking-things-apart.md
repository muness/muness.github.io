---
title: "Taking Things Apart"
date: 2026-12-31 12:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Rich Hickey showed how to tell simple from easy, but left open how to spot what belongs apart. Grounded in the local, time-bound nature of knowledge, counterfactuals help you find what varies independently, what must stay coupled, and which futures are worth paying for."
---

In [*Simple Made Easy*](https://www.infoq.com/presentations/Simple-Made-Easy/), Rich Hickey separates *simple* (not braided together) from *easy* (nearby, familiar), and argues for building software from untangled parts: values, functions, queues, data, and declarative rules.

Near the end of the talk, he turns to designing abstractions of your own, pauses, and says:

> I can't totally explain how this is done. It's really the job of designing.

He offers starting points before moving on. Walk through *who, what, when, where, why, and how* to pull a problem apart. Keep repeating *"I don't know; I don't want to know"* until a component stops reaching into its neighbors' business. Then he names the skill we need:

> You have to start developing sensibilities around entanglement. You have to have entanglement radar. You want to look at some software and say, uh! ... You want to start seeing interconnections between things that could be independent.

Nobody leaves *Simple Made Easy* arguing for complecting state, identity, and time. The trouble starts on your own project, when everything looks tangled and you have to decide what to separate. Nobody hands you a list of the strands before they got braided together. Hickey goes further in *[Design, Composition and Performance](https://www.infoq.com/presentations/design-composition-performance-keynote/)* and *[Design in Practice](/posts/design-in-practice-writeup/)*, yet a question remains: how do you actually figure out what belongs apart?[^hickey-talks]

This essay is aimed at that question. Before we jump to code, we'll explore why taking systems apart is difficult. The obstacle starts with a fact about knowledge.

## Actionable knowledge is local and time-bound

Before software architecture existed as a field, economists and social scientists mapped out the constraint software designers keep rediscovering.

F. A. Hayek separated general knowledge from what he called *"the knowledge of the particular circumstances of time and place."*[^hayek-1945] General knowledge travels in books, specs, and diagrams. Particular knowledge does not. It sits scattered across the people and instruments touching reality now, and it expires as circumstances move. No planner possesses it up front; by the time you aggregate it into a report, the detail that made it actionable has been stripped away or gone stale.

Thomas Sowell turned Hayek's observation into a lens for judging decision systems in *Knowledge and Decisions*.[^sowell-1980] *"The most basic of all decisions is who shall decide,"* he wrote. Put plainly: who holds the local knowledge, what does it cost to pass that knowledge to someone else, and what feedback confirms whether the decision worked?

James C. Scott showed what happens when planners ignore this in *Seeing Like a State*.[^scott-1998] To govern from a distance, a state makes messy reality *legible*: it replaces diverse forests with straight rows of timber, or organic neighborhoods with uniform grids. That simplification works on paper and fails on the ground because it wipes out *mētis*, what Scott defines as *"a wide array of practical skills and acquired intelligence in responding to a constantly changing natural and human environment."*

Software design runs into the same trap.

Top-down architecture is central planning: imposing legibility from above. You are grouping code by how it looks neat on an org chart, rather than by which parts actually push on each other when circumstances change.

Christopher Alexander showed the math behind why that stalls adaptation in *[Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html)*, where design is a satisficing search for *fit* between a form and a moving context.[^alexander-1964] To show why some designs adapt and others stall, Alexander imagined a board of a hundred light bulbs, one for each *misfit* variable: **on** means misfit, **off** means fit. Every second, any lit bulb has a 50-50 chance of turning off (representing an attempt to fix that misfit), while any dark bulb wired to a still-lit bulb has a 50-50 chance of flipping back on (fixing one problem breaks something coupled to it). Equilibrium is all hundred bulbs off at once. How long that takes depends entirely on how the bulbs are wired:

- **No connections at all (100 isolated lights):** once a bulb goes off, nothing can relight it. The board settles in roughly 2<sup>1</sup> seconds, or **about two seconds**. Clean on paper, impossible in any real design where decisions interact.
- **Everything wired to everything (100 interconnected lights):** any lit bulb keeps waking dark ones back up, so all hundred have to switch off in the exact same second—roughly 2<sup>100</sup> seconds, or **about 10<sup>22</sup> years**, vastly longer than the age of the universe. As Alexander put it, *"For all intents and purposes the system will never adapt."*
- **Ten independent subsystems of ten tightly connected lights:** inside each cluster, all ten still have to settle together, yet once a cluster goes dark, flashing bulbs in other clusters cannot wake it back up. The whole board settles in roughly 2<sup>10</sup> seconds, or **about fifteen minutes**.

[![Alexander's 100 misfit lights: uncoupled lights settle in about 2 seconds, fully coupled lights take roughly 10^22 years, and 10 independent subsystems of 10 settle in about 15 minutes.](/assets/img/alexander-misfit-lights.svg)](/assets/img/alexander-misfit-lights.svg)

Alexander's conclusion was blunt: *"No complex adaptive system will succeed in adapting in a reasonable amount of time unless the adaptation can proceed subsystem by subsystem, each subsystem relatively independent of the others."* Problems sit in clusters of misfits that interact locally, and because the context keeps moving, you are never done once and for all. David Parnas sharpened this further for software: *"one begins with a list of difficult design decisions or design decisions which are likely to change. Each module is then designed to hide such a decision from the others."*[^parnas-1972]

That is the difference between following a fixed recipe and understanding how the parts interact. Cooking makes it plain: a recipe is a fixed script written for someone else's pantry and schedule. If you know how ingredients behave (flavor, moisture, technique, time), you can look at what is in your fridge, who is coming over, and how long you have, and cook dinner *tonight* without a recipe.

Software work runs on recipes, and inside a stable domain they work well. Recipes fail when constraints interact in ways the template never saw, when legacy pieces have to be recomposed, or when economics shift under precedents. Using the familiar pattern feels *easy* (near at hand) while introducing coupling the recipe assumed.

If you cannot rely on a fixed checklist or a frozen recipe, how do you discover the problem's dimensions? You change one piece of the situation and watch where things come apart.

## Taking things apart by varying a circumstance

Now let's talk through pressing pause on a music controller: You press the button, the music stops, and the display switches to "Paused." Sketch that on a whiteboard and it looks like a straight line.

Let's mix things up...

- What if someone pauses the music using a controller in another room? Now the button is not the - only - command source, so the display cannot flip whenever the button clicks.
- What if you press pause and the player ignores the request or times out? Now issuing a command and observing playback state separate.
- What if playback stops on the player while the display stays stuck on "Playing"? What the player is doing and what the screen shows come apart.
- What if a backend pushes live events while another answers polls? How updates arrive and how often you check are separate from playback itself.

None of those boundaries came from a textbook. You took things that happen together (button press, command delivery, playback change, screen update) and imagined circumstances where some happen without the others.[^hifi-note] Each divergence exposed a strand braided into a story, and turned Hickey's *"I don't know; I don't want to know"* into a question you can ask of any design.

Seeing things break together *today* does not prove they are coupled by the problem. Hold the problem fixed and sketch another solution. If the dependency vanishes in that sketch, the solution never required it; your solution introduced it.

## So we decouple everything, right?

Split everything into its own service, put queues between them, and call it done?

No. Forget the infrastructure cost for a second. We use *coupling* both for knots we tied by accident and for guarantees the system actually needs.

| Kind of coupling | How to recognize it | What happens when you remove it |
|---|---|---|
| **Accidental coupling** | Unrelated decisions are forced to change together because of how you arranged code or data. Change the design under the problem, and the tie disappears. | You regain independent change and room to recompose. |
| **Necessary coupling** | Every component follows its rules, and the system still produces an unacceptable result unless something holds a relationship across them. | You drop a guarantee you used to get for free. |

Watch what happens when you decouple a decision in time.

Suppose a manager approves a scheduled payment: **"Pay Vendor X tomorrow."** You build a decoupled architecture: an invoice service, an approval queue, an authorization check, and an asynchronous payment worker with retries. Overnight, circumstances shift. Someone edits the amount and bank account on the invoice draft. Finance places the vendor on hold after a billing dispute. In the morning, the worker submits the wire, hits a network timeout, and retries later.

Walk every box in that diagram:

- The invoice service returns a record.
- The approval log shows a manager approval.
- Authorization confirms the worker holds payment permissions.
- The worker executes its retry policy.

Every component passed its tests. Nothing crashed. Yet the system can wire money to an account the manager never approved, for a vendor on hold, not once but twice.

[![Decoupling in time removes guarantees you got for free. Approval hides obligations across time and a boundary to the world.](/assets/img/temporal-coupling-split.svg)](/assets/img/temporal-coupling-split.svg)

Hiding inside *approval* were relationships to time:

- **What must stay fixed.** Is the worker paying the amount and destination the manager approved? Passing an editable invoice ID and re-reading it later turns an approval into a blank check.
- **What must be rechecked.** Even a locked copy of the approved payment can become invalid overnight. If the vendor went on hold or the manager's signing authority changed before execution, yesterday's approval no longer authorizes today's transfer.
- **What must be remembered across attempts.** A timeout is ambiguous: the transfer may have cleared before the response got lost. Approval does not authorize a repeat transfer unless execution checks whether it already ran so the wire cannot go out twice.

If you freeze the whole record at approval time, you protect the amount and destination, but you miss that the vendor was put on hold overnight. If you re-read the live record at execution time, you catch the hold, but you also pick up edits the manager never approved. When a person clicks "pay" and the transfer happens immediately, approval and execution share the same moment, so nothing can change in between. Separating them in time opens a window where other events cross the path.

[![When approval and execution happen together, nothing can change between them. Separating them in time opens a window where draft edits, vendor holds, and timeouts cross the path.](/assets/img/time-gap-worldlines.svg)](/assets/img/time-gap-worldlines.svg)

Whenever you pull a coupled system apart, ask:

> **What properties were we getting for free from proximity in time or place?**

Moving from immediate calls to queues breaks assumptions about freshness. Moving from one process to background workers breaks assumptions about ordering and duplicate runs. Moving from a person clicking "pay" to a worker acting later breaks assumptions about scope: the check shifts from "can this worker initiate payments?" to "can *this run* execute *this approved payment* under *current* holds?"

That brings Sowell's test straight into your running code: **where in the machine can the invalid outcome still be prevented, what verified facts exist there, and can a path go around it?** Drawing a box called "Policy Service" on a diagram enforces *nothing*. Enforcing it might just mean a database constraint or a check in the code that sends the wire, not a separate service.

Check the other side too: run a normal, unchanged payment through the same check. Blocking everything overnight is safe the way an unplugged server is safe. Good checks stop the bad cases without breaking the good ones.

The split shows up in data processing too. Pulling business rules out of a chain of order-dependent regexes strips away accidental coupling, and reveals necessary coupling underneath: a name rule may have to update a composite field and its parts together, and an address rule may consume source text that cannot remain available to a name rule.[^record-note] Design rarely eliminates dependencies. It trades implicit ones - in the solution - for explicit ones that belong to the problem.

## What an abstraction drops, and what it imposes

Every seam you draw also picks an abstraction, and an abstraction works by making things **indistinguishable**. That is how abstraction applies across domains. You strip away details about a hospital ward, a factory floor, and a software team before you see that they behave like queues, and suddenly you have legitimate questions for any manager pushing a team toward 100% utilization across those domains.

The risk is throwing away a fact of time and place that changes the action. Go back to that scheduled payment. Suppose you nailed the checks inside your software: a locked copy of the approved payment, a live hold check against your ledger, and an idempotent bank submission. Every check is green. Meanwhile, a buyer in another office paid the bill on a company card yesterday, or the receiving dock refused a shipment earlier today. The card charge has not settled; the warehouse note has not reached accounting.

Michael Jackson named this boundary in *[The World and the Machine](https://users.ece.utexas.edu/~perry/education/SE-Intro/jackson-icse95.pdf)*: *"The requirement — that is, the problem — is in the world; the machine is the solution we construct."*[^jackson-1995] As he put it, *"Our customers want us to engineer effects in the world, not in the machine."* Put Jackson next to Hayek and the lesson is blunt: facts live in the world and reach your machine late, partially, and at a cost. Testing the machine harder cannot manufacture knowledge that never crossed the interface.

That gives you a test for any model:

> **Can I construct situations that my model treats identically, but that a person with experience, and in person, would treat differently?**

If you can, your model is blind to something that matters. Either bring that fact into the software, or admit the software cannot see it: put a person in the loop, make the action easy to undo, or promise less.

Picking an abstraction does not only drop detail. It can **impose constraints the territory never required**. Putting an email into a folder forces one bucket per item (each message gets a single home), even though messages belong to overlapping contexts; tags remove a constraint the folder added.[^alexander-1965] Alexander called this trap *A City is Not a Tree*, and Scott's straight-row forests fail the same way: making a domain legible as a neat hierarchy strips out the overlapping local relationships that kept it resilient. A tagged event (customer, workflow, budget, timing) serves billing, debugging, and capacity planning together, without forcing finance, operations, and engineering into a hierarchy.

Inspect any abstraction from both sides: *what am I treating as equivalent that might not be?* and *what am I treating as inseparable that could vary independently?*

## Generativity without central planning

Isn't this upfront architecture? You want me to imagine overnight bank changes, warehouse disputes, and future integrations when we need to ship? I call YAGNI...

Fair enough. When people argue YAGNI, they bundle very different kinds of work together (from cheap thought experiments to expensive speculative code). Let's tease them apart:

- **Imagining a change.** Nearly free.
- **Tracing what that change would force you to change.** Still cheap, and it reveals things about *today's* seams. Imagining automated actions shows why per-action scope and knowing who triggered a call matter on *read-only* operations today.
- **Preserving cheap, irreversible data.** Keeping raw event records instead of folding them into daily summaries lets someone ask questions later without building an analytics platform today.
- **Building machinery for guessed futures now.** Expensive, brittle, and the central-planning mistake YAGNI warns against.

Hayek's constraint cuts to the chase: since future knowledge of time and place does not exist today, **building workflows for tomorrow's presumed requirements is central planning.** Like Scott's planners, you end up locking code to a thin simplification of particulars you cannot know yet.

The alternative is **generativity**: designing capabilities with explicit rules that must hold so whomever holds *tomorrow's* local knowledge and *mētis* can compose what they need without asking the architect to have predicted every case.

Test a design against a future that arrives, and against one that doesn't. Throw a change at it: what survives untouched, what recombines, and what breaks a guarantee? Then **cancel the future**: suppose none of those requirements come up. Inspect every service, queue, extra layer, and config flag you added. Which ones would you regret building and maintaining?

The takeaway? Keep proportionality intact. Generativity is relative to a problem space. A Turing-complete workflow language is generative, and building it to run jobs is self-inflicted harm. Keeping what you ship today plain and planning to rebuild if circumstances shift is often the right trade, provided you kept the raw event records and why decisions were made so you can rebuild.

## A counterfactual toolkit

Whenever a design feels tangled or detached from reality, you need questions to reach for.

| Question | How to ask it | What it exposes | Trap it catches |
| --- | --- | --- | --- |
| **Isolated variation** | What if X happens without Y, or from another entry point? | Bundled responsibilities (accidental coupling). | Treating a flow as a single unbreakable step. |
| **Joint variation over time** | What if X changes while Y is in flight, retries, or runs at scale? | Guarantees you got for free from proximity (necessary coupling). | Decoupling in time while dropping guarantees. |
| **Form swap** | Hold the problem fixed and sketch another shape: does this tie stay? | True rules of the problem vs. quirks of your design. | Mistaking your design's constraints for a law of nature. |
| **Recombine** | If these parts vary independently, what possibilities have we overlooked? | Unseen combinations the same capabilities already support. | Stopping at the first familiar recipe. |
| **Indistinguishable worlds** | Can situations look identical to the machine while needing different actions? | Dropped distinctions across the world/machine boundary. | Confusing passing internal checks with external truth. |
| **Enforcement trace** | If every component succeeds locally, where can the failure be stopped anyway, and with what knowledge? | Whether a guarantee is verified and enforced or merely named. | Whiteboard boxes with no code enforcing them. |
| **Cancel the future** | What breaks if change Z is needed? What do we regret if Z never happens? | Generativity vs. central planning. | Paying for imaginary futures, or locking in irreversible loss. |

Do not ask every question on a typo fix or a routine endpoint. Pick the one that could change what you build next. Remember the limit of doing this alone in a conference room: you cannot counterfactual your way into local knowledge you do not hold. Gary Klein's Critical Decision Method addresses that gap by interviewing practitioners about tough, non-routine cases rather than asking them to summarize their rules in the abstract. As Klein and his colleagues wrote, *"Incidents that are nonroutine or difficult are usually the richest source of data about the capabilities of highly skilled personnel,"* because experts *"rely on subtle perceptual cues and assessments of rapidly changing events that were not easily articulated."*[^klein-cdm] Walking through an actual hard call surfaces the *mētis*: the local cue that flipped their decision, a dimension you would never have invented from a whiteboard.

## Why this matters - more than ever

I left coding agents until the end on purpose. None of this depends on AI: Hayek, Alexander, Parnas, Sowell, Jackson, Scott, and Hickey laid out these constraints long before LLMs. The mechanics of coupling and hard guarantees did not change. What changed is the cost of turning a design into running code and getting feedback on it, and with it what counts as a good-enough fit for a given context.[^moving-niche]

Through software's history, turning an architecture into running code took time. Under those economics, teams rarely got reps at testing design boundaries. You picked a familiar recipe, defended it because it was familiar or sunk cost, and lived with entanglements that came along with it. Testing competing designs against data and surprise requirements was a luxury teams rarely afforded.

Coding agents drop translation cost, and the risk shows up right away: *cheap generation without feedback and checks at the boundaries lets you manufacture illusions faster*. Unchecked, agents cross architectural seams unless you encode those boundaries as executable checks.

What cheap code *does* give us is a lab for testing design boundaries. You can sketch competing solutions, have agents build them against data, hit them with a requirement withheld until after they run, and watch which bends versus which breaks. You can write metamorphic tests (varying an input along one dimension and checking what changes and what stays fixed) to turn counterfactuals into automated checks.[^metamorphic] Then you keep the rules, the checks, and the counterexamples you learned, and delete the code you don't need.

I think part of what Hickey calls "the job of designing" is learning to notice when two things happen together only because nobody's tried changing one of them. We can afford to try that a lot more often now.

## Sources and notes

[^hickey-talks]: Rich Hickey, ["Simple Made Easy"](https://www.infoq.com/presentations/Simple-Made-Easy/) (Strange Loop, 2011), ["Design, Composition and Performance"](https://www.infoq.com/presentations/design-composition-performance-keynote/) (QCon San Francisco, 2013), and ["Design in Practice"](https://www.youtube.com/watch?v=c5QF2HjHLSE) (Clojure/conj, 2023; my notes are in [Design in Practice: A Writeup](/posts/design-in-practice-writeup/)). Quotations from *Simple Made Easy* follow the community transcript in `matthiasn/talk-transcripts`.

[^hayek-1945]: F. A. Hayek, ["The Use of Knowledge in Society"](https://german.yale.edu/sites/default/files/hayek_-_the_use_of_knowledge_in_society.pdf), *The American Economic Review* 35, no. 4 (September 1945): 519–530, especially p. 521 on "the knowledge of the particular circumstances of time and place."

[^sowell-1980]: Thomas Sowell, *Knowledge and Decisions* (Basic Books, 1980), analyzing how institutional architectures differ by who decides relative to dispersed knowledge, transmission costs, and the feedback mechanisms that authenticate decisions.

[^scott-1998]: James C. Scott, *Seeing Like a State: How Certain Schemes to Improve the Human Condition Have Failed* (Yale University Press, 1998), especially Ch. 1 on legibility and thin simplifications and Ch. 9 on *mētis* (p. 313).

[^alexander-1964]: Christopher Alexander, *Notes on the Synthesis of Form* (Harvard University Press, 1964), pp. 39–41 on the hundred-light-bulb convergence model. My 2005 notes on the light-bulb illustration and the link to cohesion and coupling are in [On Notes on the Synthesis of Form](https://muness.blogspot.com/2005/10/on-notes-on-synthesis-of-form.html).

[^parnas-1972]: David L. Parnas, ["On the Criteria To Be Used in Decomposing Systems into Modules"](https://dl.acm.org/doi/10.1145/361598.361623), *Communications of the ACM* 15, no. 12 (December 1972): 1053–1058.

[^hifi-note]: For a walkthrough of separating command routing, adapters, playback state, and executable boundary checks, see the Unified Hi-Fi Control section of [Building Software With AI](/posts/building-software-with-ai/).

[^record-note]: For an example of separating business policy from order-dependent regexes while keeping multi-field coupling explicit, see [The Record Compiler](/posts/the-record-compiler/) and [Delete It!](/posts/delete-the-code-keep-what-we-learned/).

[^jackson-1995]: Michael Jackson, ["The World and the Machine"](https://users.ece.utexas.edu/~perry/education/SE-Intro/jackson-icse95.pdf), *Proceedings of the 17th International Conference on Software Engineering (ICSE)* (1995): 283–292.

[^alexander-1965]: Christopher Alexander, "A City is Not a Tree," *Architectural Forum* 122, no. 1–2 (1965). My 2004 note on Gmail labels versus folders is [here](https://muness.blogspot.com/2004/04/last-week-i-read-christoper-alexanders.html).

[^klein-cdm]: Gary A. Klein, Roberta Calderwood, and Donald MacGregor, "Critical Decision Method for Eliciting Knowledge," *IEEE Transactions on Systems, Man, and Cybernetics* 19, no. 3 (1989): 462–472; overview at [gary-klein.com/cdm](https://www.gary-klein.com/cdm).

[^metamorphic]: Tsong Yueh Chen et al., ["Metamorphic Testing: A Review of Challenges and Opportunities"](https://dl.acm.org/doi/10.1145/3143561), *ACM Computing Surveys* 51, no. 1 (2018): Article 4.

[^moving-niche]: For the other two essays in this trio—how shifting niches and delayed selection unbundle packaged polish from usefulness, and how teams operate once coding stops being the bottleneck—see [When Polish and Usefulness Come Apart](/posts/when-polish-and-usefulness-come-apart/) and [Squeezing the Balloon](/posts/squeezing-the-balloon/).
