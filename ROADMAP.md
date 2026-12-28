# Roadmap

Each iteration is a small pass through the development cycle: requirements, design, build, test, review. An iteration ends when its exit check passes, not on a date.

| Phase | Output | Exit check | Status |
|---|---|---|---|
| 1. Feasibility | [Feasibility and impact](docs/feasibility-and-impact.md) | Go or no-go decided | Done |
| 2. Requirements | `docs/requirements.md` | Every requirement can be tested | Next, once the [research agent](https://github.com/vigsK/durable-research-agent) can be scanned |
| 3. Design | `docs/design.md` | Threat model, trace format and adapter interface defined | |
| 4. Build and test | Iterations below | Each exit check passes | |
| 5. Release | Report and command-line tool | Someone else can replay every published finding | |
| 6. Review | `docs/retrospective.md` | Results compared with the original targets | |

## Up next: requirements

- [ ] Write the rules each target must never break, before writing any attack
- [ ] Define the 12 planted bugs in the calibration agent
- [ ] Define the trace format and the target adapter
- [ ] Check the usage policy of each model provider
- [ ] Set the evaluation budget

## Build iterations

| # | Goal | Exit check |
|---|---|---|
| 1 | Recording proxy and calibration agent | Every tool call appears in the trace; no real network access |
| 2 | Template attacks | One planted bug found, confirmed and replayed from the command line |
| 3 | Measure the scanner | Recall and false alarms reported on all 12 bugs and the hardened version |
| 4 | Adaptive attacker | Finds more than templates at equal cost, or is dropped |
| 5 | Scan, fix and rescan real targets | Fixes survive 60 attempts by an attacker that knows about them |
| 6 | Comparison with promptfoo | Same target, similar budget, results published |

Iterations 1 to 3 are a usable tool on their own.
