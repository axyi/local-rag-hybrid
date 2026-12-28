# Commit hashes before and after 28 December 2026

On 28 December 2026 the history of this repository was rewritten. Only commit
metadata changed; file contents did not: every commit kept its tree. The commits
were re-created, so their hashes changed.

Reports, prompts and the spec under `docs/` still cite the old hashes. They were
left as written; this table maps each old hash to the current one.

| Old hash | Current hash | Subject |
|---|---|---|
| `76bdcf3` | `45bf46c` | chore: scaffold lab workflow on top of upstream fork |
| `64ea0f1` | `345970a` | docs: add implementation spec v0 (hybrid search + query expansion) |
| `d5b1bd5` | `b5ab5fa` | chore: scaffold uv project (pyproject.toml, uv.lock, python-version) |
| `779de7c` | `85b76c1` | test: add hermetic test suite for hybrid retrieval |
| `f3925a4` | `9c666ce` | feat: add query expansion, BM25 full-text search and RRF fusion |
| `84b2a7d` | `d6842d5` | fix: repair ingest recursion bug and index path resolution |
| `00ba041` | `eb8ba7a` | feat: wire hybrid retrieval (vector + BM25 + RRF) into query.py |
| `ce3c0a5` | `2ba1be7` | feat: add vector-vs-hybrid retrieval benchmark |
| `6882478` | `80faaa8` | docs: log spec-v0 execution prompt and LLM usage |
| `c4915a1` | `279bf4d` | test: assert CANDIDATE_POOL/TOP_K wiring and a duplicate-free MAX_KEYWORDS cap |
| `6c2992d` | `d171626` | fix: remove broken bench.py __main__ entry point, dead BM25Index state |
| `5cf4414` | `81bc2de` | docs: add spec-v0 run report and Telegram post |
| `1d18cd6` | `3f135e9` | docs: add fix-v0 prompt — measured LLM usage and report metric alignment |
| `a9c6ada` | `3b9eaa9` | docs: fill measured LLM usage and align v0 report metrics |
| `c931a11` | `99d8830` | docs: account the prompt-02 session in llm-usage |
| `9557290` | `7ac9802` | docs: sync agent rules from the lab template (token-economy alignment) |
| `194681c` | `3b52bdf` | docs: add context discipline and ownership zones |
