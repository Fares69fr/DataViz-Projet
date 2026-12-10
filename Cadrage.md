# L'IA menace-t-elle l'emploi des jeunes ?

**Document de cadrage — Master 2 Data Science, Université Lyon 1 (2026–2027)**  
**Groupe :** Irfat Fejzullahu, Max MBEY, Fares Ferchiche  
**Version :** 10 décembre 2026 — à relire collectivement avant publication.

## 1. Problématique

Depuis l'arrivée de l'IA générative, de nombreux métiers évoluent et les étudiants se posent des questions sur leur avenir professionnel. Nous souhaitons étudier l'évolution de l'emploi aux États-Unis selon le niveau d'exposition des métiers à l'IA, en nous intéressant particulièrement aux jeunes qui entrent sur le marché du travail. Le but de notre projet est de permettre aux étudiants d'identifier les métiers les plus exposés et de comparer leur évolution avec celle d'autres métiers et d'autres tranches d'âge. Nous cherchons à mieux comprendre les changements observés, sans supposer que l'IA est directement responsable d'une baisse d'emploi ni qu'un métier exposé va disparaître.

**Question principale :** Comment pourrait-on aider les étudiants à identifier les métiers les plus menacés par l'IA afin de mieux préparer leur avenir professionnel ? Dans notre analyse, nous distinguerons l'exposition et les variations d'emploi observées d'une menace de disparition, que nos données ne mesurent pas directement.

## 2. Public cible et tâches

Notre public principal est constitué des étudiants et des jeunes diplômés qui souhaitent mieux comprendre l'évolution des métiers pour préparer leur orientation ou leur recherche d'emploi. Les visualisations peuvent aussi intéresser les personnes qui accompagnent les jeunes dans leurs choix professionnels.

| Tâche | Pourquoi ? |
|---|---|
| Comparer l'évolution de l'emploi des jeunes avec celle des autres tranches d'âge, à niveau d'exposition comparable. | Comprendre si les tendances observées sont différentes selon l'âge. |
| Observer l'évolution de l'emploi selon les niveaux d'exposition à l'IA et explorer plusieurs périodes. | Repérer des changements et vérifier s'ils ont commencé avant ou après la diffusion de l'IA générative. |
| Rechercher un métier et comparer l'évolution de son emploi à celle de sa famille et de l'ensemble des professions. | Permettre à l'étudiant de se concentrer sur un métier qui l'intéresse et de contextualiser les résultats. |

Ces tâches décrivent des évolutions d'effectifs ; elles ne mesurent pas directement la difficulté d'embauche, le nombre d'offres juniors ou le risque individuel de chômage.

## 3. Sources de données

