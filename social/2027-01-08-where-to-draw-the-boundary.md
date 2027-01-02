---
title: "Where to draw the boundary"
platform: linkedin
status: draft
series: "When Code Gets Cheap (3/6)"
planned_date: 2027-01-08
article_urls:
  - https://muness.com/posts/taking-things-apart/
media:
  - social/img/03-two-controllers-topology.png
media_alt: "Portrait topology diagram comparing 1 controller vs. 2 controllers on a music player. With Phone A alone, clicking Pause updates Player state and Phone A's UI together. Adding Phone B in another room breaks the illusion: Phone B pauses the Player, Phone A is never told and still shows PLAYING, exposing three separate concerns: command, player state, and controller UI."
post_type: "Micro-article + portrait chart (links in first comment)"
---

## Post Body

Senior engineers can argue for decoupling in the a design review and draw opposite module boundaries. Almost everyone agrees that accidental coupling hurts; few teams have a reliable test for which pieces belong apart and which invariants should stay together.

You can settle that argument by varying a condition and watching what breaks. Start with one phone controlling a music player: pressing pause stops playback and flips the button to "Paused" in one step. Add a second constoller in another room. Someone pauses from there, and the phone still displays "Playing" because one button was never the only command source. Adding a second caller shows that three concerns only lined up by coincidence: the command, the player state, and what each screen displays.

The same breakdown occurs in transaction systems. Someone approves an invoice on Tuesday, a batch job settles it overnight, and a retry or second balance check runs in the gap between them and pays twice. Any guarantee you got for free because steps happened together from one caller has to be enforced in code once you separate them.

What is your go-to stress test in design review when a boundary looks clean on the happy path?

## First Comment

Full essay walking through how to tell which parts of a system belong apart and which invariants belong together:

Taking Things Apart: https://muness.com/posts/taking-things-apart/
