# Work items

Draft work plan for the Multicast Community Group after its reopening in December 2026. It is for discussion and records no group decisions; items become group work through the group's decision process. Open questions are marked **Question**. Volunteers to edit any item are welcome.

This plan follows the scope of the group's [2021 charter](https://w3c-cg.github.io/multicast-cg/multicast-cg-charter.html), which limits Specifications to its listed deliverables: in Phase 1, a proposal to extend WebTransport with a multicast receive capability; in Phase 2, extensions to other specifications, including HTML's `download` attribute, Fetch, and WebRTC for conferencing with a central server. Other work can produce non-normative reports, such as use cases, requirements and guidance. Defining network protocols for multicast transport or routing is out of scope; that is IETF work.

**Question:** does the group continue under the 2021 charter, or adopt an updated one? The group's description on its [home page](https://www.w3.org/community/multicast/) also covers QUIC multicast, Media over QUIC and multicast-to-HTTP gateways (items 2 to 4), which the 2021 charter's mission does not mention.

The states of IETF documents were checked on 2026-12-08 and are listed under [IETF references](#ietf-references). Internet-Drafts are work in progress, and no working group has adopted the individual drafts listed. The table is background for discussion. It does not change the lists the 2021 charter refers to, [consensus-dependency-specs.md](consensus-dependency-specs.md) and [consensus-transport-protocols.md](consensus-transport-protocols.md), which change only by group consensus.

## 1. Receive-only multicast API

An explainer, then a Specification, for an API that lets web applications receive source-specific multicast (SSM). Phase 1 of the 2021 charter describes this deliverable as an extension to WebTransport; the first question below asks whether a separate interface would fit.

* Topics: receive only; permission and consent; security and privacy (item 5); fallback where multicast is unavailable; native multicast and AMT interworking (RFC 7450, RFC 8777, RFC 9706).
* **Question:** is the API an extension to WebTransport, as Phase 1 describes, or a separate interface? Either can be explored in an explainer, but publishing a separate interface as a Specification would likely need a charter amendment (a 30-day vote with 2/3 of the votes cast).
* **Question:** which explainer does the group start from? The 2021 charter suggests the early Multicast Receive API proposal and implementation (see [prior art](#prior-art-2021-2022)) as a starting point for incubation; other explainers can be contributed. Under the charter, participants make their contributions in the GitHub repository the group uses for a document.
* **Question:** how does an application learn a channel's source, group and metadata? The [2021 work plan](https://github.com/w3c-cg/multicast-cg/blob/db7383584d8ba793c6df09bfb14eb9f732fc4966/WORK.md) considered DORMS, now parked, and a new DNS record type, which would be IETF work.

## 2. QUIC multicast and WebTransport

How user agents could support the multicast extensions to QUIC proposed at the IETF, and what that would need from the WebTransport API, in coordination with the W3C WebTransport Working Group.

* IETF: two individual drafts propose multicast for QUIC (draft-jholland-quic-multicast, draft-navarre-quic-flexicast). The QUIC WG has adopted neither, and its charter does not mention multicast. The [SQUAD](https://datatracker.ietf.org/group/squad/about/) BoF (Scalable QUIC-Assisted Distribution), which was not intended to form a working group, met at IETF 127 on 2026-11-16; its BoF request lists mandating a browser API as out of scope. Follow-up continues on quic@ietf.org.
* W3C: [WebTransport](https://www.w3.org/TR/webtransport/) is a Candidate Recommendation Snapshot (2026-07-30). The IETF WEBTRANS protocol drafts are in working group last call.
* **Question:** can a WebTransport session carry multicast QUIC channels, or does multicast need its own interface? A separate interface raises the charter question in item 1.
* **Question:** what must a user agent verify before it delivers data from a multicast channel to a page?

## 3. Receiving Media over QUIC via multicast

How user agents could receive Media over QUIC (MoQ) delivered over multicast. Expected output: use cases and requirements. A Specification for it would have to be part of the Phase 1 WebTransport extension; otherwise it would need a charter amendment.

* IETF: the MOQ charter does not mention multicast, and no working group has adopted a draft on MoQ over multicast. Three individual drafts by this group's chair cover multicast delivery and discovery, forward error correction, and signed digest manifests. They are listed for information; the group has not discussed them, and other proposals are welcome. A SQUAD presentation at IETF 127 discussed [MoQ over multicast QUIC](https://datatracker.ietf.org/meeting/127/materials/slides-127-squad-benefits-and-challenges-of-moq-over-multicast-quic-00) (slides only).
* **Question:** which paths should a user agent support: SSM, natively or through AMT; a multicast QUIC channel (item 2); or both?
* **Question:** what does a user agent need from a MoQ catalog to choose between multicast and unicast delivery?

## 4. Multicast-to-HTTP gateways, Fetch and HTML downloads

Use cases and requirements for delivering HTTP objects to unmodified clients through multicast-to-HTTP gateways, and for how Fetch and HTML downloads (Phase 2) could use multicast.

* Example: DVB-MABR, [ETSI TS 103 769 V1.2.1](https://www.etsi.org/deliver/etsi_ts/103700_103799/103769/01.02.01_60/ts_103769v010201p.pdf) (2024-11), "Adaptive media streaming over IP multicast". Its multicast gateway can sit in a network edge device, a home gateway or the terminal, and the content playback function behaves as a normal adaptive bitrate player. It includes an HTTP-based repair protocol and profiles of HTTP digest fields and HTTP message signatures.
* Related RFCs and drafts: ROUTE, MSYNC, HTTP over multicast QUIC, multicast URLs, and the transport protocols in the 2021 list (FLUTE, FCAST, NORM, RTP).
* **Question:** does a user agent need to know that a response came through a gateway, for example to check its integrity?
* **Question:** should Fetch and HTML downloads expose multicast to pages, or let user agents use it without involving the page?
* **Question:** Phase 2 also lists WebRTC for conferencing with a central server. Does anyone want to work on it?

## 5. Security, privacy, consent, congestion control and authentication

Security and privacy considerations for multicast receive in user agents: consent and permission, what joining a group reveals, authentication of multicast data, and congestion control enforced by the user agent.

* IETF: draft-ietf-mboned-multicast-security is the MBONED working group document that continues draft-krose-multicast-security, which the 2021 dependency list cited. AMBI (authentication) and CBACC (congestion control) are parked and expired; MBONED dropped both milestones on 2026-03-27. RFC 8085 includes guidance on congestion control for multicast. An individual draft by this group's chair proposes signed digest manifests for datagram authentication; it is listed for information, the group has not discussed it, and other proposals are welcome.
* **Question:** with AMBI and CBACC parked, which authentication and congestion control should a user agent require before it delivers multicast data?
* **Question:** what consent model fits multicast receive, given that the network sees a host join a group?

## 6. Implementation and testing guidance

Guidance for implementers, and a Web Platform Tests (WPT) plan for the API in item 1. Test suites would use the same license as WPT, as the 2021 charter states.

* Primers: a current getting-started primer (the 2021 one is out of date), and guides on building and on an example application.
* Notes on network and home-gateway behavior that affects multicast receive: known problems and working configurations. Following the 2021 charter, such notes should not unduly highlight specific vendors.
* **Question:** how can WPT test multicast receive without a multicast-capable network, for example with a local sender or a test AMT relay?
* **Question:** which implementations will the group test against?

## 7. Liaisons

* W3C: [WebTransport WG](https://www.w3.org/groups/wg/webtransport/) (item 2); [Media WG](https://www.w3.org/groups/wg/media/) and [Media & Entertainment IG](https://www.w3.org/groups/ig/me/) (items 3, 4); [WebRTC WG](https://www.w3.org/groups/wg/webrtc/) (Phase 2).
* IETF: [MBONED](https://datatracker.ietf.org/wg/mboned/about/) (items 1, 5); [QUIC](https://datatracker.ietf.org/wg/quic/about/) and the SQUAD follow-up (item 2); [WEBTRANS](https://datatracker.ietf.org/wg/webtrans/about/) (item 2); [MOQ](https://datatracker.ietf.org/wg/moq/about/) (item 3); [MOPS](https://datatracker.ietf.org/wg/mops/about/) (TreeDN).
* WHATWG: [Fetch](https://fetch.spec.whatwg.org/) and [HTML](https://html.spec.whatwg.org/) (item 4).
* Three groups the 2021 charter lists as liaisons have closed: the Web & Networks IG, the Web Ecology CG and the Web We Can Afford CG.
* **Question:** which liaisons need a named contact, and what should the group ask each of them first?

## IETF references

| Document | State on 2026-12-08 | Items |
|---|---|---|
| [RFC 4607](https://www.rfc-editor.org/rfc/rfc4607) Source-Specific Multicast | Proposed Standard, August 2006 | 1 |
| [RFC 9776](https://www.rfc-editor.org/rfc/rfc9776) IGMPv3, [RFC 9777](https://www.rfc-editor.org/rfc/rfc9777) MLDv2 | Internet Standards (STD 100, STD 101), March 2025 | 1 |
| [RFC 7450](https://www.rfc-editor.org/rfc/rfc7450) AMT | Proposed Standard, February 2015; updated by RFC 8777 and RFC 9601 | 1, 3 |
| [RFC 8777](https://www.rfc-editor.org/rfc/rfc8777) DRIAD (AMT relay discovery) | Proposed Standard, April 2020 | 1 |
| [RFC 9706](https://www.rfc-editor.org/rfc/rfc9706) TreeDN | Informational (MOPS), January 2025 | 1, 3 |
| [draft-ietf-mboned-dorms-08](https://datatracker.ietf.org/doc/draft-ietf-mboned-dorms/) DORMS | MBONED document, parked since 2026-07-31; expired 2026-04-20; its MBONED milestone is still listed as open | 1 |
| [draft-ietf-mboned-mnat-01](https://datatracker.ietf.org/doc/draft-ietf-mboned-mnat/) MNAT | MBONED document, dead since 2025-10-16; expired 2022-09-08 | 1 |
| [RFC 9000](https://www.rfc-editor.org/rfc/rfc9000) QUIC, [RFC 9221](https://www.rfc-editor.org/rfc/rfc9221) QUIC datagrams | Proposed Standards, May 2021 and March 2022 | 2 |
| [draft-jholland-quic-multicast-09](https://datatracker.ietf.org/doc/draft-jholland-quic-multicast/) | Individual draft, intended Experimental; not adopted by the QUIC WG; expires 2027-01-07 | 2, 3 |
| [draft-navarre-quic-flexicast-03](https://datatracker.ietf.org/doc/draft-navarre-quic-flexicast/) | Individual draft, intended Experimental; extends Multipath QUIC ([RFC 10069](https://www.rfc-editor.org/rfc/rfc10069), November 2026); not adopted; expires 2027-03-18 | 2 |
| WEBTRANS [overview-14](https://datatracker.ietf.org/doc/draft-ietf-webtrans-overview/), [http3-17](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http3/), [http2-16](https://datatracker.ietf.org/doc/draft-ietf-webtrans-http2/) | Working group documents in WG Last Call, intended Proposed Standard; expire 2027-05-06 | 2 |
| [draft-ietf-moq-transport-23](https://datatracker.ietf.org/doc/draft-ietf-moq-transport/) | MOQ working group document; expires 2027-05-06 | 3 |
| [draft-ramadan-moq-multicast-03](https://datatracker.ietf.org/doc/draft-ramadan-moq-multicast/) | Individual draft by this group's chair, intended Standards Track; not adopted; expires 2027-05-25 | 3 |
| [draft-ramadan-moq-fec-multicast-01](https://datatracker.ietf.org/doc/draft-ramadan-moq-fec-multicast/) | Individual draft by this group's chair, intended Standards Track; not adopted; expires 2027-05-25 | 3 |
| [draft-ramadan-mboned-mcast-manifest-02](https://datatracker.ietf.org/doc/draft-ramadan-mboned-mcast-manifest/) | Individual draft by this group's chair, intended Standards Track; not adopted; expires 2027-05-25 | 3, 5 |
| [RFC 9223](https://www.rfc-editor.org/rfc/rfc9223) ROUTE | Informational, Independent Submission, April 2022 | 4 |
| [draft-bichot-msync-21](https://datatracker.ietf.org/doc/draft-bichot-msync/) MSYNC | Individual draft, intended Informational; in no stream since leaving the Independent Submission stream on 2024-09-20; expires 2027-05-31 | 4 |
| [draft-pardue-quic-http-mcast-11](https://datatracker.ietf.org/doc/draft-pardue-quic-http-mcast/) HTTP over multicast QUIC | Individual draft; expired 2023-01-05 | 4 |
| [draft-singer-appsawg-mcast-url-00](https://datatracker.ietf.org/doc/draft-singer-appsawg-mcast-url/) multicast URLs | Individual draft; expired 2015-04-19 | 4 |
| [RFC 6726](https://www.rfc-editor.org/rfc/rfc6726) FLUTE, [RFC 6968](https://www.rfc-editor.org/rfc/rfc6968) FCAST, [RFC 5740](https://www.rfc-editor.org/rfc/rfc5740) NORM, [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) RTP | Proposed Standard (2012), Experimental (2013), Proposed Standard (2009), Internet Standard STD 64 (published 2003) | 4 |
| [draft-ietf-mboned-multicast-security-02](https://datatracker.ietf.org/doc/draft-ietf-mboned-multicast-security/) | MBONED working group document, intended Informational; expires 2027-04-29. It continues draft-krose-multicast-security, which expired on 2025-11-08 | 5 |
| [draft-ietf-mboned-ambi-05](https://datatracker.ietf.org/doc/draft-ietf-mboned-ambi/) AMBI | MBONED document, parked since 2026-03-12; expired 2026-04-20; milestone dropped | 5 |
| [draft-ietf-mboned-cbacc-06](https://datatracker.ietf.org/doc/draft-ietf-mboned-cbacc/) CBACC | MBONED document, parked since 2026-03-12; expired 2026-04-20; milestone dropped | 5 |
| [RFC 8085](https://www.rfc-editor.org/rfc/rfc8085) UDP Usage Guidelines | BCP 145, March 2017 | 5 |
| [RFC 8826](https://www.rfc-editor.org/rfc/rfc8826) Security Considerations for WebRTC | Proposed Standard, January 2021; cited by the 2021 dependency list as a model for a multicast security document | 5 |

## Prior art (2021-2022)

The gaps below come from the [2021 work plan](https://github.com/w3c-cg/multicast-cg/blob/db7383584d8ba793c6df09bfb14eb9f732fc4966/WORK.md). None of these repositories is archived; the dates are their last pushes.

* The WICG [MulticastReceiver API proposal](https://discourse.wicg.io/t/proposal-multicastreceiver-api/3939), with an [explainer and demo page](https://github.com/GrumpyOldTroll/wicg-multicast-receiver-api) (2021-08).
* A [Chromium demo fork](https://github.com/GrumpyOldTroll/chromium_fork) (2022-05). In 2021 it did not yet implement the security model; the 2021 work plan listed authentication, automated tests, coverage reports and fuzzing as missing.
* [libmcrx](https://github.com/GrumpyOldTroll/libmcrx), the receive library the fork uses (2022-06). The 2021 work plan listed ports to other operating systems, distribution packaging and a test suite as missing.
* The [getting-started primer](primers/01-getting-started.md) (2021), for receiving multicast in a lab browser from local senders or through AMT relays.
