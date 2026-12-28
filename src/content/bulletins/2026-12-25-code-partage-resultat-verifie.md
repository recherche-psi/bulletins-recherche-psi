---
title: "Du code partagé au résultat vérifié"
description: "Le contrôle du correctif Ganzfeld, le rôle des réplications et deux études sur les expériences inhabituelles."
publishedAt: "2026-12-25"
status: "Veille scientifique"
reading: "Contexte et analyse"
authors: "Recherche psi"
publication: "MetaCheck, PsyArXiv, OMEGA, Neuroscience of Consciousness, Oxford University Press"
tags: ["Ganzfeld", "réplication", "métascience", "anomalistique"]
draft: false
announce: false
---

Le correctif de la méta-analyse Ganzfeld dispose d'un nouveau contrôle externe. Le script est public, mais le contrôle n'a pas pu le faire tourner jusqu'au bout. Ce cas montre pourquoi déposer du code, reproduire un résultat et reproduire un effet sont trois opérations différentes. Deux travaux sur les expériences inhabituelles posent une question voisine : ce que l'on peut vérifier à partir d'un récit.

## 1. Recherche psi

*MetaCheck \[1\] / Rapport automatisé du 23 décembre*

Dans une expérience Ganzfeld, une personne décrit ses impressions sous une stimulation sensorielle uniforme, puis tente de retrouver une cible parmi plusieurs possibilités. La méta-analyse de Tressoldi et Storm agrège les résultats de ces expériences. Le bulletin du 11 décembre avait examiné le correctif de calcul publié par les auteurs. La nouveauté est le contrôle de son dépôt par MetaCheck, un outil indépendant des auteurs, sans nouvelle étude ni nouvelle estimation de l'effet.

Le contrôle a trouvé sur Zenodo le tableur corrigé et le script R Markdown \[2\]. Il a lu 22 colonnes et signalé qu'il n'avait pas trouvé de dictionnaire des variables ni de fichier README pour les expliquer. Le dépôt ne fixe pas non plus les versions de R et des paquets. Le script n'a pas pu s'exécuter dans l'environnement isolé du contrôle : celui-ci n'a pas réussi à installer le paquet R metaBMA. Ce blocage ne démontre ni une erreur du script ni une erreur d'estimation. Le rapport n'a produit aucune sortie permettant de comparer les modèles aux résultats du manuscrit.

Le contrôle automatique dit aussi n'avoir repéré aucun lien de préenregistrement. Il faut lire cette alerte à la lettre : la méta-analyse initiale possède un protocole Stage 1 publié \[3\]. Le correctif reste une prépublication distincte du Stage 2 évalué en 2024. Le titre du correctif conserve la mention du Registered Report ; cela ne transforme pas le nouveau dépôt en article réévalué.

Pour lever l'incertitude, une équipe indépendante pourrait figer les versions de R et des paquets, exécuter le script sur le tableur versionné et comparer les estimations, intervalles et décisions d'inclusion aux tableaux. Une telle reproduction vérifierait les calculs. Un audit différent serait nécessaire pour vérifier que les valeurs du tableur correspondent aux études d'origine.

## 2. Métascience

*Vazire, Clarke et Rhemtulla \[4\] / Commentaire en prépublication du 19 décembre*

Refaire une expérience avec un protocole proche permet de demander si un résultat se maintient dans des conditions comparables. Refaire le test avec une autre mesure ou dans une autre population sert aussi à éprouver la portée de la théorie. Le problème se pose quand ces conditions changent sans qu'on ait dit à l'avance pourquoi la théorie prédit le même effet. Une différence de résultat peut alors signaler une limite de la théorie, un problème dans l'une des mesures ou une estimation initiale trop optimiste.

Dans leur réponse à Pek et al., Vazire et ses collègues demandent des preuves que les réplications conceptuelles jouent un rôle correctif. Leur enquête antérieure \[9\] avait recensé 169 articles centrés sur une réplication directe parmi 84 834 articles de grandes revues de psychologie (0,2 %). Elle ne comptait pas toutes les réplications, notamment celles publiées comme une étude parmi d'autres. Leur argument : si un échec est toujours imputé après coup à une différence entre protocoles, sans test indépendant de cette explication, il modifiera rarement la confiance placée dans la conclusion initiale. Les auteurs demandent aussi si les échecs changent les citations ou les questions étudiées par la suite. Ce texte ne fournit pas de nouveau corpus ni d'estimation de l'effet des réplications conceptuelles sur ces pratiques.

