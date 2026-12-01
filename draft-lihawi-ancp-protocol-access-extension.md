---
title: "Access Extensions for the Access Node Control Protocol (ANCP)"
abbrev: "ANCP Access Extensions"
docname: draft-lihawi-ancp-protocol-access-extension-latest
updates: 6320
submissiontype: IETF
ipr: trust200902
category: exp
lang: en
v: 3

venue:
  group: "Broadband"
  type: "non-WG"
  mail: "broadband@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/broadband/"
  github: "GIC-de/draft-lihawi-ancp-protocol-access-extension"
  latest: "https://GIC-de.github.io/draft-lihawi-ancp-protocol-access-extension/\
    draft-lihawi-ancp-protocol-access-extension.html"
  text: >-
    The ANCP Working Group, which produced RFC 6320, has concluded.
    Until a suitable working group is chartered, the non-WG broadband
    mailing list is the primary venue for this document.

author:
-  fullname: "Christian Giese"
   organization: "RtBrick"
   email: "christian@rtbrick.com"
-  fullname: "Thomas Haag"
   organization: "Deutsche Telekom AG"
   email: "haagt@telekom.de"
-  fullname: "Birgit Witschurke"
   organization: "Deutsche Telekom AG"
   email: "b.witschurke@telekom.de"

normative:
   ITU-T-G.997.2:
      title: "Physical layer management for G.fast transceivers"
      author:
      - org: ITU-T
      date: 2019-03
      seriesinfo:
         ITU-T Recommendation: G.997.2
      target: https://www.itu.int/rec/T-REC-G.997.2

informative:
   TR101:
      title: "Migration to Ethernet-Based Broadband Aggregation"
      author:
      - org: Broadband Forum
      date: 2011-07
      seriesinfo:
         TR: 101 Issue 2
   TR156:
      title: "Using GPON Access in the context of TR-101"
      author:
      - org: Broadband Forum
      date: 2012-11
      seriesinfo:
         TR: 156 Issue 3

--- abstract

This document specifies extensions to the Access Node Control Protocol (ANCP),
defined in RFC 6320, to support Passive Optical Networks (PON) and evolving DSL
technologies such as G.fast. It updates RFC 6320 by generalizing existing
terminology and capabilities beyond DSL, specifying the format of the Port Up
and Port Down messages for PON, and defining new Type-Length-Value (TLV)
attributes. It also updates the guidance for assigning ANCP TLV Types.

--- middle

# Introduction

While {{?RFC6934}} outlines the application of ANCP to Passive Optical Networks (PON),
the core ANCP specification {{!RFC6320}} has not yet been updated to natively support
these deployments. Concurrently, DSL technology has continued to advance, introducing
upgraded standards like G.fast, VDSL2 Vectoring, and VDSL2 Annex Q to deliver significantly
higher bandwidths over the last mile. To bridge this gap, this document updates the protocol
to encompass these modern telecommunication access technologies by specifying the necessary
new TLVs not currently supported by {{!RFC6320}}.

# Conventions and Definitions

{::boilerplate bcp14-tagged}

This section repeats some definitions from {{!RFC6320}} and {{?RFC6934}},
but also updates some definitions where appropriate.

Access Node (AN):
: Network device (based on the definition in {{?RFC5851}}), usually located at a
    service provider central office or street cabinet that terminates access
    (local) loop connections from subscribers. In case the access loop is a
    Digital Subscriber Line (DSL), the Access Node provides DSL signal
    termination and is referred to as a DSL Access Multiplexer (DSLAM). In
    case the access loop is a Passive Optical Network (PON), the Access Node
    is referred to as an Optical Line Terminal (OLT).

Optical Line Terminal (OLT):
: The OLT is located in the service provider's
    central office (CO) or street cabinet. It terminates and aggregates
    multiple PONs (providing fiber access to multiple premises or
    neighborhoods) on the subscriber side and interfaces with the Network
    Access Server (NAS) that provides subscriber management.

Optical Network Terminal (ONT):
: The ONT terminates PON on the network side
    and provides PON adaptation. The subscriber side interface and the
    location of the ONT are dictated by the type of network deployment. For
    an FTTP deployment (with fiber all the way to the apartment or living
    unit), ONT has Ethernet (Fast Ethernet (FE) / Gigabit Ethernet (GE) /
    Multimedia over Coax Alliance (MoCA)) connectivity with the Home Gateway
    (HGW) / Customer Premises Equipment (CPE). In certain cases, one ONT may
    provide connections to more than one Home Gateway at the same time.

