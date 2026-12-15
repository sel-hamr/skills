# Visual Direction

The language of the `visual-direction` skill: turning a loose idea into a specific, non-generic art direction for a project or feature.

## Language

**Visual Direction**:
A written brief that fixes how a **Project** or **Feature** should look and feel: mood, materials, palette, typography, imagery, composition, and an **Avoid List**. It ends with a **Prompt Paragraph**.
_Avoid_: Style guide, design system, theme, vibe

**Prompt Paragraph**:
The condensed, paste-ready form of a **Visual Direction**, written to drop into a build prompt.
_Avoid_: Summary, TL;DR

**Avoid List**:
The named patterns, colours, surfaces, and clichés a **Visual Direction** rules out so the result does not collapse into a generic template.
_Avoid_: Don'ts, anti-patterns

**Role**:
An expert lens (e.g. editorial art director, product UI designer) chosen from the user's prompt that shapes how a **Visual Direction** is written. One file per Role. A Role is named for a real-world craft discipline, never for a mood, a **Surface**, or an audience.
_Avoid_: Persona, agent, surface type, style

**Surface**:
The kind of thing being designed (landing page, dashboard, store, docs, app). An input a **Role** reads, not a Role itself.
_Avoid_: Role, page type

**Named reference**:
A site, brand, artist, or publication the user names in their prompt as a pointer to the look they want. Evidence for choosing a **Role**, not imagery the skill finds.
_Avoid_: Reference, inspiration, moodboard image

**Create Mode**:
Producing a new **Visual Direction** from a loose idea.
_Avoid_: Generate, new

**Improve Mode**:
Sharpening an existing brief, prompt, or running site into a **Visual Direction** by replacing generic wording with specifics and filling the **Avoid List**.
_Avoid_: Refine, polish, fix

**Intake**:
The short batch of questions the skill asks before writing, covering only what a **Visual Direction** still needs. The skill then sharpens the user's answers rather than using them as-is.
_Avoid_: Questionnaire, interview, grilling

## Scope

**Project**:
A fresh effort with no visual language to inherit; its **Visual Direction** starts from nothing.

**Feature**:
An addition to an existing **Project**; its **Visual Direction** inherits the existing visual language and only extends it.
_Avoid_: Component, page
