# Research

Research on data formats, by format. The formats are told apart by where a message's description lives.

## Binary

The layout is described outside the data: a specification or schema gives each field's position, length and type, and the bytes carry nothing else.

Examples: Nasdaq ITCH, Simple Binary Encoding, Avro, ASN.1 PER, fixed-width text files.

- [Patents](Binary/Patents/ReadMe.md) (18)
- [Papers](Binary/Papers/ReadMe.md) (38)

### Sessions

The session layers under binary protocols, which are per protocol rather than universal: login, heartbeats, sequence numbers, gap detection and retransmission, and the framing that separates messages.

Examples: SoupBinTCP, MoldUDP64, FIXP, Simple Open Framing Header.

- [Papers](Binary/Sessions/Papers/ReadMe.md) (18)

