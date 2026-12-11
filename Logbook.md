# FCC-ee High Energy Booster impedance and wake logbook

Use the commit linked to each entry to reproduce a result. The October and November entries use the **v26** lattice family. The branch names below identify separate development histories.

## Reference revisions on 10 December 2026

| Repository | Branch | Commit | Contents |
| --- | --- | --- | --- |
| KeonHKim | `v26_2_1` | [f674c4cff149](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/f674c4cff149675e9db2936c13c160a086d9235f) | [Two wall options](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/tree/f674c4cff149675e9db2936c13c160a086d9235f/fcc_ee_booster_pywit_model/data/total) with fitted RF impedance and wakes |
| ImpedanCEI | `v26_2` | [5408d1676487](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/5408d16764872bae82f9c68642edcb33a84b1cac) | [October inventory](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/blob/5408d16764872bae82f9c68642edcb33a84b1cac/fcc_ee_booster_pywit_model/data/total/v26_2/HEB_V26_2_inventory.csv) and v26 optics |
| ImpedanCEI | `main` | [9f7fd2d2c45e](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/9f7fd2d2c45e8b93f7495c44bcf844b4d79a13ac) | [June impedance and wake tables](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/tree/9f7fd2d2c45e8b93f7495c44bcf844b4d79a13ac/fcc_ee_booster_pywit_model/data/total) |

## 2026-12-10 · Verification of both wall options

**Passed** at [f674c4cff149](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/f674c4cff149675e9db2936c13c160a086d9235f). The [verification script](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/f674c4cff149675e9db2936c13c160a086d9235f/Example/verify_v26_2_release.py) reproduced the following ring totals for a Gaussian bunch with **4 mm rms length**, using the signed spectra from 0 to 50 GHz.

| Wall model | Longitudinal loss factor [V/pC] | Horizontal kick factor [V/(pC·mm)] | Vertical kick factor [V/(pC·mm)] |
| --- | ---: | ---: | ---: |
| [Smooth bare Cu](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/tree/f674c4cff149675e9db2936c13c160a086d9235f/fcc_ee_booster_pywit_model/data/total/bare_cu) · 58 MS/m | 251.9443 | 7.4985 | 7.4127 |
| [NEG on Cu](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/tree/f674c4cff149675e9db2936c13c160a086d9235f/fcc_ee_booster_pywit_model/data/total/neg_cu_rough) · 150 nm coating, 0.30 µm rms roughness | 300.5600 | 13.1047 | 13.0188 |

- **Numerical checks.** Every TXT, CSV and openPMD sample matched the reference spectra and wakes bit for bit. Both positive-loss wake files passed the sign, dipole scaling and SHA-256 checks.
- **Optics.** The [Z lattice](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/f674c4cff149675e9db2936c13c160a086d9235f/fcc_ee_booster_pywit_model/data/optics/v26_2/lattices/z/heb_ring_z.json) and [Twiss table](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/f674c4cff149675e9db2936c13c160a086d9235f/fcc_ee_booster_pywit_model/data/optics/v26_2/heb_ring_z.tfs) have identical Git blob IDs in the October upstream and November development revisions listed above.
- **Comparison with earlier tables.** The [grid study](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/f674c4cff149675e9db2936c13c160a086d9235f/docs/v26_2_1_full_wake_rf.md) attributes the change from 7.416 and 7.330 V/(pC·mm) for bare Cu to refining the transverse grid near zero frequency from 10 MHz to 1 MHz. The change in the wall integral is about 0.083 V/(pC·mm) in each plane.

### Reproduce the check

Run in a fresh directory with Python 3.12. The commands verify the published files without regenerating them.

```bash
git clone --branch v26_2_1 --single-branch https://github.com/KeonHKim/fcc_ee_booster_pywit_model.git
cd fcc_ee_booster_pywit_model
git switch --detach f674c4cff149675e9db2936c13c160a086d9235f
python -m venv .venv
. .venv/bin/activate
python -m pip install numpy==2.3.5 scipy==1.17.0 PyYAML==6.0.3 openpmd-api==0.17.1.post5
python Example/verify_v26_2_release.py --exchange
```

For regeneration, see the [two-wall export notebook](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/f674c4cff149675e9db2936c13c160a086d9235f/Example/HEB_Two_Wall_Impedance_and_Wakes.ipynb) and its [pinned component tables](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/tree/4161ccc06e23803233f848da1754b6dcbf42144f/fcc_ee_booster_pywit_model/data/total). The verification above covers the exported data. It does not rerun CST, fit the resonators or track particles.

## Change history

### 2026-11-30 · Two wall options and exchange formats

[a9e6e12c91b2](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/a9e6e12c91b2c38054c157794ee04f3a8ffdf427) reorganised `data/total` into `bare_cu` and `neg_cu_rough`. Both cases use a 30 mm pipe radius, 89,076.176 m of resistive wall, the same optics and the same non-wall components. The wall model is the only difference.

[f674c4cff149](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/f674c4cff149675e9db2936c13c160a086d9235f) added TXT, CSV and openPMD/HDF5 with unit metadata. All ten original files retained their Git blob IDs across the two commits. Each wall case contains three impedance spectra and two **0.4 mm pseudo-Green bunch wakes**. This length describes the source used to generate the wakes. The factor calculation above uses a 4 mm bunch.

| Wake file | Convention |
| --- | --- |
| `wake_sigma0p4mm_ring.ecsv` | CST longitudinal sign and ring-budget beta weighting |
| `wake_sigma0p4mm_ds_cell_exp235_positive_loss.ecsv` | Positive longitudinal loss and dipole scaling already applied for `ds_cell_exp.235` |

