# KiCAD_MP3

Projet de baladeur MP3, révision de conception P2 du 12/12/2026, vérifié avec KiCad 10.0.8.
Le schéma comporte une vue d’ensemble et sept feuilles électriques : ESP32-S31 pour la lecture MP3, le stockage USB MSC et le Bluetooth A2DP,
charge LiPo, microSD, casque stéréo, écran IPS ST7789P3 2,0 pouces, FPC 14 contacts GCT FFC2B35-14-T et commandes.
L’alimentation utilise TPS61085DGKR + TLV62569DBVR ; les réseaux de passifs
sont dessinés avec des connexions directes.
Les bibliothèques utilisées sont embarquées dans `libs/`. Le PCB reste vierge.

Voir [la conception et les points à finaliser](docs/CONCEPTION.md).
Le firmware USB/SD et la validation sur prototype restent à réaliser.

## Ouvrir le projet

Ouvrir **KiCAD_MP3.kicad_pro** dans le gestionnaire KiCad, puis lancer les éditeurs depuis ce gestionnaire.
Les bibliothèques de symboles et d'empreintes **Project** sont déjà déclarées pour ce projet.
Aucune variable de chemin personnelle n'est à créer.

```text
KiCAD_MP3/
├── KiCAD_MP3.kicad_pro       # Réglages du projet
├── KiCAD_MP3.kicad_sch       # Schéma racine, vue d’ensemble A3
├── KiCAD_MP3.kicad_pcb       # PCB vierge, 2 couches cuivre
├── sym-lib-table            # Bibliothèque de symboles du projet
├── fp-lib-table             # Bibliothèque d'empreintes du projet
├── sheets/                  # Sept feuilles électriques
├── docs/                    # Conception et connexions prévues
├── output/                  # PDF, BOM, netlist et contrôles générés
├── libs/
│   ├── Project.kicad_sym     # Symboles utilisés ou importés
│   ├── Project.pretty/      # Un fichier .kicad_mod par empreinte
│   └── 3d/                  # Modèles .step, .stp ou .wrl
├── .gitignore
├── .gitattributes
└── README.md
```

Les fichiers `.gitkeep` conservent les dossiers vides dans Git et peuvent rester en place.

## Garder le projet autonome

Conserver **les symboles, empreintes et modèles 3D nécessaires au circuit** dans `libs/`.
Cela inclut les composants provenant des bibliothèques standard de KiCad si l'on souhaite
un projet entièrement autonome pour les modifications futures. Inutile de copier toutes
les bibliothèques livrées avec KiCad.

Les tables utilisent `${KIPRJMOD}`, qui désigne automatiquement le dossier du projet :

| Élément | Référence à utiliser |
| --- | --- |
| Bibliothèque de symboles | `${KIPRJMOD}/libs/Project.kicad_sym` |
| Bibliothèque d'empreintes | `${KIPRJMOD}/libs/Project.pretty` |
| Empreinte associée à un symbole | `Project:NomEmpreinte` |
| Modèle 3D associé à une empreinte | `${KIPRJMOD}/libs/3d/NomModele.step` |

Pour un composant standard : enregistrer une copie de son symbole dans `Project` avec
**Enregistrer sous**, copier son empreinte dans `Project.pretty`, puis copier ses modèles
3D dans `libs/3d/` et corriger leurs chemins. Pour un symbole dérivé, importer aussi son
symbole parent ou supprimer l'héritage lors de la copie. Placer ensuite le symbole local
`Project:NomSymbole` et lui associer l'empreinte locale `Project:NomEmpreinte`.

Le schéma conserve une copie des symboles placés et le PCB une copie des empreintes
placées. Ces copies ne remplacent pas les bibliothèques éditables ni les modèles 3D.
Les futurs modèles de simulation ou documents liés devront aussi être locaux ou incorporés.

## Importer depuis Component Search Engine

### Récupérer les fichiers

