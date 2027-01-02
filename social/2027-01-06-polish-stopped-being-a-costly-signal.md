---
title: "Polish stopped being a costly signal"
platform: linkedin
status: draft
series: "When Code Gets Cheap (2/6)"
planned_date: 2027-01-06
article_urls:
  - https://muness.com/posts/when-polish-and-usefulness-come-apart/
  - https://muness.com/posts/knowledge-work-gets-a-reboot/
media:
  - social/img/02-polish-costly-signal-matrix.png
media_alt: "Portrait 2x2 matrix comparing rough vs. polished surfaces against untested vs. tested foundations. Rough untested software warns reviewers off; polished untested software creates a skyscraper of cards where form earns unearned trust; rough tested local scripts stay honest via fast feedback; polished tested software is paid craft."
post_type: "Micro-article + portrait chart (links in first comment)"
---

## Post Body

Someone demos an AI-built prototype in review with clean typography, responsive layouts, and a smooth walkthrough, and stakeholders start asking how soon customers can use it. Then an engineer opens the repo and finds no concurrency model, no idempotency, and tests that only exercise the happy path.

Surface polish used to work as a costly signal: when teams needed months to ship software, a clean interface correlated with effort, experience, and someone having worked through the domain edge cases underneath, because faking polish without doing that work was rarely worth the trouble. Cheap generation broke that correlation: anyone can produce clean form whether or not they understand the domain behind it.

Surface quality no longer tells reviewers whether the code underneath will hold up. Rough personal scripts are easy to judge because the author sees failures right away and fixes them. Shared systems fail months later on retries, concurrent writes, and billing races, so a polished demo on untested foundations creates a skyscraper of cards: reviewers transfer trust from form to substance and fund or ship it before edge cases hit.

In review, ask when failure shows up, who pays when it does, and which guarantees hold under load.

How is your team separating clean demos from tested foundations in design and funding reviews?

## First Comment

The fuller breakdown of how surface polish and structural reliability came apart, plus an earlier piece on the halo effect in knowledge work:

When Polish and Usefulness Come Apart: https://muness.com/posts/when-polish-and-usefulness-come-apart/
Knowledge Work Gets a Reboot: https://muness.com/posts/knowledge-work-gets-a-reboot/
