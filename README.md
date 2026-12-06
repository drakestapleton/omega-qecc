# omega-qecc

**Quantum Error-Correcting Codes (qLDPC / QECC / Holon)**

## What This Unlocks
Standalone Pure Seeded Omega (OM-2) + Lean 4 verification suite for quantum LDPC codes, QECC distance/threshold certificates, Holon stabilizer fidelity, quantum metrology, and topological quantum computing.

> **Honest Scope:** All open conjectures remain explicitly open unless unconditionally proved. Every claim in this repository is scoped strictly to the formally verified Lean 4 theorems, pure seeded `OM-2` witnesses, and hardware/audit receipts archived here.

This repository is a dedicated standalone mirror of the **Quantum Error-Correcting Codes (qLDPC / QECC / Holon)** track from [`omega-principia`](https://interplane.io/drakestapleton/omega-principia), preserving canonical Owl Library of Liberty numbering while making every paper, Lean proof, pure-`.om` source, and receipt directly browsable.

## Track Summary
- **3-Node `OMSC01` Capsules (`.omp`):** 24
- **Live Zenodo Publications:** 24
- **Lean 4 Proof Files (`.lean`):** 29
- **Pure Seeded `OM-2` Source Files (`.om`):** 79
- **Tracked Archive Files:** 345

## Archived Papers & Live Zenodo DOIs
| Paper Stem | Capsule (`.omp`) | Live Zenodo DOI |
| :--- | :--- | :--- |
| `holon_external_audit` | `paper/holon_external_audit.omp` | [10.5281/zenodo.24754050](https://zenodo.org/records/24754050) |
doi=10.5281/zenodo.24754050
url=https://zenodo.org/records/24754050
| `holon_lorentz_gauge` | `paper/holon_lorentz_gauge.omp` | [10.5281/zenodo.24754384](https://zenodo.org/records/24754384) |
doi=10.5281/zenodo.24754384
url=https://zenodo.org/records/24754384
| `holon_omega_bench` | `paper/holon_omega_bench.omp` | [10.5281/zenodo.24754087](https://zenodo.org/records/24754087) |
doi=10.5281/zenodo.24754087
url=https://zenodo.org/records/24754087
| `holon_stabfid6b` | `paper/holon_stabfid6b.omp` | [10.5281/zenodo.24754277](https://zenodo.org/records/24754277) |
doi=10.5281/zenodo.24754277
url=https://zenodo.org/records/24754277
| `pfr_qldpc_hw` | `paper/pfr_qldpc_hw.omp` | [10.5281/zenodo.24754077](https://zenodo.org/records/24754077) |
doi=10.5281/zenodo.24754077
url=https://zenodo.org/records/24754077
| `phys_quantum_yb_integrability` | `paper/phys_quantum_yb_integrability.omp` | [10.5281/zenodo.24812082](https://zenodo.org/records/24812082) |
doi=10.5281/zenodo.24812082
url=https://zenodo.org/records/24812082
| `phys_topo_qc_anyons_qldpc` | `paper/phys_topo_qc_anyons_qldpc.omp` | [10.5281/zenodo.24812138](https://zenodo.org/records/24812138) |
doi=10.5281/zenodo.24812138
url=https://zenodo.org/records/24812138
| `qecc_189_131_10_first_d10_codetables_world_record_lean4` | `paper/qecc_189_131_10_first_d10_codetables_world_record_lean4.omp` | [10.5281/zenodo.24773141](https://zenodo.org/records/24773141) |
doi=10.5281/zenodo.24773141
url=https://zenodo.org/records/24773141
| `qecc_231_183_8_d8_world_record` | `paper/qecc_231_183_8_d8_world_record.omp` | [10.5281/zenodo.24766421](https://zenodo.org/records/24766421) |
doi=10.5281/zenodo.24766421
url=https://zenodo.org/records/24766421
| `qecc_245_197_8_d8_world_record` | `paper/qecc_245_197_8_d8_world_record.omp` | [10.5281/zenodo.24767422](https://zenodo.org/records/24767422) |
doi=10.5281/zenodo.24767422
url=https://zenodo.org/records/24767422
| `qecc_248_208_7_d7_world_record` | `paper/qecc_248_208_7_d7_world_record.omp` | [10.5281/zenodo.24766181](https://zenodo.org/records/24766181) |
doi=10.5281/zenodo.24766181
url=https://zenodo.org/records/24766181
| `qecc_248_216_6_d6_world_record` | `paper/qecc_248_216_6_d6_world_record.omp` | [10.5281/zenodo.24766040](https://zenodo.org/records/24766040) |
doi=10.5281/zenodo.24766040
url=https://zenodo.org/records/24766040
| `qecc_252_192_10_twelve_d10_codetables_world_records_lean4` | `paper/qecc_252_192_10_twelve_d10_codetables_world_records_lean4.omp` | [10.5281/zenodo.24787920](https://zenodo.org/records/24787920) |
doi=10.5281/zenodo.24787920
url=https://zenodo.org/records/24787920
| `qecc_252_198_9_d9_quintuple_crown_world_record` | `paper/qecc_252_198_9_d9_quintuple_crown_world_record.omp` | [10.5281/zenodo.24767806](https://zenodo.org/records/24767806) |
doi=10.5281/zenodo.24767806
url=https://zenodo.org/records/24767806
| `qecc_252_204_8_d8_world_record` | `paper/qecc_252_204_8_d8_world_record.omp` | [10.5281/zenodo.24766202](https://zenodo.org/records/24766202) |
doi=10.5281/zenodo.24766202
url=https://zenodo.org/records/24766202
| `qecc_252_210_7_d7_world_record` | `paper/qecc_252_210_7_d7_world_record.omp` | [10.5281/zenodo.24765817](https://zenodo.org/records/24765817) |
doi=10.5281/zenodo.24765817
url=https://zenodo.org/records/24765817
| `qecc_252_220_6_d6_world_record` | `paper/qecc_252_220_6_d6_world_record.omp` | [10.5281/zenodo.24766063](https://zenodo.org/records/24766063) |
doi=10.5281/zenodo.24766063
url=https://zenodo.org/records/24766063
| `qecc_252_228_5_and_general_bh_qls_laws` | `paper/qecc_252_228_5_and_general_bh_qls_laws.omp` | [10.5281/zenodo.24765445](https://zenodo.org/records/24765445) |
doi=10.5281/zenodo.24765445
url=https://zenodo.org/records/24765445
| `qecc_44_4_11_unitary_4circ_lean4` | `paper/qecc_44_4_11_unitary_4circ_lean4.omp` | [10.5281/zenodo.24807448](https://zenodo.org/records/24807448) |
doi=10.5281/zenodo.24807448
url=https://zenodo.org/records/24807448
| `qecc_62_10_13_hilbert90_lean4` | `paper/qecc_62_10_13_hilbert90_lean4.omp` | [10.5281/zenodo.24804525](https://zenodo.org/records/24804525) |
doi=10.5281/zenodo.24804525
url=https://zenodo.org/records/24804525
| `qecc_66_4_15_dft3_6circ_lean4` | `paper/qecc_66_4_15_dft3_6circ_lean4.omp` | [10.5281/zenodo.24807352](https://zenodo.org/records/24807352) |
doi=10.5281/zenodo.24807352
url=https://zenodo.org/records/24807352
| `qecc_68_4_16_unitary_4circ_lean4` | `paper/qecc_68_4_16_unitary_4circ_lean4.omp` | [10.5281/zenodo.24805913](https://zenodo.org/records/24805913) |
doi=10.5281/zenodo.24805913
url=https://zenodo.org/records/24805913
| `qecc_74_2_18_hilbert90_lean4` | `paper/qecc_74_2_18_hilbert90_lean4.omp` | [10.5281/zenodo.24805542](https://zenodo.org/records/24805542) |
doi=10.5281/zenodo.24805542
url=https://zenodo.org/records/24805542
| `qecc_d9_83_records_triad_flagship_monograph` | `paper/qecc_d9_83_records_triad_flagship_monograph.omp` | [10.5281/zenodo.24768942](https://zenodo.org/records/24768942) |

## Reproducing & Verifying Locally
```sh
shasum -a 256 -c docs/evidence/SHA256SUMS.txt
for f in paper/*.omp; do omega-inspector verify-capsule "$f" --json; done
```

## License & Author
- **Author:** M. Drake Stapleton (ORCID [0009-0002-6890-7111](https://orcid.org/0009-0002-6890-7111))
- **License:** `Apache-2.0 WITH LLVM-exception` (see [LICENSE](LICENSE) and [NOTICE](NOTICE)).
