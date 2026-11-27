# Level 1 checkpoint: implement lDDT, then mirror the protein

## Why this one
In the lecture the question was asked almost in passing: *what happens to lDDT if you mirror the protein?* The answer is that nothing happens, which is why AlphaFold could not train on lDDT and introduced FAPE instead. See [`02_af2_architecture.md`](02_af2_architecture.md), section 5.

Having heard that is not the same as having seen it. This checkpoint makes the claim falsifiable, and it uses only what Level 1 has already covered: broadcasting for all-pairs differences, `norm(axis=)`, boolean masks, counting. One new operation at the end.

**Claim under test:** a mirrored structure gets exactly the same lDDT as the original, to floating-point equality -- while a structure that is genuinely distorted does not.

## Rules for this worksheet
Fill in the **prediction** column before running anything. A wrong prediction is the point of the exercise; an empty one wastes it.

## The data
`challenges/tnfa/data/1TNF_ABC_protein.pdb`, chain A. Our own target structure, so nothing new to download.

## Step A: CA coordinates
```python
import numpy as np

def ca(path, chain):
    xyz = []
    for ln in open(path):
        if ln.startswith("ATOM") and ln[12:16].strip() == "CA" and ln[21] == chain:
            xyz.append([float(ln[30:38]), float(ln[38:46]), float(ln[46:54])])
    return np.array(xyz)
```
This is the same column slicing as `read()` in `tnfa_trimer_clash.py`, narrowed to CA.

| # | Prediction (write before running) | Actual |
|---|---|---|
| A1 | `ca(path, "A").shape` is ... | |

## Step B: pairwise distances
You wrote this in Level 1. Write it again from memory, do not look it up.
```python
def pairdist(xyz):
    # one line. (N,3) -> (N,N)
    return ???
```

| # | Prediction | Actual |
|---|---|---|
| B1 | the two `None` go in positions ... and the axis passed to `norm` is ... | |
| B2 | `pairdist(x)[i, i]` equals ... | |
| B3 | the matrix is symmetric: yes / no, and why | |

## Step C: lDDT
Definition (Mariani et al. 2013), CA-only version:

1. Take every pair of residues that is **closer than `r0` = 15 A in the reference**. Pairs outside that radius are not scored at all -- this is what makes lDDT *local*.
2. For each such pair compute `|d_ref - d_mod|`.
3. For each threshold in 0.5, 1, 2, 4 A, compute the fraction of scored pairs whose error is below it.
4. lDDT is the mean of those four fractions.

```python
def lddt(ref, mod, r0=15.0, thresholds=(0.5, 1.0, 2.0, 4.0)):
    dref = pairdist(ref)
    dmod = pairdist(mod)
    mask = ???                      # C1: which pairs get scored
    ???                             # C2: one more line is needed here. what, and why?
    err = np.abs(dref - dmod)[mask]
    fracs = [???  for t in thresholds]   # C3
    return float(np.mean(fracs))
```

| # | Prediction | Actual |
|---|---|---|
| C1 | `mask` is built from `dref` or `dmod`? Why does the choice matter? | |
| C2 | what line is missing, and what would the score be without it? | |
| C3 | `err[mask] < t` has dtype ...; `.mean()` on it gives ... | |
| C4 | how many pairs pass the 15 A mask, out of 152x152? order of magnitude | |
| C5 | `lddt(ref, ref)` = ... | |

## Step D: the mirror
```python
mirror = ref.copy()
mirror[:, 0] *= -1        # reflect through the x = 0 plane
```

| # | Prediction | Actual |
|---|---|---|
| D1 | `lddt(ref, mirror)` = ... | |
| D2 | `lddt(ref, mirror) == lddt(ref, ref)` -> True or False? exactly, or approximately? | |
| D3 | before computing: which quantity inside `lddt` is unchanged by the mirror, and which (if any) changes? | |

**Control, so that the result means something.** Add noise instead of mirroring:
```python
rng = np.random.default_rng(0)
noisy = ref + rng.normal(0, 1.5, ref.shape)
```

| # | Prediction | Actual |
|---|---|---|
| D4 | `lddt(ref, noisy)` -- bigger or smaller than `lddt(ref, mirror)`? | |

D4 is the step that stops the wrong conclusion. If lDDT ignored everything, it would be a broken metric. It is not broken; it is blind to exactly one thing.

## Step E: what does see the mirror
One new operation: `np.cross`. The signed volume of a tetrahedron built from three consecutive backbone steps.

```python
def handedness(xyz):
    a = xyz[1:-2] - xyz[:-3]
    b = xyz[2:-1] - xyz[1:-2]
    c = xyz[3:]   - xyz[2:-1]
    return ???              # E1: combine a, b, c into one signed number per quadruple
```
Hint: it is a triple product. Two operations, and the second one reduces along an axis -- the same `axis=` reasoning as `norm`.

| # | Prediction | Actual |
|---|---|---|
| E1 | the expression is ...; output shape for N=152 is ... | |
| E2 | `handedness(mirror)` vs `handedness(ref)`: what relation? | |
| E3 | will the signs in `handedness(ref)` all be the same? (think about what secondary structure 1TNF is made of) | |

## Checks that can fail
```
lddt(ref, mirror) == lddt(ref, ref)            -> must be exactly True
lddt(ref, noisy)  <  lddt(ref, mirror)         -> must be True
np.allclose(handedness(mirror), -handedness(ref))  -> must be True
```
If all three hold, Level 1 is closed: you have reproduced, from the definition, the reason AlphaFold needs frames.

## The line in our own code
`learning/README.md` still lists "centering and the SVD superposition not yet covered" for `tnfa_trimer_clash.py`. Those are lines 27-32:

```python
def kabsch(P, Q):
    pc, qc = P.mean(0), Q.mean(0)
    U, S, Vt = np.linalg.svd((P - pc).T @ (Q - qc))
    d = np.sign(np.linalg.det(U @ Vt))
    R = U @ np.diag([1, 1, d]) @ Vt
    return R, pc, qc
```

Lines 30-31 are the same problem as this whole worksheet. SVD minimises the distance between two point sets, and distance does not care about handedness -- so the optimal transform it hands back can be a **reflection**, with `det = -1`. A reflection would superpose the two structures beautifully and turn the protein into its mirror image. Line 30 detects that and line 31 forces a proper rotation.

| # | Prediction | Actual |
|---|---|---|
| F1 | what does `np.linalg.det(U @ Vt) < 0` mean geometrically? | |
| F2 | what is the relation between that determinant and `handedness()` in step E? | |
| F3 | if you deleted lines 30-31 and used `R = U @ Vt`, what would break in the clash count, and would you notice? | |

F3 is the kind of bug that runs, returns a plausible number, and is wrong. That is the whole reason this folder exists.

## After this
Tell me when the three checks pass. Then, per the folder rules, I change 1-3 things in your version without saying where, and you find them.

Then Level 2: attention. `L x L x 128` and "pair bias" stop being vocabulary once you have written an attention head by hand.