Optical Network Unit (ONU):
: The ONU is a generic term denoting a device that
    terminates any one of the distributed (leaf) endpoints of an Optical
    Distribution Network (ODN), implements a PON protocol, and adapts PON
    PDUs to subscriber service interfaces. In the case of a multi-dwelling
    unit (MDU) or multi-tenant unit (MTU), a multi-subscriber ONU typically
    resides in the basement or a wiring closet (FTTB case) and has
    FE/GE/Ethernet over native Ethernet link or over xDSL (typically VDSL2)
    connectivity with each CPE at the subscriber premises. In the case where
    fiber is terminated outside the premises (neighborhood or curb side) on
    an ONT/ONU, the last-leg-premises connections could be via existing or
    new copper, with xDSL physical layer (typically VDSL2). In this case, the
    ONU effectively is a "PON-fed DSLAM". In Fiber-to-the-Distribution-Point (FTTdp)
    deployments, this node is referred to as a Distribution Point Unit (DPU).
    From an ANCP perspective, a DPU provides the same functionality as an ONU.
    Besides VDSL2, DPUs commonly use G.fast.
    In this document, the term ONU includes ONTs.

# Modification to ANCP - General Aspects

When applied to PON, the ANCP general message formats ({{Section 3.6 of RFC6320}})
and the Adjacency message format ({{Section 3.5.1 of RFC6320}}) remain unchanged.
However, specific message descriptions must be updated to broaden their
applicability beyond DSL deployments to include other access networks.

Specifically, the ANCP Adjacency message is extended to support access technologies
beyond DSL. To achieve this, the following existing ANCP capabilities are updated to
specify an Access Technology of "ANY":

- Capability Type: Access Topology Discovery = 0x01
  - Access technology: ANY
  - Length (in bytes): 0
  - Capability Data: NULL
  - For the detailed protocol specification of this capability,
    see {{Section 6 of RFC6320}}.

- Capability Type: Access Line Configuration = 0x02
  - Access technology: ANY
  - Length (in bytes): 0
  - Capability Data: NULL
  - For the detailed protocol specification of this capability,
    see {{Section 7 of RFC6320}}.

- Capability Type: Access Remote Line Connectivity Testing = 0x04
  - Access technology: ANY
  - Length (in bytes): 0
  - Capability Data: NULL
  - For the detailed protocol specification of this capability,
    see {{Section 8 of RFC6320}}.

# Modification to DSL-Type TLV 0x0091 {#dsl-type}

Add the following new DSL-Type values.

Value: 32-bit unsigned integer

- Unknown = 7
- G.fast = 8
- VDSL2 Annex Q = 9
- SDSL bonded = 10
- VDSL2 bonded = 11
- G.fast bonded = 12
- VDSL2 Annex Q bonded = 13

# Extensions to the DSL Line Attribute TLVs {#gfast-tlvs}

The TLVs for DSL line attributes are listed in {{Section 6.5 of RFC6320}}.
In addition to these existing TLVs, G.fast requires the following new TLVs.
Like the existing DSL line attribute TLVs, they are encapsulated within the
DSL-Line-Attributes TLV.

## Expected-Throughput-Upstream TLV

- Type: 0x009B
- Description: Expected throughput (ETRus) upstream on a G.fast access line, as defined in
  clause 7.11.1 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Expected-Throughput-Downstream TLV

- Type: 0x009C
- Description: Expected throughput (ETRds) downstream on a G.fast access line, as defined in
  clause 7.11.1 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Attainable-Expected-Throughput-Upstream TLV

- Type: 0x009D
- Description: Attainable expected throughput (ATTETRus) upstream on a G.fast access line, as defined in
  clause 7.11.2 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Attainable-Expected-Throughput-Downstream TLV

- Type: 0x009E
- Description: Attainable expected throughput (ATTETRds) downstream on a G.fast access line, as defined in
  clause 7.11.2 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Gamma-Data-Rate-Upstream TLV

