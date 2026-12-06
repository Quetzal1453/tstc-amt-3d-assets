# REF-08 Browser Library Pins with Integrity Hashes

Bot-facing file for the CBT, video and art builder bots. Plain lines only. Built Dec 6, 2026.
Why: a pinned version and an integrity hash mean every CBT loads the exact same file, and the browser refuses it if the file was changed.
How the hashes were made: each file was taken from the package's official npm tarball (registry.npmjs.org) on Dec 6, 2026, and hashed with SHA-384. jsDelivr serves npm files unchanged, so the hash matches the address below. The hashes were not tested in a live page yet; check one page in BoodleBox preview before rollout.
Student-lab license rule: only MIT, Apache-2.0, ISC or CC0. Anything else is marked.

## How to load a library in a CBT page
Write a script tag with three attributes: src set to the address, integrity set to the hash, crossorigin set to anonymous.
For a stylesheet, write a link tag with rel stylesheet, href set to the address, the same integrity and crossorigin attributes.
Never use a version range or the word latest. Use only the exact versions below.

## Pins

| Library | Version | License | Use | Address | Integrity hash | Size |
|---|---|---|---|---|---|---|
| Mermaid | 12.4.1 | MIT | Flow charts, sequence and state diagrams | https://cdn.jsdelivr.net/npm/mermaid@12.4.1/dist/mermaid.min.js | sha384-z0cuOi4jvuyyFKlaE/uufTDT1IuX+FasUgwIYWcQpTQbzihEruzZs4waB7YMxREO | 5.8 MB, heavy |
| KaTeX (script) | 0.19.1 | MIT | Math formulas in shop math lessons | https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex.min.js | sha384-a1WQdjRj162i159OYq041X6I4K8NenkrI09LlPmiHg0YOb7CR+wJOraXwK9abpnE | 273 KB |
| KaTeX (styles) | 0.19.1 | MIT | Needed with the KaTeX script | https://cdn.jsdelivr.net/npm/katex@0.19.1/dist/katex.min.css | sha384-WwGtaC6ywCHxA5cstpj/3+xIZvTez8dq2IcBQaXRkenHZ7FVVq1ZROtURwfbtTlG | 25 KB |
| Chart.js | 4.6.3 | MIT | Gauges, charts, data lab graphs | https://cdn.jsdelivr.net/npm/chart.js@4.6.3/dist/chart.umd.min.js | sha384-15+MaZPOQzB6LgzespevqKOM2SRE6r5627BhWsFOtm0OQQS0adbw35Gsmt3mxPVE | 222 KB |
| Able Player (script) | 5.0.0 | MIT | Accessible video player with captions and transcript | https://cdn.jsdelivr.net/npm/ableplayer@5.0.0/build/ableplayer.min.js | sha384-RmzPTW2PV7jxDlzcABEfU2qI7Snz4Enr6ljRCxqmKVjN+ofj5bpiv32lNeeoboZZ | 402 KB |
| Able Player (styles) | 5.0.0 | MIT | Needed with the Able Player script | https://cdn.jsdelivr.net/npm/ableplayer@5.0.0/build/ableplayer.min.css | sha384-vk1x1wN55ql1lNTQXquRKXiOiaSW0rNLjg7aFRqC/H/5vQ1G6ye9eGXNLeyE5x6w | 25 KB |
| webvtt-parser | 2.2.0 | CC0-1.0 | Check caption files for errors | https://cdn.jsdelivr.net/npm/webvtt-parser@2.2.0/parser.js | sha384-toXbLS7BGqpGZrb6FGyox6k+sISXqj/hcGKTMVs52veryc6bgmIGZB7Ns46dMYIG | 28 KB |
| gifenc (module) | 1.0.3 | MIT | Make an animated GIF from a canvas in the page | https://cdn.jsdelivr.net/npm/gifenc@1.0.3/dist/gifenc.esm.js | sha384-P7/5O5/b1yQQnqgcqktjBKyP5irxx5L0p6ft3eD1i3ASjVm03RkbLOmZkKr6qFHb | 9 KB |
| Lucide icons | 1.88.0 | ISC | Interface icons | https://cdn.jsdelivr.net/npm/lucide@1.88.0/dist/umd/lucide.min.js | sha384-o6FXhuZPtHyHq8dTDlMKcfaSO4T+4d3NeX02xDZNTUExIiFJyVhcp0IPJDY7WpIz | 522 KB |

## Watch list (do not use in student labs without Carlos's OK)

| Library | Version | License | Why it is on the watch list |
|---|---|---|---|
| mp4-muxer | 5.2.2 | MIT | npm marks it deprecated. Its author points to Mediabunny, which is MPL-2.0 and outside the student-lab license rule. Hash if needed: sha384-facaCk61vrPnP06GugWzp+qxQd54szc/tY0CmOuHnyVlgJbZsvP03XsJ4UjHQtGk for https://cdn.jsdelivr.net/npm/mp4-muxer@5.2.2/build/mp4-muxer.mjs |
| wavesurfer.js | 8.1.1 | BSD-3-Clause | Good audio waveform tool, but BSD-3 is not on the student-lab license list. Hash if approved: sha384-eoqasE421vt5hO2BZKrVlSymBWPClEaSrtib6osaEErMvtwci5OvQJ4f8o7k/haE for https://cdn.jsdelivr.net/npm/wavesurfer.js@8.1.1/dist/wavesurfer.min.js |
| Video.js | 10.8.0 | Apache-2.0 | Version 10 is a new rewrite with a different file layout. Use Able Player until a page is tested with it. |

Three.js and 3D asset pins are kept by the 3D bot files (TJS series). They are not repeated here.
