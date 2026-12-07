---
id: Perso.projects.debug-replay.goal
title: Perso.projects.debug-replay.goal
desc: Goal
updated: 1796648725107
created: 0
---
# Conception d'un mécanisme de capture de trace d'exécution (Debug Post-Mortem)

## 1. Contexte et problématique

Une session de débogage classique est **éphémère** : elle ne survit pas à la fin du processus. Lorsqu'un comportement anormal ou complexe doit être compris, le développeur est contraint de relancer l'exécution à répétition en posant de nouveaux points d'arrêt.

Dans un contexte déterministe, chaque ré-exécution est un clone de la précédente et n'apporte aucune information intrinsèque supplémentaire tant qu'un nouvel point d'observation n'a pas été placé manuellement.

### Objectif
Enregistrer le **flux d'exécution complet** sous forme d'une trace structurée afin de permettre :
1. **L'analyse a posteriori** (hors exécution, *post-mortem* ou *time-travel*).
2. **L'analyse automatisée** (requêtes temporelles, vérification d'invariants, détection d'anomalies, *slicing*).

---

## 2. Cadre et hypothèses de l'étude (Environnement idéal)

Pour valider la pertinence et la faisabilité sémantique du mécanisme avant toute optimisation, la réflexion s'inscrit dans un cadre volontairement simplifié :

* **Absence de contrainte de coût / volumétrie** : la taille de la trace en mémoire ou sur disque ainsi que le surcoût temporel de capture ne sont pas pris en compte à ce stade.
* **Flux d'exécution unique (mono-thread)** : pas de parallélisme ni de concurrence. Les événements forment une suite chronologique strictement linéaire et totalement ordonnée ($k = 0, 1, 2, \dots, N$).
* **Environnement de mémoire managée** : exécution au sein d'un runtime managé (type JVM, CLR, etc.) garantissant l'intégrité mémoire (pas de pointeurs sauvages ni de corruption de la pile de trace).
* **Isolation des effets de bord** : la capture d'état ne doit pas altérer le comportement du programme observé (attention particulière aux *getters* calculés, évaluations paresseuses ou méthodes de sérialisation déclenchant du code utilisateur).

---

## 3. Principes fondamentaux du modèle

### 3.1. Instrumentation sur les ruptures de flux
Inspiré par les travaux du projet **Coca** (INRIA), le mécanisme repose sur l'instrumentation du code aux points de **rupture de flux** (*control-flow breaks*) plutôt qu'à chaque instruction atomique :
* Entrées et sorties de fonctions/méthodes.
* Structures de contrôle conditionnelles (`if`, `else`, `switch`).
* Structures itératives (`for`, `while`, `do-while`).
* Sauts et interruptions de flux (`return`, `throw`, `break`, `continue`).

### 3.2. Séparation entre chronologie et résolution de portée
Le modèle distingue deux structures complémentaires :

1. **La trace (Chronologie *append-only*)** :
   * Une liste ordonnée et immuable d'événements horodatés par un index de séquence $k$.
   * **Aucun événement n'est écrasé**, y compris lors des itérations de boucle : chaque tour génère sa propre entrée dans la trace afin de préserver intégralement l'historique d'évolution des variables.

2. **La pile des portées (*Scope Stack*)** :
   * Représente l'état actif des contextes lexicaux à un instant $k$.
   * Chaque entrée de fonction ou de bloc lexical empile un nouveau cadre (*frame*). Chaque sortie le dépile.
   * Permet de gérer la durée de vie des variables locales et le masquage (*shadowing*) entre portées imbriquées.

### 3.3. Capture différentielle de l'état (*State Delta*)
À chaque événement de rupture de flux :
* Seules les **variables accessibles** dans la portée courante (et les portées englobantes accessibles) sont considérées.
* Seules les **variables créées ou modifiées** depuis l'événement précédent sont enregistrées (*delta*).
* Les variables inchangées ne sont pas réécrites dans l'événement courant ; leur valeur reste déductible en remontant la chronologie jusqu'à leur dernière mutation dans la même portée.

---

## 4. Typologie des événements et modèle de données

### 4.1. Structure générique d'un événement

Chaque entrée dans le flux de trace peut être modélisée par les attributs suivants :

