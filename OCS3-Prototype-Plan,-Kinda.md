## Stage 1

The idea here is to build out

- a model that supports core features and doesn't preclude wish-list features
- a server design that’s simple and maintainable and gives high confidence of correctness
- minimal implementations of
  - programs
  - observations
  - targets and guiding
  - sequences
- support for instruments that are interesting in different ways
  - F2
  - GMOS
  - GHOST
  - NIRI



So we would like to do this in the absence of a UI, until we can get Carlos for Stage 2.

Deliverable would be
- clean, documented model and server ready for elaboration into production
- deployment/management strategy
- `curl`-based interface for supported operations
- clear plan for implementing remaining operations

## Stage 2

The idea here is to build out a web-based UI, leveraging knowledge currently being accumulated on the Seqexec project.


