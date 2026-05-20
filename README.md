# Shared Source: USyd Historical Sydney GTFS

Status: public external archive pointer.

This shared-source record covers historical Sydney GTFS inputs already archived by the University of Sydney.

Canonical pointers:

- https://hdl.handle.net/2123/34748
- https://ses.library.usyd.edu.au/handle/2123/34748
- https://doi.org/10.25910/07z3-bn41

Used by:

- `paper-2022-03` - In Search Of Lost Trams
- `paper-2023-13` - The Spatio-Temporal Evolution Of Sydney's Tram Network
- `paper-2024-07` - An Agent-Based Simulation Model For The Growth Of The Sydney Trains Network
- `paper-2024-11` - Co-Evolution Of Public Transport Access And Ridership
- `paper-2024-12` - Transit Modal Complementarity

Packaging rule: do not copy the baseline historical Sydney GTFS files into every per-paper package. Per-paper packages should point to this shared source and separately package only paper-specific scripts, derived data, or outputs that are not already covered by the public archive.

Local-path note: if older local copies were under iCloud or `Documents/Data`, treat those paths as noncanonical and possibly stale. The public HDL/DOI pointer is the durable source.
