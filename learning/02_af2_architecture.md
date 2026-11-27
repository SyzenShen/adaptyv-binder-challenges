# Lecture notes: protein folding, AlphaFold, and what the confidence numbers mean

Source: course lecture, 2026-11-27 (slides P1-48), plus the discussion that followed.
These are my own notes. Two places are marked **[corrected]** where my first write-up was incomplete, and one **[added]** where a metric this project actually depends on was missing.

## 1. Physical basis of folding (P1-22)
- **Force field**: bond lengths, bond angles, dihedrals, van der Waals and electrostatics turned into a mathematical energy function.
- **Ramachandran plot**: which backbone phi/psi combinations are sterically allowed.
- **Hydrophobic effect**: a main driving force of folding. Burying a hydrophobic residue frees the ordered water shell around it, so the entropy term `-T*dS` becomes more favourable.
- **Scale**: 1 nm = 10 A; a typical globular protein is 3-10 nm.
- Neural networks plus evolutionary information were already used for secondary-structure prediction by Rost and Sander in 1993. The idea is old; the data and the compute were not there.

## 2. MSA and evolutionary information (P23-28)
- **MSA**: align homologous sequences to get conservation and covariation.
- **Coevolution**: two positions that mutate in a compensatory way are likely to touch in 3D. This yields a low-resolution contact map from sequence alone, with no structure as input.
- Coevolution also produces **false contacts**: pairs that covary for reasons unrelated to spatial proximity.
- **Distance matrix**: invariant under rotation, translation **and reflection**. **[corrected]** My first note said "rotation and translation". The third one is the one that matters, and section 5 is where it bites.

## 3. AlphaFold 1 / 2 / 3
| Model | Core principle |
|---|---|
| Rosetta (classical) | physics/empirical scoring function + conformational search |
| AlphaFold 1 | neural net predicts a distance distribution (distogram), then gradient descent on a potential |
| AlphaFold 2 | Evoformer + structure module, end to end |
| AlphaFold 3 | Pairformer + diffusion model over atom coordinates |

AF1 still relied on a classical optimisation step. AF2 was the first to go end to end from sequence to coordinates.

## 4. Inside AlphaFold 2 (P37-40)
```
sequence + MSA + templates
        |
   MSA representation      N_seq x N_res x 256
   pair representation     N_res x N_res x 128
        |
   Evoformer  x 48         outer product mean, triangle updates, attention
        |
   structure module x 8    IPA, per-residue rotation + translation, side-chain torsions
        |
   3D structure            (recycled back into the input a few times)
```
Concepts that carry the architecture:
- **Representation learning**: store what the model has inferred in high-dimensional vectors, not in hand-chosen features.
- **Pair representation**: the relationship between residues i and j is a 128-vector, not a single number. A distance is one scalar; this holds far more.
- **Outer product mean**: pushes MSA information into the pair representation.
- **Pair bias**: the pair representation feeds back and biases attention over the MSA. The two tracks talk in both directions.
- **Triangle update**: fix the i-j relationship using a third residue k. Grounded in the triangle inequality: if i-j is 5 A and j-k is 4 A, then i-k cannot be 20 A. This is how false coevolution contacts get weeded out.
- **IPA** (Invariant Point Attention): attention computed in 3D using per-residue local frames. Invariant to global rotation and translation, i.e. to SE(3) -- **not** to reflection, because a reflection is not in SE(3).
- **Recycling**: run the whole thing again on its own output. Inference-time iteration, not retraining.

