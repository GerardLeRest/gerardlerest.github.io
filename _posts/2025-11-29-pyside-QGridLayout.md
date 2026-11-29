---
title: QGridLayout
author: Gérard LE REST
date: 2026-11-29 02:00:00 +0800
categories: [Pyside6, Python, Cours]
tags: [QGridLayout, layout, grille]

---

# Comment utiliser QGridLayout

Le QGridLayout permet de disposer des widgets dans une grille
composée de lignes et de colonnes.

## 1 Étapes simples :

Importer QGridLayout  
Créer un objet QGridLayout  
Créer les widgets  
Ajouter les widgets dans la grille  
Associer le layout à la fenêtre  

## 2 Voici un modèle de code :

```python
from PySide6.QtWidgets import QApplication, QWidget, QPushButton, QGridLayout
import sys

class Fenetre(QWidget):

    def __init__(self):
        super().__init__()
        self.initialisation()

    def initialisation(self):
        self.setWindowTitle("Fenêtre avec une grille")
        self.resize(400, 300)

        # Création du layout
        self.grille = QGridLayout()

        # Création des boutons
        self.bp1 = QPushButton("Bouton 1")
        self.bp2 = QPushButton("Bouton 2")
        self.bp3 = QPushButton("Bouton 3")
        self.bp4 = QPushButton("Bouton 4")

        # Ajout des boutons dans la grille
        self.grille.addWidget(self.bp1, 0, 0)
        self.grille.addWidget(self.bp2, 0, 1)
        self.grille.addWidget(self.bp3, 1, 0)
        self.grille.addWidget(self.bp4, 1, 1)

        # Association du layout à la fenêtre
        self.setLayout(self.grille)

if __name__ == "__main__":
    app = QApplication(sys.argv)
    fenetre = Fenetre()
    fenetre.show()
    sys.exit(app.exec())
```

## 3 Organisation de la grille

```text
             Colonne 0     Colonne 1
           ┌─────────────┬─────────────┐
Ligne 0    │  Bouton 1   │  Bouton 2   │
           ├─────────────┼─────────────┤
Ligne 1    │  Bouton 3   │  Bouton 4   │
           └─────────────┴─────────────┘
```

La numérotation des lignes et des colonnes commence à 0.

## 4 Les principales méthodes

### Ajouter un widget

```python
self.grille.addWidget(widget, ligne, colonne)
```

### Ajouter un widget sur plusieurs lignes ou colonnes

```python
self.grille.addWidget(widget, ligne, colonne,
                      nombre_lignes, nombre_colonnes)
```

Par exemple, ajouter un bouton sur la troisième ligne
en occupant deux colonnes :

```python
self.bp5 = QPushButton("Bouton 5")
self.grille.addWidget(self.bp5, 2, 0, 1, 2)
```

```text
┌─────────────┬─────────────┐
│  Bouton 1   │  Bouton 2   │
├─────────────┼─────────────┤
│  Bouton 3   │  Bouton 4   │
├─────────────┴─────────────┤
│         Bouton 5          │
└───────────────────────────┘
```

### Ajouter un layout dans la grille

```python
self.grille.addLayout(layout, ligne, colonne)
```

### Définir les espacements entre les widgets

```python
self.grille.setSpacing(5)
```

### Définir l'espacement horizontal

```python
self.grille.setHorizontalSpacing(5)
```

### Définir l'espacement vertical

```python
self.grille.setVerticalSpacing(10)
```

### Définir les marges extérieures

```python
self.grille.setContentsMargins(0, 0, 0, 0)
```

Les quatre paramètres correspondent aux marges
gauche, haute, droite et basse.

### Définir la largeur minimale d'une colonne

```python
self.grille.setColumnMinimumWidth(0, 100)
```

### Définir la hauteur minimale d'une ligne

```python
self.grille.setRowMinimumHeight(0, 50)
```

### Définir les facteurs d'étirement des colonnes

```python
self.grille.setColumnStretch(0, 1)
self.grille.setColumnStretch(1, 2)
```

La deuxième colonne possède un facteur d'étirement
deux fois supérieur à celui de la première.

### Définir les facteurs d'étirement des lignes

```python
self.grille.setRowStretch(0, 1)
self.grille.setRowStretch(1, 2)
```

### Aligner un widget dans une cellule

Importer Qt :

```python
from PySide6.QtCore import Qt
```

Centrer un widget dans une cellule :

```python
self.grille.addWidget(self.bp1, 0, 0,
                      alignment=Qt.AlignmentFlag.AlignCenter)
```

### Récupérer le nombre de lignes

```python
nombre_lignes = self.grille.rowCount()
```

### Récupérer le nombre de colonnes

```python
nombre_colonnes = self.grille.columnCount()
```

## 5 Résumé

| Méthode                 | Fonction                                  |
| ----------------------- | ----------------------------------------- |
| addWidget()             | Ajouter un widget                         |
| addLayout()             | Ajouter un layout                         |
| setSpacing()            | Définir les espacements                   |
| setHorizontalSpacing()  | Définir l'espacement horizontal           |
| setVerticalSpacing()    | Définir l'espacement vertical             |
| setContentsMargins()    | Définir les marges extérieures            |
| setColumnMinimumWidth() | Définir la largeur minimale d'une colonne |
| setRowMinimumHeight()   | Définir la hauteur minimale d'une ligne   |
| setColumnStretch()      | Définir l'étirement d'une colonne         |
| setRowStretch()         | Définir l'étirement d'une ligne           |
| rowCount()              | Récupérer le nombre de lignes             |
| columnCount()           | Récupérer le nombre de colonnes           |

QGridLayout est particulièrement adapté à la réalisation
de formulaires, de tableaux de commandes et d'interfaces
comportant plusieurs widgets alignés horizontalement
et verticalement.
