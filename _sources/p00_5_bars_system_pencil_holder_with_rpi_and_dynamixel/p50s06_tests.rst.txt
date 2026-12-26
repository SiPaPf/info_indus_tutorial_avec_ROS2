.. _five_bars_tests:

#####################
Tests et validation
#####################

Le projet contient **31 tests automatiques, tous réussis** le 26 décembre 2026.
La version testée est le commit ``4a951ee`` (identifiant donné par ``git log`` ou par la page *Commits* de GitHub).
Les outils sont présentés dans le chapitre :doc:`Tester le code </c03_test_your_code/p03s00_index>`.

***********
Démarche
***********

Le projet a pour objectif de s'appuyer sur la méthode de **développement piloté par les tests** (TDD, *test-driven development*) :

#. écrire un test qui décrit le résultat attendu ;
#. le lancer et le voir échouer, puisque le code n'existe pas encore ;
#. écrire le code jusqu'à ce que le test réussisse ;
#. améliorer le code en relançant les tests.

Les modèles géométriques direct (MGD) et inverse (MGI) ont notamment suivi ce développement : leurs tests étaient fournis et les fonctions étaient vides.

Le nœud de contrôle, lui, a été écrit avant son test.
Les tests ajoutés après le code ont donc été essayés sur un code vide ou volontairement faux, pour vérifier qu'ils savent échouer.

*******************
Stratégie de test
*******************

Familles de tests
=================

.. list-table:: Les 31 tests par famille
   :header-rows: 1
   :widths: 21 9 25 45

   * - Famille
     - Nombre
     - Type
     - But
   * - Simulation
     - 5
     - unitaire, Python
     - vérifier la simulation qui sert de référence
   * - Modèles en C++
     - 11
     - unitaire, C++
     - comparer le MGD et le MGI à la simulation
   * - Modèles en Python
     - 10
     - unitaire, Python
     - faire la même comparaison en Python
   * - Cohérence
     - 2
     - comparaison
     - vérifier que C++ et Python donnent |br|
       les mêmes nombres
   * - Nœud de contrôle
     - 3
     - intégration, ROS2
     - vérifier les angles envoyés et le refus |br|
       des positions interdites

Simulation comme référence
==========================

Le résultat attendu doit venir d'une autre source que le code testé.
Ici, la simulation MuJoCo amène les moteurs aux angles demandés, puis donne la position du stylo, sans utiliser les formules du MGD et du MGI.

Elle lit toutefois les mêmes longueurs de barres que les modèles (fichier ``five_bars_description/config/geometry.yaml``).
Une longueur fausse n'est donc détectée que par le test de la position de repos, comparée à une cote de la CAO.

Chaque tolérance est choisie au-dessus des imprécisions normales du calcul, et bien en dessous de l'erreur à détecter.
Trop large, elle cacherait une vraie erreur ; trop serrée, elle ferait échouer un modèle juste.

.. list-table:: Tolérances utilisées et justification
   :header-rows: 1
   :widths: 31 17 52

   * - Comparaison
     - Écart accepté
     - Raison du choix
   * - Position du stylo : |br|
       MGD et simulation
     - 0,1 mm
     - Les deux calculent la même position : seuls restent |br|
       les arrondis et le petit écart de fermeture |br|
       des barres dans la simulation.
   * - Angles : |br|
       MGI et simulation
     - 0,001 rad (0,06°)
     - Une petite erreur de position donne une erreur |br|
       d'angle, plus grande si le bras de levier est court.
   * - Stylo arrivé sur la cible, |br|
       en simulation
     - 0,5 mm
     - S'y ajoute l'erreur des moteurs simulés, qui |br|
       n'atteignent pas exactement leur consigne.
   * - Position de repos : |br|
       simulation et CAO
     - 1 mm
     - Précision de la mesure faite sur la CAO.
   * - Aller-retour |br|
       MGD puis MGI
     - 10\ :sup:`-9` rad
     - Aucune simulation : deux formules enchaînées, |br|
       seuls les arrondis sont admis.
   * - Version C++ et |br|
       version Python
     - 10\ :sup:`-12` (m ou rad)
     - Mêmes formules dans les deux langages : seuls les |br|
       arrondis diffèrent (1,6 × 10\ :sup:`-15` au plus mesuré).

