# Biased noise QEC: stabilizer algebra, decoding and logical error rates

> [!NOTE]
> Code rewritten and cleaned up in December 2026. AI assistance was used for code cleanup, debugging, and refinement of the notebook's Markdown documentation.

Cat qubits have phase flips that are much more likely than bit flips (see [cat-qubit-noise-bias](https://github.com/Ata-Azizi/cat-qubit-noise-bias)). This notebook looks at what that bias means for error correction: a small stabilizer algebra in the binary symplectic picture, and Stim memory experiments under Z biased Pauli noise, decoded with PyMatching and BP-OSD.

Notebook: [`biased_noise_qec.ipynb`](biased_noise_qec.ipynb) (saved with outputs).

## What it does

- `StabilizerCode`: Pauli strings as vectors $(x|z)$ over GF(2), symplectic product, commutation check, rank over GF(2), number of logical qubits, syndromes, logical operator test. Checked on hand cases and on the repetition, Steane and [[5,1,3]] codes.
- Biased noise: $p_Z = p\,\eta/(\eta+1)$, $p_X = p_Y = p/(2(\eta+1))$ on data qubits each round, measurement flips with probability $p$, noiseless gates.
- Phase flip repetition code with the uncorrected bit flip floor, for $\eta = 10^2, 10^3, 10^4$.
- Rotated surface code (memory X, $d$ rounds) for $d = 3, 5, 7$ at $\eta = 1$ and $100$.
- BP-OSD on the full detector error model (keeps the X–Z correlation of Y errors) against MWPM on the decomposed one.

## Results

Phase flip repetition code, $p = 0.02$, $d$ rounds:

| $\eta$ | best $d$ | logical error |
|---|---|---|
| $10^2$ | 5 | 7.0e-3 |
| $10^3$ | 7 | 1.3e-3 |
| $10^4$ | 9 | 2.2e-4 |

Beyond the best distance the bit flip floor takes over, so higher bias allows longer codes.

Rotated surface code, memory X: curves cross at $p \approx 0.037$ ($\eta = 1$) and $p \approx 0.029$ ($\eta = 100$). The standard surface code does not gain from the bias.

BP-OSD vs MWPM, $d = 5$, $p = 0.006$, $10^5$ shots:

| $\eta$ | MWPM | BP-OSD |
|---|---|---|
| 1 | 6.2e-4 ± 0.8e-4 | 3.9e-4 ± 0.6e-4 |
| 10 | 1.15e-3 ± 0.11e-3 | 1.06e-3 ± 0.10e-3 |
| 100 | 1.24e-3 ± 0.11e-3 | 1.25e-3 ± 0.11e-3 |

BP-OSD helps where Y errors are common ($\eta = 1$); at large bias the two are the same within error bars.

## Running it

```
pip install stim pymatching ldpc scipy numpy matplotlib jupyter
jupyter notebook biased_noise_qec.ipynb
```

About one minute; seeds are fixed.

## Limitations

- Noiseless gates and ancillas: data noise plus measurement flips only, not full circuit level noise. Thresholds are higher than circuit level ones.
- The phase flip repetition code is Stim's bit flip code with X and Z probabilities swapped (same code up to Hadamards). The bit flip floor is added analytically.
- Surface code: memory X only. No XZZX or other bias tailored codes here.
- BP-OSD settings (product sum, 100 iterations, OSD-CS order 7) were not tuned.

## References

- J. Guillaud, M. Mirrahimi, *Repetition cat qubits for fault-tolerant quantum computation*, Phys. Rev. X 9, 041053 (2019). [arXiv:1904.09474](https://arxiv.org/abs/1904.09474)
- J. P. Bonilla Ataides, D. K. Tuckett, S. D. Bartlett, S. T. Flammia, B. J. Brown, *The XZZX surface code*, Nat. Commun. 12, 2172 (2021). [arXiv:2009.07851](https://arxiv.org/abs/2009.07851)
- J. Roffe, D. R. White, S. Burton, E. T. Campbell, *Decoding across the quantum LDPC code landscape*, Phys. Rev. Research 2, 043423 (2020). [arXiv:2005.07016](https://arxiv.org/abs/2005.07016)
- C. Gidney, *Stim: a fast stabilizer circuit simulator*, Quantum 5, 497 (2021). [arXiv:2103.02202](https://arxiv.org/abs/2103.02202)
- O. Higgott, C. Gidney, *Sparse Blossom: correcting a million errors per core second with minimum-weight matching* (2023). [arXiv:2303.15933](https://arxiv.org/abs/2303.15933)