Exemple : chez des adultes, s'exercer à rappeler des mots aide à les retenir. Une nouvelle étude utilise des images et recrute des adolescents. Si l'effet s'atténue, les deux changements restent confondus. Il faut croiser âge et matériel, puis comparer dans chaque groupe l'exercice de rappel à une tâche témoin. On peut fixer avant la collecte le contraste attendu et l'écart jugé assez petit pour parler d'équivalence. Si l'objectif est de corriger la littérature, une étape supplémentaire consiste à relier le résultat au document initial et à vérifier si les synthèses ultérieures en tiennent compte.

Ce débat et le contrôle Ganzfeld portent sur des tâches différentes : refaire les calculs, rééprouver un effet sur de nouvelles données, puis faire entrer le résultat dans l'évaluation de la théorie. Chacune demande une trace vérifiable.

## 3. Zététique et anomalistique

*Deux façons de confronter le récit à des critères indépendants*

### Peut-on distinguer une EMI d'une expérience vécue sans danger vital ?

*Tressoldi \[5\] / Synthèse narrative évaluée, 18 décembre / Rattrapage*

Des expériences de mort imminente (EMI) sont rapportées après un danger réel ou perçu. Des récits voisins surviennent aussi pendant une méditation ou un état psychédélique, en dehors d'un danger vital établi. Tressoldi compare les études qui opposent directement ces récits, sans supposer que ces deux étiquettes désignent des catégories naturelles. La recherche bibliographique est décrite ; il s'agit d'une synthèse narrative sans méta-analyse ni préenregistrement indiqué.

Plusieurs traits se recoupent. Dans l'étude exploratoire de Xue et al. \[6\], des rencontres avec des proches décédés ou des entités spirituelles sont décrites dans 8 récits sur 23 classés EMI, contre 0 sur 25 classés apparentés. C'est la seule différence de contenu qui résiste à la correction des comparaisons multiples dans cette étude. Le danger est rapporté par les participants, non établi sur dossier médical. Le petit effectif et la sélection en ligne limitent la portée du contraste. À l'inverse, l'absence de différence significative sur d'autres traits ne démontre pas leur équivalence. Il faudrait définir le danger sans s'appuyer sur le récit, puis appliquer le même recueil aux deux groupes.

### Le premier signal oculaire date-t-il le début d'un rêve lucide ?

*Demšar et al. \[7\] / Étude qualitative évaluée, 22 décembre*

Au laboratoire, les volontaires doivent faire une séquence oculaire convenue quand ils prennent conscience de rêver. L'étude associe les enregistrements de sommeil paradoxal à 24 entretiens portant sur 22 épisodes signalés par 14 personnes. Deux analystes codent indépendamment chaque épisode. Trois épisodes ne correspondent pas à un rêve immersif typique. Les récits décrivent plusieurs voies vers la lucidité : une exploration progressive, une montée de détresse ou une prise de conscience brusque. Le signal peut suivre la prise de conscience et son exécution peut modifier le rêve.

Le signal fournit un repère dans l'enregistrement physiologique ; l'entretien renseigne sur ce que la personne vivait autour de ce repère. Les entretiens, le plus souvent menés 1 à 3 jours après, restent sensibles à la reconstruction du souvenir. La sélection des épisodes privilégie les personnes capables de signaler. Aucun préenregistrement de cette analyse qualitative ni taille d'effet n'est indiqué. Le dispositif ne teste pas l'acquisition d'une information extérieure.

## 4. Ouvrages et lectures prioritaires

*Un ouvrage universitaire en accès ouvert / Rattrapage du 10 décembre*

