# Binary Papers

Research papers on specifying binary protocols and generating their parsers.

## binpac: A yacc for Writing Application Protocol Parsers

Ruoming Pang, Vern Paxson, Robin Sommer and Larry Peterson. IMC '06, Rio de Janeiro, Brazil, 2006.

https://doi.org/10.1145/1177080.1177119

This paper presents binpac, a declarative language and compiler designed to simplify the task of constructing robust and efficient semantic analyzers for complex network protocols.

[p29-pang.pdf](p29-pang.pdf)

## A Generic Application-Level Protocol Analyzer and its Language

Nikita Borisov, David J. Brumley, Helen J. Wang, John Dunagan, Pallavi Joshi and Chuanxiong Guo. NDSS 2007.

https://www.ndss-symposium.org/ndss2007/generic-application-level-protocol-analyzer-and-its-language

We present the design of a second-generation generic application-level protocol analyzer (GAPA) that encompasses a domain-specific language and the associated run-time.

[Generic-Application-Level-Protocol-Analyzer-and-its-Language-Nikita-Borisov.pdf](Generic-Application-Level-Protocol-Analyzer-and-its-Language-Nikita-Borisov.pdf)

## Spicy: A Unified Deep Packet Inspection Framework Dissecting All Your Data

Robin Sommer, Johanna Amann and Seth Hall. ICSI Technical Report TR-15-004, November 2015.

https://www.icir.org/robin/papers/Spicy-TR-15-004.pdf

We introduce a novel framework, Spicy, for dissecting wire format data that consists of a format specification language that tightly integrates syntax and semantics, a compiler toolchain that generates efficient and robust native dissector code from these specifications just-in-time, and an extensive API for DPI applications to drive the process and leverage results.

[Spicy-TR-15-004.pdf](Spicy-TR-15-004.pdf)

## P4_16 Language Specification, version 1.2.1

The P4 Language Consortium. 2020-10-12.

https://opennetworking.org/wp-content/uploads/2020/10/P4-16-working-spec.pdf

P4 is a language for programming the data plane of network devices. This document provides a precise definition of the P4_16 language, which is the 2016 revision of the P4 language.

[P4-16-working-spec.pdf](P4-16-working-spec.pdf)

## MLIR: A Compiler Infrastructure for the End of Moore's Law

Chris Lattner, Mehdi Amini, Uday Bondhugula, Albert Cohen, Andy Davis, Jacques Pienaar, River Riddle, Tatiana Shpeisman, Nicolas Vasilache and Oleksandr Zinenko. arXiv:2002.11054v2, 2020-03-01.

https://arxiv.org/abs/2002.11054

This work presents MLIR, a novel approach to building reusable and extensible compiler infrastructure. MLIR facilitates the design and implementation of code generators, translators and optimizers at different levels of abstraction and also across application domains, hardware targets and execution environments.

[2002.11054v2.pdf](2002.11054v2.pdf)

## Context Sensitive and Secure Parser Generation for Deep Packet Inspection of Binary Protocols

Ali ElShakankiry and Thomas Dean. 2017 15th Annual Conference on Privacy, Security and Trust (PST).

https://doi.org/10.1109/PST.2017.00019

We propose an approach that automatically generates custom protocol parsers to process network traffic to be used as part of an Intrusion Detection System.

[ContextSensitiveAndSecureGenerationOfParsers.pdf](ContextSensitiveAndSecureGenerationOfParsers.pdf)

## A Survey of Binary Protocol Parsers

Andrew Fryer and Thomas R. Dean. Preprint, 2022-10-03.

https://ssrn.com/abstract=4246617

We present a comparison of the features and limitations of several popular or otherwise interesting binary parsing frameworks and discuss the implications they may have on designing grammar-based fuzzing systems.

[SurveyOfBinaryProtocolParsers.pdf](SurveyOfBinaryProtocolParsers.pdf)

## P4DDG: Data-Dependent Grammars for Packet Specification and Parsing in P4

Tommaso Pacciani, Damian Frolich, L. Thomas van Binsbergen and Chrysa Papagianni. GPCE '25, Bergen, Norway, 2025.

https://doi.org/10.1145/3742876.3742879

