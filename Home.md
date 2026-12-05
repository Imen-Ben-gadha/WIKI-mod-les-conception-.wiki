<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🛠️ WIKI DESIGN PATTERN</h1>
<h2>Présentation</h2>
<p>Les modèles de conception (design patterns) jouent un rôle essentiel dans le développement logiciel. Ils offrent des solutions éprouvées, flexibles et réutilisables pour résoudre des problèmes récurrents de conception. Ce wiki présente deux modèles de conception : le <strong>Décorateur</strong> (patron structurel) et l'<strong>Observateur</strong> (patron comportemental).</p>
<hr>
<h2>👥 Membres du groupe</h2>

Membre | Rôle
-- | --
Ben Gadha Imen | Gestionnaire de temps
El Mestari Aymen | Animateur
Barthelemy Gaël | Secrétaire
Serra Thomas | Scribe
Badjoudj Hana | Membre
Zeabaez Brandon | Membre
Keokham Rayan | Membre

---

## 📐 Structure des wikis
 
Chaque wiki doit suivre le plan suivant :
 

## 1. Introduction
Présenter le pattern (type structurel, alias : *Decorator* / *Wrapper*), son idée générale en 3-4 phrases, et citer le GoF.

## 2. Problématique
Poser un problème concret (ex : notifications email → ajouter SMS, Slack…). Montrer que l'héritage crée une explosion de sous-classes. Ne pas donner la solution ici.

## 3. Définition du pattern
Définition formelle + une analogie du monde réel (ex : couches de vêtements). Citer la source.

## 4. Contexte d'utilisation
Quand utiliser le Décorateur : ajout de comportements au runtime, héritage impossible, principe ouvert/fermé. Donner 1-2 exemples concrets (Java I/O, notifications…).

## 5. Avantages / Inconvénients
Tableau ou deux listes. Avantages : flexibilité, pas d'explosion de classes, principes SOLID. Inconvénients : lisibilité, ordre des décorateurs, config complexe.

## 6. Structure du pattern
Diagramme UML + décrire les 4 composants : Component (interface), ConcreteComponent, BaseDecorator (abstrait), ConcreteDecorator(s). Montrer le lien de composition.

## 7. Principe de fonctionnement
Expliquer étape par étape : objet de base → wrappé par un décorateur → empilable. Schéma type poupées russes. Pas de code ici.

## 8. Cas d'utilisations courants
3-5 exemples concrets : Java I/O Streams, notifications, GUI, compression/chiffrement, logging. 1-2 phrases par cas, pas de code.

## 9. Implémentation en Java
Code Java complet et commenté illustrant le pattern (exigence du PDF). Montrer les 4 composants + un Main avec empilement. Afficher le résultat attendu en console.

## 10. Conclusion
Résumé en 4-5 phrases : apports, quand l'utiliser, limites, lien avec d'autres patterns (Composite, Proxy).

## 11. Sources
Citer systématiquement (exigence du PDF) : GoF (1994), Freeman (2004), Refactoring Guru, + autres.



<hr>
<h2>📚 Les wikis</h2>
<ul>
<li><a href="https://github.com/Imen-Ben-gadha/WIKI-mod-les-conception-/wiki/Décorateur">🎁 Décorateur (Decorator)</a></li>
<li><a href="https://fr.wikipedia.org/wiki/Observateur_%28patron_de_conception%29">👁️ Observateur (Observer)</a></li>
</ul>
<hr>
<h2>📖 Sources</h2>
<ul>
<li><a href="https://refactoring.guru/design-patterns/decorator">Refactoring Guru - Decorator</a></li>
<li><a href="https://refactoring.guru/design-patterns/observer">Refactoring Guru - Observer</a></li>
<li><a href="https://cs108.epfl.ch/archive/26/c/PAT2/PAT2-notes.pdf">Archive - Observateur</a></li>
</ul></body></html><!--EndFragment-->
</body>

Voici les liens vers les différentes parties de notre Wiki :

[1. Décorateur (Decorator) — Modèle structurel](Décorateur)

[2. Observateur (Observer) — Modèle comportemental](Observateur)

[3. Sources et références](Sources)


