---
id: Perso.projects.debug-replay.memory-state
title: Perso.projects.debug-replay.memory-state
desc: Memory state
updated: 0
created: 0
---
# Sauvegarde de l'état mémoire et détection des mutations

## 1. Principes généraux

Dans le cadre d'un **flux d'exécution unique (mono-thread)** au sein d'un **environnement de mémoire managée**, la sauvegarde de l'état mémoire repose sur une capture différentielle (*delta*) couplée à une gestion hiérarchique des portées.

### Hypothèses retenues
* **Absence de parallélisme / concurrence** : l'ordre des mutations est strictement séquentiel.
* **Profondeur d'inspection paramétrable (`MaxDepth`)** : configurable par l'utilisateur lors d'une session de capture (valeur par défaut : `∞`, aucune limite de profondeur).
* **Ignorance des effets de bord en lecture** : l'inspection des champs/propriétés est supposée sans effet de bord dans un premier temps (l'usage de *getters* mutants étant considéré comme une mauvaise pratique).
* **Coût mémoire/CPU non contraint** : priorité donnée à l'exactitude sémantique et à la complétude de l'historique.

---

## 2. Organisation logique : Pile de portées et chronologie

La gestion des variables s'articule autour de deux mécanismes complémentaires :

1. **La pile des portées (*Scope Stack*)** :
   * Chaque entrée dans une fonction ou un bloc lexical (`if`, `else`, boucle, `try/catch`) empile un nouveau cadre (*frame*).
   * Chaque sortie de bloc ou de fonction dépile le cadre correspondant et invalide les variables locales associées (`OutOfScope`).
   * **Résolution des noms et masquage (*shadowing*)** : la recherche d'une variable s'effectue du sommet de la pile vers la base ; la portée la plus interne prévaut.
2. **La trace chronologique (*append-only*)** :
   * Chaque événement de trace enregistre uniquement les variables **créées**, **modifiées** ou **sorties de portée** depuis l'observation précédente.
   * **Itérations de boucle** : bien que la profondeur de pile reste constante d'une itération à l'autre (hors sous-blocs internes), chaque itération ajoute sa propre entrée dans la trace afin de préserver l'historique complet des valeurs prises par les variables.

---

## 3. Déclencheurs de vérification des mutations

Plutôt que d'observer en continu chaque écriture mémoire, la détection des changements d'état est déclenchée sur deux opérations précises :

### 3.1. Affectation directe
* **Exemples** : `x = expr`, `obj.Champ = expr`, `collection[i] = expr`.
* **Comportement** : la cible de l'affectation est connue statiquement. Sa nouvelle valeur est capturée et comparée à la dernière valeur connue dans le cadre de portée actif. Si elle diffère, un *delta* est émis.

