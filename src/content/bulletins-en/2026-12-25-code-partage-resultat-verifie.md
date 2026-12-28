---
title: "From shared code to verified results"
description: "A check of the Ganzfeld correction, the role of replication, and two studies of unusual experiences."
publishedAt: "2026-12-25"
status: "Research bulletin"
reading: "Context and analysis"
authors: "Recherche psi"
publication: "MetaCheck, PsyArXiv, OMEGA, Neuroscience of Consciousness, Oxford University Press"
tags: ["Ganzfeld", "replication", "metascience", "anomalistics"]
draft: false
announce: false
---

An external check has now examined the correction to the Ganzfeld meta-analysis. The script is public, but the check could not run it to completion. This case shows why depositing code, reproducing a result and replicating an effect are three different tasks. Two studies of unusual experiences raise a related question: what can be verified from a person's account?

## 1. Psi research

*MetaCheck \[1\] / Automated report of 23 December*

In a Ganzfeld experiment, a person describes their impressions while receiving uniform sensory stimulation and then tries to identify a target among several options. Tressoldi and Storm's meta-analysis pools the results of these experiments. The 11 December bulletin examined the authors' correction to the calculations. The new item is a check of their deposit by MetaCheck, a tool independent of the authors. It adds no new study or effect estimate.

The check found the corrected spreadsheet and the R Markdown script on Zenodo \[2\]. It read 22 columns and reported finding no codebook or README explaining the variables. The deposit also does not pin the R and package versions. The script could not run in the check's isolated environment because it failed to install the R package metaBMA. That does not establish an error in the script or in the estimates. The report produced no output against which the models in the manuscript could be checked.

The automated check also says it found no preregistration link. That alert should be read literally: the original meta-analysis has a published Stage 1 protocol \[3\]. The correction remains a preprint distinct from the Stage 2 report reviewed in 2024. The correction's title retains the Registered Report label, which does not mean the new deposit has been reviewed again.

An independent team could pin the R and package versions, run the script against the versioned spreadsheet, and compare estimates, intervals and inclusion decisions with the tables. That reproduction would check the calculations. A separate audit would be needed to establish whether the spreadsheet entries match the original studies.

## 2. Metascience

*Vazire, Clarke and Rhemtulla \[4\] / Commentary preprint of 19 December*

Repeating an experiment with a similar procedure asks whether a finding holds under comparable conditions. Testing it with a different measure or population can also probe the scope of the theory. The difficulty comes when those conditions change without an advance explanation of why the theory predicts the same effect. A different result could then point to a limit of the theory, a problem with one of the measures, or an overly optimistic initial estimate.

In their reply to Pek et al., Vazire and colleagues call for evidence that conceptual replications help correct the record. Their earlier survey \[9\] identified 169 articles centred on a direct replication among 84,834 articles in leading psychology journals (0.2%). It did not count every replication, including those published as one study among several. Their argument is that if failures are always attributed after the fact to differences in procedure, without independent tests of those explanations, they will seldom change confidence in the original claim. The authors also ask whether failures affect subsequent citations and research questions. The commentary presents no new corpus or estimate of how conceptual replications affect those practices.

For example, suppose practising recall helps adults remember words. A new study uses images and recruits adolescents. If the effect shrinks, the two changes are confounded. Researchers should cross age and material, then compare retrieval practice with a control task in each group. Before collecting data, the researchers can specify the expected contrast and how small a difference would count as equivalent. To help correct the research record, they can then link the result to the original paper and check whether later reviews take it into account.

This debate and the Ganzfeld check concern different tasks: reproducing the calculations, testing an effect again with new data, and using the result to reassess the theory. Each requires an auditable record.

## 3. Critical inquiry and anomalistics

*Two ways to check accounts against independent criteria*

### Can a near-death experience be distinguished from one without a threat to life?

*Tressoldi \[5\] / Peer-reviewed narrative synthesis, 18 December / Catch-up*

Near-death experiences (NDEs) are reported following an actual or perceived threat to life. Similar accounts also arise during meditation or psychedelic states without an established threat to life. Tressoldi compares studies that directly contrast these accounts, without assuming the two labels denote natural categories. The author describes the search; this is a narrative synthesis with no meta-analysis or reported preregistration.

Several features overlap. In the exploratory study by Xue et al. \[6\], encounters with deceased relatives or spiritual beings appeared in 8 of 23 accounts classified as NDEs and in 0 of 25 classified as NDE-like. It was the only content difference that survived correction for multiple comparisons in that study. The threat was reported by participants rather than established from medical records. Small samples and online recruitment limit the contrast's reach. Conversely, non-significant differences on other features do not show equivalence. A stronger test would classify the threat independently of the account and collect reports in the same way in both groups.

### Does the first eye signal mark the onset of lucid dreaming?

*Demšar et al. \[7\] / Peer-reviewed qualitative study, 22 December*

