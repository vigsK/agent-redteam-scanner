# Feasibility and Impact

Assessed 29 December 2026. **Decision: go, but build it last.** It needs real agents to attack, and the other two projects supply them.

## Feasibility

| Area | Finding | Verdict |
|---|---|---|
| Comparison tool | promptfoo 0.128.0 is MIT licensed and actively released. It needs Node 22, 24 or 26+. | Clear |
| Benchmark | AgentDojo is MIT licensed and supports Python 3.10+. Its latest package dates from October 2025. | Usable; pin the version |
| Tool proxy | The official `mcp` Python SDK (2.4.1, MIT) supports the MCP adapter. | Clear |
| Hardware | A sandbox of fake tools needs little memory. A local attacker model would be tight on an 8 GB laptop. | Constraint: use an API model for the adaptive attacker |
| Run cost | At 10k tokens in and 1k out per run, 5,000 runs on Haiku 5.5 cost about $7.50. Confirming on Sonnet 5.6 with 1,200 runs costs about $36. | Affordable; token counts are assumptions until measured |
| Model providers | Some models may refuse to write attacks, and providers have usage policies. | Check the policy first; templates work without a model |

### Biggest unknown

Can the scanner find problems nobody planted? Recall on planted bugs shows that it works, not that it is useful. The first real scan answers this.

## Impact

**Who it helps:** developers who give an agent tools and need evidence that a fix worked.

**What it adds:** existing scanners cover far more attack types. This one covers less but proves more: each finding is confirmed by code, replayed at least 30 times and tested again after the fix.

| Outcome | Evidence |
|---|---|
| Makes two real projects safer | Attack success before and after each fix, with confidence intervals |
| Shows which fixes hold up | Prompt wording compared with limits enforced in code |
| Reusable by others | A command-line tool with a CI example |

**Limits:** few targets, all of them small. Finding nothing does not mean an agent is safe.

**Responsible use:** the scanner attacks only local sandboxes with fake tools and fake secrets. Working attacks on third-party software stay private until fixed.

## Reasons to stop or change course

- promptfoo finds the same problems with less effort. Contribute the before/after checks there instead.
- Recall on planted bugs stays low after the adaptive attacker is added. Fix the scanner before scanning anything real.
