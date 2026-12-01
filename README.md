# Vortex

Real-time tornado tracking, built on free public weather data.

Vortex is a progressive web app that tracks tornadoes and severe weather
live: National Weather Service alerts and radar rendered on MapLibre,
community spotting reports, and gamified engagement that rewards people
for keeping each other informed when it matters.

## What it does

- **Live severe-weather map**: NWS warnings, watches, and radar on an
  interactive MapLibre map, updated in real time.
- **Community spotting**: verified spotter reports layered onto the same
  map as the official data.
- **Gamified engagement**: points and recognition for timely, accurate
  reports, designed to grow coverage where radar and spotters are thin.

## Data sources

Free government weather APIs only (National Weather Service /
weather.gov and related public feeds). No paid weather data, no API key
wall between the public and a tornado warning. The full endpoint
reference is in `docs/research/api-reference.md`.

## Documentation

- `docs/specs/SPEC.md`: technical specification (architecture, schema, layers, routes)
- `docs/specs/PRD.md`: product requirements
- `docs/research/`: the research brief, API reference, and competitive analysis
- `INDEX.md`: the project file map

## Status

Pre-development: research and specification are complete, the Next.js
scaffold is in place, and wiring the first live API is next.

## License

MIT. See [LICENSE](LICENSE). Weather data remains the property of its
public sources.
