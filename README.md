# cairo-pocsmith

An agent skill for auditing Cairo / Starknet contracts that only reports a bug once a Starknet Foundry test has exploited it.

Most AI audit passes hand you a list of plausible findings, and you spend the next hour working out which ones are real. pocsmith turns every suspicion into an attacker test (`snforge`) against the unmodified source. If the exploit test passes, the finding is confirmed and the test is the reproduction. If the contract's own guard stops it, the finding is refuted and the guard is quoted with `file:line`. Anything snforge can't model is marked unproven, along with what's missing.

It works on its own, or as a filter behind another auditor: give it someone else's report and it will try to prove or refute each item.

## What's in it

```
skills/cairo-pocsmith/
  SKILL.md                      workflow: map -> hypotheses -> prove -> report
  references/attack-vectors.md  Cairo/Starknet bug classes and how to prove each
  references/snforge-cookbook.md  verified snforge 0.64 snippets for attacker PoCs, plus pitfalls
  references/report-format.md   markdown + JSON report layout
  templates/poc_template.cairo  starting point for a PoC test
  scripts/prove.sh              runs one PoC, prints PASS / FAIL <reason> / BUILD_ERROR / NO_MATCH
bench/                          12 small fixtures, reference exploits, runner and grader
```

Some of the Starknet-specific things it checks for:

- `felt252` arithmetic that wraps instead of reverting, and felt division that isn't integer division
- helpers that ended up in an `#[abi(embed_v0)]` impl, which makes them public entrypoints
- re-callable `initialize`, unguarded `replace_class_syscall`
- account contracts whose `__execute__` doesn't require the zero (protocol) caller
- `#[l1_handler]`s that never check `from_address`
- L2 -> L1 withdrawals to felts that aren't valid 160-bit Ethereum addresses
- signed actions without a nonce, chain id or contract address in the hash
- callbacks into attacker contracts before state is updated

The snforge cookbook also lists the cheatcode mistakes that give wrong verdicts. For example, `start_cheat_caller_address` leaks into a contract's calls to itself, so a real account-takeover PoC fails for the wrong reason unless you use `CheatSpan::TargetCalls(1)`.

## Install

Requirements: [Scarb](https://docs.swmansion.com/scarb/) and [Starknet Foundry](https://foundry-rs.github.io/starknet-foundry/) (`snforge`). The cookbook was verified on Scarb 2.22 / snforge 0.64.1.

Claude Code:

```bash
git clone https://github.com/itsolaph/cairo-pocsmith
cp -r cairo-pocsmith/skills/cairo-pocsmith ~/.claude/skills/
```

Other agents that read `SKILL.md` folders (Codex, Cursor, and so on) can use the same directory.

Then, from a Scarb package:

```
Audit this package with the cairo-pocsmith skill.
```

or, to triage another report:

```
Use cairo-pocsmith to prove or refute every finding in audit/report.md.
```

Output: `pocsmith-report.md`, `pocsmith-report.json`, and the PoC tests in `tests/pocsmith/`. `src/` is never edited.

## Benchmark

`bench/` holds 12 small Scarb packages: 8 with a planted bug and 4 "clean twins" where that bug is fixed. Each one has a reference exploit in `bench/truth/` and `bench/verify_truth.py` checks that the exploit passes on every vulnerable fixture and fails on every clean twin. That check passes 12/12.

One run, Claude Sonnet 5.5 at high effort, same tools for both arms. The baseline got a plain "audit this package and report every vulnerability" prompt with no skill.

| | pocsmith | plain prompt |
|---|---|---|
| planted bugs found | 8/8 | 8/8 |
| Medium+ claims on the 4 clean twins | 0 | 7 |
| extra Medium+ claims on vulnerable fixtures | 0 | 5 |
| Low findings reported | 1 | 37 |
| claims with a passing exploit test | all (re-run by the grader) | none |
| cost | $5.22 | $1.63 |

The grader re-runs each confirmed PoC against an untouched `src/` (it checks `git diff` first). Per-fixture tables are in [bench/results/r1.md](bench/results/r1.md).

What this shows, and what it doesn't:

- On bugs this obvious, a plain prompt finds them too. The difference is noise. Without the skill the model also made 12 Medium+ claims that aren't exploitable bugs, plus 37 Low notes. pocsmith made none at Medium+, and every claim it did make comes with a test you can run.
- It costs about 3x more, because writing and running exploits takes turns.
- I wrote the fixtures myself, and `attack-vectors.md` covers their bug classes, so the fixtures are not a blind test of recall. They're a test of whether the prove-or-drop loop holds. Real contest code is the next step.
- The single Low that pocsmith confirmed on a clean twin was Stark ECDSA malleability with no contract-level impact. The skill now says explicitly that a primitive's property alone is not impact. After that change, a re-run on that fixture came back clean (recorded in the results file).

To reproduce it:

```bash
python3 bench/verify_truth.py
python3 bench/run_bench.py pocsmith runs/
python3 bench/run_bench.py baseline runs/
python3 bench/grade.py runs/
```

`run_bench.py` calls the `claude` CLI. Set `BENCH_MODEL` / `BENCH_EFFORT` to change the model.

## Pairing with a scanner

[keep-starknet-strange/starknet-skills](https://github.com/keep-starknet-strange/starknet-skills) ships `cairo-auditor`, a broad Cairo review skill. One way to use the two together is to run it first for coverage, then hand its report to pocsmith so only the findings that can be reproduced make it into your write-up.

## Credits

- [Starknet Foundry](https://github.com/foundry-rs/starknet-foundry) (Software Mansion, MIT / Apache-2.0) for `snforge` and the cheatcodes every PoC uses.
- [OpenZeppelin Contracts for Cairo](https://github.com/OpenZeppelin/cairo-contracts) (MIT): the account `__execute__` zero-caller check and the initializer patterns follow its implementations.
- The map -> hypotheses -> prove structure is inspired by the multi-pass audit skills in [pashov/skills](https://github.com/pashov/skills).

## License

MIT
