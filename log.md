# Work Log — Problem 44 (`rydberg-robust-cz`)

All runs performed independently from scratch on CPU (Linux x86_64, Python 3.13.18, NumPy 2.5.4, SciPy 1.18.1, GCC 14). No previously submitted or published pulse arrays were downloaded, read, or used for warm-starting.

## 2026-12-25 14:20–14:24 UTC — Setup, record check, kernel verification, and Phase 1 global discovery
- Checked `OpenRSI-Foundation/physics-commons` (`--state all`, `"Problem 44" in:title`). Identified live accepted 2,048-segment checker-certified record as **#153** (`7159369251620987/500000000000000 = 14.318738503241974`), superseding **#90** (`14.318766336776192`) and **#234** (`14.319250...`). Noted open submission **#7675** (`14.318766315487233`, only beats #90, not #153), written-review 65,536-segment exact-gate existence **#600** (`14.3187373`), and lower bounds **#5190** (`> 14.3187` finite-tol, `> 14.3187372` exact).
- Implemented exact closed-form `SU(2)` propagator + reverse-mode adjoint gradient in C (`rydberg_kernel.c`, `librydberg.so`), using the exact identity `w_- = beta / 2` for the antisymmetric leakage derivative in the `|11>` block.
- Verified all 13 state/derivative components against the interval propagator to `5.55e-17`–`4.00e-16` (`|beta_r1 - beta_1r| = 0.0`) and central finite-difference gradients (`phi`, `r`, `h`) to `4e-10`–`8e-9` across all 5 metrics; benchmarked `0.233 ms/call` at `N = 2048`.
- **Phase 1** (`phase1_discover.py`): 160 random starts at `T = 15.5, N = 128` (159/160 reached `f < 1e-16`) plus 60 direct starts at `T = 14.4`. All 73 continued seeds converged to the same smooth optimal branch at `T = 14.326171875` (`N = 128`, `TV ≈ 11.163`, `phi in [-1.327, 1.751]`).

## 2026-12-25 14:24–14:29 UTC — Uniform scaling and finite-tolerance discovery
- **Phase 2** (`phase2_refine.py`), exact uniform mesh:
  - `N = 128`: `T = 14.3261713714600`
  - `N = 256`: `T = 14.3205924530029`
  - `N = 512`: `T = 14.3192008514404`
  - `N = 1024`: `T = 14.3188531492352`
  - `N = 2048`: `T = 14.3187663265169` (already below #90's `14.318766336776192`)
  - `N = 4096`: `T = 14.318744750000`
  - `N = 8192`: `T = 14.318739171875`
- Measured uniform finite-tolerance scaling (`d1, d2 <= 9.98e-9`, `e1^2, e2^2 <= 1e-10`):
  - `N = 2048`: `T = 14.318754759338`
  - `N = 4096`: `T = 14.318733207245`
  - `N = 8192`: `T = 14.318727819824` (Richardson `T_inf_finite ≈ 14.318726024`)
- Verified PMP amplitude sensitivity `W(t) = -(dL/dr_k)/h_k` is constant to `±2.5e-5` relative across `[0, T]`, confirming `|Omega(t)| = 1` optimal.

## 2026-12-25 14:29–15:15 UTC — Non-uniform Holder meshing and Newton-QP polishing
- Swept asymptotic Holder meshes `rho ~ (|phi'|^2 + eps)^(p/2)` and refined with smooth linear-norm hinge (`mode = 4`) plus 5-constraint Jacobi-preconditioned dual-QP Newton restoration:
  - `phase4_optimize_h.py` (`p = 0.75, eps = 5e-3`): `T = 14.318738748914`
  - `phase7_sqp.py` / `phase8_true_sqp.py`: `T = 14.318738713522` — first `check.py`-certified pulse (`valid: true`, `state_error2_upper = 9.9980e-11`, `derivative_norm_upper = 9.9970e-9`, `enclosure_width = 7.13e-56`).
  - `phase11` / `phase12` (`p = 2/3, eps = 1e-4`): `T = 14.318738519007875`, `check.py` `valid: true` (`+1.577e-8` above #153).
  - `phase14` / `phase15`: `T = 14.31873851614808` (`+1.291e-8` above #153).
- At `N = 32` exact, observed that exact L2 phase-quantization and arc-deficiency meshes beat Holder by `19.6%` (`err = 4.680e-2` vs `5.596e-2`).

## 2026-12-25 15:28–16:05 UTC — Exact target-state manifold sweep and all-order arc-deficiency mesh (beats #153)
- Computed exact KKT shadow prices at `phase15_best`: `e1` accounts for `-1.072e-5`, `e2` for `-1.027e-6`, `d1` for `-1.149e-8`, `d2` for `-1.889e-8` (`|b1| = 9.99995e-6`, `arg(b1) = -1.114`, `al/(-z^2) - 1 ≈ +9.9999e-6 i`).
- Built dedicated C adjoint kernel `rydberg_tgt.c` (`librydberg_tgt.so`) for the well-conditioned target-state least-squares problem (`b1 = b1_mag * exp(i chi)`, `cz_phase = ±9.99995e-6`, `beta = d1 = d2 = 0`).
- **Phase 19/20** (`phase20_victory.py`):
  - Swept `chi = arg(b1)` globally over `[-pi, pi]` and both `cz_phase` signs; confirmed `+sqrt(9.9999e-11)` strictly beats `-sqrt(9.9999e-11)` by `~2.1e-6`, with minimum near `chi ≈ -1.20`.
  - Compared 20 meshes on the exact zero-stiffness problem (`d1 = d2 = beta = 0`, `chi = -1.20`):
    - `hu15`: `14.31873861307526`
    - `p=0.67, eps=5e-5`: `14.31873856815338`
    - `SPLINE-L2`: `14.31873853104401`
    - `SPLINE-ARC`: **`14.31873851151276`** (`+8.271e-9` above #153 even with `d1 = d2 = beta = 0`)
  - Unlocked `d1, d2 <= 9.9999e-9` via Newton-QP on `SPLINE-ARC`: **`T = 14.318738486372757`**, `check.py` `valid: true` (`-1.687e-8` below #153).
- **Phase 21** (`phase21_deep_record.py`):
  - Re-unlocked `hu20-ref` (`SPLINE-ARC`) down to **`T = 14.318738485722760`**, `check.py` `valid: true` (`-1.752e-8` below #153).
  - Also verified 8-pt Gauss-Legendre `GL-ARC` from `N = 4096` (`14.318738492929329`, `-1.031e-8` below #153).
- **Phase 22** (`chi` polish around `-1.1997` on `SPLINE-ARC`):
  - `chi = -1.2397`: `14.318738512953715`
  - `chi = -1.1597`: `14.318738487971716`
  - `chi = -1.1197`: **`14.318738479491717`**, `check.py` `valid: true` (`-2.375e-8` below #153).
- **Phase 23** (`chi = -1.135 .. -0.960` on `SPLINE-ARC`):
  - **`chi = -1.1350`**: `T(d=0) = 14.3187384842827` -> **`T = 14.318738458827672`**, exported at `Q = 10^16` as `71593692294138361/5000000000000000` (`-4.44143018e-8` below #153).
  - `chi = -1.0600`: `14.318738516265640`
  - `chi = -1.0000`: `14.318738601488393`
  - `chi = -0.9600`: `14.318738641178392`
- Re-checked `OpenRSI-Foundation/physics-commons` (`--state all`, `"Problem 44" in:title`) at `2026-12-25T16:05:57Z`: no newer submissions since #7675 (`14.318766315487233`).
- Final offline certification of `submission/` recorded in `check_output.txt`.
