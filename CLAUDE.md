# CLAUDE.md

This repo holds the **Flight Simulation Data Link Protocol (FSDLP)** specification, a work-in-progress spec site. FSDLP lets **airborne clients** (avionics inside a sim aircraft) exchange data link messages with **provider clients** (the pilot client of a network such as VATSIM, or of a virtual airline) running on the same machine. The protocol is decentralised and network-agnostic: it defines only the local interface between aircraft and provider. How a provider routes messages to ATC or an airline backend is out of scope.

**ACARS is the primary protocol.** Every message is an ACARS message identified by its label. CPDLC is carried inside ACARS as ATC Comms (labels AA/BA), as in FANS 1/A, and the logon is AFN (labels B0/A0). An earlier design had separate `/cpdlc` and `/acars` endpoints with a DLIC logon; that is gone.

The repo is a documentation site, not an implementation. Most work here means writing or editing spec prose, JSON examples and message tables.

## Sources

Message formats follow the ARINC specifications, adapted to JSON:

- **ARINC 620**: the ACARS label assignments, and airline messages (OOOI, free text, weather).
- **ARINC 622**: ATS over ACARS. AFN (logon) and ATCComm (CPDLC on AA/BA).
- **RTCA DO-258A**: FANS 1/A interoperability, including ADS-C contracts and reports (the ADS-C binary format itself is ARINC 745, which is not available).
- **ICAO Doc 4444** (`4444_cons_en.pdf`): PANS-ATM, including the contents of position reports (§4.11.2).
- **ARINC 623-3**: character-oriented ATS. DCL, OCL, ATIS and the Flight System Message. EUROCAE ED-85A (DCL), ED-89A (ATIS) and ED-106A (OCL) take precedence over it.

When writing a message page, compare it with the ARINC definition: the label, the direction, the fields, which fields are optional, and the field formats. Note where FSDLP deliberately differs.

## Stack and commands

- Astro 5 + Starlight 0.34, Tailwind 4 (via `@astrojs/starlight-tailwind`), `astro-mermaid` for sequence diagrams, Expressive Code with the collapsible-sections plugin (`ec.config.mjs`).
- `starlight-links-validator` runs at build time and fails the build on broken internal links, including heading anchors.
- `rehype-external-links` opens external links in a new tab and adds a 🔗 suffix.
- `npm run dev`: local server at `localhost:4321/spec/`.
- `npm run build`: `astro check && astro build` (type-check, build, link validation). Run it after edits.
- `npm run lint` / `npm run lint:fix`: Biome (4-space indent, 120 columns, double quotes). Biome only partly understands `.astro` files, so the `noUnusedVariables` errors on frontmatter variables in `Messages.astro` are false positives.
- Deploy: GitHub Actions (`.github/workflows/deploy.yml`) builds and publishes to GitHub Pages on push to `main`. The site lives at `https://fsdlp.github.io/spec` (`base: "spec"`). Edit links point to `github.com/fsdlp/spec`.
- `README.md` is still the unmodified Starlight starter boilerplate.

## Layout

```
astro.config.mjs            Site config. The sidebar is defined by hand here: new pages MUST be added to it.
src/content/docs/           All spec pages (.md/.mdx); the route follows the file path.
  index.mdx                 Intro, referenced documents (ICAO GOLD and Doc 4444, ARINC 620/622/623, RTCA DO-258A, EUROCONTROL, DCIT, "CPDLC in Practice"), RFC 2119/8259/6455 conventions
  definitions.mdx           client / airborne client / provider client / feature
  discovery.mdx             Port scan, GET / identification, features, provider priority
  transport.mdx             WebSocket on /, the envelope, addresses, logon codes
  acars/
    index.mdx               Overview: table of all labels with direction, feature and page
    afn.mdx                 B0/A0 logon (FN_CON, FN_AK, FN_CAD, FN_RESP, FN_COMP)
    atc.mdx                 AA/BA ATC Comms: CPDLC message types, min/mrn
    dcl.mdx, ocl.mdx        Departure and oceanic clearances (request, clearance, readback)
    atis.mdx                B9/A9 ATIS
    fsm.mdx                 A4 Flight System Message
    text.mdx                H1 free text (both directions)
    oooi.mdx                QP–QS OOOI reports
    eta.mdx                 Q2 ETA report
    weather.mdx             5U/2U weather
    ads.mdx                 A6/B6 ADS-C (FANS 1/A, DO-258A)
  cpdlc/                    connections, uplink, downlink, parameters. Shown in the sidebar nested under ACARS → ATC Comms.
  guides/                   aircraft, airlines, networks: informative how-to guides per client type, linking into the spec
src/components/Messages.astro  Table of message elements (ID, response-attribute badge, formatted text)
src/styles/global.css       Theme colours, fonts (Poppins headings, Hind body, IBM Plex Mono code), header-in-sidebar layout
public/, src/assets/        Logo, wordmarks, banner SVGs
```