We demonstrate how DDGs can be used to simultaneously define packets and parsers. We describe a DDG to P4 compiler and evaluate our approach empirically.

[p4ddg.pdf](p4ddg.pdf)

## Interval Parsing Grammars for File Format Parsing

Jialun Zhang, Greg Morrisett and Gang Tan. PLDI 2023, Proc. ACM Program. Lang. 7, Article 150; arXiv:2304.04859v2.

https://arxiv.org/abs/2304.04859

File formats cannot be formalized as context-free grammars because they contain context-sensitive patterns, so the paper proposes Interval Parsing Grammars (IPGs), which attach to every nonterminal and terminal an interval giving the range of input it consumes.

[2304.04859v2.pdf](2304.04859v2.pdf)

## Work-in-Progress: Towards a Platform to Compare Binary Parser Generators

Olivier Levillain, Sébastien Naud and Aina Toky Rasoamanana. LangSec 2021 Workshop.

https://github.com/gangtan/LangSec-papers-and-slides/raw/main/langsec21/papers/Levillain_LangSec21.pdf

Binary parsers are ubiquitous yet fragile, and the authors initiated a "LangSec Platform" to test and compare binary parser generators against different specifications.

[Levillain_LangSec21.pdf](Levillain_LangSec21.pdf)

## Narcissus: Correct-by-Construction Derivation of Decoders and Encoders from Binary Formats

Benjamin Delaware, Sorawit Suriyakarn, Clément Pit-Claudel, Qianchuan Ye and Adam Chlipala. ICFP 2019, Proc. ACM Program. Lang. 3, Article 82.

http://adam.chlipala.net/papers/NarcissusICFP19/

Starting from the result that parser-combinator libraries can build decoders (and with more work encoders) for many formats, the paper derives both decoders and encoders for real network packet formats from natural, nonredundant specifications in Coq, guaranteed to be inverses of each other.

[NarcissusICFP19.pdf](NarcissusICFP19.pdf)

## EverParse: Verified Secure Zero-Copy Parsers for Authenticated Message Formats

Tahina Ramananandro, Antoine Delignat-Lavaud, Cédric Fournet, Nikhil Swamy, Tej Chajed, Nadim Kobeissi and Jonathan Protzenko. 28th USENIX Security Symposium, 2019 (author version).

https://www.chajed.io/papers/everparse:usenix-sec2019.pdf

EverParse is a framework for generating parsers and serializers from tag-length-value binary message format descriptions, whose code is verified to be safe, correct and non-malleable.

[everparse_usenix-sec2019.pdf](everparse_usenix-sec2019.pdf)

## Generic Packet Descriptions: Verified Parsing and Pretty Printing of Low-Level Data

Marcell van Geest and Wouter Swierstra. TyDe 2017, 2nd ACM SIGPLAN International Workshop on Type-Driven Development, pp. 30-40.

https://dspace.library.uu.nl/handle/1874/355262

Complex protocols for binary data are hard to describe precisely, so the paper presents data types for describing binary formats from which a parser and pretty printer are generated automatically and proven correct by construction in a dependently typed language.

[GenericPacketDescriptions.pdf](GenericPacketDescriptions.pdf)

## Nail: A Practical Tool for Parsing and Generating Data Formats

Julian Bangert and Nickolai Zeldovich. OSDI '14, Broomfield, CO, 2014.

https://www.usenix.org/system/files/conference/osdi14/osdi14-paper-bangert.pdf

Nail is a tool that greatly reduces the programmer effort for safely parsing and generating data formats defined by a grammar.

[osdi14-paper-bangert.pdf](osdi14-paper-bangert.pdf)

## High-Speed Application Protocol Parsing and Extraction for Deep Flow Inspection

Alex X. Liu, Chad R. Meiners, Eric Norige and Eric Torng. IEEE Journal on Selected Areas in Communications 32(10), October 2014.

http://ieeexplore.ieee.org/document/6902774/

The paper proposes FlowSifter, a framework for automated online application protocol field extraction based on Counting Regular Grammars and Counting Automata.

[FlowSifter_ToN.pdf](FlowSifter_ToN.pdf)

