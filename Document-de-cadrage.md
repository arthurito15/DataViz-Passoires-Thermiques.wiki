# Document de cadrage — THERMO-DATA

## Cartographie et analyse de la précarité énergétique en France

**Projet de DataViz — Master 2, Université Claude Bernard Lyon 1**  
**Version :** 1.0 — décembre 2026  
**Équipe :15 
**Dépôt GitHub :** https://github.com/arthurito15/DataViz-Passoires-Thermiques  
**Démonstrateur de référence :** https://lifehabitschanger.github.io/

---

## 1. Résumé du projet

THERMO-DATA est une application web de visualisation interactive consacrée à la performance énergétique des logements et aux inégalités territoriales en France. Elle vise à explorer la répartition des logements diagnostiqués selon leur étiquette DPE, à mettre ces résultats en regard des indicateurs de revenus et de pauvreté des communes, puis à visualiser les territoires potentiellement les plus exposés aux échéances réglementaires concernant la location des logements énergivores.

L'application combinera une carte interactive, des graphiques comparatifs, des filtres territoriaux et un simulateur « what-if ». Ce dernier permettra à l'utilisateur de modifier des hypothèses de rénovation et d'observer immédiatement leur effet théorique sur la composition du parc diagnostiqué. Le simulateur sera pédagogique : il ne constituera ni une prédiction immobilière, ni une estimation officielle des rénovations nécessaires.

Le projet s'appuiera principalement sur les données ouvertes des diagnostics de performance énergétique (ADEME), les indicateurs territoriaux de revenus et de pauvreté de l'INSEE, les donnees méteo des cinq dernieres années de l'API Open-Metéo  et des référentiels géographiques permettant de représenter les communes. La réalisation des visualisations sera effectuée avec **D3.js v7**, conformément aux consignes du cours.

## 2. Problématique et besoin

