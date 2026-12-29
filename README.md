# Datum code data

Building code and zoning reference data for Datum, a 2D architectural drawing app. Datum reads `manifest.json` when a user asks for code data updates, and downloads any pack with a newer version.

- `manifest.json`: the list of packs, with their versions and SHA-256 checksums
- `packs/`: the data packs
- `examples/`: templates for your own adoption and zoning data

The packs hold titles, editions, section numbers, numeric limits and short summaries, with links to the official text. They do not contain code text, which belongs to its publishers. Each pack states its own license.

This data is an aid, not a code review. Always confirm requirements against the codes and local amendments your building department has adopted.
