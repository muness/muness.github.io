---
title: "When AI Usage Becomes the Goal"
date: 2026-12-27 08:00:00 -0500
author: muness
toc: true
comments: true
excerpt: "Token leaderboards, adoption dashboards, and merged-PR counts measure the meter running, not whether the work improved. Better resolution inside a proxy is still a proxy."
---

In April 2026, *The Wall Street Journal* reported that an internal Meta dashboard ranked employees by how many AI model-tokens they consumed and awarded status titles such as `Token Legend`. A month later, *Business Insider* reported that Amazon shut down an informal internal leaderboard called `KiroRank` after people started running tasks that did not solve real problems just to climb the chart.[^tokenmaxxing] Around the same time, Duolingo CEO Luis von Ahn backed away from rating employees on AI usage because measuring tool use had begun to displace accountability for the result.[^duolingo-reversal]

Indeed's CIO offered the counterdiscipline: track model usage in the background for cost and capacity, and keep the visible management system tied to outcomes.[^tokenmaxxing]

A model-token starts as a computational pricing unit. Put it on a dashboard and it becomes a visible social object. Rank people by it and it becomes status. Tie status to management attention and it becomes an incentive. Once leaders can see the meter running, people learn how to make the meter run.

## How the AI proxy captures the goal

When a measure becomes a target, people optimize the measure until it stops describing the work.[^goodhart] Turn ordinary AI metrics into targets and each one creates its own trap:

- **AI adoption:** employees run prompts whether or not the tool helps the task.
- **AI use cases launched:** teams ship pilots that never touch a bottleneck, cost, customer problem, or decision.
- **Tickets deflected:** support flows keep customers away from humans while unresolved frustration disappears from the dashboard.
- **Lines of code generated or PRs merged:** code volume climbs while review burden, defect rates, and maintenance costs grow downstream.
- **AI-driven savings:** managers relabel ordinary cost cuts as AI even when the operating model did not change.

The damage goes further than gaming. Philosopher C. Thi Nguyen calls the next stage **value capture**: simplified scores, rankings, and metrics gradually replace the richer values they were supposed to represent.[^nguyen]

Watch a support metric travel down the ladder:

```text
customer value -> help customers resolve problems with less friction
category       -> AI support automation
dashboard      -> ticket deflection rate
OKR            -> deflect 30% of tickets with AI
```

Teams end up optimizing for the bottom line. At first, deflection rate stands in for faster customer help. Soon deflection becomes the goal itself. Support leaders are rewarded for automation rates even when customers are angrier. Product teams deprioritize fixing the confusion that caused the tickets in the first place. The question has quietly shifted from *did the work improve?* to *did the AI number move?*

## Why real capability makes the proxy harder to spot

If LLMs produced zero real gains, bad proxies would collapse quickly. The trap holds because the technology produces genuine, measurable improvements in specific settings, and organizations copy the headline number without the work system that produced it.

Look at how much the empirical results diverge once the task, codebase, and worker change:

- **Customer support:** Brynjolfsson, Li, and Raymond studied a generative-AI assistant rolled out to support agents and found a roughly 14 percent average productivity gain, concentrated among novice and lower-skilled workers.[^support]
- **Bounded coding tasks:** Peng et al. found developers using GitHub Copilot finished a bounded JavaScript task 55.8 percent faster than the control group.[^copilot] A Google randomized controlled trial found roughly 21 percent shorter task time on a complex enterprise task, while warning that the lab result may not generalize across ecosystems and tools.[^google]
- **Familiar mature codebases:** METR's 2025 randomized controlled trial found that experienced open-source developers working in familiar, mature repositories took 19 percent *longer* when early-2025 AI tools were allowed, even though they expected beforehand to move faster and believed afterward that they had.[^metr]
- **Downstream maintenance:** A study of open-source projects after Copilot adoption found higher activity from peripheral contributors alongside more rework and maintenance burden for core developers.[^rework]
- **Enterprise CLI agents:** A 2026 Microsoft study of command-line coding agents found adopters merged roughly 24 percent more pull requests, while explicitly noting that merged PRs are a proxy for output, not delivered value.[^microsoft]

The unit of analysis is a work system, not `coding` or `support`: task shape, codebase maturity, domain expertise, review path, test coverage, architecture, error tolerance, and who owns failure.

