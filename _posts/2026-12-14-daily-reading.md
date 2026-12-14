---
layout: default
title: "Daily reading — 2026-12-14"
date: 2026-12-14 08:30:30 +0530
---

- [David Álvarez Rosa’s server checklist](https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/) covers non-root access, SSH keys, limited inbound ports and unattended security updates as a personal baseline for a fresh machine.
- [Adrian Krebs’s White Christmas charts](https://www.adriankrebs.ch/blog/white-christmas/) compare historical snow cover across selected cities and explain why an exceptional year dropping out of a rolling average can create a sharp visual break.
- [Gravity Linux’s M4 alpha](https://gravitylinux.org/blog/m4-release/) adds Vulkan 1.4, external displays and a revised audio stack, while clearly listing untested machines and remaining fingerprint, power and hardware-specific limitations.
- [SID Research’s output-volume estimate](https://www.sid.ai/research/llm-output-vs-human-text) compares model output tokens with accumulated digital text; its headline depends on uncertain corpus sizes and reported usage, and does not mean that output is being published on the web.
- [Safe C and Safe C++](https://safe-c-project.github.io/) propose a checked subset with incremental analysis and explicit unsafe escapes; runtime bounds checks require using its compiler rather than analysis alone.
- [Bartosz Kotrys’s hometown game](https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/) combines public map data, Blender and Three.js with a voice-controlled coding workflow; he distinguishes his discounted subscription cost from a much higher estimated API bill.
- [KAUST’s Anti-B textile report](https://www.kaust.edu.sa/en/news/engineered-fabric-cools-skin-by-up-to-12-degrees-celsius-in-extreme-heat) describes passive cooling and antibacterial fibers: its 12.3°C comparison used simulated skin, while a separate volunteer test measured up to 5.1°C against commercial cooling fabric.
- [Pirateface’s packing specification](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md) fixes torrent layout, path ordering, piece sizes and padding so independent tools can reproduce model-package infohashes instead of splitting their swarms.
- [Azure’s incident notice](https://azure.status.microsoft/en-us/status) reports multi-region Storage disruption involving Host Agent failures and recovery work; Microsoft says the underlying change and root cause remain under investigation.
- [Google Fi’s announcement](https://blog.google/products-and-platforms/products/google-fi-wireless/super-network/) describes automatic switching between two 5G networks on eligible Pixels, with a wider rollout of Wi-Fi Auto Connect+.
- [Vegantransistor’s firmware extraction account](https://github.com/vegantransistor/BoschSmartHome/blob/main/P2/README.md) demonstrates physical electromagnetic fault injection against a smart-home microcontroller’s debug lock, building on a vulnerability disclosed in 2021.
- [Jyn’s Rust decentralization essay](https://jyn.dev/rust-needs-to-decentralize/) argues for reusable compiler components, experimental toolchain forks and executable specifications while retaining language interoperability.
- [RSCode](https://github.com/rokartur/rscode) describes a native Rust port of the VS Code workbench with its existing extension host; its published coverage deliberately excludes remote features, Microsoft services and AI features.
- [Vurt’s Canonical departure essay](https://vurt.org/articles/leaving-canonical/) describes building a larger documentation team and plans to spend 2027 supporting open-source work in Namibia.
- [The OnePlus Pad macOS port](https://github.com/yzddmr6/onepluspad-2pro-macos/blob/main/README.en.md) reports native ARM execution and hardware acceleration, with substantial preview limitations including no FileVault, external displays or x86 apps.
- [Ajay Chavda’s agent-skills observations](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models) contrast repeated violations of written process rules with enforced result checks, while acknowledging that his workflow has not been benchmarked against the cited study.
- [Free Law Project’s Litigant Portal](https://free.law/justice-initiatives/litigant-portal/) is piloting court-authored civil-case guidance with four courts, offering the same workflows with or without AI; public access is still forthcoming.
- [NVD’s Dropbear record](https://nvd.nist.gov/vuln/detail/cve-2026-146431) describes network-observable ECDSA timing leakage in versions before 2026.95 and notes that builds using a system libtomcrypt also require that dependency to be patched.
- [AIR’s AI Hulud report](https://www.air.security/blog-posts/ai-hulud) describes stolen tokens planting executable agent configuration and workflows inside developers’ repositories; it distinguishes observed loader execution from evidence of data actually reaching the attacker.
- [Oxford Handbooks](https://global.oup.com/academic/content/series/o/oxford-handbooks-ohbk) collects commissioned research surveys that examine the progress and direction of debates across humanities, social sciences and sciences.
- [Padoka’s filesystem comparison](https://www.padoka.org/2026/09/25/checksums-won-btrfs-bcachefs-openzfs-xfs-ntfs-and-refs-in-late-2026/) prioritizes corruption detection over headline throughput and explains how small working sets, caching and limited hardware runs constrain benchmark conclusions.
- [Unmitigated Risk’s passport analysis](https://unmitigatedrisk.com/2026/12/where-does-p-256-live-in-a-passport/) separates signing roots, reader authorization and fixed chip keys, arguing that algorithm migration is constrained most by documents remaining in circulation for a decade.
- [Armin Ronacher’s language essay](https://lucumr.pocoo.org/2026/12/13/a-language-for-nobody/) considers agent-built languages and compiler forks, asking what cheaper implementation and replacement will mean for long-lived human programming communities.

- [LeanOx](https://github.com/querygraph/leanox) reports parallel checking of compiled Lean declarations while retaining an experimental source frontend; Alexy Khrabrov’s [essay](https://querygraph.ai/leanox/) explains why rejecting altered arithmetic matters alongside accepting valid proofs.
- Steven Strogatz and Alex Townsend’s [Big Math excerpt](https://www.sciencefriday.com/articles/big-math-book-excerpt/) traces scalable mathematical tools through science and everyday computing, using medical prediction to explore validation and understanding.

## Conversations on X

- [Zooko](https://x.com/zooko/status/2132181529338278214) asks what makes git-bolt difficult to adopt; [eider abacus](https://x.com/abecedarius/status/2132289754138042471) identifies installing Rust as an obstacle before trying the tool.
- [Ryan Fleury](https://x.com/rfleury/status/2132275789664301254) offers to publish a replication of AI game-generation claims with the exact prompt, and [argues](https://x.com/rfleury/status/2132300522631938517) that existing engine infrastructure changes what a one-shot result demonstrates.