## 5. Structure metrics (P41-44)
| Metric | What it measures | Better |
|---|---|---|
| RMSD | atom coordinate deviation after superposition | lower |
| TM-score | global structural similarity | higher |
| lDDT | measured local structural accuracy | higher |
| GDT-TS | global alignment accuracy (CASP's score) | higher |
| pLDDT | predicted local confidence | higher |
| PAE | predicted error in the position of residue j, with i as reference frame | lower |
| pTM | predicted global confidence | higher |
| ipTM | predicted confidence in the relative placement of two chains | higher |
| **ipSAE** | **interface confidence from PAE restricted to cross-chain residue pairs** | **higher** |
| scRMSD | redesigned sequence refolded vs. the designed backbone | lower |
| Kd | dissociation constant (experimental) | lower |

Understood in detail:
- **pLDDT** comes from a trained confidence head: 50 bins over lDDT, output as a probability-weighted expectation. It is a *predicted lDDT*.
- **PAE** fixes residue i's frame, then asks how wrong residue j's position is. High pLDDT and high PAE can occur together: every local neighbourhood is confidently placed, while two domains are confidently placed *relative to nothing*.
- **ipSAE** **[added]** was missing from my first table, and it is the one this project actually runs on. It reweights PAE over cross-chain pairs only. Motivation: ipTM is diluted by total chain length, so a small binder on a large target scores low even with a good interface. The organizers' selection prompt names pLDDT, ipSAE and mean Kyte-Doolittle hydropathy as the three screens, and our TNF pilot scored ipSAE 0.00 on all 24 designs.

### The reflection blind spot, in two places
This is the part worth remembering, and it only became visible by connecting section 2 to section 4.

A distance matrix does not change when the structure is mirrored. So:

1. **lDDT** is computed from distance differences only. It cannot see handedness. A mirrored structure scores identically. This is why AF2 could not train on lDDT and introduced **FAPE** (Frame Aligned Point Error), built on backbone N-CA-C frames -- frames carry handedness, distances do not.
2. **A distogram** is also only distances. AF1 predicted distograms, so a distogram alone cannot distinguish a fold from its mirror image. AF2's structure module does not output distances at all: it outputs a rotation and a translation per residue.

So **IPA and FAPE, the two central design choices of AF2, are both answers to the same blind spot.**

Consequence for this project: pLDDT predicts lDDT, so it inherits what lDDT cannot see. A high pLDDT says "this would match a crystal structure of this same sequence, as scored by lDDT". It does not say the structure is stereochemically sound, and it says nothing at all about binding. That is one concrete reason no single in silico metric can stand alone as a filter.

Tested by hand in [`03_lddt_mirror.md`](03_lddt_mirror.md).

## 6. MSA and protein language models (P46-48)
- AF2 can run in single-sequence mode, without an MSA.
- ESMFold gets structural information from a pretrained protein language model instead of an explicit MSA.
- On natural proteins: AF2 with MSA > ESMFold > AF2 single-sequence.
- On designed proteins the ordering is less clear, and turning the MSA off can be the more honest test: a de novo sequence has no homologs, so whatever an MSA search returns is noise. Switching it off asks whether the sequence itself encodes the fold.
- This is why the competition platform computes pLDDT with a single-sequence predictor (ESMFold2-Fast) and why those numbers do not match our own AF3 runs. Different input information, so different answers. Neither is wrong.

## 7. Where each design model sits
| Model | Input -> output |
|---|---|
| AlphaFold | sequence (+ MSA) -> structure |
| ESMFold | single sequence -> structure |
| RFdiffusion | design constraints -> backbone |
| ProteinMPNN | backbone -> sequence |
| ProtGPT2 | sequence context -> new sequence |
| Rosetta | starting conformation -> optimised conformation |

Not on the slides but used by the group: **BindCraft** (hallucination -- gradient descent through a structure predictor against a designed loss) and **multi-state optimisation** (one sequence, two target states, as needed for a pH switch).

## Takeaway
The logic underneath AI structure prediction: extract information from sequence, encode it as high-dimensional vectors, repeatedly update the relationships between residues, convert those relationships into 3D coordinates, and report how much to trust the result.

The part I would have missed: that last step, "how much to trust the result", is trust *with respect to a specific metric*. The metric's blind spots are inherited by the confidence score.

## Open, not yet understood
- How diffusion actually works (needed for both AF3 and RFdiffusion, which is what the group runs).
- The mathematics of attention, as opposed to the picture of it. Level 2 of this log.
- Whether ipSAE 0.00 across a whole pilot run means "no interface" or "predictor out of distribution". Only the assay settles that.
