# Generic wording and visual cliché catalogue

Research for [issue #2](https://github.com/sel-hamr/skills/issues/2) on the [Visual direction skill map](https://github.com/sel-hamr/skills/issues/1). Vocabulary follows `skills/in-progress/visual-direction/GLOSSARY.md`.

## Answer

A brief reads as generic when its words don't rule anything out. "Modern", "clean", "sleek", "beautiful", "cinematic", "premium" and "bold" fit any subject, so the model falls back on what it would have made anyway. Anthropic calls this **distributional convergence**: without direction the model samples "safe design choices" from "the high-probability center" of web training data ([Anthropic blog][ABL]). A page reads as generic when it shows that center. The current center, as described by the people who write model prompts and lint for these patterns, looks like this:

- **Palette:** purple or indigo gradients on white; a near-black ground with one neon or acid accent and glows; warm cream with a terracotta accent; gradient washes and gradient text.
- **Type:** Inter, Roboto, Arial and system stacks, plus a second wave (Space Grotesk, Fraunces, Geist, Plus Jakarta Sans, Instrument, Playfair, Cormorant); an italic serif hero; tracked all-caps eyebrows and pill chips; mono labels used as a "technical" costume.
- **Surfaces:** glassmorphism and blur used as decoration; identical rounded cards with the same soft grey shadow; hairline border plus wide shadow; decorative grid or stripe backgrounds; glossy surfaces.
- **Imagery:** generic stock photos and clip art; illustrations assembled from SVG primitives; CSS blob masks; Corporate Memphis people; floating planets and unexplained objects; icon tiles above every heading.
- **Composition:** bento or card grids by default; a centred headline over a row of equal cards; the hero-metric template; 01 / 02 / 03 section numbers; redundant labels.
- **Motion:** fade-and-slide-up on every section, hover effects on every card, bounce easing.

The fix is the same in every source: **swap the adjective for nouns from the subject's own world.** Name the materials, the light, the type's character, the photography subject, and what to avoid. The workshop's Fern & Clay brief does this. "Warm, editorial and spacious" is followed by "fogged greenhouse glass, weathered brick, aged timber, linen, terracotta pots and small brass details" ([workshop][W]). OpenAI's Sora guide does the same thing for imagery: swap "a beautiful street at night" for "wet asphalt, zebra crosswalk, neon signs reflecting in puddles" ([Sora 2 guide][OSORA]).

Every source also says that **a cliché is a default, not a ban.** If the brief chooses a pattern for a reason, the pattern stays: "the brief's own words always win" ([Anthropic frontend-design][A26]). The workshop itself asks for a "playful bento composition" for Mission Control ([workshop][W]). So Improve Mode should flag a pattern only when nothing in the brief earns it.

The catalogue is below, grouped by Visual Direction section. Each entry has a detection cue and a replacement.

## How Improve Mode should use this

Three rules carry over from the sources. The catalogue entries depend on them.

1. **Flag unearned defaults, not patterns.** Anthropic lists five clusters and then says: "All traits are legitimate for some briefs, but they are defaults rather than choices" ([A26]). Impeccable splits its list into "category defaults, not bans" that "the brief can earn", plus a few hard bans ([Impeccable craft-floor][IMPCRAFT]). Codex's frontend prompt makes an exception for existing design systems: "preserve the established patterns, structure, and visual language" ([Codex prompt][OCX]). That matches the glossary's **Feature** scope: a Feature inherits its visual language, so Improve Mode must not flag inherited patterns as clichés.
2. **Apply the guessability test.** "If someone could guess your aesthetic from the category alone, or from category-plus-avoidance, rework until neither answer is obvious" ([Impeccable new-work][IMPNEW]). Anthropic's version: run the plan against a similar prompt and see if you end up in the same place ([A26]).
3. **Replace with nouns from the subject.** "The subject's industry, subject matter, materials, and vernacular are where distinctive visual choices come from" ([A26]). "Verbs and nouns that point to visible results will always give you a clearer, more consistent output" ([OSORA]). The workshop step lists the slots to fill: "materials, typography, color, photography, and patterns to avoid" ([W]).

Detection heuristic (my synthesis, not taken from any one source): flag an adjective in a brief when no concrete noun anchors it. The workshop brief uses "elegant" and "polished" safely because they sit next to nouns ("an elegant serif typeface", next to a named material list) ([W]). "An elegant, polished design" would be flagged.

## Part A: Generic wording in briefs

Each row is something Improve Mode can find in a user's brief or prompt. "Ask or replace with" is the sharpening move.

| Word or phrase | Why it is generic | Ask or replace with | Source |
| --- | --- | --- | --- |
| modern | Fits every subject, and "modern" is the default the workshop brief explicitly rejects ("not a generic lifestyle brand or modern dashboard"). Impeccable flags "built for the modern" as a buzzword. | Name the period and material the subject actually borrows from (e.g. "old London winter garden", "Art Deco fans"). | [W], [WY1], [IMPBUZZ] |
| clean, sleek, minimal, simple | Describes the safe center itself: "Safe design choices, those that work universally and offend no one". No source names these exact words. See Unverified. | Say what is removed and what carries the page instead: "one serif headline, no cards, wide margins of plain stock". Anthropic: minimal directions "need precision in spacing, type, and detail". | [ABL], [A26JUN] |
| beautiful, stunning, gorgeous | Called out as a "vague cue" by OpenAI. Wikipedia lists "stunning natural beauty" style puffery as an AI writing tell. | Visible nouns: "wet asphalt, zebra crosswalk, neon sign reflection". | [OSORA], [WPAI] |
| cinematic | OpenAI's weak-prompt example. | Lens, framing and light: "wide shot, low angle, shallow depth of field, warm backlight with soft rim". | [OSORA] |
| brightly lit, warm lighting (alone) | OpenAI's weak lighting example. | Name light sources and 3 to 5 palette anchors: "soft window light with warm lamp fill, cool rim from hallway; amber, cream, walnut brown". | [OSORA] |
| 8K, ultra-detailed, high quality | OpenAI: camera and composition terms "steer realism more reliably than generic 8K/ultra-detailed". | Lens, aperture feel, light, real texture ("pores, wrinkles, fabric wear, imperfections"). | [OIG15], [OIG] |
| vibrant, rich, showcase, nestled, in the heart of, renowned | Wikipedia's "words to watch" for promotional AI writing. | A colour or object the reader could point at. | [WPAI] |
| cutting-edge, next-generation, world-class, enterprise-grade, best-in-class, seamless, revolutionize, game-changer, future-proof | Impeccable lints these as `marketing-buzzword`: "Pick a specific verb and noun that says what the product literally does." | What the product does, in its own nouns. | [IMPBUZZ], [IMPANTI] |
| bold, unique, distinctive, eye-catching, surprising | Asks for distinctiveness without saying what it is. Anthropic now asks for "the single unique element this page will be remembered by" (2026-06 version) and "Spend your boldness in one place". | Name the one signature element and keep everything else quiet. | [A26], [A26JUN] |
| warm, tasteful, editorial (alone) | Impeccable: warm cream became "the default 'tasteful' AI surface". Anthropic lists "editorial" broadsheet hairlines as a cluster. Fine when anchored, as in the workshop. | Follow with materials, as the workshop does. | [IMPANTI], [A26], [W] |
| dark mode, light mode (picked by category) | Codex: "No purple bias or dark mode bias." Impeccable: "Dark or light is never a default". | One sentence of physical scene: who uses it, where, under what light. | [OCX], [IMPNEW] |
| "AI slop", "generic", "not boring" | Names the failure but leaves the axis open, and the model fills it with the next default (see Freshness). | Run the brief through Part B and write a concrete Avoid List. | [ACB], [A26] |

## Part B: Visual clichés

Columns: the **pattern**, the **cue** in a brief or on a running page, the **replacement** move, and the **sources**. "Earned when" says when the pattern is a legitimate choice.

### Palette

| Pattern | Cue | Replace with | Earned when | Sources |
| --- | --- | --- | --- | --- |
| Purple, violet or indigo gradient on white | "purple gradient", "indigo accent", "gradient hero"; page has violet-to-blue washes | A palette named after the subject's materials, e.g. "deep greens with muted terracotta, cream and brass accents". Anthropic: "Dominant colors with sharp accents outperform timid, evenly-distributed palettes." | The brief or an existing brand chooses the hue ("the brief's own words always win"). | [ABL], [ACB], [A25], [AWA], [OCX], [IMPANTI], [W] |
| Near-black ground with one neon, acid-green, vermilion or cyan accent, plus glows | "dark, techy", "neon accent"; zero-offset coloured box-shadows, radial halo behind the hero | A ground and accent taken from the subject's real light conditions. Impeccable: "neutral elevation shadows and subtle, purposeful lighting". | Night-use or terminal tools whose physical scene really is dark. | [A26], [IMPANTI], [IMPNEW] |
| Warm cream ground plus high-contrast serif plus terracotta or clay accent | "warm, cosy, artisanal" with no materials; page sits on a near-#F4F1EA background | The subject's full material range. Impeccable: "cream paper is the smallest corner of that world". | The brief pins it to real materials. **Note:** Fern & Clay is close to this cluster ([W]). | [A26], [IMPANTI], [IMPNEW] |
| Gradient washes as decoration, gradient text | "gradient background", "gradient headline" | Solid colour fields that "own whole regions"; emphasis by weight or size. | Never mentioned as earned for text. | [A26], [IMPANTI], [IMPCRAFT], [IMPNEW] |
| Timid, evenly distributed palette | Five colours used equally; "neutral palette with a pop of colour" | Pick a colour strategy first (Restrained, Committed, Full palette, Drenched), then the colours. | Restrained suits screens people operate or read. | [ACB], [IMPNEW] |
| Bright colours, glossy finish | "vibrant", "bright and fun" for a subject that is neither | Muted, material-derived colour. The workshop Avoid List: "bright colours, glossy surfaces, excessive decoration and clutter". | The subject is bright (Impeccable: book cloth and jackets "span the whole saturated spectrum"). | [W], [IMPNEW] |

### Typography

| Pattern | Cue | Replace with | Earned when | Sources |
| --- | --- | --- | --- | --- |
| Inter, Roboto, Arial, Open Sans, Lato, Montserrat, Helvetica, system stack | Brief names no type, or names one of these | Describe the type's character and role from the subject, e.g. "an elegant serif paired with simple, readable supporting typography". | Product UI. Impeccable: "Operate and Read surfaces are well served by system stacks and workhorse UI faces". OpenAI's GPT-5 frontend cookbook recommends Inter, Geist and Manrope. | [A25], [ACB], [OCX], [IMPFONTS], [IMPNEW], [OFE], [W] |
| Second-wave defaults: Space Grotesk, Fraunces, Geist, Plus Jakarta Sans, Instrument Sans or Serif, Mona Sans, Recoleta, Playfair Display, Cormorant, Lora, Crimson, Newsreader, Syne, Space Mono, IBM Plex, DM Sans or Serif, Outfit | Brief names one of these as if it were distinctive | Same as above. Impeccable: naming one "requires a reason no other face could satisfy, and a subject association is never that reason". | A reason specific to the brief. | [ACB], [IMPFONTS], [IMPANTI], [IMPNEW] |
| Oversized italic serif hero headline; one word in a headline set in italic, bold or colour | "italic serif headline", "highlight a key word" | Set roman, or use the type itself as the design ("use the type treatment itself as an active part of the design"). | Editorial or magazine register (Impeccable: "judge by context"). | [A26], [IMPANTI] |
| Tracked all-caps eyebrow, kicker or pill chip above headings | "small label above each section", "badge above hero" | Let the heading carry itself, or fold the context into it. | Impeccable bans kickers outright. Anthropic calls them "template chrome". | [A26], [IMPCRAFT], [IMPANTI], [WC] |
| Monospace for small labels as a "technical" costume; meta strings joined with middle dots; an arrow appended to links and buttons; a word, a spaced em dash, then a fragment | "techy mono details", "A · B · C" metadata | Mono only for code, data or measurement; plain link text. | Real code or data. | [A26], [IMPCRAFT] |
| Flat type hierarchy | Heading and body sizes barely differ | One clear size step. Visual Direction describes the contrast in words, without px values. | | [IMPANTI] |

### Materials and surfaces

| Pattern | Cue | Replace with | Earned when | Sources |
| --- | --- | --- | --- | --- |
| Glassmorphism: frosted translucent panels with background blur | "glass cards", "frosted UI", "glassmorphic" | A physical material from the subject (the workshop's "fogged greenhouse glass" is glass as a *material*, not as UI chrome), or opaque surfaces. | NN/g: "best when utilized sparingly to create an illusion of depth", as in Apple and Microsoft system materials. Text contrast over busy backgrounds is its main accessibility risk. | [NNG], [IMPCRAFT], [WY1], [W] |
| Identical rounded cards, one radius everywhere, the same soft grey shadow on each | "card-based layout", "rounded corners", "soft shadows" | Structure from content: spacing, type, dividers. One elevation per element: "border or shadow". | One floating panel. | [A26], [AWA], [IMPANTI], [IMPCRAFT], [WR] |
| Nested cards; hairline border under a wide diffuse shadow across a row; coloured bar down one side of a rounded card | Page inspection | Flatten. Pick an edge or an elevation. Full border, tint or leading label instead of the side stripe. | Never for nested cards. | [IMPANTI], [IMPCRAFT] |
| Decorative grid-line or stripe backgrounds; radial spotlight glows | "subtle grid background", "glow behind hero" | Surfaces "textured only from the subject's world". | There is a real canvas, map, blueprint or measuring tool under it. | [IMPANTI], [IMPCRAFT] |
| Broadsheet hairlines, zero radius, dense newspaper columns | "editorial newspaper look" with no newspaper subject | | A real publication. | [A26], [IMPNEW] |
| Hard offset shadows, black boxes, heavy condensed display | "neobrutalist" by default | | A really neobrutalist world. Impeccable now treats this as a review prompt, not a slop flag. | [IMPANTI], [IMPNEW] |

### Imagery

| Pattern | Cue | Replace with | Earned when | Sources |
| --- | --- | --- | --- | --- |
| Generic stock photography, clip art | "stock photos of happy people", "hero image" | A shot list from the subject: "the greenhouse interior, plant benches, a potting workshop and the shopfront", in realistic editorial photography. Search "for the subject's physical object rather than the category". | | [W], [OIG], [IMPNEW] |
| Studio-polished, staged imagery | "high-end", "professional photos" | Photography language plus real texture. OpenAI: "Avoid words that imply studio polish or staging". | Product packshots. | [OIG], [OIG15] |
| Abstract 3D blobs, gradient meshes, CSS blob masks, illustrations built from SVG primitives | "abstract 3D shapes", "blob background", "fluid gradient" | Impeccable: "Real illustration or none". A cut-out asset or photograph instead of a clip-path blob. | Crisp geometric diagrams and shaders stay allowed. See Unverified: no source names "3D blobs" exactly. | [IMPANTI], [IMPCRAFT] |
| Corporate Memphis: flat people with elastic limbs and purple or blue skin | "friendly flat illustrations of people" | Photography of the real people and place, or commissioned illustration in a stated style. | Critics call the style lazy and oversaturated, and it is now "used as a form of parody". (Wikipedia, secondary.) | [WPCM] |
| Generic floating planets, unexplained objects, arbitrary icons, decorative structures that don't belong | Page inspection | Objects that belong to the current subject or scene. | | [WY] |
| Icon tile stacked above every heading; emoji or Unicode glyphs as icons | "feature cards with icons" | Icon beside the heading or inline. One consistent icon library. | | [IMPANTI], [IMPCRAFT] |

### Composition

| Pattern | Cue | Replace with | Earned when | Sources |
| --- | --- | --- | --- | --- |
| Bento grid or card grid by default | "bento layout", "feature grid" with no reason | Workshop restraint skill: "Use cards, navigation, buttons, and other familiar patterns when they suit the content, not by default." | Mission Control's brief chooses a "playful bento composition" from a moodboard and says to use it "as art direction, not as a layout to copy". | [WR], [W], [WM], [A26], [IMPCRAFT] |
| Centred headline, subcopy and button over a row of equal cards; split hero with a badge row; excessive centring | "hero with CTA and three feature cards" | Open with "the most characteristic thing in the subject's world": an image, a live demo, an interactive moment. | | [A26], [IMPPERS], [AWA] |
| Hero-metric template: big number, small label, supporting stats, gradient accent | "stats section", "impact numbers" | Real proof specific to the subject, or nothing. | "only use it if that's truly the best option". | [A26], [IMPCRAFT] |
| Decorative 01 / 02 / 03 numbering | "numbered sections" | Plain headings. | The content really is a sequence (the workshop tutorial asks for "visible step numbers"). | [A26], [WR], [WT], [IMPANTI] |
| Redundant labels and explanatory chrome | Section label above an already-titled card | "Remove `Schedule` above a card already titled `Calendar`." | | [WR], [WM] |
| Marquee, pulsing status dot, fake blinking cursor | Page inspection | Motion tied to real, changing data. | Live data. | [IMPANTI] |

### Motion

| Pattern | Cue | Replace with | Earned when | Sources |
| --- | --- | --- | --- | --- |
| Fade-and-slide-up on every section, hover transitions on every card | "smooth animations", "scroll reveals" | "A single orchestrated moment" plus motion that answers a person's action. | See Freshness: 2025 guidance recommended staggered reveals. | [A26], [IMPCRAFT] |
| Bounce or elastic easing | "playful bouncy animations" | Smooth deceleration. | | [IMPANTI] |

## Part C: Copy tells that make a page read as generic

The Visual Direction covers looks, not copy. But a Prompt Paragraph drives a build that also writes copy, and Anthropic warns that "Copy can make a design feel as templated as the design itself" ([A26]). So the Avoid List may cite these:

- Forced contrasts, poetic but meaningless claims, clever but unclear headings, artificial parallelism, decorative taglines, dramatic sentence fragments. The workshop's `write-practical-copy` skill pairs each with a plain replacement, e.g. "The shape of the day" becomes "Agenda" ([WC]).
- Aphoristic cadence ("Not a feature. A platform.") repeated across sections, and "theater" framing ([IMPANTI]).
- Marketing buzzwords (Part A) and Wikipedia's AI vocabulary list ([IMPBUZZ], [WPAI]).

## Freshness: the catalogue goes stale

The sources show the defaults moving. Escaping one default produces the next:

- In 2025 Anthropic's cookbook recommended **Fraunces, Playfair Display, Space Grotesk, IBM Plex** and **Newsreader** as distinctive picks ([ACB]). The 2025 skill recommended "gradient meshes, noise textures, ... grain overlays" and "staggered reveals" ([A25]). Codex still says "use gradients, shapes, or subtle patterns to build atmosphere" ([OCX]).
- By 2026 those same faces are on Impeccable's overused lists. Its detector list includes Fraunces and Space Grotesk under a comment calling them "the Anthropic-skill / Vercel / GitHub default wave" ([IMPFONTS]), and its new-work reference adds Playfair Display, Newsreader and IBM Plex as "training-data defaults" ([IMPNEW]). It also bans `feTurbulence` grain and decorative stripes ([IMPCRAFT]). Anthropic's own 2026 skill lists cream-plus-serif-plus-terracotta as cluster one, and notes that terracotta near #D97757 is "Anthropic's own Claude-interaction accent" ([A26]). It also says per-section fade-ups "read as AI-generated" ([A26]).

So the skill should store the catalogue as a **dated reference file** that someone re-checks over time. It should also lean on the method (guessability test, nouns from the subject, earned-when) more than on the list. A list on its own teaches the model the next default.

## Implications for the spec (suggestions, not decisions)

- **Entry shape.** Each catalogue entry could carry: id, Visual Direction section, brief cue, page cue, why, replacement move, earned-when, sources. That serves both Improve Mode (detect) and the Avoid List (draw from).
- **No tokens.** The map rules out hex and px. Replacements above are phrased as materials, light, character and subject, which fits. Where sources give hex values (Anthropic's #F4F1EA, #D97757), the skill should name the colour in words.
- **Improve Mode on Fern & Clay.** The workshop brief sits close to Anthropic's cluster one. A strict detector would flag it. The earned-when rule plus its concrete materials is what clears it. This makes a good eval case.
- **Feature scope.** Inherited patterns are exempt ([OCX] exception; Impeccable's "Refinement preserves" in [IMPSKILL]).

## Unverified or weakly sourced

- **"clean", "sleek", "minimal", "premium", "elegant" as generic.** No primary source I found names these exact words as tells. The claim rests on Anthropic's distributional-convergence explanation ([ABL]), the workshop's use of "modern" as a negative ([W]), and OpenAI's vague-cue examples ([OSORA]). Treat that row as my inference.
- **"Stock 3D blobs."** No primary source names this pattern. The closest are Impeccable's `shape-assembled-illustration` and `organic-clip-path` rules, and "Real illustration or none" ([IMPANTI], [IMPCRAFT]).
- **Tailwind's `bg-indigo-500` as the origin of indigo AI UIs.** This is a widely repeated story attributed to Adam Wathan. I could not fetch the original post (X is not curl-readable, and web search engines blocked automated queries), so it is excluded from the catalogue.
- **Evidence quality.** Anthropic's and OpenAI's statements come from their own prompting experience. Neither publishes a measured study. Impeccable is a third-party open-source project by Paul Bakaus, primary for its own rules, but its "tells" are asserted rather than measured. Corporate Memphis is cited from Wikipedia, which is secondary.
- **No general web search.** DuckDuckGo, Bing and Mojeek blocked or degraded automated queries. Sources were found through the GitHub API and direct fetches of known URLs. So design-writing sources outside GitHub (for example articles on "clean and modern" in client briefs) are under-represented.
- **Moving files.** Links are pinned to commits where possible. The workshop page and the Anthropic blog are live pages and may change.

## Sources

[W]: https://katia-agentic-frontend-workshop.openai.chatgpt.site/building-with-sites
[WR]: https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/design-ui-with-restraint/SKILL.md
[WC]: https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/.agents/skills/write-practical-copy/SKILL.md
[WM]: https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/mission-control.txt
[WT]: https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/user-insights-tutorial-page.txt
[WY1]: https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/year-in-a-day-01-experience.txt
[WY]: https://github.com/katia-openai/master-dev-workshop/blob/c7eddfb9d4a4e763665b1dfdf3983d34c115bd72/prompts/year-in-a-day-03-polish-goal.txt
[A26]: https://github.com/anthropics/skills/blob/41bbe19d1a1a7eaab5e7bb9050a417e5c6cffc8f/skills/frontend-design/SKILL.md
[A26JUN]: https://github.com/anthropics/skills/blob/2235be7c60b551f5de82ade908fd3816455afcda/skills/frontend-design/SKILL.md
[A25]: https://github.com/anthropics/skills/blob/00756142ab04c82a447693cf373c4e0c554d1005/skills/frontend-design/SKILL.md
[AWA]: https://github.com/anthropics/skills/blob/c82f95bc9d46711013adb11f692bcd915f559ce0/skills/web-artifacts-builder/SKILL.md
[ACB]: https://github.com/anthropics/claude-cookbooks/blob/5484c267fba9131143ec5490643ad424faba18b4/coding/prompting_for_frontend_aesthetics.ipynb
[ABL]: https://www.claude.com/blog/improving-frontend-design-through-skills
[OCX]: https://github.com/openai/codex/blob/5c2825613804b61f67e5833f94760f87b65fee41/codex-rs/core/gpt-5.2-codex_prompt.md
[OFE]: https://github.com/openai/openai-cookbook/blob/70ddb44b10ae224e8ae03e4c8a046c41957a7462/examples/gpt-5/gpt-5_frontend.ipynb
[OIG]: https://github.com/openai/openai-cookbook/blob/70ddb44b10ae224e8ae03e4c8a046c41957a7462/examples/multimodal/image-gen-models-prompting-guide.ipynb
[OIG15]: https://github.com/openai/openai-cookbook/blob/70ddb44b10ae224e8ae03e4c8a046c41957a7462/examples/multimodal/image-gen-1.5-prompting_guide.ipynb
[OSORA]: https://github.com/openai/openai-cookbook/blob/70ddb44b10ae224e8ae03e4c8a046c41957a7462/examples/sora/sora2_prompting_guide.ipynb
[IMPANTI]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/crates/live/assets/antipatterns.json
[IMPCRAFT]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/.agents/skills/impeccable/reference/craft-floor.md
[IMPNEW]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/.agents/skills/impeccable/reference/new-work.md
[IMPPERS]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/.agents/skills/impeccable/reference/mode-persuade.md
[IMPSKILL]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/.agents/skills/impeccable/SKILL.md
[IMPFONTS]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/crates/foundation/src/constants.rs
[IMPBUZZ]: https://github.com/pbakaus/impeccable/blob/a5e851836e762f73cd00282c20e4311ac059303f/crates/detect/src/regex_matchers.rs
[NNG]: https://www.nngroup.com/articles/glassmorphism/
[WPCM]: https://en.wikipedia.org/wiki/Corporate_Memphis
[WPAI]: https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing

- Workshop page, step "Add visual specificity" and the Fern & Clay and Mission Control prompts: [W]
- Workshop repo skills and prompts: [WR], [WC], [WM], [WT], [WY1], [WY]
- Anthropic `frontend-design` skill, 2026-09 ([A26]), 2026-06 ([A26JUN]) and 2025-12 ([A25]) versions; `web-artifacts-builder` ([AWA]); cookbook "Prompting for frontend aesthetics" ([ACB]); blog "Improving frontend design through Skills", 2025-11-12 ([ABL])
- OpenAI Codex model prompt ([OCX]); OpenAI cookbook: GPT-5 frontend ([OFE]), image generation guides ([OIG], [OIG15]), Sora 2 prompting guide ([OSORA])
- Impeccable (Paul Bakaus): antipattern registry ([IMPANTI]), craft floor ([IMPCRAFT]), new work ([IMPNEW]), Persuade mode ([IMPPERS]), overused fonts ([IMPFONTS]), buzzword list ([IMPBUZZ])
- Nielsen Norman Group, "Glassmorphism" ([NNG])
- Wikipedia, "Corporate Memphis" ([WPCM]) and "Signs of AI writing" ([WPAI])
