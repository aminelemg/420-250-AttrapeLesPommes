# Conception : Amine

Jeu : Attrape les pommes

Membre : Mohammed Amine Lemgandez

BF dont je suis responsable : BF-01, BF-02, BF-03, BF-04, BF-05, BF-06, BF-07 et BF-08.

Sources : [diagramme initial du TP06-07-08](../uml/UML_Classes.vsdx), [PDF](../uml/UML_Classes.pdf) et cahier des charges.

## 1. Matrice CRUD de mes données

Les deux premières données existent dans le diagramme initial. J'ajoute un BF proposé : conserver le meilleur score après fermeture, le charger au démarrage et l'afficher. Aucune sauvegarde n'était prévue.

| Donnée | Persistante? | C : Créer | R : Lire | U : Modifier | D : Supprimer |
|---|---|---|---|---|---|
| Score de la partie (`score`) | Non | BF-05 : `GestionPartie` crée le compteur à 0 au début d'une partie. | BF-05 : `GestionPartie.AfficherCompteur()`; BF-07 : `GestionPartie.VerifierVictoire()`. | BF-05 : `GestionPartie.AjouterPoint()` ajoute 1 après une capture. | - : aucune suppression prévue : une nouvelle partie repart à 0. |
| Pommes ratées (`pommesRatees`) | Non | BF-08 : `GestionPartie` crée le compteur à 0. | BF-08 : `GestionPartie.VerifierDefaite()` vérifie le seuil de 3. | BF-08 : `GestionPartie.AjouterPommeRatee()` ajoute 1 lorsqu'une pomme touche le sol. | - : aucune suppression prévue : une nouvelle partie repart à 0. |
| Meilleur score (donnée proposée) | Oui | BF proposé : `GestionnaireSauvegarde` (classe proposée) crée la sauvegarde à la première fin de partie avec `SauvegarderMeilleurScore(score: int)`, même pour 0. | BF proposé : `GestionnaireSauvegarde` (classe proposée) fournit `ChargerMeilleurScore(): int` au démarrage; `AffichagePartie` (classe proposée) consulte ensuite `GestionPartie.ObtenirMeilleurScore()`. | BF proposé : `GestionnaireSauvegarde` (classe proposée) enregistre le maximum transmis par `GestionPartie` à chaque fin de partie. | - : aucune suppression prévue : le record reste enregistré entre les parties. |

Sans sauvegarde, `ChargerMeilleurScore()` retourne 0. `GestionPartie` transmet ensuite le maximum entre score courant et record. Le record ne diminue pas.

## 2. Mes classes et leur couche

Les quatre premières classes existent. Les autres sont proposées.

| Classe | Couche | Rôle en une phrase |
|---|---|---|
| `PanierController` | Logique | Déplace le panier, attrape les pommes et joue les effets du ramassage. |
| `GestionPartie` | Logique | Gère le score, la victoire et la défaite, et affiche le compteur. |
| `GestionPommes` | Logique | Crée les pommes à l'intervalle prévu. |
| `Pomme` | Logique | Gère ce qui arrive à une pomme capturée ou tombée au sol. |
| `ControleClavier` (classe proposée) | Présentation | Lit A et D et transmet la direction à `PanierController.Deplacer()`. |
| `EffetsPanier` (classe proposée) | Présentation | Joue l'animation, les particules et le son du ramassage. |
| `AffichagePartie` (classe proposée) | Présentation | Affiche le score courant et le meilleur score fournis par `GestionPartie`. |
| `ISauvegardeScore` (interface proposée) | Logique | Définit les méthodes nécessaires pour charger et enregistrer le record. |
| `GestionnaireSauvegarde` (classe proposée) | Données | Charge et enregistre le record avec `PlayerPrefs`. |

Le test du mot "et" montre deux mélanges : règles du panier et effets, puis règles de partie et affichage. Ces responsabilités peuvent changer séparément. Lire et écrire le record relève de la sauvegarde.

## 3. Constats SOLID

### C1 : PanierController, SRP violé

