## TxseEquities Silo: Txse Binary Order Book Snapshot

Point-in-time image of the displayed order book of one Texas Stock Exchange FEED stream, sent to a client when it logs on. SILO is payload-only; session and framing are provided by the RAKE TCP encoding.

### Overview

SILO (Snapshot Image of Live Orders) lets a client build the current book without replaying the whole trading session. The image is bracketed by two SnapshotState messages and carries TradingSessionStatus, DefineSymbol, SymbolStatus and AddOrder, in the FEED message formats.

Both SnapshotState messages state the FEED sequence number at which to resume the live feed. Each server serves one FEED stream, so a market-wide book takes one connection per stream.

### Transport

TCP unicast via RAKE TCP. One connection carries one snapshot, and the server then closes it.

### Key Characteristics

- **One snapshot per connection** - A logon is answered with one complete image, and no live update follows it
- **FEED message formats** - The image applies with the book-building logic used for the live feed
- **Freshness floor** - The logon can ask for a snapshot no older than a given FEED sequence number
- **RAKE TCP framing** - Runs over the RAKE TCP session and framing layer

