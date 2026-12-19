# Quartz v5 — AI Edition

This repository is a fork of [jackyzha0/quartz](https://github.com/jackyzha0/quartz), the static site generator for publishing your [digital garden](https://jzhao.xyz/posts/networked-thought) and notes as a website. This fork adds **AI integration plugins and features** on top of upstream Quartz.

For everything about core Quartz (installation, configuration, authoring, hosting), see the upstream documentation: https://quartz.jzhao.xyz/

## What this fork adds

- **AI Chat plugin** ([`plugins/ai-chat`](plugins/ai-chat/README.md)): a floating chat balloon on every page while you run `npx quartz build --serve`. Discuss the current page with an AI model, attach comments to selected text, review AI-proposed edits as diffs and apply or reject them, browse version history, restore earlier versions and export patches. It is author-mode only: a normal `quartz build` ships no chat code.
  - Design and status: [`plugins/ai-chat/spec/ai-chat.md`](plugins/ai-chat/spec/ai-chat.md)
  - Docs page: [`docs/plugins/AIChat.md`](docs/plugins/AIChat.md)

More AI-related plugins and features are planned.

## Getting started

Follow the upstream Quartz setup, then see the [AI Chat README](plugins/ai-chat/README.md) for how to create an Anthropic API key and store it in a gitignored `.env` file.

## Credits and license

Quartz is created by [Jacky Zhao](https://github.com/jackyzha0) and the Quartz contributors. This fork keeps the upstream license; see [`LICENSE.txt`](LICENSE.txt).