The Oxford Handbook of the Cognitive Science of Belief \[8\], dirigé par Neil Van Leeuwen et Tania Lombrozo, distingue plusieurs questions souvent réunies sous le mot croyance : comment une personne acquiert une croyance, comment celle-ci guide son action et à quelles conditions elle la révise. Pour l'anomalistique, le chapitre de Rebekah A. Richert et Kathleen H. Corriveau consacré à la formation et à la transmission des croyances religieuses et surnaturelles offre une entrée précise. Il aide à distinguer l'histoire d'une croyance de l'évaluation des faits auxquels elle se rapporte. Le collectif est paru en ligne le 10 décembre ; l'édition papier est annoncée pour le 14 janvier 2027.

### Lectures prioritaires

1. Rapport MetaCheck \[1\] : lire la section « Code Run Check » et la confronter au protocole Stage 1 \[3\].
2. Tressoldi \[5\] : lire la méthode de sélection et les comparaisons directes, notamment l'étude de Xue et al.
3. Demšar et al. \[7\] : lire le tableau 1 et la discussion sur l'écart entre la lucidité vécue et son signalement.

## Références

\[1\] MetaCheck. (2026, 23 déc.). MetaCheck Report: Stage 2 Registered Report: Anomalous perception in a Ganzfeld condition, A meta-analysis of more than 40 years investigation, A correction. Metacheck 0.6.1.16.  [Rapport](https://lakens.github.io/psyarxiv_metacheck/myspr_v1/)

\[2\] Tressoldi, P. E., & Storm, L. (2026). Ganzfeld Extra-Sensory Perception. Zenodo.  [10.5281/zenodo.24892354](https://doi.org/10.5281/zenodo.24892354) / [Correctif](https://doi.org/10.31234/myspr_v1)

\[3\] Tressoldi, P. E., & Storm, L. (2020). Stage 1 Registered Report: Anomalous perception in a Ganzfeld condition, A meta-analysis of more than 40 years investigation. F1000Research, 9, 826, v3.  [10.12688/f1000research.24868.3](https://doi.org/10.12688/f1000research.24868.3) / [Stage 2 (2024)](https://doi.org/10.12688/f1000research.51746.4)

\[4\] Vazire, S., Clarke, B., & Rhemtulla, M. (2026, 19 déc.). Emphasis on conceptual replications as misplaced optimism: Reply to Pek et al. (in press). PsyArXiv, v1.  [10.31234/h66rs_v1](https://doi.org/10.31234/h66rs_v1) / [Texte intégral](https://lakens.github.io/psyarxiv_metacheck/h66rs_v1/#full-text)

\[5\] Tressoldi, P. (2026). Near-Death Experiences and Near-death-like Experiences: A Comparative Synthesis and Implications for Their Interpretation. OMEGA: Journal of Death and Dying.  [10.1177/00302228261518480](https://doi.org/10.1177/00302228261518480)

\[6\] Xue, Y., Wang, F., Yang, C., Zhang, R., Zou, H., Zhang, Y., Laureys, S., & Di, H. (2026). Self-reported near-death and near-death-like experiences in a Chinese online sample: an exploratory mixed-methods study. Frontiers in Psychology, 17, 1935246.  [10.3389/fpsyg.2026.1935246](https://doi.org/10.3389/fpsyg.2026.1935246)

\[7\] Demšar, E., Jafarzadeh Esfahani, M., Rebernik, M., Caporusso, J., Picard-Deland, C., van Buijtene, T., Dresler, M., Andrillon, T., & Windt, J. M. (2026). Becoming lucid: micro-phenomenological dynamics of signal-verified lucid dreaming. Neuroscience of Consciousness, 2026(1), niag082.  [10.1093/nc/niag082](https://doi.org/10.1093/nc/niag082)

\[8\] Van Leeuwen, N., & Lombrozo, T. (dir.). (2026). The Oxford Handbook of the Cognitive Science of Belief. Oxford University Press.  [10.1093/9780191997907.001.0001](https://doi.org/10.1093/9780191997907.001.0001)

\[9\] Clarke, B., Lee, P. Y. K., Schiavone, S. R., Rhemtulla, M., & Vazire, S. (2026). The prevalence of direct replication articles in top-ranking psychology journals. American Psychologist, 81(2), 238–253.  [10.1037/amp0001385](https://doi.org/10.1037/amp0001385)
