---
title: "Building Software With AI"
date: 2026-12-22 18:30:00 -0500
author: muness
toc: true
comments: true
excerpt: "An engineering leader asked why he should trust an AI-built demo to be maintainable or scale. Three projects—a hi-fi controller, Apple Silicon Linux kernel work, and a spreadsheet replacement—and what actually let us judge each one."
---

An engineering leader wrote to ask about building software with AI for large enterprises. His worry was that a vague prompt could produce a demo that looked like it worked, but leave behind code that was hard to read, hard to maintain, and untested at scale. Prompt it again and you might get a different result without knowing what changed. He was thinking about software another team would have to live with after the demo.

He asked three questions:

1. If I give a coding agent a vague brief and get a working demo, why should I believe another engineer can maintain it or that it will scale?
2. What have you actually built this way, and what happened?
3. What do you use AI for, and how do you tell what it changed?

A working demo only shows that the happy path works once. What matters next is what people actually need it to do, whether another engineer can change it, and whether it holds up under production load and failures. Because agents make it cheap to try several designs, I spend the time that buys me on ways to tell which ones work and on keeping the evidence for the next engineer.

## 1. What a working demo tells me

He’s right about the demo. I use it to find out what people need before I decide what code to keep. If the demo is useful and the design turns out to be wrong, I’ve still learned what to build.

