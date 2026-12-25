# PC PSU Wattage & Headroom Estimator

Client-side power supply sizing tool for desktop builds that accounts for sustained CPU/GPU load, storage/cooling overhead, and modern GPU transient power excursions.

## Features

- **Component TDP/TBP Aggregation:** Combines processor turbo power, graphics board power, memory/storage, and cooling draw.
- **Configurable Transient Buffer:** Select 25%, 35%, or 50% headroom to target the 80+ efficiency curve sweet spot.
- **ATX 3.1 Guidance:** Flags high-TBP builds that benefit from native `12V-2x6` connectors.

## License

MIT License
