<div align="center">

# Dissonance

**Un jeu de plateforme 2D sous Unity, entre une surface lumineuse et des grottes sombres.**

[![Jouer en ligne](https://img.shields.io/badge/jouer-en%20ligne-7c3aed)](https://dissonance-kohl.vercel.app/)
![Unity](https://img.shields.io/badge/Unity-2022-000000?logo=unity)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![WebGL](https://img.shields.io/badge/WebGL-990000?logo=webgl&logoColor=white)

[Jouer dans le navigateur](https://dissonance-kohl.vercel.app/)

<img src="docs/images/jeu.webp" alt="Une partie de Dissonance" width="900">

</div>

Dissonance est un jeu de plateforme construit autour d'un contraste : une surface
lumineuse et colorée cache des grottes sombres et oppressantes. Le projet met
l'accent sur la physique, la sensation de jeu et une architecture propre, de la
conception jusqu'au déploiement WebGL.

> Ce dépôt contient le build WebGL publié en ligne.

## Fonctionnalités

| Fonctionnalité | Ce qu'elle fait |
|---|---|
| **Contrôleur du joueur** | Déplacements fluides avec le nouveau système d'inputs d'Unity, gravité dynamique, matériaux sans friction et escalade. |
| **Ennemis** | Plusieurs comportements : ennemis au sol qui détectent le vide, abeilles en patrouille aérienne, poissons à trajectoire verticale. |
| **Speedrun et score** | Chronomètre global conservé entre les niveaux, pièces et points de vie affichés en temps réel. |
| **Niveaux** | Construction modulaire avec les Rule Tiles. |
| **Lumière dynamique** | Éclairage 2D animé (torches qui vacillent) pour l'ambiance souterraine. |
| **Caméra** | Cinemachine en mode State-Driven : la vue zoome à l'arrêt et s'élargit en course ou en escalade. |
| **Menus** | Menu principal, pause, victoire, game over, options (plein écran, volume en décibels). |
| **Son** | Effets sonores contextuels et musiques gérés par l'Audio Mixer. |

## Architecture technique

- **Singletons persistants** : `GameSession` et `ScenePersist` (`DontDestroyOnLoad`) conservent l'état de la partie, les statistiques et les objets déjà détruits entre les scènes.
- **Physique** : `Rigidbody2D` et `Collider2D` (triggers, colliders composites), calculs de collision limités grâce à la Layer Collision Matrix.
- **Animations** : Animator Controller piloté comme une machine à états, avec booléens et triggers.
- **Interface** : TextMeshPro et Canvas adaptés aux différentes résolutions.

<div align="center">
<img src="docs/images/menu.webp" alt="Menu principal" width="700">
</div>

## Jouer en local

Le build WebGL doit être servi par un serveur web :

```bash
python -m http.server
```

Puis ouvrez http://localhost:8000.

## Crédits

- Conception et développement : Antoine Benjamin Pierrot
- Graphismes : [Kenney](https://kenney.nl)
- Musiques et effets sonores : IHateTuesdays
- Police : Tiny Worlds

**Stack :** Unity 2022, C#, Cinemachine, 2D Lighting, TextMeshPro, WebGL, Vercel.

## Licence

© 2026 Antoine Benjamin Pierrot. Tous droits réservés pour le code et la conception.
Les ressources graphiques et sonores appartiennent à leurs auteurs respectifs.
