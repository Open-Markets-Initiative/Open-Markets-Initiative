## MarketData Live: Databento Live Subscription Gateway control messages

The control messages of a Databento Live API (Raw) session: the gateway's greeting, challenge and authentication response, and the client's authentication, subscription and unsubscribe requests and session start.

### Overview

A session is one connection. Its records are the Normalized protocol's, in the Databento Binary Encoding; this protocol is the text that opens the session and chooses them.

### Transport

Live API Raw session on the dataset's live gateway: newline terminated text control messages, then the records of the Normalized protocol.

### Key Characteristics

- **Challenge and response** - The client answers the gateway's challenge with a digest of it and its key, so the key is never written
- **Subscriptions in parts** - A long list of symbols is written as several requests, all but the last stating is_last=0

