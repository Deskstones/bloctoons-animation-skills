# BlocToons Animation Skills

A model-agnostic collection of agent skills for directing professional-quality animation. The aim is to teach an AI agent **how to make intentional creative decisions**, not merely how to describe a pretty frame.

Use the library for original 2D animation, anime-inspired work, western cartoons, 3D and hybrid productions, short comedy, cinematic action, educational content and long-form series.

## Quick start for an AI agent

1. Read [AGENTS.md](AGENTS.md) before planning any production.
2. Select the appropriate skills from the [skill index](skills/README.md); read each selected `SKILL.md` in full.
3. Establish the brief, visual style, story beats and character/environment continuity.
4. Produce a storyboard, shot list and generation-ready direction using the [templates](templates/README.md).
5. Inspect generated output against the quality rubric, revise only the defective shots, and verify the complete edit.

Example instruction to an agent:

> Read https://github.com/Deskstones/bloctoons-animation-skills beginning with AGENTS.md. Apply the relevant skills to my animation brief. Produce an intentional shot plan, with shot-specific camera, movement, acting, timing, sound and continuity. Do not generate footage before my approval if I have requested an approval gate.

Access and automatic skill discovery depend on your agent's integration. A URL alone does not guarantee that it reads nested files.

## Illustrated style gallery

Explore the [visual animation style comparisons](references/animation-styles/README.md), using one consistent [original reference character](assets/characters/README.md) to isolate style differences. The gallery will grow as new styles are illustrated.

## Repository map

| Path | Purpose |
| --- | --- |
| [AGENTS.md](AGENTS.md) | Entry point, skill routing, workflow and review gates |
| [skills/](skills/README.md) | 29 modular skills with YAML frontmatter and practical instructions |
| [references/](references/README.md) | Style taxonomy, cinematography, timing, action, movement and editing terminology |
| [templates/](templates/README.md) | Reusable production briefs, visual bibles, storyboards, shot lists and review forms |
| [examples/](examples/README.md) | Original worked examples of cinematic direction |
| [adapters/](adapters/README.md) | Translate shared shot specifications into generator-specific inputs without locking into a provider |

## Principles

- Story intent drives cinematography; no random movement, effects or cuts.
- Control silhouettes, posing, arcs, weight, timing, reactions and follow-through.
- Separate frame design, performance, camera, effects, sound and editorial decisions.
- Establish geography and preserve screen direction, identity, objects, costume and lighting.
- Use anticipation, action, consequence and recovery to make movement meaningful.
- Prefer targeted corrections over whole-scene regeneration.
- Preserve original creative identity and use only authorized references and assets.
- Quality is not the same as visual polish, high frame rate or effects density.

## Scope and status

This is an initial, extensible direction library. It is not a video generator, rendering engine, official studio guide, or guaranteed way to achieve a particular output. Examples are original text-based exercises; a generator's actual capabilities and adherence must be verified. Named productions in the style guide are illustrative references, not requests to reproduce their assets.

## Contributing

Propose a new technique with a clear definition, when to use it, when not to use it, an original example, likely failure modes, and a practical acceptance check. Prefer concise, self-contained skills and move extended explanations into references. Keep the skill index current and use lowercase hyphenated directory names. Do not commit private production assets, credentials, proprietary scripts, or unlicensed media.

## License

No license has been selected yet. Public visibility alone does not grant reuse rights.
