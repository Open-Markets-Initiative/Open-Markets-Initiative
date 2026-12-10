## SaudiExchange Order Entry: Saudi Exchange X-stream INET Ouch Order Entry

Binary order entry protocol for submitting, replacing, and cancelling orders on the Nasdaq X-stream INET trading platform operated by the Saudi Exchange (Tadawul), carrying the full order lifecycle over a SoupBinTcp session with low-latency fixed-width Ouch messages.

### Overview

X-stream Ouch is the binary order entry protocol for the Saudi Exchange (Tadawul), providing members with a low-latency session-based interface to submit, modify, and cancel orders on the Nasdaq X-stream INET trading platform. The wire format uses the Ouch message family with fixed-width binary fields and client-assigned order tokens for efficient processing on both sides of the connection.

Inbound messages cover the order lifecycle with Enter Order, Replace Order, and Cancel Order, each keyed by a client-assigned order token. Outbound messages report System Event, Accepted, Replaced, Canceled, Executed, and Rejected events, giving clients a complete view of order state including order reference number, order state, and execution details.

Orders carry Tadawul-specific attributes such as CSD Account, Orderbook, Time in Force, Minimum Quantity, Client Id, and Self Match Prevention Key, supporting the Saudi market microstructure layered on top of the standard X-stream Ouch order entry model.

### Transport

Tcp via the SoupBinTcp v3.0 session layer for reliable ordered delivery of inbound order entry messages and outbound execution reports between the member and the exchange, with sequenced recovery and heartbeats.

### Key Characteristics

- **Session-based** - Persistent SoupBinTcp session per member for order entry
- **Nasdaq X-stream INET** - Binary order entry to the underlying X-stream INET trading platform
- **Enter Order** - New order submission with full order parameters and a client order token
- **Replace Order** - In-place modification of an existing order by order token
- **Cancel Order** - Cancellation by the client-assigned order token
- **Execution reports** - Accepted, Replaced, Canceled, Executed, and Rejected messages with order state
- **Self-match prevention** - Self Match Prevention Key to avoid trading against the member's own orders
- **Binary encoded** - Compact fixed-width Ouch-style messages for low latency processing