Les logements classés F et G au diagnostic de performance énergétique (DPE), dits « passoires thermiques », sont progressivement exclus du marché locatif : les G depuis le 1er janvier 2025, les F à partir de 2028 et les E à partir de 2034 (France métropolitaine). Leur répartition sur le territoire n'est pas uniforme, et il est difficile de savoir si elle recoupe celle des ménages les plus modestes, pour qui les factures de chauffage pèsent davantage dans le budget et qui, lorsqu'ils sont propriétaires, ont le moins de moyens de rénover. Il est donc utile de comprendre où se concentrent les diagnostics les moins performants, et si ces territoires présentent aussi des revenus plus faibles ou des taux de pauvreté plus élevés. Or les données existent, mais elles sont publiées par différents organismes, à des échelles et selon des millésimes qui ne coïncident pas toujours, et les outils qui les affichent le font surtout sous forme de cartes thématiques ou sous accès restreint. THERMO-DATA répond au besoin de réunir ces informations dans une interface ouverte, lisible et interactive, qui permet à un acteur territorial, à un journaliste ou à un citoyen d'explorer les disparités, de comparer des communes et de situer leur exposition au calendrier réglementaire. Nous parlons de précarité énergétique « potentielle » : nos données ne mesurent pas le taux d'effort énergétique des ménages, et une relation observée entre indicateurs communaux ne dit rien sur la situation de chaque ménage (limite de l'analyse écologique).


**Question centrale :**  
1. Où se concentrent les communes dont le parc diagnostiqué compte la plus grande part de logements F et G ?
2. Les communes les plus pauvres ont-elles une part de F et G plus élevée, et cette relation change-t-elle selon la rigueur climatique ?
3. Quelles communes ont la plus grande part de diagnostics concernés par chaque échéance (G, F, E), en tenant compte du poids du parc locatif ? Les données étant agrégées par commune, nous ne désignons pas des logements individuels mais des parts de diagnostics.


## 3. Public cible et tâches proposées

**Public principal**: Les élus locaux et chargés de mission en collectivité, qui doivent situer leur territoire par rapport aux autres pour orienter une politique de rénovation (aides, repérage, communication).
**Public secondaire**: journalistes de données et citoyens
intéressés. Aucune compétence statistique n'est supposée : les notions de classe DPE, de taux de pauvreté et de DJU sont expliquées dans l'interface.

**Trois tâches principales**

1. **Repérer les territoires les plus concernés:** Identifier, pour un département choisi, les communes où la part de diagnostics F et G est la plus élevée (par exemple les dix premières) et les comparer à la moyenne départementale. 
2. **Comparer précarité énergétique et situation socio-économique & climatique :** Déterminer si les communes à forte pauvreté ont une part de F et G plus élevée que les autres, et si la réponse diffère entre communes de climat rude et de climat doux.
3. **Explorer et situer :** Pour une commune choisie, lire la part de diagnostics G, F et E concernés par chaque échéance, la part de ménages locataires, et la situer par rapport à des communes de profil proche (pauvreté et climat comparables).

# 4. Travaux connexes et inspirations

Plusieurs outils existants ont été étudiés afin d'identifier leurs points forts et les possibilités d'amélioration.

### 4.1 GÉODIP – Observatoire national de la précarité énergétique (ONPE)

Lien : [https://geodip.onpe.org](https://geodip.onpe.org)

**Points forts :**

- Analyse de la précarité énergétique à plusieurs échelles territoriales.
- Utilisation de plusieurs indicateurs socio-économiques et énergétiques.
- Outil institutionnel de référence.

**Limites :**

- Inscription nécessaire pour accéder à l'outil.
- Accès gratuit soumis à certaines conditions.

**Inspiration pour THERMO-DATA :** proposer une solution ouverte, accessible sans compte, permettant d'explorer les relations entre pauvreté, performance énergétique et conditions climatiques.

### 4.2 Carte Open Data – Performance énergétique des logements

Lien : [https://www.data.gouv.fr/reuses/performance-energetique-des-logements-dpe-commune-par-commune](https://www.data.gouv.fr/reuses/performance-energetique-des-logements-dpe-commune-par-commune)

**Points forts :**

- Cartographie interactive des communes.
- Superposition de plusieurs indicateurs : revenus, pauvreté, DPE et météo.
- Fiches détaillées par commune.

**Limites :**

- Peu de possibilités d'analyse statistique directe entre les variables.
- Distinction limitée entre les classes énergétiques concernées par les échéances réglementaires.

**Inspiration :** reprendre la lisibilité des cartes, des légendes et des fiches territoriales, tout en proposant des analyses statistiques plus approfondies.

### 4.3 Observatoire DPE – Hello Watt

Lien : [https://hellowatt.fr/renovation/diagnostic-performance-energetique/observatoire](https://hellowatt.fr/renovation/diagnostic-performance-energetique/observatoire)

**Points forts :**

- Consultation libre des informations relatives aux DPE.
- Recherche et filtrage par étiquette énergétique.

**Limites :**

- Approche principalement centrée sur les logements individuels.
- Absence d'analyse approfondie du lien entre revenus et performance énergétique.

### 4.4 Xplorer DPE

Lien : [https://www.data.gouv.fr/reuses/xplorer-dpe](https://www.data.gouv.fr/reuses/xplorer-dpe)

**Points forts :**

- Diversité des représentations graphiques.
- Histogrammes, diagrammes de flux et cartes.
- Exploration des caractéristiques énergétiques des logements.

**Limites :**

- Accès gratuit limité et fonctionnalités soumises à certaines restrictions.

**Enseignement général :** THERMO-DATA ne cherchera pas simplement à reproduire les cartes existantes. Sa valeur ajoutée sera de mesurer et visualiser les relations entre pauvreté, performance énergétique, rigueur climatique et parc locatif, tout en permettant de comparer des communes de profils similaires.

---

# 5. Périmètre fonctionnel et visualisations

L'application sera organisée autour de quatre visualisations principales et d'une vue secondaire de localisation. Les interactions permettront de relier les différentes représentations.

### 5.1 Vue principale – Nuage de points : pauvreté et performance énergétique

**Objectif :** analyser la relation entre le taux de pauvreté communal et la part de logements diagnostiqués F et G.

**Représentation :**

- Axe horizontal : taux de pauvreté.
- Axe vertical : part des diagnostics F et G.
- Taille des points : nombre de diagnostics DPE.
- Couleur : classe de rigueur climatique (DJU).
- Ligne verticale : taux de pauvreté national de référence.

**Interactions :**

- Survol d'un point pour afficher les informations de la commune.
- Sélection d'une commune pour afficher sa fiche détaillée.
- Filtrage par département et quintile de pauvreté.
- Filtrage par classe de rigueur climatique.
- Sélection par rectangle pour comparer plusieurs communes.

Cette visualisation constitue le cœur analytique du projet, car elle permet d'observer les relations entre les variables et d'identifier les territoires atypiques.

### 5.2 Heatmap – Pauvreté et rigueur climatique

**Objectif :** comprendre comment la part des logements F et G varie selon le niveau de pauvreté et les conditions climatiques.

**Représentation :**

- Lignes : cinq quintiles de taux de pauvreté.
- Colonnes : classes de rigueur climatique calculées à partir des DJU.
- Couleur : part moyenne des diagnostics F et G.

**Interactions :**

- Survol pour afficher les valeurs et le nombre de communes.
- Sélection d'une cellule pour identifier les communes concernées.
- Comparaison entre les différents groupes de pauvreté et de climat.

Cette vue complète le nuage de points en facilitant la lecture des tendances générales.

### 5.3 Échéances réglementaires – Exposition potentielle

**Objectif :** identifier les territoires dont les logements diagnostiqués sont concernés par les différentes échéances réglementaires.

Repères à présenter :

- Depuis le 1er janvier 2025 : classe G.
- À partir du 1er janvier 2028 : classe F.
- À partir du 1er janvier 2034 : classe E.

**Représentations :**

- Barres empilées présentant les parts G, F et E.
- Comparaison par département ou quintile de pauvreté.
- Affichage complémentaire de la part des ménages locataires.

Les indicateurs permettront de comparer les territoires et de mieux comprendre leur exposition potentielle aux échéances.

> **Attention :** les données ne permettent pas d'identifier directement les logements effectivement interdits à la location. Le statut locatif n'étant pas croisé avec les étiquettes DPE, les résultats seront présentés comme des indicateurs d'exposition potentielle.

### 5.4 Fiche communale – Profil territorial

**Objectif :** permettre à l'utilisateur d'obtenir une synthèse des caractéristiques d'une commune.

Informations affichées :

- Nom et code INSEE.
- Nombre de diagnostics disponibles.
- Répartition des classes DPE.
- Part des diagnostics F et G.
- Taux de pauvreté et niveau de vie médian.
- Degrés-jours unifiés (DJU).
- Part des ménages locataires.

La fiche présentera également une sélection de communes présentant des profils similaires en matière de pauvreté et de rigueur climatique.

### 5.5 Vue secondaire – Cartographie territoriale

Une carte de France permettra de localiser les communes sélectionnées et de visualiser la distribution territoriale des indicateurs.

Elle pourra notamment afficher :

- La part des diagnostics F et G.
- Les niveaux de pauvreté.
- Les classes de rigueur climatique.

La carte restera secondaire, car une représentation géographique classique peut donner une importance visuelle excessive aux grandes communes rurales, alors que les communes densément peuplées peuvent concentrer davantage de logements.

### 5.6 Extension facultative – Simulateur What-if

Si le temps le permet, un simulateur permettra de tester des scénarios simplifiés de rénovation énergétique.

Exemple : simuler la rénovation de 20 % des diagnostics classés G dans une commune.

L'utilisateur pourra modifier la proportion de logements concernés et observer l'évolution théorique de la part des diagnostics F et G.

Cette simulation sera pédagogique : elle ne prétendra pas prédire la nouvelle classe énergétique réelle des logements après travaux.

---

# 6. Approche méthodologique et conception technique

### 6.1 Préparation et traitement des données

Le traitement sera réalisé principalement avec Python et Pandas.

Les étapes seront les suivantes :

1. Téléchargement et inspection des différentes sources.
2. Sélection des variables nécessaires.
3. Nettoyage et harmonisation des données.
4. Normalisation des codes INSEE.
5. Calcul des DJU à partir des données météorologiques Open-Meteo.
6. Fusion des sources DPE, INSEE, logement et météo.
7. Vérification des doublons, valeurs manquantes et taux d'appariement.
8. Exportation des données finales en CSV ou JSON.

Les communes sans données disponibles resteront identifiées comme telles. Aucune valeur manquante ne sera automatiquement remplacée par zéro.

### 6.2 Indicateurs principaux

| Indicateur           | Définition                                          |
| -------------------- | --------------------------------------------------- |
| Part F-G             | Diagnostics F et G / diagnostics exploitables       |
| Part E-F-G           | Diagnostics E, F et G / diagnostics exploitables    |
| Taux de pauvreté     | Part de la population sous le seuil de pauvreté     |
| Niveau de vie médian | Indicateur communal INSEE                           |
| DJU                  | Indicateur de rigueur hivernale                     |
| Part des locataires  | Ménages locataires parmi les résidences principales |

Les analyses statistiques pourront inclure :

- Corrélation de Pearson ou Spearman.
- Comparaison par quintiles de pauvreté.
- Comparaison selon les classes de rigueur climatique.
- Identification des communes atypiques.

Les résultats seront interprétés comme des relations statistiques entre indicateurs communaux, sans conclusion causale sur la situation individuelle des ménages.

### 6.3 Technologies utilisées

| Technologie        | Utilisation                      |
| ------------------ | -------------------------------- |
| HTML5 / CSS3       | Structure et interface           |
| JavaScript         | Interactions                     |
| D3.js v7           | Visualisations et graphiques     |
| Python / Pandas    | Préparation et traitement        |
| Open-Meteo API     | Données météorologiques          |
| GeoJSON / TopoJSON | Données géographiques            |
| GitHub             | Gestion du code et documentation |
| GitHub Pages       | Publication de l'application     |

Les visualisations seront développées avec D3.js v7, conformément aux exigences du projet.

### 6.4 Organisation du dépôt GitHub

Structure envisagée :

```
DataViz-Passoires-Thermiques/
│
├── index.html
├── README.md
│
├── css/
│   └── style.css
│
├── js/
│   ├── main.js
│   ├── data-loader.js
│   ├── scatterplot.js
│   ├── heatmap.js
│   ├── regulation.js
│   ├── commune.js
│   ├── map.js
│   └── simulator.js
│
├── data/
│   ├── processed/
│   └── geo/
│
├── notebooks/
│   └── data_preparation.ipynb
│
├── docs/
│   ├── cadrage.md
│   ├── methodology.md
│   └── sources.md
│
└── avancement/
    ├── etape-01-cadrage.md
    ├── etape-02-donnees.md
    ├── etape-03-maquettes.md
    └── etape-04-implementation.md
```

Les données volumineuses seront prétraitées afin de limiter le poids des fichiers nécessaires au fonctionnement de l'application.

---

# 7. Organisation du groupe

### 7.1 Communication et suivi

- GitHub : gestion du code et documentation.
- GitHub Issues : répartition des tâches et suivi des problèmes.
- GitHub Projects : suivi de l'avancement.
- WhatsApp ou autre outil à confirmer : échanges rapides.
- Réunion hebdomadaire : synchronisation et validation des avancées.

### 7.2 Répartition des responsabilités

Les responsabilités seront partagées entre les membres. Chaque participant contribuera également à la conception et au développement des visualisations.

| Domaine                   | Responsabilités                              |
| ------------------------- | -------------------------------------------- |
| Coordination              | Organisation, planning et suivi              |
| Préparation des données   | Nettoyage, fusion et calcul des DJU          |
| Développement D3.js       | Nuage de points, heatmap et graphiques       |
| Interface et cartographie | Design, interactions et fiche communale      |
| Documentation             | Sources, méthodologie et cahier d'avancement |

Les noms des responsables principaux et suppléants seront complétés collectivement.

Les contributions de chacun seront suivies dans GitHub.

---

# 8. Esquisses et maquettes

La conception suivra la méthode des cinq Design Sheets, avec des esquisses dessinées à la main puis intégrées au Wiki GitHub.

Les cinq étapes seront :

1. **Brainstorming :** exploration des différentes représentations possibles (carte, nuage de points, heatmap, barres empilées, etc.).
2. **Layouts :** comparaison de plusieurs organisations de l'interface et choix de la disposition finale.
3. **Focus et zoom :** passage de l'analyse nationale à la sélection d'un département puis d'une commune.
4. **Interactions :** définition des filtres, infobulles, sélections et interactions entre les vues.
5. **Détail :** maquette finale annotée avec les légendes, unités, sources et informations complémentaires.

### Maquettes finales attendues

| Vue | Élément principal                       |
| --- | --------------------------------------- |
| A   | Nuage de points pauvreté / part F-G     |
| B   | Heatmap pauvreté / rigueur climatique   |
| C   | Graphiques des échéances réglementaires |
| D   | Fiche communale et communes similaires  |
| E   | Carte secondaire de localisation        |

Le simulateur What-if sera ajouté uniquement si le développement des fonctionnalités principales est suffisamment avancé.

---

# 9. Limites et précautions méthodologiques

| Limite                                      | Mesure prévue                                                |
| ------------------------------------------- | ------------------------------------------------------------ |
| DPE non exhaustifs                          | Préciser que l'analyse porte sur les logements diagnostiqués |
| Millésimes différents                       | Afficher les périodes de référence                           |
| Valeurs INSEE manquantes                    | Documenter les communes non couvertes                        |
| Petits effectifs DPE                        | Définir un seuil minimal et signaler les résultats instables |
| DJU issus de réanalyses                     | Documenter la méthode et les limites d'Open-Meteo            |
| Relation statistique non causale            | Éviter les conclusions individuelles ou causales             |
| Données locatives non croisées avec les DPE | Parler d'exposition potentielle                              |
| Données météo et DPE liées au climat        | Discuter du possible lien mécanique entre les variables      |

Une attention particulière sera accordée à l'interprétation des DJU : ils représentent la rigueur hivernale récente sur cinq saisons et ne doivent pas être confondus avec une mesure complète du climat à long terme.

---

# 10. Livrables et critères de réussite

### 10.1 Livrables

- Document de cadrage publié sur le Wiki GitHub.
- Cahier d'avancement régulièrement mis à jour.
- Scripts de collecte et de préparation des données.
- Jeu de données final documenté.
- Maquettes des visualisations.
- Application interactive développée avec D3.js v7.
- README expliquant l'installation et l'utilisation.
- Démonstration publiée sur GitHub Pages.
- Présentation finale du projet.

### 10.2 Critères de réussite

Le projet sera considéré comme réussi si :

1. Les sources de données sont accessibles et documentées.
2. La fusion des données par code INSEE est fiable et reproductible.
3. Les DJU sont calculés et intégrés correctement.
4. Les visualisations permettent de comparer les communes.
5. Les relations entre pauvreté, DPE et météo sont clairement présentées.
6. Les échéances réglementaires sont correctement expliquées.
7. Les interactions entre les vues fonctionnent.
8. L'application est accessible en ligne et utilisable sans inscription.

---

# 11. Conclusion

THERMO-DATA vise à proposer un outil interactif permettant de mieux comprendre les disparités territoriales liées à la performance énergétique des logements diagnostiqués.

En croisant les données DPE, les indicateurs socio-économiques de l'INSEE, les caractéristiques du parc locatif et les données météorologiques, le projet permettra d'explorer les liens possibles entre pauvreté, rigueur climatique et présence de passoires thermiques.

Sa principale valeur ajoutée sera de dépasser la simple consultation cartographique en proposant une véritable analyse exploratoire : comparaison statistique, identification de communes atypiques, analyse des échéances réglementaires et consultation de profils territoriaux similaires.

L'objectif final est de rendre ces informations accessibles aux collectivités, aux journalistes et aux citoyens, afin de faciliter la compréhension des enjeux territoriaux de la rénovation énergétique.

---

## Références principales

**Données :**

- DPE communal 2026 : [https://www.data.gouv.fr/datasets/performance-energetique-du-parc-de-logements-par-commune-dpe-millesime-2026](https://www.data.gouv.fr/datasets/performance-energetique-du-parc-de-logements-par-commune-dpe-millesime-2026)
- DPE agrégé : [https://www.data.gouv.fr/datasets/diagnostics-de-performance-energetique-dpe-des-logements-en-france-agregats-par-commune-departement-et-region-2026](https://www.data.gouv.fr/datasets/diagnostics-de-performance-energetique-dpe-des-logements-en-france-agregats-par-commune-departement-et-region-2026)
- INSEE Filosofi 2023 : [https://www.insee.fr/fr/statistiques/8984752](https://www.insee.fr/fr/statistiques/8984752)
- INSEE Recensement 2023 : [https://www.insee.fr/fr/statistiques/8997194](https://www.insee.fr/fr/statistiques/8997194)
- Open-Meteo : [https://open-meteo.com](https://open-meteo.com)
- DJU – SDES : [https://www.statistiques.developpement-durable.gouv.fr/indice-de-rigueur-degres-jours-unifies-aux-niveaux-national-regional-et-departemental](https://www.statistiques.developpement-durable.gouv.fr/indice-de-rigueur-degres-jours-unifies-aux-niveaux-national-regional-et-departemental)
- France GeoJSON : [https://github.com/gregoiredavid/france-geojson](https://github.com/gregoiredavid/france-geojson)

**Inspirations :**

- GÉODIP : [https://geodip.onpe.org](https://geodip.onpe.org)
- Carte Open Data : [https://carte-open-data.fr](https://carte-open-data.fr)
- Hello Watt : [https://hellowatt.fr/renovation/diagnostic-performance-energetique/observatoire](https://hellowatt.fr/renovation/diagnostic-performance-energetique/observatoire)
- Xplorer DPE : [https://www.data.gouv.fr/reuses/xplorer-dpe](https://www.data.gouv.fr/reuses/xplorer-dpe)

**Outils techniques :**

- D3.js : [https://github.com/d3/d3](https://github.com/d3/d3)
- D3-geo : [https://github.com/d3/d3-geo](https://github.com/d3/d3-geo)
- TopoJSON : [https://github.com/topojson/topojson](https://github.com/topojson/topojson)

**Dépôt du projet :** [https://github.com/arthurito15/DataViz-Passoires-Thermiques](https://github.com/arthurito15/DataViz-Passoires-Thermiques)

*Document de cadrage – THERMO-DATA – Master 2, Université Claude Bernard Lyon 1 – Décembre 2026.*
