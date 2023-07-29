# Fonctions principales d'un CNN

## 1. Convolution

La fonction de convolution est l'opération fondamentale dans un CNN. Elle consiste à appliquer un filtre (noyau) sur l'entrée afin de calculer une carte d'activation qui met en évidence les caractéristiques importantes dans les données, telles que les bords, les motifs et les textures. Les convolutions peuvent être 1D, 2D ou 3D, en fonction du type de données (par exemple, séquences, images en niveaux de gris ou images RGB) que le CNN traite.

## 2. Activation

Après chaque opération de convolution, une fonction d'activation est appliquée aux activations résultantes. La fonction d'activation introduit de la non-linéarité dans le modèle, ce qui permet au CNN d'apprendre des relations complexes et non linéaires dans les données. La fonction d'activation la plus couramment utilisée est la ReLU (Rectified Linear Unit), qui remplace les valeurs négatives par zéro et conserve les valeurs positives.

## 3. Pooling

Le pooling (ou sous-échantillonnage) est une opération qui réduit la taille spatiale des cartes d'activation tout en préservant les caractéristiques importantes. Le pooling est généralement effectué à l'aide d'une fonction de max-pooling, qui prend la valeur maximale dans une région donnée de la carte d'activation. Le pooling permet de réduire le nombre de paramètres du modèle et d'accélérer le calcul tout en maintenant les caractéristiques essentielles.

## 4. Normalization

La normalisation, telle que la Batch Normalization, est une technique utilisée pour stabiliser et accélérer l'apprentissage du CNN. Elle normalise les activations de chaque couche en centrant et en réduisant les valeurs pour avoir une moyenne proche de zéro et une variance proche de un. Cela permet d'éviter les problèmes de décalage interne et rend l'entraînement plus robuste.

## 5. Fully Connected Layers

Après avoir appliqué plusieurs couches de convolution et de pooling, les données sont généralement aplaties et passées à des couches entièrement connectées (fully connected layers). Ces couches sont similaires aux couches denses dans un réseau de neurones classique et sont utilisées pour apprendre des combinaisons linéaires des caractéristiques extraites par les couches convolutives.

## 6. Loss Function

La fonction de perte (loss function) est utilisée pour mesurer la différence entre les prédictions du CNN et les vraies étiquettes (labels) associées aux données d'entraînement. La fonction de perte définit la tâche spécifique que le CNN doit apprendre, comme la classification d'images, la segmentation sémantique, etc. L'objectif de l'apprentissage est de minimiser la valeur de la fonction de perte.

## 7. Optimizer

L'optimiseur est un algorithme utilisé pour ajuster les poids du CNN en fonction de la fonction de perte. L'objectif est de trouver les poids qui minimisent la fonction de perte et permettent au modèle de mieux généraliser sur de nouvelles données. Des optimiseurs couramment utilisés sont Adam, SGD (Stochastic Gradient Descent), RMSprop, etc.

Ces fonctions principales travaillent ensemble pour former un CNN capable d'apprendre des représentations significatives à partir de données complexes. L'architecture du CNN, c'est-à-dire le nombre et la disposition des couches, ainsi que les hyperparamètres choisis, jouent un rôle essentiel dans les performances du modèle pour une tâche spécifique.
