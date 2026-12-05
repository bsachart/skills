---
name: precise-writing
description: >-
  Use when writing or editing technical docs, specs, emails, reviews, or
  explanations. Enforces MECE structure, ~80% ASD-STE100 Simplified Technical
  English, and anti-AI-writing discipline.
---

# Precise Writing

Write so a reader grasps the conclusion immediately and can verify every claim. Always apply [anti-ai-writing](../anti-ai-writing/SKILL.md) alongside this skill.

## 1. Structure: Top-Down and MECE

- **Put the answer first**: State the conclusion, decision, or main finding in the first sentence. Put supporting evidence second (Minto Pyramid).
- **Mutually Exclusive**: Place each fact in exactly one section or bullet. Sibling items must not overlap.
- **Collectively Exhaustive**: Cover the full scope with no hidden gaps. State exclusions explicitly.
- **Quantify claims**: Replace vague words ("fast", "many", "often", "better") with numbers, bounds, or conditions.

## 2. Language: ASD-STE100 (~80% Rule)

Follow Andrej Karpathy's recommendation for technical text: target about **80% adherence to ASD-STE100 Simplified Technical English**. Aerospace manuals use ASD-STE100 so technicians cannot misread instructions. The 80% target removes ambiguity and fluff while keeping essential domain terms natural.

Apply these rules:

- **One word, one meaning**: Use the same word for the same concept everywhere. Do not swap synonyms for variety (for example, do not alternate between "service", "component", and "module" for one thing).
- **Short sentences**: Keep sentences to 20 words or fewer. Put one idea in each sentence.
- **Active voice**: Name the actor and the action. Write "The parser rejects empty files", not "Empty files are rejected".
- **Direct verbs**: Replace noun phrases with verbs. Write "decide", "validate", and "fail" instead of "make a decision", "perform validation", and "experience a failure".
- **Simple tenses**: Use present simple for facts and imperative mood for instructions. Avoid stacked modals ("might potentially be able to").
- **No noun stacks**: Break up chains of four or more nouns. Rewrite "user session token cache invalidation policy" as "policy that invalidates cached session tokens".
- **Clear pronouns**: Repeat the noun instead of writing ambiguous "this", "it", or "they".

## 3. Verification Checklist

- [ ] Does the first sentence state the main conclusion or action?
- [ ] Are sections and lists MECE (no overlap, no unstated gaps)?
- [ ] Does every key term keep one consistent meaning?
- [ ] Are sentences 20 words or fewer, active, and free of noun stacks?
- [ ] Are vague qualifiers replaced with numbers, bounds, or conditions?
- [ ] Does the draft pass [anti-ai-writing](../anti-ai-writing/SKILL.md)?
