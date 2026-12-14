## Asts Trade Capture: MFIX Trade Capture

FIX 4.4 trade capture service of the Moex equities and currency markets: Trade Capture Reports for all trades visible to a given UserID, including negotiated and REPO deals, and Trading Session Status for the connection to the Moex market.

### Overview

Depending on user permissions, the trades received may cover the entire firm, a trader, or a limited set of trades; the visibility permissions are set by Moex trading system administrators.

After logon the server sends a Trade Capture Report for each eligible trade with minimal delays; no Trade Capture Report Request is sent.

Trading Session Status is sent unsolicited when the trading system restarts and when the connection between the FIX server and the trading system is established, terminated or reconnecting. Status 103 means no reports until 101 is received.

### Transport

Tcp FIX session logged on to the specified address, port and TargetCompId of the MFIX Trade Capture service.

### Key Characteristics

- **Unsolicited reports** - Trade Capture Reports are published automatically without a request
- **Permission scoped** - Trades of the firm, a trader or a narrower set, by user permissions
- **REPO and negotiated deals** - Trade types and subtypes for REPO legs, REPO with CCP and privately negotiated trades

