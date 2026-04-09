# 🎯 Precision Prompting Technique — RCTFCE Framework
 
> A Claude skill that turns vague ideas into high-quality, structured prompts — using the 6-layer RCTFCE framework trusted by AI power users in 2026.
 
---
 
## What Is This?
 
Most people get mediocre results from AI because their prompts are incomplete.
They give the model a task but forget the context, skip the format, and leave out
the constraints — so the output is generic, off-tone, or just wrong.
 
**The RCTFCE Framework** fixes that. It's a 6-layer prompt formula that covers
everything a model needs to produce elite output:
 
| Layer | Name | What It Does |
|---|---|---|
| **R** | Role | Gives the AI a specific expert persona |
| **C** | Context | Provides background, audience & stakes |
| **T** | Task | States the exact deliverable |
| **F** | Format | Defines structure, length & output type |
| **C** | Constraints | Tells the AI what NOT to do |
| **E** | Examples | Shows the ideal style to match |
 
This repository packages the framework as a **Claude Skill** — so Claude
automatically applies all 6 layers whenever you ask it to build or improve a prompt.
 
---
 
## What This Skill Does
 
Once installed, Claude will:
 
1. **Interview you** to gather all 6 layers if you give a vague request
2. **Build a complete, structured prompt** using the RCTFCE template
3. **Explain each layer** so you understand why the prompt is built that way
4. **Improve existing prompts** by auditing which layers are missing or weak
5. **Auto-fill missing layers** with smart defaults when you're in a hurry
 
Works for any use case — emails, code generation, content writing, data analysis,
customer support scripts, and more. Works on Claude, GPT-4, Gemini, and all major LLMs.
 
---
 
## Installation Guide
 
### Step 1 — Download the Skill
 
Clone or download this repository:
 
```bash
git clone https://github.com/YOUR_USERNAME/precision-prompting-technique.git
```
 
Or just download `SKILL.md` directly.
 
---
 
### Step 2 — Add It to Claude
 
1. Go to [claude.ai](https://claude.ai) and open **Settings**
2. Navigate to the **Skills** section
3. Click **"Add Skill"** and upload the `SKILL.md` file
   (or point it to the folder if using a local setup)
4. Save — Claude will now have access to the Precision Prompting Technique
 
---
 
### Step 3 — Use It
 
Just talk to Claude naturally. The skill triggers automatically when you:
 
- Ask Claude to "write a prompt for X"
- Say "help me get better results from AI"
- Share a vague goal and want it turned into a precise instruction
- Ask Claude to "improve my prompt"
 
---
 
## How to Use — Examples
 
### Example 1 — Build a Prompt From Scratch
 
**You say:**
> "I need a prompt to generate cold outreach emails for my SaaS product."
 
**Claude will ask you:**
- Who should the AI act as? (Role)
- What's the background / target audience? (Context)
- What exactly should the email do? (Task)
- How should it be formatted? (Format)
- What should it avoid? (Constraints)
- Any example you'd like it to match? (Examples)
 
**Claude then outputs:**
 
```
## ROLE
You are a B2B SaaS sales strategist with 8 years of experience writing
cold outreach for technical products targeting mid-market buyers.
 
## CONTEXT
I run a project management tool for ops teams at 50–200 person companies.
Target: Operations Managers and COOs. They get 50+ cold emails a day.
 
## TASK
Write a cold outreach email that earns a reply by leading with a specific
pain point — not a product pitch.
 
## FORMAT
- Subject line: under 7 words, no clickbait
- Body: 4 short paragraphs, each under 2 lines
- Closing: one low-pressure CTA
- Total: under 120 words
 
## CONSTRAINTS
- No phrases like "I hope this finds you well"
- No feature lists in the first email
- No exclamation marks
- Do not mention pricing
 
## EXAMPLES
Match the directness of a Alex Hormozi-style value-first message.
Lead with the problem, not the solution.
```
 
---
 
### Example 2 — Improve an Existing Prompt
 
**You say:**
> "Here's my prompt: 'Write a blog post about productivity.' Can you improve it?"
 
**Claude will audit it layer by layer**, identify the missing pieces (Role,
Context, Format, Constraints, Examples are all absent here), and rebuild it
into a complete 6-layer prompt.
 
---
 
## Repository Structure
 
```
precision-prompting-technique/
├── SKILL.md       ← The Claude skill file (install this)
└── README.md      ← This guide
```
 
---
 
## Why RCTFCE Works
 
Most prompting guides tell you to "be specific." RCTFCE goes further — it
gives you a **systematic checklist** that covers every dimension of a great prompt:
 
- **Role** sets the mental model and vocabulary
- **Context** removes ambiguity about audience and stakes
- **Task** eliminates vague outputs by demanding a specific deliverable
- **Format** prevents the model from guessing how to structure the response
- **Constraints** are the biggest quality multiplier — they eliminate filler,
  hallucinations, and off-brand language
- **Examples** anchor the output to a real reference point
 
Skip any one layer and the output drifts. Include all six and the output is
consistently sharp, on-target, and usable.
 
---
 
## Contributing
 
Have a prompt template built with RCTFCE that works really well?
Open a PR and add it to an `examples/` folder — contributions welcome.
 
---
 
## License
 
MIT — free to use, modify, and share.
