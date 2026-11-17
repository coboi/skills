# Coboi Skills Collection

This repository contains skills and guidelines for AI agents.

## Installation

Install all skills from this repository using `npx skills`:

```bash
npx skills add coboi/skills
```

Or install a specific skill:

```bash
npx skills add coboi/skills --skill asha-blueprint
```

## Skills

- [android-blueprint](skills/android-blueprint/SKILL.md) —
  Architecture guidelines for building Android applications using Kotlin, Jetpack Compose, Clean Architecture, offline-first data layer, and multi-module setup.

- [asha-blueprint](skills/asha-blueprint/SKILL.md) —
  Architecture guidelines for building Java ME touchscreen applications targeting Nokia Asha platform devices using native full LCDUI.

- [interview](skills/interview/SKILL.md) —
  Interactive interview to clarify requirements and stress-test architecture using native UI question tools.

- [show-dont-tell](skills/show-dont-tell/SKILL.md) —
  UI and UX design guidelines to enforce "show, don't tell" principles, eliminating redundant labels, placeholder spam, narrative descriptions, and decorative icons.

- [valhein-ui](skills/valhein-ui/SKILL.md) —
  Architecture guidelines for building React applications using the Valhein UI component library.

## Credits

- [interview](skills/interview/SKILL.md) is heavily inspired by Matt Pocock's [`grill-me` skill](https://github.com/mattpocock/skills/blob/main/skills/productivity/grill-me/SKILL.md), adapted to ask questions interactively through native UI question tools (such as OpenCode, Command-Code, and Antigravity) instead of text responses.
