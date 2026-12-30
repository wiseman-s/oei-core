# SDG relevance

## SDG 7: Affordable and clean energy
Energy information is scattered across spreadsheets, databases, reports and modelling tools, with differing column names, units, time intervals and geographic references. OEI Core maps CSV and JSON energy datasets into a shared schema, validates them, records provenance and exports harmonised results.

This supports SDG 7 by making energy data easier to combine, check for completeness, trace to its sources and prepare for modelling. It connects to tools such as PyPSA and OSeMOSYS rather than replacing them.

## Intended use cases
These are intended uses, not reports of existing deployments.

- Combining Kenyan power generation records (for example geothermal and wind plants) that use different column names and units, as shown with the sample files in `examples/`.
- Preparing validated inputs for energy system models.
- Tracing published results back to source data.
