---
title: 'From Writing Code to Defining What "Correct" Means'
date: 2026-12-15
draft: false
tags: ["ai", "spec-driven-development", "bdd", "career"]
description: "AI agents can write much of my code now. Why my work as an iOS engineer is moving to clear specs, BDD as a quality gate, and judging whether the result is right."
cover:
  image: "/images/from-writing-code-to-defining-correct/cover.png"
  alt: "Before: I write it, with code being typed line by line. Now: I judge it, with a review comment rejecting AI-written code that passed its tests"
---

For most of my career as an iOS engineer, my value was easy to see: it was the code I wrote, line by line. Now AI agents can write much of that code, and my work is moving somewhere else.

I'm shifting to Spec-Driven Development (SDD).

## The bottleneck has shifted, not disappeared

Writing code used to be the slow part. Now the slow parts are deciding exactly what to build and checking that we built it.

It is easy to miss this, because the code arrives so quickly and the tests are green. But "tests passed" is not the same as "matches intent". Tests can pass while the product does the wrong thing.

If we save time on writing and skip the verification, we haven't gained anything. We have taken on debt, and we will pay it back later, usually at a worse moment.

![Before, writing was the slow part. With AI agents, deciding and verifying are the slow parts.](/images/from-writing-code-to-defining-correct/bottleneck.png)

## The spec leads, the code follows

In the old way of working, the spec was where we started and the code was where the truth ended up. Over time the two drifted apart, and the only way to know what the app did was to read the code.

SDD turns this around. The product spec is the source of truth, and the code is one result of it. That matters even more with AI agents, because an agent builds what you describe. If the description is vague, you get the wrong thing, faster.

![When code is the truth, code drifts away from the spec over time. When the spec is the truth, code follows each spec change.](/images/from-writing-code-to-defining-correct/spec-drift.png)

## BDD is the quality gate

A spec alone doesn't protect quality. Something has to check that the product still matches it, and for us that is Behavior-Driven Development (BDD).

BDD scenarios describe the expected behavior in plain language that product, QA and engineers can all read. Tests then check the app against those scenarios. This is how we close the gap between "tests passed" and "matches intent": the tests are tied to what we agreed, not only to what the code happens to do.

![Agents build code from the product spec. The spec is also described by BDD scenarios, which are turned into tests that check the code as a quality gate.](/images/from-writing-code-to-defining-correct/bdd-gate.png)

## Keeping everything in sync

Product specs keep changing. When one does, the scenarios, the tests and the code have to change with it. If they don't, the gate is checking yesterday's product.

So a growing part of my job is keeping those layers aligned. It is less visible than building a new screen, but it is what lets a team move fast and still trust what it ships.

## One rule stays the same

**Don't commit code you don't understand.**

That was true when we copied answers from Stack Overflow, and it is true when an agent writes the code. The author may have changed, but the responsibility hasn't. If I can't explain a change, I'm not ready to commit it.

## What this means for my career

When agents handle more of the implementation, the higher-level work matters more. That is where I'm putting my focus:

- **Clarity:** turning product goals into specs that people and agents can act on.
- **Architecture:** making decisions that keep the codebase easy to change.
- **Quality:** deciding what "good enough to ship" means, and building the gates that protect it.
- **People:** helping the team adopt new ways of working, and sharing what I learn along the way.

I'm not leaving code behind. But I want my value to come less from how much I write, and more from how well we build the right thing.

AI is changing who writes the code. Someone still has to decide what is right, and take responsibility for it. That is the work I'm preparing for.

*How is your role changing?*

