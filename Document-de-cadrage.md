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

**Définition de la pauvreté:** Nous utilisons le taux de pauvreté communal de l'INSEE (Filosofi), c'est-à-dire la part des habitants dont le niveau de vie est inférieur à 60 % du niveau de vie médian de la France métropolitaine. Pour classer les communes, nous combinons un seuil de référence (une commune est dite « à forte pauvreté » si son taux dépasse le taux national, valeur relevée dans Filosofi) et des quintiles du taux de pauvreté, qui montrent le gradient sans le réduire à deux groupes.**

**Trois tâches principales**

1. **Repérer les territoires les plus concernés:** Identifier, pour un département choisi, les communes où la part de diagnostics F et G est la plus élevée (par exemple les dix premières) et les comparer à la moyenne départementale. 
2. **Comparer précarité énergétique et situation socio-économique & climatique :** Déterminer si les communes à forte pauvreté ont une part de F et G plus élevée que les autres, et si la réponse diffère entre communes de climat rude et de climat doux.
3. **Situer et simuler :** Pour une commune choisie, lire la part de diagnostics G, F et E concernés par chaque échéance et la part de ménages locataires, puis la situer par rapport à des communes de profil proche (pauvreté et climat comparables). L'utilisateur teste ensuite un scénario de rénovation en indiquant la part de diagnostics F et G rénovés, afin d'estimer l'effort nécessaire pour atteindre un objectif, par exemple passer sous la moyenne départementale de part F-G.

## 4. Périmètre fonctionnel et visualisations

L'interface sera organisée en cinq vues liées entre elles. Une sélection territoriale effectuée dans une vue devra, dans la mesure du possible, mettre à jour les autres graphiques.

### 4.1 Vue d'ensemble — Tableau de bord national

Indicateurs envisagés :
- nombre de diagnostics retenus dans le périmètre d'analyse ;
- part des diagnostics classés F et G ;
- part des diagnostics classés E, F et G ;
- part des diagnostics classés A et B ;
- nombre de communes disposant des indicateurs nécessaires.

Visualisations :
- cartes KPI ;
- histogramme de répartition des classes DPE A à G ;
- comparaison régionale ou départementale ;
- filtres par région, département et millésime lorsque les données le permettent.

Les valeurs ne seront affichées qu'après contrôle et calcul à partir des fichiers effectivement retenus. Aucun chiffre ne sera prérempli à titre d'exemple comme s'il s'agissait d'un résultat observé.

### 4.2 Cartographie — Où se trouvent les logements énergivores ?

Visualisation principale : carte choroplèthe des communes, colorées selon la part des diagnostics F et G.

Interactions :
- survol : nom de la commune et indicateurs essentiels ;
- clic : sélection persistante et ouverture d'une fiche communale ;
- filtres région et département ;
- choix de l'indicateur cartographié : part F-G, part E-F-G, part A-B ou nombre de diagnostics, si disponible ;
- légende explicite et traitement visuel des données manquantes.

La carte représentera les indicateurs agrégés par commune. Elle ne devra pas laisser croire qu'elle localise précisément chaque logement.

### 4.3 Analyse sociale — Revenus et précarité énergétique

Visualisations :
- nuage de points : taux de pauvreté (axe horizontal) et part F-G (axe vertical) ;
- taille des points : nombre de diagnostics, si l'indicateur est disponible et comparable ;
- couleur : classe de rigueur climatique (doux, moyen, rude), avec filtre par classe ;
- droite de tendance descriptive, avec indication de la méthode utilisée ;
- tableau des communes sélectionnées et possibilité de comparer plusieurs territoires.

Analyses possibles :
- coefficient de corrélation de Pearson ou de Spearman, selon la distribution et les hypothèses ;
- comparaison par quintiles de pauvreté ;
- repérage des communes situées simultanément dans les groupes de revenu faible et de part F-G élevée.

