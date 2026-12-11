# Dendrimers and Dendritic Macromolecules: Controlled Divergent Synthesis and Nanoscale Precise Macromolecular Design

- **Date:** 2026-12-11 19:20 (Asia/Shanghai)
- **Field:** Chemistry (polymer / supramolecular synthetic chemistry and nanomaterials)
- **Status:** Open — formal statement, NOT proved
- **License:** Apache-2.0

> Honesty boundary: the "candidate" label here is a topic judgment based on public research heat and influence. It is **not a prize prediction and does not represent original research**; the cloud runtime has no Lean toolchain or Mathlib cache, `lake build` is not guaranteed to pass, and `sorry` does not mean a completed proof.

## 1. Research Background

Dendrimers (from Greek dendron "tree" + meros "part") are three-dimensional, highly branched, highly symmetric, **monodisperse** (discrete-molecular-weight) synthetic macromolecules. They have three architectural parts: an initiator core bearing multiple functional groups, radially repeated branching layers called **generations (G)** growing outward from the core, and a dense shell of **terminal functional groups** on the outermost generation. Unlike classical linear polymers, which have a broad (polydisperse) molecular-weight distribution, a dendrimer grows one generation per iterative two-step cycle; its molecular weight roughly doubles per generation and the number of terminal groups grows geometrically (e.g. the ammonia-core PAMAM series: 3→6→12→24…), giving molecular-level control over size, shape, surface chemistry, topology and flexibility between atoms and macroscopic matter.

**Milestones:**
- **1978, Buhleier, Wehner and Vögtle** (Kekulé Institute of Organic Chemistry and Biochemistry, University of Bonn) reported the first "cascade molecules" and "nonskid-chain-like" molecules with molecular-cavity topologies in *Synthesis*, recognized as the earliest dendritic-polymer prototypes (the PPI poly(propylene imine) line).
- **1985, Donald A. Tomalia** and team at Dow Chemical reported the poly(amidoamine) (PAMAM, starburst) dendrimers in *Polymer Journal* 17(1):117–132, the first complete dendrimer family, and popularized the name "dendrimer"; the starburst synthesis was given in *Macromolecules* 1986, 19(9):2466–2468.
- **1985, George R. Newkome** et al. reported the "[27]-arborol" cascade molecule in *J. Org. Chem.* 50:2003–2004 (arborol from Latin arbor "tree"), a parallel naming line.
- Concurrent and later work: Denkewalter et al. synthesized polylysine dendrimers at Allied Corporation in 1981; Fréchet–Hawker developed polyaryl ether dendrimers in 1990; Meijer et al. produced large-scale PPI in 1993; Majoral developed phosphorus-based dendrimers in 1994.
- **1983, de Gennes and Hervet** proposed the statistical "starburst limit": end-group crowding and steric hindrance make high-generation growth incomplete. de Gennes's 1991 Nobel Physics Prize was awarded for soft-matter statistical physics, not for dendrimers.

**Synthetic routes:** the divergent method (growing outward from the core; Tomalia's PAMAM route: Michael addition of methyl acrylate to an ammonia/ethylenediamine core, then amidation with excess ethylenediamine to regenerate primary amines, two steps per generation) and the convergent method (building terminal branches first and attaching them to the core; Fréchet's route). PAMAM can be grown to about G10–G11 with molecular weights above one million Da.

## 2. Open Problem (Open Goal)

This repository records the candidate topic as a Lean 4 stub; `candidateStatement` is a placeholder and no theorem is formalized. The open problems include:
1. **High-generation monodispersity and defect control:** end-group close packing (core-shell compaction) at G≥10 produces "failure sequences" and rising dispersity; how to achieve repeatable, defect-free, discrete-molecular-weight ultra-high-generation dendrimers and their purification.
2. **Predictive structure–property mapping:** quantitatively predicting size, viscosity, interior-cavity loading and surface multivalency from core, repeating unit, generation and terminal groups.
3. **Precise functionalization:** controlled integration of multivalent surface ligands, interior guest encapsulation (drugs, genes, contrast agents) and a biodegradable/biocompatible scaffold.

## 3. Expected Contributions

