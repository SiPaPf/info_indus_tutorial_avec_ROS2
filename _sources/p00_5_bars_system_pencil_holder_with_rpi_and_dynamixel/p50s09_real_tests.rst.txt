.. _five_bars_real_tests:

############################
Essais sur le système réel
############################

Ces essais sont réalisés après la validation en simulation (voir :ref:`five_bars_simulation_tests`).

****************************************
Préparation : Raspberry Pi et contrôle
****************************************

Rôle du Raspberry Pi 5
======================

.. figure:: resources/img/raspberry_pi_5.jpg
   :align: center
   :width: 50%
   :alt: Carte Raspberry Pi 5

   Raspberry Pi 5. Photo : `SimonWaldherr <https://commons.wikimedia.org/wiki/File:Raspberry_Pi_5_Board.jpg>`_,
   licence `CC BY-SA 4.0 <https://creativecommons.org/licenses/by-sa/4.0>`_, via Wikimedia Commons.

Le Raspberry Pi 5 est l'ordinateur du robot : il exécute Ubuntu et ROS2 Jazzy
(voir :doc:`Installation d'Ubuntu </p01_rpi_ubuntu_as_a_ros2_robotic_platform/p51s01_installation_of_ubuntu>`).
Il fait tourner les mêmes nœuds qu'en simulation. Seule la dernière étape change : les angles sont envoyés
aux moteurs au lieu du simulateur MuJoCo.

Du point demandé au moteur
==========================

.. figure:: resources/img/schema_chaine_commande.svg
   :align: center
   :width: 100%
   :alt: Trajet d'une commande, de la position du stylo aux moteurs

   Trajet d'une commande, de la position du stylo aux moteurs

Le nœud de contrôle est décrit dans la page :ref:`five_bars_ros2_package`.
Le pilote qui envoie les positions aux moteurs n'existe pas encore dans le dépôt : la conversion des angles,
décrite ci-dessous, en est la première partie.

**********************
Pilotage des moteurs
**********************

Conversion des angles
=====================

Le modèle utilise des angles en radians, mesurés par rapport à l'axe x0.
Un moteur AX-12A reçoit une **position entière de 0 à 1023**, qui couvre **300°**,
soit environ 0,29° par pas (voir :ref:`five_bars_hardware`).

.. figure:: resources/img/schema_conversion_ax12.svg
   :align: center
   :width: 70%
   :alt: Course d'un moteur AX-12A : positions 0 à 1023 pour 300°

   Course d'un moteur AX-12A : 300° couverts par les positions 0 à 1023

Pour passer de l'un à l'autre, il faut connaître deux valeurs par moteur, appelées **calibration** :

* la position du moteur quand le bras est aligné sur l'axe x0 (angle nul) ;
* le sens de rotation : l'angle du bras augmente-t-il quand la position du moteur augmente ?

.. math::

   \text{position} = \text{position}_0 + \text{sens} \times \frac{q}{0{,}29°}

La conversion est écrite dans le package ``five_bars_dynamixel`` (fichier ``five_bars_dynamixel/conversion.py``).
Elle refuse un angle qui sortirait de la course du moteur (position hors de 0 à 1023).

Tests de la conversion
======================

Le fichier ``five_bars_dynamixel/test/test_conversion.py`` vérifie que :

* le bras aligné sur x0 donne la position de calibration, et qu'un pas vaut bien 0,29° ;
* 90° correspondent à 307 pas, dans les deux sens de rotation ;
* un aller-retour angle → position → angle fait une erreur inférieure à un demi-pas ;
* les angles et positions hors de la course du moteur sont refusés ;
* les débattements de ``q1`` et ``q4`` (``geometry.yaml``) tiennent dans les 300° du moteur.

Les tests ont été écrits avant le code. Ils ont été lancés sans le code, pour les voir échouer.
Pour vérifier qu'ils savent détecter une erreur, le sens de rotation a été oublié dans la conversion :
le test du moteur inversé échoue.

Mesure de la calibration
========================

La calibration se mesure sur le robot, une fois pour chaque moteur :

#. mettre le moteur **hors couple** (il tourne alors librement à la main) ;
#. placer le bras dans une position connue, par exemple perpendiculaire au bâti (90°) ;
#. lire la position du moteur ;
#. tourner un peu le bras dans le sens des angles croissants et relire la position, pour trouver le sens ;
#. en déduire la position à angle nul : position lue − sens × 307 (90° = 307 pas).

Précautions pour les premiers essais
====================================

* Avoir à portée de main le moyen de **couper l'alimentation des moteurs**.
* Faire les premiers essais **sans stylo** et à **vitesse réduite**.
* Commencer par une position au centre de la zone de dessin (x = 6 cm, y = 15 cm), testée en simulation.
* Envoyer les positions par le nœud ``five_bars_control``, qui refuse les points hors limites :
  les commandes d'angles directes ne sont pas vérifiées.
* Vérifier que le robot réel et RViz montrent la même position.

***********
Résultats
***********

.. admonition:: À compléter après les essais sur le robot

   * calibration mesurée pour chaque moteur
   * photos des dessins
   * écarts constatés avec la simulation
