# Development log

Current state of the whole account, for whoever picks this up next: **[Handoff, 20 December 2026](Handoff-2026-12-20)**.

What was built, what was measured, and what was learned. One entry per working session, newest first. Every number here was produced by running the thing it describes.

## 20 December 2026

**Published: solmut, a mutation tester for Solidity.** It flips comparisons, `&&`/`||`, `+`/`-` and `true`/`false` in Solidity source, runs `forge build` and `forge test` for each change, and reports the ones the tests never noticed. A change that does not compile is counted separately and kept out of the score, so the number cannot be inflated by mutants that were never real.

**What it found in our own code.** Running it on `evm-invariant-harness`: the mocks scored 93.1%, because the fuzz tests drive them. The harness library itself scored **11.1%** — eight of its nine mutation sites survived, because nothing called the library directly. That library is the part a reader copies into their own project. Writing `test/HarnessLibrary.t.sol`, sixteen tests against the actors, the ghost ledger, the amount bound and the four assertion helpers, took the same run to **77.8%**. The two survivors left are the fork path, which needs a real RPC.

**Proofs in CI.** `test/symbolic/HarnessBounded.t.sol` proves two properties of the handler arithmetic for every input under Halmos: the bounded amount is zero only when nothing is available, and otherwise sits inside `[1, available]`. Two proofs, 0.48s, and they now run on every push in `.github/workflows/proofs.yml`. The vault round-trip claim still times out in the solver even at 16 bits; that is written down in the README as a negative result rather than deleted.

**Published: a review of Permit2.** Ten documented guarantees tested against the deployed bytecode, ten held, six observations, no vulnerabilities. Before publishing, every number was re-checked: 9,152 bytes of runtime code at the address, `DOMAIN_SEPARATOR()` recomputed off chain and matched on chain, all six EIP-712 typehashes recomputed independently, Sourcify match dates confirmed.

**Disclosure: ARL.** Two reputation-record issues in `ARLVerifiedEvaluator` at `42e4a56`, both reproduced as Foundry tests. The team ruled the first intended behaviour and accepted the second as a fair point for their next revision. Written up in `security-notes` with their reasoning quoted.

**Mutation scores, all measured today.** csvref, storagediff, selclash, schedaudit 100%; unseen 91%; claimaudit 89%; gitwhy 83%; selcheck 82%; sigcheck 81%; abidiff 80%. Two scores were raised by writing the tests the survivors named, not by changing the tools.

**Published: deploymatch, which answers whether the deployed code is this build.** A block explorer's green check means someone uploaded source that compiles to something similar. It does not mean the code at the address came from this commit with these settings. `deploymatch` compares the runtime bytecode the chain returns against the runtime bytecode the build produces, byte for byte, with `--strict-metadata` when the CBOR suffix has to match too. Exit `0` match, `1` differ, `2` could not run.

**The end-to-end check runs on a real chain in CI.** The workflow installs the tool, starts anvil, deploys a contract with `forge create`, matches it, then changes one constructor constant, redeploys, and requires the tool to report the difference at the exact byte offset. That step uses Foundry rather than a stub, because a stub would agree with the tool about the wrong thing. Twenty-three unit tests plus the anvil job, green on Python 3.9, 3.10 and 3.12.

**Published: accessmap, who actually holds power at an address.** Reviews begin with a sentence from a document: the owner is the timelock, only the treasury holds `MINTER_ROLE`. `accessmap` reads the chain side of that sentence: `owner()`, `pendingOwner()`, `admin()`, the EIP-1967 admin slot, and every role it can find in the grant and revoke logs, each holder checked with `hasRole` so a revoked one does not survive. Given a JSON file of what the documentation claims, it becomes a test: exit `0` agree, `1` disagree, `2` could not run.

**What the real run showed.** On anvil: the minter role granted to two accounts, revoked from the second. The revoked account was granted in the logs and is absent from the output, because the tool asked the contract instead of reading history. A document claiming a different owner and a second minter produced two named differences and exit `1`. 38 unit tests with no network, and the anvil job runs in CI on top of Python 3.9, 3.10 and 3.12.

**One thing to know about the GitHub web editor.** Committing a workflow file through the browser put it at a nested path three directories deep, because the file name field is relative to the breadcrumb. It was deleted and recreated at the right path in the same session; the fix is to open the new-file page inside the target folder and type only the file name.

**Published: upgradediff, what an upgrade actually changes.** The usual review of an upgrade is a diff of two Solidity files, which shows what the source changed, not what a caller finds at the proxy afterwards. `upgradediff` reads both implementations off the chain, takes the four byte constants each dispatcher compares a call against, and reports the function surface that disappears, plus which implementation the proxy really points at. Exit `0` safe to run, `1` not safe, `2` could not compare.

**What the real run showed.** On anvil, `VaultV2` removes `withdraw(uint256)` and adds `sweep(address)`, and the proxy still points at `VaultV1`. The tool reported two independent reasons at once: `0x2e1a7d4d` callers will revert, and the upgrade has not landed. Allowing the removal on purpose left the proxy as the only blocker, and after `upgradeTo(V2)` it exited `0` and said the upgrade is in place. The selectors came from the deployed code, not from a list anyone typed.

**Two things it does not do, written in the README.** It does not compare storage layout, and it does not check whether an implementation is already initialised; those are `storagediff` and `proxycheck` questions. A function reached only through a fallback or a diamond facet will not appear, and the tool says when it found no selectors at all rather than reporting a clean diff. 27 unit tests, and the anvil job runs in CI with the three Python versions.

**mutation-proof now proves its own numbers in CI.** The repo published ten scores and had no workflow, which is the one gap that mattered: a number nobody can reproduce is a claim. Two jobs now close it. `results` runs three tests on Python 3.9, 3.10 and 3.12 that check every `results-*.json` is internally consistent and that the score in the file is the score its own counts give. `reproduce` clones csvref, runs the mutation tester against it, and fails unless the measured mutants, kills and score equal the recorded ones. csvref re-measured at 7/7 in CI, the same as the record.

**The harness library now scores 100% under mutation testing, and the fork path is what changed it.** It sat at 77.8% with two survivors, both on `_selectFork`, because nothing tested the switch that decides whether a suite forks or skips. `test/ForkSelect.t.sol` tests it directly: with an RPC configured it must return true and fork, with `FORK_BLOCK` set it must pin that exact block, and with no RPC it must return false. The chain is a local anvil, started by a new `fork-switch` workflow, so the test does not need anyone's RPC key. All nine mutants of the library now die.

**The bug this found in my own test.** The first version set `RPC_URL` with `vm.setEnv`, which changes the process environment and outlives the test, so `InvariantFork` picked it up and failed trying to reach a chain that was not there. CI caught it; the local run had not. The fix asks the chain whether it is up before touching the environment, so the offline suite never sets the variable at all. Three workflows are green: `test`, `proofs` and `fork-switch`.

## How this log is kept

Entries are added when something ships or a number changes. A claim that cannot be reproduced from the repository it names does not go in.