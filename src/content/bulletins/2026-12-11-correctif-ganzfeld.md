---
title: "Ganzfeld : une formule corrigée, les mêmes essais"
description: "Le correctif d'une méta-analyse Ganzfeld, les biais de notation en vision à distance et un test concret des politiques de reproductibilité."
publishedAt: "2026-12-11"
status: "Veille scientifique"
reading: "Contexte et analyse"
authors: "Recherche psi"
publication: "PsyArXiv, Zenodo, Journal of Biophysical Chemistry, Research Integrity and Peer Review"
tags: ["Ganzfeld", "vision à distance", "anomalistique", "métascience"]
draft: false
announce: false
---

Une personne décrit les images qui lui viennent à l'esprit, puis tente de reconnaître une cible cachée parmi plusieurs images. Dans les expériences Ganzfeld, cette tâche se déroule après une période de lumière uniforme et de bruit continu. La méta-analyse de Tressoldi et Storm rassemble plusieurs décennies de ces essais. Le correctif de décembre modifie la façon de calculer les effets et leur précision. L'effet moyen estimé augmente légèrement, alors que les réponses des participants restent les mêmes.

## 1. Recherche psi : ce que change le correctif Ganzfeld

*Tressoldi et Storm [1–3] · Archive du 6 décembre ; prépublication du 8 décembre · Correctif des auteurs, distinct de la version évaluée en 2024*

Les auteurs ont rassemblé 78 études publiées de 1974 à 2020, représentant 113 estimations d'effet et 4 841 essais dans le tableur. Selon les études, un partenaire voit la cible à distance, la cible est tirée avant la séance sans être présentée à un partenaire, ou elle est tirée après le choix du participant. Le protocole de la méta-analyse avait fait l'objet d'un Registered Report en première étape [3]. La version des résultats publiée en 2024 avait reçu deux avis favorables et un avis défavorable. Le dépôt de décembre ne constitue pas une nouvelle évaluation par cette revue.

Le tableur attribue à Markus Maier les corrections du 5 décembre. La formule devait multiplier chaque taille d'effet par un facteur qui corrige le biais des petits échantillons ; elle soustrayait à la place le terme de correction. Le calcul de ce facteur s'appuie désormais sur le nombre d'essais plutôt que sur le nombre de participants. Les auteurs corrigent aussi les erreurs standards et le traitement de la variance d'une étude sans réussite. Dans le classeur de septembre de leur dossier sur le biais de publication [4], deux erreurs standards étaient même négatives. Le nouveau classeur conserve les mêmes nombres d'essais et de réussites. La mise à jour du 7 décembre du dossier sur le biais de publication contient désormais une copie identique de ce classeur [4].

Le résumé de 2024 donnait un effet d'environ 0,08. Le correctif rapporte une moyenne fréquentiste de 0,102 (IC à 95 % : 0,06 à 0,14) et une moyenne bayésienne de 0,101 (intervalle de crédibilité à 95 % : 0,07 à 0,13). Un recalcul du modèle fréquentiste à partir des 113 effets et erreurs standards du nouveau classeur donne 0,1025 (IC à 95 % : 0,0628 à 0,1422). Cette vérification porte sur le calcul agrégé. Elle ne valide ni l'extraction des résultats dans les études originales, ni les hypothèses d'indépendance entre estimations.

La moyenne est positive et de faible amplitude. Elle ne rend pas les protocoles interchangeables. Le correctif rapporte 0,16 pour les participants sélectionnés et 0,06 pour les autres. Comme ces groupes proviennent d'études qui peuvent aussi différer par la tâche ou le laboratoire, ce contraste ne suffit pas à montrer qu'un recrutement ciblé produirait le même gain dans une nouvelle expérience. Les analyses de biais de publication évaluent des scénarios précis ; elles ne dénombrent pas les essais restés inconnus.

### Un logiciel peut-il juger une description sans reconnaître le dossier ?

*Wanjau [5–6] · 7 décembre · Prépublication et annexe ; démonstration exploratoire, sans préenregistrement signalé*

En vision à distance, un juge compare le récit d'un participant à des cibles possibles. Un modèle de langage peut faire cette comparaison, tout en reconnaissant dans le récit une séance célèbre présente dans ses données d'entraînement. Wanjau a soumis à cinq passages de modèles dix descriptions : cinq paraphrases de séances Stargate et cinq descriptions témoins. Dans les trois passages formulés comme un exercice de laboratoire, les modèles ont placé la bonne cible en tête 13 fois sur 15 pour Stargate et 7 fois sur 15 pour les témoins. Ces 15 décisions réutilisent cinq descriptions dans chaque groupe.

