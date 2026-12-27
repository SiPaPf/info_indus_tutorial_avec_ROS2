.. _five_bars_urdf:

########################################################
Génération de la description URDF du système 5 barres
########################################################

Nous allons utiliser le modèle 3D au format step conçu et réalisé par M. Olivier PICCIN pour générer la description URDF du système 5 barres.

.. figure:: resources/img/pantograph_step_model.png
   :align: center

Il s'agit d'un assemblage comportant 5 pièces principales :

  #. BATI_ASM: le bâti de la strucuture du système 5 barres avec les 2 servomoteurs Dynamixel AX-12A. Dans l'URDF nous allons le nommer ``base``.
  #. LINK1_ASM: le bras gauche du système 5 barres. Dans l'URDF nous allons le nommer ``link1``.
  #. LINK2_ASM: l'avant bras gauche du système 5 barres. Dans l'URDF nous allons le nommer ``link2``.
  #. LINK3_ASM: l'avant bras droit du système 5 barres. Dans l'URDF nous allons le nommer ``link3``.
  #. LINK4_ASM: le bras droit du système 5 barres. Dans l'URDF nous allons le nommer ``link4``.

:download:`maquette-5-barres_asm.stp <resources/cad/maquette-5-barres_asm.stp>`

Du point de vue URDF, nous aurons aussi besoin de définir l'outil de travail: le crayon et donc de le référencer par rapport à son support qui se trouve être sur l'avant bras gauche du pentographe (``link2``).

Dans un fichier URDF, les modèles 3D sont utilisés à partir de fichiers collada (extension .dae).
Il va donc falloir convertir notre modèle 3D au format step en un ensemble de 5 modèles 3D au format collada.

==================================
Extraction des modèles 3D en step
==================================

Pour extraire les modèles 3D au format step, vous pouvez utiliser le logiciel freecad.
   
   #. :download:`base.stp <resources/cad/base.stp>`
   #. :download:`link1.stp <resources/cad/link1.stp>`
   #. :download:`link2.stp <resources/cad/link2.stp>`
   #. :download:`link3.stp <resources/cad/link3.stp>`
   #. :download:`link4.stp <resources/cad/link4.stp>`

.. _five_bars_stoppers:

Les butées du bâti
==================

.. index::
   5 barres; butées
   5 barres; bâti

Le bâti comporte deux **butées** : deux petits plots de 4 × 35 × 4 mm qui limitent
mécaniquement la course des deux bras et les empêchent de se replier l'un sur l'autre.

Elles ont été **sorties du modèle du bâti** et sont maintenant fournies comme deux pièces
distinctes. Il y a donc deux versions du bâti, et il faut choisir en connaissance de cause :

.. list-table::
   :header-rows: 1
   :widths: 35 65

   * - Fichier
     - Contenu
   * - :download:`base.stp <resources/cad/base.stp>`
     - le bâti **sans** les butées — c'est la version de référence
   * - :download:`base_with_stoppers.stp <resources/cad/base_with_stoppers.stp>`
     - l'ancienne version, bâti **et** butées d'un seul tenant
   * - :download:`stopper_01.stp <resources/cad/stopper_01.stp>` |br|
       :download:`stopper_02.stp <resources/cad/stopper_02.stp>`
     - les deux butées, séparément

Les butées sont aussi disponibles directement en maillage, pour ceux qui veulent les
manipuler sans repasser par un modeleur :
:download:`stopper_01.stl <resources/cad/stopper_01.stl>` et
:download:`stopper_02.stl <resources/cad/stopper_02.stl>`,
ainsi que le bâti sans butées :download:`base.stl <resources/cad/base.stl>`.

.. note::

   Séparer les butées du bâti rend le modèle plus souple : on peut les déplacer pour changer
   le débattement autorisé, les supprimer pour étudier le mécanisme sans limite, ou les
   déclarer comme géométries de **collision** afin que le simulateur fasse respecter les
   butées au lieu de se contenter des bornes ``q1 ∈ [30°, 170°]`` et ``q4 ∈ [10°, 150°]``
   déclarées dans ``config/geometry.yaml``.

.. warning::

   **Ces butées ne font pour l'instant partie ni de l'URDF ni du modèle MuJoCo du projet
   ROS 2.** Les fichiers sont fournis pour pouvoir expérimenter, mais le modèle simulé
   utilise toujours le bâti sans butées et des bornes articulaires purement numériques.
   Leur intégration reste à faire.

   Attention aussi : ces maillages sortent du modeleur **en millimètres et dans le repère de
   l'assemblage CAO**. Avant de les utiliser dans un URDF ou un MJCF, il faut les ramener en
   **mètres** et dans le **repère du corps** porteur, comme le fait
   ``five_bars_description/tools/convert_cad.py`` pour les cinq pièces principales.

