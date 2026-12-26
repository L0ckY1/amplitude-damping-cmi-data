Numerical verification data for nonlinear conditional mutual information loss
under quantum channels

Zishuo Wang
Department of Physics, Nanjing University, Nanjing, China

These JSON files accompany the manuscript "Nonlinear loss of conditional
mutual information under quantum channels: a dimension-independent bound and
sharp amplitude-damping rates." They record numerical checks on constructed
finite-dimensional quantum states and channels. The manuscript gives the
analytical proofs.

Files

  results.json
    Output of verify.py. Includes explicit amplitude-damping examples
    (witnesses), conditional-mutual-information duality and complementary
    channels (duality_and_general_channels), the relative-entropy deficit
    integral (deficit), and the multiscale testing-fidelity example
    (multiscale).

  revision-results.json
    Output of revision_checks.py. Includes the refined scalar interpolation
    bound (interpolation), zero-loss examples (noninjective), a reference-free
    rank-two example (no_reference), full-rank smoothing (smoothing),
    generalized amplitude damping (GAD), and the complementary-dephasing check
    for the construction in Eq. (13) (W13_dephasing).

  SHA256SUMS
    Integrity checks for this README and both JSON files.

Reading and verification

The data are UTF-8 JSON and can be read with a standard JSON parser. Both files
include a NumPy version and an all_passed flag for the recorded script checks.
Information quantities use natural logarithms as in the manuscript. To verify
file integrity after extraction, run shasum -a 256 -c SHA256SUMS on macOS or
sha256sum -c SHA256SUMS on Linux.

The generating Python scripts and run commands are in the manuscript's
companion supplementary materials. The recorded environment used Python 3.13.2
and NumPy 2.2.3. The scripts require no external data. Floating-point results
can differ in their last digits across environments.
