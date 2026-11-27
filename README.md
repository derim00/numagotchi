# NUMAGOTCHI : un animal virtuel vit dans ta NumWorks

**NUMAGOTCHI remplace l'écran d'accueil de la calculatrice NumWorks (n0110,
n0115 ou n0120) par un jouet d'animal virtuel.** Un œuf éclot, un petit être
en pixels grandit sur un écran LCD à l'ancienne, et c'est à toi de t'en
occuper : le nourrir, jouer avec lui, le soigner, nettoyer ses bêtises,
éteindre la lumière quand il dort… Selon la façon dont tu t'en occupes, il ne
devient pas le même adulte.

![NUMAGOTCHI](docs/apercu.png)

<p align="center"><img src="docs/hatch.gif" alt="L'œuf éclot" width="480"></p>

## Ce que fait NUMAGOTCHI

- **Il éclot.** Au premier démarrage, un œuf tremble sur l'écran (« toc
  toc… »). Appuie sur des touches pour l'aider à sortir.
- **Il grandit.** Bébé (Pipo), enfant (Bidou), ado (Toupi), puis adulte. Le
  temps est accéléré : une journée de sa vie dure 5 minutes.
- **Trois adultes possibles**, selon les soins :

  | Bien soigné et discipliné | Moyen | Négligé |
  | --- | --- | --- |
  | ![Etoilo](docs/adulte_etoilo.png) | ![Patato](docs/adulte_patato.png) | ![Grincho](docs/adulte_grincho.png) |
  | **Etoilo** | **Patato** | **Grincho** |

- **Il a des besoins.** Sa faim et sa joie baissent avec le temps, il fait
  des crottes, il tombe malade si on le laisse dans la saleté, s'il mange
  trop de bonbons ou s'il a trop faim, et il a sommeil.
- **Il t'appelle.** Quand il a besoin de toi, l'icône **!** clignote et la
  **LED de la calculatrice clignote en orange** (rouge quand il est malade).
  Si personne ne répond pendant 45 secondes, c'est un oubli dans son carnet.
- **Il fait des caprices.** Enfant ou ado, il lui arrive d'appeler pour rien :
  c'est le moment de le **gronder**, pour sa discipline. Gronder sans raison
  le rend triste.
- **Deux mini-jeux** pour le rendre heureux (et lui faire perdre du poids) :
  - **Gauche droite** : devine de quel côté il va se tourner (5 manches).
  - **Saute π** : il court, des π arrivent, appuie sur OK pour sauter.
- **Il vit même quand tu n'es pas là.** Ouvre une appli depuis son menu, il
  t'attend ; à ton retour, le temps passé est rattrapé d'un coup (« Tu m'as
  manqué ! »). Il ne meurt jamais pendant que tu es dans une appli.
- **Il peut mourir.** Malade ou affamé trop longtemps sous tes yeux, il part
  au paradis des calculatrices… et un nouvel œuf arrive (génération suivante).
- **Les applis et les jeux** sont dans son menu (icône Applis ou touche
  **boîte à outils**). Il te fait coucou en partant.
- **Barre de titre violette** dans les applis, de la couleur de la coque.
- **Installateurs en un clic pour Mac et pour Windows** : une page web
  locale qui détecte la calculatrice, gère tes jeux et installe tout avec un
  bouton. Sur Windows, un simple `.exe` : ni Python ni pilote à installer.

## Les icônes

| N° | Icône | Effet |
| --- | --- | --- |
| 1 | Manger | **Repas** (faim +1) ou **bonbon** (joie +1, mais attention au sucre) |
| 2 | Lumière | allumer / éteindre : à éteindre quand il dort |
| 3 | Jouer | les deux mini-jeux |
| 4 | Soigner | un médicament quand il est malade (deux doses après le stade bébé) |
| 5 | Toilette | une vague nettoie tout |
| 6 | Carnet | âge, poids, génération, faim, joie, discipline, santé, oublis |
| 7 | Gronder | quand il fait un caprice |
| 8 | Applis | toutes les applis de la calculatrice et tes jeux `.nwa` |

## Les commandes

