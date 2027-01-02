---
title: "Squeezing the balloon"
platform: linkedin
status: draft
series: "When Code Gets Cheap (1/6)"
planned_date: 2027-01-04
article_urls:
  - https://muness.com/posts/squeezing-the-balloon/
  - https://muness.com/posts/taking-things-apart/
media:
  - social/img/01-squeezing-the-balloon-portrait.png
media_alt: "Portrait diagram of a balloon across three stages: before coding agents pressure bulged in engineering; coding agents pinch engineering and force the bulge onto PR review, domain experts, and ops; finishing one subassembly at a time across shared checks releases the bulge."
post_type: "Micro-article + portrait chart (links in first comment)"
---

## Post Body

During a wrap-up on a recent engagement, we talked through why delivery had slowed down even though engineering was moving much faster with coding agents. One of the engineers put it clearly: "If you think about it like squeezing a balloon, where does the air go? We managed to fill that balloon really full, and then: well, we're done, ops, you have this giant pile of things, and I need you to tell me about every single one of them and all of their different edge cases, and make sure you grade them all and go. Just, that's all of a sudden a lot."

In the Theory of Constraints, an hour saved at a non-bottleneck is a mirage. For decades, turning business rules into working software was the constraint, so organizations built around keeping developers busy. Coding agents removed that constraint and pushed the backlog downstream.

On engineering teams, engineers open more PRs than reviewers can read, so senior and staff engineers spend their days reading generated code line by line instead of doing architecture and domain modeling. Outside engineering, delivery teams hand product, domain experts, and ops batches of generated features before anyone has verified one slice against production data.

We unblocked delivery by shrinking batch size and changing what senior engineers and ops reviewed. Instead of shipping batches of workflows together: finish one subassembly end-to-end with domain experts in the room, use the work ops already do as the feedback signal, and move senior review off generated glue onto domain boundaries, traces, and automated checks.

Where has the bulge landed on your team since coding got faster?

## First Comment

Writeup on how the constraint moves after coding speeds up, plus a companion piece on drawing the domain boundaries that keep review manageable:

Squeezing the Balloon: https://muness.com/posts/squeezing-the-balloon/
Taking Things Apart: https://muness.com/posts/taking-things-apart/
