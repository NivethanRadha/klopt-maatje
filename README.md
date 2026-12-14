# Klopt-Maatje

Klopt-Maatje is a text-only Telegram companion for an absolute beginner learning Dutch in Belgium. The goal is to practise everyday conversations with a shopkeeper, a neighbour or a colleague, and to revisit what the learner finds difficult.

The main purpose of this project is to **learn how to build an AI agent from scratch**. The intended result is a working, deployed companion and the ability to explain, evaluate and troubleshoot how it works.

**Stage 0 — Discovery.** We have agreed on [13 product decisions](docs/requirements.md). The [proposed first release and first exercise](docs/mvp.md) are ready for review. Implementation has not started.

## A conversation we want to support

> **Shopkeeper** — Goedemorgen! Wil je een appel 🍎 of een banaan 🍌?
>
> **Learner** — Ik wilt een appel.
>
> **Shopkeeper** — Bijna! Je zegt *ik wil een appel*. Wil je een rode of een groene appel?
>
> **Learner** — What does *groene* mean?
>
> **Shopkeeper** — *Groene* means *green*. Een groene appel 🍏 of een rode appel 🍎?
>
> **Learner** — Een groene appel, graag.

Later, a waiter could ask *Wat wil je drinken?* That gives the learner another chance to use *ik wil*. Choosing that question because of a previous mistake would require the companion to remember the earlier exchange and decide what to practise next.

## How we'll learn

We will work through one small problem at a time. Each stage starts with a limitation we can observe and ends with a chance to explain what changed.

1. Identify the problem, introduce the relevant concept and compare options.
2. Build the smallest example we can understand. Explain each new dependency or design choice.
3. Experiment, deliberately trigger a failure and inspect what happened.
4. Verify the result, record what we learned and explain it in our own words.
5. Wait for the learner's confirmation before moving to the next stage.

We'll start with ordinary programming constructs and introduce agent frameworks only after we understand the work they would do for us.

## What we want to understand

- **Models, instructions and context** — What does the model receive on each request, and how does that shape its reply?
- **Workflows and agents** — How does a single model call differ from a fixed sequence of steps? When should the model choose the next action, use a tool or stop?
- **Memory** — How can a later conversation use something learned in an earlier one?
- **Agent harness** — What code surrounds the model? How does it coordinate calls, run tools, enforce safeguards and recover from errors?
- **Observability and evaluation** — How do we trace a conversation, test predictable software behaviour and judge the quality of replies that can vary?
- **Deployment** — How do we keep the companion available beyond a local development session?
