# Tight Security Bounds for AES-GCM Under Nonce Misuse

**A Complete and Self-Contained Analysis**

Authors: Lark Laflamme, Skye Laflamme  
Target venue: arXiv cs.CR (Cryptography and Security)  
Status: **Ready for submission**

---

## Abstract

AES-GCM is the world's most widely deployed authenticated encryption scheme, mandated by TLS 1.3, IEEE 802.1AE (MACsec), IPsec, and NIST SP 800-38D. Despite its ubiquity, no single self-contained treatment establishes **tight, closed-form** security bounds under nonce misuse with full proof detail. This paper fills that gap.

We prove the following main result:

$$\mathrm{Adv}^{\mathrm{nmAEAD}}_{\mathrm{GCM}}(\mathcal{A}) \;\leq\; \frac{\binom{r}{2}(\ell+1)^2 \;+\; q(\ell+1) \;+\; q^2}{2^{128}}$$

where $q$ is the total number of queries, $r \leq q$ is the number of distinct nonces reused, and $\ell$ is the maximum message length in blocks. We show this bound is **tight** by exhibiting a matching polynomial-interpolation attack. We apply the result to derive a closed-form rekeying threshold, confirming the NIST SP 800-38D invocation limit is tight at the 64-bit security margin.

---

## Paper

| File | Description |
|------|-------------|
| [`gcm_nonce_bounds_v2.tex`](gcm_nonce_bounds_v2.tex) | Final LaTeX source (16 pages) |
| [`gcm_nonce_bounds_v2.pdf`](gcm_nonce_bounds_v2.pdf) | Compiled PDF — ready for arXiv upload |

---

## Paper Structure

| Section | Content |
|---------|---------|
| §1 Introduction | Motivation, contributions, related work |
| §2 Preliminaries | AEAD syntax, nonce-misuse game (Definition 2.3), PRF/PRP, H-coefficients |
| §3 AES-GCM Specification | Counter-block construction, GHASH recurrence, Lemma 3.2 (closed-form GHASH) |
| §4 GHASH Almost-XOR-Universality | Theorem 4.1 — self-contained proof via Schwartz-Zippel over GF(2¹²⁸) |
| §5 H-Coefficient Framework | Lemma 5.2 — transcript ratio bound proved from scratch |
| §6 Main Security Theorem | Theorem 6.1 — full proof with explicit permutation counting |
| §7 Matching Attack | Corollary 7.1 — tightness via tag-mask cancellation and root detection |
| §8 Rekeying Threshold | Corollary 8.1 — closed-form rekeying bound; NIST limit confirmed tight |
| §9 Discussion | Comparison with Procter 2014, Bose et al. 2018, Joux 2006 |
| §10 Conclusion | Summary and implications |

---

## Key Contributions

1. **Tight closed-form bound** — the inequality above, proved end-to-end with no gaps
2. **Self-contained GHASH AXU lemma** — proved from field theory, no external citation required
3. **Complete H-coefficient proof** — full permutation counting, nothing deferred
4. **Matching attack** — confirms the bound is tight (not just an upper bound)
5. **Rekeying corollary** — practical deployment guidance with explicit numbers
6. **Parameter table** — 7 concrete parameter settings across security levels

---

## Relation to Prior Work

| Paper | What it does | What we add |
|-------|-------------|-------------|
| Joux (2006) | Demonstrates nonce-reuse forgery | No quantitative bound |
| Procter (2014) | Asymptotic analysis of GCM forgery | Not tight; no nonce-misuse game |
| Bose et al. (2018) | Beyond-birthday bounds for GCM | Different model (multi-user); no closed form |
| **This paper** | **Tight, closed-form, self-contained, with matching attack** | — |

---

## Submission Notes

### Target: arXiv cs.CR

- **Primary category:** `cs.CR` — Cryptography and Security  
- **MSC classes:** 94A60 (Cryptography), 68P25 (Data encryption)  
- **ACM classes:** E.3 (Data Encryption), F.2.2 (Computations on Discrete Structures)

### arXiv Submission Checklist

- [x] Title and abstract finalized  
- [x] Authors listed with affiliations  
- [x] PDF compiles cleanly from source (zero errors, zero warnings)  
- [x] All theorems, lemmas, and corollaries numbered consistently  
- [x] All references formatted (BibTeX-ready)  
- [x] No `\todo`, `\FIXME`, or placeholder text remaining  
- [x] Page count: 16 pages  
- [x] File to upload: `gcm_nonce_bounds_v2.pdf`  

### Endorsement Path

arXiv cs.CR requires endorsement for first-time submitters. This paper is designed to:

1. Demonstrate rigorous proof-writing in a well-established subfield
2. Be immediately verifiable by any endorser familiar with symmetric cryptography
3. Cite standard references (Bellare-Rogaway, Shoup, Procter, Bose) that establish credibility
4. Be scoped appropriately — not overclaiming, not underclaiming

Once accepted, subsequent papers by these authors in cs.CR will not require re-endorsement.

### Finding an Endorser

To submit to arXiv cs.CR, one author needs endorsement from an existing arXiv member in cs.CR. Recommended approach:

1. Email the PDF to a researcher who has published in cs.CR
2. Reference the specific theorem (Theorem 6.1) and ask if they would endorse
3. Suggested targets: researchers who have cited Procter (2014) or Bose et al. (2018)

The arXiv endorsement request page will generate a unique endorsement code once a submission is initiated at https://arxiv.org/submit.

---

## How to Compile

```bash
pdflatex gcm_nonce_bounds_v2.tex
pdflatex gcm_nonce_bounds_v2.tex   # second run for cross-references
```

Requires: standard TeX Live distribution with `amsmath`, `amsthm`, `amssymb`, `hyperref`, `geometry`, `booktabs`, `cleveref`.

---

## License

© 2025 Lark Laflamme, Skye Laflamme. All rights reserved.  
Preprint — submitted to arXiv for open access under arXiv's standard license.

---

*This repository contains the submission-ready version of the paper. The PDF in this repository is the exact file intended for arXiv upload.*