Les cinq premières valeurs sont fournies et justifiées par le cours (voir :ref:`use_simulation_to_write_tests`).
La dernière est un choix du projet, pour le test de cohérence ajouté.

.. _five_bars_tests_limits:

Vérification des limites des moteurs
====================================

**Choix retenu : les limites sont vérifiées dans le nœud de contrôle, pas dans le MGI.**

* Le MGI reste un calcul géométrique : il indique si les barres peuvent atteindre un point.
* Le nœud distingue ainsi un point « inatteignable » d'un point « hors limites » (voir :ref:`five_bars_ros2_package`).
* En contrepartie, un programme qui utilise le MGI sans le nœud doit vérifier les limites lui-même.

Les débattements des moteurs sont écrits en radians dans ``five_bars_description/config/geometry.yaml`` :

.. literalinclude:: ../../../../mujoco/five_bars_ws/src/five_bars_description/config/geometry.yaml
   :language: yaml
   :start-at: limits:

Au démarrage, le nœud reçoit ces valeurs comme paramètres : ``limits.q1`` et ``limits.q4``, chacun sous la forme ``[minimum, maximum]``.
Pour chaque position demandée, il compare ensuite les angles calculés par le MGI à ces bornes :

.. literalinclude:: ../../../../mujoco/five_bars_ws/src/five_bars_control/src/five_bars_control_node.cpp
   :language: cpp
   :start-at: const auto & lim
   :end-before: Float64MultiArray command;
   :dedent: 4
   :caption: Contrôle des limites dans la fonction ``onTarget`` du nœud

* ``q1_ok`` et ``q4_ok`` sont vrais si l'angle est compris entre son minimum et son maximum, bornes incluses.
* Si l'un des deux est faux, le nœud affiche un avertissement et s'arrête avec ``return``, avant la publication : les moteurs ne reçoivent rien.

Deux tests couvrent cette règle : ``DrawingTargetsRespectJointLimits`` pour la zone de dessin et ``test_target_outside_joint_limits_is_refused`` pour le nœud.

*********************
Exécution des tests
*********************

Lancer tous les tests
=====================

Depuis la racine du dépôt :

.. code-block:: bash

   cd mujoco/five_bars_ws
   docker compose -f docker/docker-compose.yml run --rm test

Cette commande compile le projet, lance les 31 tests et copie les rapports dans le dossier ``mujoco/five_bars_ws/test_results``.
Ce dossier est créé au premier lancement et n'est pas suivi par git.

.. _five_bars_tests_shell:

Lancer les tests d'un package
=============================

Ouvrir un terminal dans le conteneur, depuis la racine du dépôt :

.. code-block:: bash

   cd mujoco/five_bars_ws
   docker/start.sh

Puis, dans ce terminal :

.. code-block:: bash

   colcon test --packages-select five_bars_kinematics
   colcon test-result --verbose

Les packages testés sont ``five_bars_mujoco``, ``five_bars_kinematics`` et ``five_bars_control``.

.. note::

   * Après une modification du code C++, relancer ``colcon build`` avant les tests.
   * ``colcon test-result`` annonce **35** tests pour tout le projet : il compte en plus 4 programmes de test entiers.
   * Il relit aussi les résultats des lancements précédents.

*****************
Liste des tests
*****************

Chaque test peut être lancé **seul**, dans le terminal du conteneur (voir :ref:`five_bars_tests_shell`).
Dans les commandes, remplacer ``<nom_du_test>`` par un nom du tableau.

Dans les tableaux, les **16 configurations** combinent :math:`q_1` = 90, 110, 130, 150° et :math:`q_4` = 20, 40, 60, 80°.
Les **12 points de la zone de dessin** combinent x = 2, 4, 6, 8 cm et y = 13, 15, 17 cm.

Simulation (5 tests)
====================

Fichier : ``src/five_bars_mujoco/test/test_sim.py``