- Type: 0x009F
- Description: Gamma data rate (GDRus) upstream on a G.fast access line, as defined in
  clause 7.11.1 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Gamma-Data-Rate-Downstream TLV

- Type: 0x00A0
- Description: Gamma data rate (GDRds) downstream on a G.fast access line, as defined in
  clause 7.11.1 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Attainable-Gamma-Data-Rate-Upstream TLV

- Type: 0x00A1
- Description: Attainable gamma data rate (ATTGDRus) upstream on a G.fast access line, as defined in
  clause 7.11.2 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

## Attainable-Gamma-Data-Rate-Downstream TLV

- Type: 0x00A2
- Description: Attainable gamma data rate (ATTGDRds) downstream on a G.fast access line, as defined in
  clause 7.11.2 of {{ITU-T-G.997.2}}.
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

# ANCP-Based PON Topology Discovery {#pon-topology}

This section describes topology discovery messages applied for PON.
TLVs not addressed here remain the same as applied for DSL.

## ANCP Port Up and Port Down Event Message Descriptions

The format of the ANCP Port Up and Port Down Event messages is
shown in {{updown}}. It has the same format as the one described in
{{Section 6.3 of RFC6320}}. The differences are that the Tech Type is
set to 0x01 (PON) and that the DSL-Line-Attributes TLV is replaced by the
PON-Access-Line-Attributes TLV ({{pon-line-attr}}).

~~~
    0                   1                   2                   3
    0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     TCP/IP Encapsulating Header (RFC 6320, Section 3.2)       |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                ANCP General Message Header                    |
   +                (RFC 6320, Section 3.6.1)                      +
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                                                               |
   ~                    Unused (20 bytes)                          ~
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |x|x|x|x|x|x|x|x| Message Type  |   Tech Type   |  Reserved     |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |     # of TLVs                 | Extension Block length (bytes)|
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                                                               |
   ~                 Access line identifying TLV(s)                ~
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
   |                PON-Access-Line-Attributes TLV                 |
   ~        (MANDATORY in Port Up, OPTIONAL in Port Down)          ~
   |                                                               |
   +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
