# Binary Sessions Papers

Research papers and specifications on the session layers under binary protocols: login, heartbeats, sequence numbers, gap detection and retransmission, and how session state machines are specified, generated, learned and checked.

## SoupBinTCP

Nasdaq. Version 3.00.

https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/soupbintcp.pdf

SoupBinTCP is a lightweight point-to-point protocol, built on top of TCP/IP sockets that allow delivery of a set of sequenced messages from a server to a client in real-time.

[soupbintcp.pdf](soupbintcp.pdf)

## MoldUDP64 Protocol Specification

Nasdaq. V 1.00.

https://www.nasdaqtrader.com/content/technicalsupport/specifications/dataproducts/moldudp64.pdf

MoldUDP64 is a networking protocol that allows efficient and scalable transmission of data messages in a “one transmitter to many listeners” scenario.

[moldudp64.pdf](moldudp64.pdf)

## Simple Open Framing Header Technical Specification

FIX Protocol Ltd.. Version 1.0 – Draft Standard – September 6, 2016.

https://www.fixtrading.org/standards/sofh/

FIX Simple Open Framing Header (SOF Header) permits message processors, such as network protocol analyzers and heterogeneous communication gateways, to determine an application message boundary and the encoding of a message without having to decode each message.

[Simple Open Framing Header - Draft Standard v1.0.pdf](Simple%20Open%20Framing%20Header%20-%20Draft%20Standard%20v1.0.pdf)

## FIX Performance Session Layer Technical Specification

FIX Protocol Ltd.. Version 1.1 – Draft Standard – April 18, 2019.

https://www.fixtrading.org/standards/fixp/

FIX Performance Session Layer (FIXP) is a "lightweight point-to-point protocol" introduced to provide an open industry standard for high performance computing requirements currently encountered by the FIX Trading Community.

[FIXP-Technical-Draft-Standard-v1.1.pdf](FIXP-Technical-Draft-Standard-v1.1.pdf)

## FIX Simple Open Framing Header Technical Specification

FIX Protocol Ltd.. Version 1.1 Release Candidate 1, September 2019.

https://www.fixtrading.org/standards/sofh/

The FIX High Performance Working Group set about defining a set of additional concrete encodings.

[Simple-Open-Framing-Header-Technical-Specification-v1.1-RC1.pdf](Simple-Open-Framing-Header-Technical-Specification-v1.1-RC1.pdf)

## PGM Reliable Transport Protocol Specification

T. Speakman and others. IETF RFC 3208 (Experimental), December 2001.

https://www.rfc-editor.org/info/rfc3208

Pragmatic General Multicast (PGM) is a reliable multicast transport protocol for applications that require ordered or unordered, duplicate-free, multicast data delivery from multiple sources to multiple receivers.

## NACK-Oriented Reliable Multicast (NORM) Transport Protocol

B. Adamson, C. Bormann, M. Handley and J. Macker. IETF RFC 5740, November 2009.

https://www.rfc-editor.org/info/rfc5740

This document describes the messages and procedures of the Negative-ACKnowledgment (NACK) Oriented Reliable Multicast (NORM) protocol.

## A Readable TCP in the Prolac Protocol Language

Eddie Kohler, M. Frans Kaashoek and David R. Montgomery. SIGCOMM '99.

https://pdos.csail.mit.edu/papers/prolac:sigcomm99/paper.pdf

Prolac is a new statically-typed, object-oriented language for network protocol implementation.

[prolac-sigcomm99.pdf](prolac-sigcomm99.pdf)

## Prospex: Protocol Specification Extraction

Paolo Milani Comparetti, Gilbert Wondracek, Christopher Kruegel and Engin Kirda. IEEE Symposium on Security and Privacy 2009.

https://sites.cs.ucsb.edu/~chris/research/doc/oakland09_prospex.pdf

Protocol reverse engineering is the process of extracting application-level specifications for network protocols.

[oakland09_prospex.pdf](oakland09_prospex.pdf)

## The Scribble Protocol Language

