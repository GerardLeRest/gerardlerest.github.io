---
title: Transmission d'un signal avec paramètre entre deux classes
author: Gérard LE REST
date: 2026-12-31 14:00:00 +0800
categories: [Pyside6, Python, Cours]
tags: [Signal, Slot, QObject, MVC, AvisPP]
---

## Objectif

Transmettre le rang de l'élève depuis le contrôleur de la zone gauche vers la vue de la zone droite basse, en utilisant un signal avec paramètre de type `int`.

## 1. Déclaration du signal dans le contrôleur

Le contrôleur doit hériter de `QObject`. Le signal est déclaré comme attribut de classe, en dehors du constructeur.

```python
from PySide6.QtCore import QObject, Signal

class ControleurZoneGauche(QObject):

    demande_rang = Signal(int)

    def __init__(self, connecteur_bdd, vue_zone_gauche):
        super().__init__()
        # Suite des initialisations
```

## 2. Émission du signal dans le contrôleur

Exemple lors de l'accès à l'élève suivant :

```python
def avancer(self) -> None:
    """Avancer d'un rang"""
    self.vue_zone_gauche.rang = self.modele_zone_gauche.acceder_suivant()

    # Émission du rang
    self.demande_rang.emit(self.vue_zone_gauche.rang)
```

## 3. Réception du signal dans la vue destinataire

Dans la classe `ZoneDroiteBasse`, importer `Slot` :

```python
from PySide6.QtCore import Slot
```

Puis définir la méthode de réception :

```python
@Slot(int)
def recevoir_rang(self, numero):
    self.rang = numero
    print("rang :", self.rang)
```

## 4. Connexion dans la fenêtre principale

Après l'instanciation des vues, récupérer le contrôleur déjà instancié dans la zone gauche, puis connecter le signal au slot.

```python
self.controleur_zone_gauche = self.zone_gauche.controleur_zone_gauche

self.controleur_zone_gauche.demande_rang.connect(
    self.zone_droite_basse.recevoir_rang
)
```

**Attention :** il ne faut pas instancier une deuxième fois le contrôleur. On récupère l'instance existante.

## À retenir

| Instruction | Rôle |
| --- | --- |
| `Signal(int)` | Déclaration d'un signal transportant un entier |
| `emit(valeur)` | Émission de la valeur |
| `@Slot(int)` | Déclaration d'une méthode de réception d'un entier |
| `connect()` | Connexion du signal à la méthode de réception |

La fenêtre principale centralise les connexions entre les différentes zones. Un même signal peut être connecté à plusieurs slots, notamment pour transmettre le rang de l'élève aux deux zones de droite.
