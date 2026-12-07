---
id: Perso.projects.debug-replay
title: Perso.projects.debug-replay
desc: Debug replay
updated: 1796647372783
created: 0
---
# Présentation


Une session de debug ne survit pas. Pour analyser un comportement son exécution doi être répétée jusqu'à le comprendre. Chaque exécution est un clone parfait de la précédente et ne porte pas plus d'information.

On pourrait donc enregistrer le flux d'exécution pour l'analyser hors exécution a posteriori. L'analyse pourrait même être automatisée.

# Instrumentation du code.

Comme le projet [Coca](https://inria.hal.science/inria-00073198)de l'INRIA, les traces peuvent être générées pas instrumentation du code.
Comme le projet Coca le propose ajouter des événements lors des ruptures de flux :
 - entrée/sortie de fonctions
 - structures de contrôles

Sur chaque événement également tracer l'état des variables accessibles. Seules les variables modifiées devraient être loggées. L'état globale devra être géné sous forme de pile pour tenir compte de la portée des variables.

 


