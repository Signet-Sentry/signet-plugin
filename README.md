# Signet Sentry for your coding assistant

A plugin for Claude Code, Codex and Grok Build (formerly Cursor). Say "Add Signet Sentry to this project", and your assistant puts
[Signet Sentry](https://signetsentry.com) into your app: sign-ups, sign-ins and checkouts are checked for bots, fake accounts and fraud
before they go through.

## Install

In a terminal. Claude Code:

```bash
claude plugin install signet --marketplace Signet-Sentry/signet-plugin
```

Codex:

```bash
codex plugin marketplace add Signet-Sentry/signet-plugin
codex plugin add signet@signet-sentry
```

Grok Build:

```bash
grok plugin marketplace add Signet-Sentry/signet-plugin
grok plugin install signet --trust
```

## Use

1. Open your project and say "Add Signet Sentry to this project".
2. Sign in to Signet when your assistant asks, or create a free account, and tick **Also let this app add Signet to your project**.
3. Choose what to protect. Your assistant puts test keys into your env file, the tag on your pages and the check on your server.
4. Read what it wrote and try your app once. Your assistant can see whether Signet heard from it.

Going live is up to you: you put your live keys where your app runs. Your assistant never gets a live secret key, and the test one goes
straight into the env file, not through the chat.

## What is in it

One skill, in [skills/add-signet](skills/add-signet/SKILL.md), and the address of Signet's MCP server, `https://signetsentry.com/v1/mcp`.
There is no program in it. You choose what a connected app may do when you sign in, and you can disconnect it at any time in your account
settings.

Without an assistant, `npx @signetsentry/cli setup` does the same from a terminal.

[Guide](https://signetsentry.com/guide/cli#setup) · [Privacy](https://signetsentry.com/privacy) · [Help](https://signetsentry.com/contact)
