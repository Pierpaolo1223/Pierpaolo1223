#### Hi, I'm Pierpaolo 👋

Backend, Distributed Systems & Application Security Engineer.

##### Featured Projects

* **[Inkpad](https://github.com/Pierpaolo1223/inkpad)** — Local-first digital ink notebook built with Rust + Tauri v2, featuring adversarial Git synchronization hardening and zero heavy dependencies.
* **[RustSearch](https://github.com/Pierpaolo1223/rustsearch)** — Lightweight search engine and indexing core written in Rust.

##### Open Source Contributions

- **Linux Kernel** — AF_XDP zero-copy fixes in upstream network drivers:
  - [`5a3d7fad06b5`](https://git.kernel.org/netdev/net/c/5a3d7fad06b5) — Fixed a UMEM buffer leak on `XDP_PASS` in `dpaa2-eth` (`dpaa2_xsk_rx()`), preventing RX queue starvation (`mainline`, `stable`).
  - [`9ad0d7456447`](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=9ad0d7456447497f50f7359ef6c436ac943a5d85) — Removed unintended headroom on CN9K XSK buffers in `octeontx2-pf` (`otx2_refill_pool_ptrs()`), fixing a 128-byte packet read offset (`netdev/net-next`).
* **[rabbitmq/rabbitmq-amqp-python-client](https://github.com/rabbitmq/rabbitmq-amqp-python-client/pulls?q=is%3Apr+author%3APierpaolo1223)** — Code contributions and Pull Requests to the official Python AMQP 1.0 client for RabbitMQ 4.x.
* **[redis/redis#16123](https://github.com/redis/redis/issues/16123)** — Reported and solved unbounded reply amplification (~2.9 GiB RSS / 16s main-thread block) when LIMIT is omitted on BITRANGEINTARRAY (Redis 8.12), leading to accepted documentation updates.
* **[antirez/ds4 (DwarfStar 4)](https://github.com/antirez/ds4/issues?q=is%3Aissue+author%3APierpaolo1223+%22%5BSECURITY%5D%22+in%3Atitle)** — Reported 2 security bugs on Salvatore Sanfilippo's local inference engine (1 resolved/closed, 1 currently in progress).

##### Security Research & Responsible Disclosure
- **[rabbitmq/rabbitmq-server (CVE-2026-144234)](https://github.com/rabbitmq/rabbitmq-server/security/advisories/GHSA-c22p-g5xq-x5jm)** — Discovered and reported a High-severity Cross-Site Request Forgery (CSRF) vulnerability in the Management API via `text/plain` interpretation conflict (CVSS 7.6), patched across RabbitMQ 3.13.x through 4.4.x. [(NVD Record)](https://nvd.nist.gov/vuln/detail/cve-2026-144234)
* Active security audits and coordinated vulnerability disclosures (currently under triage/remediation) affecting major ecosystem tools and platforms, including **RabbitMQ Server**, **CrewAI**, and **PagoPA**.