The [file conventions](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/f674c4cff149675e9db2936c13c160a086d9235f/docs/v26_2_1_full_wake_rf.md) give time in ns, longitudinal wake in V/pC and dipole wakes in V/(pC·mm) of source displacement. The RF fit already accounts for the 12 mm drive offset. Apply the tracking table directly at the specified element.

### 2026-11-23 · RF fit from the full transverse CST record

[4161ccc06e23](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/4161ccc06e23803233f848da1754b6dcbf42144f) used four fitted resonators per transverse plane. The longitudinal impedance and wake retain higher-order modes 1–3 and exclude the accelerating fundamental. The RF bunch wake is calculated from the fitted resonators separately from the wall wake. The transverse peak depends on the fitted tail beyond the simulated record.

[RF fit notebook](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/4161ccc06e23803233f848da1754b6dcbf42144f/Example/FCC_ee_HEB_RF_IDDEFIX_Both_Planes_Full_Wake.ipynb) · [Fitted parameters](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/tree/4161ccc06e23803233f848da1754b6dcbf42144f/fcc_ee_booster_pywit_model/data/rf_cavities/IDDEFIX_fullwake_CST) · [November modelling notes](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/4161ccc06e23803233f848da1754b6dcbf42144f/docs/v26_2_1_full_wake_rf.md)

### 2026-11-16 to 2026-11-20 · Feedback and extraction kickers

| Date | Commit | Change |
| --- | --- | --- |
| 20 Nov | [b29f88c79515](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/b29f88c79515d92172f678cf56ca8bc449ca04e6) | The [inventory](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/b29f88c79515d92172f678cf56ca8bc449ca04e6/fcc_ee_booster_pywit_model/data/total/v26_2_HOMonly_Damper_N2_RF_IDDEFIXdipoles_ExtK20/HEB_v26_2_HOMonly_Damper_N2_RF_IDDEFIXdipoles_ExtK20_inventory.csv) increased the extraction kicker count from 10 to 20 modules. The modelled kicker length rose from 4.18 to 8.36 m, reducing the resistive-wall length by 4.18 m. |
| 18 Nov | [22121a1327fc](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/22121a1327fc573923858c88ace5b7bda7aa52eb) | Added the transverse IDDEFIX budget and used optics-table positions for the two feedback striplines in the [inventory](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/22121a1327fc573923858c88ace5b7bda7aa52eb/fcc_ee_booster_pywit_model/data/total/v26_2_HOMonly_Damper_N2_RF_IDDEFIXdipoles/HEB_v26_2_HOMonly_Damper_N2_RF_IDDEFIXdipoles_inventory.csv). |
| 16 Nov | [ae9ba3c09c5c](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/ae9ba3c09c5c592ff5f33cbc06ad950cd55d8612) | Added the longitudinal higher-order-mode RF budget and two provisional feedback striplines. The [inventory](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/blob/ae9ba3c09c5c592ff5f33cbc06ad950cd55d8612/fcc_ee_booster_pywit_model/data/total/v26_2_HOMonly_Damper_N2/HEB_v26_2_HOMonly_Damper_N2_inventory.csv) still listed their positions as unknown. |

### 2026-10-26 to 2026-10-28 · v26 optics and six component families

ImpedanCEI merged [5408d1676487](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/5408d16764872bae82f9c68642edcb33a84b1cac) into `v26_2`. The budget covered resistive wall, cavities, beam position monitors, bellows, damping wigglers and extraction kickers. The development fork added [plotting and verification tools](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/tree/b6bb0bc00ea17dfd824488ea245fa164732d74c6/HEB_IW_2026/HEB_IW_2026_V26_2/Utilities&Docu) in [b6bb0bc00ea1](https://github.com/KeonHKim/fcc_ee_booster_pywit_model/commit/b6bb0bc00ea17dfd824488ea245fa164732d74c6).

### 2026-03-23 to 2026-06-04 · Initial upstream model

| Date | Commit | Change |
| --- | --- | --- |
| 4 Jun | [9f7fd2d2c45e](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/9f7fd2d2c45e8b93f7495c44bcf844b4d79a13ac) | Updated `heb_wake_total.csv` on `main`. |
| 1 Jun | [f7b32096cdde](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/f7b32096cdde7c44644eb5fde887d1fc15e0c2b2), [a17c1e12b946](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/a17c1e12b946898c150d37a71e3c86e9b8c289ce), [9deba59f925f](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/9deba59f925fccb453721e0efb08a45c24b5f42d) | Published the total budget and identified beta weighting in both transverse filenames. |
| 15 May | [69125109a9bb](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/69125109a9bb020076f56dddfb1106069c382e26) | Converted the total wake coordinate from distance in mm to delay in ns. |
| 10 May | [f8058b336953](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/f8058b3369532f982b8a05c548d567aeefff74c2) | Added the selected 0.4 mm wake tables. |
| 23 Mar | [c75a9cffbbfd](https://github.com/ImpedanCEI/fcc_ee_booster_pywit_model/commit/c75a9cffbbfdd3fc690b5464181fb3ff959d5592) | Introduced the PyWIT booster impedance model. |

## Add a log entry

Put the newest entry first. Link to the full commit hash, even if the visible label is abbreviated. When correcting a result, link back to the affected entry and preserve its original values.

```markdown
## YYYY-MM-DD · Short description

- **Revision**  [owner/repository@short-SHA](commit-permalink) and previous revision
- **Change and reason**  What changed and which results it affects
- **Inputs**  Lattice, inventory, wall, RF fit, grid, bunch length and wake convention
- **Reproduction**  Pinned script or notebook, command and environment
- **Checks**  Pass, fail or pending, with values, units and an output link
- **Open questions**  Remaining assumptions and follow-up checks
```