.. list-table:: Tests de la classe ``TestFiveBarsSim``
   :header-rows: 1
   :widths: 48 52

   * - Test
     - Ce qu'il vérifie
   * - ``test_home_is_closed``
     - Au repos, les deux avant-bras se rejoignent en :math:`A_3` |br|
       (écart inférieur à 10\ :sup:`-9` m).
   * - ``test_settle_reaches_command_and_keeps_chain_closed``
     - Pour 3 consignes, les moteurs simulés atteignent |br|
       les angles demandés et les barres restent jointes.
   * - ``test_command_is_saturated``
     - Une consigne excessive (10 et -10 rad) est ramenée |br|
       aux limites des moteurs.
   * - ``test_kinematic_closure_matches_dynamic_simulation``
     - Le calcul direct de la position des barres donne |br|
       les mêmes angles que la simulation du mouvement.
   * - ``test_unreachable_configuration_is_reported``
     - Des angles qui croisent les bras (30° et 150°) sont |br|
       signalés comme impossibles.

.. code-block:: bash

   python3 src/five_bars_mujoco/test/test_sim.py TestFiveBarsSim.<nom_du_test>

Modèles géométriques en C++ (11 tests)
======================================

Fichier : ``src/five_bars_kinematics/test/test_kinematics.cpp``

.. list-table:: Tests C++
   :header-rows: 1
   :widths: 17 37 46

   * - Groupe
     - Test
     - Ce qu'il vérifie
   * - ``SimulationHarness``
     - ``HomePenPositionMatchesCad``
     - Au repos, le stylo simulé est à 1 mm près |br|
       à la position mesurée sur la CAO : |br|
       (73,45 ; 202,20) mm.
   * - ``SimulationHarness``
     - ``SimulationTracksCommands``
     - Pour la consigne (120° ; 50°), les moteurs |br|
       simulés atteignent ces angles.
   * - ``ForwardKinematics``
     - ``HomeConfiguration``
     - Au repos, le MGD donne la même position du |br|
       stylo que la simulation.
   * - ``ForwardKinematics``
     - ``MatchesMujocoSimulation``
     - Même comparaison pour les |br|
       16 configurations.
   * - ``ForwardKinematics``
     - ``PenOffsetIsTakenIntoAccount``
     - Le MGD place le stylo à la bonne distance |br|
       de l'articulation :math:`A_3`, et non sur elle.
   * - ``ForwardKinematics``
     - ``UnassemblableConfigurationReturnsNullopt``
     - Le MGD trouve une solution pour |br|
       (110° ; 60°) et n'en renvoie aucune pour |br|
       (30° ; 150°), où les barres ne peuvent pas |br|
       se rejoindre.
   * - ``InverseKinematics``
     - ``MatchesMujocoSimulation``
     - Pour les 16 configurations, le MGI |br|
       retrouve les angles des moteurs à partir |br|
       de la position simulée du stylo.
   * - ``InverseKinematics``
     - ``ReachesTargetsInSimulation``
     - Pour les 12 points de la zone de dessin, |br|
       les angles du MGI amènent bien le stylo |br|
       simulé sur le point.
   * - ``InverseKinematics``
     - ``InverseOfForwardIsIdentity``
     - Appliquer le MGD puis le MGI redonne les |br|
       angles de départ, pour les |br|
       16 configurations.
   * - ``InverseKinematics``
     - ``UnreachablePointReturnsNullopt``
     - Le MGI trouve une solution pour (7 ; 17) |br|
       cm et n'en renvoie aucune pour un point |br|
       trop loin (50 ; 50) cm ou trop près |br|
       (0 ; 0).
   * - ``InverseKinematics``
     - ``DrawingTargetsRespectJointLimits``
     - Pour les 12 points de la zone de dessin, |br|
       les angles du MGI respectent les limites |br|
       des moteurs.

.. code-block:: bash

   ./build/five_bars_kinematics/test_kinematics_cpp --gtest_filter=<groupe>.<nom_du_test>

Modèles géométriques en Python (10 tests)
=========================================

Fichier : ``src/five_bars_kinematics/test/test_kinematics.py``

Ces tests font les mêmes vérifications que les 10 premiers tests C++, dans le même ordre, sur la version Python des modèles.

