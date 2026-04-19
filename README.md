# Stay on Topic: Product Statement and Vision

## Summary

Stay on Topic is a product idea for helping us stay on point while we write. It's here to help you stay on the question, notice when your draft drifts, and get back on track after focus shifts.

This is an LLM-native product idea. Before LLMs, software could not hold enough context from a prompt and a draft to reason about whether the writing was still answering the question.

## Why This Should Exist

Stay on Topic does not start from "what can be wrapped around an LLM API?" It starts from a real writing problem and the fact that LLMs finally make it addressable. The problem is familiar: losing the thread, expanding beyond the question, getting interrupted, coming back, and only then realizing the answer has drifted. LLMs make it possible to catch that moment and help correct it while the person is still writing.

The ambition is to use AI in an assistive way: to help us re-focus, stay on point, and write better answers.

## Problem

We often fail at writing tasks not because we cannot write, but because we lose track of what we are supposed to answer. Focus drifts, scope expands, and the writer starts answering something near the prompt instead of the prompt itself. The writing may still sound fine, but it misses the point.

This matters most in high-stakes writing: job applications, performance reviews, interview answers, professional forms, and any situation where a slightly off-target answer weakens an otherwise good response.

This usually shows up in a few ways:

- The writer forgets the original question once the answer gets longer.
- The writer responds with something related, but not actually asked for.
- The writer answers from the wrong perspective or about the wrong person.
- The writer adds detail that may be true, but does not move the answer toward the prompt.

Examples:

- Prompt: "What would you do better next time?"
- Misaligned answer: "I handled the project well overall. I kept stakeholders aligned, delivered on time, and made sure the team stayed calm under pressure. I also built strong relationships across functions, which helped us move quickly when priorities changed. One of the things I am most proud of is that the final launch was smooth and well received."

This answer sounds strong, but it answers a different question. It talks about what went well instead of saying what the writer would change or do better next time.

## Product Statement

Stay on Topic helps you answer the actual question in front of you. It keeps the prompt visible, checks whether your draft is still answering it, and tells you when you start to drift. The first version uses a lightweight overlay on top of the current writing surface, but the core idea is the logic that keeps the writing tied to the question.

## Vision

The core idea is simple: AI can help with a narrow, useful part of writing. It can help us stay on point, recover after focus shifts, and arrive at a better answer. The aim is for Stay on Topic to become an alignment layer for writing: software that understands what the user is trying to answer and helps keep the draft on track.

This product category only became possible with LLMs. Earlier software could check grammar and spelling, but it could not reason about prompt-response alignment. More broadly, this comes from a simple observation: AI is powerful as assistive technology. It widens access to tools, knowledge, and capability. Stay on Topic applies that to writing in a focused way.

## Core User Promise

When I am writing an answer anywhere, I can get help staying on the question, recovering after focus shifts, and arriving at a better answer.

## Product Principles

- Keep the prompt visible.
- Help the user answer the question, not just polish the wording.
- Say why a draft looks off-topic.
- Step in only when confidence is high.
- Feel fast enough to use while writing.
- Work across writing surfaces, not just inside one editor.
- Be clear about what context is being read and when.

## MVP Definition

The first version should prove one thing: Stay on Topic can detect when a draft stops answering the prompt and help the user recover in real time.

### MVP workflow

1. The user is writing in a form, document, chat box, or text area.
2. The user presses a hotkey to activate the overlay.
3. The overlay identifies or accepts the active prompt/question.
4. The overlay pins the prompt in a compact floating UI.
5. As the user writes, the system checks whether the draft is still responding to the prompt.
6. The overlay gives simple feedback when the answer drifts.

### Example interventions

- "This does not answer the question directly."
- "This draft appears to discuss a different subject."
- "You have not addressed the 'recent promotion' part yet."
- "This section is related, but indirect."
- "This answer appears to be about another person, not you."

## What V1 Is and Is Not

### V1 is

- An overlay that keeps the prompt in view
- A checker for relevance and alignment
- A lightweight tool for steering the draft back on course

### V1 is not

- A full writing app
- A factual correctness system
- A domain expert
- A full answer generator, now or later
- A general writing grader

## Initial Use Cases

The product can eventually support many writing contexts, but the first step should be a narrow, high-stakes scenario where staying on point clearly matters.

Strong early candidates:

- Job application questions
- Interview preparation
- Performance reviews and self-reviews
- Professional written responses in structured forms

These use cases make sense because the prompt is explicit, the stakes are high, and the cost of going off-topic is obvious.

## Strategic Positioning

Most writing tools focus on expression: grammar, style, spelling, rewriting, or generation. Stay on Topic focuses on whether the answer is actually answering the question.

That makes it a different kind of tool:

- Grammarly helps polish how something is said.
- Chat-style assistants often help produce more text.
- Stay on Topic helps the user answer what was actually asked.

The goal is to help the writer produce an answer that actually addresses the prompt.

## Technical Shape

The long-term product has two layers:

- Service layer: the logic for prompt capture, draft analysis, and alignment checks
- UI overlay: a hotkey-triggered interface that appears over existing writing surfaces

This lets the product start as a focused overlay and later become an SDK, API, browser extension, desktop utility, or embedded feature in other products.

## Key Challenges

The hardest early problem is not just model quality. It is pulling the right context and stepping in only when the system is genuinely helpful.

There is also a harder truth here: despite the progress in LLMs, this product idea may still be too early. The challenges may be serious enough to make the product not worth using.

This only works if it feels snappy, performant, privacy-first, trustworthy, and close to invisible. It has to feel like it just works.

Main challenges:

- Identifying the active prompt reliably
- Distinguishing prompt text from surrounding UI noise
- Capturing the in-progress answer without creating privacy concerns
- Intervening only when confidence is high enough to be useful
- Delivering feedback with low latency

## Product Risks

- Privacy risk: users may worry that the system reads everything they type.
- False-positive risk: too many incorrect warnings will make the overlay annoying.
- Ambiguity risk: many screens do not clearly expose the prompt.
- Latency risk: delayed guidance will break the writing flow.
- Trust risk: if the system becomes too aggressive in rewriting, users may stop relying on it.

## Design Standard for V1

V1 should be:

- Fast
- Snappy
- Conservative
- Explainable
- Privacy-first
- Trustworthy
- Invisible in use

If the system is uncertain, it should avoid overreaching.

## Long-Term Vision

The long-term vision is for Stay on Topic to become the alignment layer for written responses across digital work. Any time a user is asked to write in response to something, it should help them keep the question in view, catch drift early, and produce answers that are more direct and relevant.

Over time, the system can expand from alignment checks into deeper assistance, including stronger structural guidance, better interpretation of implied questions, and domain-aware support.

But the foundation stays the same: help the user stay on topic.
