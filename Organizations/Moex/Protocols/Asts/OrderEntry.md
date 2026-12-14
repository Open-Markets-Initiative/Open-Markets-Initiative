## Asts Order Entry: ASTS Order Entry

Order entry of the Moex equities and currency markets, in binary Twime through the SBE-GW gateway or in Fix 4.4 through the MFIX Trade service: new orders, cancels, replaces and mass cancels, and the execution reports, mass cancel reports and rejects returned. Neither publishes market data.

### Overview

Only application messages from SBE-GW are numbered. EstablishmentAck gives the number of the next one in NextSeqNo, session messages do not advance the counter, and a RetransmitRequest recovers up to 1000 missed messages, answered after a second. BusinessMessageReject is not recoverable.

A client may send at most three heartbeats a second; the fourth is answered with Terminate code 4 (TooFastClient). A client that cannot drain its socket is disconnected with Terminate code 5 (TooSlowClient).

SBE-GW stops with the trading system at the end of the trading day and resets its sequence numbers at the next start; the previous day's messages are not available.

### Transport

Tcp connection to SBE-GW, bound to a session by Establish within ten seconds of connecting; a new connection from the same address within one second of the last is rejected. Both sides send Sequence as a heartbeat at the KeepaliveInterval each states, and a client silent for that interval is disconnected with cancel on disconnect. A Fix session opens with Logon, answered within five seconds, and a SenderCompID serves a single connection; the HeartBtInt it states is between 1 and 60 seconds.

### Key Characteristics

- **Simple Binary Encoding** - Fix messages encoded to the Sbe version 1 standard against a published schema
- **FIXP session** - Establish, Terminate and Sequence heartbeats bind and monitor the session
- **Cancel on disconnect** - A silent session is disconnected and its orders cancelled
- **Cash quantity orders** - An order's volume can be stated in lots or in the settlement currency