.. list-table:: Tests Python
   :header-rows: 1
   :widths: 34 66

   * - Classe
     - Test
   * - ``TestSimulationHarness``
     - ``test_home_pen_position_matches_cad``
   * - ``TestSimulationHarness``
     - ``test_simulation_tracks_commands``
   * - ``TestForwardKinematics``
     - ``test_home_configuration``
   * - ``TestForwardKinematics``
     - ``test_matches_mujoco_simulation``
   * - ``TestForwardKinematics``
     - ``test_pen_offset_is_taken_into_account``
   * - ``TestForwardKinematics``
     - ``test_unassemblable_configuration_returns_none``
   * - ``TestInverseKinematics``
     - ``test_matches_mujoco_simulation``
   * - ``TestInverseKinematics``
     - ``test_reaches_targets_in_simulation``
   * - ``TestInverseKinematics``
     - ``test_inverse_of_forward_is_identity``
   * - ``TestInverseKinematics``
     - ``test_unreachable_point_returns_none``

.. code-block:: bash

   python3 src/five_bars_kinematics/test/test_kinematics.py <classe>.<nom_du_test>

Le test des limites n'existe qu'en C++, la version utilisée par le nœud.

Cohérence entre C++ et Python (2 tests)
=======================================

Fichier : ``src/five_bars_kinematics/test/test_cpp_python_consistency.py``

.. list-table:: Tests de la classe ``TestCppPythonConsistency``
   :header-rows: 1
   :widths: 36 64

   * - Test
     - Ce qu'il vérifie
   * - ``test_forward_kinematics``
     - Les deux MGD donnent la même position, ou refusent tous les |br|
       deux, pour 225 couples d'angles couvrant la plage des moteurs.
   * - ``test_inverse_kinematics``
     - Les deux MGI donnent les mêmes angles, ou refusent tous les |br|
       deux, pour 972 points, atteignables ou non.

La première commande indique où se trouve la version C++ compilée ; elle est à lancer une fois par terminal.

.. code-block:: bash

   export FIVE_BARS_KINEMATICS_C_API=build/five_bars_kinematics/libkinematics_c_api.so

.. code-block:: bash

   python3 src/five_bars_kinematics/test/test_cpp_python_consistency.py TestCppPythonConsistency.<nom_du_test>

Nœud de contrôle (3 tests)
==========================

Fichier : ``src/five_bars_control/test/test_control_node.py``

Le programme démarre le vrai nœud, lui envoie une position et lit les angles publiés.

.. list-table:: Tests de la classe ``TestControlNode``
   :header-rows: 1
   :widths: 44 56

   * - Test
     - Ce qu'il vérifie
   * - ``test_valid_target_is_sent_to_motors``
     - Pour 2 positions valides, le nœud publie une seule |br|
       commande, avec les angles attendus dans l'ordre :math:`q_1`, :math:`q_4`.
   * - ``test_target_outside_joint_limits_is_refused``
     - Pour 4 positions hors limites, le nœud répond |br|
       « hors limites » et ne publie rien. Chaque position |br|
       dépasse une seule des 4 limites : un échec indique donc |br|
       laquelle est mal contrôlée.
   * - ``test_unreachable_target_is_refused``
     - Pour (50 ; 50) cm, le nœud répond « inatteignable » et |br|
       ne publie rien.

La première commande indique où se trouve le nœud compilé ; elle est à lancer une fois par terminal.

.. code-block:: bash

   export FIVE_BARS_CONTROL_NODE=build/five_bars_control/five_bars_control_node

.. code-block:: bash

   python3 src/five_bars_control/test/test_control_node.py TestControlNode.<nom_du_test>

Ces tests utilisent un réseau ROS2 séparé (``ROS_DOMAIN_ID`` 87), pour ne pas commander un robot ou une simulation déjà en marche.

***********************
Résultats et analyse
***********************

Comparaison des versions du code
================================

La suite actuelle de 31 tests a été lancée sur trois états du code.
Elle en comptait 25 au début du projet ; les tests des limites, de cohérence et du nœud ont été ajoutés ensuite.

