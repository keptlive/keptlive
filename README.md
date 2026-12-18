### Matthew Broudy (`keptlive`)

I build self-hosted civic infrastructure that small towns can own and keep running, and experiment with transparent, user-controlled small machine learning models for social media and news.

**Civic infrastructure (local communities)**

Live in Croton-on-Hudson at [croton.forum](https://croton.forum) and [croton.news](https://croton.news). Zero third-party trackers, zero SaaS auth lock-in, designed to run on a single modest CPU server.

- [community-forum](https://github.com/keptlive/community-forum) — deliberation hub built on Polis: anonymous statement voting, topic notifications, optional WhatsApp bridge, and a built-in OIDC provider so towns do not depend on Auth0.
- [polis](https://github.com/keptlive/polis) — minimal AGPL-3.0 fork of Polis stripping third-party analytics and external fonts for local deployments.
- [community-calendar](https://github.com/keptlive/community-calendar) — self-hosted town events calendar with pluggable feed collectors, natural-language civic search, and local-only OCR for reading photographed flyers ([live](https://croton.forum/calendar)).
- [community-petitions](https://github.com/keptlive/community-petitions) — attributed community petitions signed online or on printable paper sheets, with in-browser redaction before publishing ([live](https://croton.forum/petitions)).
- [community-notify](https://github.com/keptlive/community-notify) — zero-dependency passwordless email and Web Push notifications for small community sites.

**Wildroot: transparent, controllable ML & experimental browser**

Maintainer of [@wildroot-io](https://github.com/wildroot-io). [Wildroot](https://wildroot.io) is a live civic experiment in transparent, controllable machine learning for social media and news: fine-tuned 300M-parameter CPU models that read Bluesky and Mastodon posts without engagement ranking, enforce real-time opt-outs, and publish an open [model report card](https://wildroot.io/model/) and [live numbers](https://wildroot.io/numbers/). We also built the experimental [Wildroot Browser](https://wildroot.io/browser/) ([Linux & Windows downloads](https://wildroot.io/download/)) with decentralized Handshake SPV + DANE identity, IPFS/Arweave/Sia storage, and one-click publishing of decentralized websites across protocols.

- [localmail](https://github.com/wildroot-io/localmail) — read-only Gmail reader that sorts mail on your own CPU with two fine-tuned 33M ONNX models; no mail leaves the machine.
- [Hugging Face (`bpmatt`)](https://huggingface.co/bpmatt) — open small models (17M–3.7B ONNX/GGUF) built for ordinary CPUs and phones: on-device assistant command router & 350M extractor, 33M email triage models, 17M reranker, and distilled ARM chat models.
- [wildroot-web3-resolution](https://github.com/wildroot-io/wildroot-web3-resolution) — written specification and reference implementation for verifiable name resolution across Handshake (SPV + DANE/DNSSEC), ICANN ODoH, IPFS, Arweave, ENS, Nostr, AT Protocol, and Tor.
- Also in [@wildroot-io](https://wildroot-io.github.io): [hns-odoh](https://github.com/wildroot-io/hns-odoh), [hns-nostr](https://github.com/wildroot-io/hns-nostr), [hns-relay](https://github.com/wildroot-io/hns-relay), [sia-ipfs-bridge](https://github.com/wildroot-io/sia-ipfs-bridge), [handshake-apps](https://github.com/wildroot-io/handshake-apps), [searchgate](https://github.com/wildroot-io/searchgate).

**Other open tools**

- [contextwire-mcp](https://github.com/keptlive/contextwire-mcp) — archived legacy MCP repository for web search and cited extraction (hosted service at [contextwire.dev](https://contextwire.dev)).
- [vin-mcp](https://github.com/keptlive/vin-mcp) — offline U.S. VIN decoder with a local NHTSA vPIC database and 26 documented rule corrections ([mcp.vin](https://mcp.vin)).
- [cx-bridge](https://github.com/keptlive/cx-bridge) — zero-dependency CLI and MCP bridge across coding agents.
- [systems-modeler](https://github.com/keptlive/systems-modeler) — experimental browser system-dynamics modeler with 1,000 XMILE models ([stockandflow.live](https://stockandflow.live)); also contributing upstream to [Simlin](https://simlin.com).

Portfolio & live demos: [kept.live](https://kept.live)
