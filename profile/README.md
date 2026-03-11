<p align="center">
  <img src="https://raw.githubusercontent.com/Chirp247/.github/main/chirp-logo.svg" width="120" alt="Chirp logo">
</p>

<h3 align="center">Chirp</h3>
<p align="center">Lightweight event telemetry for developer tools</p>

<p align="center">
  <a href="https://chirp247.com">Website</a> · <a href="https://github.com/Chirp247/chirp/blob/main/API.md">API Docs</a> · <a href="mailto:info@chirp247.com">Contact</a>
</p>

---

Chirp is a simple telemetry service for counting events in developer tools. Send an event name with up to 4 string dimensions, Chirp counts them and gives you time-series data, dimension breakdowns, SVG badges, and an interactive dashboard.

- Single `POST` to ingest events — always returns `202`, never blocks your tool
- Daily rollup aggregation for fast queries
- Compiled to a native ~4MB binary with [Perry](https://perryts.com), backed by MySQL
- Open source, MIT licensed

**Get started:** check out [`chirp`](https://github.com/Chirp247/chirp) or email [info@chirp247.com](mailto:info@chirp247.com).
