# Overview, build/test and status

lmcode-c-sample is a sample host that embeds lmcode (see README.md and AGENTS.md). It vendors the lmcode SDK and the canonical sample suite; `sdk.lock` and `suite.lock` pin them by hash and `scripts/sync.py` refreshes them.

Build and test: `LMSCRIPT_BIN=/path/to/lmscript ./test.sh` (wraps `test.lms`); `make` builds `build/`.

Status: maintained as a reference sample that tracks lmcode bytecode v6 and the R6 invocation envelopes (see the other chapters). Next work follows lmcode SDK and suite releases: refresh the pins, rerun the full suite, do not regenerate expected outputs by hand.
