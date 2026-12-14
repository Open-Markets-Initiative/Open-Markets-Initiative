## Asts Drop Copy: MFIX Drop Copy

FIX 4.4 drop copy service of the Moex equities and currency markets: Execution Reports for the orders and trades within the connected user's scope of visibility.

### Overview

Drop copy is typically used on a firm level, logged on by a user with the Firm Manager role in the Moex trading system; for specialized use the scope of visibility may be limited to a user group.

Message traffic is bandwidth limited to avoid overloading network lines with large volumes of reports, so delivery latency is not expected to be very low: below 100 milliseconds in normal operation.

Drop copy does not deliver reports for rejected messages that do not alter the list of orders within the scope of visibility.

### Transport

Tcp FIX session to the MFIX Drop Copy service.

### Key Characteristics

- **Firm level copy** - Orders and trades within the connected user's scope of visibility
- **Bandwidth limited** - Report latency below 100 milliseconds in normal operation
- **Pre-matched trades** - Execution Reports for pre-matched trades and their confirmation or cancellation reach both sides