## Improving the Performance of Message Parsers for Embedded Systems

Jigar Solanki, Laurent Réveillère, Yérom-David Bromberg, Bertrand Le Gal and Tegawendé F. Bissyandé. ACM Symposium on Applied Computing (SAC), Coimbra, Portugal, 2013.

https://hal.science/hal-00806727

Supporting standard text-based protocols on embedded systems is hard because of their limited computational resources, so the paper proposes Zebra, a generative approach to building hardware parsers.

[ImprovingThePerformanceOfMessageParsersForEmbeddedSystems.pdf](ImprovingThePerformanceOfMessageParsersForEmbeddedSystems.pdf)

## Grammar-Based Specification and Parsing of Binary File Formats

William Underwood. International Journal of Digital Curation 7(1), pp. 95-106, 2012.

https://ijdc.net/index.php/ijdc/article/view/217

Validating, viewing or playing, and converting binary file formats is critically important to preserving digital data and records, and the paper extends context-free grammars, and then attribute grammars, from strings to binary files.

[GrammarBasedSpecificationAndParsingOfBinaryFileFormats.pdf](GrammarBasedSpecificationAndParsingOfBinaryFileFormats.pdf)

## Semantics and Algorithms for Data-dependent Grammars

Trevor Jim, Yitzhak Mandelbaum and David Walker. Technical report version of the POPL 2010 paper.

http://dl.acm.org/citation.cfm?doid=1706299.1706347

Traditional parser generation technologies cannot meet the demands of modern programmers, so the paper presents the design and theory of YAKKER, a parsing engine that supports data-dependent parsing.

[ddg-tr.pdf](ddg-tr.pdf)

## A Language-Based Approach for Improving the Robustness of Network Application Protocol Implementations

Laurent Burgy, Laurent Réveillère, Julia L. Lawall and Gilles Muller. SRDS 2007, 26th IEEE International Symposium on Reliable Distributed Systems, Beijing.

https://hal.inria.fr/inria-00350019/file/srds07.pdf

As network protocols grow more complex and hand-written message processing becomes error-prone, the paper presents Zebu, a domain-specific language for generating robust and efficient message processing layers.

[srds07.pdf](srds07.pdf)

## Automatic Generation of Network Protocol Gateways

Yérom-David Bromberg, Laurent Réveillère, Julia L. Lawall and Gilles Muller. Middleware 2009, LNCS 5896, pp. 21-41.

https://web.archive.org/web/20170808193930id_/https://pages.lip6.fr/Julia.Lawall/middleware09.pdf

Networked home devices speak many incompatible protocols, and the paper presents z2z, a generative approach to building gateways based on a domain-specific language for protocol behaviours, message structures and gateway logic.

[middleware09.pdf](middleware09.pdf)

## Tupni: Automatic Reverse Engineering of Input Formats

Weidong Cui, Marcus Peinado, Karl Chen, Helen J. Wang and Luiz Irun-Briz. CCS '08, Alexandria, Virginia, 2008.

https://www.microsoft.com/en-us/research/publication/tupni-automatic-reverse-engineering-of-input-formats/

Previous tools for automatically reverse engineering protocol or file format specifications missed information critical for security, so the paper presents Tupni, which reverse engineers an input format with record sequences, record types and input constraints.

[tupni-ccs08.pdf](tupni-ccs08.pdf)

## PADS/ML: A Functional Data Description Language

Yitzhak Mandelbaum, Kathleen Fisher, David Walker, Mary Fernandez and Artem Gleyzer. POPL '07, Nice, France, 2007.

http://dl.acm.org/citation.cfm?id=1190231

Massive amounts of useful data are stored in ad hoc formats that lack common tools, and the paper explains the design and implementation of PADS/ML, a language and system that generates data processing tools for such formats.

[padsml-popl07.pdf](padsml-popl07.pdf)

## NetPDL: An Extensible XML-Based Language for Packet Header Description

Fulvio Risso and Mario Baldi. Computer Networks 50(5), pp. 688-706, 2006 (preprint).

https://web.archive.org/web/20251008055045id_/https://staff.polito.it/mario.baldi/publications/2005ComNet_NetPDL.pdf

