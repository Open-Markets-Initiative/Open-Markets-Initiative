## A2XEquities Cross Trade: A2X Markets Fix 4.2 Central Order Book Cross Trade (XT)

Fix 4.2 trade capture messages a Member uses to report a Central Order Book Cross Trade (XT), a pre-negotiated trade in which it represents both the buyer and the seller, and to receive its acknowledgement.

### Overview

A cross trade is submitted in a single Trade Capture Report carrying both sides, and answered by a Trade Capture Report Acknowledgement that accepts or rejects it.

The price is checked at entry against the best bid and offer the Member elects: the primary market's, or the combined A2X and primary market's. A price outside it is rejected.

### Transport

Tcp on the A2X Fix 4.2 order entry session; cross trades are not available on the binary protocol (Atp).

### Key Characteristics

- **Fix 4.2** - Trade Capture Report messages on the Fix 4.2 order entry session
- **Internal matching** - One Member reports both the buy side and the sell side, without interacting with resting orders
- **No minimum size** - Cross trades have no minimum quantity or value