.. list-table:: Tests réussis selon l'avancement du code
   :header-rows: 1
   :widths: 31 23 23 23

   * - Famille
     - État initial |br|
       (modèles vides)
     - MGD seul
     - Version actuelle |br|
       (MGD et MGI)
   * - Simulation
     - 5 sur 5
     - 5 sur 5
     - 5 sur 5
   * - Modèles en C++
     - 2 sur 11
     - 6 sur 11
     - 11 sur 11
   * - Modèles en Python
     - 2 sur 10
     - 6 sur 10
     - 10 sur 10
   * - Cohérence
     - 0 sur 2
     - 1 sur 2
     - 2 sur 2
   * - Nœud de contrôle
     - 0 sur 3
     - 0 sur 3
     - 3 sur 3
   * - **Total**
     - **9 sur 31**
     - **18 sur 31**
     - **31 sur 31**

* **État initial :** les 9 tests réussis vérifient seulement la simulation.
* **MGD seul :** les 13 échecs restants ont tous besoin du MGI, y compris ceux du nœud.
* **Version actuelle :** le MGD, le MGI et le nœud passent tous leurs tests.

Détection d'erreurs volontaires
===============================

Quatre erreurs ont été introduites une par une dans le code, puis retirées, pour vérifier que les tests les détectent.

**1. Décalage du stylo oublié**, dans la fonction ``forwardKinematics`` de ``five_bars_kinematics/src/kinematics.cpp`` :

.. code-block:: diff

   -  p.x = x3 + g.pen_dx * u2x - g.pen_dy * u2y;
   -  p.y = y3 + g.pen_dx * u2y + g.pen_dy * u2x;
   +  p.x = x3;
   +  p.y = y3;

Le MGD donne alors la position de l'articulation :math:`A_3` au lieu de celle du stylo, soit 26,4 mm d'écart.
Le programme compile et la position reste plausible. Cinq tests échouent :

* ``ForwardKinematics.HomeConfiguration``, ``ForwardKinematics.MatchesMujocoSimulation`` et ``ForwardKinematics.PenOffsetIsTakenIntoAccount`` : le MGD ne correspond plus à la simulation, pour les 16 configurations testées ;
* ``InverseKinematics.InverseOfForwardIsIdentity`` : le MGI ne retrouve plus les angles de départ ;
* ``TestCppPythonConsistency.test_forward_kinematics`` : le C++ ne donne plus la même position que le Python, resté juste, pour 224 couples d'angles sur 225.

``InverseKinematics.MatchesMujocoSimulation`` réussit toujours : l'erreur est donc dans le MGD, pas dans le MGI.

**2. Erreurs dans le nœud**, dans la fonction ``onTarget`` de ``five_bars_control/src/five_bars_control_node.cpp`` :

.. list-table:: Erreurs introduites dans le nœud
   :header-rows: 1
   :widths: 40 60

   * - Modification
     - Tests de ``TestControlNode`` en échec
   * - Limites non vérifiées : |br|
       ``q1_ok = true`` et ``q4_ok = true``
     - ``test_target_outside_joint_limits_is_refused``, |br|
       pour ses 4 positions
   * - Minimum de :math:`q_4` oublié : |br|
       ``q4_ok = q->q4 <= lim.q4[1]``
     - ``test_target_outside_joint_limits_is_refused``, |br|
       pour la seule position « q4 trop petit »
   * - Angles inversés : |br|
       ``command.data = {q->q4, q->q1}``
     - les 3 tests, car chacun vérifie aussi |br|
       les angles envoyés pour une position valide

Fiabilité des tests
===================

Les essais suivants modifient les tests ou la simulation, et non les modèles, pour comprendre ce qui rend un test fiable.
Ils ont été faits avec les 10 tests C++ et les 10 tests Python présents au début du projet.

Longueur de barre fausse
------------------------

**Question.** Les tests détectent-ils une erreur dans les dimensions du robot ?

**Modification**, dans ``five_bars_description/config/geometry.yaml``, suivie de ``python3 tools/generate_models.py`` pour mettre à jour la simulation :

