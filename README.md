# template-service

This repo is an empty scaffold. There is nothing to copy yet: it holds a README, a LICENSE, a NOTICE and a one-line `.github/CODEOWNERS` (`* @platform-factory/platform`), and GitHub does not mark it as a template repository.

It was designed to become the create-repo-from-template golden path for new services: the skeleton a team clones so a new service is born conforming rather than retrofitted — the per-repo layout plus its own CLAUDE.md pointing at central knowledge (see the design seed's [`docs/design/knowledge-as-code.md`](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/design/knowledge-as-code.md)). Of the central knowledge it would point at, one skill and its freshness check were built, in [`platform-knowledge`](https://github.com/platform-factory/platform-knowledge), now an archived record. The agent layer that knowledge was to serve is not pursued ([ADR-0025](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/adr/0025-the-agent-layer-is-not-pursued.md)).

## Part of the Platform Factory

This repo is one of the 14 in the `platform-factory` GitHub organisation,
which together hold the **Platform Factory** pattern's design seed and its
reference implementation. The design seed — pattern docs, ADRs, and the
build plan — lives at [https://github.com/platform-factory/platform-factory-concept](https://github.com/platform-factory/platform-factory-concept).

Platform Factory was designed and written by **Ronak Patel**
([thecloudgeek LLC](https://github.com/thecloudgeek)). Licensed Apache-2.0 —
the attribution to keep is in [NOTICE](NOTICE).

## Status

**Status, 2026-11-28:** scaffold, with nothing to copy. No milestone has
built it ([milestones](https://github.com/platform-factory/platform-factory-concept/blob/main/docs/GLOSSARY.md)):
M1, M2, M2b and M3 closed without it.
No ADR or build-log entry in the design seed names a milestone that
builds it.
*2026-11-29:* M4 closed without it too: it was dropped before its first
agent pull request on `svc-hello`.
