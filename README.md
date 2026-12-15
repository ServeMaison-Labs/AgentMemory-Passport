# AgentMemory-Passport
Experiment with portable agent experience across simulated environments and architectures, with provenance and permissions.


## Experimental v0.1
A data-only experience summary transfers bandit outcome counts to a related synthetic environment. Compare transfer against a random action control; this is not general memory migration.

Download `play.html` or serve this directory with `python3 -m http.server 8000`. Run `node --test test.mjs` and `node scripts/benchmark.mjs`. See [research protocol](docs/RESEARCH.md) and [contributing](CONTRIBUTING.md). MIT license.