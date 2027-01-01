# Les Braises du Piton

Un petit jeu d'aventure 3D **gratuit** pour Windows, sur une île volcanique inspirée de La Réunion.

[![Extrait d'une partie](images/partie.gif)](https://github.com/Kreadigital974/les-braises-du-piton/releases/latest/download/braises-du-piton.mp4)

**[Voir la vidéo complète (1 minute)](https://github.com/Kreadigital974/les-braises-du-piton/releases/latest/download/braises-du-piton.mp4)**, jouée par le pilote automatique du jeu.

## Télécharger

**[Télécharger la dernière version (Windows 64 bits, 62 Mo)](https://github.com/Kreadigital974/les-braises-du-piton/releases/latest/download/LesBraisesDuPiton.zip)**

1. Décompresse le fichier `.zip`.
2. Ouvre `LesBraisesDuPiton.exe`, en gardant les fichiers `.dll` à côté.

Le jeu n'est pas signé : Windows peut afficher « Windows a protégé votre ordinateur ». Choisis *Informations complémentaires*, puis *Exécuter quand même*. L'empreinte du fichier est indiquée sur la page de la version.

Aucun compte, aucune publicité, aucune collecte de données. Il faut une carte graphique compatible Vulkan.

Le jeu est aussi sur [Gumroad](https://kreaadmin.gumroad.com/l/vlfzoo) (gratuit) et sur [kreadigital974.com/jeu](https://kreadigital974.com/jeu/).

## But du jeu

Récupère les 5 braises en suivant les rayons orange, malgré les gardes. Deux sont enterrées : creuse la colline à coups de boules de feu.

| Action | Touche |
|---|---|
| Bouger | ZQSD ou flèches |
| Regarder | Souris |
| Boule de feu | Clic gauche |
| Sauter | Espace |
| Courir | Maj |
| Libérer la souris | Échap |
| Plein écran | F11 |

![Colline creusable](images/colline.jpg)
![Le piton](images/piton.jpg)

## Comment il a été fait

C'est un jeu d'essai, réalisé avec l'aide d'une IA (Claude) et dix outils libres : [Godot](https://github.com/godotengine/godot), [Jolt Physics](https://github.com/jrouwe/JoltPhysics), [Recast Navigation](https://github.com/recastnavigation/recastnavigation), [FastNoiseLite](https://github.com/Auburn/FastNoiseLite), [meshoptimizer](https://github.com/zeux/meshoptimizer), [Terrain3D](https://github.com/TokisanGames/Terrain3D), [Voxel Tools](https://github.com/Zylann/godot_voxel), [Effekseer](https://github.com/effekseer/Effekseer), [Material Maker](https://github.com/RodZill4/material-maker) et [ozz-animation](https://github.com/guillaumeblanc/ozz-animation).

Personnage et mouvements : [Quaternius](https://quaternius.com), Universal Animation Library (CC0). Les textes de licence sont dans le dossier `LICENCES` du téléchargement.

## Conditions

Jeu © 2027 [KréaDigital 974](https://kreadigital974.com). Tu peux y jouer et le partager gratuitement, sans le modifier ni le revendre. Les outils libres gardent leurs propres licences.

Un bug ou une idée ? Ouvre une [discussion dans « Issues »](https://github.com/Kreadigital974/les-braises-du-piton/issues).
