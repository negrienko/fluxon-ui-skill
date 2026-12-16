# fluxon-ui-skill

A Claude Code plugin marketplace with one plugin, `fluxon-ui`. The plugin has a skill for [Fluxon UI](https://fluxonui.com), the component library for Phoenix LiveView. The skill tells Claude how to install Fluxon and how to design and build pages with its components.

Fluxon UI is a paid product. You need a [Fluxon license](https://fluxonui.com/pricing) to install the library in a project. This repository is not an official Fluxon project.

## Install

Run these commands in Claude Code:

```
/plugin marketplace add negrienko/fluxon-ui-skill
/plugin install fluxon-ui@fluxon-ui-skill
```

For a local checkout, give the path:

```
/plugin marketplace add /path/to/fluxon-ui-skill
```

The skill then shows as `fluxon-ui:fluxon-ui`. To get a new snapshot later, run `/plugin marketplace update fluxon-ui-skill`.

## Contents

| Path | Contents |
| --- | --- |
| `.claude-plugin/marketplace.json` | The marketplace: its name and its list of plugins. |
| `plugins/fluxon-ui/.claude-plugin/plugin.json` | The plugin manifest with the plugin version. |
| `plugins/fluxon-ui/skills/fluxon-ui/SKILL.md` | The skill: workflow, install steps, design rules, component picker. |
| `plugins/fluxon-ui/skills/fluxon-ui/references/patterns.md` | Page patterns: app shell, list page, forms, confirmation, detail panel, settings, feedback states. |
| `plugins/fluxon-ui/skills/fluxon-ui/references/components/` | One file for each of the 28 component modules: the API and the official examples. |
| `plugins/fluxon-ui/skills/fluxon-ui/references/*.md` | Setup, theming, the `Fluxon` module, changelog, release posts, template catalog, product information. |
| `plugins/fluxon-ui/skills/fluxon-ui/evals/evals.json` | The test prompts of the skill. |

The reference files are a snapshot of the official Fluxon documentation. The first line of each reference file gives the Fluxon version of the snapshot.

## Updates

The tooling is in a different, private repository. A weekly workflow there crawls fluxonui.com and docs.fluxonui.com. When the documentation changed, it rebuilds `references/`, increases the plugin version, and opens a pull request here on the branch `snapshot/auto`.

Two files are written by hand, and the workflow does not change them: `SKILL.md` and `references/patterns.md`. When the Fluxon version changes, the pull request says so. Update those two files in the same pull request.

When you change the skill by hand, increase `version` in `plugin.json`. If the version stays the same, Claude Code keeps the old copy.

## Templates

The Fluxon template pages (layouts, dashboards, forms, auth) show their source only to license holders. The skill lists the templates and does not contain their source.

## Legal

Fluxon UI is a commercial product of its owner. The documentation text in `references/` belongs to Fluxon UI. This repository includes it with the permission of the Fluxon author.

The repository contains no Fluxon source code. Do not add Fluxon source code or licensed template code to it.

The text that is not from the Fluxon documentation (`SKILL.md`, `references/patterns.md`, this README) is the work of the repository owner.

## Secret scan

[Gitleaks](https://github.com/gitleaks/gitleaks) scans each push to `main` and each pull request for secrets. The configuration is in `.gitleaks.toml`. It uses the default rules and has one exception: the public test key from the Stripe documentation, which a Fluxon example uses as a sample value.

To scan before you push, run this command in the repository root:

```sh
gitleaks git --redact .
```
