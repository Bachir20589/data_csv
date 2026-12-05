# Analyse des prix des logements en Californie

Projet personnel d'analyse de données, réalisé avec Python (Pandas, Seaborn, Matplotlib, scikit-learn).
Données : jeu California Housing (recensement américain de 1990), fourni par scikit-learn.

## Question

Quels facteurs expliquent la valeur médiane des logements par zone de recensement, et dans quelle mesure peut-on la prédire ?

## Données

20 640 zones de recensement et 9 variables : revenu médian, âge des logements, nombre moyen de pièces et de chambres, population, occupation moyenne, latitude, longitude, valeur médiane des logements.
Chaque ligne est une zone et non un logement. Le revenu est exprimé en dizaines de milliers de dollars, la valeur des logements en centaines de milliers de dollars.

## Méthode

1. Audit de qualité : dimensions, valeurs manquantes (0), doublons (0), valeurs extrêmes, valeurs plafonnées.
2. Nettoyage documenté : chaque décision est justifiée par des chiffres dans le notebook.
3. Analyse exploratoire : distributions, matrice de corrélation, carte des prix, tranches de revenu.
4. Modélisation : régression linéaire de référence, puis forêt aléatoire, évaluées par validation croisée.

## Résultats principaux

1. Nettoyage : 108 zones atypiques (0,52 % des données) ont été isolées (occupation moyenne supérieure à 10, plus de 20 pièces ou plus de 5 chambres en moyenne). Une fois exclues des analyses, la corrélation entre occupation moyenne et prix passe de -0,02 à -0,27, et celle entre nombre de pièces et prix de 0,15 à 0,28. Ces zones masquaient deux relations.
2. Facteurs du prix : le revenu médian domine (corrélation de 0,69 avec le prix, 52 % de l'importance dans la forêt aléatoire). La localisation (latitude et longitude) pèse 18 %. Le prix moyen passe de 118 000 dollars pour les 20 % de zones au revenu le plus bas à 335 000 dollars pour les 20 % les plus élevées. Les zones les plus chères forment une bande le long de la côte, autour de la baie de San Francisco et de Los Angeles.
3. Prédiction : le R² est de 0,66 pour la régression linéaire et de 0,81 pour la forêt aléatoire (validation croisée à 5 blocs mélangés). L'erreur quadratique moyenne de la forêt est de 0,51 sur un découpage 80/20, soit environ 51 000 dollars.

## Limites

- Les prix sont plafonnés à 500 000 dollars (992 zones, 4,81 %), de même que les revenus (51 zones) et les âges (1 273 zones). Le modèle ne peut pas prédire au-dessus du plafond et sous-estime probablement les zones les plus chères.
- Le score dépend de la façon de découper les données. Avec 5 blocs consécutifs non mélangés, le R² de la forêt tombe à 0,654 (de 0,52 à 0,743 selon le bloc). Mon hypothèse est que le modèle prédit moins bien des régions qu'il n'a pas vues, mais je ne l'ai pas testée directement.
- Les données datent de 1990 et décrivent des zones, pas des logements. Une corrélation n'est pas une cause. Les variables étant liées entre elles, les coefficients de la régression ne se lisent pas comme des effets isolés.
- Les zones les plus extrêmes (4 000 à 8 700 habitants pour 83 à 1 243 personnes par logement) évoquent des logements collectifs, par exemple des prisons. C'est une hypothèse que je n'ai pas vérifiée.

## Reproduire l'analyse

    pip install pandas seaborn matplotlib scikit-learn jupyter
    jupyter notebook analyse_logements_californie.ipynb

## Figures

![Carte des prix](carte_prix.png)

![Importance des variables](importances.png)