### Authoring conventions

- Internal links are absolute and include the base: `/spec/cpdlc/uplink#response-attributes`.
- Normative language follows RFC 2119 ("shall", "must", "may"). Prose usually writes these in lower case.
- Sequence diagrams use mermaid with `mirrorActors: false` and `showSequenceNumbers: true`. Solid arrows (`->>`) are ATSU→aircraft, dashed (`-->>`) are aircraft→ATSU. Diagrams track state with `note over D: CDA: X<br/>NDA: Y`.
- JSON examples use Expressive Code features: `collapse={...}` to fold boilerplate lines (full-envelope examples fold lines 3–5: `id`, `timestamp`, `aircraft`), quoted markers like `""CR1""` to highlight text, and `{"1":5}` labels that pair with a numbered list explaining each field.
- Open design questions go in `:::tip[Request for Comments]` asides. Unfinished items go in `:::caution[TODO]`.
- Message lists use `<Messages colors={...} messages={[{ id, resp, str }]} />`. An empty `{}` entry renders a separator row. A `[placeholder]` in `str` becomes a link to `/spec/cpdlc/parameters#<placeholder-with-dashes>`. The `/spec` base is hard-coded in the component.
- ACARS message pages follow one pattern: an intro describing the exchange, then a section per label (`## B3: Request Departure Clearance`), each with a field table (`Key | Required | Description`) and a JSON example of `data`. Show the full envelope only where the addressing matters (AFN, ATC Comms, connections).
- JSON keys are camelCase. Values follow the shared encodings in `acars/index.mdx#value-encodings`: flight level and Mach as scaled integers (`alt-fl`, `spd-mach`), VHF frequency as integer kHz, squawk as a 4-octal-digit string, `"hhmm"` for planned/read-out times and durations (CPDLC `time` too), ISO 8601 UTC date-times for recorded moments (envelope, clearance `issued`, OOOI `time`), `{lat, lon}` for fixed lat/lon fields, and typed `pos-*` objects where a position can be of several kinds (OCL `entryPoint`, `routeDetail` array). The `{type, value}` wrapper is only used where a field can hold more than one kind. ADS-C keeps its own DO-258A plain units.

### Keeping the fsdlp implementation in step

The implementation lives in a separate repo at `~/Development/fsdlp`; its `CLAUDE.md` has the details. Whenever CPDLC
elements are added, removed or changed in `cpdlc/uplink.mdx`, `cpdlc/downlink.mdx` or `cpdlc/parameters.mdx`, update
that repo to match, after committing here:

1. From the fsdlp repo root, run `python3 tools/generate_element_catalogs.py`. It regenerates the C# and TypeScript
   catalogs and `aircraft-site/src/data/cpdlc.json` from these pages. Never hand-edit those files.
2. Update the element counts in `ts/airborne/test/elements.test.ts`.
3. Add or update any notes on `aircraft-site/src/content/docs/reference/cpdlc-uplink.mdx` or `cpdlc-downlink.mdx`
   that match notes on the spec pages (such as which downlinks answer UM148).
4. In fsdlp's `CLAUDE.md`, record the new spec commit that the code matches.
5. Run the TypeScript tests (`npm run check && npm test` in `ts/airborne`), `dotnet test Fsdlp.slnx` and the aircraft
   site's build. Its `npm run check-spec-links` fails on any new spec heading until the spec is republished at
   `dlp.downstairsgeek.com`.

## Protocol summary (current state)

### Discovery (`discovery.mdx`)

