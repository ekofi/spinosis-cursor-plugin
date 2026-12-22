# Spinosis for Cursor

Run onboarding and paywall experiments for your mobile subscription app from your editor. Read results, create experiments, approve the Spinosis agent's challengers and ask what to test next, all measured in subscription revenue.

Spinosis assigns each user a sticky variant, attributes RevenueCat purchases to it, shifts new-user traffic toward the leader and holds back any challenger that earns clearly less than the control.

## Setup

1. In the Spinosis dashboard, open Settings, then Agent access, and create an agent key. It is a secret: keep it out of your app and your repository. It is not the SDK key.
2. Install Spinosis from the marketplace.
3. Under Plugins, open Configure for Spinosis and paste the key into **Spinosis agent key** (`SPINOSIS_AGENT_KEY`).

## What it adds

- **MCP server** `spinosis` (shown as `plugin-spinosis-spinosis`): list experiments, read per-variant results, create experiments and variants, start, pause or complete them, set agent autonomy, draft, approve or dismiss challengers, read the agent journal and get next-test suggestions.
- **Skill** `run-experiments`, which teaches the agent how to read the Spinosis assignment in a React Native or iOS app and how to run experiments safely.

Every action taken through the plugin appears in the experiment's agent journal, labeled as coming from MCP.

## Try

- "How is the welcome_page experiment doing?"
- "What should we test next on onboarding?"
- "Set up an experiment that tests our annual-first paywall offering against the current one."

## Requirements

A Spinosis account with an active subscription. See [pricing](https://spinosis.com/pricing) and the [docs](https://spinosis.com/docs).

## Support

Help: https://support.ekofi.com/spinosis · Privacy: https://spinosis.com/privacy · Terms: https://spinosis.com/terms
