# Projet — Atlas visuel des villes du monde

## Présentation

Construisez dans Jupyter un atlas de 25 à 50 villes d’au moins trois pays. Pour chaque ville, associez une photographie, une donnée de population et une palette de couleurs extraite de l’image.

**Questions à explorer**

- Quels écarts de population observe-t-on entre les villes de votre collection, au sein d’un même pays ou d’un pays à l’autre ?
- À partir d’une photo, comment retrouver les trois autres photos dont les couleurs sont les plus proches ?

**Durée** — Une séance de 4 h  
**Équipe** — 2 à 3 personnes  
**Livrables** — Un notebook exécutable, un fichier CSV et les vignettes utilisées

## Objectifs

- Mobiliser les acquis du [TP 1](./tp1.ipynb) pour collecter des données structurées et des images.
- Nettoyer, vérifier et exporter un jeu de données avec pandas.
- Visualiser les écarts de population et interpréter une comparaison entre villes.
- Mobiliser les acquis du [TP 2](./tp2.ipynb) sur le traitement des images, les palettes et le regroupement.
- Interpréter les ressemblances obtenues et expliquer les limites de la méthode choisie.

## Tâche 1 — Constituer la collection

1. Utilisez Wikidata et Wikimedia Commons pour réunir les données et les photographies. Définissez vos critères de sélection et expliquez comment vous avez obtenu les données. Si le service de requêtes est indisponible, vous pouvez partir d’un export préparé à l’avance, s’il est disponible.
2. Construisez un tableau avec une ligne par ville. Conservez l’identifiant Wikidata, le nom, le pays et la population. Vérifiez que les populations sont numériques et positives. Si plusieurs valeurs sont disponibles, expliquez votre choix et conservez la date de mesure lorsqu’elle est connue.
3. Associez à chaque ville une vignette lisible. Conservez l’URL de téléchargement et le chemin relatif du fichier utilisé. Notez les difficultés rencontrées si elles ont influencé la sélection.

**Résultat attendu** — Un tableau de 25 à 50 villes d’au moins trois pays, chacune associée à une vignette.

## Tâche 2 — Explorer les écarts de population

1. Choisissez les villes ou les ensembles de villes à comparer dans votre collection. Expliquez ce que cette comparaison permet d’observer.
2. Créez une visualisation adaptée et commentez un écart qui vous paraît intéressant. Indiquez l’unité et signalez les différences de date ou de périmètre (commune, agglomération) si elles influencent la comparaison.

**Résultat attendu** — Une visualisation des populations accompagnée d’une interprétation.

## Tâche 3 — Construire la galerie et explorer les ressemblances

1. Extrayez une palette de couleurs dominantes de chaque photo. Expliquez vos choix de préparation des images et de construction des palettes.
2. Proposez un regroupement des photos selon leurs couleurs. Précisez les informations que vous utilisez pour comparer les photos. Essayez deux nombres de groupes et justifiez votre choix en examinant les images regroupées.
3. Choisissez une photo de référence et retrouvez les trois autres photos que votre méthode juge les plus proches. Expliquez comment vous définissez la ressemblance et commentez un rapprochement convaincant ou surprenant.
4. Présentez les groupes dans une galerie qui associe à chaque vignette le nom de la ville, le pays et la palette. Présentez aussi la photo de référence et ses trois voisines, en indiquant leur ordre ou leur score de ressemblance.

**Résultat attendu** — Une galerie organisée par groupes et un exemple de recherche par ressemblance.

## Tâche 4 — Vérifier et rédiger le bilan

- Vérifiez que les villes sont uniques, que les populations sont exploitables, que les chemins pointent vers des vignettes lisibles et que chaque photo a une palette et un groupe. Vérifiez que la photo de référence est exclue des résultats.
- Exportez `data/atlas_villes.csv`. Incluez les informations sur les villes, l’URL de téléchargement, le chemin relatif de la vignette, les couleurs dominantes et le groupe.
- Redémarrez le noyau et vérifiez que l’analyse peut être réexécutée à partir du CSV et des vignettes remis.
- Dans un bilan de 5 à 10 lignes, résumez une observation sur les populations et une observation sur les ressemblances entre photos. Discutez d’une limite de votre démarche qui aide à interpréter l’un de ces résultats.

## Évaluation

| Critère | Pondération |
|---|---:|
| Collecte, nettoyage et traçabilité des données | 25 % |
| Comparaison et visualisation des populations | 20 % |
| Palettes, regroupement, recherche et présentation de la galerie | 30 % |
| Vérifications et reproductibilité | 15 % |
| Interprétation et limites | 10 % |

## Soumission

Remettez une archive `Nom1_Nom2.zip` ou `Nom1_Nom2_Nom3.zip` contenant le notebook du même nom, `data/atlas_villes.csv` et le dossier `images/` avec les vignettes citées dans le CSV. Le bilan fait partie du notebook.