I built [Unified Hi-Fi Control](https://github.com/open-horizon-labs/unified-hifi-control) to control different music systems from one place. I wanted to pause the music in a room and see what was playing from the same controller, whether I used Roon or Logitech Media Server. I built the first version with coding agents. The Node.js code that routed commands was a mess. On the way back, updates sometimes passed through the component that kept track of what was playing, and sometimes bypassed it. If I wanted to know why the display was wrong, I first had to work out which path the update had taken.

I put [it out](https://community.roonlabs.com/t/50-esp32-s3-knob-hifi-controller/311363). People told me which controls they actually used, where things were slow or unreliable, and what machines they wanted to run it on. One person wanted it on a Raspberry Pi 3. I'd planned around my own setup. Now I had to work out how to package it for small Pis, QNAP and Synology boxes, and Roon extensions running in Docker.

In [Stratechery](https://stratechery.com/2026/eero-enterprise-the-ai-software-paradigm-the-middle-way-of-ai-software-disruption/), Ben Thompson argues that coding agents are already better than most developers at writing software. He also makes a point about who can afford to build it:

> Second, because software is easy, you don’t need a large market; in fact, you only need a market of one.

I built the hi-fi controller for my own setup; finding other users came later. I didn't need a plan for somebody else to maintain it before trying it at home.

I used to call this “bug-driven development.” A complaint about an awkward control tells me what someone tried to do and where they got stuck. I can try a fix with that person before changing it for everybody. At a financial firm I'd run the equivalent experiment on a copy of the data or alongside the system that does the real work. I'd give the prototype read-only access and have analysts compare its results with the live system. It wouldn't be able to change anyone's account.

Take slow control. Is the delay in the music server, in my routing code, or in the controller waiting for the update? Packaging the app for a Pi is a separate job. I use [problem weaving](https://github.com/open-horizon-labs/skills/blob/master/problem-weave/SKILL.md) to look across those problems before deciding [what kind of change fits](https://github.com/open-horizon-labs/skills/tree/master/solution-space). I'll try a larger design when it helps answer the question. A throwaway experiment doesn't need the same review as the change we decide to keep.

For the rewrite I chose Rust with those deployment targets in mind. I gave each music system an adapter that translates commands and updates. Logitech Media Server got two: one asks the server for updates on a timer, the other listens for events. The adapters [send messages through a common bus](https://github.com/open-horizon-labs/unified-hifi-control/blob/v4/docs/ARCHITECTURE.md). A separate component, the aggregator, takes playback events and the results of commands and builds the view that controllers read. I can trace a playback update through the aggregator and replace an adapter without changing the others.

Both Claude and Codex generated code that read another adapter's state directly. I added a check that fails when code crosses that boundary. It caught the shortcut more than once. The repo's [issue on adapter bypasses](https://github.com/open-horizon-labs/unified-hifi-control/issues/436) tracks related examples and the checks we added for them. I haven't read most of the rewrite. What I can show a maintainer is the boundary, where the data goes, and [a check that catches a violation](https://github.com/open-horizon-labs/unified-hifi-control/blob/v4/tests/adapter_boundary_lint.rs) even when the feature works.

## 2. What I built and what I could verify

I've used AI to build a music controller people use, contribute to deep sleep on Apple Silicon, and replace spreadsheet logic with a program analysts could check against real records. Each needed a different way to judge the work. Hi-fi users showed me what to build. With the Macs, a second machine could reproduce a change. With the spreadsheet, the disagreement itself was useful: sometimes it exposed a rule nobody had written down.

### Deep sleep and kernel fixes on Apple Silicon Macs

I bought an M2 Max MacBook Pro to run Linux. The Aurora project got USB4 and external displays working for me, and then I closed the lid and watched the battery drain. Linux could idle the machine, but I wanted it to put more of the hardware to sleep and bring it back on wake. I hadn't done kernel development before, so I used agents to trace how Linux spoke to Apple's power-management hardware on other chips and worked on [enabling that support on the M2 Pro and Max](https://github.com/aurora-silicon/linux/pull/2013). That fixed one part of power management, though deep sleep still failed.

Other people were working on the M2 Pro. About five of us spent a few weeks trying changes and swapping results. We used agents to work through unfamiliar drivers, set up the next runs, and write up what we'd seen so the others could try it on their machines. Rebooting after every failed attempt took longer than changing the code. I made the settings selectable at boot so I could try another one without rebuilding the kernel. I left markers in the sleep path to see how far each run got before a reset.

On my Max, [using audio before deep sleep led me to the audio clock driver](https://github.com/aurora-silicon/linux/issues/3336#issuecomment-7386546696). Justin Pfister ran [the comparison on his M2 Pro](https://github.com/aurora-silicon/linux/issues/3336#issuecomment-7394076901). Open and close all the audio devices, sleep for 30 seconds, and watch what happens. Without [the clock patch](https://github.com/aurora-silicon/linux/pull/4200) the machine reset at the same step. With it, the machine woke, all CPUs came back, and he could read the SSD. The test booted from RAM. We knew the patch changed the result on another machine; we hadn't qualified a full desktop setup.

Some of our issue comments were slop. The useful ones gave somebody else steps they could run and a result to compare. We could try several ways to get the machine to wake without committing the project to the first one that worked. The [design decision came from the maintainers](https://github.com/aurora-silicon/linux/issues/3336#issuecomment-7219991429): build on [the sleep path Aurora already used on other chips](https://github.com/aurora-silicon/linux/issues/3336), instead of adding a second path every affected driver would have to deal with. [My Max patch](https://github.com/aurora-silicon/linux/pull/4360) landed in Aurora, not upstream Linux, and reached a [signed Arch Linux ARM Testing kernel](https://github.com/aurora-silicon/linux/releases/tag/aurora-nightly-20261206.2). Aurora [enabled deep sleep by default for the tested 14-inch M2 Pro](https://github.com/aurora-silicon/linux/pull/4228). It stayed opt-in on the Max; my successful deep-wake runs there used extra patches.

Keeping that same habit—isolating one variable, writing down a check another machine could rerun, and letting maintainers decide where the change belonged—carried across six weeks and 24 merged pull requests in Aurora for daily M2 Pro and Max use: deep sleep, docked sleep, dual-monitor docks, wake-path memory and camera fixes, and both video encoders running at roughly twice their previous throughput. More recently, when Chrome started freezing for five to eight seconds on calls, a 4 Hz `/proc` watcher caught its main thread blocked in `balance_dirty_pages` and turned up [a bug where `nvme-apple` silently reset `queue/nr_requests` from 1024 to 126 on every wake](https://github.com/aurora-silicon/linux/issues/7685). That became [a three-line fix in Aurora](https://github.com/aurora-silicon/linux/pull/7698) and my first [patch to upstream `linux-block`](https://lore.kernel.org/r/20261222-preserve-nr-requests-v1-1-12e7943c7635@gmail.com), backed by a one-second QEMU KVM `null_blk` reproducer with `lockdep` enabled so maintainers can verify it without Apple hardware.

### Replacing a spreadsheet without losing its rules

On the Macs we could agree what counted as a successful wake before we ran the test. Manny Rincon-Cruz makes a distinction in [The Limits of Scale](https://www.palladiummag.com/2026/12/03/the-limits-of-scale/): math and software engineering “have automatic verification—called proof checkers and unit tests—but no automatic curriculum.” On a financial data project, unit tests couldn't tell us which mismatched records actually mattered; we had to discover those rules as we worked. We received files from custodians, the firms holding the assets. Each incoming record had to match an account we knew about. Sometimes the address was in the wrong slot. Sometimes one field contained both the custodian's name and the account holder's. Take the field at face value and you'd go looking for the wrong account.

An analyst had built a remarkable piece of Excel: roughly a thousand rows of substitutions and a runner that applied them in priority order. We tried carrying the substitutions over. We had the same maintenance problem in a different language: to fix a rule, you still had to understand where it ran in the sequence and what it did to the rules that followed. What I wanted to keep was the analyst's decisions about what to do with those records.

I had agents group the formulas by the business problem they handled: cleaning up addresses, identifying the custodian, and identifying the account holder. For each group, I asked for candidate business rules rather than a formula-by-formula translation. Those rules were the starting point for the sketch.

A sketch is a partial specification you can build against. The term comes from early work by Armando Solar-Lezama and colleagues on program synthesis ([2005](https://people.csail.mit.edu/asolar/papers/Solar-LezamaRBE05.pdf) and [2006](https://people.csail.mit.edu/asolar/papers/Solar-LezamaTBSS06.pdf)). A programmer left parts of the implementation blank and a synthesizer filled them in. In our case, some of the gaps were in the requirements themselves.

Our sketch said what came in, what had to come out, and which decisions we'd already made. For example, the output needed the account holder's name, so we couldn't just copy a field that might also contain the custodian's. We could spell out what we knew without having to write a rule for every layout on day one. When a new record exposed a rule we were missing, an analyst could settle what should happen and we'd add that decision to the sketch.

The replacement would first recognize pieces of a record, using a model called GLiNER2 to mark names, institutions and addresses. Then it would apply business rules to choose which pieces belonged in the result. I wanted those steps separate so we could tell the difference between failing to recognize a name and recognizing it correctly but choosing the wrong one.

We kept Excel runnable and put the same records through both versions. We didn't use agreement with Excel as a grade. When the two versions disagreed, the analysts looked at the input and both outputs. Sometimes the analysts confirmed Excel's output and we fixed the new program. Other times they approved the new result and explained what the spreadsheet was getting wrong. When a record exposed a rule we'd missed or got wrong, we saved it with the expected result and the analyst's reasoning. We reran those counterexamples while reviewing the change. [The Record Compiler](https://muness.com/posts/the-record-compiler/) shows the idea on synthetic records. [Eric Rubeck and I wrote up the method](https://arxiv.org/abs/2607.15854). The paper's [worked example](https://github.com/open-horizon-labs/counterexample-supplemented-sketches/blob/main/paper/catsynth-worked-example.md) shows the initial sketch, the failure, and the revised rules.

## 3. What I ask agents to do

[Richard Sutton's Bitter Lesson](https://www.cs.utexas.edu/~eunsol/courses/data/bitter_lesson.pdf) is that general methods such as search and learning eventually beat hand-built strategies when they can put more compute to work. Software teams have their own hand-built strategies: settle the design up front, review every change by hand, and avoid a rewrite. Those habits made sense when alternatives were expensive to build and hard to compare. When I can build two versions and run them against the same cases, I can try a design I would have ruled out and judge it by what it does.

Diogo Almeida puts the order plainly in [The Bitterest Lesson](https://typesafe.ai/blog/bitterest-lesson): “doing the right task > data > compute > algorithms.” If I score the replacement by how often it matches Excel, I'll reward the bugs the spreadsheet already has. If I score maintainability by how many lines someone reviewed, I still don't know whether another engineer can trace a broken update. Comparing outputs, recording integrations, reviewing small changes, and replacing systems in stages all predate coding agents. What's changed is how often I can afford to do them. I can run a comparison on a one-line fix, or try a different architecture before asking anyone to live with it.

### Show me the change on a record

Once an analyst has settled a rule, I want to know what each later change does to it. Imagine a pull request called “fix name parsing.” The code diff says somebody changed a rule for names. What I want to know is which records now get a different account name and why. I shouldn't have to reconstruct the author's chat to find out.

On the record project we built a runner that took the code on the base branch and the proposed code, ran the recognition model and the rules on both, and printed the outputs side by side. It included every counterexample that the PR had added or changed. For an incoming field that contained both names, did the recognition step start labeling the custodian as an institution, or did the policy change to pick the account holder from the spans it already had? The same corrected output could come from either change.

We used Cursor to read the code and definitions and write a second diff in English, with links to the particular recognition or policy rules, and had it post both to the PR. CI failed if the comment didn't identify the latest commit by its SHA, so pushing another change forced a fresh comparison. That gave the reviewer current outputs tied to an exact commit, along with an explanation they could check against the code.

Every once in a while you get a golden pull request: the author shows you a real case before and after, then points at the line you can argue about. With the runner and the model's explanation, I could ask for that even on a one-line change.

Thompson argues that cheap code changes what work is worth doing, not just how we do the old work:

> In this case the new assumption is that creation is cheap; therefore it’s worth proving that the software that is created does exactly what it is supposed to do and no more, even though this takes dramatically more effort than previous methods.

If I ask for a name fix and the address changes too, I want the comparison to show both.

### See whether the fix belongs there

Output diffs miss structural shortcuts. We saw agents put a regular expression for recognizing an address inside the business-policy code: the record came out right, while the program quietly started extracting addresses in two places. A reviewer needs to see that design cost, but I didn't need a person catching it on every draft.

We put this on the draft PR checklist: run a design review before marking the PR ready for review. The prompt at that step told the agent that wrote the change to run a separate reviewer agent with the design sketch. I used a stronger model for the review than I needed for most fixes. It asked three questions: Is the change necessary? Does it do enough? Is it the right way to do it given the rest of the design? I borrowed those from [Goldratt's strategy and tactics trees](https://muness.com/posts/on-s-and-t-trees/) and use them regularly in my [review skill](https://github.com/open-horizon-labs/skills/blob/master/review/SKILL.md).

If the reviewer flagged a problem, it sent the change back with a reason. For the address regex, that meant moving extraction back to recognition and leaving the choice of address to policy. The agent could fix it before asking a person to review the PR. I'd still use a mechanical check for a boundary like the hi-fi adapters. The model review was for changes that took a reading of the design to judge, and a person still decided whether to merge. [Artium's write-up on test-driven development with LLMs](https://artium.ai/insights/3-reasons-why-tdd-llms-go-together-like-peanut-butter-and-jelly) describes another way to get feedback while a change is still small.

### Add the missing rule to the sketch

A reviewer can point out when the code breaks a rule we've written down. A bad result can also expose a rule we haven't agreed on. Check the sketch first. If it covers the case, fix the code. If it doesn't, ask an analyst what should happen and record the answer. Nobody learns the missing rule by running the same old check a hundred more times.

After enough examples, I go back to the sketch. Five records can expose one missing rule rather than five exceptions. Or they can show that what I thought was one rule is two. I update the sketch and write the rule in a form the program can execute where I can. In the PR, I run all five records to check the rule against the cases that led to it. Then I distill the regression suite. If five cases fail together for the same reason, one representative case is enough. I keep another only if it checks something the first one doesn't.

### When I'd rewrite the whole thing

Sometimes the cases add up to a different design. The first hi-fi version assumed the hard part was getting commands to the right player. Once people used it, every controller also needed a consistent view of playback, and the program had to run on machines I hadn't planned for. I could keep patching the old routing code or build the design I'd choose knowing those things. I can afford to try the second option without committing to it. I start from the updated sketch, compare the new version with the old one on the cases we know about, and run it on the machines that made me rethink the design.

[Joel Spolsky's argument against starting over](https://www.joelonsoftware.com/2000/04/06/things-you-should-never-do-part-i/) was that old code contains fixes nobody remembers making. Thompson expects that tradeoff to change:

> I suspect, however, that AI will be different: in fact, not only will a lot of code be rewritten, but rewriting will become the default, including for AI code itself.

Before rewriting, I need to know what the old program gets right, what the replacement must do better, and how I'll find out before I switch.

This is what I take from [Chad Fowler's Phoenix Architecture](https://chadfowler.com/regenerative-software/). Fowler's essay [The Specification Is Not a Document](https://chadfowler.com/regenerative-software/3mtgs36dnq22o/) explains why the rules, tests, and evidence don't have to live in one file. Rewrites usually lose the ugly bits that kept real edge cases working. [Find out what those bits do before you delete them](https://muness.com/posts/replacing-the-implementation-without-losing-the-decisions/). Move the rules, examples, design checks and deployment requirements out of the code you're about to replace. Then [try a simpler implementation](https://muness.com/posts/delete-the-code-keep-what-we-learned/) against them. Keep the old one around to compare. Where the two versions produce different results, ask the people who own the rules to approve the changes before switching. That's the same exercise we ran with the spreadsheet.

### Replaying real backend traffic

The sketch tells me what we intend the program to do. Before replacing a client, I also want to see how it behaves with a real server. I record the requests and replies. In Ruby I've used [VCR](https://github.com/vcr/vcr) to record HTTP requests and replies and replay them in tests. Think of a fake mail server: you run the actual sending code, then read the message the server received and check who it was addressed to. You get to test the exchange instead of just asserting that your own code called a function named send.

When I moved the hi-fi controller from Node to Rust I recorded how the old version talked to its backends and compared what the Rust version did in the same situations. Where I need more than a fixed sequence of replies, I can use an agent to build a test server that tracks earlier requests and uses them to answer the next one. Recording an exchange or building a fake server isn't new. The difference is how often I'll do it: I can have an agent build a stand-in for a backend, add cases as I capture more traffic, and rerun the checks after each change. I wouldn't have built that much test infrastructure by hand. I wrote about how that [changes what is worth building](https://muness.com/posts/ai-changes-what-counts-as-value-in-software-creation/). I still test exchanges I haven't recorded against the real server.

I wanted to use an Android device to play audio from HQPlayer, a music server. There was already a Linux client, so I wrote a wrapper that let me run it on Android. That got me a working player before I'd written a replacement.

Then I moved playback into Rust but kept sending the authentication handshake to the Linux binary. I could work on playback with the real server without having to get the handshake right at the same time. Once the original developer gave me the protocol specification and registered my public key, I replaced the handshake too. That's the [strangler pattern](https://martinfowler.com/bliki/StranglerFigApplication.html): keep the old code running for the parts you haven't replaced yet. I could play music at each step, and I didn't have to commit to replacing the whole client before I knew how much of the protocol I could reproduce.

### Decide what would stop the release

Keeping the old implementation available let me replace the client in stages. For an enterprise cutover I'd also rehearse switching back. For the record pipeline, I'd ask the operators to specify a peak batch and how long they can wait for results. I'd have an agent build the harness to run that batch, slow down a service, submit the same job twice, and record how long recovery takes. The operators decide whether they can see what failed, replay it, and switch back in time. Those are conditions for release. They don't need to approve every version of the harness to set them.

Before a cutover, hand a reviewer one of the inputs where the two versions disagree. They should be able to rerun it, find the rule, see who approved the new output, and tell you what to do if it shows up wrong after release. If you haven't got that far, keep the old system running and try the next change against it.

## The short answers

1. Can I trust the demo? A demo can show that an idea is worth pursuing. It tells me little about whether to keep the implementation.
2. What have I built? A music controller people use, sleep and kernel fixes for Macs running Aurora Linux (plus a patch to upstream `linux-block`), and a replacement for a spreadsheet that analysts could check against the original.
3. How do I use agents? I use them to try designs, build the checks, and show what changed. People decide what the software has to do and what evidence is enough to ship.

## What I want to leave behind

When we ran the replacement against the analyst's spreadsheet, we found plenty of bugs in the new program—and just as often, disagreements that sent us back to the analyst to ask what the right output actually was. A thousand formulas had given us a way to process the files. Running the two versions side by side gave us a way to find the decisions we hadn't written down.

If we'd treated the spreadsheet as the answer key, a perfect score would have meant preserving every mistake. If we'd asked an analyst to approve every line of the replacement, we'd still have needed to put actual records through it. The side-by-side run gave us somewhere better to spend the analyst's time: on the records where the answer mattered and the two versions disagreed.

Six months later, when a custodian's name turns up in the account-holder field, I want the engineer on call to start with a record the analyst corrected, the result they approved, and a test they can rerun. If the next fix changes an address too, they should see it before it ships. If the design makes the fix harder than it needs to be, they can try another one against the same records. They shouldn't have to keep my code to keep what we learned.
