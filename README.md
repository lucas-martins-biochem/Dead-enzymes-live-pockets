# Dead enzymes, live pockets

**Development of a prototype of RELIC (Retained Ligand-binding In Catalytically-inactive enzymes) to predict druggable remnants in human pseudoenzymes**

Scripps Research AI × Science Hackathon · December 11–14, 2026 · Kresge Library, Scripps Research  
**Author:** Lucas Martins · **Report:** [`report/RELIC_report.pdf`](http://report/RELIC_report.pdf)  
**Slides:** `presentation/RELIC — 5 minute talk.pptx`

---

## The question

An active site is expensive. It is held in a strained conformation, and its residues stay conserved for hundreds of millions of years because catalysis demands it. So when an enzyme dies, does it stop paying for its active site? And if it does not, can a molecule bind there?

If selection stops paying, the pocket collapses and there is nothing to bind. If it keeps paying, something else is using the site, and a cavity maintained for a reason is a cavity a drug can occupy.

Two approved drugs already bind catalytically inactive sites. Both were found by other routes, and no one has asked systematically which other pseudoenzymes remain bindable.

| Drug | Dead enzyme | Why it works |
| :---- | :---- | :---- |
| Deucravacitinib | TYK2 JH2 pseudokinase domain | Locks the kinase in its autoinhibited state; the dead site is a conformational switch |
| Tafamidis | Transthyretin (TTR), a descendant of 5-hydroxyisourate hydrolase | Binds the channel that opened when the ancestral active site was lost |

Roughly one in ten human protein kinases is catalytically inactive, with comparable fractions among phosphatases, proteases and deubiquitylases. Most are skipped by target-selection pipelines that filter on catalytic activity.

## What RELIC does

1. **Define** the ancestral pocket in a functioning homolog: the residues lining the pocket that its catalytic positions contact.  
2. **Transfer** that whole set into the pseudoenzyme by structural alignment.  
3. **Measure** what survived.

```
Survival = |A ∩ P| / |A|
```

`A` is the transferred ancestral pocket and `P` is the union of residues lining any pocket detected in the pseudoenzyme. Range 0 to 1 (e.g. ILK 0.85, i.e. 17 of 20 positions; PRAG1 0.00).

| Stage | What it does |
| :---- | :---- |
| 1\. Survival gate | Fraction of the transferred pocket still lining a detected pocket. Gate set at 0.5 (half the pocket survives); 0.6 and 0.7 were also examined |
| 2\. Pocket quality | Mean percentile rank of two pocket predictors: P2Rank (trained on ligand sites generally) and fpocket (descriptors track drug-likeness). They correlate at only ρ \= 0.50 |
| 3\. Co-folding | **Proposed, not run.** Co-folding against decoys and the active homolog |

No parameters are fitted. Percentiles are taken within the 22 observed values.

### Pipeline and its checks

Each stage has a check that fails loudly instead of returning a plausible wrong number.

| Stage | What it does | Check |
| :---- | :---- | :---- |
| Structure selection | Picks an apo or pseudo-apo structure covering the right domain; prefers experimental over predicted | Residue identity must match the annotation at every catalytic position |
| Assembly test | Measures what fraction of each catalytic residue's neighbours come from another chain | Decides whether to run on the assembly or a single chain |
| Ancestral pocket | Defines the pocket in the active homolog that its catalytic residues line | Must be a top-ranked pocket |
| Transfer | Foldseek alignment, Kabsch superposition, nearest-CA mapping of the whole pocket | Refuses to compare structures that superpose worse than 3 Å |
| Measurement | Surviving fraction, two pocket predictors, cavity descriptors | Contact distance, never centroid distance |

Three design decisions were forced by failures during development:

- **Numbering is asserted, not assumed.** UniProt numbers a precursor while most PDB entries use mature numbering. For zebrafish HIUase the offset is 19, which silently voided an entire run.  
- **Assembly dependence is measured per site, not per protein.** HIUase's active site spans the subunit interface (Y116 draws 51% of its neighbours from other chains). Dihydropyrimidinase is also a tetramer but scores 0.000, and every pseudokinase tested also returns 0.000.  
- **Contact distance replaces centroid distance.** By centroid, TYK2's transferred site reads 33 Å from its drug; by atom contact, four residues sit between 4.3 and 6.4 Å of it.

## Results

### 1\. Pseudokinase library: 22 human pseudokinase domains

One reference active kinase (PKA, 4WB5) supplies the ancestral pocket for all 22\. Sixteen structures are experimental and six are AlphaFold models (pLDDT 82–92). Labels come from the thermal-shift survey of Murphy et al., *Biochem J* 457:323–334 (2014).

**Inhibitor binding is the primary label, with nucleotide binding reported alongside.** Nucleotide binding marks TYK2 JH2 as a negative, yet it carries an approved drug. Deucravacitinib exploits a pocket that makes a poor ATP site, so binding a nucleotide and binding a drug are different questions. A benchmark negative means two specific probes did not bind, not that the site is undruggable.

![ROC curves](figures/fig1_roc.png)

**Ablation (AUC, bootstrap 95% CI):**

| Feature | Drug binding | Nucleotide binding |
| :---- | :---- | :---- |
| Pocket count (weak baseline) | 0.38 (0.15–0.63) | 0.40 (0.15–0.68) |
| Pocket volume | 0.70 (0.47–0.91) | 0.65 (0.40–0.88) |
| fpocket druggability | 0.86 (0.68–1.00) | 0.74 (0.47–0.94) |
| P2Rank score | 0.76 (0.50–0.96) | 0.85 (0.62–0.99) |
| Surviving fraction | 0.79 (0.58–0.97) | 0.87 (0.69–1.00) |
| **Consensus of both predictors** | **0.91 (0.73–1.00)** | 0.81 (0.60–1.00) |

![Ablation](figures/fig2_ablation.png)

Counting pockets carries no signal (below chance under every condition). Neither predictor wins outright: fpocket tracks the drug label, P2Rank tracks the nucleotide label.

**Agreement between predictors** is checkable protein by protein, unlike an AUC:

| Both predictors | n | Inhibitor binders | Proteins |
| :---- | :---- | :---- | :---- |
| High | 6 | 4 of 6 | ROR1, TYK2, IRAK3, MLKL, EPHB6, JAK2 |
| Low | 6 | 0 of 6 | BUB1B, STK40, TRIB2, EIF2AK4, NRBP1, PEAK1 |
| Disagree | 2 | 0 of 2 | RYK, ILK |

The disagreement group is too small to support any claim.

**Gate at 0.5:** keeps all 5 inhibitor binders and 7 of 8 nucleotide binders while removing 9 of 17 and 8 of 14 non-binders (enrichment 1.69 and 1.48).

**Top of the ranking (by surviving fraction):**

| Rank | Gene | Surviving | P2Rank | fpocket drug | Label |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | ILK | 0.85 | 35.51 | 0.013 | nucleotide |
| 2 | TYK2 | 0.83 | 25.03 | 0.446 | inhibitor |
| 3 | ULK4 | 0.83 | 15.51 | 0.183 | nucleotide |
| 4 | IRAK3 | 0.78 | 10.77 | 0.726 | inhibitor |
| 5 | JAK2 | 0.78 | 27.88 | 0.879 | both |
| 6 | ERBB3 | 0.76 | 7.09 | 0.598 | nucleotide |
| 7 | MLKL | 0.76 | 15.45 | 0.491 | nucleotide |
| 8 | ROR1 | 0.67 | 15.06 | 0.957 | none |

The seven highest-scoring targets are binders on at least one label; the first unlabelled protein appears eighth. The two misses are JAK1 and EPHB6, both inhibitor binders, both AlphaFold models. Structure source biases against the result rather than for it.

![Ranking](figures/fig3_ranking.png)

### 2\. Showcase: three targets, two regimes

Each target uses its own homolog, so these values are **not on the same scale as the library**.

|  | TYK2 JH2 | TTR | CRMP2 |
| :---- | :---- | :---- | :---- |
| Active homolog | TYK2 JH1 (3LXP) | zebrafish HIUase (2H1X) | dihydropyrimidinase (4LCS) |
| Relationship | tandem duplication, same gene | gene duplication in early vertebrates | amidohydrolase family |
| Catalytic positions lost | 1 of 4 | 5 of 5 | 4 of 6 |
| Assembly needed | no (0.000) | yes (0.51 at Y116) | no (0.000) |
| Transferred residues contacting drug | 16 of 21 | 7 of 11 | no drug |
| Pocket rank in the pseudoenzyme | 1 of 3 | 1 of 11 | 1 of 6 |
| Drug | deucravacitinib | tafamidis | none |

- **TYK2 JH2 (conserved regime).** The transfer maps JH1's catalytic D1023 onto N734 (the HRD→HGN substitution that defines a pseudokinase) and carries the ATP-binding residues L903 and K930 over unchanged.  
- **TTR (reshaped regime).** All five HIUase active-site residues are substituted and the pocket is P2Rank's top-ranked of eleven. 7 of 11 transferred residues lie within 5 Å of tafamidis (closest 2.91 Å). Scored as a monomer, none of this exists. The thesis that losing the HIUase active site opened TTR's channel was described by Zanotti and colleagues in 2006; RELIC generalises the measurement.  
- **CRMP2 (the untested prediction).** Four of six catalytic residues are lost, including the carbamylated lysine KCX155 (→ L165), and only two of six metal ligands survive. Yet all six transferred positions line a detected pocket, ranked 1 of 6 (P2Rank 17.15). No approved drug binds here. **This is a prediction, not a result.**

![Showcase](figures/fig6_showcase.png)

### 3\. Second family: phosphatases (activity, not druggability)

14 human phosphatase domains (4 active, 10 annotated pseudophosphatases) scored against one PTP1B reference (7MN9), spanning classical PTP, myotubularin and PTEN-type folds.

- Active median 0.77 (0.58–0.88); pseudo median 0.15 (0.00–0.38); **no overlap**.  
- STYX, the canonical pseudophosphatase, tops the pseudo range at 0.38. PTPRN and PTPRN2 score 0.00 despite TM 0.94, i.e. an excellent alignment onto a site that is gone.  
- **This is an activity result, not a druggability one.** No pseudophosphatase binding survey exists, so there is no label, ROC or AUC. No pseudophosphatase cleared the 0.5 gate, so this family produced no candidates.  
- Myotubularins align poorly (TM 0.55–0.62), and three of four actives are experimental structures while most pseudos are AlphaFold models, which weakens this result.

![Phosphatases](figures/fig5_phosphatases.png)

## What did not work (reported as results)

The original plan was `RELIC = √(P·F)` behind a decay gate `D`. All three components were tested, and none survived.

| Approach | Question | Answer |
| :---- | :---- | :---- |
| ESM-2 (D) | Can a protein language model detect catalytic death? | **No.** D was \+0.06 for TYK2 and −1.34 for TTR; the gate would have excluded both drugged positives. A model trained on conservation cannot flag a conserved loss of function |
| Learned frustration (F) | Does a dead site stop being energetically maintained? | **Between families only.** ΔF orders the three showcase regimes (0.17, 0.57, 1.01) but gives AUC 0.39 / 0.52 within the kinome |
| P2Rank / fpocket (P) | Is there a druggable cavity at the transferred site? | **Yes.** AUC 0.86–0.91 vs. a below-chance geometric baseline |

Further findings:

- The planned F term (\|Δfrustration\| \+ ESM constraint \+ LOEUF) was internally incoherent: a large \|Δ\| means the site changed, while the constraint terms mean it was preserved.  
- `√(P · survival)` ties survival alone (0.800 vs 0.794; 0.868 vs 0.867), because the two are correlated (ρ \= 0.78). Two correlated terms in a geometric mean carry no more information than one.  
- The four-quadrant regime scheme (conserved / reshaped / occluded / site lost) did not survive its own sensitivity test, and two quadrant labels were wrong. The kinase library contains no reshaped-regime examples.

## Limitations

- **Five inhibitor-binding positives.** Every interval is wide, and the headline 0.91 runs to 1.00 at its upper bound.  
- **Multiple comparisons.** About 45 feature-label combinations were tested, so the best of them is optimistically biased. The full ablation is reported rather than its maximum.  
- **Negatives are weak evidence** (two compounds, one assay).  
- **One family, one reference** for everything validated against binding.  
- **STRADA and PRAG1 were lost** (no usable pocket) and not investigated.  
- **Showcase and library are not on one scale.** TYK2 appears in both and agrees, which is a bridge, not a merge.  
- **No experimental validation.** Co-folding was planned but not attempted.  
- **Pocket volume and H-bond counts are uninterpretable as reported**, because they are summed over a variable number of mapped residues (17–25).  
- **Chemistry only partly separates from geometry.** Charge change correlates with surviving fraction at ρ \= 0.45.  
- **Single conformation.** Cryptic pockets may hide real targets.

## Next steps

1. **A second family with binding labels** (pseudoproteases, dead deubiquitylases).  
2. **Co-folding on targets that clear both stages** (survival ≥ 0.5 and consensus in the top quartile, roughly 5 or 6 of the 22). Report ligand confidence minus the mean over decoys, compared against the active homolog. Calibrate on TYK2 (AGS, 5C03) and JAK2 (LB7, 6NZP); if the readout cannot recover those, it is broken for that family.  
3. **Proteome-wide scoring.** The limit is labels, not compute.  
4. **Cross-species conservation of the pseudoenzyme pocket** (mouse, *Drosophila*, *C. elegans* orthologs, with reciprocal Foldseek checks) as direct evidence that selection is still maintaining a dead pocket.

Smaller items: recover STRADA and PRAG1, add cryptic-pocket analysis, carry coordinate-frame provenance on every structure object, and find a chemical feature independent of geometry.

## Repository layout

&nbsp;

```
dead-enzymes-live-pockets/
├── README.md
├── cache/
├── logs/           
├── notebooks/          
├── presentation/        
├── report/              
├── results/ 
└── structures/           
```

&nbsp;

## Tools and data

| Used for | Source |
| :---- | :---- |
| Structures | PDB (4WB5, 3LXP, 2H1X, 4LCS, 7MN9, 5C03, 6NZP, others), AlphaFold DB |
| Structural alignment | Foldseek, Kabsch superposition |
| Pocket detection | P2Rank, fpocket |
| Decay and frustration (tested, not retained) | ESM-2, FrustraMPNN, FrustrAI-Seq |
| Binding labels | Murphy et al., *Biochem J* 457:323–334 (2014) |

## References

1. Murphy et al. *Biochem J* 457:323–334 (2014). Pseudokinase nucleotide-binding survey.  
2. Zanotti et al. (2006). Loss of the HIUase active site and the opening of TTR's central channel.&nbsp;  
3. Bulawa et al. Tafamidis, a potent and selective transthyretin kinetic stabilizer. *PNAS* 2012\.  
4. Kung & Jura. Prospects for pharmacological targeting of pseudokinases. *Nat Rev Drug Discov.* 2019;18:501–526.  
5. Eyers & Murphy. The evolving world of pseudoenzymes: proteins, prejudice and zombies. *BMC Biol.* 2016\.  
6. Zaru et al. Challenges in the annotation of pseudoenzymes in databases: the UniProtKB approach. *FEBS J.* 2020\.  
7. Jäger, Kelly & Gruebele. *PNAS* 2024 (frustration at the ancestral catalytic interface of TTR).

&nbsp;