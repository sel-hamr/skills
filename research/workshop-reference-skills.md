# Workshop reference skills

Ticket: [sel-hamr/skills#3](https://github.com/sel-hamr/skills/issues/3), part of the "Visual direction skill" map ([#1](https://github.com/sel-hamr/skills/issues/1)).

## Answer

Yes. The workshop repository is **[katia-openai/master-dev-workshop](https://github.com/katia-openai/master-dev-workshop)** (MIT, "Companion repo for the master-dev-workshop"). The workshop site links it directly as "Workshop repository" in chapter 02 ([codex-for-frontend](https://katia-agentic-frontend-workshop.openai.chatgpt.site/codex-for-frontend)). Everything below is pinned to commit [`c7eddfb`](https://github.com/katia-openai/master-dev-workshop/commit/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72). The skill files and the root `AGENTS.md` have not changed since the initial commit `ce3d980`.

The two skills are short, generic guardrails and contain **no method for writing a visual brief**:

- `design-ui-with-restraint` is a 4-section bullet list (Structure and hierarchy, Visuals and interaction, Editing, Examples) about cutting decoration that carries no information. On visual style it says only "Match the visual style to the project and its audience."
- `write-practical-copy` is a list of plain-language rules plus an **Avoid table** with three columns (Pattern, Example, Suggested replacement), covering 10 patterns of empty, AI-sounding copy.
- The root `AGENTS.md` is 2 short sections. It makes both skills mandatory reading before any frontend change, says to ignore `prompts/`, and asks for scoped changes and desktop and mobile verification.

The specificity comes from the **build prompt** (`prompts/landing-page.txt`), which was written by hand. The skills add none of it. The site splits that prompt into Setup, **Visual direction**, Content, Images and Finish. The Visual direction part names concrete materials (fogged glass, weathered brick, aged timber, linen, terracotta, brass), a palette given as one dominant colour plus accents, and a type pairing (elegant serif with readable supporting type). It adds three mood adjectives ("warm, editorial and spacious"), a real-world anchor ("an old London winter garden", "a real independent shop") and a named generic it must not become ("not a generic lifestyle brand or modern dashboard"). The Images part gives a photo style, a shot list and an avoid list ("bright colours, glossy surfaces, excessive decoration and clutter"). The site's step 02, "Add visual specificity", sums up what a brief should name: "materials, typography, color, photography, and patterns to avoid".

For `visual-direction`, this means the workshop gives us an **example output** (the Fern & Clay paragraph) and a **format for avoid lists** (pattern, example, replacement). It gives no process for producing either. Turning a dictated idea into that paragraph is the gap the planned skill would fill.

## Details

### 1. Finding the repository

- The workshop site is "Agentic Frontend Development with OpenAI Codex" by Katia Gil Guzman, Developer Experience at OpenAI ([wrap-up](https://katia-agentic-frontend-workshop.openai.chatgpt.site/wrap-up)).
- Chapter 02, section "09 Workshop repository", says: "Clone the repository before the exercises. It contains the setup and starting points used throughout the workshop." It links to `https://github.com/katia-openai/master-dev-workshop` ([codex-for-frontend](https://katia-agentic-frontend-workshop.openai.chatgpt.site/codex-for-frontend)).
- The repo README calls it the "companion repo for the **free** Agentic Frontend Development with Codex course" from Master.dev and links back to the workshop site ([README.md](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/README.md)). The course page `https://master.dev/courses/codex/` returns HTTP 200.
- The owner account `katia-openai` has the profile name "Katia Gil Guzman", bio "DX team @ OpenAI" (`gh api users/katia-openai`). The LICENSE says "Copyright (c) 2026 OpenAI" ([LICENSE](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/LICENSE)).
- Commit history: `ce3d980` initial commit, `7b5e1b1` add user-insights, `8aab8f5` delete a pnpm file, `c7eddfb` README link. `gh api .../commits?path=.agents` and `?path=AGENTS.md` return only `ce3d980`, so the skills and root AGENTS.md are as first published ([commits](https://github.com/katia-openai/master-dev-workshop/commits/main)).
- Repo layout (relevant parts): `AGENTS.md`, `.agents/skills/design-ui-with-restraint/{SKILL.md,agents/openai.yaml}`, `.agents/skills/write-practical-copy/{SKILL.md,agents/openai.yaml}`, `prompts/*.txt` (9 prompts), `assets/mission-control-moodboard.png`, `fixtures/`, and the `user-insights/` example app, which has its own `AGENTS.md` and a `blossomview-card-builder` skill ([tree](https://github.com/katia-openai/master-dev-workshop/tree/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72)).

### 2. `AGENTS.md` (root)

Source: [AGENTS.md](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/AGENTS.md)

Structure: two headings, about ten lines.

- **General guidance**: "Before changing frontend code in this repo, read and follow both local skills", listing the two `SKILL.md` paths. Then "Ignore the `prompts` folder."
- **Work with starter project**: keep User Insights intact, "Make scoped changes, use deterministic public-safe data, and verify the rendered desktop and mobile experience before claiming the work is complete."

What bears on Visual Direction: nothing about art direction. The file routes to skills and sets a done bar (rendered desktop and mobile check). The workshop's own split matches this: "Stable project knowledge belongs in AGENTS.md. Repeatable work belongs in skills" ([existing-projects](https://katia-agentic-frontend-workshop.openai.chatgpt.site/existing-projects)).

### 3. `design-ui-with-restraint`

Source: [SKILL.md](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/design-ui-with-restraint/SKILL.md), [agents/openai.yaml](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/design-ui-with-restraint/agents/openai.yaml)

Frontmatter: `name` and `description` only. Description: "Design or improve websites, apps, dashboards, presentations, and interactive frontends with clear structure, useful interface elements, accurate visuals, and polished interactions." No `disable-model-invocation`, so the model can invoke it. The H1 is "Design clear interfaces", which does not match the slug.

`agents/openai.yaml` sets only `interface.display_name` ("Design Clear Interfaces"), `short_description` and a `default_prompt` ("Use $design-ui-with-restraint to improve this interface and keep it clear, practical, and visually consistent."). It has no `policy` block.

Body, in full outline:

- **Structure and hierarchy** (5 bullets): build the layout around what the user needs to understand or do; one clear title per page, section or card; add headings, labels, badges, numbers and descriptions "only when they provide useful information"; use cards, navigation and buttons "when they suit the content, not by default"; keep implementation notes and demo-data disclaimers out of the UI.
- **Visuals and interaction** (5 bullets): "Match the visual style to the project and its audience"; visuals must "clearly reflect the underlying content"; keep spacing, alignment, typography, image sizes and groupings consistent; interactions clear and predictable; "Check the rendered result for visual errors, awkward motion, and responsive layout problems."
- **Editing** (2 bullets): "Change only what the request calls for and preserve the rest." "When an element adds nothing, remove it. When it helps, keep it."
- **Examples** (3 bullets): remove `Schedule` above a card already titled `Calendar`; remove decorative `01`, `02`, `03` numbering when order does not matter; group related chart items and colour each group consistently.

Bearing on Visual Direction:

- **What a brief names**: nothing specific. It hands the choice of look to the prompt ("Match the visual style to the project and its audience").
- **How specificity is forced**: by subtraction. It is an information test (keep an element only if it informs), not a way to describe a look.
- **What is avoided**: redundant titles, decorative numbering, default card and badge chrome, internal notes in the UI. These are layout-level avoid items, which fit an Avoid List entry type ("patterns"), not palette or surface items.
- The Editing rule ("change only what the request calls for and preserve the rest") lines up with the glossary's **Feature** scope and with **Improve Mode**, which should sharpen rather than rewrite.

### 4. `write-practical-copy`

Source: [SKILL.md](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/write-practical-copy/SKILL.md), [agents/openai.yaml](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/write-practical-copy/agents/openai.yaml)

Frontmatter: `name` and `description` ("Write or improve website copy, interface labels, product descriptions, presentation text, calls to action, and personal writing using clear, natural, practical language."). The `openai.yaml` interface block has the same shape as above, with default prompt "Use $write-practical-copy to make this copy concise, concrete, and practical."

Body outline:

- **Titles and labels** (3 bullets): "Name the thing directly." One clear title per section or card. Eyebrows, labels and numbers only when useful.
- **Descriptions and body copy** (4 bullets): say what something is, does or means in plain language; don't repeat the title; "Use concrete examples, accurate product names, and connected sentences"; "Make calls to action specific and useful."
- **Avoid** table, with columns `Pattern | Example | Suggested replacement`, 10 rows:

| Pattern | Example | Suggested replacement |
| --- | --- | --- |
| Forced contrasts | "The wheel as a compass, not a contract." | "Use the color wheel to find colors that work together." |
| Poetic but meaningless claims | "Make a room feel inevitable." | "Create a space you feel good living in." |
| Clever but unclear headings | "The shape of the day" | "Agenda" |
| Vague section names | "What we make together" | "Team skills" |
| Artificial parallelism | "Three examples. Three independent ideas." | "Examples" |
| Self-important framing | "A prompt worth reusing" | "Example prompt" |
| Decorative taglines | "The work without the noise" | "Work board" |
| Vague calls to action | "Point people to the owned surface" | "Share the owned surfaces" |
| Dramatic sentence fragments | "A button moves. A label changes." | "The interface updates as you interact with it." |
| Disconnected punchy sentences | "A button moves. A label changes." | "The interface responds to your actions." |

(The last two rows use the same example string in the source.)

Bearing on Visual Direction:

- **How specificity is forced**: every banned pattern comes with a concrete replacement. The same three columns could work for a visual Avoid List or for **Improve Mode**: generic phrase, where it shows up, specific replacement. For example, "modern, clean" becomes "fogged greenhouse glass, aged timber".
- **What is avoided**: empty rhetoric. This points to a design tension. A Visual Direction is written to evoke a mood, but this skill bans "poetic but meaningless claims". The Fern & Clay prompt handles this by attaching every mood word to a concrete noun (see section 5). The `visual-direction` skill probably needs the same rule: no mood adjective without a material, colour or reference behind it. That rule is our inference. The workshop does not state it.
- The prompt asks for "Keep the copy concrete and useful" as its own instruction, separate from the visual paragraph. So copy guidance and visual guidance are kept apart in the workshop.

### 5. The build prompt: the Visual Direction exemplar

Sources: [prompts/landing-page.txt](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/landing-page.txt) and the annotated copy on [building-with-sites](https://katia-agentic-frontend-workshop.openai.chatgpt.site/building-with-sites).

The site's step list for the landing page: 01 Dictate the idea ("Start with the shop, audience, atmosphere, and useful actions instead of writing a perfect prompt from scratch"), **02 Add visual specificity** ("Name the materials, typography, color, photography, and patterns to avoid so the result does not collapse into a generic template"), 03 Generate the concept (image generation "for a cohesive greenhouse direction and production-ready page assets"), 04 Load the project guidance, 05 Annotate and iterate, 06 Deploy with Sites.

The site renders the prompt in five labelled rows (`prompt-section-guide` elements in the page HTML). Breakdown by row:

| Site label | Content | Brief element it shows |
| --- | --- | --- |
| Setup | folder, "Fern & Clay, a fictional neighbourhood plant shop and working greenhouse in Stoke Newington, London", "Use the `design-ui-with-restraint` and `write-practical-copy` skills." | Subject, place, audience; skill routing |
| **Visual direction** | "The page should feel like an old London winter garden: fogged greenhouse glass, weathered brick, aged timber, linen, terracotta pots and small brass details." | **Reference anchor** (a real kind of place) followed by a **materials** list of concrete, textured nouns |
| | "Use a natural palette dominated by deep greens, with muted terracotta, cream and brass accents." | **Palette** as one dominant colour plus named accents, with qualifiers ("deep", "muted") |
| | "Pair an elegant serif typeface with simple, readable supporting typography." | **Typography** as a display and body pairing, described by role, not by font name |
| | "Keep the design warm, editorial and spacious. It should feel authentic and quaint, like a real independent shop people would want to visit", then "not a generic lifestyle brand or modern dashboard" | **Mood** adjectives, **composition** ("spacious", "editorial"), a positive real-world comparison, and the **generic it must not become**, named outright |
| Content | hero, plants available, plant-care help, workshops, hours, delivery, visit info; "Keep the copy concrete and useful." | Sections (outside the Visual Direction scope) |
| Images | "Generate realistic editorial photography ... Show leafy plants throughout, along with the greenhouse interior, plant benches, a potting workshop and the shopfront. Avoid bright colours, glossy surfaces, excessive decoration and clutter." | **Imagery**: style ("realistic editorial photography"), a **shot list**, and the explicit **Avoid List** (colour, surface, decoration, density) |
| Finish | responsive, accessible, polished; publish privately | Quality bar |

Notes:

- The site labels only the two material, palette, type and mood paragraphs as "Visual direction". The avoid sentence sits in the Images row. Our glossary's **Visual Direction** spans both (imagery and Avoid List are part of it).
- The Avoid List covers four kinds of thing: colour ("bright colours"), surface finish ("glossy surfaces"), ornament ("excessive decoration") and density ("clutter"). Separately, the "not a ..." clause rules out a whole category ("generic lifestyle brand", "modern dashboard"). The glossary's Avoid List definition ("patterns, colours, surfaces, and clichés") already covers both.
- The visual paragraphs run to about 90 words, which gives a sense of how long a **Prompt Paragraph** should be.
- The original prompt uses an em-dash before "not a generic lifestyle brand". It is paraphrased here because this repo bans em-dashes.

### 6. Other workshop prompts with visual-direction patterns

These are not part of the ticket's named files, but they show other ways the same author forces specificity:

- **Moodboard as art direction** ([prompts/mission-control.txt](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/mission-control.txt)): "use `assets/mission-control-moodboard.png` as the visual direction. Translate its colours, tactile materials, soft shapes, generous spacing and playful bento composition into a practical interface; use it as art direction, not as a layout to copy." This names the dimensions to take from a reference image (colour, material, shape, spacing, composition). It also says the image sets the art direction and is not a layout to copy. The site labels this prompt's rows Setup, Brief, Interface, Behavior and Finish ([building-with-sites](https://katia-agentic-frontend-workshop.openai.chatgpt.site/building-with-sites)).
- **Named typeface, mood stack and banned UI chrome** ([prompts/year-in-a-day-01-experience.txt](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/year-in-a-day-01-experience.txt)): "Use elegant high-contrast editorial typography such as Cormorant Garamond. The interface should feel cinematic, abstract, futuristic, restrained, and museum-like. Use subtle grain and atmospheric light, but no generic glass panels, pills, badges, cards, or conventional navigation bar." This avoid list works at the level of UI components. The same prompt rules out the page form itself: "a single full-viewport, pinned spatial composition", and not a conventional landing page made of sections, panels, cards or columns. It also gives per-scene motif lists (for example Tokyo: "sakura petals, abstract torii fragments, paper lantern forms, lacquered ribbons, chrome needles").
- **Category exclusion for a page type** ([prompts/user-insights-tutorial-page.txt](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/user-insights-tutorial-page.txt)): "Make it a clear editorial walkthrough, not a marketing page, dashboard clone, or slide deck." The same "not a ..." move appears again for a different Surface.

Across these prompts, the author's repeated moves are: a real-world anchor, a list of concrete nouns, palette as dominant plus accents, type described by role or named, 3 to 5 mood adjectives, an explicit "not a <generic category>", and an avoid list. We infer this pattern from the prompts. The workshop never states it as a method.

### 7. Feature-scope reference: `user-insights`

For the glossary's **Feature** scope (inherit an existing visual language), the nested example app shows how the workshop writes "match what exists":

- [user-insights/AGENTS.md](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/user-insights/AGENTS.md) calls itself "a map", names `src/index.css` as the owner of "the dark theme, visual tokens", and says "Keep the interactive globe as the visual focus" and "Do not redesign adjacent components."
- [blossomview-card-builder/SKILL.md](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/user-insights/skills/blossomview-card-builder/SKILL.md) opens with "Build a new card as though its author already knows this codebase. Reuse the dashboard's actual components, data, formatting, and visual language." Its "Match BlossomView" section lists the exact CSS classes and custom properties to reuse (`--primary`, `--mint`, `--muted-foreground`, `--border`). In other words, a Feature brief names the existing tokens instead of inventing new ones.

### 8. Format takeaways for our skill

- The workshop skills are very short (about 20 to 35 lines), use only `name` and `description` frontmatter, and keep UI metadata in `agents/openai.yaml` under `interface` (`display_name`, `short_description`, `default_prompt`) ([design-ui-with-restraint/agents/openai.yaml](https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/design-ui-with-restraint/agents/openai.yaml)). This repo's convention adds `policy.allow_implicit_invocation` for user-invoked skills ([.agents/invocation.md](../.agents/invocation.md)), which the workshop files do not use.
- Both skills end with concrete before and after examples instead of abstract rules. The copy skill's three-column Avoid table is the most reusable structure.

## Could not verify

- **Browser testing skill**: step 04 on the site says to use "the provided skills for frontend building, practical copy, and browser testing" ([building-with-sites](https://katia-agentic-frontend-workshop.openai.chatgpt.site/building-with-sites)). The repo ships only the two skills above, plus `blossomview-card-builder` inside `user-insights/`. The browser testing piece is probably a Codex plugin or built-in skill, but no source here confirms that.
- **How step 01 becomes step 02 in the live session**: the site shows only the finished prompt. No skill, script or recording in the repo shows how the dictated idea was turned into the specific Visual direction paragraphs. That transformation is undocumented.
- **Moodboard content**: `assets/mission-control-moodboard.png` exists in the tree, but I did not inspect the image.
- **Copies elsewhere**: `gh search code design-ui-with-restraint` also finds copies in `mlaurel/openai-dev-workshop`, `Susie-D/fem-ai-site-example`, `Sheng-wei-Tsai/agentic-frontend-dev-with-codex`, `PIugai/landing-page`, and `.claude/skills/` copies in `somecallmejosh/*`. I did not diff them against the original. They look like participant copies, not primary sources.
- Repo and commit dates are in 2026 (created 2026-08-10, last push 2026-08-28), as reported by the GitHub API.
