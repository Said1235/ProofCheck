# CLAUDE.md — ProofCheck

One GenLayer Intelligent Contract: `contracts/ProofCheck.py` (GenVM v0.4). No frontend, no backend, no second contract.

## Rules
* Header: first two lines are `# v0.4.0` and the `# { "Depends": "py-genlayer:kzybg95x…" }` line, then a blank line. Do not add `#` lines directly under the header.
* Use `gl.vm.run_nondet_default` only (sandboxed validator).
* The validator must verify the complete canonical result (`_canonicalize`) and compare it exactly with an independent rerun. No scores, no tolerance.
* Fail closed: leader failure raises `[LLM_ERROR]`; the validator returns `False` when it cannot verify; nothing is stored before consensus.
* The contract derives offsets and the classification; they are never accepted from a model.
* Keep `NOTICE` on every response. Do not deploy, do not handle private keys or seed phrases.
* The contract source has no comments or docstrings by design.

## Commands
```bash
export GENVM_VERSION=v0.6.0-rc14
python -m pytest tests/direct tests/audit -q -p no:cacheprovider
genvm-lint check contracts/ProofCheck.py        # two known false positives: nondet reachability and @allow_storage
python tools/mutation_runner.py contracts/ProofCheck.py tools/mutants_proofcheck.py
```
Real-engine script: `tools/real_engine/proofcheck_check.py` (see `tools/real_engine/README.md`; needs the local real-engine install).

## When changing the contract
Change the code, add or adjust a test that fails without it, then re-run the Direct and audit suites, the real-engine script and the mutation runner.
