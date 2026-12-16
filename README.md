# ios-logos-tweak

Agent skill: best practices for iOS jailbreak tweaks built with [Theos](https://theos.dev) and Logos. The instructions apply to any coding assistant that can load `SKILL.md`.

## Contents

| File | Purpose |
|------|---------|
| [SKILL.md](SKILL.md) | Main instructions (Logos, Substrate, messaging, ivars) |
| [reference.md](reference.md) | Logos vs manual `MSHook*` reference |

## Usage

Use when writing or reviewing tweak code: **`Tweak.x`** by default, `.xm` when needed, hooks, swizzling, Theos projects.

The skill name in frontmatter is **`ios-logos-tweak`**. Keep **`reference.md`** next to **`SKILL.md`** so relative links work.

| Tool | How to invoke (typical) |
|------|-------------------------|
| [Cursor](https://cursor.com) | Attach the skill in chat, or `@ios-logos-tweak` if your setup exposes it |
| [Claude Code](https://code.claude.com) | `/ios-logos-tweak`, or let Claude match from the `description` |
| [Codex](https://developers.openai.com/codex) (CLI / IDE / ChatGPT desktop) | `$ios-logos-tweak`, `/skills`, or `@` skill picker |

Other assistants: paste or import `SKILL.md`, or add the repo to whatever skills/rules path they support.

### Example prompts

Attach or name the skill, then ask in plain language. The agent should follow `SKILL.md` instead of inventing Substrate boilerplate.

**Write a hook**

```text
Add a hook on SBLockScreenManager -lockScreenViewController:didCompleteTransitionWithCompletion:
in Tweak.x. Call the original, then hide the clock. Keep it .x.
```

**Review an existing tweak**

```text
Review Tweak.xm against the skill. Point out manual MSHookMessageEx, objc_msgSend,
respondsToSelector checks that the deployment target already makes unnecessary, and
a second %init of the same %group.
```

**Choose the file type**

```text
This hook needs MSHookIvar for _contentView. Should this stay in Tweak.x or move
to its own .xm? Leave the other hooks where they are.
```

**Gate hooks by iOS version**

```text
Only install the SpringBoard hooks on iOS 16 and newer. Use IS_IOS_OR_NEWER and
one %group. Do not use @available for the %init decision.
```

**Match Xcode to the Makefile target**

```text
TARGET is iphone:clang:latest:7.0 and ARCHS includes armv7 and arm64e.
Which Xcode should I build with so this still runs on those iOS versions?
Theos only printed a warning.
```

**Fix a filter plist**

```text
MyTweak.plist is a binary plist. Convert the committed copy to XML and leave
binary conversion to make package FINALPACKAGE=1.
```

## Install

Clone the **whole repository** (not only `SKILL.md`) into the skill folder for your tool. Replace `<repo-url>` with your Git remote.

### Personal (all projects on this machine)

```bash
git clone <repo-url> ~/.cursor/skills/ios-logos-tweak      # Cursor
git clone <repo-url> ~/.claude/skills/ios-logos-tweak      # Claude Code
git clone <repo-url> ~/.agents/skills/ios-logos-tweak      # Codex / Agent Skills layout
```

Pick one path per tool you use. To avoid three clones, clone once and symlink:

```bash
git clone <repo-url> ~/src/ios-logos-tweak
ln -s ~/src/ios-logos-tweak ~/.cursor/skills/ios-logos-tweak
ln -s ~/src/ios-logos-tweak ~/.claude/skills/ios-logos-tweak
ln -s ~/src/ios-logos-tweak ~/.agents/skills/ios-logos-tweak
```

Create parent directories if needed (`mkdir -p ~/.cursor/skills` etc.).

### Project (team / one repo)

```bash
git clone <repo-url> .cursor/skills/ios-logos-tweak    # Cursor
git clone <repo-url> .claude/skills/ios-logos-tweak    # Claude Code
git clone <repo-url> .agents/skills/ios-logos-tweak    # Codex
```

Or add as a git submodule at the same paths. Commit the skill directory so teammates get it.

### Notes

- **Claude Code:** if `~/.claude/skills` did not exist when the session started, run `/reload-skills`.
- **Cursor:** user skills live under `~/.cursor/skills/`; project skills under `.cursor/skills/`.
- **Editors without a skills folder** (e.g. Copilot `copilot-instructions.md`, generic `AGENTS.md`): copy the body of `SKILL.md` (below the frontmatter) into your project rules, or link to this repo in those files and ask the agent to read `SKILL.md` when working on tweaks.

## License

[MIT](LICENSE)
