# Proposed first release

**Awaiting review at the end of Stage 0.** The [product decisions](requirements.md) describe the full vision. This proposal separates our first programming exercise from the first version we could use for daily practice.

## First technical exercise

Send one message from a terminal program to a language model and display its reply.

```text
Learner → Terminal program → Language model → Reply in the terminal
```

The aim is to see exactly what information we send and what the model returns. For example, we could ask the model to play a shopkeeper, give it the message *Ik wilt een appel* and inspect how it handles the mistake.

This exercise uses one model call. It needs no Telegram integration, database, persistent memory or agent framework. It gives us a baseline for understanding what changes when we introduce a fixed workflow and, later, let the model choose an action.

## First usable version on Telegram

The minimum viable product (MVP) should let an absolute beginner have a short exchange in Dutch, get help and continue the conversation. The companion should also be able to initiate practice.

| Area | Proposed for the MVP | Deferred until later |
| --- | --- | --- |
| Messaging | Send and receive Telegram text messages. Allow the learner or companion to start a chat. | Learn when to send messages based on engagement. |
| Language | Use simple Belgian Standard Dutch, offer English help when needed and gently correct mistakes. | Introduce informal Flemish. |
| Personas | Support basic everyday roles such as a shopkeeper or waiter. | Choose roles based on learning history and gaps. |
| Context | Follow the current conversation, including a brief detour into English. | Retain long-term memories across conversations and give the learner controls to inspect, edit and delete them. |
| Teaching | Practise through simple conversations. | Plan a curriculum, track vocabulary mastery, schedule reviews and run assessments. |
| Progress | Give feedback within the conversation. | Provide progress reports and optional gamification. |

### A way to check the MVP

1. Have the companion start a shopping conversation on Telegram.
2. Reply with *Ik wilt een appel*. Check that it gently introduces *ik wil* and keeps the exchange going.
3. Ask in English about a Dutch word in its reply. Check that it explains the word and returns to the same shopping conversation in Dutch.
4. Start a fresh conversation as the learner. Check that the companion responds without waiting for a scheduled prompt.

The exact wording can vary. The important observations are whether the learner gets useful help and can continue the exchange.

## Decisions still open

The next checkpoint is to accept or revise this scope before moving to Stage 1. We have yet to choose a programming language, model and provider, storage approach or hosting platform. Message timing, memory retention and progress criteria also need details as we reach those features.

[Back to the project overview](../README.md)
