---
title: "Moon MCHN: the path towards post-quantum encryption"
date: 2026-12-10
description: |
  Frontier AI labs found weaknesses in elliptic curve cryptography, so we can no longer assume classical encryption is secure. I reviewed Moon MCHN to assert what is safe today, what is not, and what I plan to address.
tags:
  - moonmchn
  - microvm
  - security
  - ai
  - rust
  - open source
keywords:
  - "Moon MCHN"
  - "MicroVM"
  - "AI Agents"
  - "Sandbox"
  - "Post-Quantum Cryptography"
  - "Elliptic Curve Cryptography"
  - "ML-KEM"
  - "X25519MLKEM768"
  - "TLS"
  - "Zero Trust"
  - "Roadmap"
  - "Developer Security"
  - "Rust"
  - "Open Source"
---
For years, the transition to post-quantum (PQ) encryption was tied to the distant horizon of a large quantum computer. That deadline has now shifted to December 2026:

- **Dec 2.** The NSA advises owners of national security systems to ["immediately accelerate"](https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/) their transition to post-quantum algorithms.
- **Dec 3.** Cloudflare has [moved its target](https://thenextweb.com/news/cloudflare-post-quantum-2027-project-quantum-leap) from 2029 to the end of 2027.
- **Dec 5.** Anthropic and OpenAI independently discovered cryptographic vulnerabilities while testing unreleased AI models. The NY Times [reports](https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185) a "serious mathematical attack" on elliptic curve cryptography that does not require a quantum computer.
- **Dec 8.** Anthropic has [prohibited the use of Claude](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/) for research aimed at breaking widely used cryptography.

The severity and impact of the attack remain unknown. Both labs state there is no immediate threat to the public and that post-quantum standards are unaffected.

However, elliptic curves secure nearly all TLS connections. Given the current information asymmetry, **we can no longer assume classical encryption is secure.**

I have reviewed Moon MCHN to assess its current security: what is safe today, what is not, and what I plan to address.

## Where Moon MCHN Stands Today

- **Machines (VMs) are ahead.** The default image includes OpenSSL 3.5, which prioritizes PQ for every HTTPS connection your machine initiates. For example, when Nix downloads a package from `cache.nixos.org`, the connection is protected. If you use a different image, its TLS library determines the encryption offered.
- **The egress filter is ready for future stronger encryption.** It reads the server name from the initial connection message (the hello). A PQ hello is 1,544 bytes, compared to 310 bytes for a classical one. The filter already supports hellos up to 8,192 bytes to accommodate future, stronger encryption.
- **Image hashes remain secure.** Moon MCHN pins images by their `sha256` digest, which does not rely on elliptic curves.
- **Moon MCHN's own connections lag behind.** Connections it initiates from your computer to download images use only classical key exchanges. Currently, this is not an issue since Moon MCHN works only with public image repositories. This would have been problematic if private repositories were already supported, as current encryption vendors do not offer PQ (see below).
- **Signatures remain classical throughout.** Signatures verify identity and provenance, but all signatures in Moon MCHN rely on classical keys: TLS certificates, image and release signatures, git tags, and the key used by the default image to trust the Nix cache. As a result, connections from your machine are only partially secure: the PQ key exchange protects confidentiality, but a classical certificate still authenticates the server. This depends on vendors too (see below).

## Where Moon MCHN Will Land

I will prepare Moon MCHN for PQ across all connections. Each connection **will offer PQ first and fall back to classical encryption during the transition period**.

This begins with current features, such as the lookup that converts an image tag into a digest. Private images are not yet supported, but when introduced, their credentials will use PQ from the outset.

The same approach applies to the [roadmap](https://github.com/galaxyloop-labs/moonmchn/blob/main/docs/ROADMAP.md): VPN, SSL certificates, secrets, and backups will all implement PQ. While I prepare Moon MCHN, upstream providers need to change too. A client can only offer PQ: the server must accept it. As of December 2026, some don't:

- **GitHub's registry does not accept PQ.** The default image is hosted there.
- **Docker Hub's layer host supports only TLS 1.2.** PQ key exchange requires TLS 1.3.
- **Signatures do not yet support PQ.** They are awaiting updates from Sigstore, Nix, and certificate authorities. Chrome will [stop trusting](https://www.bleepingcomputer.com/news/security/anthropic-blocks-ai-assisted-cryptanalysis-amid-fears-of-ecc-weakness/) certificate authorities using ECDSA P-256 keys on March 15, 2027.

## Post Quantum First

Moon MCHN is advancing toward full Post Quantum (PQ) encryption, but this requires ecosystem-wide collaboration. During the transition, **Moon MCHN will offer PQ first and fall back to classical encryption**. **Future features that do not depend on vendors will support only PQ.**

If you identify any security issues, please report them privately as outlined in [SECURITY.md](https://github.com/galaxyloop-labs/moonmchn/blob/main/docs/SECURITY.md).