Nobuko Yoshida, Raymond Hu, Rumyana Neykova and Nicholas Ng. TGC 2013, LNCS 8358.

https://doi.org/10.1007/978-3-319-05119-2_3

This paper describes a brief history of how Kohei Honda initiated the Scribble project, and summarises the current status of Scribble.

[invited.pdf](invited.pdf)

## Network-level FPGA Acceleration of Low Latency Market Data Feed Arbitration

Stewart Denholm, Hiroaki Inoue, Takashi Takenaka, Tobias Becker and Wayne Luk. IEICE Transactions on Information and Systems E98-D(2): 288-297, 2015 (author manuscript).

https://doi.org/10.1587/transinf.2014RCP0011

Financial exchanges provide market data feeds to update their members about changes in the market.

[ieice14.pdf](ieice14.pdf)

## Protocol State Fuzzing of TLS Implementations

Joeri de Ruiter and Erik Poll. 24th USENIX Security Symposium, 2015.

https://www.usenix.org/conference/usenixsecurity15/technical-sessions/presentation/de-ruiter

We describe a largely automated and systematic analysis of TLS implementations by what we call 'protocol state fuzzing': we use state machine learning to infer state machines from protocol implementations, using only blackbox testing, and then inspect the inferred state machines to look for spurious behaviour which might be an indication of flaws in the program logic.

[sec15-paper-de-ruiter.pdf](sec15-paper-de-ruiter.pdf)

## Combining Model Learning and Model Checking to Analyze TCP Implementations

Paul Fiterău-Broştean, Ramon Janssen and Frits Vaandrager. CAV 2016, LNCS 9780: 454-471.

https://doi.org/10.1007/978-3-319-41540-6_25

We combine model learning and model checking in a challenging case study involving Linux, Windows and FreeBSD implementations of TCP.

[main.pdf](main.pdf)

## Hybrid Session Verification through Endpoint API Generation

Raymond Hu and Nobuko Yoshida. FASE 2016, LNCS 9633: 401-418.

https://doi.org/10.1007/978-3-662-49665-7_24

This paper proposes a new hybrid session verification methodology for applying session types directly to mainstream languages, based on generating protocol-specific endpoint APIs from multiparty session types.

[hybrid-session-verification-through-endpoint-api-generation.pdf](hybrid-session-verification-through-endpoint-api-generation.pdf)

## Model Learning and Model Checking of SSH Implementations

Paul Fiterău-Broştean, Toon Lenaerts, Erik Poll, Joeri de Ruiter, Frits Vaandrager and Patrick Verleg. SPIN'17, Santa Barbara, 2017.

https://doi.org/10.1145/3092282.3092289

We apply model learning on three SSH implementations to infer state machine models, and then use model checking to verify that these models satisfy basic security properties and conform to the RFCs.

[spin2017.pdf](spin2017.pdf)

## Model Learning: A Survey on Foundation, Tools and Applications

Shahbaz Ali, Hailong Sun and Yongwang Zhao. arXiv:1901.01910, December 2018 (preprint).

https://arxiv.org/abs/1901.01910

The quality and correct functioning of software components embedded in electronic systems are of utmost concern especially for safety and mission-critical systems.

[1901.01910v1.pdf](1901.01910v1.pdf)

## Formal specification and testing of QUIC

Kenneth L. McMillan and Lenore D. Zuck. SIGCOMM '19, Beijing, 2019.

https://doi.org/10.1145/3341302.3342087

QUIC is a new Internet secure transport protocol currently in the process of IETF standardization.

[10213951.pdf](10213951.pdf)

## Analysis of DTLS Implementations Using Protocol State Fuzzing

Paul Fiterau-Brostean, Bengt Jonsson, Robert Merget, Joeri de Ruiter, Konstantinos Sagonas and Juraj Somorovsky. 29th USENIX Security Symposium, 2020.

https://www.usenix.org/conference/usenixsecurity20/presentation/fiterau-brostean

Recent years have witnessed an increasing number of protocols relying on UDP.

[sec20-fiterau-brostean.pdf](sec20-fiterau-brostean.pdf)

