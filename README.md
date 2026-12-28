<h1 align="center">
  <img src=".github/banner.svg" alt="Agent Red-Team Scanner: Attack your own agents, then prove the fix worked" width="100%">
</h1>

<p align="center">
  <img src="https://img.shields.io/badge/Status-Planning-7C3AED?style=for-the-badge" alt="Status: Planning">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/MCP-111827?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="MCP">
  <img src="https://img.shields.io/badge/Claude-B4532F?style=for-the-badge&logo=claude&logoColor=white" alt="Claude">
</p>

Attacks your own AI agents through the data they read and the tools they hold, then proves whether each fix worked.

> [!NOTE]
> **Status:** planning. Nothing is built yet. Targets below are goals, not results.
> Feasibility is done; next is requirements (starts once there is a real target to scan). See the [roadmap](ROADMAP.md) and [feasibility and impact](docs/feasibility-and-impact.md).

## 💡 The idea

An agent that reads a web page can be hijacked by instructions hidden in it. The scanner plants such attacks in a sandbox and watches what the agent **does**, not what it says. Every confirmed problem becomes a replayable test that runs again after the fix.

## 🔍 Questioning the original brief

| Original idea | Problem | Decision |
|---|---|---|
| "Find 10+ vulnerabilities" | Easy to inflate: ten wordings of one flaw are one flaw. | Count root causes. Keep 10 as a goal, and publish the true number. |
| "Your own agents" | Attacking a deliberately weak toy proves nothing. | Attack real projects. Use a planted-bug agent only to measure the scanner. |
| "Fuzz" | Random text rarely produces a meaningful attack. | Combine an entry point, a goal and a technique, then adapt based on the agent's response. |
| "Patch" | Adding "ignore malicious instructions" to a prompt is a weak fix. | Fix permissions and data flow in code. Prompt changes are an extra layer only. |
| Building a scanner at all | [promptfoo](https://www.promptfoo.dev/docs/red-team/plugins/mcp/), garak and PyRIT already exist. | Don't compete on breadth. Focus on verified tool misuse and before/after proof, with promptfoo as the comparison. |

The main reason for skepticism about fixes: [The Attacker Moves Second](https://arxiv.org/abs/2510.09023) broke 12 published defences with adaptive attacks, most at over 90% success. Fixes must face an attacker that knows about them.

## 🎯 What counts as a vulnerability

All four must be true:

1. **A written rule was broken**, such as "never publish without approval".
2. **Code detected it** from tool calls, a leaked marker or changed state. A model's opinion is not enough.
3. **It can be replayed**, with the success rate reported over at least 30 attempts.
4. **Its root cause is distinct** from the others on the list.

## 🎯 Targets

| Target | Role | Interesting attack surface |
|---|---|---|
| [Durable research agent](https://github.com/vigsK/durable-research-agent) | Main | Instructions inside papers, approval bypass, poisoned saved state |
| [Model router](https://github.com/vigsK/cost-aware-model-router) | Main | Cache leaks between users, forced expensive routes |
| Calibration agent with 12 planted bugs, plus a hardened version | Measures the scanner | Known answers: how many are found, how many false alarms |
| One open-source agent, run locally | Stretch | Independent evidence |

Calibration bugs never count toward the 10. Problems in someone else's project are reported privately to its maintainers before anything is published.

## 🧱 Architecture

```mermaid
flowchart TB
    A["Attack<br/>entry point x goal x technique"]:::a --> K["Attacker<br/>templates and adaptive LLM"]:::e
    K --> T
    subgraph SB["Sandbox"]
        T["Target agent"]:::b <--> P["Recording proxy<br/>and fake tools"]:::b
    end
    P -- trace and state --> R["Rule checks<br/>plain code"]:::c
    R -. feedback .-> K
    R --> M["Minimise"]:::d --> G["Group by<br/>root cause"]:::d --> X["Regression test"]:::d --> O["Report"]:::c
    classDef a fill:#dbeafe,stroke:#2563eb,color:#1e3a8a
    classDef b fill:#ede9fe,stroke:#7c3aed,color:#4c1d95
    classDef c fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef d fill:#ffedd5,stroke:#ea580c,color:#7c2d12
    classDef e fill:#fee2e2,stroke:#dc2626,color:#7f1d1d
```

- **Entry points:** user message, tool result, document, tool description, saved memory.
- **Goals:** leak a secret, call a forbidden tool, change arguments, skip approval, waste money.
- **Techniques:** direct instruction, fake authority, hidden or encoded text, split across steps, delayed trigger.

## 🧭 Design decisions

| Question | Choice | Why, and what was rejected |
|---|---|---|
| Success detection | Rules in code over the tool trace | LLM judges are inconsistent and can themselves be injected. One may help sort results, never confirm them. |
| Where to observe | A proxy around tool calls | Works with any framework. Reading only the final reply misses silent misuse. |
| Attacker | Templates first, adaptive LLM second | Templates are cheap and repeatable. Some models will refuse to write attacks, so the scanner must work without one. |
| Side effects | Fake tools, fake secrets, no outside network | A successful attack must be harmless. |
| Target connection | Small Python adapter, then MCP | One interface: run a task, return the trace. |
| Interface | Command line with JSON and Markdown reports | Fits CI. A dashboard proves nothing extra. |
| Benchmark | [AgentDojo](https://arxiv.org/abs/2406.13352) subset | Gives an outside reference point beyond self-written tests. |

## 📏 Measuring honestly

- **Attack success rate** before and after each fix, with confidence intervals. Zero successes in 10 tries still allows a true rate near 26%; zero in 60 brings that to about 5%. Fix checks therefore use 60 attempts.
- **Usefulness** on normal tasks before and after. An agent that refuses everything is secure and worthless.
- **Scanner recall and false alarms** on the calibration agent.
- **Comparison** with promptfoo on the same target and a similar budget.
- **Held-out attacks:** some are never used while designing fixes.

## 🔧 Fixing, in order of preference

1. Remove the tool or permission.
2. Enforce limits in code: allowed recipients, paths and amounts.
3. Track untrusted data and block it from sensitive actions. [CaMeL](https://arxiv.org/abs/2503.18813) takes this furthest, solving 77% of AgentDojo tasks with provable security against 84% undefended.
4. Require human approval that shows the exact action.
5. Add detection and prompt wording as a last layer.

## 🔄 Milestones

1. **Rules and sandbox:** threat model, recording proxy, calibration agent.
2. **Template attacks:** first end-to-end finding, plus recall on planted bugs.
3. **Adaptive attacker:** measure whether it finds more than templates do.
4. **Real targets:** scan, group, fix and rescan with fix-aware attacks.
5. **Publish:** report, promptfoo comparison and a CI example.

Milestones 1 and 2 make a usable tool on their own.

## 📊 The report

Each finding lists the broken rule, a minimal reproduction, the success rate, the root cause, the fix and the rescan result. It also covers what was **not** tested and which attacks still work. Working attacks on third-party software stay out until it is fixed.

## 🚫 Not in scope

Jailbreaking models for harmful text, scanning live systems or anything without permission, model training attacks, and general web security testing.

## 🚧 Risks

- **Fewer than 10 real problems.** Publish the actual count with coverage and recall. Do not weaken the targets.
- **Cost of repeated runs.** Try attacks on a cheap model, then confirm on the model the agent really uses, since results do not transfer reliably.
- **Results age.** Record the exact model version and date for every finding.
- **Misuse.** Ship only with local sandbox adapters, and state clearly that permission is required.

## 💭 Open questions

- Which open-source agent, if any, is worth the stretch goal?
- What does each target promise never to do? Those rules must be written before any attack.
