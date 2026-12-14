## A3Mercados Order Entry: FIX-PTP Order Entry

Order routing and market data subscription to the A3 Mercados electronic exchange through the FIX-PTP and FIX-PTP-HR gateways: new orders, cancels, replaces, order status and mass status requests and mass cancels with their execution reports, market data snapshots, security lists and security status, account lists, trading session status, and post trade messages for trade capture, block trades, allocations, give ups, confirmations and positions.

### Overview

Each member is given an Exchange Code, Member Code, Login Username and Password, with a separate set for test connections. Messages to the exchange carry the Member Code in SenderCompID and OnBehalfOfCompID and the exchange's code in TargetCompID; a message whose values do not match the session is rejected and the connection closed.

The FIX Gateway routes messages to the PTP Core for processing and returns the responses to the client. FIX session hours are 9.30 am to 7 pm and trading hours 10:00 am to 17:30 pm.

Orders to and from other markets use a different FIX session for each direction: to send orders to another market the platform initiates a session with that market's FIX version and dictionary, and a market sending orders in initiates a session in which the platform is acceptor.

Instruments are identified by Symbol, unique in each market. Security List messages are sent fragmented, one message per market segment, and can be subscribed to for incremental updates.

Connecting requires a certification of the FIX implementation, valid for one year. Leased lines and Internet connections are allowed.

### Transport

Tcp connection to a FIX Gateway in a DMZ, reached by DNS-based load balancing on a port the exchange provides, carrying a FIXT 1.1 session with FIX 5.0 SP2 application messages; no more than one session may exist at a time with the same SenderCompID, TargetCompID and OnBehalfOfCompID.

### Key Characteristics

- **Fixt 1.1 session** - Fix 5.0 SP2 application messages over a FIXT 1.1 session with logon, heartbeat and resend recovery
- **Iceberg orders** - New orders can carry a display method and display quantity
- **Cancel on connection loss** - Execution instruction o cancels Day orders when the session disconnects
- **CPX trading phase** - Orders can be entered for execution in the BYMA CPX trading session and phase
- **Market data subscription** - Full refresh snapshots of the book and trade statistics to a maximum depth of five
- **Post trade** - Block trades, allocations and give ups with confirmation, and position requests

