---
title: "Ganzfeld: a corrected formula, the same trials"
description: "A correction to a Ganzfeld meta-analysis, scoring bias in remote viewing and a practical test of reproducibility policies."
publishedAt: "2026-12-11"
status: "Research bulletin"
reading: "Context and analysis"
authors: "Recherche psi"
publication: "PsyArXiv, Zenodo, Journal of Biophysical Chemistry, Research Integrity and Peer Review"
tags: ["Ganzfeld", "remote viewing", "anomalistics", "metascience"]
draft: false
announce: false
---

A participant describes the images that come to mind, then tries to identify a hidden target among several images. In Ganzfeld experiments, the task follows a period of uniform light and continuous noise. Tressoldi and Storm's meta-analysis brings together several decades of these trials. The December correction changes how the effects and their precision are calculated. The estimated average effect increases slightly, while the participants' answers stay the same.

## 1. Psi research: what the Ganzfeld correction changes

*Tressoldi and Storm [1–3] · Archive of 6 December; preprint of 8 December · Author correction, separate from the version reviewed in 2024*

The authors assembled 78 studies published from 1974 to 2020, representing 113 effect estimates and 4,841 trials in the spreadsheet. Depending on the study, a partner views the target at a distance, the target is drawn before the session without being shown to a partner, or it is drawn after the participant makes a choice. The meta-analysis protocol had been reviewed as a Stage 1 Registered Report [3]. The results version published in 2024 received two approvals and one non-approval. The December deposit is not a new review by that journal.

The spreadsheet credits Markus Maier with the corrections of 5 December. The formula should have multiplied each effect size by a factor that adjusts for small-sample bias; it subtracted the correction term instead. The factor now uses the number of trials rather than the number of participants. The authors also correct the standard errors and how the variance is calculated for a study with no hits. In the September spreadsheet for their publication-bias paper [4], two standard errors were even negative. The new spreadsheet retains the same numbers of trials and hits. The 7 December update to the publication-bias archive now contains an identical copy of that spreadsheet [4].

The 2024 abstract gave an effect of about 0.08. The correction reports a frequentist mean of 0.102 (95% CI: 0.06 to 0.14) and a Bayesian mean of 0.101 (95% credible interval: 0.07 to 0.13). Re-fitting the frequentist model to the 113 effects and standard errors in the new spreadsheet gives 0.1025 (95% CI: 0.0628 to 0.1422). This check covers the pooled calculation. It does not validate the extraction of results from the original studies or the assumptions about independence between estimates.

The mean is positive and small. It does not make the designs interchangeable. The correction reports 0.16 for selected participants and 0.06 for the others. These groups come from studies that may also differ by task or laboratory, so the contrast alone does not show that targeted recruitment would yield the same gain in a new experiment. Publication-bias analyses evaluate specific scenarios; they do not enumerate trials that remain unknown.

### Can software score a description without recognising the case?

*Wanjau [5–6] · 7 December · Preprint and supplement; exploratory demonstration, no preregistration reported*

In remote viewing, a judge compares a participant's account with possible targets. A language model can make that comparison while recognising a famous session from its training data. Wanjau presented ten descriptions across five model runs: five paraphrases of Stargate sessions and five control descriptions. In the three runs framed as a laboratory task, the models ranked the correct target first 13 times out of 15 for Stargate and 7 times out of 15 for controls. Those 15 decisions reuse five descriptions in each group.

The supplement makes several sources of bias visible: the model changes along with the wording of the instructions, the sessions were paraphrased with knowledge of the target, one control text was revised after the third run, and one model could search the web. The difference therefore cannot be attributed to the instructions alone. New descriptions, unpublished targets and trials with no correct option in the list would make it possible to measure false matches. The protocol should specify the model version in advance and compare instructions using the same models.

## 2. Anomalistics: what does the change in pH measure?

*Radin and Brinsmead [7] · Catch-up: article of 20 May, reported again on 30 November · Preregistered replication in a journal*

Two containers of water receive the same sequence of magnetic pulses. Researchers add acid to one and check whether the pH of the other, placed at a distance, changes relative to a third, control container. They compare 50 sessions with acid added and 50 sham sessions without acid. The primary outcome compares the two minutes before the event with the two minutes after it, accounting for the control.

The difference between the two types of session is +0.0041 pH units (one-sided permutation test: p = 0.005). The secondary analysis over the longer period gives p ≈ 0.48 after accounting for autocorrelation. Automation and the sham sessions make the test easier to check. To assess whether the difference comes from the apparatus, researchers would need, among other things, to measure temperature and electrical interference at the probes, then repeat the test with an independent setup. This experiment tests neither a human ability nor quantum entanglement directly.

## 3. Metascience: how can we tell whether a reform works?

*Klebel et al. [8] · 10 December · Journal correspondence; recommendations developed through consultation*

