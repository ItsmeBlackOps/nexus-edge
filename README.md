# Nexus Edge

A proposal for managing reverse proxying, HTTPS, web hosting and API traffic through one self-hosted configuration, from a single Linux server to a fleet.

**Status — design review.** This repository contains the proposed v1.0 specification dated 18 December 2026. There is no installable software yet. Performance figures in the specification are targets awaiting validation.

[Read the 26-page technical proposal (PDF)](docs/Nexus_Edge_Technical_PRD.pdf) · [Review the feasibility plan](docs/feasibility.md) · [Contribute](CONTRIBUTING.md)

## What would an operator do?

An operator could point a domain at a service, request HTTPS, check the live route and roll back to the last working configuration if a deployment fails. The CLI, dashboard and API would all work with the same configuration.

The proposed design uses a Go control plane and node agent. Envoy is the first candidate to handle traffic. The feasibility study would compare it with Pingora before selecting one engine. The first deployment target is Linux on amd64 and arm64.

## Where review helps most

- **Operators** — Share a routing or migration case the design should handle. Include the expected behavior when an upstream fails.
- **Platform engineers** — Review how a node recovers its last working configuration after a restart. What would prove the intended revision actually serves traffic?
- **Maintainers of upstream projects** — Flag assumptions about a specific version, integration or redistribution requirement.

[Open an issue](https://github.com/ItsmeBlackOps/nexus-edge/issues/new) with a concrete example and a reference to the relevant PRD section.

## License and commercial use

Copyright 2026 ItsmeBlackOps and Nexus Edge contributors.

The original material in this repository, including the technical proposal, is licensed under the [Apache License, Version 2.0](LICENSE). Individuals and companies may use, adapt and redistribute it, including commercially, subject to the license terms. You may build your own implementation. You do not have to publish your modifications.

When redistributing, include the license, identify modified files and preserve applicable notices as described in Section 4. The license includes a limited contributor patent grant under Section 3. Third-party projects referenced in the proposal retain their own licenses. No third-party software is bundled here.

The PDF records the original proposal. Its pending license decision concerns the planned software. This repository's license applies to the published proposal now.
