# Exercice 11.1

## Buts

Découvrir et utiliser les capteurs et actionneur suivants:

* luminosité
* fin de course
* détection de présence
* Emission de sons

## Prérequis

* Robot Mbot
* Environnement mblock 5.3.0

## Blocs utilisés

Dans cet exercice, nous serons amenés à utiliser, en plus des blocs déjà utilisés jusqu'ici, les nouveaux blocs suivants:

![blocMesureLuminosite](img/blocMesureLuminosite.PNG)
![blocMesureFinDeCourse](img/blocMesureFinDeCourse.PNG)
![blocMesurePresence](img/blocMesurePresence.PNG)
![blocJouerFreq](img/blocJouerFreq.PNG)

Certains de ces blocs peuvent être obtenus en utilisant l'extension "Plate-forme Maker".

## Consigne

### Ajout des Capteurs

Insérez les capteurs mentionnés plus haut de la manière suivante sur le robot:

* Le capteur de luminosité doit se situer en dessous et à l'arrière du robot, le capteur étant orienté vers le sol.  
* Les capteurs sont situés à l'arrière du Robot. Le module adaptateur, nécéssaire pour relier les deux capteurs au robot peut être positionné sur un des côté du robot
* Le détecteur de présence peut être placé sur l'autre côté du robot

### Programme à réaliser

Créez un programme respectant les points ci-dessous et permettant de tester et comprendre le fonctionnement des capteurs:

* Lorsqu'un détecteur de fin de course est enfoncé, la led correspondante s'allume (couleur et intensité au choix). Par exemple, si le détecteur gauche est enfoncé, la LED de gauche s'allume. Si les 2 détecteurs sont enfoncés alors les 2 Leds s'allument.
* Lorsque le robot est soulevé, celui émet un son similaire à une alarme (Mettez le doigt sur l'élément afin de minimiser le bruit)
* Lorsque le détecteur de présence détecte un mouvement, les 2 LED s'allument en violet pendant 1 seconde
  * Le "board" contenant le détecteur de présénce est équipé d'un potentiomètre (résistance variable) qu'il est possible de régler à l'aide d'un tournevis. Le potentiomètre permet de modifier la sensibilité du capteur.
