# Conception — Amine

Jeu : **Attrape les pommes**. Membre : **Mohammed Amine Lemgandez**.

BF dont je suis responsable : **BF-01** (déplacement du panier), **BF-02** (animation), **BF-03** (particules), **BF-04** (son), **BF-05** (compteur), **BF-06** (chute des pommes), **BF-07** (victoire à 5 pommes) et **BF-08** (défaite à 3 pommes ratées).

L'analyse porte sur le [diagramme initial du TP06-07-08](../uml/UML_Classes.vsdx), également disponible en [PDF](../uml/UML_Classes.pdf), et sur les BF du cahier des charges. Elle décrit la conception, sans prétendre vérifier du code Unity. Les ajouts sont signalés comme proposés.

## 1. Matrice CRUD de mes données

Les deux premières lignes décrivent les données de la conception initiale. La dernière décrit une extension : **BF proposé — conserver le meilleur score après fermeture du jeu, le recharger au démarrage et l'afficher**. Aucun BF initial ne prévoit de persistance; cet ajout suit la consigne du laboratoire.

| Donnée | Persistante? | C · Créer | R · Lire | U · Modifier | D · Supprimer |
|---|---|---|---|---|---|
| Score de la partie (`score`) | Non | BF-05 · `GestionPartie` : compteur créé à 0 au début d'une partie. | BF-05 · `GestionPartie.AfficherCompteur()`; BF-07 · `GestionPartie.VerifierVictoire()`. | BF-05 · `GestionPartie.AjouterPoint()` : +1 lorsqu'une pomme est attrapée. | — : aucun BF ne demande de supprimer le compteur; une nouvelle partie repart avec un score de 0. |
| Nombre de pommes ratées (`pommesRatees`) | Non | BF-08 · `GestionPartie` : compteur créé à 0 au début d'une partie. | BF-08 · `GestionPartie.VerifierDefaite()` : vérification du seuil de 3. | BF-08 · `GestionPartie.AjouterPommeRatee()` : +1 lorsqu'une pomme touche le sol. | — : aucune suppression indépendante n'est prévue; une nouvelle partie repart à 0. |
| Meilleur score enregistré — **donnée proposée** | Oui | **BF proposé** · `GestionnaireSauvegarde` (**classe proposée**), par `SauvegarderMeilleurScore(score: int)` : première écriture à la fin d'une partie, même si le résultat est 0. | **BF proposé** · `GestionnaireSauvegarde` (**classe proposée**), par `ChargerMeilleurScore(): int`, appelée au démarrage par `GestionPartie`; `AffichagePartie` (**classe proposée**) consulte ensuite `GestionPartie.ObtenirMeilleurScore()`. | **BF proposé** · `GestionnaireSauvegarde` (**classe proposée**) : écrit le maximum transmis par `GestionPartie` à la fin de chaque partie; le record augmente seulement si le score obtenu est supérieur. | — : aucun bouton ni BF d'effacement du record n'est proposé; le meilleur score est conservé entre les parties. |

Pour l'extension, `ChargerMeilleurScore()` retourne 0 lorsqu'aucune valeur n'existe. `GestionPartie` calcule le maximum entre le score courant et le record chargé, puis le transmet à la sauvegarde : le calcul reste dans la logique, l'écriture reste dans les données.

## 2. Mes classes et leur couche

Les rôles des quatre classes existantes correspondent au diagramme initial. Leur couche principale permet de repérer les responsabilités à déplacer.

| Classe | Couche | Rôle en une phrase |
|---|---|---|
| `PanierController` | Logique | Gère le déplacement et la capture des pommes, **et** déclenche l'animation, les particules et le son du panier. |
| `GestionPartie` | Logique | Applique les règles de score, de victoire et de défaite, **et** affiche le compteur. |
| `GestionPommes` | Logique | Crée les pommes selon l'intervalle prévu. |
| `Pomme` | Logique | Représente le comportement d'une pomme lorsqu'elle est attrapée ou touche le sol. |
| `ControleClavier` — **classe proposée** | Présentation | Traduit les touches A et D en une direction transmise à `PanierController.Deplacer(direction)`. |
| `EffetsPanier` — **classe proposée** | Présentation | Présente le ramassage d'une pomme par son animation, ses particules et son son. |
| `AffichagePartie` — **classe proposée** | Présentation | Affiche les valeurs de score fournies par `GestionPartie`. |
| `ISauvegardeScore` — **interface proposée** | Logique | Définit le contrat de lecture et d'enregistrement du meilleur score. |
| `GestionnaireSauvegarde` — **classe proposée** | Données | Assure la persistance du meilleur score avec `PlayerPrefs` selon le contrat `ISauvegardeScore`. |

**Test du « et » :** pour `PanierController`, les règles du panier peuvent changer indépendamment de sa présentation; pour `GestionPartie`, les règles peuvent changer indépendamment du HUD. Ce sont des raisons distinctes de modifier une même classe. En revanche, lire et écrire une même sauvegarde relèvent de la même responsabilité de persistance.

## 3. Constats SOLID

### C1 — PanierController · SRP · Violé

