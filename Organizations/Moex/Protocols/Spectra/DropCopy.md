## Spectra Drop Copy: FIX Spectra Drop Copy

Drop copy of the Moex derivatives market through FIX Gate: Execution Report copies of trades, or of order additions, deletions and moves and trades, for Clearing Firms, Brokerage Firms or specified client accounts, whether the orders were passed through FIX Gate, Plaza-2 Gate or TWIME.

### Overview

Each Drop Copy client is given a separate FIX login, which is not valid for trading operations.

The client's settings select one of two translations: trades only, or order status and trades.

The service does not translate the 'Pending' status, and does not translate reports for rejected trades on any layer except the clearing layer.

Order IDs in order reports and trades carry the prefix 'DC:F:' for futures or multi-leg instruments and 'DC:O:' for option contracts.

### Transport

Tcp connection to the Drop Copy server carrying a standard FIX session, authenticated by Logon with a separate Drop Copy login, with Heartbeat and Resend Request.

### Key Characteristics

- **Standard FIX session** - The session layer equals that of the standard FIX session, with Heartbeat and Resend Request
- **Trade copies** - Trades in common and multi-leg instruments are broadcast as Execution Reports with ExecType F
- **Order status copies** - Order additions, deletions and moves are broadcast as Execution Reports with ExecType 0, 4 and 5

