---
title: QPlainTextEdit
author: Gérard LE REST
date: 2026-11-27 02:00:00 +0800
categories: [Pyside6, Python, Cours]
tags: [QPlainTextEdit, texte, fenetre]

---

# Comment ajouter une zone de texte QPlainTextEdit

Le widget QPlainTextEdit permet de saisir et d'afficher du texte
sur plusieurs lignes, sans mise en forme particulière.

## 1 Étapes simples :

Importer QPlainTextEdit  
Créer un objet QPlainTextEdit  
Lui donner un parent (ta fenêtre)  
Définir sa position et ses dimensions  

## 2 Voici un modèle de code :

```python
from PySide6.QtWidgets import QApplication, QWidget, QPlainTextEdit
import sys

class Fenetre(QWidget):

    def __init__(self):
        super().__init__()
        self.initialisation()

    def initialisation(self):
        self.setWindowTitle("Fenêtre avec une zone de texte")
        self.resize(400, 300)

        # Création de la zone de texte
        self.zone_texte = QPlainTextEdit(self)
        self.zone_texte.move(50, 50)
        self.zone_texte.resize(300, 150)

        self.zone_texte.setPlaceholderText("Saisir un texte...")

if __name__ == "__main__":
    app = QApplication(sys.argv)
    fenetre = Fenetre()
    fenetre.show()
    sys.exit(app.exec())
```

## 3 Les principales méthodes

### Insérer ou remplacer le texte

```python
self.zone_texte.setPlainText("Bonjour !")
```

### Récupérer le texte

```python
texte = self.zone_texte.toPlainText()
```

### Ajouter du texte à la suite

```python
self.zone_texte.appendPlainText("Nouvelle ligne")
```

### Effacer le contenu

```python
self.zone_texte.clear()
```

### Afficher un texte indicatif

Ce texte disparaît lorsque l'utilisateur commence sa saisie.

```python
self.zone_texte.setPlaceholderText("Saisir une appréciation...")
```

### Interdire la modification du texte

```python
self.zone_texte.setReadOnly(True)
```

### Autoriser la modification du texte

```python
self.zone_texte.setReadOnly(False)
```

## 4 Détecter une modification du texte

Le signal textChanged est émis lorsque le contenu de la zone
de texte est modifié.

```python
self.zone_texte.textChanged.connect(self.modification)
```

La méthode associée :

```python
def modification(self):
    texte = self.zone_texte.toPlainText()
    print(texte)
```

Attention : le signal textChanged est également émis lorsque
le texte est modifié par le programme avec setPlainText().

## 5 Résumé

| Méthode ou signal    | Fonction                               |
| -------------------- | -------------------------------------- |
| setPlainText()       | Définir le texte                       |
| toPlainText()        | Récupérer le texte                     |
| appendPlainText()    | Ajouter du texte                       |
| clear()              | Effacer le texte                       |
| setPlaceholderText() | Afficher un texte indicatif            |
| setReadOnly()        | Autoriser ou interdire la modification |
| textChanged          | Signaler une modification du texte     |

QPlainTextEdit est particulièrement adapté à la saisie
d'appréciations, de commentaires et de bilans.