An AI output shows only that a model produced an artifact: code, a summary, a deck, or a support reply. Treating that artifact as the whole job is a dimensional error: you are looking at a flat cross-section of the work and mistaking it for the generator behind it.[^flatland] The generator includes context, judgment, integration, review, maintenance, customer reality, and accountability. Faster generation can remove some of that work, or it can push it onto senior reviewers, customers, or future maintainers where the dashboard does not look.

## A detailed proxy is still a proxy

The crude version of this mistake is easy to laugh at:

> AI writes code, so engineers are obsolete.

The expert-sounding version is much harder to challenge:

> We analyzed AI engineering productivity across task type, code acceptance rate, pull-request cycle time, codebase maturity, review burden, defect density, developer sentiment, and tool adoption cohort.

Those numbers can sharpen a diagnosis, yet they still leave the core question unanswered: which bottleneck moved, which new burden appeared, and who remains accountable when the system breaks? More resolution inside a proxy does not turn the proxy into an account of the work.

In fact, formal rigor can make the blind spot stickier. Committees, maturity models, adoption cohorts, ROI calculators, and confidence intervals lend authority to the measurement frame while reasoning entirely inside the proxy.[^gellmann] A leadership team can spend six months refining dashboards and risk registers without ever asking whether the underlying workflow got better for the people who use it or run it.

The difference shows up in the questions people ask:

- **Recognition questions** stay inside the proxy: *What category is this? What benchmark does it match? What number can we put on a dashboard? What does this signal about our adoption rate?*
- **Mechanism questions** look at the work: *What generated this output? What else has to happen before the output produces a useful result? Where did the review or exception work move? What would prove our thesis wrong?*

## Keep the token dashboard subordinate to the work

Large organizations still need compact signals to allocate attention; nobody can attach a full causal study to every status update. The discipline is keeping the two dashboards separate and knowing which one earns authority.

A **token dashboard** counts activity:

- AI adoption
- AI use cases launched
- Model-tokens consumed
- Tickets deflected
- Code generated or PRs merged
- Claimed AI-assisted savings

A **mechanism dashboard** checks whether the work actually improved:

- Review burden
- Repeat contact
- Escalation rate
- Rework
- Defect rate
- Maintenance load
- Decision latency
- Customer trust
- End-to-end workflow cycle time

Use the token list to raise a question: *people are using this tool heavily in support; what changed?* Require the mechanism list before granting budget, headcount, promotions, or authority.

Tracking tokens in the background tells you what the meter costs. Checking rework, repeat contact, review load, and customer trust tells you whether the meter bought anything worth keeping.

*This essay is a companion to [AI: Token or GPT?](/posts/ai-is-a-general-purpose-token/) (how `AI` replicates through strategy decks and layoff memos), [AI as Shibboleth](/posts/ai-as-shibboleth/) (how AI stance turns into a loyalty, authorship, and craft test), and [When AI Changes the Work, the Complements Change Too](/posts/ai-changes-the-complements/) (where displaced human work actually lands).*

## Sources and notes