A journal can require authors to deposit their scripts. To find out whether this rule actually helps readers rerun the calculations, the presence of a link is not enough. Klebel and colleagues distinguish measures that make research possible to verify, such as sharing files, from the work of rerunning an analysis or repeating an experiment with new data.

A workshop of 65 people from three European projects generated 57 proposals. The team retained 36 for consultation, then eleven recommendations after written feedback and workshops. The authors assign responsibilities to funders, journals, institutions and research communities. They recommend, among other things, sustainable open infrastructure, field-specific criteria for data reuse, resources for replication and assessment of the costs of reforms. The consultation does not measure the effects of these measures.

A journal could randomly assign eligible manuscripts: in one group, it would require a link to the code; in the other, it would also require a file listing the dependencies and the command that generates the main table. External readers would try to reproduce the table in both groups. The journal would compare success rates and the time required. This test would show whether the additional requirement helps reproduce the calculation. The quality of the statistical model and the results of a replication with new data would still need separate evaluation.

## 4. Books and priority reading

Bibliographic notices

On 10 December, Shogo Tanaka published Body of Wisdom [9], an open-access book on the role of the body in the experience of self and in social relationships. Its phenomenological approach can help clarify what participants mean when they describe a bodily impression. It does not test information transfer.

Catch-up: volume 11 of Advances in Parapsychological Research [10], listed by the Society for Psychical Research in November, includes contributions on mediumship, exceptional experiences in mental health and the Global Consciousness Project. The table of contents helps readers choose chapters; this notice does not evaluate their findings.

1. Tressoldi and Storm [1–2]: read Table 2 alongside the spreadsheet's Correction_notes tab.
2. Klebel et al. [8]: read the recommendations on evaluating policies and implementation costs.
3. Wanjau [5–6]: read the supplementary tables before interpreting the models' scores.

## References

\[1\] Tressoldi, P. E., & Storm, L. (2026, 8 December). Stage 2 Registered Report: Anomalous perception in a Ganzfeld condition - A meta-analysis of more than 40 years investigation - A correction. PsyArXiv, v1. [Source](https://doi.org/10.31234/myspr_v1)

\[2\] Tressoldi, P. E., & Storm, L. (2026, 6 December). Ganzfeld Extra-Sensory Perception. Zenodo. PDF, XLSX, Rmd. [Source](https://doi.org/10.5281/zenodo.24892354)[ · PDF](https://zenodo.org/api/records/24892354/files/MAGanzfeld_24_updated.pdf/content)

\[3\] Tressoldi, P. E., & Storm, L. (2024, 24 May). Stage 2 Registered Report: Anomalous perception in a Ganzfeld condition - A meta-analysis of more than 40 years investigation. F1000Research, 10, 234, v4. [Source](https://doi.org/10.12688/f1000research.51746.4)[ · Stage 1](https://doi.org/10.12688/f1000research.24868.3)

\[4\] Tressoldi, P. E., & Storm, L. (2026, 4 September). Publication Bias (v2). Zenodo. MA_GanzfeldESP.xlsx. [Source](https://doi.org/10.5281/zenodo.22298769)[ · 7 Dec.](https://doi.org/10.5281/zenodo.24942695)

\[5\] Wanjau, G. (2026, 7 December). Judging Credibly, With Judicious Credulity: Large Language Models and the Remote Viewing Record. Zenodo. [Source](https://doi.org/10.5281/zenodo.24918927)

\[6\] Wanjau, G. (2026). Judging Credibly, With Judicious Credulity: Large Language Models and the Remote Viewing Record. Supplementary material. Zenodo. [Source](https://doi.org/10.5281/zenodo.24916663)

\[7\] Radin, D., & Brinsmead, E. (2026, 20 May). Excess Correlation in pH between Magnetically Stimulated Beakers of Water: A Preregistered Replication. Journal of Biophysical Chemistry, 17(2), 15–27. [Source](https://doi.org/10.4236/jbpc.2026.172002)[ · OSF](https://osf.io/nt76h/overview)

\[8\] Klebel, T., Bannach-Brown, A., Amaral, O. B., MacCallum, C. J., Bouter, L., Tijdink, J., & Ross-Hellauer, T. (2026, 10 December). Making research more reproducible: eleven paths forward. Research Integrity and Peer Review, 11, 72. [Source](https://doi.org/10.1186/s41073-026-00273-4)

\[9\] Tanaka, S. (2026, 10 December). Body of Wisdom: The Embodied Dimensions of Life. Cambridge University Press. [Source](https://doi.org/10.1017/9781009666541)

\[10\] Rock, A. J., Friedman, H. L., Ouellet, E., & Krippner, S. (dir. / eds.). (2026). Advances in Parapsychological Research 11. McFarland. ISBN 9781476667263. [Source](https://mcfarlandbooks.com/product/advances-in-parapsychological-research-11/)