- Provider clients bind `127.0.0.1` on a port in **60860–60867** (eight slots).
- An airborne client scans those ports with `GET /`. The reply is `{ "protocol": "fsdlp", "version": 1, "provider": { "name", "type": "network"|"other", "features": [], "airframeId"? } }`. The optional `airframeId` (six hex digits, unique on the network, e.g. the pilot's member ID in hex) is the airframe ID the aircraft reports in ADS-C, taken from its `atc` provider client and taking priority over the aircraft's own address.
- **Features** are label groups: `atc` (AFN, ATC Comms, DCL, OCL, FSM, ATIS, ADS-C), `company` (free text, OOOI, ETA) and `weather` (5U/2U). The ACARS overview gives each label's feature.
- **Priority per feature:** for `atc` and `weather` a `network` provider wins; for `company` an `other` provider wins (a virtual airline's own client beats a network relaying for it). Ties go to the lowest port.
- A network provider may relay `company` messages to virtual airlines (for example by webhook). How is out of scope.
- Changing providers (rescan): features move without reconnecting, via a new `features` control message. `company`/`weather` move any time; `atc` must not move while any logon exists through the provider. A provider left with no features may stay connected.

### Transport and envelope (`transport.mdx`)

- One WebSocket on `/` with `Sec-WebSocket-Protocol: fsdlp`. One JSON text frame per message: an envelope (has `label`) or a control message (has `control`). Control messages: `{ "control": "features", "features": [...] }`, sent by the aircraft as the first frame and again whenever its choice changes; the provider sends nothing before it and only uplinks for listed features; the aircraft ignores uplinks of other features.
- Envelope: `{ "label", "id", "timestamp", "aircraft": { "flight" }, "from", "to", "inReplyTo"?, "data" }`.
  - `id`: sender's message number on the connection, for logs and replies. `inReplyTo`: the `id` of the other side's message being answered; set on every reply (DCL/OCL/ATIS/FSM/weather replies, FN_AK/FN_RESP/FN_COMP, CPDLC messages with an `mrn` and CC1/DR1, ADS-C ack/nak/non-compliance and the disconnect answering cancel-all), placed after `to` in examples. CPDLC `min`/`mrn` and ADS-C contract numbers stay alongside it. `timestamp`: ISO 8601 UTC.
  - `aircraft`, `from` and `to` are present in every message, so that each message can be traced on its own in a log.
- Addresses: `{ "type": "aircraft" }`, `{ "type": "atc", "id": "<logon code>" }`, `{ "type": "airport", "id": "<ICAO>" }`, `{ "type": "company" }`. The address type must match the label's feature: `atc` labels use `atc` or `airport` as each page defines; `weather` labels use the `company` address. The provider resolves an `airport` address to whichever station (if any) serves it, including top-down cover.
- **Logon codes**: 1–8 characters, A–Z and 0–9, assigned by the network, unique only within it. They are not ICAO codes, because networks such as VATSIM name stations after FAA location identifiers (`LAX_25_CTR`). The provider maps codes to stations.
- **`company`** has no id. The provider resolves it to the pilot's virtual airline, so that several virtual airlines flying as the same real airline stay separate.
- Optional fields with no value are omitted, never sent as `""` or `null`.
- Undeliverable downlinks: the provider sends `{ "control": "undeliverable", "inReplyTo": <id>, "reason": "unknown"|"unavailable" }`, except where a label has its own failure reply (FN_AK reason 5; FSM for unserved DCL/OCL/ATIS).

### AFN logon (`acars/afn.mdx`)

- `FN_CON` (B0): `position {lat, lon}`, `active`, `departureAirport`, `destinationAirport`, `applications` (`atc`, `ads`). The flight ID is in the envelope.
- `FN_AK` (A0): `reason` (ARINC codes 0–5) and optionally `applications [{name, reason}]`. Its `from` may differ from the code the pilot entered (a general code such as `KUSA` answered by the actual station); it is matched to the FN_CON by `inReplyTo`. ARINC 622's requested-facility field is dropped.
- Contact advisory: `FN_CAD {nextUnit, active}` → `FN_RESP {reason}` → `FN_CON`/`FN_AK` with the next unit → `FN_COMP {nextUnit, reason}`. An `FN_CAD` from a unit without a logon is ignored, as are others while one is in progress. A non-zero `FN_RESP` declines (no `FN_CON`, no `FN_COMP`). `FN_COMP` carries the `FN_AK`'s reason, or 5 if none came in 5 minutes or the `FN_CON` was undeliverable, and the `FN_CAD`'s `nextUnit`; none is sent if the logon ends first.
- Logon forwarding between ATSUs (`UM160` and then a `CR1` from the next unit) stays network-side.
- 5-minute avionics timer. An unknown logon code gets `FN_AK` reason 5. No AFN logoff message (DO-258A). A logon ends when: the WebSocket closes (all); the pilot logs off or the flight ID changes (all; aircraft sends CPDLC DR1 with DM62 `COMMANDED TERMINATION` text and ADS-C disconnect reason 2 on each connection); the unit goes offline (that unit; provider sends an uplink DR1 and an ADS-C cancel-all on its behalf). END SERVICE and a new logon elsewhere don't end logons; a new logon clears the stored NDA.

### ATC Comms / CPDLC (`acars/atc.mdx`, `cpdlc/`)

- `data`: `{ "type", "elements": [{ "id": "UM161", "parameters": [...] }], "min", "mrn"? }`.
- Types: `CR1`, `UP`, `DR1` (unit offline) on AA; `CC1`, `DR1`, `DN` on BA. `UP`/`DN` correspond to ARINC 622's `AT1`.
- `min` is 0–63 and starts again at 0 after 63. `mrn` is the `min` being answered, and is omitted (never `null`) when the message answers none.
- **Connections**: at most one active connection (CDA) and one inactive (NDA). Only the ATC unit initiates; it normally terminates, but the aircraft disconnects all on pilot logoff, and an uplink DR1 (unit offline) on the CDA also makes the aircraft drop the NDA (DO-258A 4.6.2.2.4); the next unit then sends a fresh CR1. A CR1 is accepted with no CDA, or from the designated NDA; otherwise DR1, optionally with DM107. Termination is an `UP` with `UM161`, optionally with `UM117`/`UM120`; confirmed with DR1, rejected with a `DN` carrying DM63 or DM1. An uplink from a non-CDA gets DM63.
- The aircraft sends DM99 (as a `DN`) whenever a unit becomes CDA, including NDA promotion; units may use or ignore it. The CPDLC message set is deliberately a hybrid of FANS 1/A and ATN B1 (DM99, DM107 are ATN): don't "fix" them to pure DO-258A.
- **Uplink / downlink**: response attributes `W/U`, `A/N`, `R`, `Y`, `N`, `NE` (uplink) and `Y`, `N` (downlink). Logical acknowledgements (ATN LACK) are not supported. `DM48 POSITION REPORT [position report]` uses the `position-report` parameter.
- **Parameters**: typed `{ "type", "value" }` with scaled integers: `alt-fl`, `alt-ft`, `deg`, `dist`, `freq-hf`/`freq-vhf` (kHz), `spd-kts`, `spd-mach`, `time` (`"hhmm"` string), `qnh-hpa`, `qnh-inhg`, `atsu {ident?, name?, func}` (at least one of ident/name; placeholder `[unit name]`), `logon` (logon code; UM160, UM163, DM64), `error` (DO-258A codes 0–10; DM62, UM159), `procedure {kind 0 arr/1 app/2 dep, name, transition?}`, `leg-time` (0.1 min; UM91 `[leg type]` takes `dist` or `leg-time`), `beacon` (string), `dir`, `pos-*` (incl. `pos-pbd` place/bearing/distance, and `pos-pbpb` route-only), `position-report` (Doc 4444 §4.11.2: `position`, `time`, `altitude`, optional `clearedAltitude`, `next {position, time}`, `ensuing`, `speed`), `text`, `number`. `route` follows DO-258A Routeclearance (airports, runways, procedures, `elements` of positions/`airway`/`track`; no airway intercept or additional route info). DM73 was dropped. Every `[placeholder]` in the message lists resolves to a parameters-page heading.

### Other ACARS messages

- **DCL** (B3 RCD, A3 CLD, B4 CDA readback) and **OCL** (B1 RCL, A1 CLX, B2 CLA readback): field tables and JSON. Readbacks are full copies of the clearance. No `avionicsIndicator` (B3, B1, B9). DCL A3 has optional `ctot` (hhmm; at most one of `adt`/`mdi`/`ctot`) and `reclearance` 1–7 like OCL. OCL `atcInfo` is an array of phrase strings. No `flightIdent` (DCL/OCL) or `atcCenter` (OCL) in `data`: the envelope carries them. Clearance issue `time`/`date` stay. Airport fields stay even where they match an `airport` address. A rejected request or failed readback is answered with an FSM. A matching readback (B4 or B2) is confirmed with an FSM `RECEIVED` + `CLEARANCE CONFIRMED`. Addressing (no AFN logon needed): B3 to the `airport` address, A3 from the issuing unit's `atc` address, B4 to the A3's `from`. B1 to the oceanic centre's logon code entered by the pilot, A1 from the issuing unit, B2 to the A1's `from`. If nobody serves the request, the reply is an FSM `REJECTED` + `REVERT TO VOICE PROCEDURES`. An FSM is sent from the address the request went to.
- **FSM** (A4): no time, date, `atcCenter` or `flightIdent` (envelope `timestamp`, `from`, `aircraft` carry them); the request it answers is given by `inReplyTo` (unsolicited FSMs have none, and no `status` either); `status` `RECEIVED`/`REJECTED`, `supplemental1`–`3` (a closed set of exact ARINC strings; `IF NO CLEARANCE WITHIN` takes a `minutes` field), `freeText`. `supplemental3` is reserved (ARINC only defines it for pushback).
- **Free text** (H1): sent in both directions between the aircraft and `company`. `data` is `{ "text" }`, 1–220 printable ASCII characters plus `\n`. No ARINC sub-labels.
- **OOOI** (QP Out, QQ Off, QR On, QS In): ARINC 620's ICAO-code reports, not the IATA-code QA–QD. Automatic downlinks to `company`. Common fields `departureAirport`, `destinationAirport`, `time` (ISO 8601), `freeText`; Out adds `fuelOnBoard`/`boardedFuel`, In adds `fuelOnBoard` and `pilotFlying` (codes 1–8); fuel needs `fuelUnit` `lb`|`kg`.
- **ETA** (Q2): ARINC 620's ETA report, downlink to `company`, sent any number of times (crew request or automatic), each replacing the last. `destinationAirport` (ICAO, though ARINC uses IATA), `eta` (`hhmm`, the first such time after the envelope `timestamp`), optional `fuelOnBoard`+`fuelUnit`, `freeText`. A diversion is a Q2 with the new destination; ARINC's 5Y is not used.
- **Weather** (5U request, 2U report): 5U is ARINC 620's label (free text there, structured here); 2U is FSDLP-defined since ARINC has no reply label. Request `{ airports, reports: ["METAR","TAF"] }`; report `{ reports: [{ airport, type, text }] }`, unavailable reports left out; the 2U's `inReplyTo` is the 5U's `id`. Own `weather` feature so a network can serve it while a VA handles `company`.
- **ADS-C** (A6 requests, B6 reports and replies) follows FANS 1/A ADS-C in DO-258A, with plain units (decimal degrees, feet, knots, ISO times). Requests: `periodic` (interval ≥64 s, default 304), `demand`, `event` (`verticalRate`, `altitudeRange`, `lateralDeviation`, `waypointChange`), `cancel`, `cancel-all`, `cancel-emergency`. Downlinks: `report`, `ack`, `nak` (DO-258A reasons), `non-compliance` (`unsupported` list), `cancel-emergency`, `disconnect`. Groups are requested with a modulus. One connection per unit, at least four, created by the first A6; requires an AFN logon that accepted `ads`. Emergency mode uses contract 255. A5/B5 are dropped: position reports go through CPDLC DM48.
- **ATIS** (B9/A9): one-time requests only, no automatic updates. `type` is `A` or `D` in both directions; ARINC's `C`, `T` and `E` are rejected with an FSM. Text is free text, at most 800 characters. An airport with a single ATIS answers both types. B9 goes to, and A9 comes from, the `airport` address; no logon needed.

## Known inconsistencies and gaps

Fix these, or at least avoid copying them, when you touch the affected pages.

- `npm run lint` reports 2 errors: Biome false positives in `Messages.astro`, plus import order and formatting in `astro.config.mjs`.
