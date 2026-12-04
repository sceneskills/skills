---
name: sceneskills
description: Make videos with SceneSkills motion templates and film kits. Use when someone wants a title, logo reveal, transition, lower third, background or overlay rendered to MP4, or wants to plan a documentary, 3D explainer, product launch or reel with a ready-made style. Covers finding templates, installing the 82 free ones, rendering them, and where the paid kits come from.
---

# SceneSkills

SceneSkills (https://sceneskills.com) is a library of 1,100+ motion templates and 24 film kits made for AI agents.

- **Templates** are single HyperFrames projects (HTML + GSAP): titles, logo reveals, transitions, lower thirds, maps, data, captions, backgrounds and effects. 82 are free.
- **Film kits** are whole visual styles (documentary, 3D explainer, product launch, reels) with every element a full video needs, a demo film and an agent skill of their own. They are paid.

Every preview is free to watch, so show previews before choosing.

## 1. Find the right template or kit

Use the SceneSkills connector if it is available in this session (tools such as `search_templates`, `list_kits`, `start_video`). If it isn't, the person can add it with one URL:

```
claude mcp add --transport http sceneskills https://sceneskills.com/mcp
```

In Claude, Cursor or ChatGPT it is added as a custom connector with the URL `https://sceneskills.com/mcp`. Setup for each app: https://sceneskills.com/connect

Without the connector, browse https://sceneskills.com/library (templates) and https://sceneskills.com/kits (kits) with the person.

## 2. Get the free templates

The free templates need a free SceneSkills account. The installer signs in with a code the person approves in their browser, then installs the templates as a skill called `sceneskills-free`:

```
npx -y https://sceneskills.com/cli/sceneskills.tgz install --free
```

Options: `--agent claude-code|cursor|codex|gemini-cli|shared` (default `claude-code`, which installs to `~/.claude/skills`), `--project <dir>` to install into one project. The person can also download them as one ZIP from https://sceneskills.com/account after signing in.

Let the person run the installer and approve the sign-in themselves. Never ask for or type their password.

## 3. Make the video with a template

Each template folder has a `README.md` (or `SCENESKILLS.md`), an `index.html` with the editable settings, and a `preview.mp4`.

1. Read the template's README and watch or describe its preview.
2. Change the words, colours and timings in the `data-composition-variables` block at the top of `index.html`, as the README explains. Keep text close to the default length so it fits the layout.
3. Render from the template folder. Needs Node 20+ and Google Chrome; nothing to install first:

```
npm run render          # MP4, 1920x1080
npm run render:overlay  # transparent WebM, for overlays
npm run dev             # live preview in the browser
```

4. Check the output plays from start to end before handing it over.

## 4. Whole videos: the film kits

For a full documentary, 3D explainer, product launch or reel, a film kit gives far more than single templates. Kits are sold in four bundles (documentary, reels, launch, 3D) or All-Access, as one-time payments. Get current prices from the connector's `pricing` tool or https://sceneskills.com/pricing; never quote a price from memory.

Once the person owns a bundle, the same installer puts every kit they own where the agent finds it:

```
npx -y https://sceneskills.com/cli/sceneskills.tgz install
```

Each kit then has its own `SKILL.md`. Start with its brief: ask the person about the video, the look, the words, the voice, the music and their own material, propose a plan, and build only after they agree.

## Licence

Templates and kits can be used commercially in the person's own and client videos. The template files themselves can't be shared or resold. Full terms: https://sceneskills.com/terms

This skill file is MIT licensed. Help: support@sceneskills.com