[^tokenmaxxing]: Isabelle Bousquette, ["Why Some Companies Say AI 'Tokenmaxxing' Is Key to Survival"](https://www.wsj.com/cio-journal/why-some-companies-say-ai-tokenmaxxing-is-key-to-survival-e699a128), *The Wall Street Journal*, April 14, 2026, reported that an internal Meta dashboard ranked employees by individual token usage and assigned titles including `Token Legend`. Brent D. Griffiths, ["Amazon says it shut down a token leaderboard: 'Don't use AI just to use AI'"](https://www.businessinsider.com/amazon-ai-leaderboard-tokenmaxxing-2026-5), *Business Insider*, May 29, 2026, reported that Amazon deprecated an informal employee-made `KiroRank` leaderboard after it encouraged employees to do work that did not necessarily solve problems in order to climb the ranking. Griffiths's ["Top Indeed exec details why they'll never have a 'Tokenmaxxing'-esque leaderboard"](https://www.businessinsider.com/indeed-ai-usage-bills-tokens-leaderboard-anthony-moisant-2026-4), *Business Insider*, April 19, 2026, supplies the counterexample: Indeed monitors token use in the background while keeping management focused on outcomes.

[^duolingo-reversal]: Jacqueline Munis, ["'I'm not going to force you': Duolingo CEO backs off from evaluating employees on their AI usage"](https://fortune.com/2026/04/13/duolingo-ceo-luis-von-ahn-ai-usage-requirement-employee-performance-evaluations/), *Fortune*, April 13, 2026, reports Luis von Ahn's comments on the Silicon Valley Girl podcast: Duolingo dropped AI usage as a performance measure and returned to evaluating whether people did their jobs well, noting that measuring tool use had begun to displace accountability for the result.

[^goodhart]: The common Goodhart formulation ("when a measure becomes a target, it ceases to be a good measure") is most often traced through Marilyn Strathern's generalization, as noted by Mattson, Bushardt, and Artino, ["When a Measure Becomes a Target, It Ceases to be a Good Measure"](https://pmc.ncbi.nlm.nih.gov/articles/PMC7901608/); Charles Goodhart's original monetary-policy formulation concerned statistical regularities collapsing under control pressure.

[^nguyen]: C. Thi Nguyen, ["Value Capture"](https://doi.org/10.26556/jesp.v27i3.3048), *Journal of Ethics and Social Philosophy* 27, no. 3 (2024), defines value capture as what happens when simplified, often quantified versions of richer values come to dominate practical reasoning. Nguyen's [*The Score*](https://www.penguinrandomhouse.com/books/735252/the-score-by-c-thi-nguyen/9780593655658/) develops the companion argument that scores, rankings, and metrics train people and institutions to care about the score instead of the richer value.

[^support]: Erik Brynjolfsson, Danielle Li, and Lindsey R. Raymond, ["Generative AI at Work"](https://www.nber.org/papers/w31161), studied a staggered rollout of a generative-AI assistant to customer-support agents and reports a 14 percent average productivity gain in the NBER working paper, with larger gains for novice and lower-skilled workers. Later versions/reporting cite roughly 15 percent; the body uses the more conservative NBER headline.

[^copilot]: Sida Peng, Eirini Kalliamvakou, Peter Cihon, and Mert Demirer, ["The Impact of AI on Developer Productivity: Evidence from GitHub Copilot"](https://arxiv.org/abs/2302.06590), reports that the Copilot group completed a bounded JavaScript task 55.8 percent faster than the control group.

[^google]: Elise Paradis et al., ["How much does AI impact development speed? An enterprise-based randomized controlled trial"](https://arxiv.org/abs/2410.12944), reports a best estimate of about 21 percent shorter task time for 96 Google software engineers on a complex enterprise-grade task, with a wide confidence interval and an explicit caution against assuming ecosystem-level generalization.

[^metr]: METR, ["Measuring the Impact of Early-2025 AI on Experienced Open-Source Developer Productivity"](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/), reports that experienced open-source developers working on familiar, mature repositories took 19 percent longer when early-2025 AI tools were allowed. METR later marked the study historical and possibly out of date for newer models; that reinforces the main point here, which is that real gains depend on tools, setting, task distribution, and time rather than following one universal curve.

[^rework]: Feiyang Xu, Poonacha K. Medappa, Murat M. Tunc, and Jan C. Fransoo, ["AI-Assisted Programming Decreases the Productivity of Experienced Developers by Increasing the Technical Debt and Maintenance Burden"](https://arxiv.org/abs/2510.10165), analyzes open-source projects after Copilot adoption and reports higher output from peripheral contributors alongside more rework and maintenance burden for core developers.

[^microsoft]: Emerson Murphy-Hill, Jenna Butler, and Alexandra Savelieva, ["Adoption and Impact of Command-Line AI Coding Agents: A Study of Microsoft's Early 2026 Rollout of Claude Code and GitHub Copilot CLI"](https://arxiv.org/abs/2607.01418), reports roughly 24 percent more merged pull requests among adopters and explicitly treats merged PRs as a proxy for output, not delivered value.

[^flatland]: Edwin A. Abbott, [*Flatland: A Romance of Many Dimensions*](https://www.gutenberg.org/files/201/201-h/201-h.htm), sections 16–17. A sphere passing through a two-dimensional plane appears to the Flatlanders as a circle that widens and shrinks; they see the trace accurately while mistaking the cross-section for the whole object.

[^gellmann]: Michael Crichton coined the "Gell-Mann Amnesia effect" in ["Why Speculate?"](https://web.archive.org/web/20070714204136/http://www.michaelcrichton.net/speech-whyspeculate.html) (2002): noticing media errors in a domain you know, then forgetting that skepticism when reading about domains you do not know. The reverse version here (treating high-resolution formal metrics inside a proxy as proof that the proxy captures the underlying work) is this essay's extension, not Crichton's term.