- Providing nanoscale building blocks between small molecules and linear polymers, with discrete molecular weight and customizable structure.
- Applications: drug/gene delivery and encapsulation (interior cavity for payload, multivalent surface for targeting), dendritic catalysts (anchored metal nanoclusters/ligands), sensors and ion/molecular adsorption, antibacterial/antiviral surfaces (e.g. PAMAM-based VivaGel), lithographic and optoelectronic films, chelation and extraction.
- Methodological value: introducing "iterative synthesis — molecular-level structural control" into polymer design, bridging supramolecular chemistry and nanomedicine.

## 4. Limitations and Risks

- High-generation synthesis requires very large excess of reagents such as ethylenediamine; purification (free amine, failure-sequence removal) is costly and scale-up is difficult.
- Terminal primary amines of high-generation PAMAM show cytotoxicity/hemolytic tendency in vivo and need surface neutralization (hydroxylation, PEGylation).
- Most biomedical applications remain preclinical/early; there is no blockbuster approved dendrimer therapy as a Nobel-level clinical milestone.
- This direction has **not received the Nobel Chemistry Prize**; de Gennes's 1991 Physics Prize and the 1987 Cram–Lehn–Pedersen supramolecular/host-guest prize do not belong to dendrimers.

## 5. Key References

1. Buhleier E., Wehner W., Vögtle F. "Cascade- and nonskid-chain-like syntheses of molecular cavity topologies." *Synthesis* 1978, 1978(2):155–158. (First cascade molecules.)
2. Tomalia D.A., Baker H., Dewald J., Hall M., Kallos G., Martin S., Roeck J., Ryder J., Smith P. "A New Class of Polymers: Starburst-Dendritic Macromolecules." *Polymer Journal* 1985, 17(1):117–132. DOI: 10.1295/polymj.17.117. (PAMAM starburst family.)
3. Tomalia D.A., Dewald J.R., Hall M.R., Martin S.J., Smith P.B. "Dendritic Macromolecules: Synthesis of Starburst Dendrimers." *Macromolecules* 1986, 19(9):2466–2468.
4. Newkome G.R., Yao Z., Baker G.R., Gupta V.K. "Micelles. Part 1. Cascade molecules: a new approach to micelles. A [27]-arborol." *J. Org. Chem.* 1985, 50(11):2003–2004.
5. Tomalia D.A., Naylor A.M., Goddard W.A. III. "Starburst dendrimers: molecular-level control of size, shape, surface chemistry, topology, and flexibility from atoms to macroscopic matter." *Angew. Chem. Int. Ed. Engl.* 1990, 29(2):138–175. (Review.)
6. Tomalia D.A., Fréchet J.M.J. "Discovery of dendrimers and dendritic polymers: a brief historical perspective," in *Dendrimers and Other Dendritic Polymers*, Wiley, 2001 (historical review, MIT archive PDF: https://web.mit.edu/course/10/10.569/www/Tomaliadendrhistory.pdf).
7. Astruc D., Boisselier E., Ornelas C. "Dendrimers designed for functions: from physical, photophysical, and supramolecular properties to applications in sensing, catalysis, molecular electronics, photonics, and nanomedicine." *Chem. Rev.* 2010, 110(4):1857–1959. DOI: 10.1021/cr900327d.
8. Tomalia interview (1991 R&D-100 Award, 1996 Leonardo da Vinci Prize, 2012 ACS Wallace H. Carothers Award, founding of Dendritech in 1992): *Nanomedicine* (Lond.) 2012, PMID 22846090, DOI: 10.2217/nnm.12.81 (https://pubmed.ncbi.nlm.nih.gov/22846090/).

> Note: only honors verifiable from authoritative/peer-reviewed sources are recorded; a "Citation Laureate" claim appearing on a Chinese vendor page was not independently confirmed in authoritative sources and is omitted.

## 6. Repository Structure

```
.
├── README.md        # Chinese abstract (this file's counterpart)
├── README.en.md     # English abstract (section-aligned with the Chinese)
├── Topic.lean       # Lean 4 open-problem stub (namespace NobelDaily; sorry is an open goal)
├── lakefile.toml    # Lake config; lean_lib named NobelDaily
├── lean-toolchain   # leanprover/lean4:v4.37.0-rc1
├── .gitignore       # ignores /.lake, *.olean, *.ilean, lake-manifest.json
└── CHANGELOG.md     # 0.1.0 initial entry (bilingual)
```

## 7. License

Contents are licensed under **Apache License 2.0**. Please retain the References above when citing this survey.
