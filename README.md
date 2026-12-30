![XpliCode — Learn to build, while you build.](assets/xplicode.svg)

**XpliCode** is a skill for AI coding assistants that helps you understand what you’re building and why it works.

You can write a few lines, sketch the logic in pseudocode, or let the assistant write all the code while you learn.

## Quick start

Choose one setup method. If your assistant supports skills, run this from your project folder with Node.js and `npx` installed.

```bash
npx skills add joyboy147/xplicode-agentic-skill
```

Choose your assistant if prompted. Add `-g` to use XpliCode across projects.

For Markdown instructions or a Codex activation rule, use the [Python installer](INSTALL.md#python-installer) instead.

Open a fresh chat and ask for a feature in your project. For a notes app, try this.

> Add offline editing to my notes app.

In Hybrid mode, expect a question about a decision that affects your feature, like what to do when two edits conflict. If XpliCode doesn’t activate, select it in the skill picker or type `$xplicode` where supported.

<details>
<summary>Alternative setup with Python</summary>

Download or clone this repository. With Python 3.9 or newer, run `python3 install.py` from the repository folder. You can also choose a custom Markdown file.

See the [installation guide](INSTALL.md) for file locations, upgrades and troubleshooting.

</details>

## How it works

> **You** — Sync my edits when my phone comes back online.
>
> **Assistant** — Your phone started with version 4. While you were offline, you edited the same note on your laptop. The server now has version 5. What should the phone do?
>
> **You** — If the version on the server has changed, keep both copies so I can choose later.

The assistant uses your rule to write the first part of the feature and checks both cases.

```js
function hasConflict(baseVersion, serverVersion) {
  return baseVersion !== serverVersion;
}
```

With versions 4 and 4, `hasConflict` returns `false`. With 4 and 5, it returns `true`. The app’s save logic still needs to keep both copies.

## Modes

| Mode | How you work together |
| --- | --- |
| **Hybrid** (default) | Try a small part of a feature. The assistant handles routine work and explains what changed. |
| **Learn** | Try a design, function or test yourself. The assistant offers hints and reviews your attempt. |
| **Build** | The assistant implements and tests without pausing for lessons. |

Say **“Let’s code”** to move from discussion to practice, or **“You write it, teach me”** to follow along without typing.

Type a mode name to switch. **“Build mode”** leaves your unfinished work alone. **“Build mode, finish this”** asks the assistant to complete it. Say **“Resume learning”** to return to your previous learning mode.

For an optional [learning log](LEARNING.md), say “You may update LEARNING.md in this project.”

[Setup and troubleshooting](INSTALL.md) · [Uninstall](INSTALL.md#disable-or-uninstall) · [Skill instructions](xplicode/SKILL.md) · [Tests](TESTS.md) · [MIT license](LICENSE)