| Source | Intérêt | Limites |
|---|---|---|
| [BLS — AI exposure categories and 2025–35 employment projections](https://www.bls.gov/emp/publications/ai-exposure-categories.htm) | Catégories d'exposition par profession et projections d'emploi jusqu'en 2035. Fichier XLSX public. | Quatre catégories relatives, pas un score de disparition. Les projections ne sont pas des observations. |
| [BLS — Current Population Survey, tableau 11b](https://www.bls.gov/cps/cpsaat11b.htm), [archives](https://www.bls.gov/cps/tables.htm) | Effectifs annuels par métier et âge, en milliers. Période visée : 2019–2025. | Données d'enquête et arrondis ; petites cellules parfois fragiles. Tranches d'âge imposées, nomenclature Census à rapprocher du SOC, données mensuelles non confirmées. |
| [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex) | Données sur les tâches associées aux métiers et les usages d'automatisation ou d'assistance. | Échantillon d'usages de Claude, pas représentatif de tous les travailleurs ; correspondances et pondérations à vérifier. Source complémentaire. |

Les deux sources BLS sont prioritaires. Nous envisageons de les rapprocher à l'aide des correspondances entre codes professionnels Census et SOC. Avant toute fusion, nous devons vérifier la compatibilité des années, les agrégations et les métiers effectivement couverts. Les données Anthropic pourraient compléter le contexte si le rapprochement est fiable ; elles ne sont pas indispensables aux trois visualisations choisies.

Nous construirons un indice d'emploi base 100 en 2022, ainsi que des variations en pourcentage. Pour chaque groupe, nous calculerons ces indicateurs à partir des effectifs agrégés, sans additionner les lignes de total et de détail. Nous vérifierons les effectifs nuls ou manquants et documenterons les exclusions. Nous garderons les catégories d'âge et d'exposition des sources plutôt que de découper artificiellement les données.

**Plan de secours :** si les séries mensuelles ne sont pas disponibles, nous utiliserons des séries annuelles, avec 2022 comme année de référence et 2025 comme dernière année actuellement identifiée. Si la jointure détaillée ne fonctionne pas, nous limiterons l'analyse aux familles ou professions dont les correspondances sont vérifiées ; si la couverture est insuffisante, nous présenterons les séries d'emploi par âge et les catégories d'exposition séparément, sans prétendre les croiser. Le filtre secteur pourra être remplacé par un filtre famille de métiers. Les projections éventuelles seront affichées séparément des observations. Aucune valeur fictive ne sera présentée comme une donnée réelle.

## 4. Travaux connexes

### Stanford Digital Economy Lab — Canaries Dashboard

[Consulter le dashboard](https://digitaleconomy.stanford.edu/project/indicators/canaries-dashboard/)

Ce tableau de bord suit l'emploi américain selon l'âge et l'exposition à l'IA à partir de données de paie ADP. Il est intéressant pour notre projet car il met en relation nos trois dimensions principales : le temps, l'âge et l'exposition. Nous souhaitons faciliter la comparaison entre plusieurs tranches d'âge en affichant des graphiques côte à côte, utiliser une palette ordonnée et ajouter des informations sur les effectifs lorsqu'elles sont disponibles. Les données de paie individuelles ne sont pas présumées accessibles à notre groupe.

### LaborIA — Étude exploratoire sur l'intelligence artificielle au travail (2024)

[Consulter les résultats](https://travail-emploi.gouv.fr/laboria-resultats-de-letude-exploratoire-sur-lintelligence-artificielle-au-travail)

Cette étude française aide à comprendre comment l'IA transforme le travail et les compétences. Elle nous rappelle qu'une exposition à l'IA peut aussi correspondre à une assistance des salariés et pas uniquement à un remplacement. Nous aimerions compléter cette approche qualitative par une exploration chiffrée des tendances de l'emploi. Le contexte français de LaborIA ne doit pas être confondu avec les données américaines de notre projet.

### Acemoglu, Autor, Hazell et Restrepo — Artificial Intelligence and Jobs: Evidence from Online Vacancies (2022)

[Consulter l'article](https://www.journals.uchicago.edu/doi/full/10.1086/718327) — [version de travail NBER](https://www.nber.org/papers/w28257)

Les auteurs étudient les offres d'emploi américaines et les changements associés à l'adoption de l'IA. Ce travail nous intéresse notamment pour distinguer l'évolution des recrutements et celle des effectifs en emploi. Nous souhaitons apporter une lecture interactive centrée sur les jeunes et sur la comparaison des métiers, mais nous ne pourrons pas reproduire l'analyse des offres sans données adaptées. Notre approche reste descriptive et porte principalement sur la période de diffusion de l'IA générative.

Jean Tirole a aussi été évoqué comme piste de lecture économique ; aucune référence précise n'a encore été sélectionnée pour cette version du cadrage.

## 5. Organisation et choix techniques

Nous communiquons notamment sur Discord et utilisons GitHub pour centraliser les fichiers, les esquisses et le code. Nous avons travaillé à trois sur les questions, réalisé dix esquisses, puis huit variantes chacun. Nous avons retenu une variante par membre pour le raffinement.

Pour les esquisses, Irfat et Max ont utilisé Excalidraw, tandis que Fares a réalisé ses dessins à la main sur papier. Nous avons ensuite regroupé les captures et les photos dans le cahier d'avancement.

| Membre | Contribution de conception | Rôle proposé pour la suite, à confirmer |
|---|---|---|
| Irfat Fejzullahu | Small Multiples par âge, trace de la démarche | Conception et développement de la comparaison par âge, documentation |
| Max MBEY | Courbes d'emploi avec repères temporels | Développement du graphique temporel et des interactions |
| Fares Ferchiche | Recherche de données, GitHub, maquette par métier | Prétraitement, jointures et développement de la recherche métier |

Les rôles ne sont pas exclusifs : chacun doit contribuer à la conception, au code et à la relecture. Nous proposons de faire les points de travail suivants hors cours, à valider ensemble : avant le 16/12, récupération et audit des données ; avant le 06/01, première implémentation des trois vues ; avant le 13/01, intégration, tests et préparation de la soutenance. Les créneaux précis n'ont pas encore été confirmés.

Nous prévoyons d'utiliser Python/pandas pour le prétraitement, HTML/CSS/JavaScript et D3.js pour les visualisations interactives, et GitHub Pages pour la mise en ligne. Nous souhaitons partager les données agrégées sous forme de CSV ou JSON documentés. Les filtres seront harmonisés entre les vues selon la disponibilité des variables.

## 6. Esquisses finales

Les trois maquettes suivantes sont les versions raffinées réalisées par le groupe. Elles utilisent des valeurs fictives pour illustrer le fonctionnement attendu. Leur nombre de catégories, leurs tranches d'âge et leur précision temporelle ne sont pas des engagements de disponibilité des données.

### Irfat — Évolution de l'emploi selon l'âge et l'exposition à l'IA

![Maquette small multiples](avancement/esquisses/raffinement/irfat.png)

Les graphiques côte à côte permettront de comparer les tranches d'âge grâce à des axes communs. Un dégradé ordonné représente les niveaux d'exposition. L'infobulle donnera l'indice, la date et l'évolution depuis la référence. Les filtres de période et de famille de métiers restent conditionnés par les données.

### Max — Évolution de l'emploi avec repères temporels

![Maquette temporelle](avancement/esquisses/raffinement/max.png)

Les courbes montrent les évolutions par exposition. L'utilisateur pourra sélectionner des catégories, survoler une courbe et zoomer sur une période. Les repères comme ChatGPT ou GPT-4 aideront à contextualiser les dates, sans établir de causalité. Les filtres d'âge et de famille seront proposés si les données sont compatibles.

### Fares — Et ton métier ?

![Maquette métier](avancement/esquisses/raffinement/fares.png)

Une recherche par métier permet de comparer son indice d'emploi avec celui de sa famille professionnelle et de l'ensemble des métiers. Une fiche affiche des informations sur l'effectif et l'exposition. Les comparaisons utiliseront une même base temporelle et un périmètre clairement défini.

**Choix communs pour la suite :** palette ordonnée, mêmes catégories d'exposition, période et référence cohérentes. Si le BLS est notre source principale, utiliser quatre niveaux d'exposition, ses tranches d'âge et des séries annuelles ; les données réelles détermineront les axes définitifs. Nous veillerons à rendre les courbes lisibles, notamment par un contraste suffisant et une légende explicite.

Le détail de notre démarche est disponible dans le [cahier d'avancement](avancement/README.md).