Les résultats devront rappeler que les données sont agrégées à l'échelle communale. Une relation observée entre deux indicateurs communaux ne permet pas de conclure qu'un ménage pauvre occupe nécessairement un logement classé F ou G. C'est une limite liée à l'analyse écologique.

### 4.4 Réglementation — Échéances de location

La vue présentera les échéances nationales applicables aux logements loués à usage de résidence principale, en s'appuyant sur les pages officielles en vigueur au moment de la publication.

Repères à afficher :
- depuis le 1er janvier 2025 : logements classés G ;
- à partir du 1er janvier 2028 : logements classés F ;
- à partir du 1er janvier 2034 : logements classés E.

Visualisations :
- frise chronologique ;
- barres empilées des classes DPE par territoire ;
- indicateur de part des diagnostics E, F et G ;
- comparaison entre communes, départements ou régions.

**Précaution d'interprétation :** la part E-F-G observée dans la base DPE ne représente pas automatiquement le nombre de logements effectivement interdits à la location. Le statut locatif, la validité du diagnostic, les règles applicables et les caractéristiques du logement doivent être pris en compte. Le projet parlera donc de « diagnostics correspondant aux classes visées par les échéances » ou de « parc diagnostiqué potentiellement concerné », et non d'un décompte officiel des logements interdits.

### 4.5 Simulateur « What-if » — Scénarios de rénovation

Le simulateur s'inspirera de l'approche interactive du projet pédagogique Life Habits Changer, présenté dans le support de cours. L'utilisateur pourra choisir une commune ou un territoire agrégé et modifier des hypothèses.

Paramètres :
- part des diagnostics F rénovés ;
- part des diagnostics G rénovés ;
- éventuellement part des diagnostics E rénovés ;
- choix d'une hypothèse de reclassement après rénovation, si cette hypothèse est explicitement définie.

Résultats affichés :
- situation initiale et situation simulée ;
- effectifs théoriques par classe ;
- nouvelle part F-G ;
- différence en points de pourcentage ;
- représentation avant/après.

**Hypothèse minimale du prototype :** lorsqu'un utilisateur indique qu'une fraction des diagnostics F ou G est rénovée, cette fraction est retirée du groupe F-G dans la simulation. Les diagnostics rénovés sont reclassés dans une classe choisie par l'utilisateur (par défaut D) ; l'effectif total de la commune reste inchangé..

Les calculs devront être cohérents avec les effectifs de départ, empêcher les valeurs négatives et afficher les hypothèses appliquées.

## 5. Sources de données choisies
**Périmètre :** France métropolitaine. L'analyse principale porte sur les
communes de 2 000 habitants et plus, seules couvertes par la répartition
complète A à G. Il s'agit des logements existants diagnostiqués depuis le 1er juillet 2021 et 2026.

