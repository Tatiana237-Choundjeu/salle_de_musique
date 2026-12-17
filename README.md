# Salle de musique en réalité virtuelle

## 1. Présentation du projet

Ce projet consiste à concevoir une salle de répétition musicale en réalité virtuelle, inspirée de la salle **Heaven Hall**, située à Biyem-Assi, Yaoundé.

L'objectif est de permettre à un groupe de musique de préparer ses répétitions et ses prestations dans cet environnement virtuel immersif. Les utilisateurs pourront disposer les instruments et les haut-parleurs dans la salle, écouter les différentes pistes audio depuis leurs positions respectives et se déplacer entre plusieurs points d'écoute.

Le projet est réalisé dans le cadre du cours de réalité virtuelle, réalité augmentée et réalité étendue (VR/XR/AR) avec M. Teguia Rodolph.

## 2. Objectifs

Le projet vise à :

- Reconstituer virtuellement cette salle de répétition musicale.
- Construire un environnement 3D respectant les dimensions réelles de la salle.
- Permettre le placement et le déplacement des instruments de musique et des haut-parleurs.
- Intégrer au moins quatre sources audio simultanées et spatialisées.
- Permettre le réglage indépendant du volume de chaque source audio.
- Permettre la mise en sourdine de chaque source indépendamment des autres.
- Proposer trois positions d'écoute afin de comparer le rendu sonore selon l'emplacement de l'utilisateur.

## 3. Fonctionnalités attendues

Les principales fonctionnalités prévues sont :

1. **Reconstitution de la salle :** représentation du sol, des murs, du plafond, des portes et des autres éléments de l'espace.
2. **Disposition des équipements :** placement des instruments et des haut-parleurs dans la salle.
3. **Audio spatialisé :** chaque instrument dispose de sa propre piste audio, associée à sa position dans l'environnement virtuel.
4. **Contrôle du son :** réglage du volume et possibilité de couper individuellement chaque source audio.
5. **Positions d'écoute :** trois emplacements permettent à l'utilisateur d'écouter le groupe depuis différentes zones de la salle.

## 4. Salle choisie

- **Nom :** Heaven Hall
- **Localisation :** Biyem-Assi, Yaoundé, Cameroun.
- **Type d'espace :** salle polyvalente utilisée comme référence pour la conception d'une salle de répétition musicale.

## 5. Équipe du projet

| Nom | Rôle |
|---|---|
| Choungué Noquita Tatiana | Membre de l'équipe |
| Matchoo Fofou Sorelle Leaticia | Membre de l'équipe |

La répartition détaillée des responsabilités est présentée dans le fichier `EQUIPE.md`.

## 6. Organisation du dépôt

```text
salle_de_musique/
│
├── README.md
├── EQUIPE.md
├── MESURES.md
├── SalleDeMusique.jenga
│
├── journal/
│   ├── <matricule_1>.md
│   └── <matricule_2>.md
│
├── docs/
│   └── PIECE.md
│
└── src/
    └── piece/
        └── main.cpp
```

- `README.md` : présentation générale du projet.
- `EQUIPE.md` : composition de l'équipe et répartition des responsabilités.
- `MESURES.md` : mesures des performances réalisées sur les machines des membres.
- `journal/` : suivi individuel du travail de chaque membre.
- `docs/PIECE.md` : présentation de la salle réelle et documentation de ses dimensions.
- `src/piece/` : fichiers sources de la reconstruction de la salle virtuelle.

## 7. Construire et lancer

Le projet utilise **Nkentseu R3D 1.1.0** (NKXR, NKRenderer, NKRHI et NKAudio)
et Jenga 2.12.0 ou plus récent (ou NKCode 1.7.2+). Le kit n'est pas copié dans
ce dépôt.

Le kit R3D Windows fourni a été compilé avec **Clang 18 et libc++**. Il faut
donc utiliser LLVM-MinGW 18.1.8 ; le Clang MSYS2 `ucrt64` lie `libstdc++` et
n'est pas compatible. Le projet sélectionne automatiquement `llvm-mingw` si
le compilateur se trouve dans `E:\Nkentseu\Build\Toolchains\llvm-mingw\bin`.
Pour une autre installation, définir `LLVM_MINGW_BIN` vers son dossier `bin`
avant de lancer Jenga.

Télécharger le kit Windows
[`R3D-1.1.0-windows-x86_64-clang18-libcxx-statique.zip`](https://github.com/Rihen-Universe/Nkentseu-Kits/releases/download/r3d-v1.1.0/R3D-1.1.0-windows-x86_64-clang18-libcxx-statique.zip)
et extraire l'archive dans `E:\Nkentseu\Build\Kit\R3D-1.1.0`. Le dossier
`R3D` de l'archive doit alors se trouver à `E:\Nkentseu\Build\Kit\R3D-1.1.0\R3D`.
Depuis la racine du dépôt, lancer :

```powershell
jenga build
jenga run
```

Le projet cherche par défaut le kit à `E:\Nkentseu\Build\Kit\R3D-1.1.0\R3D`.
Pour un autre emplacement, définir `NKENTSEU_R3D_KIT` vers le dossier contenant
`R3D.jenga` avant d'exécuter Jenga. `jenga run --build` permet de construire
puis lancer en une commande.

Le point d'entrée reprend la boucle XR stéréo du projet d'exemple NKXRDemo et
affiche une première salle avec son estrade et ses enceintes. Les contrôles
d'instruments, l'audio spatialisé et la sauvegarde restent à développer.

## 8. État d'avancement

Le projet est en cours de réalisation.

Les premières étapes portent sur :
- La documentation de la salle réelle.
- La définition des dimensions de référence.
- La préparation de l'environnement de développement.
- La reconstruction de la salle virtuelle.

Les fonctionnalités de placement des instruments et de spatialisation audio seront développées progressivement.

## 9. Documentation

Pour plus de détails, consulter :
- [`docs/PIECE.md`](docs/PIECE.md) : description de la salle choisie.
- [`EQUIPE.md`](EQUIPE.md) : présentation de l'équipe.
- [`MESURES.md`](MESURES.md) : résultats des mesures de performance.
