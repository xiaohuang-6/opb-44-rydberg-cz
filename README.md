# OpenPhysics-Bench Problem 44 (`rydberg-robust-cz`)

Constructive, interval-certified improvement to the live accepted 2,048-segment duration record for a short amplitude-robust global Rydberg CZ gate under ideal blockade, independent quasistatic amplitude errors, and fixed local Z corrections.

This problem is from **OpenPhysics-Bench** (`rydberg-robust-cz`, [Problem 44](https://openrsi.foundation/openrsi-physics/#task-rydberg-robust-cz)). No task or checker files are redistributed in this repository.

## Result

- **Exact duration**: `71593692294138361/5000000000000000` (`≈ 14.318738458827672`)
- **Segments**: `2048` piecewise-constant complex controls with integer scale `Q = 10000000000000000` (`10^16`), all strictly inside/on the exact unit disk (`x*x + y*y <= Q*Q`)
- **Milestone / Score**: `L2`, `30.0` (built-in records table), `valid: true`, `level: "A"`
- **Certified upper bounds** (both resolutions, `substeps = [2059, 4118]`, `enclosure_width = 7.099494188193277e-56`):
  - `state_error2_upper <= 1e-10`
  - `derivative_norm_upper <= 1e-8`
  - `infidelity_upper <= 1e-10`
  (Exact values are recorded in [`check_output.txt`](check_output.txt).)
- **Pulse file**: [`submission/pulse.json`](submission/pulse.json) (`105476` bytes, SHA-256 `d1000bcdb2bb7234627c6d1d667cf235db23a954817fc30a4dbd624ce5faadeb`)

## Comparison with Prior Results

| Submission | Type | Exact / Reported Duration | Diff (`ours - ref`) |
| --- | --- | --- | --- |
| Reference paper (`PRX Quantum 4, 020336 (2023)`, sec. III.A) | published incumbent | `~14.32` | `≈ -1.26e-3` |
| [Physics Commons #234](https://github.com/OpenRSI-Foundation/physics-commons/issues/234) | accepted, 512 segs | `31488363752063/2199023255552` (`≈ 14.319250`) | `≈ -5.12e-4` |
| [Physics Commons #90](https://github.com/OpenRSI-Foundation/physics-commons/issues/90) | accepted, 2048 segs | `14.318766336776192` | `≈ -2.788e-5` |
| [Physics Commons #7675](https://github.com/OpenRSI-Foundation/physics-commons/issues/7675) | open (`checker-passed`), 2048 segs | `14.318766315487233` | `≈ -2.786e-5` |
| **[Physics Commons #153](https://github.com/OpenRSI-Foundation/physics-commons/issues/153)** | **previous accepted 2048-seg record** | `7159369251620987/500000000000000` (`≈ 14.318738503241974`) | **`-222071509/5000000000000000` (`-4.44143018e-8`)** |
| **This work** | **2048 segs, interval-certified** | **`71593692294138361/5000000000000000` (`≈ 14.318738458827672`)** | **`0`** |

For context on non-2048-segment bounds (not directly superseded as lower bounds or unsegmented existence results): [Physics Commons #600](https://github.com/OpenRSI-Foundation/physics-commons/issues/600) reports a 65,536-segment exact-gate existence result at `14.3187373` (written review, not checker-passed under the 2,048-segment cap), and [Physics Commons #5190](https://github.com/OpenRSI-Foundation/physics-commons/issues/5190) proves lower bounds `> 14.3187` (finite tolerances) and `> 14.3187372` (exact robust gate). Our submission strictly improves the certified 2,048-segment constructive upper bound; it makes no claim about L3/L4 (proved unattainable in #90, #153, #5190) or about exact global optimality.

## Method Summary

Built completely from scratch without loading or warm-starting from any published or previously submitted pulse:

1. **Exact closed-form C adjoint kernel**: Exploited the exact decoupling of the two-atom blockade block into a two-level system at coupling `sqrt(2)` plus the identity `w_- = beta / 2` for the antisymmetric leakage derivative, reducing the 13-component dynamics to two 4-component blocks propagated by closed-form `SU(2)` matrix exponentials with exact reverse-mode adjoint gradients (`~0.23 ms/eval` at `N = 2048`).
2. **Global branch discovery**: 220 diverse random initializations (Fourier, even/odd symmetric, chirps, piecewise-constant steps) at `N = 128` all converged to the same smooth optimal phase branch (`T = 14.326171875` at `N = 128`), refined uniformly to `N = 2048` (`T = 14.3187663265169`, `N = 4096` `14.3187447500`, `N = 8192` `14.3187391719`).
3. **All-order arc-deficiency mesh optimization**: Replaced uniform spacing and asymptotic `|phi'|^(2/3)` Hölder meshing with segment boundaries minimizing the exact piecewise-constant effective-amplitude deficiency `sum_k (h_k - |int_{t_k}^{t_{k+1}} exp(i phi(t)) dt|)` initialized from the exact L2 phase-quantization mesh on a cubic spline of the `N = 2048` smooth reference profile (`h in [0.003286, 0.163318]`).
4. **Condition-number-1 target-state manifold sweep + Newton-QP derivative unlock**: Eliminated the `10^6` Hessian stiffness mismatch between nominal error tolerances (`1e-5`) and derivative tolerances (`1e-8`) by solving an exact target-state least-squares problem (`|b1| = sqrt(9.9999e-11)` at angle `chi`, CZ phase error `+sqrt(9.9999e-11)`, `beta = d1 = d2 = 0`) over `chi = arg(b1)` (finding optimum near `chi = -1.135`), then unlocking `d1, d2 <= 9.9999e-9` via exact 5-constraint Jacobi-preconditioned dual-QP Newton restoration.
5. **Exact integer export and offline certification**: Quantized to `Q = 10^16` with rounding inside the exact unit disk (`x*x + y*y <= Q*Q`) and certified with the benchmark's `integer-interval-taylor-1.0` verifier at both 256-bit and 320-bit resolutions.

## References

- OpenPhysics-Bench Problem 44 (`rydberg-robust-cz`): https://openrsi.foundation/openrsi-physics/#task-rydberg-robust-cz
- PRX Quantum 4, 020336 (2023), section III.A: https://doi.org/10.1103/PRXQuantum.4.020336
- Earlier Physics Commons submissions referenced only for record comparison (no pulse data read or used): #90, #153, #234, #600, #5190, #7675.

## Contents

- `submission/pulse.json` — integer-encoded 2,048-segment witness (`Q = 10^16`)
- `check_output.txt` — exact JSON output of the official checker run on `submission/`
- `log.md` — chronological development log with exact intermediate measurements
- `README.md` — overview, exact comparison, and method summary