~~~
{: #updown title="Format of the ANCP Port Up and Port Down Event Messages for PON Topology Discovery"}

NOTE: TLVs MAY be in a different order from what is shown in this figure.

See {{Section 3.6.1 of RFC6320}} for a description of the ANCP general
message header. The Message Type field MUST be set to 80 for Port Up,
81 for Port Down; these Message Types are used for both DSL and PON
access lines. The 4-bit Result field MUST be set to zero (signifying Ignore).
The 12-bit Result Code field and the 24-bit Transaction Identifier field
MUST also be set to zeroes. Other fields in the general header MUST be
set as described in {{Section 3.6 of RFC6320}}.

The five-word Unused field is a historical leftover. The handling
of unused/reserved fields is described in {{Section 3.4 of RFC6320}}.

The remaining message fields belong to the "extension block", and
are described as follows:

Extension Flags (8 bits): The flag bits denoted by 'x' are
currently unspecified and reserved.

Message Type (8 bits): Message Type has the same value as in the
general header (i.e., 80 or 81).

Tech Type (8 bits): MUST be set to 0x01 (PON).

Reserved (8 bits): set as described in {{Section 3.4 of RFC6320}}.

\# of TLVs (16 bits): The number of TLVs that follow, not counting
TLVs encapsulated within other TLVs.

Extension Block Length (16 bits): The total length of the TLVs
carried in the extension block in bytes, including any padding within
individual TLVs.

TLVs: One or more TLVs to identify a PON access line and zero or
more TLVs to define its characteristics.

## PON Access Line Identification {#pon-line-id}

Most ANCP messages involve actions relating to a specific access line.
Thus, it is necessary to describe how PON access lines are identified
within those messages. This section describes how the existing
Access-Loop-Circuit-ID and Access-Loop-Remote-ID TLVs defined in
{{Section 5.1.2 of RFC6320}} are used in PON. TLVs not addressed here
remain unchanged as applied for DSL.

### Access-Loop-Circuit-ID TLV

- Type: 0x0001
- Description: A locally administered human-readable string
  generated by or configured on the Access Node, uniquely identifying
  the corresponding access loop logical port on the user side of the
  Access Node, as described in Section 5.7 of {{TR156}}.
- Length: Up to 63 bytes
- Value: ASCII string

### Access-Loop-Remote-ID TLV

- Type: 0x0002
- Description: An operator-configured string that uniquely
  identifies the user on the associated access line, as
  described in Section 5.7 of {{TR156}}.
- Length: Up to 63 bytes
- Value: ASCII string

## TLVs for PON Access Line Attributes {#pon-attr-tlvs}

This section defines the TLVs that describe the attributes of a PON
access line. Except for the PON-Access-Line-Attributes TLV itself, these
TLVs are encapsulated within the PON-Access-Line-Attributes TLV.

### PON-Access-Line-Attributes TLV {#pon-line-attr}

- Type: 0x0012
- Description: This TLV encapsulates attribute values of a PON
  access line serving a subscriber.
- Length: Variable (up to 1023 bytes)
- Value: One or more encapsulated TLVs corresponding to PON access
  line attributes. The PON-Access-Line-Attributes TLV MUST contain at
  least one TLV when it is present in a Port Up or Port Down message.
  The actual contents are determined by the AN control
  application. Technology-independent attributes of {{!RFC6320}},
  such as the Access-Loop-Encapsulation TLV (0x0090), are valid for PON and not repeated here.

### PON-Access-Type TLV

- Type: 0x0097
- Description: Indicates the type of PON transmission system in use.
- Length: 4 bytes
- Value: 32-bit unsigned integer
  - OTHER = 0
  - GPON = 1
  - XG-PON1 = 2
  - TWDM-PON = 3
  - XGS-PON = 4
  - WDM-PON = 5
  - Reserved = 6
  - Unknown = 7
  - 25GS-PON = 8
  - 50G-PON = 9

### ONU-Average-Data-Rate-Downstream TLV

- Type: 0x00B0
- Description: ONU downstream average data rate at Layer 2
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

### ONU-Peak-Data-Rate-Downstream TLV

- Type: 0x00B1
- Description: ONU downstream peak data rate at Layer 2
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

### ONU-Maximum-Data-Rate-Upstream TLV

- Type: 0x00B2
- Description: ONU upstream maximum data rate at Layer 2
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

### ONU-Assured-Data-Rate-Upstream TLV

- Type: 0x00B3
- Description: ONU upstream assured data rate at Layer 2
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

### PON-Tree-Maximum-Data-Rate-Upstream TLV

- Type: 0x00B4
- Description: PON Tree upstream maximum data rate at Layer 2
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

### PON-Tree-Maximum-Data-Rate-Downstream TLV

- Type: 0x00B5
- Description: PON Tree downstream maximum data rate at Layer 2
- Length: 4 bytes
- Value: Rate in kbits/s as a 32-bit unsigned integer

### Reserved TLV

- Type: 0x0098 - 0x009A, 0x00B6 - 0x00B7
- Description: Reserved

# Security Considerations {#security}

This document does not introduce additional security considerations
beyond those discussed in {{!RFC6320}} and {{?RFC6934}}.

# IANA Considerations

## ANCP TLV Type Registry

This document defines the following sets of new TLVs for PON and evolving DSL access technologies.

IANA is requested to allocate the specific code points listed below in the "ANCP TLV Type" registry.

{{Section 10.6 of RFC6320}} states that IANA SHOULD assign new values sequentially
beginning at 0x100. Multiple vendors have already implemented the ANCP extensions
described in this document, and the TLV Type values listed below are deployed in
production networks. To preserve interoperability with this deployed base, IANA is
requested to assign exactly these values rather than the next sequential values.

The TLV Types assigned by {{!RFC6320}} for access line identification
(0x0001, 0x0002) and DSL line attributes (0x0081 to 0x008E, 0x0090) use the
same values as the access loop identification and characterization
sub-options that Access Nodes acting as intermediate agents insert into PPPoE
Discovery and DHCP messages ({{TR101}}), and as the Broadband Forum (formerly
DSL Forum) RADIUS attributes ({{?RFC4679}}) and L2TP Access Line Information
AVPs ({{?RFC5515}}), both of which use Vendor ID 3561. By informal agreement among vendors, the PON and
G.fast access line attributes defined in this document use the same values in
ANCP, in the sub-options inserted by intermediate agents, and in the
corresponding RADIUS attributes and L2TP AVPs. A common numbering across
these protocols allows a NAS to process access line attributes in the same
way, independent of the protocol by which they were received.

Because these sub-options are encoded in a single octet, a common numbering
is only possible for values below 0x100. This document therefore updates the
guidance in {{Section 10.6 of RFC6320}} as follows:

- TLV Types for access line attributes that can also be conveyed by
  intermediate agents, such as DSL or PON access line attributes, are
  assigned from the range 0x0001 to 0x00FF. Where a corresponding
  sub-option value is already in use, the same value is assigned.

- All other TLV Types, which are used by ANCP only, continue to be assigned
  sequentially beginning at 0x0100.

The PON-Access-Line-Attributes TLV (0x0012) is used by ANCP only, but is
requested with its deployed value as described above.

The TLV Types used by early pre-standard implementations for the PON TLVs
conflict with TLV Types assigned by {{?RFC7256}} (see {{pre-standard}}) and
are therefore not used.

| Type Code | TLV Name                                               | Reference |
| --------- | ------------------------------------------------------ | --------- |
| 0x0012    | PON-Access-Line-Attributes                             | RFC TBD1  |
| 0x0097    | PON-Access-Type                                        | RFC TBD1  |
| 0x0098    | Reserved                                               | RFC TBD1  |
| 0x0099    | Reserved                                               | RFC TBD1  |
| 0x009A    | Reserved                                               | RFC TBD1  |
| 0x009B    | Expected-Throughput-Upstream                           | RFC TBD1  |
| 0x009C    | Expected-Throughput-Downstream                         | RFC TBD1  |
| 0x009D    | Attainable-Expected-Throughput-Upstream                | RFC TBD1  |
| 0x009E    | Attainable-Expected-Throughput-Downstream              | RFC TBD1  |
| 0x009F    | Gamma-Data-Rate-Upstream                               | RFC TBD1  |
| 0x00A0    | Gamma-Data-Rate-Downstream                             | RFC TBD1  |
| 0x00A1    | Attainable-Gamma-Data-Rate-Upstream                    | RFC TBD1  |
| 0x00A2    | Attainable-Gamma-Data-Rate-Downstream                  | RFC TBD1  |
| 0x00B0    | ONU-Average-Data-Rate-Downstream                       | RFC TBD1  |
| 0x00B1    | ONU-Peak-Data-Rate-Downstream                          | RFC TBD1  |
| 0x00B2    | ONU-Maximum-Data-Rate-Upstream                         | RFC TBD1  |
| 0x00B3    | ONU-Assured-Data-Rate-Upstream                         | RFC TBD1  |
| 0x00B4    | PON-Tree-Maximum-Data-Rate-Upstream                    | RFC TBD1  |
| 0x00B5    | PON-Tree-Maximum-Data-Rate-Downstream                  | RFC TBD1  |
| 0x00B6    | Reserved                                               | RFC TBD1  |
| 0x00B7    | Reserved                                               | RFC TBD1  |

Note to the RFC Editor: Please replace "TBD1" with the assigned RFC number prior to publication.

## Creation of the ANCP DSL-Type Registry

This document requests that IANA create a new registry titled "ANCP DSL-Type" within the
"Access Node Control Protocol (ANCP)" registry group.

The registration procedure for this registry is "IETF Review" as defined in {{!RFC8126}}.

The registry consists of 32-bit unsigned integers. IANA is requested to populate this new
registry with the initial values defined in RFC 6320, as well as the new values defined
in this document.

| Value | Description            | Reference     |
| ----- | ---------------------- | ------------- |
| 0     | OTHER                  | RFC 6320      |
| 1     | ADSL1                  | RFC 6320      |
| 2     | ADSL2                  | RFC 6320      |
| 3     | ADSL2+                 | RFC 6320      |
| 4     | VDSL1                  | RFC 6320      |
| 5     | VDSL2                  | RFC 6320      |
| 6     | SDSL                   | RFC 6320      |
| 7     | Unknown                | RFC TBD1      |
| 8     | G.fast                 | RFC TBD1      |
| 9     | VDSL2 Annex Q          | RFC TBD1      |
| 10    | SDSL bonded            | RFC TBD1      |
| 11    | VDSL2 bonded           | RFC TBD1      |
| 12    | G.fast bonded          | RFC TBD1      |
| 13    | VDSL2 Annex Q bonded   | RFC TBD1      |

## Creation of the ANCP PON-Access-Type Registry

This document requests that IANA create a new registry titled "ANCP PON-Access-Type"
within the "Access Node Control Protocol (ANCP)" registry group.

The registration procedure for this registry is "IETF Review" as defined in {{!RFC8126}}.

The registry consists of 32-bit unsigned integers representing the type of PON transmission system in use. IANA is requested to populate this new registry with the initial values defined in this document.

| Value | Description            | Reference     |
| ----- | ---------------------- | ------------- |
| 0     | OTHER                  | RFC TBD1      |
| 1     | GPON                   | RFC TBD1      |
| 2     | XG-PON1                | RFC TBD1      |
| 3     | TWDM-PON               | RFC TBD1      |
| 4     | XGS-PON                | RFC TBD1      |
| 5     | WDM-PON                | RFC TBD1      |
| 6     | Reserved               | RFC TBD1      |
| 7     | Unknown                | RFC TBD1      |
| 8     | 25GS-PON               | RFC TBD1      |
| 9     | 50G-PON                | RFC TBD1      |

--- back

# TLV Types Used by Earlier Versions {#pre-standard}

This appendix is informative. It documents the TLV Types used by earlier
versions of this document, some of which have been implemented and deployed.

In all versions of this document, Port Up and Port Down messages for PON use
Tech Type 0x01 and the PON-Access-Line-Attributes TLV (0x0012). The
DSL-Type and PON-Access-Type values are the same in all versions, except that
PON-Access-Type values 8 (25GS-PON) and 9 (50G-PON) were added in -14, and
DSL-Type value 7 (Unknown), listed only in the IANA table of -14, and
PON-Access-Type value 6 (Reserved) were added in -15.

The TLV Types differ between versions as follows:

| TLV                                   | -00, -01 | -02    | -03 and later |
| ------------------------------------- | -------- | ------ | ------------- |
| PON-Access-Type                       | 0x0092   | 0x1001 | 0x0097        |
| ONU-Average-Data-Rate-Downstream      | 0x0093   | 0x1002 | 0x00B0        |
| ONU-Peak-Data-Rate-Downstream         | 0x0094   | 0x1003 | 0x00B1        |
| ONU-Maximum-Data-Rate-Upstream        | 0x0095   | 0x1004 | 0x00B2        |
| ONU-Assured-Data-Rate-Upstream        | 0x0096   | 0x1005 | 0x00B3        |
| PON-Tree-Maximum-Data-Rate-Upstream   | 0x0097   | 0x1006 | 0x00B4        |
| PON-Tree-Maximum-Data-Rate-Downstream | 0x0098   | 0x1007 | 0x00B5        |
| G.fast TLVs ({{gfast-tlvs}})          | 0x009B - 0x00A2 | 0x1008 - 0x100F | 0x009B - 0x00A2 |
{: title="TLV Types Used by Earlier Versions"}

TLV Types 0x0092 to 0x0096 used by versions -00 and -01 were assigned to
multicast TLVs by {{?RFC7256}}, and TLV Types 0x1001 to 0x100F used by version
-02 fall within the range 0x1001 to 0x1020 reserved for Target variants by
{{!RFC6320}}. TLV Type 0x0097 denotes
PON-Tree-Maximum-Data-Rate-Upstream in versions -00 and -01, but
PON-Access-Type in version -03 and later. Versions -00 and -01 also used TLV Type 0x0098 for
PON-Tree-Maximum-Data-Rate-Downstream and defined TLV Types 0x0099 and 0x009A as
reserved for future PON rate attributes. Version -03 and later moved these two
reserved TLV Types to 0x00B6 and 0x00B7. This document reserves TLV Types
0x0098 to 0x009A and 0x00B6 to 0x00B7 so that they are not reassigned.

# Acknowledgments
{:numbered="false"}

The authors would like to give special recognition to Hongyu Li, who served as a primary
author on earlier versions of this draft. His foundational efforts and significant technical
contributions during his time at Huawei Technologies were instrumental in shaping this
document.

Many thanks to Norbert Voigt, John Gibbons, Sven Ooghe, Koen De Sagher and
Sven Leimer for joint work reviewing the document and providing valuable
comments to this document.
