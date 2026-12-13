## Hi, I'm Jay.

I'm a backend engineer (Java/Spring, TypeScript) who builds infrastructure, open-source libraries, and applications. Much of my systems work centers on one question: **what should a service do when more work arrives than it can run?**

My answer is admission control. Decide before a request starts whether there is room for it, and reject the excess right away instead of letting it queue. Lately that means LLM traffic, where one call uses 500 tokens and the next uses 100,000.

```mermaid
flowchart LR
    I["Interactive traffic"] --> T
    B["Batch jobs"] --> T
    T{{"Tyr decides before the provider is called"}}
    T -->|"room: admit"| P["LLM provider or inference server"]
    T -.->|"no room: reject"| X["429 with a retry hint"]
    L["Latchflo control plane"] -.->|"capacity grants"| T
```

Across eight matched seeds of a live OpenAI overload, interactive requests behind Tyr completed 98.6% of the time, against 68.1% behind a static concurrency cap of the same size, and Tyr led in every seed. It did that by shedding more batch work, and it is not a latency win. [Result file](https://github.com/janbalangue/moflux-bench/blob/main/results/openai-live-overload-8-seed.json) · [All evidence](https://www.mofluxhq.com/evidence)

### MoFlux: admission control for shared LLM capacity

| Project | What it does |
|---|---|
| **[Tyr](https://github.com/janbalangue/tyr-admission-controller)** | Admission-first proxy for the Anthropic and OpenAI APIs. It reserves a request's tokens before the provider is called, so a batch flood can't take the capacity interactive traffic depends on. TypeScript, Apache-2.0. [Docs](https://janbalangue.github.io/tyr-admission-controller/) |
| **[async-bulkhead-llm](https://github.com/janbalangue/async-bulkhead-llm)** | The library Tyr is built on: in-process concurrency and token budgets for LLM calls in a Node.js service. [npm](https://www.npmjs.com/package/async-bulkhead-llm) |
| **[async-bulkhead](https://github.com/janbalangue/async-bulkhead)** | The same fail-fast idea for Java: bounded in-flight work, no queue, and rejection you can see. [Maven Central](https://central.sonatype.com/artifact/io.github.janbalangue/async-bulkhead) |
| **[moflux-bench](https://github.com/janbalangue/moflux-bench)** | The benchmark harness behind the published numbers. Every policy replays the same trace, you can reproduce every baseline yourself, and the runs that failed are published too. |
| **[Latchflo](https://www.mofluxhq.com)** | Control plane that shares one capacity envelope across a fleet of Tyr replicas without sitting on the request path. Proprietary. |

[MoFlux](https://www.mofluxhq.com) is Tyr plus Latchflo. To see Tyr work in five minutes with no API key, run its [eval](https://github.com/janbalangue/tyr-admission-controller#evaluate-tyr-in-five-minutes). There are also bulkheads for [plain Node.js](https://github.com/janbalangue/async-bulkhead-ts), [Express](https://github.com/janbalangue/async-bulkhead-express) and [outbound fetch calls](https://github.com/janbalangue/async-bulkhead-fetch).

### Open source contributions

| Project | Contribution | Status |
|---|---|---|
| **[Kong Gateway](https://github.com/Kong/kong)** | [PR #15099](https://github.com/Kong/kong/pull/15099) fixes how the `ai-proxy` Anthropic driver translates to and from the OpenAI format: finish reasons, streamed tool calls, multiple system prompts, and assistant text sent alongside tool calls ([#15053](https://github.com/Kong/kong/issues/15053)). | Open PR |
| **[Apache Maven Source Plugin](https://github.com/apache/maven-source-plugin)** | [PR #380](https://github.com/apache/maven-source-plugin/pull/380) improves reproducible builds by excluding directories without included files from source JARs, resolving [#239](https://github.com/apache/maven-source-plugin/issues/239). | Merged December 12, 2026, with all 15 CI checks passing. Collaborated with a maintainer to address the underlying plexus-io behavior, simplify the implementation, and add regression tests, integration tests, and documentation. Targeted for release 3.5.0. |
| **[Playwright](https://github.com/microsoft/playwright)** | [PR #44567](https://github.com/microsoft/playwright/pull/44567) introduces `testRun.startOrder(tests)`, a reporter API for customizing test execution order during preprocessing ([#44477](https://github.com/microsoft/playwright/issues/44477)). | Open PR under maintainer review. Investigated retry behavior across multiple execution strategies and refined the proposed API contract in response to reviewer feedback, avoiding unnecessary changes to the test scheduler. |
| **[Resilience4j](https://github.com/resilience4j/resilience4j)** | [Issue #2608](https://github.com/resilience4j/resilience4j/issues/2608) reports, with a reproduction, that `Cache.computeIfAbsent()` invokes the supplier twice on a cache miss when the supplier throws or returns `null`. | Open issue. Another contributor has an open fix in [PR #2609](https://github.com/resilience4j/resilience4j/pull/2609). |

### Applications

I also build and ship consumer applications, taking ideas from design and implementation through deployment and distribution.

| Project | What it does |
|---|---|
| **[WriteReps](https://writereps.app)** | A writing practice application designed to help people become better writers through consistent, deliberate practice. Available on the web and iOS. Built with TypeScript, React Native, Expo, and Supabase. [App Store](https://apps.apple.com/us/app/writereps/id6845689342) |
| **[JamSpot](https://jamspotmusic.app)** | A music discovery application for finding local concerts and exploring artists, with natural-language event search and music platform integrations. Built with Next.js, TypeScript, and Supabase. |

### Read and play

- [LoadLens](https://loadlens.dev) is an in-browser simulator that shows why a queue hides overload instead of solving it.
- [Rate Limiting and Admission Control Solve Different Failure Modes](https://dev.to/janbalangue/rate-limiting-and-admission-control-solve-different-failure-modes-k48)
- [When Batch Traffic Competes with Interactive LLM Requests](https://dev.to/janbalangue/when-batch-traffic-competes-with-interactive-llm-requests-5684)
- [Restoring a Grant Is Not Restoring Capacity](https://dev.to/janbalangue/restoring-a-grant-is-not-restoring-capacity-17ip)
- More on [DEV](https://dev.to/janbalangue) and at [Systems Under Load](https://systemsunderload.com)

### Away from the request path

I'm also a pianist, arranger, and composer. I record original compositions and piano interpretations spanning cinematic, contemporary classical, alternative, and electronic music. Find my recordings on [YouTube](https://www.youtube.com/@jaybalangue) and [SoundCloud](https://soundcloud.com/jaybalangue). 🎹

### Get in touch

If batch LLM work is starving your interactive traffic, I'd like to hear about it: MoFlux is open to [design-partner pilots](https://www.mofluxhq.com/#pilot). For anything else, find me at [jb-site.dev](https://jb-site.dev) or on [LinkedIn](https://linkedin.com/in/jan-balangue).
