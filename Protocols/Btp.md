## Btp: Bitnomial Transfer Protocol

Bitnomial's low latency, direct market access binary protocol for order entry and price feeds. Every message is a twelve byte header, holding the Ascii protocol identifier BT, the protocol version, a per sender sequence id, a two character body encoding and the body length, followed by a body whose layout the body encoding names: order entry, pricefeed, login, market state, heartbeat or disconnect. Numerical fields are little endian integers of one, two, four or eight bytes; prices are signed integers in ticks; characters are single Ascii bytes.

### Overview

The header's body encoding names how the body is parsed: OE order entry, PF pricefeed, LG login, MS market state, HB heartbeat and DN disconnect. A login, order entry or pricefeed body opens with a one character message type; a market state, heartbeat or disconnect body is one message. A reader skips a message type it does not know by the body length, as the version guidelines ask: new message types are not a breaking change.

All Btp services are versioned together, and a session may not mix versions: the version set in the Login message is used for every later message of the connection. Updated or deleted messages, new fields and any header change are breaking changes and make a new version.

Sequence ids number the messages of each direction of a connection from 1, for disambiguation with NULL; a repeat identifies a duplicate and a gap missed messages. A heartbeat carries sequence id 0 and an empty body. Ack ids are the matching engine's sequence and may appear out of sequence, repeated or gapped on the pricefeed.

### Transport

A connection logs in with a provisioned connection id and auth token, setting the protocol version and heartbeat interval every later message of the connection uses. A connection may be logged in to one order entry gateway and one pricefeed at once. Each direction numbers its messages from 1, and a sequence id fault, a missed heartbeat or a message that fails to parse ends the connection with a Disconnect message.

### Key Characteristics

- **Little endian** - Every multi byte integer is transmitted least significant byte first
- **Length prefixed bodies** - A two byte body length closes the twelve byte header of every message
- **Two level dispatch** - A two character body encoding in the header, then a one character message type opening a coded body
- **Prices in ticks** - Prices are signed eight byte integers counting ticks, whose size is the product's