Each application that needs packet formats uses its own packet description database, so the paper proposes NetPDL, an XML-based language for describing packet headers that could support a common, application-independent protocol description database.

[2005ComNet_NetPDL.pdf](2005ComNet_NetPDL.pdf)

## Transfer Syntax Notation One (TSN.1) Specifications

Protomatics, Inc.. Protomatics, Inc., 2005-2025 edition.

http://www.protomatics.com/tsn1.html

TSN.1 is a formal notation for defining precise binary data structures and protocol messages that, unlike ASN.1, directly specifies the exact bit-level representation in a single notation.

[TSN1_Spec.pdf](TSN1_Spec.pdf)

## PacketTypes: Abstract Specification of Network Protocol Messages

Peter J. McCann and Satish Chandra. SIGCOMM '00, Stockholm, Sweden, 2000.

http://conferences.sigcomm.org/sigcomm/2000/conf/paper/sigcomm2000-9-2.pdf

Networking code must often interpret a raw buffer according to a standardized packet format, and the paper proposes using types to eliminate the need to write such low-level code by hand.

[sigcomm2000-9-2.pdf](sigcomm2000-9-2.pdf)

## DataScript – a Specification and Scripting Language for Binary Data

Godmar Back. GPCE 2002, LNCS 2487.

https://people.cs.vt.edu/~gback/papers/gback-datascript-gpce2002.pdf

DataScript is a language to describe and manipulate binary data formats as types.

[gback-datascript-gpce2002.pdf](gback-datascript-gpce2002.pdf)

## PADS: A domain-specific language for processing ad hoc data

Kathleen Fisher and Robert Gruber. PLDI 2005, pp. 295-304 (draft).

https://doi.org/10.1145/1065010.1065046

PADS is a declarative data description language that allows data analysts to describe both the physical layout of ad hoc data sources and semantic properties of that data.

[PadsADomainSpecificLanguageForProcessingAdHocData.pdf](PadsADomainSpecificLanguageForProcessingAdHocData.pdf)

## FlowSifter: A Counting Automata Approach to Layer 7 Field Extraction for Deep Flow Inspection

Chad Meiners, Eric Norige, Alex X. Liu and Eric Torng. IEEE INFOCOM 2012, Orlando, pp. 1746-1754.

https://web.archive.org/web/20120714013017id_/http://www.cse.msu.edu/~alexliu/publications/FlowSifter/FlowSifter_INFOCOM2012.pdf

The paper introduces FlowSifter, a systematic framework for online application protocol field extraction built on Counting Regular Grammars and Counting Automata.

[FlowSifter_INFOCOM2012.pdf](FlowSifter_INFOCOM2012.pdf)

## FormatFuzzer: Effective Fuzzing of Binary File Formats

Rafael Dutra, Rahul Gopinath and Andreas Zeller. ACM Transactions on Software Engineering and Methodology; arXiv:2109.11277v3, 2023-09-27.

https://arxiv.org/abs/2109.11277

Fuzzing programs that take structured binary inputs is hard because they expect a very specific format, so the paper presents FormatFuzzer, which compiles 010 Editor binary templates into format-specific parsers, mutators and generators.

[2109.11277v3.pdf](2109.11277v3.pdf)

## Marpa, A Practical General Parser: The Recognizer

Jeffrey Kegler. arXiv:1910.08129v3, 2023-01-27.

https://arxiv.org/abs/1910.08129

The paper describes the Marpa recognizer, a practical, fully implemented algorithm for recognizing, parsing and evaluating context-free grammars.

[1910.08129v3.pdf](1910.08129v3.pdf)

## Nom, a byte oriented, streaming, zero copy, parser combinators library in Rust

Geoffroy Couprie. LangSec 2015, IEEE Security and Privacy Workshops.

http://spw15.langsec.org/papers.html

Rust has been presented as a safer way to write low-level code, and the paper shows that its slicing and type safety support safe, efficient and correct parsers, including streaming ones.

[couprie-nom.pdf](couprie-nom.pdf)

## Parsifal: a pragmatic solution to the binary parsing problem

Olivier Levillain. LangSec 2014, IEEE Security and Privacy Workshops.