### 5.1 Données DPE par commune,  répartition A à G (Terralyse, millésime 2026)
**Source principale :** [performance énergétique du parc de logements par commune](https://www.data.gouv.fr/datasets/performance-energetique-du-parc-de-logements-par-commune-dpe-millesime-2026) 
[DPE Logements existants (depuis juillet 2021)](https://data.ademe.fr/datasets/meg-83tjwtg8dyz4vv7h1dqe) 
**API et présentation :** [API DPE logements](https://www.data.gouv.fr/dataservices/api-dpe-logements)

Intérêt : 
- étiquette énergie A à G par commune ;
- classe GES ;
- caractéristiques du logement et du diagnostic ;
- comparaison avec la moyenne départementale ;
- possibilité d'étudier les diagnostics selon les caractéristiques disponibles.

Limites :
- 5 521 communes de 2 000 habitants et plus ;
- Diagnostics réalisés depuis juillet 2021 uniquement, majoritairement lors de ventes ou de locations, donc échantillon
non représentatif du parc ; 
- Paris, Lyon et Marseille comptées par arrondissement.

### 5.2 DPE agrégé, parts F-G et E-F-G (alerte-dpe)
**Source principale :** [DPE des logements en France — Agrégats par commune, département et région 2026](https://www.data.gouv.fr/datasets/diagnostics-de-performance-energetique-dpe-des-logements-en-france-agregats-par-commune-departement-et-region-2026)

Intérêt : près de 35 000 communes (34 910) avec nombre de DPE, part F-G et part E-F-G.

Limites : 
- Pas de distinction entre F et G ; 
- 38 % des communes ont moins de 30 DPE, donc des pourcentages instables ; 

Usage : exploration des petites communes avec seuil minimal de
DPE, et recoupement de cohérence avec 5.1.

### 5.3 Revenus et pauvreté — INSEE Filosofi

**Source :** [Indicateurs sur les revenus et la pauvreté au niveau local en 2023](https://www.insee.fr/fr/statistiques/8984752)

Intérêt : mettre en regard la situation socio-économique des communes et leurs indicateurs DPE.

Limites :
- millésime 2023 décalé par rapport au DPE, non comparable aux millésimes antérieurs;
- certains indicateurs ne sont pas diffusés pour toutes les communes, notamment en raison du secret statistique ;
- la disponibilité des variables dépend de la taille de la population et des règles de diffusion ;

### 5.4 Logement (INSEE, recensement 2023, base des principaux indicateurs)
**Source principale :** (https://www.insee.fr/fr/statistiques/8997194)

Intérêt : part de ménages locataires par commune, pour pondérer l'exposition à l'interdiction de location. 

Limites : 
- Ne croise pas statut d'occupation et étiquette DPE (exposition potentielle) 
- Porte sur les résidences principales.

### 5.5 Météo : degrés-jours unifiés (DJU) calculés à partir de l'API Open-Meteo

**Source principale :** [Indice de rigueur - Degrés-jours unifiés aux niveaux national, régional et départemental (DJU départementaux du SDES)](https://www.statistiques.developpement-durable.gouv.fr/indice-de-rigueur-degres-jours-unifies-aux-niveaux-national-regional-et-departemental)
[Open météo](https://open-meteo.com/)

Intérêt :
- C'est un indicateur de rigueur hivernale propre à chaque commune, calculé dans le script de préparation à partir des températures journalières, en moyenne sur les cinq hivers 2021-22 à 2025-26, soit la même fenêtre que les DPE.

Limites :
- Données de réanalyse, moins fiables en montagne ; seuil de température et saison de chauffe à documenter ; 
- cinq hivers mesurent une rigueur récente, pas un climat.

**Référentiel géographique.** contours géographiques pour les cartes, association des formes géographiques avec les codes INSEE des communes.
[France-geojson](https://github.com/gregoiredavid/france-geojson)
 
### 5.6 Sources réglementaires

- [Service-Public — Diagnostic de performance énergétique](https://www.service-public.fr/particuliers/actualites/A14608)
- [Service-Public — Logement à louer décent](https://www.service-public.fr/particuliers/vosdroits/F35978)

Ces pages seront utilisées pour documenter les échéances et les précautions juridiques. Les règles devront être revérifiées à la date de publication finale.

### 5.7 Stratégie de fusion

La clé de jointure privilégiée sera le **code officiel géographique de la commune (code INSEE)**.

Étapes :
1. Télécharger les données DPE agrégées et noter leur date, leur millésime et leur licence ;
2. Télécharger les indicateurs INSEE et leur documentation ;
3. Récupérer le référentiel géographique correspondant ;
4. Normaliser les codes commune (chaînes de caractères, zéros initiaux conservés) ;
5. Vérifier les doublons, les valeurs manquantes et les communes non appariées ;
6. Appeller l'API météo une fois par commune pour calculer les DJU;
7. Effectuer une jointure contrôlée sur le code INSEE ;
8. Produire un fichier agrégé final documenté pour la visualisation ;
9. Comparer les totaux et proportions avant et après fusion.

### Plan de secours

Si l'API ou les fichiers DPE détaillés sont trop volumineux, instables ou difficiles à traiter dans le temps imparti, le projet utilisera en priorité le fichier DPE déjà agrégé par commune. Si la jointure avec Filosofi 2023 présente trop de valeurs manquantes ou des incompatibilités géographiques, une analyse DPE seule sera conservée pour la carte nationale, tandis que l'analyse sociale sera limitée aux communes correctement appariées. Le périmètre réduit sera indiqué dans l'interface et dans le rapport. Si l'API Open-Meteo est trop lent, on utilisera le DJU départementaux du SDES.

### Limites transversales
Les DPE décrivent des logements diagnostiqués, non l'ensemble du parc ; les millésimes
diffèrent (DPE 2021-2026, Filosofi et recensement 2023, météo 2021 - 2025-26) ; les indicateurs sont agrégés par commune ; les petites communes ont des parts instables.

## 6. Travaux importants et inspirations

### 6.1 Life Habits Changer — Simulation interactive

Lien : https://lifehabitschanger.github.io/

Intérêt :
- interface avec paramètres modifiables ;
- comparaison de profils ;
- graphiques mis à jour en fonction des choix ;
- logique de simulation « what-if ».

Apport pour THERMO-DATA : reprendre le principe d'une interface où l'utilisateur modifie des hypothèses et voit les conséquences sur les indicateurs. Le domaine sera adapté au logement et à la rénovation énergétique.

Amélioration envisagée : relier les paramètres à un territoire sélectionné et afficher clairement les hypothèses, les limites et les valeurs de départ.

### 6.2 Carte Open Data (atlas communal, réutilisation data.gouv)

Lien : https://www.data.gouv.fr/reuses/performance-energetique-des-logements-dpe-commune-par-commune | https://carte-open-data.fr/carte/part-dpe-fg

Intérêt :
- carte interactive des communes ;
-  organisé en thématiques : niveau de vie, taux de pauvreté, passoires (F ou G), consommation médiane, météo 2021-2025, 
- Superposition de deux calques 
- Fiche par commune et partage par lien.

Apport pour THERMO-DATA : s'inspirer de la carte, de la fiche commune et des indicateurs cartographiés.

Amélioration envisagée : dans les calques que nous avons consultés, le DPE est regroupé en « F ou G » et « A, B ou C », sans distinction de G, F et E.

### 6.3 Observatoire DPE (Hello Watt)

Lien : https://hellowatt.fr/renovation/diagnostic-performance-energetique/observatoire

Intérêt :
- Permet de retrouver le DPE d'un logement ; 
- Filtre par étiquette.

Amélioration envisagée : centré sur le logement individuel plutôt que sur la comparaison de territoires.

### 7. Références techniques

- [D3.js](https://github.com/d3/d3) : bibliothèque principale de visualisation.
- [D3-geo](https://github.com/d3/d3-geo) : projections cartographiques et géométries.
- [TopoJSON](https://github.com/topojson/topojson) : représentation compacte des frontières géographiques.
- [France GeoJSON](https://github.com/gregoiredavid/france-geojson) : contours administratifs français.

Ces références techniques sont retenues pour leur utilité dans la conception et le développement des visualisations.

## 8. Approche méthodologique et traitement des données

### 8.1 Préparation

- inspection des fichiers et de leurs dictionnaires ;
- sélection des champs utiles ;
- contrôle des types et formats ;
- suppression ou traitement documenté des diagnostics annulés ou remplacés lorsque le champ le permet ;
- vérification des classes DPE ;
- traitement des valeurs manquantes ;
- agrégation par code commune si nécessaire ;
- contrôle des doublons et de la cohérence des effectifs.

### 8.2 Indicateurs

### 8.2 Indicateurs

Tous les indicateurs sont calculés par commune, sur le périmètre décrit en section 5. Les dénominateurs sont explicités ; une valeur manquante n'est jamais transformée en zéro.

**Indicateurs DPE (source 5.1)**
- **Nombre de diagnostics (N)** : nombre de DPE retenus pour la commune. Il sert de taille de point et de filtre de fiabilité.
- **Part de la classe X** (X de A à G) : nombre de diagnostics de classe X / nombre de diagnostics dont l'étiquette est exploitable × 100.
- **Part F-G** = part F + part G. **Part E-F-G** = part E + part F + part G. **Part A-B** = part A + part B.
- **Part de diagnostics concernés par une échéance** (exposition cumulative) :
  - échéance 2025 : part G ;
  - échéance 2028 : part F-G ;
  - échéance 2034 : part E-F-G.

**Indicateurs de pauvreté (source 5.3)**
- **Taux de pauvreté** : part des habitants dont le niveau de vie est inférieur à 60 % du niveau de vie médian de la France métropolitaine (INSEE, Filosofi 2023).
- **Niveau de vie médian** : indicateur INSEE au niveau communal, en euros.
- **Commune à forte pauvreté** : commune dont le taux de pauvreté dépasse le taux national (valeur relevée dans Filosofi).
- **Quintile de pauvreté** (Q1 à Q5) : rang de la commune dans la distribution du taux de pauvreté sur le périmètre d'analyse (Q5 = taux le plus élevé). Les quintiles sont calculés sur les communes, sans pondération par la population.
- **Communes de profil proche :** communes du même quintile de pauvreté, de la même classe de rigueur climatique et de la même tranche de nombre de diagnostics.

**Indicateur de parc locatif (source 5.4)**
- **Part de ménages locataires** : nombre de résidences principales occupées par des locataires / nombre de résidences principales × 100.

**Indicateur climatique (source 5.5)**
- **DJU moyens de chauffage** : pour chaque jour de la saison de chauffe, écart entre un seuil de température et la température du jour lorsque celle-ci est inférieure au seuil ; somme par hiver, puis moyenne des cinq hivers 2021-22 à 2025-26 (en degrés-jours). Le seuil et la saison suivent la méthode du SDES et sont documentés dans `docs/methodology.md`.
- **Classe de rigueur climatique** : doux, moyen ou rude, selon les terciles des DJU moyens sur le périmètre d'analyse.

**Indicateurs de qualité**
- **Taux d'appariement** de chaque jointure (communes retrouvées / communes du périmètre).
- **Nombre de communes disposant de tous les indicateurs.**
- **Seuil minimal de diagnostics** pour afficher une part : fixé après exploration de la distribution réelle, puis documenté.

### 8.3 Analyse statistique

- statistiques descriptives ;
- distributions et comparaisons par région/département ;
- corrélation de Spearman et/ou Pearson selon les propriétés des données ;
- comparaison par groupes de niveaux de vie ;
- identification de valeurs atypiques à vérifier.

Les résultats seront accompagnés du nombre de communes incluses et de la couverture des données. Les communes sans indicateur INSEE ou avec trop peu de diagnostics ne seront pas silencieusement exclues : leur absence sera documentée.

## 9. Conception technique

### Technologies

- **HTML5 / CSS3** : structure et mise en page ;
- **JavaScript** : interactions et logique applicative ;
- **D3.js v7** : graphiques, échelles, axes, interactions et cartes ;
- **TopoJSON / GeoJSON** : données géographiques ;
- **Python (pandas)** : exploration, nettoyage, agrégation et préparation des données en amont ;
- **Git et GitHub** : versionnement, issues, suivi et documentation ;
- **GitHub Pages** : publication de la démonstration.

Conformément au support de cours, les visualisations seront développées en D3.js v7. Aucun outil de visualisation de substitution tel que Tableau ne sera utilisé pour produire les graphiques du projet.

### Architecture de fichiers envisagée

```text
DataViz-Passoires-Thermiques/
├── index.html
├── README.md
├── css/
│   ├── style.css
│   └── responsive.css
├── js/
│   ├── main.js
│   ├── data-loader.js
│   ├── filters.js
│   ├── map.js
│   ├── overview.js
│   ├── social-analysis.js
│   ├── regulation.js
│   └── simulator.js
├── scripts/
|   ├── prepare_data.py
├── data/
|   ├── raw (non versionné)
│   ├── processed/
│   │   ├── dpe_communes.csv
│   │   ├── filosofi_communes.csv
|   |   ├── recensement_communes.csv
|   |   ├── meteo_dju_communes.csv
│   │   └── dpe_social_joined.csv
│   └── geo/
│       └── communes.geojson
├── notebooks/
│   └── data_preparation.ipynb
├── docs/
│   ├── cadrage.md
│   ├── methodology.md
│   └── sources.md
└── avancement/
    ├── etape-01-cadrage.md
    ├── etape-02-donnees.md
    ├── etape-03-maquettes.md
    └── etape-04-implementation.md
```

Les fichiers volumineux ou soumis à des contraintes de diffusion ne seront pas nécessairement versionnés dans Git. Le dépôt contiendra les scripts de préparation, les dictionnaires, les sources et, si possible, des fichiers agrégés légers nécessaires à la démonstration.

### Principes d'interface

- interface en français ;
- navigation simple entre les cinq vues ;
- palette cohérente avec les classes DPE ;
- légendes et unités toujours visibles ;
- infobulles compréhensibles ;
- filtres synchronisés ;
- affichage des sources et de la date des données ;
- adaptation aux écrans d'ordinateur et de tablette ;
- message explicite lorsqu'une donnée est indisponible.

## 10. Organisation du groupe

### Communication et suivi

- dépôt GitHub comme espace central du code et du suivi ;
- GitHub Issues pour les tâches, anomalies et questions ;
- GitHub Projects pour visualiser l'avancement ;
- échanges rapides via WhatsApp et email ;
- réunions de synchronisation une fois par semaine.

### Répartition des rôles

Les rôles sont indicatifs et chaque membre devra contribuer à la conception et au code des visualisations.

| Rôle | Responsabilités | Principal | Suppléant |
|---|---|---| ---|
| Coordination et documentation | planning, cadrage, suivi, cohérence globale | Aurore Takouezim| Konkobo Ulrich Arthur |
|Design| maquettes, palette, lisibilité, cohérence de l'interface| Konkobo Ulrich Arthur| Aurore Takouezim|
| Données et qualité | script de préparation, jointures, DJU,
contrôles | Aurore Takouezim | |
| Cartographie et D3.js | carte, projections, interactions géographiques | Konkobo Ulrich Arthur | |
| Graphiques et simulateur | graphiques sociaux, réglementation, What-if | Aurore Takouezim| |
| Documentation| wiki, dictionnaire des données, limites, suivi| Aurore Takouezim| |

### Sessions de travail

- session 1 : validation du cadrage et des sources ;
- session 2 : validation des maquettes ;
- session 3 : exploration des données ;
- session 4 : nettoyage et jointure des sources ;
- session 5 : développement et intégration ;
- session 6 : tests, corrections et préparation de la démonstration.

## 11. Esquisses et maquettes finales

Les premières maquettes devront représenter :

1. **Vue générale :** titre, filtres géographiques, indicateurs clés, répartition DPE et comparaison régionale.
2. **Carte :** carte de France, légende, filtres et fiche détaillée d'une commune.
3. **Analyse sociale :** nuage de points revenu médian / part F-G, tendance et tableau comparatif.
4. **Réglementation :** frise chronologique et distribution E-F-G.
5. **Simulation :** panneau de paramètres à droite et graphique comparatif à gauche, dans l'esprit de la capture Life Habits Changer fournie comme référence.

Les maquettes finales seront ajoutées dans ce dépôt ou dans le wiki avec des captures et une courte explication des interactions.

## 12. Risques, limites et précautions

| Risque | Conséquence | Réponse prévue |
|---|---|---|
| DPE non exhaustifs | Représentation partielle du parc | Parler de diagnostics/logements diagnostiqués et afficher la couverture |
| Millésimes différents | Comparaison temporelle imparfaite | Afficher les millésimes et éviter les conclusions temporelles abusives |
| Codes géographiques incompatibles | Échec de jointure | Normaliser et contrôler les codes INSEE |
| Valeurs manquantes INSEE | Échantillon social réduit | Documenter les communes exclues et leurs raisons |
| Volume de données élevé | Application lente | Prétraiter et agréger les données avant publication |
| Interprétation causale abusive | Conclusion trompeuse | Présenter les résultats comme des associations territoriales |
| Simulateur trop ambitieux | Résultats irréalistes | Limiter le prototype à des hypothèses simples et explicites |
| Évolution de la réglementation | Informations obsolètes | Vérifier les sources officielles avant le rendu |

## 13. Livrables attendus

- document de cadrage publié dans le wiki GitHub ;
- cahier d'avancement mis à jour à chaque étape ;
- inventaire des sources et dictionnaire des données ;
- scripts ou notebooks de préparation ;
- jeu de données agrégé et documenté ;
- maquettes des cinq vues ;
- application web interactive développée avec D3.js v7 ;
- démonstration publiée sur GitHub Pages ;
- présentation orale et démonstration du fonctionnement ;
- bilan des limites et pistes d'amélioration.

## 14. Critères de réussite

Le projet sera considéré comme réussi si :

1. les sources et les transformations sont documentées et reproductibles ;
2. la jointure DPE / INSEE est contrôlée et justifiée ;
3. la carte permet d'identifier et de comparer les territoires ;
4. les graphiques répondent clairement aux questions de départ ;
5. les interactions sont cohérentes entre les vues ;
6. le simulateur met à jour ses résultats sans incohérence ;
7. les limites méthodologiques sont visibles ;
8. l'application est accessible en ligne et fonctionne sans outil de visualisation autre que D3.js pour les graphiques.

## 15. Conclusion

THERMO-DATA ambitionne de rendre compréhensible un enjeu complexe en reliant trois dimensions : la performance énergétique des logements diagnostiqués, la situation socio-économique des territoires et les échéances réglementaires. La carte permettra de localiser les disparités, l'analyse statistique d'explorer les associations entre revenus et DPE, et le simulateur de tester des scénarios pédagogiques.

La valeur ajoutée du projet ne résidera pas uniquement dans la quantité de données affichées, mais dans la cohérence des interactions, la transparence des méthodes et la capacité de l'utilisateur à passer d'une vue nationale à une analyse territoriale puis à une simulation.

---

## Références et liens utiles

### Données
- ADEME — DPE logements existants : https://data.ademe.fr/datasets/meg-83tjwtg8dyz4vv7h1dqe
- API DPE logements : https://www.data.gouv.fr/dataservices/api-dpe-logements
- DPE agrégé par commune, millésime 2026 : https://www.data.gouv.fr/datasets/performance-energetique-du-parc-de-logements-par-commune-dpe-millesime-2026
- Agrégats DPE multi-échelles : https://www.data.gouv.fr/datasets/diagnostics-de-performance-energetique-dpe-des-logements-en-france-agregats-par-commune-departement-et-region-2026
- INSEE Filosofi 2023 : https://www.insee.fr/fr/statistiques/8984752
- France GeoJSON : https://github.com/gregoiredavid/france-geojson

### Inspirations
- Life Habits Changer : https://lifehabitschanger.github.io/
- Observatoire du DPE : https://www.data.gouv.fr/reuses/observatoire-du-dpe-par-departement-et-par-commune
- Performance énergétique commune par commune : https://www.data.gouv.fr/reuses/performance-energetique-des-logements-dpe-commune-par-commune
- D3.js : https://github.com/d3/d3
- D3-geo : https://github.com/d3/d3-geo
- TopoJSON : https://github.com/topojson/topojson

### Réglementation
- Service-Public — DPE : https://www.service-public.fr/particuliers/actualites/A14608
- Service-Public — Logement décent : https://www.service-public.fr/particuliers/vosdroits/F35978
- Service Public / Direction de l'information légale et administrative : https://www.service-public.gouv.fr/particuliers/actualites/A17975