In the laboratory, volunteers make a predefined eye-movement sequence when they realise they are dreaming. The study combines REM-sleep recordings with 24 interviews about 22 signalled episodes from 14 people. Two analysts code each episode independently. Three episodes lack typical immersive dream experience. The accounts describe several routes to lucidity: gradual exploration, rising distress, or sudden insight. The signal can follow the insight and producing it can change the dream.

The signal provides a time point in the physiological recording; the interview describes what the person was experiencing around it. Interviews, usually conducted 1 to 3 days later, remain vulnerable to memory reconstruction. Selecting signalled episodes favours people able to produce the signal. No preregistration of this qualitative analysis or effect size is reported. The design does not test the acquisition of external information.

## 4. Books and priority reading

*An open-access academic volume / Catch-up from 10 December*

The Oxford Handbook of the Cognitive Science of Belief \[8\], edited by Neil Van Leeuwen and Tania Lombrozo, separates questions often grouped under the word belief: how people acquire beliefs, how beliefs guide action and when people revise them. For anomalistics, Rebekah A. Richert and Kathleen H. Corriveau's chapter on the formation and transmission of religious and supernatural beliefs offers a specific point of entry. It helps separate the history of a belief from the assessment of the facts it concerns. The volume was published online on 10 December; the print edition is listed for 14 January 2027.

### Priority reading

1. MetaCheck report \[1\]: read the 'Code Run Check' section alongside the Stage 1 protocol \[3\].
2. Tressoldi \[5\]: read the selection method and the direct comparisons, particularly the study by Xue et al.
3. Demšar et al. \[7\]: read Table 1 and the discussion of the gap between experiencing lucidity and signalling it.

## References

\[1\] MetaCheck. (2026, 23 Dec.). MetaCheck Report: Stage 2 Registered Report: Anomalous perception in a Ganzfeld condition, A meta-analysis of more than 40 years investigation, A correction. Metacheck 0.6.1.16.  [Report](https://lakens.github.io/psyarxiv_metacheck/myspr_v1/)

\[2\] Tressoldi, P. E., & Storm, L. (2026). Ganzfeld Extra-Sensory Perception. Zenodo.  [10.5281/zenodo.24892354](https://doi.org/10.5281/zenodo.24892354) / [Correction](https://doi.org/10.31234/myspr_v1)

\[3\] Tressoldi, P. E., & Storm, L. (2020). Stage 1 Registered Report: Anomalous perception in a Ganzfeld condition, A meta-analysis of more than 40 years investigation. F1000Research, 9, 826, v3.  [10.12688/f1000research.24868.3](https://doi.org/10.12688/f1000research.24868.3) / [Stage 2 (2024)](https://doi.org/10.12688/f1000research.51746.4)

\[4\] Vazire, S., Clarke, B., & Rhemtulla, M. (2026, 19 Dec.). Emphasis on conceptual replications as misplaced optimism: Reply to Pek et al. (in press). PsyArXiv, v1.  [10.31234/h66rs_v1](https://doi.org/10.31234/h66rs_v1) / [Full text](https://lakens.github.io/psyarxiv_metacheck/h66rs_v1/#full-text)

\[5\] Tressoldi, P. (2026). Near-Death Experiences and Near-death-like Experiences: A Comparative Synthesis and Implications for Their Interpretation. OMEGA: Journal of Death and Dying.  [10.1177/00302228261518480](https://doi.org/10.1177/00302228261518480)

\[6\] Xue, Y., Wang, F., Yang, C., Zhang, R., Zou, H., Zhang, Y., Laureys, S., & Di, H. (2026). Self-reported near-death and near-death-like experiences in a Chinese online sample: an exploratory mixed-methods study. Frontiers in Psychology, 17, 1935246.  [10.3389/fpsyg.2026.1935246](https://doi.org/10.3389/fpsyg.2026.1935246)

\[7\] Demšar, E., Jafarzadeh Esfahani, M., Rebernik, M., Caporusso, J., Picard-Deland, C., van Buijtene, T., Dresler, M., Andrillon, T., & Windt, J. M. (2026). Becoming lucid: micro-phenomenological dynamics of signal-verified lucid dreaming. Neuroscience of Consciousness, 2026(1), niag082.  [10.1093/nc/niag082](https://doi.org/10.1093/nc/niag082)

\[8\] Van Leeuwen, N., & Lombrozo, T. (eds.). (2026). The Oxford Handbook of the Cognitive Science of Belief. Oxford University Press.  [10.1093/9780191997907.001.0001](https://doi.org/10.1093/9780191997907.001.0001)

\[9\] Clarke, B., Lee, P. Y. K., Schiavone, S. R., Rhemtulla, M., & Vazire, S. (2026). The prevalence of direct replication articles in top-ranking psychology journals. American Psychologist, 81(2), 238–253.  [10.1037/amp0001385](https://doi.org/10.1037/amp0001385)