.. code-block:: diff

   -  l2: 0.157000
   +  l2: 0.146300

**Observation.** Un seul test échoue en C++, ``HomePenPositionMatchesCad``, ainsi que son équivalent en Python : le stylo est décalé de 9,8 mm en x et de 6,6 mm en y, pour 1 mm toléré.

**Analyse.** Les modèles et la simulation lisent la même longueur : ils se trompent ensemble et restent d'accord. Seul un test qui compare à une mesure extérieure, ici la CAO, voit l'erreur.

Choix des tolérances
--------------------

**Question.** Quel est l'effet d'une tolérance trop large, ou relative au lieu d'absolue ?

**Modification 1**, dans ``test_kinematics.cpp``, avec l'erreur du stylo placé en :math:`A_3` :

.. code-block:: diff

   -constexpr double kPosTol = 1e-4;     // 0.1 mm
   +constexpr double kPosTol = 2e-3;     // 2 mm

**Observation.** Dans ``ForwardKinematics.MatchesMujocoSimulation``, 28 comparaisons sur 32 échouent, au lieu de 32. Quatre écarts en y, de 0,2 à 1,5 mm, ne sont plus signalés.

**Modification 2**, dans ``test_home_configuration`` de ``test_kinematics.py`` :

.. code-block:: diff

   -np.testing.assert_allclose(result, pen[:2], atol=POS_TOL)
   +np.testing.assert_allclose(result, pen[:2], rtol=POS_TOL)

**Observation.** Le test réussit toujours, mais l'écart permis dépend maintenant de la position : par le calcul, il passe de 0,1 mm à 0,007 mm en x et 0,020 mm en y.

**Analyse.** Une tolérance trop large laisse passer une partie des erreurs. Pour une position, elle doit être absolue (``atol``) : une tolérance relative (``rtol``) tend vers 0 près de l'origine.

Remise à zéro de la simulation
------------------------------

**Question.** Que se passe-t-il si la simulation n'est pas remise à zéro avant chaque test ?

**Modification**, dans ``test_kinematics.cpp`` :

.. code-block:: diff

      void SetUp() override
      {
   -    sim_->reset();
        geometry_ = sim_->geometry();
      }

Les tests ont ensuite été lancés dans l'ordre normal, puis dans 8 ordres aléatoires (graines 1 à 8) :

.. code-block:: bash

   ./build/five_bars_kinematics/test_kinematics_cpp --gtest_shuffle --gtest_random_seed=1

**Observation.** Les 10 tests réussissent dans l'ordre normal. En ordre aléatoire, ``HomePenPositionMatchesCad`` échoue dans 4 essais sur 8.

**Analyse.** Les tests partagent la même simulation. Sans remise à zéro, le test de la position de repos lit la position laissée par le test précédent. L'ordre normal cache ce défaut : chaque test doit être indépendant des autres.

Attente de la stabilisation
---------------------------

**Question.** Peut-on lire la position du stylo sans attendre que le robot simulé soit immobile ?

**Modification** : dans ``mujoco_five_bars.hpp``, le maintien de 0,6 s est supprimé et l'attente réduite de 5000 à 5 pas. Dans ``test_kinematics.cpp``, les vérifications de stabilité sont retirées :

.. code-block:: diff

   -    EXPECT_TRUE(sim_->settle(q1, q4)) << "la simulation n'a pas convergé";
   -    EXPECT_LT(sim_->closureError(), 1e-6) << "chaîne non fermée dans la simulation";
   +    sim_->settle(q1, q4);

**Observation.** 4 tests sur 10 échouent, avec des écarts de 0,11 à 0,32 mm dans le test du MGD, pour 0,1 mm toléré.

**Analyse.** L'échec est trompeur : le modèle semble légèrement faux, alors que le robot simulé bouge encore. Vérifier la stabilisation avant de lire la position permet d'afficher la vraie cause.

Aller-retour MGD puis MGI
-------------------------

**Question.** Retrouver les angles de départ en appliquant le MGD puis le MGI suffit-il à valider les modèles ?

**Réponse, par raisonnement et sans essai.** Non. Si le décalage du stylo était oublié dans les deux modèles, les erreurs se compenseraient : l'aller-retour serait parfait et le robot dessinerait au mauvais endroit.