| Touche | Action |
| --- | --- |
| ◀ ▶ (ou ▲ ▼) | choisir une icône |
| OK ou EXE | utiliser l'icône |
| 1 à 8 | utiliser directement une icône |
| Boîte à outils | la liste des applis |
| Retour | annuler, revenir à l'animal |

## Captures

| | |
| --- | --- |
| ![L'œuf](docs/oeuf.png) | ![Bébé](docs/bebe.png) |
| L'œuf | Pipo vient d'éclore |
| ![Repas](docs/repas.png) | ![Évolution](docs/evolution.png) |
| Un repas | Il a grandi |
| ![Crottes](docs/crottes.png) | ![Chasse d'eau](docs/chasse.png) |
| Oups… | La toilette |
| ![Malade](docs/malade.png) | ![Médicament](docs/medicament.png) |
| Malade | Le médicament |
| ![Gauche droite](docs/jeu_gauche_droite.png) | ![Saute pi](docs/jeu_saute.png) |
| Gauche droite | Saute π |
| ![Dodo](docs/dodo.png) | ![Dodo noir](docs/dodo_noir.png) |
| Il a sommeil | Lumière éteinte |
| ![Carnet](docs/carnet.png) | ![Applis](docs/applis.png) |
| Le carnet | Les applis |

<p align="center"><img src="docs/jump.gif" alt="Le mini-jeu Saute π" width="480"></p>

## Installation

### 1. Obtenir NUMAGOTCHI

Depuis juillet 2021, le code d'Epsilon (le logiciel de la NumWorks) n'est plus
sous licence libre. NUMAGOTCHI ne publie donc **aucun code ni aucun firmware
de NumWorks** : seulement un **patch** (`patches/numagotchi-epsilon.patch`) et
son propre code. Le firmware se compile à partir des sources officielles de
NumWorks, dans ton compte GitHub ou sur ton Mac.

**Sans rien compiler (Mac ou Windows)**

1. En haut de cette page : **Use this template** > **Create a new repository**,
   coche **Private** (obligatoire : la compilation refuse de tourner dans un
   dépôt public, pour que le firmware ne soit pas téléchargeable par tous).
2. Facultatif : ajoute tes jeux `.nwa` dans le dossier `games/` de ta copie
   privée (*Add file* > *Upload files*). Ils seront préparés et inclus dans
   l'installateur.
3. Dans ta copie : onglet **Actions** > **Build NUMAGOTCHI** > **Run workflow**.
4. Environ 30 minutes plus tard (un firmware par modèle), en bas de la page de
   la compilation, télécharge **NUMAGOTCHI-Mac** ou **NUMAGOTCHI-Windows** et
   décompresse-le (deux fois pour la version Mac : GitHub met le zip dans un
   zip).

**En compilant sur ton Mac**

```bash
brew install make dfu-util libusb
brew install --cask gcc-arm-embedded
git clone https://github.com/derim00/numagotchi.git && cd numagotchi
./scripts/build-firmware.sh
```

Le script télécharge Epsilon au commit indiqué dans `EPSILON_COMMIT`
(Epsilon 26.1, la dernière version publiée par NumWorks), applique le patch,
compile, prépare les jeux de `games/` et remplit le dossier `installer/`.

### 2. Installer sur la calculatrice

**Sur Mac**

1. Une seule fois : `brew install libusb dfu-util` (et
   `brew install --cask gcc-arm-embedded` pour ajouter d'autres jeux).
2. Double-clique sur **`Installer NUMAGOTCHI.command`** (la première fois :
   clic droit > **Ouvrir**). La page de l'installateur s'ouvre
   (http://127.0.0.1:8780).

**Sur Windows** (rien à installer : ni Python, ni pilote)

1. Décompresse **NUMAGOTCHI-Windows** (clic droit > *Extraire tout*) : ne
   lance pas l'installateur depuis l'intérieur du zip.
2. Dans le dossier `NUMAGOTCHI`, double-clique sur
   **`Installer NUMAGOTCHI.exe`** (si SmartScreen s'affiche : *Informations
   complémentaires* > *Exécuter quand même*). Une fenêtre noire s'ouvre avec
   la page de l'installateur dans ton navigateur : laisse-la ouverte, et
   ferme-la à la fin pour quitter.

**Ensuite, sur les deux**

3. Branche la calculatrice en USB et appuie sur **Reset** au dos : elle
   redémarre sur le système officiel.
4. Quand le voyant passe au vert, glisse tes jeux `.nwa` dans la page si tu
   veux, puis clique sur **Installer NUMAGOTCHI**.

L'installateur vérifie que le **slot B** est libre avant d'écrire : le système
officiel (slot A) n'est jamais modifié.

## À savoir

- **Calculatrice** : NumWorks **n0110**, **n0115** ou **n0120**, avec le
  logiciel officiel **26.4.1** dans le slot A (mets-la à jour sur
  numworks.com). La compilation produit un firmware par modèle et
  l'installateur choisit tout seul le bon.
- **Mémoire** : l'animal reste en mémoire quand tu ouvres une appli. Il
  repart de zéro (avec un nouvel œuf) après un Reset ou quand la batterie est
  vide.
- **LED** : NUMAGOTCHI n'utilise la LED que sur son écran, pour t'appeler ;
  elle redevient normale dès que tu ouvres une appli. En mode examen, il n'y
  touche jamais.
- **Après un Reset**, la calculatrice revient sur le système officiel :
  NUMAGOTCHI reste dans le slot B, il suffit de relancer l'installation.
- **Un seul système dans le slot B** : NUMAGOTCHI remplace GLOUTON,
  NUMVERSE, PSP-OS, Switch-OS, Windows-OS… s'il était installé, et
  inversement.
- **Touches Home et On/Off** : NUMAGOTCHI efface au démarrage le point de
  retour laissé par le système officiel pour que Home ramène à l'animal ; si
  la calculatrice revient quand même sur le slot A, utilise **Retour** (↩)
  depuis une appli.
- **Mode examen** : les règles du mode examen d'Epsilon sont gardées
  (applis interdites, jeux bloqués).
- **Jeux** : seulement des applis `.nwa` dont tu as le droit de te servir, et
  uniquement dans ta copie privée : jamais dans ce dépôt public.

## Comment c'est fait

| Fichier | Rôle |
| --- | --- |
| `patches/numagotchi-epsilon.patch` | l'animal (`apps/home/numa`), l'animation continue (`escher`), la barre violette, le correctif Home / On-Off |
| `apps/home/numa/shell.cpp` (dans le patch) | l'animal : sa vie (faim, joie, sommeil, crottes, maladie, évolution, mort), l'écran LCD en points, les sprites, la police 3×5, les icônes, les mini-jeux, le carnet, la LED |
| `apps/home/numa/gfx.cpp` (dans le patch) | le dessin par bandes de 12 lignes (repris de GLOUTON) |
| `scripts/build-firmware.sh` | télécharge Epsilon, applique le patch, compile, prépare l'installateur |
| `scripts/photos.py` | transforme la séance photo du simulateur en images de ce README |
| `installer/server.py` | serveur local (127.0.0.1 uniquement) de l'installateur, Mac et Windows |
| `installer/index.html` | la page de l'installateur |
| `installer/link_games.py` | place chaque jeu `.nwa` à son adresse dans le slot B |
| `scripts/build-windows-installer.py` | fait `Installer NUMAGOTCHI.exe` avec PyInstaller (dans le workflow) |
| `.github/workflows/build.yml` | compilation dans ta copie privée, avec les deux installateurs |

Le simulateur sait faire une séance photo : compilé pour macOS et lancé avec
`NUMAGOTCHI_SHOTS=<dossier>`, il enregistre les images de ce README (ce code
n'existe pas dans le firmware de la calculatrice), que `scripts/photos.py`
convertit en PNG et en GIF.

## Licence

Le code de NUMAGOTCHI est sous licence **CC BY-NC-SA 4.0** (voir `LICENSE`).
Epsilon reste la propriété de NumWorks et n'est pas inclus dans ce dépôt.
NUMAGOTCHI est un projet de fan, sans lien avec NumWorks ni avec Bandai
(« Tamagotchi » est une marque de Bandai) : l'animal, ses formes et les
icônes sont des dessins originaux.