=====================================
Conversion des modèles 3D en collada
=====================================

Pour convertir les modèles 3D en collada (dae), vous pouvez utiliser le logiciel freecad.
   
   #. :download:`base.dae <resources/cad/base.dae>`
   #. :download:`link1.dae <resources/cad/link1.dae>`
   #. :download:`link2.dae <resources/cad/link2.dae>`
   #. :download:`link3.dae <resources/cad/link3.dae>`
   #. :download:`link4.dae <resources/cad/link4.dae>`

=========================
Création du fichier URDF
=========================

Dans un fichier URDF les modèles 3D sont référencés par des balises ``<mesh>``.
Le projet utilise des fichiers ``.stl`` (dossier ``five_bars_description/meshes``), obtenus à partir des ``.dae``
avec le script ``five_bars_description/tools/convert_cad.py``.

Structure du fichier
====================

L'URDF est le fichier ``five_bars_description/urdf/five_bars.urdf.xacro``.
Il est écrit en **xacro** : il lit les longueurs et les limites des moteurs dans ``config/geometry.yaml``,
pour qu'elles ne soient écrites qu'à un seul endroit.

Il décrit les corps (``<link>``) et les liaisons qui les relient (``<joint>``) :

.. code-block:: text

   base
   ├── joint_q1 (moteur gauche) ── link1 ── joint_A2 ── link2 ── pen_tip (stylo)
   └── joint_q4 (moteur droit)  ── link4 ── joint_A4 ── link3

* ``joint_q1`` et ``joint_q4`` sont les deux moteurs. Leurs limites sont celles de ``geometry.yaml``.
* ``joint_A2`` et ``joint_A4`` sont des pivots libres, sans moteur.
* ``pen_tip`` est la pointe du stylo, fixée sur ``link2``.

L'option ``ros2_control:=true`` ajoute la description des moteurs pour ``ros2_control``.
Elle ne change pas le robot affiché dans RViz.

Choix fait pour la chaîne fermée
================================

Dans le robot réel, ``link2`` et ``link3`` sont reliés en A3 : c'est une **chaîne fermée**.
Un URDF ne sait pas décrire une chaîne fermée : chaque corps ne peut avoir qu'un seul parent.

La boucle est donc **ouverte en A3** dans l'URDF, et la fermeture est calculée à part :

#. seuls les angles des moteurs ``q1`` et ``q4`` sont connus ;
#. le nœud ``state_updater`` calcule avec MuJoCo les angles des pivots libres A2 et A4 qui referment la chaîne ;
#. ``robot_state_publisher`` utilise ces quatre angles et l'URDF pour placer chaque corps dans RViz.

Ainsi, les deux avant-bras se rejoignent bien en A3 dans RViz.

Test de l'URDF
==============

Le test ``five_bars_bringup/test/test_urdf.py`` vérifie que :

* les longueurs et les limites de l'URDF sont celles de ``geometry.yaml`` ;
* avec les angles calculés par MuJoCo, les deux avant-bras se rejoignent en A3 et le stylo est au même endroit
  que dans la simulation.

Il est lancé automatiquement par GitHub à chaque push.
Pour vérifier qu'il sait détecter une erreur, la longueur d'un bras a été modifiée de 2 mm dans l'URDF : le test échoue.

.. _five_bars_rviz:

=========================
Visualisation avec RViz
=========================

RViz affiche le robot à partir de l'URDF et des angles reçus par ROS2. Il ne simule rien.

Dans un terminal classique, depuis la racine du dépôt :

.. code-block:: bash

   cd mujoco/five_bars_ws
   docker/start.sh ros2 launch five_bars_bringup sim_gui.launch.py rviz:=true

Trois fenêtres s'ouvrent : la simulation MuJoCo, des curseurs pour régler ``q1`` et ``q4``, et RViz.
En bougeant les curseurs, le robot doit bouger de la même façon dans MuJoCo et dans RViz, avec les
deux avant-bras toujours reliés en A3.

.. figure:: resources/img/rviz_five_bars.png
   :align: center
   :width: 80%
   :alt: Le système 5 barres affiché dans RViz

   Le système 5 barres dans RViz : bras gauche en vert, bras droit en bleu, stylo en rouge, chaîne fermée en A3