**Analyse.** ``InverseOfForwardIsIdentity`` vérifie que les deux modèles sont cohérents, pas qu'ils sont exacts. La comparaison avec la simulation reste nécessaire.

*****************************
Tests automatiques sur GitHub
*****************************

Fonctionnement
==============

Le fichier ``.github/workflows/ci.yml`` compile le projet et lance les 31 tests à chaque envoi de code et à chaque pull request.

* La ligne ``build-and-test`` de la pull request est verte si tout réussit, rouge sinon.
* Le détail se lit dans l'onglet *Actions* du dépôt.

Deux réglages de ``ci.yml`` rendent ce résultat fiable. Chacun a été retiré, avec une erreur volontaire dans le code (stylo placé en :math:`A_3`, 5 tests sur 31 en échec), pour observer son effet.

Option ``--return-code-on-test-failure``
----------------------------------------

.. code-block:: bash

   colcon test --event-handlers console_direct+ --return-code-on-test-failure; ret=$?
   ...
   exit $ret

**Rôle.** GitHub ne lit pas les tests : il regarde seulement le code de retour de la commande, 0 pour un succès, une autre valeur pour un échec.
Par défaut, ``colcon test`` renvoie 0 dès que les tests ont pu être lancés, même si certains échouent. Avec l'option, il renvoie une erreur dès qu'un test échoue.
Ce code est gardé dans ``ret``, le temps de copier les résultats, puis renvoyé à GitHub par ``exit $ret``.

**Question.** Sans cette option, ``build-and-test`` est-il vert ou rouge ?

**Observation.** 5 tests échouent dans les deux cas. ``build-and-test`` est rouge avec l'option et **vert sans elle**.

**Analyse.** C'est la panne la plus grave : une erreur peut être fusionnée sans que personne ne la remarque.

Condition ``if: always()``
--------------------------

.. code-block:: yaml

   - name: Rapport de tests
     if: always()
   ...
   - name: Archive des résultats
     if: always()

**Rôle.** Par défaut, GitHub saute les étapes qui suivent un échec. ``if: always()`` exécute l'étape dans tous les cas.
Elle est placée sur les deux étapes qui suivent les tests : la publication du rapport et l'archivage des résultats.

**Question.** Que devient le rapport si les deux ``if: always()`` sont retirés et que des tests échouent ?

**Observation.** ``build-and-test`` est bien rouge, mais les deux étapes sont ignorées : il n'y a ni rapport, ni archive ``test-results``.

**Analyse.** Le rapport disparaît au moment où il est utile. Il ne reste que le journal brut pour trouver les tests en échec.

Les deux réglages sont complémentaires : le premier donne le bon verdict, le second permet de le comprendre.

Correction du rapport de tests
==============================

Au premier passage, GitHub affichait **26 tests au lieu de 31**.

