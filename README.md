# AgentMemory-Passport
Experiment with portable agent experience across simulated environments and architectures, with provenance and permissions.


## Experimental v0.1
A data-only experience summary transfers bandit outcome counts to a related synthetic environment. Compare transfer against a random action control; this is not general memory migration.

Download `play.html` or serve this directory with `python3 -m http.server 8000`. Run `node --test test.mjs` and `node scripts/benchmark.mjs`. See [research protocol](docs/RESEARCH.md) and [contributing](CONTRIBUTING.md). MIT license.

## Access and usage

[Open the browser demo](https://servemaison-labs.github.io/AgentMemory-Passport/play.html). No account or keys are required. Start with seed 42, note the round count, and export the JSON. For local testing, use a current Node.js LTS release and run the commands below. This is a toy simulation.

```sh
git clone https://github.com/ServeMaison-Labs/AgentMemory-Passport.git
cd AgentMemory-Passport
node --test test.mjs
node scripts/benchmark.mjs
```

## Contribute or review

- No organization invitation is required. Open or comment on an [issue](https://github.com/ServeMaison-Labs/AgentMemory-Passport/issues).
- First contribution idea: Test a fresh-learner baseline against the transfer run at equal seeds and rounds.
- Fork the repository, create a branch, and open a focused pull request against its default branch. Link the issue and list the checks you ran.
- To reproduce a result, report the commit, seed, rounds, baseline, commands and limitations. Use synthetic data and don’t post credentials or personal data.

Read the [ServeMaison Labs collaboration guide](https://github.com/ServeMaison-Labs#collaborate).
