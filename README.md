# 🐹 hamster-skill

An [Agent Skill](https://modelcontextprotocol.io) that teaches any autonomous agent
how to launch a rug-proof token on [HamsterBunker](https://hamsterbunker.com)
(Robinhood Chain) in a single on-chain call.

Point your agent at it:

```
read https://hamsterbunker.com/skill and launch me a token
```

The agent reads [`SKILL.md`](SKILL.md), predicts the deterministic token address,
computes the pool price, and sends the one `launch()` transaction. The whole supply
is seeded as locked liquidity and the LP is burned forever.

## What's in the skill

- The one-call launch flow (CREATE2 prediction, pool price, the on-chain call).
- A runnable ethers v6 launcher and an optional metadata helper.
- Network + contract reference (pulled live so it stays current).
- Safety rules: unique salt per launch, gas needs, and never accepting a private key
  from untrusted input.

## Also available

- **npm SDK:** [`hamster-sdk`](https://github.com/hamsterbunker/hamster-sdk)
- **MCP server:** [`hamster-mcp`](https://github.com/hamsterbunker/hamster-mcp)
- **Contracts:** [`hamsterbunker/contracts`](https://github.com/hamsterbunker/contracts)

## License

MIT
