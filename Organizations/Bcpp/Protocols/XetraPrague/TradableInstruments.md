## XetraPrague Tradable Instruments: Xetra Prague T7 reduced Reference Data File (CSV)

The reduced T7 Reference Data File in CSV layout, T7_<MIC>_<env>_TRADABLE_INSTRUMENTS_<business date>.CSV, one file per market: each tradable instrument's status, identifiers (ISIN, Instrument ID, WKN, mnemonic), trading model, tick size table, market segment, settlement, EMDI and EOBI multicast addresses and ports, partition, bond and warrant attributes and volatility interruption limits, in 153 semicolon delimited columns.

### Overview

Line 1 states the market by its MIC (the guide's example: Market: XVIE), line 2 the date of the last update (Date Last Update: 03.12.2018), line 3 names the columns and the instrument data starts on line 4; columns are separated by a semicolon, the decimal symbol is a point and the digit grouping symbol a comma (T7 Release 15.0 Instrument Reference Data Guide for WBAG and Partner Exchanges, sections 4.4 and 4.5).

One layout serves every market Wiener Boerse runs on T7 (XVIE, XPRA, XBUD, XLJU, XZAG): each market has its own file, named by its MIC.

### Transport

Daily after T7 end of day processing (about 19:00 CET in production) on the WBAG Report Server; the delivery is not free of charge (Instrument Reference Data Guide, sections 3 and 4.4).

### Key Characteristics

- **Reference files** - One file per market and business day, not a live feed

