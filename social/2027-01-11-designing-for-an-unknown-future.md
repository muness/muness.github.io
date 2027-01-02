---
title: "Why decoupling beats predicting the future"
platform: linkedin
status: draft
series: "When Code Gets Cheap (4/6)"
planned_date: 2027-01-11
article_urls:
  - https://muness.com/posts/taking-things-apart/
  - https://muness.com/posts/when-polish-and-usefulness-come-apart/
media:
  - social/img/04-coupled-lights-portrait.png
media_alt: "Portrait diagram of 100 coupled light bulbs converging to fit: 100 isolated lights settle in about 2 seconds, 100 fully coupled lights take roughly 10^22 years (older than the universe), and 10 independent clusters of 10 settle in about 15 minutes."
post_type: "Micro-article + portrait chart (links in first comment)"
---

## Post Body

In design reviews, one engineer wants to add an abstraction now because requirements will change, and another says YAGNI because nobody can predict the roadmap. Both treat boundaries as a bet on the future.

Consider 100 light bulbs wired as a coupled network, where a lit bulb marks a misfit and a dark bulb marks fit. Every second, a lit bulb has a 50% chance of turning off, and any dark bulb wired to a lit one has a 50% chance of flipping back on. If all 100 bulbs are isolated, the board goes dark in about 2 seconds, which never happens because design decisions interact. If all 100 are wired together, settling takes roughly 10^22 years, older than the universe, because any active misfit keeps relighting the rest. Group them into 10 independent clusters of 10, and the whole board settles in about 15 minutes.

Economists call the this the local knowledge problem: central planners fail because they lack local, changing facts on the ground. Software boundaries do the same: they keep an unpredicted change inside one cluster so the rest of the board stays dark.

An interface built for a hypothetical feature adds indirection. A boundary around a coherent cluster lets a team adapt locally when requirements change.

Where have you seen one small requirement change relight half a codebase that looked clean weeks earlier?

## First Comment

The coupled-network math and its connection to the local knowledge problem and YAGNI sit in Taking Things Apart, and the companion essay looks at moving contexts in product design:

Taking Things Apart: https://muness.com/posts/taking-things-apart/
When Polish and Usefulness Come Apart: https://muness.com/posts/when-polish-and-usefulness-come-apart/
