---
title: "Signal sans paramètre"
author: Gérard LE REST
date: 2026-12-30 12:30:00 +0100
categories: [Python, PySide6]
tags: [mvc, signaux, slots, avispp]
---

**Fiche pratique — PySide6 / Python**

## 1. Objectif

Lorsque l'utilisateur clique sur le bouton « Précédent », reculer d'un élève et actualiser la vue. La vue émet une demande **sans transmettre de valeur**.

```text
Bouton → Signal() → Contrôleur → Modèle
                        ↑         │
                        └── rang ─┘
                        │
                        ↓
                       Vue (actualisation)
```

## 2. La vue : ZoneGauche

Déclarer le signal au niveau de la classe :

```python
class ZoneGauche(QWidget):

    demande_reculer = Signal()
```

Dans son constructeur, après avoir défini `self.conn`, instancier le contrôleur :

```python
self.controleur_zone_gauche = ControleurZoneGauche(self.conn, self)
```

- `self.conn` : connexion à la base de données.
- `self` : référence à l'instance de la vue.

Lors de la création du bouton :

```python
bouton_reculer.clicked.connect(self.demande_reculer.emit)
```

Le clic déclenche le signal personnalisé, sans transmettre de rang.

## 3. Le contrôleur : ControleurZoneGauche

Dans le constructeur, conserver la référence à la vue et connecter son signal au slot (le modèle est supposé déjà instancié) :

```python
self.vue_zone_gauche = vue_zone_gauche
vue_zone_gauche.demande_reculer.connect(self.reculer)
```

### Le slot : récupérer la valeur retournée

```python
@Slot()
def reculer(self) -> None:
    self.vue_zone_gauche.rang = self.modele_zone_gauche.acceder_precedent()
    self.vue_zone_gauche.mise_a_jour_globale()
```

Le contrôleur récupère le nouveau rang retourné par le modèle, puis actualise la vue.

## 4. Le modèle : ModeleZoneGauche

### Modifier et retourner le rang

```python
def acceder_precedent(self) -> int:
    """Accéder à l'élève précédent."""
    if self.rang > 0:
        self.rang -= 4
    return self.rang
```

Le pas de 4 reprend l'exemple d'AvisPP. Il suppose que les rangs valides progressent de quatre en quatre (0, 4, 8, 12...). Si chaque élève correspond à un élément de la liste, le pas doit être de 1.

## 5. La valeur de retour

`return self.rang` transmet le nouveau rang au contrôleur, qui l'affecte à la vue.

`-> int` indique le type de la valeur retournée.

## 6. La mise à jour de la vue

Après avoir récupéré le nouveau rang, le contrôleur appelle la méthode de mise à jour de la vue :

```python
self.vue_zone_gauche.mise_a_jour_globale()
```

Cette méthode, définie dans la classe `ZoneGauche`, actualise l'affichage en fonction du nouveau rang de l'élève.

## 7. À retenir

- **Vue** : émet la demande et affiche les données.
- **Contrôleur** : reçoit le signal, appelle le modèle, actualise la vue.
- **Modèle** : gère le rang et les règles de navigation.
- **Injection de dépendances** : transmet au contrôleur les références nécessaires (connexion, vue).
- **Signal sans paramètre** : exprime une demande d'action.
- **Valeur de retour** : transmet le résultat du traitement au code qui a appelé la méthode. Ce n'est pas une valeur émise par le signal.

Ces extraits reprennent le fonctionnement étudié dans AvisPP. Ils constituent une fiche de référence, non un programme autonome.
