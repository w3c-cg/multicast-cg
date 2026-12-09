# Multicast Community Group

Repository for the Multicast Community Group

See also the following resources:

* [Home Page](https://www.w3.org/community/multicast/)
* [Public Mailing List archive](https://lists.w3.org/Archives/Public/public-multicast/)

## About

The Multicast Community Group provides an open forum for interoperable standards and implementation work on multicast delivery to web clients and applications. It focuses on:

* receive-only source-specific multicast (SSM);
* browser APIs and their permission, consent, security and privacy models;
* how user agents enforce authentication and congestion control;
* interworking with native multicast, Automatic Multicast Tunneling (AMT) and other networks.

It also looks at:

* how user agents could support the multicast extensions to QUIC proposed at the IETF, and what that would need from the WebTransport API, in coordination with the WebTransport Working Group;
* how user agents could receive Media over QUIC delivered over multicast;
* use cases and requirements for delivering HTTP objects to unmodified clients through multicast-to-HTTP gateways, as in DVB-MABR, and for how Fetch and HTML downloads could use multicast.

The group will document use cases, identify requirements, and develop proposals and implementation or testing guidance, in coordination with relevant W3C and IETF groups and the WHATWG. It will not define network protocols for multicast transport or routing, which stay with the IETF.

This summary follows the group's description on its [home page](https://www.w3.org/community/multicast/).

## Status

Closed on 2023-12-11 and reopened in December 2026, with Omar Ramadan as chair. Whether the group continues under its 2021 charter or adopts an updated one is an open question for the group; see [WORK.md](WORK.md).

## How to participate

* With a (free) W3C account login, you can [join the community group](https://www.w3.org/community/multicast/join).
* Contributions to the group's Specifications are made under the [W3C CLA](https://www.w3.org/community/about/agreements/cla/), and substantive contributions require joining the group. See [CONTRIBUTING.md](CONTRIBUTING.md) and [LICENSE.md](LICENSE.md).
* Technical work happens in this repository's [issues](https://github.com/w3c-cg/multicast-cg/issues) and pull requests.
* The group's mailing list is public-multicast@w3.org ([archive](https://lists.w3.org/Archives/Public/public-multicast/)).

## Current work

[WORK.md](WORK.md) is the draft work plan: proposed work items, the state of related IETF work, and open questions. Items become group work only through the group's decision process.

The two lists the 2021 charter keeps in this repository, [consensus-dependency-specs.md](consensus-dependency-specs.md) (IETF dependencies) and [consensus-transport-protocols.md](consensus-transport-protocols.md) (transport protocols recommended for consideration), were last updated in 2021. WORK.md gives the current state of the IETF documents they cite.

## Historical

* [Previous Multicast Community Group Charter](https://w3c-cg.github.io/multicast-cg/multicast-cg-charter.html)

Materials from the group's earlier activity, 2021-2022:

* The [meeting log](meetings/README.md), with minutes, videos and slides from June 2021 to September 2022.
* The [2021 work plan](https://github.com/w3c-cg/multicast-cg/blob/db7383584d8ba793c6df09bfb14eb9f732fc4966/WORK.md), which the current WORK.md replaces.
* The [getting-started primer](primers/01-getting-started.md) from 2021. Some of its links no longer work.
* The earlier prototype: a [Chromium fork](https://github.com/GrumpyOldTroll/chromium_fork) built on the [libmcrx](https://github.com/GrumpyOldTroll/libmcrx) receive library, and the [explainer and demo page](https://github.com/GrumpyOldTroll/wicg-multicast-receiver-api) for the WICG [MulticastReceiver API proposal](https://discourse.wicg.io/t/proposal-multicastreceiver-api/3939). See [prior art](WORK.md#prior-art-2021-2022) in WORK.md.

Thanks to Jake Holland, the group's previous chair, for its charter and earlier work.

## Code of Conduct

The Multicast CG operates under the [W3C Code of Conduct](https://www.w3.org/policies/code-of-conduct/).
