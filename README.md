# Windrose Remote Grok

This repo is the reviewed, versioned definition of **Windrose Remote Grok**, Windrose's Grok Bot teammate. The bot itself runs in the Grok Bot app; this repo is the source you edit, and the bot keeps its live setup in sync with it.

## What's here

- `profile.md`: name, title and description.
- `rules.md`: standing rules for how the bot works.
- `skills/`: reusable multi-step procedures, one folder per skill, each with a `SKILL.md`.

## What's deliberately not here

This is a public repo, so it holds no memory, logins, tokens, machine names, internal document IDs or links, customer data, or anything from private Windrose repos.

## How to change the bot

1. Edit a file and open a pull request.
2. After it merges, tell the bot to sync from `windrose-ai/remote`. It updates its profile, rules and skills to match.