* **Cause :** les 5 tests de ``five_bars_mujoco`` rangent leur résultat dans ``build/five_bars_mujoco/pytest.xml``, un emplacement que la commande de copie oubliait.
* **Correction :** ``build/*/pytest.xml`` a été ajouté dans ``ci.yml`` et dans ``docker-compose.yml``, qui doivent rester identiques.
* **Résultat :** le rapport affiche 31 tests. Le verdict était déjà juste, car il vient de ``colcon test`` et non du rapport.

Image Docker
============

Cette partie répond à deux exercices du cours (voir :ref:`create_ci_for_tests`).

Cache et ordre des étapes
-------------------------

**Question.** Combien de temps prend la construction de l'image quand seul un commentaire du code a changé ? Que se passerait-il si la ligne ``COPY src /ws/src`` était placée juste après le ``FROM`` de l'étage ``base`` ?

**Modification**, dans ``docker/Dockerfile``, pour comparer les deux ordres :

.. code-block:: diff

    FROM ros:${ROS_DISTRO}-ros-base AS base
   +COPY src /ws/src
    ...
    FROM base AS ci
   -COPY src /ws/src

Dans les deux cas, un commentaire de ``kinematics.cpp`` a ensuite été modifié, puis l'image reconstruite.

**Observation.** Sur GitHub, la première construction, sans cache, dure 134 s. Après la modification du commentaire :

.. list-table:: Étapes refaites après une modification du code
   :header-rows: 1
   :widths: 44 28 28

   * - Étape
     - Code copié après |br|
       les outils (retenu)
     - Code copié |br|
       au début
   * - Installer les paquets ROS2
     - reprise du cache
     - refaite
   * - Installer MuJoCo
     - reprise du cache
     - refaite
   * - Compiler le projet
     - refaite
     - refaite
   * - **Durée totale sur GitHub** (1 essai)
     - **83 s**
     - **120 s**
   * - **Durée totale sur un ordinateur du projet** |br|
       (moyenne de 3 et 2 essais)
     - **69 s**
     - **276 s**

**Analyse.** Docker garde le résultat de chaque étape dans un cache. Quand une étape change, il la refait, **ainsi que toutes les suivantes**.
Le code change souvent, les outils rarement : le code est donc copié après l'installation des outils.
L'écart dépend surtout du temps d'installation des paquets, plus long sur l'ordinateur du projet que sur GitHub.

Version de MuJoCo
-----------------

**Question.** Les tests passent-ils avec la dernière version de MuJoCo ? Quel est l'intérêt, et le risque, de ne pas fixer cette version ?

**Modification**, dans ``docker/Dockerfile`` :

.. code-block:: diff

   -ARG MUJOCO_VERSION=4.0.1
   +ARG MUJOCO_VERSION=4.2.0

**Observation.** Les 31 tests réussissent avec la version 4.2.0, la plus récente au 26 décembre 2026.

**Analyse.** Sans version fixée, le projet profite des corrections. Mais une nouvelle version pourrait faire échouer les tests sans que le code ait changé.
La version 4.0.1 est donc conservée, pour que toute l'équipe utilise la même référence.

*****************
Limites connues
*****************

* **Robot réel :** les tests utilisent la simulation ou le nœud seul.
* **Collisions :** aucun test ne vérifie que les barres ne se touchent pas ou ne heurtent pas un objet.
* **Trajectoire :** les tests vérifient que le stylo arrive au bon point, pas la ligne qu'il trace entre deux positions.
* **Zone de dessin :** les limites des moteurs sont vérifiées sur 12 points seulement.

***********************************
Perspective : essais sur robot réel
***********************************

La prochaine étape est de vérifier le MGD sur le vrai robot. Ces essais ne sont pas encore réalisés.

**Difficulté.** Le MGD donne la position du stylo dans le repère :math:`R_0`, dont l'origine est l'axe du moteur gauche. Sur le vrai robot, cette origine est difficile à situer précisément sur la feuille.

**Choix proposé.** Comparer des **distances entre points** plutôt que des positions : une distance ne dépend pas du repère.

Protocole :

#. Fixer une feuille sous le stylo. Ni la feuille ni le robot ne doivent bouger pendant l'essai.
#. Amener le stylo aux 4 coins d'un rectangle de la zone de dessin : (2 ; 13), (2 ; 17), (8 ; 17) et (8 ; 13) cm.
#. À chaque coin, à l'arrêt, marquer le point et lire les angles **réels** des moteurs, et non les consignes.
#. Mesurer les 6 distances entre les points : 4 côtés et 2 diagonales.
#. Calculer avec le MGD la position de chaque point à partir des angles lus, puis les 6 mêmes distances, et comparer.
#. Revenir 5 fois sur un même coin, par des sens différents, pour mesurer la répétabilité.

La tolérance de 0,1 mm utilisée en simulation serait trop sévère : la précision des moteurs, le jeu mécanique, les écarts de fabrication, la largeur du trait et la mesure s'ajoutent.
Une tolérance de **1 mm** est retenue pour l'instant. C'est une hypothèse, à ajuster selon la répétabilité mesurée.

**Limite de la méthode.** Elle ne voit pas un décalage ou une rotation de tout le dessin, ni un petit décalage du zéro des moteurs. Ce zéro doit donc être contrôlé séparément.
