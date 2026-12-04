# nv-skills

A Claude Code plugin with my skills. Each skill runs as `/nv-skills:<skill>`.

## Install

```
/plugin marketplace add nvictorinn/nv-skills
/plugin install nv-skills@nv-skills
```

Restart the session. Update later with `/plugin marketplace update nv-skills`.

If you installed ux-fix before by cloning it into `~/.claude/skills/ux-fix`, delete that folder, or the skill loads twice.

## Skills

### ux-fix

Audits a screen, flow or whole app for UX problems and fixes them: missing loading/empty/error/success states, bad error messages, form friction, button states, tap targets, accessibility, edge cases, UI copy, UI conventions, too many choices. Ask for a UX audit, say "fix the UX of this screen", or use the command:

```
/nv-skills:ux-fix  (or ... all)            full audit of the current work
/nv-skills:ux-fix src/app/recipe/edit.tsx  full audit of a file or flow
/nv-skills:ux-fix forms                    one topic
/nv-skills:ux-fix checkout errors, a11y    a target and several topics
/nv-skills:ux-fix forms short              condensed report, one line per finding
```

Reports are detailed by default (`long` says it explicitly). After a short report, ask for any finding by its number to get the full explanation.

Every report says which screens were covered and which were not. A whole-app audit first lists every screen, sheet, menu and permission screen, so none is skipped silently. It then checks groups of screens in parallel subagents, plus one for issues that cross screens (midnight, offline, data changed elsewhere), so one run replaces several passes. It costs more tokens than a single-screen audit; to keep it down, the main agent maps shared code once, the subagents run on Sonnet and send back one line per finding.

Findings are ranked by severity and frequency. Every blocker is always shown, then the next findings up to 10, and the rest on request.

Topics: `states`, `loading`, `partial`, `errors`, `empty`, `success`, `forms`, `buttons`, `targets`, `conventions`, `choices`, `complexity`, `copy`, `a11y`, `edge`, `navigation`, `mobile`.

### launch-check

Checks a web or mobile app before it goes online: leaked secrets, login protection, access rules, business rules, input and uploads, AI features, payments, production settings, costs, backups and privacy. 26 checks, each with a verdict backed by evidence (fail, pass, unverified, not applicable). It changes nothing until you ask for fixes, and only tests code and environments you own.

```
/nv-skills:launch-check                  whole app, all groups
/nv-skills:launch-check secrets access   some groups
/nv-skills:launch-check apps/web         one folder
```

Groups: `secrets`, `auth`, `access`, `input`, `production`, `data`. It does not replace a penetration test. For a review of pending changes only, use `/security-review`.

### site-check

Checks a website or landing page before it goes online, for being found and for convincing visitors: titles and descriptions, `robots.txt` and sitemap, share images, calls to action, reviews, FAQ, 404 and thank-you pages, analytics and consent, speed, rights to images and fonts. 25 checks with the same verdicts as launch-check. It changes nothing until you ask, and never invents reviews, case studies or photos.

```
/nv-skills:site-check                 whole public site, all groups
/nv-skills:site-check search trust    some groups
```

Groups: `search`, `trust`, `pages`, `measure`. It covers the basics, not a full SEO audit.

### unslop

Turns an AI-looking interface into a designed one: finds a direction from the product, then fixes spacing, color, icons, copy, type, layout, visuals and motion. It is [unslop](https://heydamir.design/unslop) by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), included here with a few extra signs.

```
/nv-skills:unslop
```

If you also have the original in `~/.claude/skills/unslop`, both appear in the skill list.

## Files

- `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json`: plugin and marketplace manifests.
- `skills/ux-fix/SKILL.md`: method and checklist.
- `skills/ux-fix/references/rules.md`: the rules with numbers and examples (states, loading, errors, forms, buttons, accessibility, edge cases, navigation, mobile, UX laws).
- `skills/ux-fix/references/copy.md`: UI copy rules and templates (buttons, errors, empty states, success, confirmations).
- `skills/ux-fix/references/examples.md`: before/after code for the common fixes.

- `skills/launch-check/SKILL.md`: the pre-launch checks and report format.
- `skills/site-check/SKILL.md`: the search and conversion checks and report format.
- `skills/unslop/`: the unslop skill, its references and its two scripts (they need Playwright, and ffmpeg for video).

A new skill goes in `skills/<name>/SKILL.md`.

## License

MIT, see `LICENSE`, except `skills/unslop/`: unslop by Damir Sokolovsky, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), modified here (a note and a checklist line in `SKILL.md`, and an added section in `references/signs.md`). `skills/ux-fix/references/copy.md` is adapted from the `pm-uxwriting` skills in [pm-claude-skills](https://github.com/mohitagw15856/pm-claude-skills) by Mohit Aggarwal (MIT).