http://spw14.langsec.org/papers/pasifal-report.pdf

Parsers are pervasive and hard to write robustly; after describing Parsifal, ANSSI's generic framework for describing parsers in OCaml, the article presents use cases and lessons learned.

[pasifal-report.pdf](pasifal-report.pdf)

## A declarative language FlexT for analysis and documenting of binary data formats

A.E. Hmelnov, I.V. Bychkov and A.A. Mikhailov. Proceedings of ISP RAS 28(5), pp. 239-268, 2016.

https://www.ispras.ru/proceedings/docs/2016/28/5/isp_28_2016_5_239.pdf

The language FlexT (Flexible Types) is intended for specifying binary data formats; it is declarative and readable, built around data type declarations that resemble those of imperative languages but are more flexible. In Russian.

[isp_28_2016_5_239.pdf](isp_28_2016_5_239.pdf)

## RecordFlux: Formal Message Specification and Generation of Verifiable Binary Parsers

Tobias Reiher, Alexander Senier, Jeronimo Castrillon and Thorsten Strufe. FACS 2019, LNCS 12018, pp. 170-190; arXiv:1910.02146v1.

https://arxiv.org/abs/1910.02146

Vulnerabilities are regularly found in protocol message parsers, so the paper proposes a model and a domain-specific language to formally specify the message formats of real-world binary protocols, and derives verifiable parsers from them.

[1910.02146v1.pdf](1910.02146v1.pdf)

## Spicy: A Unified Deep Packet Inspection Framework for Safely Dissecting All Your Data

Robin Sommer, Johanna Amann and Seth Hall. ACSAC '16, Los Angeles, CA, 2016.

https://doi.org/10.1145/2991079.2991100

Deep packet inspection systems process wire-format network data from untrusted sources, and the paper introduces Spicy, a framework for dissecting such data with a format specification language, a just-in-time compiler toolchain and an API.

[acsac16-spicy.pdf](acsac16-spicy.pdf)

## Hardening Attack Surfaces with Formally Proven Binary Format Parsers

Nikhil Swamy, Tahina Ramananandro, Aseem Rastogi, Irina Spiridonova, Haobin Ni, Dmitry Malloy, Juan Vazquez, Michael Tang, Omar Cardona and Arti Gupta. PLDI '22, San Diego, CA, 2022.

https://www.microsoft.com/en-us/research/?p=845653

Low-level system software often must parse binary encoded data formats, and the paper presents EverParse3D, a parser generator for binary message formats that produces C code with fully automated formal proofs of memory safety, arithmetic safety, functional correctness and double-fetch freedom.

[EverParse3D.pdf](EverParse3D.pdf)

## Netzob : un outil pour la rétro-conception de protocoles de communication

Georges Bossert, Frédéric Guihéry and Guillaume Hiet. SSTIC 2012, Rennes, June 2012.

https://hal.science/hal-00763751

The article presents Netzob, a free tool for semi-automated reverse engineering of communication protocols, for uses such as security analysis, realistic traffic generation and interoperability where an undocumented protocol must be understood (translated from the French résumé). In French.

[SSTIC2012-Article-netzob_un_outil_pour_la_retro-conception_de_protocoles_de_communication-guihery_bossert_hiet_1.pdf](SSTIC2012-Article-netzob_un_outil_pour_la_retro-conception_de_protocoles_de_communication-guihery_bossert_hiet_1.pdf)

## Haka : un langage orienté réseaux et sécurité

Kevin Denis, Paul Fariello, Pierre Sylvain Desse and Mehdi Talbi. SSTIC 2014.

https://www.sstic.org/media/SSTIC2014/SSTIC-actes/haka_software_defined_security/SSTIC2014-Article-haka_software_defined_security-denis_talbi_fariello_desse.pdf

The article proposes a framework for defining and applying security policies on network traffic, with a simple, efficient and expressive language to specify the protocol, its state machine and its security rules (translated from the French résumé). In French.

[SSTIC2014-Article-haka_software_defined_security-denis_talbi_fariello_desse.pdf](SSTIC2014-Article-haka_software_defined_security-denis_talbi_fariello_desse.pdf)

