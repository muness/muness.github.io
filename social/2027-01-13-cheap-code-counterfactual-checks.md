---
title: "Counterfactual checks before you merge"
platform: linkedin
status: draft
series: "When Code Gets Cheap (5/6)"
planned_date: 2027-01-13
article_urls:
  - https://muness.com/posts/taking-things-apart/
  - https://muness.com/posts/squeezing-the-balloon/
media:
  - social/img/05-counterfactual-checks.png
media_alt: "Portrait two-column reference table pairing counterfactual checks (isolated variation, time and retries, form swap, indistinguishable states, cancel the future) with the coupling trap each check catches, noting that TDD exposed coupling through setup friction until agents started writing the mocks."
post_type: "Micro-article + portrait chart (links in first comment)"
---

## Post Body

When engineers wrote every line "by hand", touching multiple modules for one change took hours, which encouraged them to pause and reconsider the boundary. Coding agents remove that pause: an agent wires up coupled layers in minutes and returns a green test suite. So teams miss the coupling until an outage or a rewrite.

TDD used to surface this. Writing a unit test first gave a function a second caller: if you had to boot the database or mock a chain of collaborators just to run one step on its own, the setup work exposed the coupling. A coding agent writes that mock boilerplate in seconds and returns green tests. So to catch coupling before merging, you have to vary one condition deliberately: call one step without the rest of the flow, trigger a retry or concurrent change mid-flight, sketch another shape so you do not mistake framework quirks for domain rules, or ask whether two states look identical in the system while differing outside it.

With cheap generation, you do not have to argue those checks on a whiteboard. Have agents build multiple shapes, run the same variations against them. You can then keep what holds up, and delete the rest.

What replaced TDD's setup friction as your early warning for coupling once agents started writing the mocks?

## First Comment

The full counterfactual toolkit lives in Taking Things Apart, and Squeezing the Balloon covers how to move review onto those boundaries instead of line-by-line generated code:

Taking Things Apart: https://muness.com/posts/taking-things-apart/
Squeezing the Balloon: https://muness.com/posts/squeezing-the-balloon/