- Ce que montre le diagramme : `Deplacer(direction: float)` et `Attraper(pomme: Pomme)` sont avec `AnimerRamassage()`, `JouerParticules()`, `JouerSon()` et `son: AudioSource`.
- Pourquoi c'est violé : le déplacement et le son sont deux responsabilités différentes.
- Proposition : garder `Deplacer()` et `Attraper()` dans `PanierController`. Déplacer les trois méthodes d'effets et `son` dans `EffetsPanier` (classe proposée, Présentation). Cette classe réagit à l'événement proposé `pommeAttrapee: UnityEvent`. Le panier signale la capture sans appeler la classe d'effets. `ControleClavier` (classe proposée) lit les touches et appelle `Deplacer()`.
- BF touchés : BF-01, BF-02, BF-03, BF-04 et BF-05.
- Issue : [#23](https://github.com/aminelemg/420-250-AttrapeLesPommes/issues/23).

### C2 : GestionPartie, SRP violé

- Ce que montre le diagramme : `AfficherCompteur()` se trouve avec `AjouterPoint()`, `AjouterPommeRatee()`, `VerifierVictoire()`, `VerifierDefaite()` et `TerminerPartie(victoire: bool)`.
- Pourquoi c'est violé : l'affichage et les règles de fin de partie sont des responsabilités différentes.
- Proposition : déplacer `AfficherCompteur()` dans `AffichagePartie` (classe proposée, Présentation). Elle reçoit une référence à `GestionPartie` et lit `ObtenirScore(): int`. Pour le record proposé, `AfficherMeilleurScore()` lit `ObtenirMeilleurScore(): int`. Les compteurs et les règles restent dans `GestionPartie`.
- BF touchés : BF-05, BF-07, BF-08 et BF proposé (record).
- Issue : [#24](https://github.com/aminelemg/420-250-AttrapeLesPommes/issues/24).

### C3 : PanierController, OCP respecté pour les commandes

- Ce que montre le diagramme : `Deplacer(direction: float): void` reçoit une direction en paramètre.
- Pourquoi c'est respecté ici : un contrôleur de manette pourrait fournir cette direction sans changer le contrat de `Deplacer()`. Dans la version 2, `ControleClavier` fournit la direction avec A et D.
- Limite : je juge le contrat du diagramme, pas le code. La manette reste un exemple. La violation SRP de C1 concerne les effets.
- BF touché : BF-01.
- Issue : aucune violation retenue pour ce cas.

### C4 : GestionPartie, DIP respecté pour la séparation logique et données

- Ce que montre le diagramme : `GestionPartie` contient les méthodes de score et de fin de partie, avec des associations vers `PanierController` et `Pomme`. Aucune méthode de sauvegarde n'apparaît.
- Pourquoi ce verdict est limité : aucune sauvegarde n'est prévue dans le jeu initial. Aucune écriture n'est mélangée aux règles, mais cela ne prouve pas que toutes les dépendances respectent le DIP.
- Extension proposée : `GestionPartie` utilise `ISauvegardeScore` (interface proposée), avec `ChargerMeilleurScore(): int` et `SauvegarderMeilleurScore(score: int): void`. `GestionnaireSauvegarde` (classe proposée) implémente cette interface et fait les appels à `PlayerPrefs`. Le champ `sauvegardeSource: MonoBehaviour` est assigné dans l'Inspector, puis vérifié comme `ISauvegardeScore` dans `InitialiserPartie()`. Le composant n'est pas créé avec `new`. L'association à l'interface et son implémentation apparaissent dans la version 2.
- BF touchés : BF-05, BF-07, BF-08 et BF proposé (record).
- Issue : aucune violation de sauvegarde relevée dans le diagramme initial.

Je retiens les deux corrections SRP et la sauvegarde proposée. Je ne retiens pas une hiérarchie `Fruit`, `Pomme` et `Poire`, car BF-06 demande seulement des pommes.

Je travaille seul sur le projet. Aucune revue par un coéquipier n'a été réalisée.
