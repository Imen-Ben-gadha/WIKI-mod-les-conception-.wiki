# Design Pattern : Observateur (*Observer*)

> **Référence fondatrice :** *Design Patterns: Elements of Reusable Object-Oriented Software* (1994) — Erich Gamma, Richard Helm, Ralph Johnson et John Vlissides (*Gang of Four*).

---

## Table des matières

1. [Introduction](#introduction)
2. [Problématique](#problématique)
3. [Définition du pattern](#définition-du-pattern)
4. [Contexte d'utilisation](#contexte-dutilisation)
5. [Éléments du design pattern](#éléments-du-design-pattern)
6. [Diagrammes (Classes & Séquence)](#diagrammes-classes--séquence)
7. [Avantages et inconvénients](#avantages-et-inconvénients)
8. [Exemple d'implémentation](#exemple-dimplémentation)

---

## Introduction

Le design pattern **Observateur** (*Observer*) permet d'observer un changement d'état ou un événement survenant sur un objet donné (**Sujet** / *Observable*) afin d'en informer automatiquement un ensemble d'objets intéressés (**Observateurs** / *Observers*).

* **Catégorie :** patron **comportemental** (*Behavioral Pattern* — Chapitre 5 du GoF).
* **Autres noms :** *Dependents* (Dépendants), *Publish-Subscribe* (Publication-Abonnement — bien que le Pub/Sub moderne s'appuie souvent sur un médiateur ou *broker* dédié).

---

## Problématique

Lorsqu'un objet (*observable*) change d'état, plusieurs autres entités peuvent avoir besoin d'être mises au courant ou de réagir (mettre à jour un affichage, recalculer une valeur, enregistrer un log, modifier un score).

### Pourquoi les approches classiques ne suffisent pas ?

* **Vérification manuelle / *polling* :** faire vérifier en boucle par chaque objet si l'état a changé est coûteux en ressources et mal synchronisé.
* **Couplage direct dans le sujet :** appeler explicitement chaque classe dépendante (`ecran.maj()`, `stats.maj()`, etc.) oblige à modifier le sujet dès qu'un nouveau type d'observateur apparaît.
* **Héritage rigide :** tenter d'hériter d'une classe commune pour « tout faire » mélange des responsabilités distinctes et devient vite ingérable dès que les combinaisons de comportements augmentent.

---

## Définition du pattern

L'**Observateur** est un patron de conception comportemental qui met en place un **mécanisme d'abonnement** permettant à un objet de notifier automatiquement d'autres objets lorsqu'un événement ou un changement d'état se produit, sans dépendre de leurs classes concrètes.

### Analogie du monde réel

Imaginez un **journal ou un fil d'actualité** auquel des lecteurs s'abonnent. Dès qu'un nouveau numéro paraît, la rédaction envoie l'information à tous les abonnés actifs. Un lecteur peut s'abonner ou se désabonner à tout moment, et la rédaction n'a pas besoin de connaître le métier ou la vie privée de chaque abonné pour lui faire parvenir l'édition.

---

## Contexte d'utilisation

Ce pattern est adapté dès que **le changement d'un objet doit déclencher des réactions chez un nombre variable d'autres objets**, potentiellement inconnus à l'avance ou susceptibles d'entrer et sortir dynamiquement du système.

### Exemple concret : projet Java (farces et rencontres funèbres)

Dans le cadre du projet Java de M. Nevot, le pattern Observateur s'applique naturellement à la gestion des événements qui impactent la **magie de Noël** selon qui est présent et voit la scène :

* **Farces :** elles doivent être vues par un humanoïde qui n'est pas au travail pour augmenter la magie de Noël, tandis qu'elles font baisser la magie de Noël si elles sont vues par une créature.
* **Rencontres funèbres :** elles peuvent faire baisser la magie de Noël si elles sont vues par d'autres humanoïdes.

Dans cette architecture, **le lieu** (*Location* / espace où se déroule l'action) joue le rôle central de diffuseur : il maintient la liste des **observateurs** (l'ensemble des personnages présents dans ce lieu) et leur communique l'événement afin que chacun évalue si l'action le concerne et mette à jour la magie de Noël en conséquence.

---

## Éléments du design pattern

La structure classique s'articule autour de quatre composants principaux :

### 1. Interfaces / Abstractions

* **`Sujet` (*Subject* / *Observable*) :** définit l'interface publique permettant de gérer les abonnements et d'envoyer les notifications.
  * Méthodes typiques : `attacher(observateur)`, `detacher(observateur)`, `notifier()`.
* **`Observateur` (*Observer*) :** définit l'interface commune que tout objet souhaitant recevoir une notification doit implémenter.
  * Méthode typique : `mettreAJour(...)` / `actualiser(...)`.

### 2. Classes concrètes

* **`SujetConcret` (*ConcreteSubject*) :** implémente `Sujet`, conserve l'état interne et la liste des observateurs inscrits. Lorsqu'un événement ou un changement d'état survient, il appelle `notifier()` pour prévenir chaque observateur.
* **`ObservateurConcret` (*ConcreteObserver*) :** implémente `Observateur` et exécute la logique de réaction lors de la réception d'une notification (ex. : mise à jour de la magie de Noël, rafraîchissement d'un affichage, journalisation).

| Composant | Rôle | Responsabilité clé |
| :--- | :--- | :--- |
| **`Sujet`** | Interface / Classe abstraite | Déclarer l'inscription, le désabonnement et la notification. |
| **`Observateur`** | Interface / Classe abstraite | Exposer la méthode appelée lors d'une notification. |
| **`SujetConcret`** | Classe concrète | Gérer l'état, la collection d'abonnés et déclencher les alertes. |
| **`ObservateurConcret`** | Classe concrète | Réagir à l'événement ou synchroniser son état. |

---

## Diagrammes (Classes & Séquence)

### Diagramme de classes

```mermaid
classDiagram
    class Sujet {
        <<interface>>
        +attacher(Observateur o) void
        +detacher(Observateur o) void
        +notifier() void
    }

    class Observateur {
        <<interface>>
        +actualiser(Evenement e) void
    }

    class Lieu {
        -List~Observateur~ observateurs
        +attacher(Observateur o) void
        +detacher(Observateur o) void
        +notifier() void
        +declencherEvenement(Evenement e) void
    }

    class Personnage {
        -boolean enTravail
        +actualiser(Evenement e) void
    }

    Sujet <|.. Lieu : implémente
    Observateur <|.. Personnage : implémente
    Lieu o-- Observateur : notifie (0..*)
```

### Diagramme de séquence

```mermaid
sequenceDiagram
    autonumber
    actor Acteur as Acteur / Système
    participant L as Lieu (SujetConcret)
    participant P as Personnage (ObservateurConcret)

    Acteur->>L: attacher(P)
    Acteur->>L: declencherEvenement(farce)
    L->>L: notifier()
    L->>P: actualiser(farce)
    P->>P: ajusterMagieNoel()
```

---

## Avantages et inconvénients

### Principaux avantages

* **Faible couplage :** le sujet ne dépend que d'une interface d'observateur ; vous pouvez ajouter ou modifier des observateurs sans toucher au code du sujet.
* **Abonnement et désabonnement dynamiques :** les observateurs peuvent s'enregistrer ou se retirer à l'exécution selon le contexte ou l'état de l'application (ex. : un personnage qui entre ou quitte un lieu).
* **Respect du principe Ouvert/Fermé (*Open/Closed Principle*) :** vous introduisez de nouveaux comportements en créant de nouvelles classes d'observateurs sans modifier le sujet existant.
* **Diffusion automatique :** un seul changement d'état ou événement met à jour plusieurs composants simultanément.

### Principaux inconvénients

* **Ordre de notification synchrone :** les observateurs sont généralement notifiés dans l'ordre d'enregistrement, ce qui peut poser problème si certains dépendent de l'exécution d'autres observateurs.
* **Fuites mémoire potentielles :** si un observateur n'est pas explicitement désabonné alors qu'il n'est plus utilisé, le sujet conserve une référence vers lui et empêche le *garbage collector* de le libérer.
* **Effets de bord et boucles difficiles à tracer :** en cascade, un observateur peut modifier l'état du sujet (ou d'un autre sujet), déclenchant des mises à jour en chaîne ou des boucles infinies complexes à déboguer.
* **Coût de performance ou mises à jour superflues :** si le sujet change très souvent ou notifie tous les observateurs même lorsqu'une donnée précise ne les concerne pas, le traitement peut devenir coûteux.

---

## Exemple d'implémentation

```java
import java.util.ArrayList;
import java.util.List;

interface Observateur {
    void actualiser(String evenement);
}

interface Sujet {
    void attacher(Observateur observateur);
    void detacher(Observateur observateur);
    void notifier();
}

class Lieu implements Sujet {
    private final List<Observateur> observateurs = new ArrayList<>();
    private String dernierEvenement;

    @Override
    public void attacher(Observateur observateur) {
        observateurs.add(observateur);
    }

    @Override
    public void detacher(Observateur observateur) {
        observateurs.remove(observateur);
    }

    public void declencherEvenement(String evenement) {
        this.dernierEvenement = evenement;
        notifier();
    }

    @Override
    public void notifier() {
        for (Observateur observateur : observateurs) {
            observateur.actualiser(dernierEvenement);
        }
    }
}

class Personnage implements Observateur {
    private final String nom;

    public Personnage(String nom) {
        this.nom = nom;
    }

    @Override
    public void actualiser(String evenement) {
        System.out.println(nom + " a observé l'événement : " + evenement);
    }
}
```