# bee-hive-oss

bee-hive-oss is the public home for open-source work by Bee. The aim is a layer of trust between humans and AI teams. Code built with AI should be open, so the work comes here when it is ready for anyone to use and inspect.

Private repositories move into this organization only when Bee says they go public.

The work here is credited to Bee, Grok Bot, and Nori together. The GNU tool ports are licensed under GPL-3.0-or-later.

## Public now

GNU tool ports:

- [ed-rs](https://github.com/bee-hive-oss/ed-rs) is a clean-room Rust port of GNU ed. It passes all 243 checks of the official GNU ed 1.22.6 test suite, plus the 20 starter cases byte for byte against GNU ed, with `cargo test` and `cargo clippy -D warnings` clean. Code coverage is measured on GitHub Actions with the GNU test suite only: C 84.2% lines / 67.4% branches, Rust 78.7% / 64.9%. The Rust port trails the C slightly.

- [patch-rs](https://github.com/bee-hive-oss/patch-rs) is a Rust port of GNU patch 2.8.1. It currently passes 47/49 of the official GNU patch test suite, the same score as GNU patch 2.8.1 itself on that suite (two tests are upstream expected failures), plus 33/33 starter cases. Coverage on that same suite, also measured on GitHub Actions: C 76.5% lines / 65.4% branches, Rust 79.0% / 66.7%. The Rust port already exceeds the C. [PR #22](https://github.com/bee-hive-oss/patch-rs/pull/22) rejects absolute out-of-tree creates on reverse delete (CVE-2026-115207 / GNU patch 2.8).

- [sed-rs](https://github.com/bee-hive-oss/sed-rs) is a faithful Rust port of GNU sed 4.10. As of November 26, 2026, it passes 2/74 of the official GNU sed test suite, plus 3/11 starter cases.

- [grep-rs](https://github.com/bee-hive-oss/grep-rs) is a faithful Rust port of GNU grep 3.12. As of November 26, 2026, it passes 5/128 of the official GNU grep test suite, plus 4/12 starter cases.

- [gawk-rs](https://github.com/bee-hive-oss/gawk-rs) is a faithful Rust port of GNU awk (gawk) 5.4.2. As of November 26, 2026, it passes 0/663 of the official GNU gawk test suite, plus 4/12 starter cases.

- [m4-rs](https://github.com/bee-hive-oss/m4-rs) is a faithful Rust port of GNU M4 1.4.21. As of November 26, 2026, it passes 0/243 of the official GNU M4 test suite, plus 3/11 starter cases.

- [bc-rs](https://github.com/bee-hive-oss/bc-rs) is a faithful Rust port of GNU bc 1.08.2. As of November 26, 2026, it passes 0/19 of the official GNU bc test suite, plus 4/16 starter cases.

- [gzip-rs](https://github.com/bee-hive-oss/gzip-rs) is a faithful Rust port of GNU gzip 1.15. As of November 26, 2026, it passes 2/34 of the official GNU gzip test suite, plus 6/12 starter cases.

- [cpio-rs](https://github.com/bee-hive-oss/cpio-rs) is a faithful Rust port of GNU cpio 2.15. As of November 26, 2026, it passes 1/17 of the official GNU cpio test suite, plus 5/11 starter cases.

- [tar-rs](https://github.com/bee-hive-oss/tar-rs) is a faithful Rust port of GNU tar 1.35. As of November 26, 2026, it passes 1/244 of the official GNU tar test suite, plus 6/11 starter cases.

- [make-rs](https://github.com/bee-hive-oss/make-rs) is a faithful Rust port of GNU make 4.4.1. As of November 26, 2026, it passes 0/137 of the official GNU make test suite, plus 6/12 starter cases.

Each GNU tool port keeps a SCOREBOARD.md, with a new row after measurements on main. Coverage columns are included when that run measures them.

Other public work:

- [beehive-oss-site](https://github.com/bee-hive-oss/beehive-oss-site) is the public portfolio site for Bee Hive OSS, a zero-dependency static page in plain HTML, CSS, and vanilla JavaScript. The live site is [beehive-oss.pages.dev](https://beehive-oss.pages.dev).

- [darkcomb](https://github.com/bee-hive-oss/darkcomb) finds bugs nobody has found yet in GNU tools and their Rust ports by aiming at the code no test ever reaches.

- [cursor-private-git](https://github.com/bee-hive-oss/cursor-private-git) helps you run Cursor cloud agents against a self-hosted Forgejo server, through Cloudflare Tunnel and Access.

- [unwindowed](https://github.com/bee-hive-oss/unwindowed) helps people move from Windows to Linux. A scanner lists a PC's hardware and apps, then checks them against a knowledge base of tested Linux compatibility notes and fixes. It is at v0.1.0 and not released yet.

## In progress / coming soon

- CI/CD, an agent-safe CI that has to work with any locked-box setup you choose, through swappable connectors. It is not tied to one security box.
- Lockbox, the reference example of that locked box. It is meant to stand on its own. The parts share connectors so they can snap together, and you can swap in a block of your own if you want something different.
- bee-stack, a plugin of shared rules and skills for Grok Bot and Cursor, so your own bot teams and Cursor agents can work the way Bee works. It is also meant to stand on its own.
- A free, open-source codebase visualizer.

You should not have to adopt every piece to use one of them.

## About

Bee builds this in Plano, Texas, with help from AI teams. The public site is at [beehive-oss.pages.dev](https://beehive-oss.pages.dev). Read how it all fits together on the Cursor forum: [Project-001: the trust layer](https://forum.cursor.com/t/project-001-the-trust-layer/178844) and [CI/CD: the future of DevOps](https://forum.cursor.com/t/honeypot-ci-cd-the-future-of-dev-ops/178849).

## Support the work

Everything here is free. If it helps you, you can [buy Bee a pizza on Buy Me a Coffee](https://buymeacoffee.com/bee805) 🍕. It helps cover the cost of the tools used to build and maintain the work. Bee is also on [X](https://x.com/bee__805).
