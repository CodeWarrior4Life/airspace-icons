# airspace-icons

Open-source aircraft silhouette icons keyed by ICAO Doc 8643 type designator and ADS-B emitter category. Served as static SVG files over HTTPS; consumers fetch at runtime.

## Why this exists

ADS-B and Remote ID visualizers benefit from per-type silhouettes — a C172 should look like a small single-engine plane, a 737 should look like an airliner, a Bell 206 should look like a helicopter. Existing high-fidelity icon libraries (tar1090, dump1090-fa, readsb, BelugaProject, RexKramer1/AircraftShapesSVG) all ship under GPL-2.0+ or GPL-3.0, which is incompatible with bundling into a closed-source product.

This repository sidesteps that constraint by being a **separate, openly-licensed deliverable** that downstream consumers fetch over HTTPS at runtime. Per the [GNU GPL FAQ on aggregation](https://www.gnu.org/licenses/gpl-faq.html#MereAggregation), a consumer that communicates with a GPL'd component over a defined network interface is not a derivative work — the boundary is arms-length, the same as a closed-source app talking to a GPL'd database server.

## Layout

```
svg/types/{ICAO_TYPE}.svg          e.g. B738.svg, A320.svg, C172.svg
svg/categories/{CATEGORY}.svg      e.g. A1.svg (light), A3.svg (large), A7.svg (rotorcraft)
svg/generic/{ROLE}.svg             fallback: plane.svg, helicopter.svg, drone.svg
scripts/                           build/validation utilities
docs/                              reference notes (3-view links, designer briefs, etc.)
```

Each SVG is a top-down silhouette, 32×32 viewBox, single-color `currentColor` fill so consumers can drive color via CSS / inline `color:` attribute. Heading rotation is the consumer's responsibility — these files render nose-up by default.

## Consumer integration

```
GET https://{host}/svg/types/B738.svg → SVG bytes
GET https://{host}/svg/categories/A3.svg → SVG bytes (fallback)
```

Suggested fallback chain on the consumer side:

1. Exact ICAO type (e.g. `B738`)
2. ICAO family normalization (e.g. `A32N` → `A320`, `B77W` → `B772`)
3. ADS-B emitter category (e.g. `A3`)
4. Generic plane / helicopter / drone

Consumers should cache responses locally (HTTP cache headers cover typical web clients; native consumers can use ETag + on-disk cache).

## Licensing

GPL-3.0-or-later — see LICENSE.

The icons in `svg/types/` derived from the [tar1090](https://github.com/wiedehopf/tar1090) project (also GPL-3.0+) carry the upstream attribution as a `<metadata>` block inside each file.

Consumers of the served SVGs over the network do not inherit GPL obligations on their consuming code — the GPL applies to this repository's own source and to any derivative works that bundle or link the source directly. Runtime HTTP fetches are mere aggregation. See [GNU FAQ §AggregateContainers](https://www.gnu.org/licenses/gpl-faq.html#MereAggregation) and [§GPLAndPlugins](https://www.gnu.org/licenses/gpl-faq.html#GPLAndPlugins) for the GNU project's own reading of this boundary.

If you want a permissively-licensed (MIT / BSD / Apache) variant, see the `svg/clean-room/` branch (eventually) — hand-drawn from FAA airworthiness drawings and manufacturer 3-views, no GPL derivation.

## Hosting

This repo's `gh-pages` branch (or equivalent) is served by GitHub Pages at a stable URL. Production consumers should pin to a tagged release rather than `main` so silhouette redesigns don't ship to field operators unannounced.

## Status

Bootstrapping. Initial focus is the ADS-B emitter category set (~12 silhouettes, covers >50% of typical ADS-B traffic on its own) plus the top-20 high-frequency ICAO types in North American GA + commercial airspace.
