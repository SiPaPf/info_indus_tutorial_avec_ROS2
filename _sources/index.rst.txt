##############################
Système 5 barres avec ROS2
##############################

Ce site documente la mise en œuvre d'un système 5 barres porte-stylo, piloté avec ROS2 depuis un Raspberry Pi 5.
Il est réalisé dans le cadre du cours d'informatique industrielle avec ROS2.

.. figure:: p00_5_bars_system_pencil_holder_with_rpi_and_dynamixel/resources/img/real_system_photo.png
   :align: center
   :width: 60%
   :alt: Photographie du système 5 barres réel

   Le système 5 barres étudié

***********************
Présentation du projet
***********************

Un système 5 barres est un mécanisme plan à chaîne fermée : un bâti et quatre bras reliés par des liaisons pivots.
Deux moteurs, fixés au bâti, orientent les deux bras qui leur sont reliés.
La combinaison de leurs angles détermine la position du stylo dans le plan de dessin.

Le projet a trois objectifs :

* piloter la position du stylo pour dessiner avec le système réel ;
* reproduire ce comportement en simulation ;
* documenter et tester chaque étape.

La consigne complète est donnée dans la page :ref:`five_bars_project`.

*************************
Équipe et avancement
*************************

Chaque étape correspond à une page, complétée par son responsable.
États possibles : *à faire*, *en cours*, *terminé*.

Les étapes suivent l'ordre de réalisation : la simulation précède les essais réels.

.. list-table::
   :header-rows: 1
   :widths: 6 44 16 22 12

   * - N°
     - Étape
     - Responsable
     - Page
     - État
   * - 1
     - Décrire la plateforme : mécanique et matériel électronique
     - Ilian
     - :ref:`Matériel <five_bars_hardware>`
     - à faire
   * - 2
     - Créer la description URDF
     - Ilian
     - :ref:`URDF <five_bars_urdf>`
     - terminé
   * - 3
     - Visualiser le modèle avec RViz
     - Ilian
     - :ref:`URDF <five_bars_rviz>`
     - terminé
   * - 4
     - Établir les modèles géométriques et les équations de pilotage
     - Agathe
     - :ref:`Modélisation <five_bars_modelling>`
     - terminé
   * - 5
     - Créer le package ROS2 de contrôle
     - Agathe
     - :ref:`Package ROS2 <five_bars_ros2_package>`
     - terminé
   * - 6
     - Créer et documenter les tests
     - Agathe
     - :ref:`Tests <five_bars_tests>`
     - terminé
   * - 7
     - Créer le code de dessin
     - Félicien
     - :ref:`Dessin <five_bars_drawing>`
     - à faire
   * - 8
     - Créer le code de simulation
     - Félicien
     - :ref:`Simulation <five_bars_simulation>`
     - à faire
   * - 9
     - Tester en simulation avec Gazebo et RViz
     - Félicien
     - :ref:`Simulation <five_bars_simulation_tests>`
     - à faire
   * - 10
     - Piloter les moteurs et tester sur le système réel
     - Ilian
     - :ref:`Essais réels <five_bars_real_tests>`
     - en cours (préparation et conversion des angles)

*******************
Table des matières
*******************

.. toctree::
   :maxdepth: 2
   :caption: Projet : système 5 barres

   p00_5_bars_system_pencil_holder_with_rpi_and_dynamixel/p50s00_index
   p01_rpi_ubuntu_as_a_ros2_robotic_platform/p51s00_index

.. toctree::
   :maxdepth: 2
   :caption: Cours : informatique industrielle & ROS2

   c00_introduction/p00s00_index
   c01_create_and_publish_doc/p01s00_index
   c02_first_ros2_project_pimped/p02s00_index
   c03_test_your_code/p03s00_index
   c04_collaborate_with_coders/p04s00_index

.. note::

   La partie « Cours » est l'œuvre de Manuel YGUEL.
   Sa version d'origine est publiée sur `le site du cours <https://yguel.github.io/informatique_industrielle_avec_ROS2/>`_.

**************************
Index, figures et tableaux
**************************

* :ref:`genindex`
