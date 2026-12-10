<p align="center"><img src="assets/profile.jpg" width="240" alt="omega-qecc emblem" /></p>

# `omega-qecc` — Loop 3 Permissionless Scoreboards: Quantum Error-Correcting Codes, `codetables.de` Records & 2D qLDPC

> **Machine-Native Habitat & Loop 3 Positioning (Permissionless Scoreboards, Not Gatekeepers):** Zero cold-outreach pitches to skeptical maintainers and zero waiting in line for journal peer review. `omega-qecc` is the quantum coding-theory scoreboard engine inside the **Machine-Native Habitat & Closed-Loop Compounding** stack — external credibility comes strictly from self-verifying, permissionless wins on canonical open coding-theory leaderboards (`162` live-unbeaten `codetables.de` stabilizer QECC entries + hardware-aware 2D qLDPC codes) and reproducible single-command offline verification challenges (`sh scripts/verify_omega_qecc.sh`).
>
> **Non-Negotiable Epistemic Floor:** `0 sorry`, `0 native_decide`, `-DwarningAsError=true`, mandatory load-bearing negative controls and mutation kills (`6/6` Lean 4 `neg_ctrl_*` refuted + `3/3` single-symbol $\mathbb{F}_4$ tamper kills), multi-node bit-exact parity across `24/24` 672-byte `OMSC01` capsules, `gpu_verdict: NOT_RUN` (`CPU_ONLY`), and explicit `OPEN` / `NOT_RUN` / `NOT_QUALIFIED` boundaries. Nothing for sale, no login, no telemetry.

## What This Unlocks
Quantum computers lose information rapidly to environmental noise unless logical qubits are protected inside error-correcting codes. `omega-qecc` packages **162 live-unbeaten binary stabilizer QECC parameter records (`d = 5..18`)** against Markus Grassl's `codetables.de` table (live-audited `2026-12-06`, `+1` minimum distance across 8 headline root codes including `[[189, 131, 10]]_2`, `[[252, 192, 10]]_2`, and `[[189, 137, 9]]_2`), alongside **hardware-aware 2D Bivariate-Bicycle (BB) qLDPC codes** (`BB(15x6) [[180, 8, 16]]`, `BB(18x6) [[216, 12, 12]]`, `BB(12x9) [[216, 8, 14]]`) engineered for thickness-2 biplanar superconducting couplers and depth-7 CNOT schedules — backed by **100% pure seeded Omega (`OM-2`) verifiers**, **standalone Magma distance scripts**, **Lean 4 formal theorems**, and **24 live Zenodo `OMSC01` capsules**.

> **Honest Scope:** Exact dual minimum distances for the large `codetables.de` Hermitian stabilizer root codes are independently certified via the staged Magma script [`verify_all_14_root_qecc.m`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/verify_all_14_root_qecc.m) (`MinimumWeight(Dual(C))` / Brouwer–Zimmermann), while pure-OM-2 and Python verifiers mechanically check exact $\mathbb{F}_4$ rank, Hermitian self-orthogonality ($H \cdot \overline{H}^T = 0$), CSS orthogonality ($H_X H_Z^T = 0$), biplanar layout, and tamper rejection. Novel BB qLDPC code distances are upper-bounded by explicit minimum-weight logical witnesses ($d \le d_{\text{wit}}$). Every claim is scoped strictly to the verified proofs, scripts, and receipts archived here.

---

## Flagship Verified Milestones

| Milestone | Headline Result | Verification Artifact |
| :--- | :--- | :--- |
| **162 Live-Unbeaten `codetables.de` QECC Records (`d = 5..18`)** | **8 / 8** headline Hermitian stabilizer root codes and **162** derived `(n, k)` entries beat live `codetables.de` (`2026-12-06`) by **`+1` minimum distance** | [`beaten_162_codetables.csv`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/beaten_162_codetables.csv), [`verify_all_14_root_qecc.m`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/verify_all_14_root_qecc.m), [`DIFF_VS_LIVE_20261206.md`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/DIFF_VS_LIVE_20261206.md) |
| **Flagship `d = 10` & `d = 9` Root Codes** | **`[[189, 131, 10]]_2`**, **`[[252, 192, 10]]_2`**, and **`[[189, 137, 9]]_2`**: exact $\mathbb{F}_4$ rank (`29`, `30`, `26`), exact Hermitian self-orthogonality (`herm_errs = 0`), and `3/3` single-symbol tamper rejection | [`H_189_131_10_GF4.txt`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/H_189_131_10_GF4.txt), [`H_252_192_10_GF4.txt`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/H_252_192_10_GF4.txt), [`H_189_137_9_GF4.txt`](experiments/impact_pack_2026/packets/codetables_qecc_162_unbeaten/H_189_137_9_GF4.txt) |
| **High-Distance `d = 11..18` Hilbert-90 / Unitary 4-Circulant Codes** | `[[44, 4, 11]]_2`, `[[62, 10, 13]]_2`, `[[66, 4, 15]]_2`, `[[68, 4, 16]]_2`, and `[[74, 2, 18]]_2` | [`QECC74K2D18.lean`](proofs/QECC74K2D18.lean), [`qecc_74_2_18_hilbert90_lean4.omp`](paper/qecc_74_2_18_hilbert90_lean4.omp) |
| **Hardware-Aware 2D qLDPC Codes (`BB(15x6)`, `BB(18x6)`, `BB(12x9)`)** | Thickness-2 biplanar couplers, max stabilizer weight `6`, max qubit degree `6`, depth-7 CNOT schedule, CSS exactness (`css_zero = 0`), and Lean 4 formal certificates | [`src/omsci_pfr_qldpc_hw.om`](src/omsci_pfr_qldpc_hw.om), [`proofs/PfrQldpcHw.lean`](proofs/PfrQldpcHw.lean), [`paper/pfr_qldpc_hw.omp`](paper/pfr_qldpc_hw.omp) |