| Champ | Type | Description |
| :--- | :--- | :--- |
| `seq_id` | Entier monotone ($k$) | Rang unique et strictement croissant de l'événement dans le flux. |
| `event_type` | Énumération | Nature de la rupture de flux (`FUNC_ENTER`, `FUNC_EXIT`, `BRANCH`, `LOOP_ITER`, `LOOP_EXIT`, `EXCEPTION`, etc.). |
| `location` | Référence source | Identifiant du point d'instrumentation (fichier, ligne, colonne, identifiant de nœud AST). |
| `scope_depth` | Entier | Profondeur courante de la pile des portées après application de l'événement. |
| `scope_id` | Identifiant | Identifiant unique de l'instance de portée active (permet de distinguer deux appels récursifs ou deux exécutions d'un même bloc). |
| `deltas` | Liste de mutations | Ensemble des variables créées ou modifiées associées à leur nouvelle valeur capturée. |

### 4.2. Sémantique par catégorie d'événement

* **`FUNC_ENTER` / `FUNC_EXIT`** :
  * Empile / dépile un cadre de fonction.
  * `FUNC_ENTER` capture les paramètres reçus comme variables initialisées dans la nouvelle portée.
  * `FUNC_EXIT` capture la valeur de retour (ou l'exception propagée) et invalide toutes les variables locales de ce cadre.
* **`BLOCK_ENTER` / `BLOCK_EXIT` (Branches conditionnelles)** :
  * Indique quelle branche a été empruntée (`if`, `else if`, `else`, cas de `switch`).
  * Empile / dépile le sous-bloc lexical associé.
* **`LOOP_ITER` / `LOOP_EXIT` (Itérations)** :
  * À chaque tour de boucle, un événement `LOOP_ITER` est ajouté à la trace (*append-only*) avec le numéro d'itération et le *delta* des variables modifiées durant le tour.
  * La profondeur de pile logique reste stable au sein du corps de la boucle (hors sous-blocs internes), mais chaque itération conserve sa propre trace historique.
  * `LOOP_EXIT` marque la sortie définitive de la boucle.

---

## 5. Représentation des valeurs et capture d'état

Pour permettre une analyse a posteriori fiable sans altérer le programme :

1. **Types primitifs et immuables** (entiers, flottants, booléens, chaînes) :
   * Capture directe de la valeur littérale au moment $k$.
2. **Types références et objets complexes** :
   * Capture de l'identité de référence (identifiant unique d'objet dans le runtime) ainsi que d'un cliché (*snapshot*) de ses champs inspectables sans effet de bord.
   * Détection des mutations internes d'un objet référencé entre deux événements de rupture de flux.
3. **Protection contre l'effet observateur** :
   * Lecture directe des champs/backing-fields plutôt que l'invocation de propriétés calculées (*getters*) susceptibles d'exécuter du code métier ou de muter un état interne.

---

## 6. Reconstruction d'état et exploitation (Analyse a posteriori)

### 6.1. Reconstruction de l'état complet à l'instant $k$
Grâce à la structure *append-only* couplée à la gestion par pile de portées, l'état exact du programme à n'importe quel événement $k$ peut être reconstitué :
1. Identifier les `scope_id` actifs sur la pile à l'instant $k$.
2. Pour chaque variable visible dans ces portées, rechercher l'événement le plus récent $j \le k$ appartenant au même `scope_id` contenant un *delta* pour cette variable.
3. Assembler la vue complète des variables actives sans avoir eu besoin de sauvegarder l'intégralité de la mémoire à chaque étape.

### 6.2. Pistes d'analyse automatisée
Une fois la trace enregistrée, plusieurs moteurs d'analyse hors ligne deviennent envisageables :

* **Navigation temporelle (*Time-Travel*)** : avancer ou reculer événement par événement, ou sauter directement à la dernière modification d'une variable donnée.
* **Requêtage historique** : identifier toutes les occurrences où une variable a pris une valeur spécifique ou franchi un seuil, y compris au cœur d'une boucle.
* **Vérification d'invariants et d'assertions post-mortem** : exécuter des règles de validation sur la trace enregistrée sans modifier ni recompiler le code source.
* **Slicing arrière (*Backward Slicing*)** : à partir d'une valeur erronée observée à l'événement $k$, remonter automatiquement la chaîne des événements et des variables ayant contribué à cet état.

---

## 7. Points ouverts pour la suite de la réflexion

Pour passer du modèle conceptuel à un prototype expérimental :
1. **Granularité des mutations intra-bloc** : déterminer si les mutations survenant entre deux ruptures de flux sont regroupées dans le *delta* de la rupture suivante ou si certaines affectations critiques méritent un point d'observation dédié.
2. **Gestion des appels externes / bibliothèques non instrumentées** : définir comment représenter les transitions vers du code tiers (boîte noire dont on observe uniquement les arguments d'entrée, la valeur de retour et les mutations visibles sur les objets passés en paramètre).
3. **Choix de la technique d'instrumentation** : transformation de l'AST avant compilation vs réécriture du bytecode/IR du runtime cible.
