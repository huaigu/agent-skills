# Agent Skills Repo

This repository collects reusable agent skills. Each skill lives in its own
folder and is defined by a `SKILL.md` file with instructions, references, and
optional scripts.

## Structure

```
skills/
  <vendor-or-domain>/
    <skill-name>/
      SKILL.md
      references/
      scripts/
```

## Add a New Skill

1) Create a new folder under `skills/<vendor-or-domain>/<skill-name>/`.
2) Add a `SKILL.md` with clear trigger rules, workflow, and expected outputs.
3) Put supporting docs in `references/` and automation in `scripts/`.

## Conventions

- Keep skill names short and descriptive (kebab-case).
- Prefer small, focused skills over monoliths.
- Document any required tools or credentials in `SKILL.md`.

## Contents

Current skills live under `skills/`. More will be added over time.
