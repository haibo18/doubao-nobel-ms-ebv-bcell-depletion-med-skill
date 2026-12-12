# Epstein-Barr Virus (EBV) as the Leading MS Risk and Anti-CD20 B-cell Depletion Therapy (Ascherio–Hauser)

- **Date (Asia/Shanghai):** 2026-12-12 14:10
- **Field:** Physiology or Medicine (neuroimmunology / epidemiology)
- **Status:** Open — formal statement, NOT proved
- **Type:** Nobel-candidate topic tracking repository (not a prediction of the award)

---

## 1. Background

Multiple sclerosis (MS) is a chronic inflammatory demyelinating disease of the central nervous system in which the immune system attacks the myelin sheath around nerve fibers; it affects about 2.8 million people worldwide and was long regarded as an autoimmune disease of unknown cause, with the T-cell attack on myelin as the prevailing hypothesis. This topic rests on two complementary milestone lines of evidence.

Etiology line — Alberto Ascherio (professor of epidemiology and nutrition, Harvard T.H. Chan School of Public Health) led a longitudinal cohort using biennial stored sera from the U.S. Department of Defense Serum Repository (1993–2013) covering more than 10 million active-duty U.S. service members, identifying 955 diagnosed with MS during service. Bjornevik, Cortese, Healy, Munger, Ascherio et al. reported in *Science* 375(6578), 296–301 (2022) that after Epstein-Barr virus (EBV) seroconversion the MS risk rose about 32-fold (HR 32.4, 95% CI 4.3–245.3), whereas infection with cytomegalovirus (CMV), a latent herpesvirus transmitted similarly, showed no such association; among 801 MS cases only one was EBV-negative at the last serum sample, and the neuroaxonal degeneration biomarker neurofilament light chain (NfL) rose only after EBV seroconversion, indicating that EBV infection preceded the earliest detectable pathology.

Therapeutic-mechanism line — Stephen L. Hauser (professor of neurology, UCSF; founding director of the Weill Institute for Neurosciences) observed in 1990s mouse studies that antibodies bound damaged myelin, implicating antibody-producing B cells in pathology and challenging the T-cell consensus. Hauser et al. reported in *NEJM* 358, 676–688 (2008) that B-cell depletion with the anti-CD20 chimeric antibody rituximab reduced CNS inflammation and new lesions in relapsing-remitting MS; Hauser, Bar-Or, Comi et al. reported in *NEJM* 376, 221–234 (2017) the OPERA I/II phase III of the humanized anti-CD20 antibody ocrelizumab, approved by the FDA in 2017, the first anti-CD20 therapy for primary progressive MS (PPMS) and effective in relapsing MS. Anti-CD20 selectively depletes naive and memory B cells while sparing plasma cells; efficacy arises mainly from reduced antigen presentation and pro-inflammatory cytokines rather than direct removal of autoantibody.

The two share the 2025 Breakthrough Prize in Life Sciences (announced 2025-04-05, $3 million), cited for establishing the role of B cells in MS and developing B-cell treatments, and for revealing that EBV infection is the leading risk for MS.

## 2. Proposition

Build an explicit causal/epidemiological formal model: under stated premises (high population EBV carriage, timing of seroconversion, NfL timing, CMV negative control), characterize that EBV seroconversion precedes and markedly raises MS risk, and that selective CD20-positive B-cell depletion reduces inflammatory lesion formation and relapse. This formal target remains an open problem; the Lean stub below is not proved.

## 3. Expected Contribution

- Reframes MS from an autoimmune disease of unknown cause into a complication of EBV infection, opening the way to antiviral drugs and an EBV vaccine for prevention.
- B-cell depletion has become the global standard of care for MS, reducing relapses, delaying disability progression, and decreasing lesions and brain-volume loss.
- Provides a causal framework for EBV-specific antiviral/vaccine trials and targeting compartmentalized CNS B cells.

## 4. Limits and Risks

- EBV infection is necessary but not sufficient: about 95% of adults carry EBV and most never develop MS; unknown host and environmental fuses remain.
- Cohort evidence is strong but observational, not a randomized intervention; the direct pathogenic steps (latent B cells, molecular mimicry, tertiary lymphoid structures in CSF) are not fully closed.
- Anti-CD20 benefit in progressive MS is only partial; CNS-compartmentalized B cells and CD20-negative plasma cells are hard to clear with peripheral antibody.
- Avoids already-awarded: 2018 Allison/Honjo immune checkpoints, 2025 Treg peripheral tolerance, 2026 optogenetics, 2023 mRNA, 2020 CRISPR; distinguished from anti-TNF (RA/TNF cytokine blockade, Feldmann), cGAS-STING (cytosolic DNA sensing), and Th17 lineage differentiation.
- This repository tracks a candidate topic; it claims no priority or original research.

## 5. References

1. Bjornevik K., Cortese M., Healy B.C. et al., Munger K.L., Ascherio A. Longitudinal analysis reveals high prevalence of Epstein-Barr virus associated with multiple sclerosis. *Science* 375(6578), 296–301 (2022). https://www.science.org/doi/10.1126/science.abj8222
2. NIH Research Matters. Study suggests Epstein-Barr virus may cause multiple sclerosis (2022). https://beta.nih.gov/news-events/nih-research-matters/study-suggests-epstein-barr-virus-may-cause-multiple-sclerosis
3. Harvard Gazette. Epstein-Barr virus may be leading cause of multiple sclerosis (2022-01-13). https://news.harvard.edu/gazette/story/2022/01/epstein-barr-virus-may-be-leading-cause-of-multiple-sclerosis/
4. Hauser S.L., Waubant E., Arnold D.L. et al. B-cell depletion with rituximab in relapsing-remitting multiple sclerosis. *N Engl J Med* 358, 676–688 (2008).
5. Hauser S.L., Bar-Or A., Comi G. et al. Ocrelizumab versus interferon beta-1a in relapsing multiple sclerosis (OPERA). *N Engl J Med* 376, 221–234 (2017).
6. Breakthrough Prize. 2025 Laureates — Ascherio & Hauser (Life Sciences). https://breakthroughprize.org/News/91
7. UCSF MedConnection. Stephen Hauser Wins Breakthrough Prize for Role in Redefining MS (2025-07-01). https://medconnection.ucsfhealth.org/news/stephen-hauser-wins-breakthrough-prize-for-role-in-redefining-ms
8. Science (AAAS). Winners of the 2025 Breakthrough Prize announced. https://www.science.org/content/article/stars-science-get-celebrity-treatment-winners-breakthrough-prize-announced

## 6. Repository Structure

- `README.md` — Chinese abstract (primary).
- `README.en.md` — English abstract, aligned item by item with the Chinese.
- `Topic.lean` — Lean 4 open-problem stub (`NobelDaily` namespace, `sorry`).
- `lakefile.toml` — Lean project, `NobelDaily` lean lib.
- `lean-toolchain` — leanprover/lean4:v4.37.0-rc1.
- `.gitignore` — ignores `/.lake`, `*.olean`, `*.ilean`, `lake-manifest.json`.
- `CHANGELOG.md` — 0.1.0 initial bilingual entry.

## 7. Honesty Boundary

"Worthy of an award" is a topic-selection judgment based on public prominence and influence; it is not a prediction of the Nobel Prize and does not represent original research. The cloud runtime has no Lean toolchain or Mathlib cache, so lake build is not guaranteed to pass; `sorry` does not mean the proof is complete.

## 8. License

Apache-2.0.