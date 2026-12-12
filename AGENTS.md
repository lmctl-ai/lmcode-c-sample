# AGENTS.md

lmcode-c-sample is a runnable sample showing how to embed lmcode in a host: a C11 shop library embedded through a small C++17 app. It is a teaching sample, not a general interpreter.

## Relationships

```repo-map
repo: lmctl-ai/lmcode-c-sample
depends_on: lmctl-ai/lmcode-cpp
```

## Start here

Read [durable-memory/index.md](durable-memory/index.md) first, then README.md. Source files to read: src/domain.h, src/domain.c (C11 domain), src/bindings.cpp (SDK bindings), src/main.cpp (CLI). The portable contract is sample-suite/CONTRACT.md.

## Build and test

- `LMSCRIPT_BIN=/path/to/lmscript ./test.sh` runs the full suite (locks, native tests, canonical corpus); needs Make, a C++ compiler, Python 3 and an lmscript binary (Node >= 24.15).
- `make` builds into `build/`; `scripts/sync.py check` rejects drift in vendored SDK/suite bytes (`sdk.lock`, `suite.lock`).
- No sibling repo or network is needed to build a checkout.

## Rules for agents

- Read the durable memory first, then README.md.
- Never commit or print secrets, tokens or credentials.
- Do not edit pinned or vendored files by hand (`*.lock`, vendored SDK/suite copies); refresh them with the repo's sync scripts.
- Do not touch CI workflows unless the task is about CI. Never force-push.
- Keep documentation Markdown only, one h1 per file, no emoji, no transcripts.
