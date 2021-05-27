# Exercice 12.2

## Buts

Enrichir le programme "suivre la ligne" avec les différents capteurs et actionneurs du robot

## Prérequis

* Robot Mbot
* Environnement mblock 5.3.0
* Microsoft Visio

## Blocs utilisés

Dans cet exercice, nous serons amenés à utiliser l'outil "Visio" pour créer un diagramme de flux.

## Consigne

* **Etape 1** : En binôme, reprenez le diagramme de flux de l'exercice 12.1 et enrichissez-le de la manière suivante:
  * Le robot attendra qu'il ait effectué 3 détections de présence de suite avant de commencer à suivre la ligne
  * Lorsque le robot est soulevé:
    * Le robot s'arrête
    * les 2 LED s'allument en jaune
  * Lorsque'un des 2 capteurs de fin de course est activé, le robot avance pendant 3 secondes avant de reprendre son cours normal de suivi de ligne.
  
  Faites valider le diagramme de flux avant de l'implémenter
  
* **Etape 2**: Implémentez votre diagramme de flux et testez-le sur le ou les circuits mis à disposition
