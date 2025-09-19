# Analyse des performances commerciales d'une entreprise avec Power BI
Ce projet est une idée venant de la chaîne YouTube LeCoinStat. C'est un projet personnel réalisé courant septembre $2025$ ayant pour objectif de consolider mes compétences en Power BI.

## Introduction du sujet
Une entreprise souhaite un tableau de bord interactif pour suivre les performances commerciales en temps réel.

## Contenu du repository
- `Dashboard_performances_commerciales.pbix` : dashboard de $2$ pages

## Données
### Provenance des données
Les données ont été récupérées sur [Kaggle](https://www.kaggle.com/datasets/apoorvaappz/global-super-store-dataset/data) (uniquement le fichier Excel) et sont sous la licence [Database Contents License (DbCL) v1.0](https://opendatacommons.org/licenses/dbcl/1-0/).

- Vous pouvez utiliser et modifier les données pour ce projet.
- Si vous partagez ces données (ou une version modifiée), vous devez indiquer la source et la licence DbCL v1.0.

### Découverte des données
Les données sont des commandes d'un site en ligne vendant différents produits : des meubles, des apparails électroniques, des affaires de bureau, ...

Un total de $51290$ commandes ont été réalisées entre le $1^\text{er}$ janvier $2011$ et le $31$ décembre $2014$.

Pour chaque commande, $24$ variables permettent d'en savoir plus sur les commandes. Nous avons des informations :
- sur les **clients** : nom du client, identifiant du client, type de client ;
- sur le **lieu** : pays, région dans le pays, ville, code postal, région du monde, le marché associé ;
- sur les **commandes** : identifiant de la commande, date de la commande, date de la livraison, catégorie du produit, sous-catégorie du produit, nom du produit, revenu brut et net, quantité, promotion, coût de la livraison.

## Difficultés rencontrées
Aucune difficulté n'a été rencontrée. Seule une variable possède des valeurs manquantes (**Postal Code**) mais nous ne nous sommes pas intéressé à cette information.

## Nettoyage des données
Nous avons dû changer les points en virgule dans les variables quantitatives pour obtenir des données numériques. Nous avons réalisé cette étape dans Excel, avant de charger les données dans Power BI. Cependant, il est possible de faire ceci avec Power Query.

## A quoi sert ce dashboard ?
Ce dashboard a été créé pour le service commercial et/ou la direction générale de l'entreprise. Grâce à ce dashboard, nous avons une vision d'ensemble des ventes de l'entreprise, où elles sont réalisées, quels types de produits sont les plus achetés et à quelle période de l'année.

L'entreprise a la possibilité de choisir de continuer ou d'arrêter de proposer certains produits voire même d'arrêter de vendre à certains pays si le taux de marge nette est trop faible.

## Pourquoi le taux de marge nette ?
Le taux de marge nette est le rapport entre le revenu net de l'entreprise et son chiffre d'affaires. Si ce pourcentage est élevé, cela signifie que l'entreprise génère beaucoup de bénéfices.

## Présentation du dashboard
Ce dashboard contient deux pages :
- Page $1$ : Informations générales sur les ventes
    - KPI sur les revenus et nombre de ventes
    - Revenus bruts et nets dans le temps
    - Pays à surveiller à cause de leur faible taux de marge nette
    - Catégories et pays les plus rentables
    - Possibilité de visualiser une seule année
    - Possibilité de se concentrer sur un seul pays
- Page $2$ : Détails sur une catégorie de produits en particulier
    - Taux de marge nette par sous-catégorie
    - Revenus bruts et nets par pays et par type de client
    - Nombre de produits vendus dans le temps

## Observations générales
Les revenus bruts de l’entreprise augmentent dans le temps et semblent présenter des variations saisonnières. Chaque année, les revenus sont les plus élevés en décembre et les plus faibles en janvier et février.

Parmi les pays présents dans le dataset, les $10$ pays présentant les marges nettes les plus faibles sont les suivants : Turkménistan, Kazakhstan, Yémen, Ouganda, Nigeria, Zimbabwe, Émirats Arabes Unis, Lituanie, Tadjikistan et Turquie.