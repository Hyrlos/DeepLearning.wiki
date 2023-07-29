# Batch Normalization
"Batch Normalization" (normalisation par lot) est une technique de normalisation très utilisée dans les réseaux de neurones profonds, en particulier dans les architectures de type convolutionnelles. Elle a été introduite pour améliorer la stabilité et l'efficacité de l'entraînement des réseaux de neurones en normalisant les activations intermédiaires pendant le processus d'apprentissage.

L'idée fondamentale de la normalisation par lot est de normaliser les activations de chaque couche pour avoir une moyenne proche de zéro et une variance proche de un. Cela est réalisé en calculant les moyennes et les variances des activations sur un lot (un sous-ensemble d'exemples d'entraînement) et en utilisant ces statistiques pour centrer et réduire les activations de chaque exemple du lot.

Voici comment fonctionne "Batch Normalization" :

1. Pendant l'entraînement :
   - Pour chaque couche du réseau, les activations des exemples d'un lot sont calculées.
   - Les moyennes et les variances des activations sont calculées pour le lot.
   - Les activations sont ensuite normalisées en soustrayant la moyenne et en divisant par la racine carrée de la variance du lot.
   - Enfin, les activations normalisées sont mises à l'échelle et décalées (par des paramètres appris) pour permettre au réseau d'apprendre des transformations différentes de la normalisation linéaire.

2. Pendant l'inférence (évaluation) :
   - Pendant l'évaluation ou la prédiction, la normalisation n'est pas effectuée par lot, car il n'y a généralement qu'un seul exemple d'entrée à la fois. À la place, les statistiques utilisées pour la normalisation sont calculées sur l'ensemble de données d'entraînement (ou une estimation en cours d'entraînement).

Les avantages de "Batch Normalization" sont multiples :
- Elle stabilise l'entraînement en réduisant les effets du problème du décalage interne (internal covariate shift), ce qui permet d'utiliser des taux d'apprentissage plus élevés et d'accélérer la convergence.
- Elle permet généralement une meilleure généralisation du modèle et peut réduire le risque de surapprentissage (overfitting).
- Elle rend le modèle moins sensible aux valeurs initiales des poids du réseau, ce qui facilite l'initialisation et l'entraînement.

En résumé, "Batch Normalization" est une technique puissante et couramment utilisée pour normaliser les activations intermédiaires dans les réseaux de neurones pendant l'entraînement. Elle joue un rôle essentiel dans l'amélioration de la stabilité et de la performance des réseaux profonds, en particulier pour les tâches complexes de vision par ordinateur et de traitement du langage naturel.
