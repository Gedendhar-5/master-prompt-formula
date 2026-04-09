---
name: precision-prompting-technique
description: >
  Apply the RCTFCE Precision Prompting Technique to help users construct
  high-quality, structured prompts for any LLM. Use this skill whenever a user
  wants to write a prompt, improve an existing prompt, get better results from
  an AI, or asks how to "prompt" Claude or any other model. Also trigger when
  users describe a vague goal and need it turned into a precise, multi-layered
  instruction. This skill ensures every prompt contains all 6 quality layers:
  Role, Context, Task, Format, Constraints, and Examples — the 2026 standard
  for elite prompting.
---

# Precision Prompting Technique — RCTFCE Framework

A skill for building elite, structured prompts using the **RCTFCE** framework.
Every strong prompt has 6 layers. Missing even one leaves quality on the table.

---

## The 6 Layers

| Layer | Label | Priority | Purpose |
|---|---|---|---|
| **R** | Role | Foundational | Assign domain expertise + persona |
| **C** | Context | Foundational | Supply background, stakes, situation |
| **T** | Task | Foundational | State the deliverable with action verbs |
| **F** | Format | Important | Specify structure, length, tone, output type |
| **C** | Constraints | Secret Weapon | Define what NOT to do |
| **E** | Examples | Pro Level | Provide 1–3 ideal output samples |

---

## How to Use This Skill

When a user asks you to help write or improve a prompt, follow this process:

### Step 1 — Extract or Ask for the 6 Layers

If the user gives a vague request (e.g., "write me a prompt to generate emails"),
interview them to fill in all 6 layers before writing the final prompt.

Ask in a single, friendly message — not 6 separate questions. Example:

> "To build you the best prompt, I need a few quick details:
> 1. Who should the AI act as? (Role)
> 2. What's the background/situation? (Context)
> 3. What exactly should it produce? (Task)
> 4. How should the output look — bullet points, JSON, paragraphs? (Format)
> 5. Any rules or things to avoid? (Constraints)
> 6. Any example you love that I should match? (Examples — optional but powerful)"

If the user has already provided some layers implicitly, extract them — don't
ask again for what's already clear.

---

### Step 2 — Construct the Prompt

Assemble the prompt using this template:

```
## ROLE
You are [persona with specific domain expertise, years of experience, and context].

## CONTEXT
[Background: who the end-user is, what already exists, what the stakes are,
any constraints about the environment or audience.]

## TASK
[Clear deliverable using an action verb: Write / Analyze / Refactor / Generate /
Compare / Summarize / Build — followed by a specific output description.]

## FORMAT
[Exact output structure: JSON schema / markdown headers / bullet points /
numbered list / table / plain paragraphs. Include length targets if relevant.]

## CONSTRAINTS
- [Thing the model must NOT do #1]
- [Thing the model must NOT do #2]
- [Tone, reading level, style restrictions]
- [Any hard limits: word count, no jargon, no emojis, etc.]

## EXAMPLES
[Paste 1–3 examples of ideal output or reference a known style.
If no example exists, describe the closest analogy.]
```

---

### Step 3 — Deliver + Explain

After writing the prompt:
- Present the full prompt in a copyable code block.
- Add a short breakdown of what each layer does in this specific prompt.
- Offer to adjust any layer on request.

---

## Layer-by-Layer Writing Guide

### R — Role
- Be specific. "Senior UX researcher at a fintech startup with 10 years of mobile
  experience" beats "UX expert".
- Include the mental model you want: industry, company type, seniority, user type.
- The model adopts the role's knowledge, vocabulary, and decision-making style.

**Weak:** `You are a marketer.`
**Strong:** `You are a B2B content strategist at a Series B SaaS company who
specializes in bottom-of-funnel conversion copy for technical buyers.`

---

### C — Context
- Explain the situation, not just the topic.
- Include: who the audience is, what already exists, what the deadline/stakes are.
- The more specific the stakes, the more focused the output.

**Weak:** `I'm making an app.`
**Strong:** `I'm launching a B2B SaaS tool in 2 weeks. Users are 45+ non-technical
executives. We have no onboarding team — it must be fully self-serve.`

---

### T — Task
- Always start with an action verb: Write, Analyze, Refactor, Generate, Compare,
  Summarize, Audit, Design, Rewrite, Extract.
- State the exact deliverable — not a topic, but an output.

**Weak:** `Help me with onboarding emails.`
**Strong:** `Write a 5-email onboarding sequence that moves a new user from signup
to their first "aha moment" within 7 days.`

---

### F — Format
- Specify the exact structure so the model doesn't guess.
- Use JSON schema notation when needed.
- Include: heading levels, list types, tables, code blocks, tone, reading level.

**Example:**
```
Respond in JSON. Each email object: { subject, preview_text, body_html, cta_button_text }
Return an array of 5 objects.
```

---

### C — Constraints (The Secret Weapon)
- This layer eliminates hallucinations and generic filler.
- List explicit "do NOT" rules.
- Include tone, vocabulary, length, and style restrictions.

**Example constraints:**
```
- No jargon or technical language
- No sales or pushy language
- Each email must be under 150 words
- No emojis
- Do not repeat the product name more than once per email
- Never use the phrase "I hope this email finds you well"
```

---

### E — Examples
- Even one example improves output quality dramatically (~80% better results).
- Paste a real example, reference a known brand voice, or describe the closest
  analogy you can.
- Use "Match this voice exactly:" or "Output should feel like [Brand X]'s copy."

---

## Quick-Build Mode (Power Users)

If the user provides all details upfront, skip the interview and directly output
the structured prompt using the template above. Always include all 6 layers —
generate reasonable defaults for any missing layer rather than leaving it empty,
and flag it as an assumption.

---

## Example — Full Prompt Output

**User's request:** "I need a prompt to generate LinkedIn posts for my SaaS product."

**Built prompt:**

```
## ROLE
You are a B2B SaaS content strategist with 8 years of experience growing
LinkedIn audiences for software companies targeting mid-market buyers.

## CONTEXT
I run a project management SaaS aimed at operations teams at 50–200 person
companies. My audience is ops managers and COOs. I post 3x per week and want
to build thought leadership, not just promote features. Brand voice: direct,
data-driven, no fluff.

## TASK
Write a LinkedIn post that shares one actionable insight about operational
efficiency, subtly positioning my product as the solution without being salesy.

## FORMAT
- Opening hook: 1 punchy sentence (no question hooks)
- Body: 3–5 short paragraphs, each under 2 lines
- Closing: 1 soft CTA or takeaway
- Total length: 150–220 words
- Plain text only — no bullet points, no emojis

## CONSTRAINTS
- No phrases like "Game changer", "In today's fast-paced world", "Excited to share"
- No direct product plugs in the first 80% of the post
- No hashtag spam — max 2 relevant hashtags at the end
- Do not use questions as hooks

## EXAMPLES
Match the writing style of Lenny Rachitsky's newsletter: punchy, confident,
insight-first, no filler words. Each sentence earns its place.
```

---

## Tips for Best Results

- **Constraints** are the highest-leverage layer. When output feels generic,
  add more constraints.
- **Examples** are the fastest quality multiplier. Always ask the user if they
  have a reference.
- If the user wants to improve an *existing* prompt, audit it layer by layer and
  flag which layers are missing or weak.
- For complex tasks, suggest splitting into multiple focused prompts rather than
  one mega-prompt.
