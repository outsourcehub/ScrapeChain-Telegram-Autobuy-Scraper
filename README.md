# ScrapeChain — Legacy Self-Hosted Scraper

> **Status: legacy / historical.** The current product is the hosted platform at
> [scrapechainbot.com](https://scrapechainbot.com). It is a separate codebase with a
> different security model. This repository is preserved for reference.

## What this was

The original ScrapeChain was a self-hosted Telegram scraper. It monitored channels,
groups, and bots for contract addresses and routed detected contracts to an execution
bot. It was built for traders who wanted to run their own process and control their own
hosting.

## What changed

Running a scraper 24/7 is real work: a server, a Telegram session, a process that stays
alive, and a separate execution bot. Most traders did not want to operate that stack.
The hosted platform was built to remove that setup: ScrapeChain runs a private bot on an
isolated machine, and the user configures sources, filters, positions, and exits inside
Telegram.

The hosted platform is **not** this repository. The hosted execution engine is closed
source. Do not treat this repository as a security review of the hosted service.

## The old access flow is retired

Earlier versions of this README asked people to DM `@scrapechainbot` and complete a
referral to receive access to a private repository. That flow is retired. There is no
DM gate, referral requirement, or private-repo unlock for the current product. Use the
website to create an account and manage hosting.

## Scope and chains

This repository documents the legacy self-hosted scraper. Older descriptions listed
multiple chains (SOL, BSC, ETH, BASE, ARB, STORY, MONAD, SONIC, AVAX, BERA). The current
hosted product supports **Solana and Robinhood Chain only**. If the legacy description
and the hosted product disagree, the hosted product is the current description.

## Security

Do not run unknown code with a wallet key or a Telegram session. If you are reviewing
the hosted platform, start with the Trust Center:
[scrapechainbot.com/trust](https://scrapechainbot.com/trust).

To report a security issue in the hosted service, email
[security@scrapechainbot.com](mailto:security@scrapechainbot.com). Do not post wallet
keys, seed phrases, or Telegram session data in a public issue.

## Links

- Hosted product: [scrapechainbot.com](https://scrapechainbot.com)
- Trust Center: [scrapechainbot.com/trust](https://scrapechainbot.com/trust)
- About: [scrapechainbot.com/about](https://scrapechainbot.com/about)
- Security: [scrapechainbot.com/security](https://scrapechainbot.com/security)
