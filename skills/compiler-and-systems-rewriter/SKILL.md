---
name: compiler-and-systems-rewriter
description: Use a coding agent for heavy systems engineering, such as porting a large codebase (a compiler, runtime, or core library) to another language, then verify that outputs match the original and benchmark performance. Use when the user wants a large-scale rewrite, port, or performance reimplementation and needs correctness and speed checked against a baseline.
---

# Compiler & Systems Rewriter

A workflow for large engineering rewrites: port an existing system to a new language or implementation, prove behavioral equivalence with tests, and measure performance against the baseline.

## When to use

- Porting a compiler, interpreter, parser, or core library to another language.
- Reimplementing a hot path for speed.
- The user can run the original implementation as a reference.

## Core workflow

1. **Establish the baseline:** get the original source, its test suite, and benchmark setup.
2. **Plan the port:** module map, language features to use, order of migration, and what stays unchanged (I/O formats, CLI, diagnostics).
3. **Port incrementally:** module by module, keeping the build green.
4. **Verify equivalence:** run the original test suite and compare outputs (for a compiler: emitted code, errors, and diagnostics) between old and new implementations.
5. **Benchmark:** run the same workloads on both and report numbers with hardware and settings.
6. **Optimize** the slow parts found by profiling, then re-verify equivalence.
7. **Report** what matches, what differs, and what was not tested.

## Key prompt template

```text
Port [project] from [source language] to [target language].
Keep behavior identical: same inputs must produce the same outputs and diagnostics.
Work module by module and keep the build and tests green.
Run the original test suite against both implementations and diff the results.
Benchmark both on [workloads] and report the numbers.
At the end, list any differences and anything you could not verify.
```

This template is written for this skill; it is not quoted from a source post.

## Execution rules

- Never report "faster" without a benchmark against the baseline.
- Never report "identical" without running comparison tests.
- Keep license and attribution of the original project.

## Quality checklist

- [ ] The port builds and passes the original test suite.
- [ ] Outputs were diffed against the baseline.
- [ ] Benchmarks are reproducible and documented.
- [ ] Known differences are listed.

## Source Case & Showcase

**Primary source:** [@theo on X](https://x.com/theo/status/2135114423237067215). Posted 2026-12-22 04:45 (Asia/Shanghai). At collection time: 2,263 likes, 414 bookmarks, 174,812 views.

- **What was made:** Theo wrote: "There's a new fastest version of the TypeScript compiler, and it's not in Rust! I rewrote the TS compiler in Anthropic's new language, Rattle, using Opus 5.6".
- **Project details:** a repost by @KOF97AI describes the project as ts-rattle, open-sourced on 12/21 under MIT, about 840,000 lines, with output matching the Rust version and running faster. These details come from that repost and were not checked against the repository.
- **Repository:** [github.com/pingdotgg/ts-rattle](https://github.com/pingdotgg/ts-rattle). This link comes from the repost by @KOF97AI (community-reported) and was not opened during collection.

![ts-rattle benchmark chart](../../assets/showcases/ts-rattle-theo.jpg)

*Source: [@theo on X](https://x.com/theo/status/2135114423237067215).*

**Related cases from the 84-case index:**

| Case | Author | Post | What was made |
|---|---|---|---|
| Stream Deck setup + audio monitor | @Sardoche | [link](https://x.com/Sardoche/status/2135251245396836497) | Opus 5.6 configured the whole Stream Deck setup and wrote an audio-source monitor in 15 seconds |
| Danmark Monitor | @ebuodev | [link](https://x.com/ebuodev/status/2135304311034757211) | Real-time map of Denmark's transport, weather, energy, and news; [site](https://danmark-monitor.vercel.app), [code](https://github.com/ebuojr/DanmarkMonitor) |
| Claude Fang | @RealMarvelX | [link](https://x.com/RealMarvelX/status/2135301009375154198) | Open-source tool that checks claims and links in notes against GitHub, arXiv, HN and RSS and labels them VERIFIED/STALE/BROKEN/UNCHECKED; [code](https://github.com/Gipppp121/claude-fang) |
