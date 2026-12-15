# Flight Simulation Data Link Protocol (FSDLP)

**Read the specification at [fsdlp.github.io/spec](https://fsdlp.github.io/spec).**

FSDLP is an open protocol that connects data link avionics in a flight simulator aircraft to the software that delivers its messages. Two kinds of client run on the same machine:

- **Airborne clients**: the avionics in a simulated aircraft (an FMS, a CPDLC page, an ACARS unit).
- **Provider clients**: the pilot client of an online network such as VATSIM, or the client of a virtual airline.

The aircraft finds the providers running on the machine, connects to each over a local WebSocket, and exchanges messages with them. FSDLP defines only this local interface. How a provider routes messages to ATC or to an airline backend is up to the network or airline. This means an aircraft that supports FSDLP works with any network or virtual airline that supports it, and the reverse is also true.

> [!NOTE]
> FSDLP is a work in progress. The protocol may still change in ways that are not backwards compatible.

## What it covers

Every message is an ACARS message identified by its label. The formats follow the real-world ARINC specifications (ARINC 620, 622 and 623, RTCA DO-258A), adapted to JSON:

| Area | Labels |
| :-- | :-- |
| AFN logon | B0 / A0 |
| CPDLC, carried as ATC Comms as in FANS 1/A | AA / BA |
| Departure clearance (DCL) | B3, A3, B4 |
| Oceanic clearance (OCL) | B1, A1, B2 |
| ATIS | B9 / A9 |
| Flight System Message | A4 |
| ADS-C | A6 / B6 |
| Free text to and from the company | H1 |
| OOOI reports | QP, QQ, QR, QS |
| Weather (METAR and TAF) | 5U / 2U |

Messages are grouped into features (`atc`, `company` and `weather`), so an aircraft can use different providers for each. For example, a network can serve ATC and weather while a virtual airline's own client handles company messages.

## Where to start

- **Aircraft developers**: [the guide for airborne clients](https://fsdlp.github.io/spec/guides/aircraft/)
- **Virtual airlines**: [the guide for virtual airlines](https://fsdlp.github.io/spec/guides/airlines/)
- **Networks**: [the guide for networks](https://fsdlp.github.io/spec/guides/networks/)
- **The protocol itself**: [Discovery](https://fsdlp.github.io/spec/discovery/), [Transport](https://fsdlp.github.io/spec/transport/) and the [ACARS message overview](https://fsdlp.github.io/spec/acars/)

## Contributing

Comments and proposals are welcome. Open an issue for questions about the protocol, or a pull request for corrections to the text. Open design questions are marked **Request for Comments** in the spec, and those are the places where feedback is most useful.

### Working on the site

The site is built with [Astro](https://astro.build) and [Starlight](https://starlight.astro.build). The pages are Markdown and MDX files in `src/content/docs/`. The sidebar is defined in `astro.config.mjs`, so a new page must also be added there.

| Command | Action |
| :-- | :-- |
| `npm install` | Install dependencies |
| `npm run dev` | Start a local server at `localhost:4321/spec/` |
| `npm run build` | Type-check, build the site to `./dist/` and check every internal link |
| `npm run preview` | Preview the built site |
| `npm run lint` | Check formatting and code with Biome |

Run `npm run build` before opening a pull request: it fails on broken internal links, including links to headings. Pushes to `main` are deployed to GitHub Pages automatically.
