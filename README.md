# Elemental-Reservoir

A curated repository of pristine elemental reference energies for first-principles calculations.

Here, all initial structures of elemental materials are sourced from the [Open Quantum Materials Database]((https://www.oqmd.org/)) (OQMD). If a structure is also included in the *Inorganic Crystal Structure Database* (ICSD), it is given priority to ensure its crystallographic accuracy. Each structure undergoes a thorough structural relaxation to optimize the atomic configurations. Following this, an additional self-consistent field (SCF) calculation is conducted to obtain the ground-state total energies with high accuracy.

| No. | Elem. | E(eV/atom) | Method | OQMD | ICSD | Structure |
|:---:|:-----:|:----------:|:------:|:----:|:----:|:---------:|
| 03 | Li |  -1.9031 | PBE, Li_sv |  17585 |104737 | [bcc] a = 3.393 Å |
| 04 | Be |  -3.7673 | PBE, Be    | 592411 | 43363 | [hcp] a = 2.264 Å, c = 3.554 Å |
| 11 | Na |  -1.3109 | PBE, Na_pv |  8534  | 44757 | [bcc] a = 4.185 Å |
| 12 | Mg |  -1.5063 | PBE, Mg    |  9226  | 52260 | [hcp] a = 3.188 Å, c = 5.201 Å |
| 19 | K  |  -1.0472 | PBE, K_sv  |  8500  | 44670 | [bcc] a = 5.276 Å |
| 20 | Ca |  -1.9290 | PBE, Ca_sv | 592557 | 44348 | [fcc] a = 5.528 Å |
| 21 | Sc |  -6.2488 | PBE, Sc_sv |  8146  | 43587 | [hcp] a = 3.320 Å, c = 5.158 Å |
| 22 | Ti |  -7.8358 | PBE, Ti_sv |  8079  | 43416 | [hcp] a = 2.937 Å, c = 4.649 Å |
| 23 | V  |  -8.9906 | PBE, V_sv  |  8082  | 43420 | [bcc] a = 2.997 Å |
| 24 | Cr |  -9.5103 | PBE, Cr_pv | 676532 | 53798 | [bcc] a = 2.845 Å |
| 25 | Mn |  -8.9902 | PBE, Mn_pv |  7874  | 42743 | [bcc] a = 8.557 Å |
| 26 | Fe |  -7.7627 | PBE, Fe    |  8568  | 44863 | [bcc] a = 2.756 Å |
| 27 | Co |  -6.8192 | PBE, Co    | 637416 | 184251| [hcp] a = 2.451 Å, c = 3.954 Å |
| 28 | Ni |  -5.4104 | PBE, Ni    | 676148 | 41508 | [fcc] a = 3.511 Å |
| 29 | Cu |  -3.7274 | PBE, Cu    | 592441 | 43493 | [fcc] a = 3.633 Å |
| 30 | Zn |  -1.1066 | PBE, Zn    |  9225  | 52259 | [hcp] a = 2.665 Å, c = 4.937 Å |
| 37 | Rb |  -0.9361 | PBE, Rb_sv |  8533  | 44755 | [bcc] a = 5.667 Å |
| 38 | Sr |  -1.6369 | PBE, Sr_sv | 676283 | 44721 | [fcc] a = 6.021 Å |
| 39 | Y  |  -6.4331 | PBE, Y_sv  |  51193 | 52539 | [hcp] a = 3.654 Å, c = 5.668 Å |
| 40 | Zr |  -8.5207 | PBE, Zr_sv |  67408 | 76143 | [hcp] a = 3.232 Å, c = 5.172 Å |
| 41 | Nb | -10.2160 | PBE, Nb_sv | 685533 | 151406| [bcc] a = 3.306 Å |
| 42 | Mo | -10.9345 | PBE, Mo_sv | 676469 | 52267 | [bcc] a = 3.163 Å |
| 43 | Tc | -10.3505 | PBE, Tc_pv | 676478 | 52498 | [hcp] a = 2.750 Å, c = 4.397 Å |
| 44 | Ru |  -9.2339 | PBE, Ru_pv |  7247  | 40354 | [hcp] a = 2.722 Å, c = 4.290 Å |
| 45 | Rh |  -7.2577 | PBE, Rh_pv |  7514  | 41516 | [fcc] a = 3.830 Å |
| 46 | Pd |  -5.2154 | PBE, Pd    | 676153 | 41517 | [fcc] a = 3.941 Å |
| 47 | Ag |  -2.7177 | PBE, Ag    | 676271 | 44387 | [fcc] a = 4.146 Å |
| 48 | Cd |  -0.7457 | PBE, Cd    | 593871 | 52264 | [hcp] a = 3.044 Å, c = 5.702 Å |
| 50 | Sn |  -3.8463 | PBE, Sn_d  | 676081 | 40039 | [diamond] a = 6.656 Å |
| 51 | Sb |  -4.1356 | PBE, Sb    |  9672  | 53795 | [rhom] a = 4.585 Å, α = 57.05 deg |
| 55 | Cs |  -0.8521 | PBE, Cs_sv | 676288 | 44754 | [bcc] a = 6.145 Å |
| 56 | Ba |  -1.9082 | PBE, Ba_sv | 603869 | 76156 | [bcc] a = 5.029 Å |
| 71 | Lu |  -4.4538 | PBE, Lu_3  |  8145  | 43586 | [hcp] a = 3.521 Å, c = 5.474 Å |
| 72 | Hf |  -9.9253 | PBE, Hf_pv | 676495 | 53022 | [hcp] a = 3.201 Å, c = 5.055 Å |
| 73 | Ta | -11.8121 | PBE, Ta_pv | 676531 | 53793 | [bcc] a = 3.319 Å |
| 74 | W  | -12.9536 | PBE, W_sv  | 676232 | 43421 | [bcc] a = 3.185 Å |
| 75 | Re | -12.4254 | PBE, Re    |  7248  | 40355 | [hcp] a = 2.774 Å, c = 4.481 Å |
| 76 | Os | -11.2494 | PBE, Os    | 676099 | 40323 | [hcp] a = 2.755 Å, c = 4.344 Å |
| 77 | Ir |  -8.8484 | PBE, Ir    |  7521  | 41524 | [fcc] a = 3.872 Å |
| 78 | Pt |  -6.0967 | PBE, Pt    |  7522  | 41525 | [fcc] a = 3.966 Å |
| 79 | Au |  -3.2204 | PBE, Au    | 636382 | 180869| [fcc] a = 4.155 Å |
| 80 | Hg |  -0.1646 | PBE, Hg    | 687367 | 174006| [rhom] a = 3.135 Å, α = 80.43 deg |


## Getting the Data

This repository uses a dual-branch structure to cater to different user needs:

- **`master` branch**: Contains the cleaned, curated dataset ready for immediate use. Recommended for standard users.
- **`rawdata` branch**: Contains the complete set of raw computational files, including input/output files for reproducibility.

**Important:** This repository has an official mirror hosted on Gitee at https://gitee.com/joulehit/elemental-reservoir. Please replace the repository link in the instructions below with the corresponding Gitee address where applicable.

### Minimal Download (the master Branch Only)

If you only need the cleaned and processed dataset, you can clone **only the `master` branch** to reduce download size and focus on essential files. Use the following command:

```bash
git clone -b master --single-branch https://github.com/your-username/elemental-reservoir.git
```

### Full Download (Including Raw Input/Output Files)

If you want access to all computational files, including the raw calculation inputs and outputs for reproducibility, you can clone the entire repository. This will include both the `master` branch and the `rawdata` branch. Use the following commands:

```bash
# Clone the entire repository (all branches)
git clone https://github.com/your-username/elemental-reservoir.git

# Change to the repository directory
cd elemental-reservoir

# Switch to the rawdata branch to access raw computation files
git checkout rawdata
```