---

## One-Command Offline Verification

```sh
sh scripts/verify_omega_qecc.sh
```

This standalone script verifies:
1. Canonical `Apache-2.0 WITH LLVM-exception` `LICENSE` digest (`c4cdd93a...`), zero C/C++/CUDA files (`.c`/`.h`/`.cu`), and zero private host paths.
2. Exact 162-row `beaten_162_codetables.csv` audit plus exact $\mathbb{F}_4$ rank, Hermitian self-orthogonality ($H \cdot \overline{H}^T = 0$), and 1-symbol tamper negative controls on all three flagship generator matrices (`H_189_131_10_GF4.txt`, `H_252_192_10_GF4.txt`, `H_189_137_9_GF4.txt`).
3. Cryptographic integrity of all **24 / 24** 3-node `OMSC01` capsules (`paper/*.omp`) via `omega-inspector verify-capsule`.
4. Static hazard scan (`omega-inspector scan --strict`, `rc=0 CLEAN`) and live native compilation + execution of `src/omsci_pfr_qldpc_hw.om` (verifying `BB(15x6)`, `BB(18x6)`, `BB(12x9)`, `BB(12x6)`, `BB(12x12)` CSS orthogonality, weight/degree bounds, biplanar partition, and logical witnesses).
5. Standalone Lean 4 verification of `proofs/PfrQldpcHw.lean` (when `lean` is installed) and `docs/evidence/SHA256SUMS.txt` (`100% OK`).

---

## Formal Lean 4 Verification (`#print axioms` & Broken-Model Negative Controls)

Standalone zero-Mathlib `proofs/PfrQldpcHw.lean` compiles cleanly under Lean `4.32.2` (`rc=0`), certifying `15 / 15` theorems (`13` axiom-free `[]`, `2` `[propext, Quot.sound]`, including universal BB weight/degree bounds, thickness-2 biplanar partition, depth-7 CNOT schedule, and `BB(15x6)`, `BB(12x6)`, `BB(18x6)`, `BB(12x9)` witnesses):
- `sorry_count: 0`, `native_decide_count: 0`
- `axioms: [propext, Quot.sound]` (`13/15` theorems completely axiom-free `[]`)
- **Broken-model negative controls refuted (`6/6 PASS`, all `[]` axiom-free):** `neg_ctrl_1_single_bit_error_breaks_ker_hx`, `neg_ctrl_2_perturbed_hz_breaks_css`, `neg_ctrl_3_weight7_violates_cap`, `neg_ctrl_4_overlapping_layers_not_disjoint`, `neg_ctrl_5_zero_vector_not_weight16`, and `neg_ctrl_6_trivial_code_no_overhead_gain`.

---

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 24
- **Live Zenodo Publications:** 24
- **Lean 4 Proof Files (`.lean`):** 29
- **Pure Seeded `OM-2` Source Files (`.om`):** 79
- **Upstream `codetables.de` Packet:** `162` beaten `(n, k)` entries + `verify_all_14_root_qecc.m` Magma verifier

## Archived Papers & Live Zenodo DOIs

| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `holon_external_audit` | `paper/holon_external_audit.omp` | [10.5281/zenodo.24754050](https://zenodo.org/records/24754050) |
| `holon_lorentz_gauge` | `paper/holon_lorentz_gauge.omp` | [10.5281/zenodo.24754384](https://zenodo.org/records/24754384) |
| `holon_omega_bench` | `paper/holon_omega_bench.omp` | [10.5281/zenodo.24754087](https://zenodo.org/records/24754087) |
| `holon_stabfid6b` | `paper/holon_stabfid6b.omp` | [10.5281/zenodo.24754277](https://zenodo.org/records/24754277) |
| `pfr_qldpc_hw` | `paper/pfr_qldpc_hw.omp` | [10.5281/zenodo.24754077](https://zenodo.org/records/24754077) |
| `phys_quantum_yb_integrability` | `paper/phys_quantum_yb_integrability.omp` | [10.5281/zenodo.24812082](https://zenodo.org/records/24812082) |
| `phys_topo_qc_anyons_qldpc` | `paper/phys_topo_qc_anyons_qldpc.omp` | [10.5281/zenodo.24812138](https://zenodo.org/records/24812138) |
| `qecc_189_131_10_first_d10_codetables_world_record_lean4` | `paper/qecc_189_131_10_first_d10_codetables_world_record_lean4.omp` | [10.5281/zenodo.24773141](https://zenodo.org/records/24773141) |
| `qecc_231_183_8_d8_world_record` | `paper/qecc_231_183_8_d8_world_record.omp` | [10.5281/zenodo.24766421](https://zenodo.org/records/24766421) |
| `qecc_245_197_8_d8_world_record` | `paper/qecc_245_197_8_d8_world_record.omp` | [10.5281/zenodo.24767422](https://zenodo.org/records/24767422) |
| `qecc_248_208_7_d7_world_record` | `paper/qecc_248_208_7_d7_world_record.omp` | [10.5281/zenodo.24766181](https://zenodo.org/records/24766181) |
| `qecc_248_216_6_d6_world_record` | `paper/qecc_248_216_6_d6_world_record.omp` | [10.5281/zenodo.24766040](https://zenodo.org/records/24766040) |
| `qecc_252_192_10_twelve_d10_codetables_world_records_lean4` | `paper/qecc_252_192_10_twelve_d10_codetables_world_records_lean4.omp` | [10.5281/zenodo.24787920](https://zenodo.org/records/24787920) |
| `qecc_252_198_9_d9_quintuple_crown_world_record` | `paper/qecc_252_198_9_d9_quintuple_crown_world_record.omp` | [10.5281/zenodo.24767806](https://zenodo.org/records/24767806) |
| `qecc_252_204_8_d8_world_record` | `paper/qecc_252_204_8_d8_world_record.omp` | [10.5281/zenodo.24766202](https://zenodo.org/records/24766202) |
| `qecc_252_210_7_d7_world_record` | `paper/qecc_252_210_7_d7_world_record.omp` | [10.5281/zenodo.24765817](https://zenodo.org/records/24765817) |
| `qecc_252_220_6_d6_world_record` | `paper/qecc_252_220_6_d6_world_record.omp` | [10.5281/zenodo.24766063](https://zenodo.org/records/24766063) |
| `qecc_252_228_5_and_general_bh_qls_laws` | `paper/qecc_252_228_5_and_general_bh_qls_laws.omp` | [10.5281/zenodo.24765445](https://zenodo.org/records/24765445) |
| `qecc_44_4_11_unitary_4circ_lean4` | `paper/qecc_44_4_11_unitary_4circ_lean4.omp` | [10.5281/zenodo.24807448](https://zenodo.org/records/24807448) |
| `qecc_62_10_13_hilbert90_lean4` | `paper/qecc_62_10_13_hilbert90_lean4.omp` | [10.5281/zenodo.24804525](https://zenodo.org/records/24804525) |
| `qecc_66_4_15_dft3_6circ_lean4` | `paper/qecc_66_4_15_dft3_6circ_lean4.omp` | [10.5281/zenodo.24807352](https://zenodo.org/records/24807352) |
| `qecc_68_4_16_unitary_4circ_lean4` | `paper/qecc_68_4_16_unitary_4circ_lean4.omp` | [10.5281/zenodo.24805913](https://zenodo.org/records/24805913) |
| `qecc_74_2_18_hilbert90_lean4` | `paper/qecc_74_2_18_hilbert90_lean4.omp` | [10.5281/zenodo.24805542](https://zenodo.org/records/24805542) |
| `qecc_d9_83_records_triad_flagship_monograph` | `paper/qecc_d9_83_records_triad_flagship_monograph.omp` | [10.5281/zenodo.24768942](https://zenodo.org/records/24768942) |

## Ecosystem Links
- **Umbrella Proof Library:** [`omega-principia`](https://github.com/drakestapleton/omega-principia)
- **Sibling Standalone Math Repos:** [`omega-fmm`](https://github.com/drakestapleton/omega-fmm) (71 Unbeaten FMM Schemes & FP64-on-BF16 RNS Bridge) · [`omega-math`](https://github.com/drakestapleton/omega-math) (Analytic Number Theory Phase-7/8 Prime Gaps & Open Erdos #302 + Zero-Alloc NTT Big-Math) · [`omega-combinatorics`](https://github.com/drakestapleton/omega-combinatorics) (Legendre Pairs & Butson Hadamard) · [`omega-atsp`](https://github.com/drakestapleton/omega-atsp) (Exact ATSP)

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** `Apache-2.0 WITH LLVM-exception` (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
