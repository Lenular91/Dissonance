# Dissonance 🌑

**Dissonance** est un jeu de plateforme 2D développé sous Unity. Construit autour d'un fort contraste thématique (une surface lumineuse dissimulant des grottes sombres et oppressantes), ce projet a pour objectif d'offrir une expérience de jeu fluide avec un accent particulier sur la physique, le *Game Feel* et l'architecture technique.

🎮 **[Jouer à Dissonance (Lien du Build)](https://dissonance-kohl.vercel.app/)**

---

## 🌟 Fonctionnalités Principales

### Gameplay & Mécaniques

* **Contrôleur Joueur Personnalisé :** Mouvements 2D fluides exploitant le *nouveau système d'inputs d'Unity*, avec gestion de la gravité dynamique, matériaux physiques sans friction et mécanique d'escalade.
* **Bestiaire Varié :** Programmation de plusieurs comportements ennemis (IA terrestre avec détection de vide, abeilles en patrouille aérienne, poissons à trajectoire verticale).
* **Speedrun & Scoring :** Intégration d'un chronomètre global persistant pour le speedrun, couplé à un système de collecte (pièces et points de vie) affiché via un HUD dynamique en temps réel.
* **Level Design Organique :** Génération des niveaux optimisée grâce au système de **Rule Tiles**, permettant une construction modulaire et cohérente des environnements.

### Immersion Visuelle et Sonore

* **Lumières Dynamiques (2D Lighting) :** Développement de scripts dédiés pour animer les sources de lumière (effet de vacillement sur les torches), renforçant l'ambiance des niveaux souterrains.
* **Caméra Intelligente :** Utilisation de **Cinemachine** (State-Driven Camera) pour modifier dynamiquement la taille de la vue selon l'état du joueur (zoom en attente, dézoom en pleine course ou en escalade).
* **Interface Complète (UI) :** Flow de menus complet (Main Menu, Pause, Victory, Game Over) et système d'Options fonctionnel (bascule plein écran et réglage du volume via conversion logarithmique en décibels).
* **Sound Design :** Retour audio complet avec SFX contextuels (interactions, UI) et musiques de fond gérées via l'Audio Mixer.

---

## ⚙️ Architecture Technique (Under the Hood)

Ce projet met en avant l'utilisation des standards de développement sous Unity (C#) :

* **Pattern Singleton & Persistance :** Création des managers `GameSession` et `ScenePersist` (via `DontDestroyOnLoad`) pour maintenir l'état du jeu, les statistiques et les entités détruites lors des transitions de scènes.
* **Physique & Optimisation :** Utilisation intensive des `Rigidbody2D` / `Collider2D` (Triggers, Composite) et optimisation des calculs de collision via la **Layer Collision Matrix**.
* **Machines à États (FSM) :** Gestion de l'Animator Controller via des variables booléennes et des Triggers pour des transitions d'animations nettes et réactives.
* **UI Responsive :** Utilisation de `TextMeshPro` et du système de Canvas d'Unity pour garantir une interface qui s'adapte aux différentes résolutions.

---

## 🛠️ Crédits et Technologies

* **Moteur de jeu :** Unity 2022+ / C#
* **Développement et Intégration :** [Antoine BENJAMIN PIERROT]
* **Ressources Graphiques :** [Kenney.nl](https://kenney.nl/)
* **Musiques et SFX :** [IHateTuesdays]
* **Police :** [Tiny Worlds]
