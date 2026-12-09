---
author: Blue Beanie Games
pubDatetime: 2026-12-09T23:52:45.481+11:00
title: Pizza and Pixels Decemember 2026
featured: true
draft: false
tags:
  - game-development
  - ghost-house
  - pizza-and-pixels
description: Attended Canberra's monthly game dev meet up, Pizza and Pixels.
---

## Showed off Timber Manor

Today I attended my local game developers meetup, Pizza and Pixels. Hosted at the National Sound and Film Archive and run by the excellent guys from CanDev LINK

<img src="/gameblog-blue/images/ghost-house-back.png" alt="">

I brought The Haunting of Timber Manor along to show off. It was interesting bringing the game back. I had initially shown it way back in April and May before putting it down to work on other projects.

Showcasing at these meetups tends to work quite well to motivate me to just get on with it and work on the game. There is a second benefit beyond just working on the game, in that it forces you to get the game into a more **playable** state.
Putting the game in front of actual players and getting them to experience it can tell you a lot. For instance, I thought people would zip through the game and be done real quick, instead they spent loads of time looking at the spectres, investigating pictures in the manor and the like.
In typical fashion the dev is almost a speedrunner comapared to new players, we can't see the forest for the trees.

## Collecting Feedback

I collected some key feedback to act on. Before we dive into that though lets ask ourselves what kind of feedback is useful and what are we trying to get. Naturally we cannot gather all the feedback and not everything we observe or are told should be acted on.

My objective in this stage is to **test the systems, test the flow**
That is to say it is not important if something is clipping through the ground, something looks bad or isn't functioning. What is critical is how the player responds to the systems and how they respond to how the game feels.

For example, it doesn't matter too much if a player can clip up onto a ledge and break out of bounds. The art and layouts are too early to stress those. However if a player keeps falling through the ground when trying to play the game that is important to address.

In the same vein a system that is a bit unbalanced isn't overly important (though I will tune some numbers by feel) however if the player interacts with a new system and hates the experience that is pretty dang important to pay attention too.

## Feedback

> People had some frustration not being able to rotate rooms when placing them.

Should this be made possible? costing a stat to do so?
Should this be controlled with a consumable item?

---

> The skill system feels like isolated slot machines that do not relate to the game.

Instead of summing the result, culminate results for each roll and trigger the positive or negative outcomes

---

> Players just walk up to spectres and all the tension is lost.

Instead, make spectres grow agitated as you look at them or are close to them. Like a bomb that charges up if you look at it too much.

---

> Some players would trap themselves or get lost in the house unable to continue

The game should fail faster. The player can always "Flee the house" to reset the run, but they shouldn't get stuck in the house with no objective or goals.
This can be addressed in two key ways.

- More objectives to chase up.
- More threatening house, forcing a faster fail.

---

> The camera can wig out for locked doors.

Just a wacky camera angle. Needs some polish.
Also turn off the players capsule. It simply isn't needed, but can cause artefacts.

---

> Too much writing!

This is a tricky one. The game needs to have writing to convey information.
However, the root problem is twofold.

1. The first interactable is a four page reading object. It's too much upfront.
2. The written information contains only lore and offers no rewards to the player for retaining the information.

**Solution:** drastically reduce the amount of writing the player encounters early on. Once we have earned their trust we can ask them to read longer sections.

Make sure writing has clear rewards. The most obvious being it contains a keycode that unlocks something somewhere else.

---

> The clock counter is analog and hard to read.

This is tough pickle because the clock is ornate and thematic, also peopel should be able to read an analog clock.
On the other hand it makes it really difficult for the player to know how much time they have left.
I want to simplify it but keep the thematic display. I'm thinking an ornate clock but also a inset in the graphic that shows how many "Time Units" the player still has.
Opening a door costs one time unit as a baseline.

<img src="/gameblog-blue/images/ghost-house-room-system.png" alt="">

## Other cool games

There were a bunch of games and I got a few moments to try some of them out.

**Dodge! Don't blink**
The coolest one was a dodgeball mobile game. It was really slick and once you got going felt awesome.

<img src="/gameblog-blue/images/ghost-house-vertical-slice.png" alt="">

## Goals for next meetup

That's it for this one! Get out there and make some games.
