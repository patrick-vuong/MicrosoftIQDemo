# 🤖 Microsoft IQ Demo Scripts

A collection of play-by-play demo scripts showcasing Microsoft IQ capabilities — **Work IQ**, **Fabric IQ**, and **Foundry IQ** — across industry scenarios.

## What Are the IQs?

| IQ | What It Does |
|---|---|
| **Work IQ** | Orchestrates tasks and workflows natively within Microsoft 365 (Outlook, SharePoint, Teams). Handles scheduling, routing, approvals, email drafting, and queue management. |
| **Fabric IQ** | Connects to external systems and APIs outside the M365 ecosystem. Handles authentication, data retrieval, and integration with third-party platforms. |
| **Foundry IQ** | Reads, understands, and reasons over data and documents. Handles parsing, extraction, summarization, comparison against reference materials, and pattern detection. |

## Demo Scripts

| Script | Industry | Scenario | Status |
|---|---|---|---|
| [ZAVA_UNDERWRITER_DEMO.md](./ZAVA_UNDERWRITER_DEMO.md) | Insurance | AI underwriting agent triages overnight submissions, flags risks, catches fraud, and builds a prioritized queue | 🟡 Coming soon |

## How to Use These Scripts

Each demo script is a **prompt-by-prompt walkthrough** designed to be presented live or recorded. The format:

- **Human prompts** — What the user types or says to the agent
- **Agent responses** — What the AI agent returns, with IQ callouts showing which capabilities are active
- **Presenter notes** — Talking points for the person running the demo

## Contributing

To add a new demo script:
1. Create a new `.md` file following the naming pattern: `{AGENT_NAME}_{ROLE}_DEMO.md`
2. Use the existing scripts as a template for formatting
3. Include IQ callouts (`Work IQ`, `Fabric IQ`, `Foundry IQ`) in agent responses
4. Add a cheat sheet table at the end summarizing the prompt sequence
5. Update this README with a link to the new script
