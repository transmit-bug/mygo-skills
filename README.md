# MyGo Skills

Agent skills for building and maintaining apps with [github.com/egoist/mygo](https://github.com/egoist/mygo) — a Go framework for native desktop UI and webview frontends.

Published on [skills.sh](https://www.skills.sh); install with the [skills CLI](https://github.com/vercel-labs/skills):

```bash
npx skills add transmit-bug/mygo-skills --skill '*'
```

Install the whole set. The skills reference each other by relative path, and the CLI does not yet resolve those references for a selective install ([#860](https://github.com/vercel-labs/skills/issues/860)): `--skill mygo-components` alone leaves its `../mygo-usage` version protocol and other pointers dead. Same-source dependencies ([#2545](https://github.com/vercel-labs/skills/pull/2545)) will let the set declare them; until then, selective install is unsupported.

[![skills.sh](https://skills.sh/b/transmit-bug/mygo-skills)](https://skills.sh/b/transmit-bug/mygo-skills)

## Skills

| Skill | Covers |
|---|---|
| [`mygo-usage`](skills/mygo-usage/SKILL.md) | How a MyGo app fits together — windows, view functions, state, threads — and how to build and verify a change, including headless `ui.NewTester` tests |
| [`mygo-components`](skills/mygo-components/SKILL.md) | Widget selection: reconciling every UI need against the official MyGo inventory before hand-rolling layout, plus layout, feedback and theming conventions; third-party component libraries live in [`references/community.md`](skills/mygo-components/references/community.md) |
| [`mygo-desktop`](skills/mygo-desktop/SKILL.md) | Services outside the window: dialogs, notifications, clipboard, shell, displays, theme, power, network, secrets, file watching, global shortcuts, menus, tray, document-based apps, launcher apps, lifecycle beyond `Run` — and shipping the app: signing, notarization, installers, releases |
| [`mygo-web`](skills/mygo-web/SKILL.md) | Web frontends: page loading and trust model, bound services, channels and typed events, and the generated TypeScript client |
| [`mygo-plugins`](skills/mygo-plugins/SKILL.md) | The official plugins: `fetch`, `websocket`, `sqlite` and `watch` for pages, the all-Go packages for native UI — updater, terminal, glass, game, loading, SF Symbols, permissionflow, render, automation — each with the rule that bites, and writing a plugin |
| [`mygo-motion`](skills/mygo-motion/SKILL.md) | Motion: reconcile against built-in transitions, the timing table, values/poses/keyframes/timelines/gestures, less-motion and clock-driven animation testing |
| [`mygo-drawing`](skills/mygo-drawing/SKILL.md) | Custom painting: the draw-only rule and Painter, the four tiers, canvases, pan/zoom, shaders, shaped text, frame cost |
| [`mygo-mobile`](skills/mygo-mobile/SKILL.md) | Phones and tablets: the dev loop, store builds and publishing, how apps behave on phones, the system's tabs and stacks, fingers and the phone widget kit, device APIs and plugins, native code in Swift and Kotlin |

The skills reference each other by relative path (`../mygo-components/SKILL.md`); the sibling layout under `skills/` keeps those links working wherever the CLI copies the set.

Every skill names the MyGo release it was written against in its frontmatter (`metadata.mygo`); each that points at MyGo's own docs resolves them at the version an app actually compiles (`go list -m -f '{{.Dir}}'`), so its guidance tracks the module rather than the website. Where a project also carries the skills the CLI installs (`.agents/skills/mygo-maintenance`), that copy upgrades with the module and wins where the two overlap.

## Structure

```
skills/
├── mygo-usage/
├── mygo-components/
├── mygo-desktop/
├── mygo-web/
├── mygo-plugins/
├── mygo-motion/
├── mygo-drawing/
└── mygo-mobile/
```

Each skill is a directory with a `SKILL.md` (frontmatter `name` + `description`) — the standard [agent skills](https://agentskills.io) format. The `skills/` layout is auto-discovered by the CLI; no configuration needed.

## As a pack

On [skills.sh](https://www.skills.sh), add this repository to a [pack](https://www.skills.sh/docs/packs) to share the whole set with one install command:

```bash
npx skills add https://skills.sh/p/<pack-id>
```