- **Ce que montre le diagramme :** `Deplacer(direction: float)` et `Attraper(pomme: Pomme)` côtoient `AnimerRamassage()`, `JouerParticules()` et `JouerSon()`; la classe possède aussi `son: AudioSource`.
- **Pourquoi c'est violé :** changer le déplacement ou la capture concerne les règles du jeu, tandis que remplacer un son, une animation ou un effet concerne sa présentation. Ces changements indépendants touchent actuellement la même classe.
- **Proposition :** conserver `Deplacer()` et `Attraper()` dans `PanierController`. Déplacer `AnimerRamassage()`, `JouerParticules()`, `JouerSon()` et `son` dans `EffetsPanier` (**classe proposée**, Présentation). Cette classe observe l'événement proposé `pommeAttrapee: UnityEvent`, émis par le panier après une capture; la logique n'appelle aucune classe d'effets. `ControleClavier` (**classe proposée**) prend en charge la lecture des touches et appelle `Deplacer()`.
- **BF touchés :** BF-01, BF-02, BF-03, BF-04 et BF-05.
- **Issue :** [#23](https://github.com/aminelemg/420-250-AttrapeLesPommes/issues/23).

### C2 — GestionPartie · SRP · Violé

- **Ce que montre le diagramme :** `AfficherCompteur()` se trouve dans la même classe que `AjouterPoint()`, `AjouterPommeRatee()`, `VerifierVictoire()`, `VerifierDefaite()` et `TerminerPartie(victoire: bool)`.
- **Pourquoi c'est violé :** modifier la présentation du compteur ne devrait pas obliger à modifier la classe qui décide de la victoire ou de la défaite. La classe mélange actuellement HUD et règles de partie.
- **Proposition :** déplacer `AfficherCompteur()` dans `AffichagePartie` (**classe proposée**, Présentation). Elle reçoit une référence à `GestionPartie` et consulte la méthode proposée `ObtenirScore(): int`. Les compteurs et règles restent dans `GestionPartie`; pour le BF proposé, `AffichagePartie.AfficherMeilleurScore()` consulte `ObtenirMeilleurScore(): int`.
- **BF touchés :** BF-05, BF-07 et BF-08; **BF proposé** pour l'affichage du record.
- **Issue :** [#24](https://github.com/aminelemg/420-250-AttrapeLesPommes/issues/24).

### C3 — PanierController · OCP · Respecté pour l'extension des sources de commande

- **Ce que montre le diagramme :** `PanierController` expose `Deplacer(direction: float): void`. Le déplacement reçoit donc une direction comme paramètre, au lieu d'exiger un type de touche dans sa signature.
- **Pourquoi c'est respecté dans ce périmètre :** ce contrat permet à une nouvelle source de commande de fournir une direction à la même opération. Par exemple, un contrôleur de manette pourrait être ajouté comme nouvelle classe appelante sans changer la signature ni la responsabilité de `Deplacer()`; la lecture de A et D revient à `ControleClavier` dans la v2.
- **Limite du constat :** la manette illustre une extension possible; elle n'est ni un BF existant ni une fonctionnalité ajoutée dans cette version. Ce verdict porte sur le contrat du diagramme, sans affirmer que l'implémentation actuelle ne contient aucun accès direct aux touches. Le SRP reste violé en C1 pour une autre raison : la présence des méthodes d'effets.
- **BF touchés :** BF-01.
- **Issue :** — : aucune violation retenue pour cet axe d'extension.

### C4 — GestionPartie · DIP · Respecté dans le périmètre logique/données actuel

- **Ce que montre le diagramme :** `GestionPartie` expose les opérations de score et de fin de partie citées en C2 et possède des associations avec `PanierController` et `Pomme`. Aucune méthode de lecture ou d'écriture d'un stockage n'y apparaît.
- **Pourquoi ce verdict est limité :** au sens du contrôle proposé par le labo, la logique ne réalise aucun travail de persistance. Le projet initial n'en prévoit pas; cette absence ne démontre pas à elle seule une inversion de toutes ses dépendances. Le mélange avec l'affichage est traité séparément en C2.
- **Extension proposée :** `GestionPartie` dépend de `ISauvegardeScore` (**interface proposée**), qui déclare `ChargerMeilleurScore(): int` et `SauvegarderMeilleurScore(score: int): void`. `GestionnaireSauvegarde` (**classe proposée**, Données) implémente ce contrat et effectue seule les appels à `PlayerPrefs`. Le composant est fourni par le champ proposé `sauvegardeSource: MonoBehaviour`, assigné dans l'Inspector, puis vérifié et utilisé comme `ISauvegardeScore` lors de `InitialiserPartie()`; aucun `new MonoBehaviour` n'est utilisé. L'association de `GestionPartie` vers l'interface et la réalisation de cette interface par `GestionnaireSauvegarde` rendent le DIP explicitement visible dans la v2. Changer le stockage conserve le contrat employé par les règles du jeu.
- **BF touchés :** BF-05, BF-07 et BF-08 pour la logique existante; **BF proposé** pour la sauvegarde du record.
- **Issue :** — : aucune violation de persistance constatée dans le diagramme initial.

Les deux corrections SRP et l'extension de sauvegarde sont retenues pour le diagramme v2. Une hiérarchie `Fruit` / `Pomme` / `Poire` est écartée : BF-06 demande uniquement des pommes et son ajout compliquerait la conception sans répondre à un besoin actuel.

**Travail individuel :** je suis l'unique membre du projet. Aucune revue par un coéquipier ni approbation indépendante n'est déclarée comme réalisée.