### 3.2. Appel de méthode sur un objet (langage orienté objet)
* **Exemples** : `obj.Methode(...)`.
* **Comportement** : une méthode d'instance étant susceptible de muter l'état interne de son receveur `obj` (ou d'un sous-objet accessible depuis celui-ci), l'instrumentation déclenche après l'appel une **comparaison profonde** entre le dernier *snapshot* mémorisé de `obj` et son état courant en mémoire.
* *Extension envisageable* : étendre cette vérification aux objets mutables passés en arguments de la méthode (`autreObj.Traiter(monObjet)`).

---

## 4. Capture des objets structurés (*Structured Snapshots*)

Lorsqu'une variable référence un type structuré (objet, structure, tableau, collection, dictionnaire), la trace enregistre un **snapshot structuré** représentant l'état du graphe d'objets accessible à l'instant $k$.

### 4.1. Gestion des cycles et des références partagées
Pour éviter les boucles infinies sur des graphes cycliques (ex. `parent.Enfant = enfant` et `enfant.Parent = parent`) et préserver la topologie des références partagées (DAG) :

* Chaque traversée de capture maintient une table locale `Visited` associant l'identité référentielle de chaque instance rencontrée dans le runtime à un identifiant logique unique (`ObjectId`).
* **Si une instance est déjà présente dans `Visited`** lors de la capture courante : la traversée ne descend pas à nouveau dans ses champs et émet un nœud de référence `Ref(ObjectId)`.

### 4.2. Gestion de la profondeur maximale (`MaxDepth`)
* La traversée démarre à la profondeur $d = 0$ (la variable racine).
* À chaque franchissement de champ ou d'élément de collection, la profondeur s'incrémente ($d + 1$).
* Lorsque $d = \text{MaxDepth}$ (si `MaxDepth` est fini) :
  * Les valeurs primitives sont capturées normalement.
  * Les objets structurés non encore visités ne sont pas dépliés et sont remplacés par un nœud explicite `Truncated(ObjectId, TypeName)` afin de les distinguer de `null` ou d'une structure vide.

### 4.3. Grammaire abstraite d'un nœud de snapshot

```text
SnapshotNode ::=
  | Null
  | Primitive(typeName, value)
  | Object(objectId, typeName, fields: Map<string, SnapshotNode>)
  | Collection(objectId, typeName, items: List<SnapshotNode>)
  | Ref(objectId)                 // Cycle ou référence déjà sérialisée dans ce snapshot
  | Truncated(objectId, typeName) // Profondeur maximale MaxDepth atteinte
```

---

## 5. Comparaison profonde (*Deep Diff*) avec prise en compte des cycles

Pour déterminer si une variable ou un objet receveur a été modifié entre deux états $S_{\text{prev}}$ et $S_{\text{curr}}$, un algorithme de comparaison profonde est exécuté.

### 5.1. Algorithme de comparaison
La fonction $\text{HasChanged}(S_{\text{prev}}, S_{\text{curr}}, \text{VisitedPairs})$ suit les règles suivantes :

1. **Identité structurelle immédiate** :
   * Si $S_{\text{prev}}$ et $S_{\text{curr}}$ sont tous deux `Null` $\rightarrow$ `false` (inchangé).
   * Si l'un est `Null` et l'autre non, ou si leurs types dynamiques (`typeName`) diffèrent $\rightarrow$ `true` (modifié).
2. **Types primitifs** :
   * Comparaison par valeur directe ($S_{\text{prev}}.\text{value} \neq S_{\text{curr}}.\text{value}$).
3. **Détection des cycles de comparaison (`VisitedPairs`)** :
   * Pour deux nœuds structurés portant les identifiants $(id_1, id_2)$, on vérifie si la paire $(id_1, id_2)$ est déjà présente dans `VisitedPairs`.
   * Si oui $\rightarrow$ `false` (on coupe la récursion pour éviter toute boucle infinie).
   * Sinon $\rightarrow$ on ajoute $(id_1, id_2)$ à `VisitedPairs` avant d'inspecter les enfants.
4. **Changement d'identité d'instance** :
   * Si $S_{\text{prev}}.\text{objectId} \neq S_{\text{curr}}.\text{objectId}$, la référence pointe désormais vers une nouvelle instance $\rightarrow$ `true` (mutation de référence détectée).
5. **Inspection récursive des enfants** :
   * **Pour `Object`** : vérifier si l'ensemble des clés de champs diffère ou si pour au moins un champ $f$, $\text{HasChanged}(S_{\text{prev}}.\text{fields}[f], S_{\text{curr}}.\text{fields}[f], \text{VisitedPairs})$ est `true`.
   * **Pour `Collection`** : vérifier si la longueur diffère ou si pour au moins un indice $i$, $\text{HasChanged}(S_{\text{prev}}.\text{items}[i], S_{\text{curr}}.\text{items}[i], \text{VisitedPairs})$ est `true`.
   * **Pour `Truncated`** : deux nœuds tronqués de même `objectId` et `typeName` sont considérés comme non comparables au-delà de `MaxDepth` (`false`).

### 5.2. Résultat de la comparaison
* Si $\text{HasChanged}$ retourne `false` : aucun *delta* n'est enregistré pour cette variable sur l'événement courant (ex. appel d'un *getter* ou d'une méthode de lecture pure n'ayant modifié aucun état).
* Si $\text{HasChanged}$ retourne `true` : un *delta* contenant le nouveau *snapshot* $S_{\text{curr}}$ est ajouté à l'événement de trace courant et remplace $S_{\text{prev}}$ comme état de référence dans le cadre de portée actif.

---

## 6. Points d'attention et évolutions futures

* **Aliasing et mutations indirectes** : si deux variables `a` et `b` (éventuellement dans deux *frames* différents de la pile) référencent le même objet mutable `O`, une mutation déclenchée via `b.Mutate()` mettra à jour le *snapshot* de `b`. L'analyse post-mortem pourra corréler l'impact sur `a` grâce au partage de l'`ObjectId`, ou le moteur pourra maintenir un index inversé `ObjectId -> Variables actives` pour propager le *delta* à toutes les variables aliasées.
* **Mutations via paramètres d'appel** : décider si l'appel `service.Executer(arg1, arg2)` doit également déclencher une comparaison profonde sur `arg1` et `arg2` en plus de `service`.
* **Optimisation du stockage des snapshots** : possibilité future de stocker uniquement des *patches* structurels (diff au niveau des champs modifiés) plutôt que le *snapshot* complet de l'objet racine lors d'une mutation profonde.
