# Étape 3 — Esquisser les données

**Date :** 09/12/2026

Fares a préparé une synthèse des données identifiées, des données souhaitées et des indicateurs que nous pourrions construire. Le périmètre choisi est le marché du travail américain.

![Planche des données réalisée par Fares](esquisses/donnees/sources-fares.png)

## Données identifiées

- [BLS — exposition à l'IA et projections 2025–2035](https://www.bls.gov/emp/publications/ai-exposure-categories.htm) : métier, catégorie d'exposition, effectifs et projections associés. Quatre catégories d'exposition : faible, modérée, haute, très haute.
- [BLS — CPS, tableau 11b](https://www.bls.gov/cps/cpsaat11b.htm) et [archives annuelles](https://www.bls.gov/cps/tables.htm) : effectifs annuels en milliers par profession et tranche d'âge ; période visée 2019–2025. Les tranches publiées en 2025 sont 16–19, 20–24, 25–34, 35–44, 45–54, 55–64 et 65 ans et plus. La table HTML affiche des intitulés, pas directement des codes SOC.
- [Anthropic Economic Index](https://huggingface.co/datasets/Anthropic/EconomicIndex) : usages de l'IA par tâche, dont automatisation et assistance. Les usages de Claude ne représentent pas tous les salariés.
- [LaborIA](https://travail-emploi.gouv.fr/laboria-resultats-de-letude-exploratoire-sur-lintelligence-artificielle-au-travail) : contexte qualitatif sur l'IA au travail en France, non destiné à être fusionné avec les effectifs américains.

## Données souhaitées

Un score continu d'exposition, des tranches d'âge plus fines, des données mensuelles par métier et âge, les secteurs d'activité, les offres destinées aux débutants, des mesures d'usage réel et la répartition des tâches par métier. Ces données ne sont pas toutes confirmées ni librement disponibles.

## Données à construire

- Variation d'emploi entre deux dates : (effectif final / effectif initial − 1) × 100.
- Indice base 100 en 2022 : (effectif à la date / effectif en 2022) × 100.
- Effectifs regroupés par âge, exposition et année, puis calcul des indices à partir des sommes (pas une moyenne non pondérée des indices).
- Part des 20–24 ans dans chaque métier, et comparaison des périodes avant/après 2022.
- Familles de professions à partir de la nomenclature, sans les confondre avec les secteurs d'activité.
- Part des usages d'automatisation parmi les usages classifiés, si les données permettent une agrégation pondérée et documentée.

## Vérifications avant l'implémentation

La jointure entre professions CPS (classification Census) et SOC/BLS n'est pas encore testée. Vérifier la table de correspondance, les changements de classification entre années, les valeurs manquantes, les doublons et la couverture ; éviter de compter à la fois les totaux et leurs sous-catégories. Si les données annuelles sont les seules disponibles, la référence sera l'année 2022 et non novembre 2022. Ne pas extrapoler artificiellement des données mensuelles ou de 2026. Les données simulées ne servent qu'aux maquettes.