1. Rechercher la référence fabricant sur [Component Search Engine](https://componentsearchengine.com/).
2. Se connecter ou créer un compte, puis télécharger le modèle pour **KiCad** lorsqu'il est proposé.
3. Extraire l'archive dans un dossier temporaire. Repérer le fichier `.kicad_sym` ou `.lib`,
   les fichiers `.kicad_mod` (souvent dans un dossier `.pretty`) et les éventuels modèles 3D.

Si le téléchargement contient uniquement un fichier `.epw`, utiliser le
[Library Loader officiel](https://componentsearchengine.com/learn-more) en choisissant
**KiCad** comme outil ECAD pour obtenir les fichiers KiCad, puis suivre les étapes ci-dessous.
Le Loader est une application distincte ; il n'est pas installé ni requis pour ouvrir ce projet.

### Ajouter le composant aux bibliothèques locales

1. **Empreinte** : copier les fichiers `.kicad_mod` utiles directement dans `libs/Project.pretty/`.
   Ne pas imbriquer un autre dossier `.pretty` à l'intérieur. En cas de nom déjà présent,
   vérifier le composant et choisir un nom distinct dans l'éditeur d'empreintes avant de remplacer un fichier.
2. **Modèle 3D** : copier les fichiers `.step`, `.stp` ou `.wrl` utiles dans `libs/3d/`.
   Si un modèle référence des fichiers annexes, les conserver également.
3. **Symbole** : ouvrir l'éditeur de symboles depuis ce projet, sélectionner la bibliothèque
   **Project**, puis **Fichier → Importer → Symbole…**. Choisir la bibliothèque téléchargée
   (`.kicad_sym` ou ancien `.lib` KiCad), sélectionner le symbole et importer. Enregistrer.
4. **Lien symbole → empreinte** : dans les propriétés du symbole importé, renseigner
   le champ **Empreinte** avec `Project:NomEmpreinte`, puis enregistrer la bibliothèque.
5. **Lien empreinte → 3D** : ouvrir l'empreinte **Project:NomEmpreinte** dans l'éditeur
   d'empreintes. Dans ses propriétés, onglet **Modèles 3D**, remplacer le chemin reçu par
   `${KIPRJMOD}/libs/3d/NomModele.step` (adapter le nom et l'extension). Vérifier position,
   rotation et échelle dans l'aperçu, puis enregistrer. Retirer les références aux modèles absents.
6. Dans le schéma, ajouter le symbole depuis **Project**, puis mettre à jour le PCB avec **F8**.
   Si le composant était déjà placé, mettre aussi à jour le symbole et l'empreinte depuis leurs bibliothèques.

Avant d'utiliser le composant, comparer numéros de broches, dimensions et repère de broche 1
avec la fiche technique fabricant. Le symbole, l'empreinte et le modèle 3D sont trois éléments distincts.
Conserver l'URL de la fiche technique et la référence fabricant dans les propriétés du symbole,
ainsi que les mentions de licence fournies avec les fichiers importés.

## Partager

Enregistrer et fermer les éditeurs, puis partager le **dossier complet** par ZIP ou Git :
les trois fichiers `KiCAD_MP3.kicad_*`, les deux tables, `sheets/`, `docs/`, `libs/` et ce guide doivent voyager ensemble.
Les fichiers temporaires et l'état personnel de l'interface sont exclus de Git par `.gitignore`.
Les exports de fabrication peuvent être placés dans `output/`, également ignoré par Git.

Pour contrôler la portabilité après ajout de composants, copier le dossier ailleurs et ouvrir
le projet avec la même version majeure de KiCad. Vérifier les bibliothèques **Project**,
les mises à jour depuis les bibliothèques et la vue 3D. Aucune référence utilisée ne doit
pointer vers `Téléchargements`, `C:/Users/...` ou une bibliothèque globale absente du dossier.
Utiliser KiCad 10 ou une version ultérieure compatible ; une ancienne version peut ne pas
ouvrir des fichiers réenregistrés par une version plus récente.

## Références

- [Bibliothèques de symboles et chemins de projet — KiCad 10](https://docs.kicad.org/10.0/en/eeschema/eeschema.html#managing-symbol-libraries)
- [Import de symboles — KiCad 10](https://docs.kicad.org/10.0/en/eeschema/eeschema.html#importing-symbols)
- [Modèles KiCad — Component Search Engine](https://componentsearchengine.com/library/kicad)
- [Library Loader — Component Search Engine](https://componentsearchengine.com/learn-more)