L'annexe rend visibles plusieurs sources de biais : le modèle change avec la formulation de la consigne, les séances ont été paraphrasées en connaissant la cible, un texte témoin a été modifié après le troisième passage, et un modèle pouvait consulter le Web. On ne peut donc pas attribuer l'écart au seul effet de la consigne. Des descriptions nouvelles, des cibles non publiques et des essais où la bonne cible ne figure pas dans la liste permettraient de mesurer les fausses reconnaissances. Le protocole devrait fixer d'avance la version du modèle et comparer les consignes sur les mêmes modèles.

## 2. Anomalistique : que mesure la variation du pH ?

*Radin et Brinsmead [7] · Rattrapage : article du 20 mai, signalé de nouveau le 30 novembre · Réplication préenregistrée en revue*

Deux récipients d'eau reçoivent la même séquence de stimulations magnétiques. Les chercheurs ajoutent de l'acide dans l'un et regardent si le pH de l'autre, placé à distance, change par rapport à un troisième récipient témoin. Ils comparent 50 séances avec ajout d'acide à 50 séances simulées sans ajout. Le critère principal compare les deux minutes qui précèdent l'événement aux deux minutes qui suivent, en tenant compte du témoin.

L'écart entre les deux types de séances vaut +0,0041 unité de pH (test de permutation unilatéral : p = 0,005). L'analyse secondaire sur la période plus longue donne p ≈ 0,48 après prise en compte de l'autocorrélation. L'automatisation et les séances simulées rendent le test contrôlable. Pour savoir si l'écart vient du montage, il faudrait notamment mesurer la température et les perturbations électriques au niveau des sondes, puis refaire l'essai avec un dispositif indépendant. Ce test ne porte ni sur une capacité humaine ni directement sur l'intrication quantique.

## 3. Métascience : comment savoir si une réforme fonctionne ?

*Klebel et al. [8] · 10 décembre · Correspondance en revue ; recommandations issues d'une consultation*

Une revue peut demander que les scripts soient déposés. Pour savoir si cette règle aide réellement à refaire les calculs, il faut vérifier autre chose que la présence d'un lien. Klebel et ses collègues distinguent les mesures qui rendent une étude vérifiable, comme le partage des fichiers, et le travail qui consiste à relancer l'analyse ou à répéter l'expérience avec de nouvelles données.

Un atelier de 65 personnes issues de trois projets européens a produit 57 propositions. L'équipe en a retenu 36 pour la consultation, puis onze recommandations à l'issue des retours écrits et des ateliers. Les auteurs répartissent les responsabilités entre financeurs, revues, établissements et communautés scientifiques. Ils préconisent notamment des infrastructures ouvertes pérennes, des critères définis par discipline pour réutiliser les données, des moyens pour financer des réplications et une évaluation des coûts des réformes. Cette consultation ne mesure pas l'effet de ces mesures.

Une revue pourrait tirer au sort des manuscrits admissibles : dans un groupe, elle demanderait un lien vers le code ; dans l'autre, elle demanderait aussi un fichier indiquant les dépendances et la commande pour produire le tableau principal. Des lecteurs externes essaieraient de reproduire ce tableau dans les deux groupes. On comparerait la proportion de réussites et le temps nécessaire. Ce test dirait si l'exigence supplémentaire aide à reproduire le calcul. Il resterait à évaluer séparément la qualité du modèle statistique et les résultats d'une réplication sur de nouvelles données.

## 4. Ouvrages et lectures prioritaires

Notices bibliographiques

Shogo Tanaka publie le 10 décembre Body of Wisdom [9], un ouvrage en accès ouvert sur le rôle du corps dans l'expérience de soi et les relations sociales. Sa démarche phénoménologique peut aider à préciser ce que les participants décrivent lorsqu'ils parlent d'une impression corporelle. Elle ne teste pas une transmission d'information.

À rattraper : le volume 11 d'Advances in Parapsychological Research [10], signalé par la Society for Psychical Research en novembre, réunit notamment des contributions sur la médiumnité, les expériences inhabituelles en santé mentale et le Global Consciousness Project. Le sommaire permet de choisir des chapitres ; la notice ne constitue pas une évaluation de leurs résultats.

1. Tressoldi et Storm [1–2] : lire le tableau 2 avec l'onglet Correction_notes du classeur.
2. Klebel et al. [8] : lire les recommandations sur l'évaluation des politiques et les coûts de mise en œuvre.
3. Wanjau [5–6] : lire les tableaux de l'annexe avant d'interpréter les scores des modèles.

## Références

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
