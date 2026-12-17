<!--
MODE D'EMPLOI DU MODÈLE : supprimez ce bloc quand votre README est rempli.

1. Sur la page GitHub du modèle, cliquez sur « Use this template » puis « Create a new repository ».
   Nom : stats-exploratoires-nom1-nom2 (vos deux noms de famille ; un seul si vous êtes seul).
   Visibilité : Public. Une seule personne de l'équipe crée le dépôt.
2. En équipe : Settings > Collaborators > Add people, et invitez votre binôme. Chacun fait des commits.
3. Envoyez le lien du dépôt par le formulaire du cours, avec vos noms, votre jeu et vos questions.
4. Récupérez le dépôt sur votre ordinateur (git clone, GitHub Desktop, ou « Code > Download ZIP »),
   installez les bibliothèques (pip install -r requirements.txt) et ouvrez notebooks/analyse.ipynb.
   Sur Google Colab : ouvrez le notebook depuis GitHub, puis exécutez dans une première cellule
   !git clone <lien de votre dépôt> et %cd <nom du dépôt>/notebooks ; supprimez cette cellule à la fin.
5. Un commit à la fin de chaque partie. Remplissez ce README à la fin du jour 2.
   Les figures à montrer ici s'enregistrent dans figures/ avec sauver_figure(fig, "nom") dans le notebook.
-->

# Analyse exploratoire des aéroports du monde

**Équipe :** Naisia Florida NDJAEPIMBI AMVOULA · Statistiques exploratoires · *17 décembre 2026*

**Jeu de données :** *aeroports* ([fiche](catalogue/nom_du_jeu/FICHE.md))

## Question

*Ce projet vise à analyser la répartition des terrains d'aviation dans le monde. Il cherche notamment à savoir si l'altitude varie selon les continents et si la présence de vols réguliers dépend du continent.*

## Jeu de données

*Les données proviennent d'OurAirports, une base collaborative en accès libre. Chaque ligne représente un terrain d'aviation (aéroport, héliport ou hydrobase). Le fichier contient 72 750 lignes et 14 colonnes. Les données présentent des valeurs manquantes, notamment pour l'altitude et les caractéristiques des pistes.*

Licence : domaine public.

## Reproduire l'analyse

```bash
git clone https://github.com/<pseudo>/stats-exploratoires-nom1-nom2.git
cd stats-exploratoires-nom1-nom2
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*.

## Résultats clés

*3 résultats, chacun avec son chiffre. Une figure, suivie d'une phrase de lecture.*

1. Altitude selon les continents : le test de Kruskal-Wallis indique une différence statistiquement significative entre les continents (H = 3440,173 ; p < 0,001).
2. Vols réguliers selon les continents : le test du khi-deux montre une association statistiquement significative, mais faible (χ² = 1203,61 ; V de Cramér = 0,129).
3. Altitude et longueur des pistes : la corrélation est presque nulle (Pearson = 0,056 ; Spearman = 0,015).

![Titre de la figure](figures/nom_de_la_figure.png)

*Lecture de la figure.*

## Limites

- Certaines variables comportent des valeurs manquantes, ce qui réduit le nombre d'observations utilisées selon les analyses.
- Les continents sont représentés de manière inégale, notamment l'Antarctique.
- Les associations statistiques ne prouvent pas de lien de causalité.

## Répartition du travail

*En équipe : qui a fait quoi (parties du notebook, README, relecture). Chacun doit pouvoir expliquer tout le notebook.*

## Usage de l'IA

*ChatGPT a été utilisé pour comprendre les notions statistiques, corriger certaines erreurs de code *
## Sources

- Données : *OurAirports, ourairports-data, extraction du 15 décembre 2026. *
- Licence : *domaine public.*
