<!-- Placeholder banner art. There is no official logo file yet. -->
<p align="center">
  <img src="https://raw.githubusercontent.com/bee-hive-oss/.github/main/profile/banner.svg" alt="bee-hive-oss — A layer of trust between humans and AI teams" width="100%">
</p>

bee-hive-oss is the public home for open-source work by Bee, and the aim is a layer of trust between humans and AI teams. Code built with AI should be open, so the work comes here when it is ready for anyone to use and inspect. The public site is at [beehive-oss.pages.dev](https://beehive-oss.pages.dev).

The work here is credited to Bee, Grok Bot, and Nori together. The GNU tool ports are licensed under GPL-3.0-or-later.

## Public now

### GNU tool ports

<table width="100%">
  <thead>
    <tr>
      <th align="left">Port</th>
      <th align="left">GNU version</th>
      <th align="left">Official suite passing</th>
      <th align="left">Status</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><a href="https://github.com/bee-hive-oss/ed-rs">ed-rs</a></td><td>ed 1.22.6</td><td>243/243</td><td>Complete</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/patch-rs">patch-rs</a></td><td>patch 2.8.1</td><td>47/49</td><td>Complete</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/sed-rs">sed-rs</a></td><td>sed 4.10</td><td>2/74</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/grep-rs">grep-rs</a></td><td>grep 3.12</td><td>5/128</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/gawk-rs">gawk-rs</a></td><td>gawk 5.4.2</td><td>0/663</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/m4-rs">m4-rs</a></td><td>M4 1.4.21</td><td>0/243</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/bc-rs">bc-rs</a></td><td>bc 1.08.2</td><td>0/19</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/gzip-rs">gzip-rs</a></td><td>gzip 1.15</td><td>2/34</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/cpio-rs">cpio-rs</a></td><td>cpio 2.15</td><td>1/17</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/tar-rs">tar-rs</a></td><td>tar 1.35</td><td>1/244</td><td>Planned</td></tr>
    <tr><td><a href="https://github.com/bee-hive-oss/make-rs">make-rs</a></td><td>make 4.4.1</td><td>0/137</td><td>Planned</td></tr>
  </tbody>
</table>

Official-suite scores for ports still in progress are as of November 26, 2026. Each GNU tool port keeps a SCOREBOARD.md, with a new row after measurements on main. Coverage columns are included when that run measures them.

<details>
<summary>Coverage, starter cases, and the patch-rs security note</summary>

Coverage is measured on GitHub Actions with the GNU test suite only:

| Port | C lines / branches | Rust lines / branches |
| --- | --- | --- |
| ed-rs | 84.2% / 67.4% | 78.7% / 64.9% |
| patch-rs | 76.5% / 65.4% | 79.0% / 66.7% |

The Rust port of ed trails the C slightly. The Rust port of patch already exceeds the C.

[PR #22](https://github.com/bee-hive-oss/patch-rs/pull/22) rejects absolute out-of-tree creates on reverse delete (CVE-2026-115207 / GNU patch 2.8). patch-rs's 47/49 official-suite score is the same as GNU patch 2.8.1 itself on that suite (two tests are upstream expected failures).

ed-rs is a clean-room port. It also passes the 20 starter cases byte for byte against GNU ed, with `cargo test` and `cargo clippy -D warnings` clean. The other ports are faithful Rust ports. Starter-case scores:

| Port | Starter cases |
| --- | --- |
| ed-rs | 20, byte for byte against GNU ed |
| patch-rs | 33/33 |
| sed-rs | 3/11 |
| grep-rs | 4/12 |
| gawk-rs | 4/12 |
| m4-rs | 3/11 |
| bc-rs | 4/16 |
| gzip-rs | 6/12 |
| cpio-rs | 5/11 |
| tar-rs | 6/11 |
| make-rs | 6/12 |

</details>

### Other public work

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

Private repositories move into this organization only when Bee says they go public. Bee builds this in Plano, Texas, with help from AI teams. The public site is at [beehive-oss.pages.dev](https://beehive-oss.pages.dev). Read how it all fits together on the Cursor forum: [Project-001: the trust layer](https://forum.cursor.com/t/project-001-the-trust-layer/178844) and [CI/CD: the future of DevOps](https://forum.cursor.com/t/honeypot-ci-cd-the-future-of-dev-ops/178849).

## Support the work

Everything here is free. If it helps you, you can [buy Bee a pizza on Buy Me a Coffee](https://buymeacoffee.com/bee805) 🍕. It helps cover the cost of the tools used to build and maintain the work. Bee is also on [X](https://x.com/bee__805).
