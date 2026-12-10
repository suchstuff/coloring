# Test guide
Geometry: no unintended gaps/overlaps, stable IDs, valid polygons, adjacency and sample points.
Mixing: endpoint symmetry, bounds, deterministic rounding, spatial weights, chained colors.
Paths: valid wrong moves accepted, invalid geometry rejected, cross-direction links, overwrite.
Bloom: only small closed regions fill; open regions remain empty; wrong boundaries still fill; edits recalculate; deterministic replay.
Puzzle: replay solution reaches every target; assess alternative paths and trivial solutions.
State: undo/reset restore all derived colors and progress.
Interaction: real iPhone drag/tap, large hit areas, pinch without accidental move.
Visual: unfinished and finished art review, readable borders, no paving-block look.
Report actual test execution; syntax checks are not browser tests.