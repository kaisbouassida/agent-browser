---
name: agent-browser
description: Browser automation CLI for AI agents. Use when the user needs to interact with websites, including navigating pages, filling forms, clicking buttons, taking screenshots, extracting data, testing web apps, or automating any browser task. Triggers include requests to "open a website", "fill out a form", "click a button", "take a screenshot", "scrape data from a page", "test this web app", "login to a site", "automate browser actions", or any task requiring programmatic web interaction. Also use for exploratory testing, dogfooding, QA, bug hunts, or reviewing app quality. Also use for automating Electron desktop apps (VS Code, Slack, Discord, Figma, Notion, Spotify), checking Slack unreads, sending Slack messages, searching Slack conversations, running browser automation in Vercel Sandbox microVMs, or using AWS Bedrock AgentCore cloud browsers. Use only when the user names agent-browser; otherwise another browser skill goes first. Read the local rules at the end of this file before any command.
allowed-tools: Bash(agent-browser:*)
hidden: true
---

# agent-browser

Fast browser automation CLI for AI agents. Chrome/Chromium via CDP with accessibility-tree snapshots and compact `@eN` element refs.

Install: `npm i -g agent-browser && agent-browser install`

## Start here

This file is a discovery stub, not the usage guide. Before running any `agent-browser` command, load the actual workflow content from the CLI:

```bash
agent-browser skills get core             # start here: the loop, waits, common tasks, troubleshooting
```

The core guide ends with a table of references to load for detailed commands and flags. Use `agent-browser skills get core --full` only when you need every reference at once; it is several times larger.

The CLI serves skill content that matches the installed version. This stub cannot change between releases, which is why it only points at `skills get core`.

## Specialized skills

Load a specialized skill when the task falls outside browser web pages:

```bash
agent-browser skills get electron          # Electron desktop apps (VS Code, Slack, Discord, Figma, ...)
agent-browser skills get slack             # Slack workspace automation
agent-browser skills get dogfood           # Exploratory testing / QA / bug hunts
agent-browser skills get derive-client     # Record a HAR, derive a standalone API client for a site
agent-browser skills get webmcp-gen        # Build and validate WebMCP tools for a page
agent-browser skills get modern-web-guidance  # Apply Modern Web Guidance, then verify the page
agent-browser skills get vercel-sandbox    # agent-browser inside Vercel Sandbox microVMs
agent-browser skills get vercel  # Protected Vercel deployments and flag overrides
agent-browser skills get agentcore         # AWS Bedrock AgentCore cloud browsers
```

Run `agent-browser skills list` to see everything available on the installed version.

## Why agent-browser

- Fast native Rust CLI, not a Node.js wrapper
- Works with any AI agent (Cursor, Claude Code, Codex, Continue, Windsurf, etc.)
- Chrome/Chromium via CDP with no Playwright or Puppeteer dependency
- Accessibility-tree snapshots with element refs for reliable interaction
- Sessions, authentication vault, state persistence, video recording
- Specialized skills for Electron apps, Slack, exploratory testing, cloud providers

## Règles locales

- Se brancher sur le navigateur Chrome déjà ouvert de l'utilisateur par son port de debug : chaque commande porte `--cdp 9224`.
- Ne jamais créer ni charger de fichier d'état ou de cookies : `state save`, `state load`, `--session-name`, `--profile`, `--state` et `auth save` sont interdits. La session connectée vient du Chrome ouvert.
- Ne jamais lire, taper ni recopier un mot de passe. Si une page demande de se connecter, s'arrêter et le dire à l'utilisateur.
- Lecture seule sur tout site de production : aucun clic qui enregistre, aucun formulaire, aucune suppression sans accord explicite.
- Aucun envoi de message, aucun achat, aucun captcha contourné.
- Ne pas fermer le navigateur de l'utilisateur ni ses onglets : ouvrir un onglet neuf avec `tab new` et ne fermer que celui-là avec `tab close`. Jamais `close` ni `close --all`.
- Ne pas lancer `agent-browser install` ni télécharger un navigateur sans accord.

## Amélioration continue

- **Quand noter** : quand l'utilisateur corrige un résultat de ce skill ou change sa façon de faire, ajouter une ligne datée dans `references/retours.md` (ce qui a été corrigé, la règle à suivre ensuite).
- **Relire** : `references/retours.md` avant chaque usage du skill.
