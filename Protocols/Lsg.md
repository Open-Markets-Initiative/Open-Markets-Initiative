## Lsg: Databento Live API (Raw) control messages: key=value fields, a line each

The text a client and Databento's live gateway write each other before the records of a Live API (Raw) session: control messages of key=value fields separated by a pipe, each message ending on a newline.

### Overview

The gateway greets the client and challenges it, the client answers with its authentication request, and the gateway accepts or refuses it. The client then writes its subscription requests and the session start, after which the gateway writes only records, in the Databento Binary Encoding or as json lines.

No field says what kind of message a line is. Each message is known by a field only it is known by: lsg_version the greeting, cram the challenge, success the authentication response, auth the authentication request, schema a subscription request, unsubscribe an unsubscribe request and start_session the session start.

### Transport

A client's connection to a dataset's live gateway.

### Key Characteristics

- **Key=value fields** - Named fields separated by a pipe, one message to a line, at most 64KiB
- **Control only** - Authentication, subscriptions and the session start; the market data follows in its own encoding

