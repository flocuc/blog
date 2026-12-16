---
layout: default
title: "Daily reading — 2026-12-16"
date: 2026-12-16 09:02:50 +0530
---

- [The Go team’s contribution policy](https://go.dev/blog/llm-era) requires contributors to review and understand their submissions, explain changed code and retain human accountability, as maintainers report rising contribution volume and declining acceptance among casual submissions.
- [lostfnm’s Hotd0g disclosure](https://github.com/lostfnm/hotd0g) describes an iOS sandbox escape and alleges that a July report remained unresolved; the researcher says Keychain, TCC and live Health data fall outside its stated access.
- [Comma’s OpenPilot 1.0 announcement](https://blog.comma.ai/openpilot1.0/) describes learning steering and acceleration from human driving, adds always-on sleep detection and keeps an attentive driver central to operation.
- [Jonathan Nen’s loop-engineering principles](https://jonathannen.com/principles-of-loop-engineering/) emphasize queue limits, clear ownership, prompt feedback and explicit stop conditions for autonomous development loops.
- [Health100’s personal-record privacy policy](https://www.health100.com/phr_privacy_policy) says stored records are outside HIPAA, describes consent-based personalized marketing and distinguishes its TEFCA commitments from its broader processing practices.
- [The Open Intelligence Foundation’s letter](https://openintelligence.foundation/protect-open-models/) opposes identity-registration requirements for public model access and argues for protecting open weights; its constitutional arguments remain advocacy rather than a court ruling.
- [Google’s Gemini Decision 2 announcement](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/) describes returning probabilities over fixed options in one call, with native multimodal input and shared-input billing.
- [Artificial Analysis’s Decision Index](https://artificialanalysis.ai/evaluations/artificial-analysis-decision-index) combines accuracy, confidence and invariance tests across document decisions, knowledge, reasoning and tool calling.
- [ZRuby](https://github.com/tenderlove/zruby) explores Ruby in Zig with Prism and MMTk, deliberately trading some CRuby compatibility for optimization; its README says it remains slower than CRuby today.
- [Taggart’s network-edge essay](https://taggart-tech.com/edge/) argues for reducing public-facing infrastructure and combining WireGuard networking with identity-based access, while acknowledging the difficulty of migrating legacy systems.
- [Joseph Liu’s Go binary investigation](https://jo3-l.dev/posts/chonky-sdk/) traces SDK size growth to reflection limiting dead-code elimination and initialization-time union registration retaining otherwise unused types.
- [Eric Bolton’s Amazon campaign critique](https://www.ericdidierbolton.com/amazon-is-stealing-your-voice/) describes a locked, prewritten message opposing New York’s delivery proposal and offers an editable alternative.
- [Fibmalloc’s README](https://github.com/rfgplk/fibmalloc) describes per-worker caches and Fibonacci buddy allocation for predictable workloads; its own benchmark tables show tradeoffs against TCMalloc and increased memory costs under some alignment patterns.
- [Ian Barber’s deletion-tuning experiment](https://ianbarber.blog/2026/11/18/this-weight-does-not-spark-joy/) finds that zeroing gate weights can adapt a small model, while limited seeds, training-set overlap and storage comparisons constrain the result.
- [Haiku’s November report](https://www.haiku-os.org/blog/waddlesplash/2026-12-14-haiku_activity_contract_report_november_2026) details bounds checks, filesystem and driver fixes, while distinguishing human-written fixes from bugs noticed in AI-assisted forks.
- [Dedalus Machines](https://dedaluslabs.ai/) offers persistent Linux VMs that sleep when idle and resize CPU and memory while running, with files retained across sleep.
- [Michael Larabel’s VirtualBox report](https://www.phoronix.com/news/Oracle-VirtualBox-Apparent-End) cites developer departures and reduced repository activity, while explicitly noting that Oracle has made no formal end-of-life announcement.
- [Jeff Geerling’s Xserve RAID teardown](https://www.jeffgeerling.com/blog/2026/xserve-raid-battery-module-ibook-battery/) finds a 12-inch iBook G3/G4 battery inside the server’s backup module.
- [AMDA’s README](https://github.com/cleett/amda) describes a Rust runtime for running CUDA binaries on AMD hardware without ROCm, with project-reported benchmark comparisons rather than independent validation.
- [Alec Pow’s AI-pricing analysis](https://www.thepricer.org/ai-was-cheap-until-we-couldnt-work-without-it/) argues that shared computational allowances make subscriptions harder to compare, carefully separating modeled credit costs and user-reported capacity changes from verified bills.

- [Sprites 2.0](https://fly.io/blog/sprites-2/) — Daniel Botha describes separating orchestration from storage so persistent agent computers can wake on available hosts, with scoped network policy enforced outside the VM; the [overview](https://docs.fly.io/sprites/sprites-2/overview) lists Virginia as its current region and says automatic migration from Sprites 1 remains unavailable.
- [Datasette Agent with Sprites](https://datasette.io/videos/day-15-fly-sprites) — Simon Willison demonstrates a sandbox per conversation, explicit permission for network hosts and approval before mounting a returned SQLite database.
- [Collective patronage for Daraz](https://simeenkaleem.substack.com/p/what-can-we-commoners-do-for-the) — Simeen Kaleem proposes commissioning artisan-designed kurtas through 250 patrons’ ₹4,000 shopping credits, with a December 20 threshold for the collection to proceed.
- [In the foothills of handover](https://kankyoku.com/writing/in-the-foothills-of-handover/) — Kankyoku argues that choosing AI alignment targets cannot wait, because current models already influence human judgment and future value choices.
- [Steiner triple systems](https://www.cs.utexas.edu/~drahul/posts/2026/12/05/combinatorial-designs-1/) — Rahul Dintyala constructs triple systems from Latin squares and explains why Kirkman’s schoolgirl schedule needs resolvability as well as coverage of every pair.

## Conversations on X

- [Jonathan Aldrich](https://x.com/JAldrichPL/status/2132851347204563155) favors soft response limits and sections that let reviewers find the answers to their own reviews; [Loris D’Antoni](https://x.com/lorisdanto/status/2133003910826873160) notes that PLDI26’s practical hard limit was HotCRP’s database field capacity.
