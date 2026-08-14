# BHD Content Engine

Reusable Vietnam-first content strategy and production skill for Codex-style
agents and other compatible agent runtimes.

`bhd-content-engine` turns a brief into a strategy-led, channel-ready content
output. It helps an agent decide what to say, who it is for, where it belongs,
what proof is allowed, what CTA fits, and how to QA the result before use.

## What problem it solves

- vague briefs that produce generic copy;
- repeated ideas without a content system;
- mismatch between audience, journey stage, format, and CTA;
- unsupported testimonials, statistics, or superiority claims;
- rewriting the same insight for multiple channels;
- content production without a measurable experiment loop.

The skill does not replace project data access, brand configuration, platform
publishing, permissions, credits, or legal review.

## Package structure

```text
.
├── README.md
└── bhd-content-engine/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        ├── content-concepts.md
        ├── journey-and-formats.md
        ├── quality-and-compliance.md
        └── trust-proof.md
```

## Install

Copy the `bhd-content-engine/` directory into the skills directory used by
your agent runtime. For Codex, the installed package should be discoverable as
a skill named `bhd-content-engine`.

Example with a local clone:

```powershell
git clone https://github.com/hinewthings/bhd-content-engine-v1.git
Copy-Item -Recurse .\bhd-content-engine\* $env:CODEX_HOME\skills\bhd-content-engine\
```

If `CODEX_HOME` is not set, use the runtime's configured skills directory.
Do not copy only `README.md`; `SKILL.md` and the referenced files are required.

## Use

Invoke the skill explicitly:

```text
Use $bhd-content-engine to create a 30-second TikTok script for [audience]
about [topic]. The goal is [goal], the CTA is [CTA], and the available proof
is [proof].
```

For a complete brief without follow-up questions:

```text
bhd auto: build a 7-day content plan for [audience], [offer], [platform],
[journey stage], and [primary metric]. Clearly label assumptions and missing proof.
```

For auditing:

```text
Use $bhd-content-engine to audit this post for audience fit, journey stage,
proof, claim risk, CTA, platform fit, and rewrite priorities: [paste content]
```

## Recommended brief

Provide as much of this as possible:

```text
Market/locale:
Audience:
Customer job or pain:
Journey stage:
Content goal:
Product/offer/topic:
Platform and distribution:
Format and length:
Available proof:
Forbidden claims:
Primary CTA:
Success metric:
Brand voice:
```

The skill can infer missing fields in `bhd auto` mode, but it must label
assumptions and must not invent evidence.

## Default response

Unless copy-only output is requested, expect:

1. a compact strategy header;
2. the selected audience, journey stage, angle, format, proof, objection, and CTA;
3. the requested content draft;
4. evidence and assumption notes;
5. QA flags and an experiment suggestion where useful.

For copy-ready content, the agent should provide a separate block containing
only the final usable copy.

## Design principles

- Vietnam-first, with locale and audience context made explicit.
- Evidence-aware: no fabricated numbers, testimonials, sources, or credentials.
- Journey-aware: content intensity and CTA follow the audience's current need.
- Format-aware: HRRA is for short-form video; other formats use their own structure.
- Project-neutral: project facts and brand rules come from the active project.
- Progressive disclosure: detailed taxonomies and QA rules live in references.
- Draft-first: the skill recommends and drafts; publishing requires project controls.

## Updating the skill

Keep stable workflow rules in `bhd-content-engine/SKILL.md`. Put detailed,
conditional knowledge in `references/`. After changes:

```powershell
python <skill-creator-path>\scripts\quick_validate.py .\bhd-content-engine
git diff --check
```

Review the output on at least one strategy task, one short-form script task,
one audit task, and one claim-sensitive task before releasing a new version.

## License

No license has been declared yet. Add a license before distributing the skill
outside the owning organization.
