## Omi Protocols

Protocol definitions for binary market data, order entry, encoding, transport, session, and framing formats covered by The Open Markets Initiative.

| Protocol | Category | Organization | Description |
| --- | --- | --- | --- |
| [Snap](Snap.md) | Binary | Iex | IEX Snapshot Recovery Protocol |
| [AsciiDrop](AsciiDrop.md) | DropCopy | Nasdaq | Nasdaq native DROP line format (fixed length, comma delimited ascii) |
| [Atr](Atr.md) | DropCopy | Tmx | Automated Trade Reporting |
| [Ctd](Ctd.md) | DropCopy | Miax | Miax Clearing Trade Drop |
| [NnfDc](NnfDc.md) | DropCopy | NseIndia | Non-Neat Front End Drop Copy |
| [Binary](Binary.md) | Encoding | Cboe | Binary |
| [BjseBinary](BjseBinary.md) | Encoding | Bjse | Bjse Binary Market Data Feed |
| [Boe3](Boe3.md) | Encoding | Cboe | Binary Order Entry 3 |
| [Btp](Btp.md) | Encoding | Bitnomial | Bitnomial Transfer Protocol |
| [Csm](Csm.md) | Encoding | Cboe | Csm |
| [Fast](Fast.md) | Encoding | Fix | FIX Adapted for STreaming |
| [Fbe](Fbe.md) | Encoding | Eurex | Flat Binary Encoding |
| [Flex](Flex.md) | Encoding | Jpx | Japan Exchange Group arrowhead tag-stream binary encoding |
| [iMpact](iMpact.md) | Encoding | Ice | Ice iMpact compact fixed-width binary message encoding used by the Mdf market data feed |
| [Intra](Intra.md) | Encoding | Bmv | INTRA Multicast |
| [LmeSource](LmeSource.md) | Encoding | Lme | LMEsource |
| [Mdt](Mdt.md) | Encoding | Taifex | Taifex Market Data Transmission |
| [Obi](Obi.md) | Encoding | Siac | Opra Binary Interface |
| [Rake](Rake.md) | Encoding | Txse | Txse Session and Framing Layer |
| [Sbe](Sbe.md) | Encoding | Fix | Simple Binary Encoding |
| [SzseBinary](SzseBinary.md) | Encoding | Szse | Szse Binary Market Data Feed |
| [Tmp](Tmp.md) | Encoding | Taifex | Taifex Message Protocol |
| [Ultra](Ultra.md) | Encoding | Nyse | Openbook Ultra |
| [Wats](Wats.md) | Encoding | Gpw | Warsaw Automated Trading System |
| [Xdp](Xdp.md) | Encoding | Nyse | Exchange Data Publisher |
| [Fix](Fix.md) | General | Fix | Financial Information eXchange |
| [BinaryPacket](BinaryPacket.md) | Header | B3 | UMDF UDP packet framing |
| [BinaryPacketHeader](BinaryPacketHeader.md) | Header | Cme | MDP 3.0 UDP packet framing |
| [BinarySession](BinarySession.md) | Header | Iex | Iex Options Binary Session Layer |
| [CommonClient](CommonClient.md) | Header | Nyse | Common Client |
| [CommonHeader](CommonHeader.md) | Header | Memx | MEMX-UDP and MEMX-TCP session layer headers |
| [MoldUdp](MoldUdp.md) | Header | Nasdaq | Nasdaq Reliable Multicast Transport Layer (original, 32-bit sequence numbers) |
| [MoldUdp64](MoldUdp64.md) | Header | Nasdaq | Nasdaq one-to-many UDP transport with 64-bit sequence numbers |
| [SbeSession](SbeSession.md) | Header | Coinbase | Coinbase Derivatives Sbe Session Layer |
| [SequencedUnitHeader](SequencedUnitHeader.md) | Header | Cboe | Sequenced Unit Header |
| [SimpleOpenFrame](SimpleOpenFrame.md) | Header | Fix | FIX-standard length and encoding-type prefix for stream transports |
| [SoupBinTcp](SoupBinTcp.md) | Header | Nasdaq | Nasdaq point-to-point sequenced TCP session layer |
| [StreamProtocol](StreamProtocol.md) | Header | Nyse | Stream Protocol |
| [Abp](Abp.md) | MarketData | Nyse | NYSE Arca Binary Protocol |
| [Amd](Amd.md) | MarketData | Aquis | Aquis Market Data |
| [AsciiItch](AsciiItch.md) | MarketData | Nasdaq | Nasdaq ascii market data message format (fixed length ascii lines) |
| [AsciiPitch](AsciiPitch.md) | MarketData | Cboe | Cboe ASCII variant of Pitch (line-oriented, TCP) |
| [Aspen](Aspen.md) | MarketData | Imperative | Imperative Intelligent Cross binary market data encoding |
| [BmeGate](BmeGate.md) | MarketData | Bme | BMEGate Binary Interface |
| [BoxBinary](BoxBinary.md) | MarketData | Box | BOX Binary Market Data |
| [CboeOne](CboeOne.md) | MarketData | Cboe | Cboe One consolidated equities feed protocol |
| [Cgif](Cgif.md) | MarketData | Cboe | Cboe Global Indices Feed |
| [Csdp](Csdp.md) | MarketData | Cboe | Cboe Summary Depth feed protocol |
| [Cta](Cta.md) | MarketData | Siac | Consolidated Tape Association |
| [Dbn](Dbn.md) | MarketData | Databento | Databento Binary Encoding |
| [Dfi](Dfi.md) | MarketData | Finra | FINRA Data Feed Interface |
| [ESesM](ESesM.md) | MarketData | Miax | Extended Session Management |
| [Exture](Exture.md) | MarketData | Koscom | Koscom MDCS Exture 3.0 ASCII fixed-width UDP multicast market data protocol |
| [GeniumAmd](GeniumAmd.md) | MarketData | Nasdaq | Nasdaq Genium INET AMD |
| [Gfx](Gfx.md) | MarketData | Tmx | Tmx Global Fx datagram encoding |
| [Glimpse](Glimpse.md) | MarketData | Nasdaq | Point in time order book snapshot service |
| [Gtp](Gtp.md) | MarketData | Lseg | Group Ticker Plant |
| [Hsvf](Hsvf.md) | MarketData | Tmx | High Speed Vendor Feed |
| [Ids](Ids.md) | MarketData | Athex | Information Dissemination System |
| [Is120](Is120.md) | MarketData | Sse | Sse Market Data Gateway BINARY interface |
| [Itch](Itch.md) | MarketData | Nasdaq | Integrated Trading Channel Handlers |
| [Link](Link.md) | MarketData | OtcMarkets | OTC Markets shared binary market data encoding across all OTC Link and MOON ATS multicast feeds |
| [Lsg](Lsg.md) | MarketData | Databento | Databento Live API (Raw) control messages: key=value fields, a line each |
| [Mach](Mach.md) | MarketData | Miax | MIAX MACH Protocol |
| [Mitch](Mitch.md) | MarketData | Lseg | Millennium Itch |
| [Mits](Mits.md) | MarketData | NseKenya | MITS Exchange System |
| [Mmd](Mmd.md) | MarketData | Cnsx | Multicast Market Data Feed |
| [Nfn](Nfn.md) | MarketData | Nasdaq | NFN Data Service ascii message blocks |
| [NnfBcast](NnfBcast.md) | MarketData | NseIndia | Non-Neat Front End Broadcast |
| [NxtAscii](NxtAscii.md) | MarketData | Nextrade | Nextrade Ascii fixed-width Udp multicast market data |
| [NxtBinary](NxtBinary.md) | MarketData | Nextrade | Nextrade native fixed-width Udp multicast market data |
| [Omd](Omd.md) | MarketData | Hkex | Orion Market Data |
| [Pdp](Pdp.md) | MarketData | Nyse | NYSE Pdp |
| [Pillar](Pillar.md) | MarketData | Nyse | NYSE Pillar Market Data |
| [Pitch](Pitch.md) | MarketData | Cboe | Cboe Multicast Depth of Book |
| [Qrtmd](Qrtmd.md) | MarketData | Tmx | Quantum Real Time Market Data |
| [SesM](SesM.md) | MarketData | Miax | Session Management |
| [Simba](Simba.md) | MarketData | Moex | SIMBA |
| [Spin](Spin.md) | MarketData | Cboe | Cboe Pitch Spin Server |
| [Tbt](Tbt.md) | MarketData | NseIndia | Tick By Tick |
| [TcpOut](TcpOut.md) | MarketData | CixAts | TcpOut |
| [Tip](Tip.md) | MarketData | Nasdaq | Transaction Information Protocol |
| [Utp](Utp.md) | MarketData | Nasdaq | Unlisted Trading Privileges binary feed encoding |
| [Xmt](Xmt.md) | MarketData | Tmx | eXtreme Message Transfer Protocol |
| [AsciiRash](AsciiRash.md) | OrderEntry | Nasdaq | Nasdaq Routing And Special Handling (RASH) message format (fixed length ascii) |
| [Atp](Atp.md) | OrderEntry | Aquis | Aquis Trading Protocol |
| [Boe](Boe.md) | OrderEntry | Cboe | Cboe Binary Order Entry |
| [CccgBinary](CccgBinary.md) | OrderEntry | Hkex | China Connect Central Gateway Binary |
| [Ctci](Ctci.md) | OrderEntry | Nasdaq | Nasdaq CTCI line-oriented text messages in a binary TCP/IP envelope |
| [Fei](Fei.md) | OrderEntry | Miax | Futures Express Interface |
| [Mei](Mei.md) | OrderEntry | Miax | Miax Express Interface |
| [Meo](Meo.md) | OrderEntry | Miax | Miax Express Orders |
| [Nnf](Nnf.md) | OrderEntry | NseIndia | Non-Neat Front End |
| [NnfDirect](NnfDirect.md) | OrderEntry | NseIndia | Non-Neat Front End Direct Interface |
| [NnfTrimmed](NnfTrimmed.md) | OrderEntry | NseIndia | Non-Neat Front End Trimmed |
| [Ntgi](Ntgi.md) | OrderEntry | Lseg | Native Trading Gateway Interface |
| [Ouch](Ouch.md) | OrderEntry | Nasdaq | Order Update for Communication and Handling |
| [PillarStream](PillarStream.md) | OrderEntry | Nyse | NYSE Pillar Binary Order Entry |
| [Sail](Sail.md) | OrderEntry | Tmx | Sola Access Information Language |
| [Sqf](Sqf.md) | OrderEntry | Nasdaq | Specialized Quote Interface (SQF) |
| [Twime](Twime.md) | OrderEntry | Moex | TWIME |
| [Bgw](Bgw.md) | Protocol | Ice | IceFutures Derivatives Trading Platform Sbe Order Entry |
| [BinaryEntryPoint](BinaryEntryPoint.md) | Protocol | B3 | B3 Sbe Order Entry |
| [BinaryUmdf](BinaryUmdf.md) | Protocol | B3 | B3 Sbe Multicast Market Data |
| [Eobi](Eobi.md) | Protocol | Eurex | Eurex T7 Order Book Market Data |
| [Eti](Eti.md) | Protocol | Eurex | Eurex T7 Order Entry |
| [iLink3](iLink3.md) | Protocol | Cme | Cme Sbe Order Entry |
| [Mdf](Mdf.md) | Protocol | Ice | IceFutures Global Markets Multicast Market Data over iMpact |
| [Mdp3](Mdp3.md) | Protocol | Cme | Cme Globex Sbe Market Data |
| [Opra](Opra.md) | Protocol | Siac | Siac Consolidated Options Market Data Feed |
| [Umdf](Umdf.md) | Protocol | B3 | B3 Fix/Fast Multicast Market Data |
| [Xti](Xti.md) | Protocol | Eurex | Eurex T7 Order Entry |
| [Prm](Prm.md) | RiskControl | Nasdaq | Pre-Trade Risk Management |
| [Iocp](Iocp.md) | Session | Athex | Internet Oriented Communication Portal |
| [Cbp](Cbp.md) | Trading | Currenex | Currenex Binary Protocol |
| [IexTp](IexTp.md) | Transport | Iex | IEX Transport Protocol |

