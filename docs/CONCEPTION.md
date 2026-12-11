# Baladeur MP3 - revision P1

Schema KiCad 10 mis a jour le 11/12/2026, 8 pages A3 : vue d'ensemble et sept feuilles
fonctionnelles. C'est une base de conception electrique, non fabriquee et non
testee sur materiel. Le PCB initial reste vierge. L'ancien schema contenant U1
est conserve dans l'archive `.history/avant-schema-*.zip` ; son UUID U1 est repris
dans la feuille Controle et l'UUID du schema racine est conserve.

## Architecture dessinee

| Feuille | Contenu |
| --- | --- |
| Controle | ESP32-WROOM-32E-N8R2 pour MP3 et Bluetooth Classic A2DP Source ; ESP32-S3-MINI-1-N8 pour USB |
| Alimentation | LiPo 1S protegee 4,2 V, NTC 10k 103AT, BQ24074 power-path ; conversion SYS vers 5 V puis 3,3 V sur la feuille Regulation |
| USB | USB-C USB2 peripherique, resistances CC 5,1k, ESD, detection VBUS et commandes boot/reset WROOM |
| MicroSD | SPI commute par SN74CB3Q3257, rappels et decouplage |
| Audio | PCM5102A, filtres et couplages d'entree, PAM8908 et jack TRS stereo |
| Regulation | TPS61085DGKR boost ~5 V, TLV62569DBVR buck 3,3 V, commande marche et retard EN |
| Interface | Module ecran Waveshare 18366 2,4 pouces ILI9341, croix DS Lite, A/B DS, slider volume, mesure batterie |

Les etiquettes globales de meme nom relient les feuilles et les composants.
Tous les elements sont de vrais symboles connectes, avec broches et numerotation.
Les resistances, capacites, filtres audio, pompes et boutons sont maintenant relies
par des fils. Les labels globaux servent surtout aux interfaces entre feuilles ;
les reseaux internes emploient des labels locaux. Les numeros de broches
fonctionnels et les UUID des composants existants ont ete conserves.

La nomenclature compte 132 composants hors PWR_FLAG : 131 sur PCB et la NTC
externe fixee sur la cellule. La batterie et le module ecran sont des assemblages
externes raccordes aux connecteurs J2 et J5, pas des composants additionnels places.

## Fonctionnement a implementer en firmware

Le WROOM fournit la lecture MP3 et l'emission Bluetooth A2DP Source. Le S3
ne fournit pas de Bluetooth Classic : il est utilise pour l'USB CDC et MSC,
avec sa radio desactivee. Aucun firmware n'est fourni par ce schema.

U2 doit exposer un peripherique USB composite : CDC pont UART vers U1 avec
traduction DTR/RTS en boot/reset, et MSC donnant acces aux secteurs de la SD.
Son premier flash passe par son bootloader USB ROM, avec SW3/SW4. Le flash
du WROOM via le meme port demande ensuite le firmware de pont fonctionnel sur U2.

La SD ne doit etre montee que par un proprietaire. Au reset R10 met /OE haut,
ce qui isole la carte. U1 attend une autorisation UART avant montage. Pour le
transfert au PC : arret lecture, synchronisation et demontage FAT par U1,
confirmation UART, /OE haut, changement SD_SEL, /OE bas, reinitialisation SD
par U2, puis presentation au PC. Retour apres ejection/deconnexion seulement.
SPI initial 10 MHz, a ajuster apres mesures. L'ecran partage CLK/MOSI avec U1
et possede un CS distinct. Sur batterie, mettre U2 en sommeil avec maintien
des sorties de commande ; reveil sur USB_PRESENT_N actif bas.

Q1 maintient U1 en reset au demarrage de U2 ; U2 doit explicitement relacher
MAIN_RST_HOLD a 0. Q2 active BOOT de U1 avec un niveau GPIO haut.
L'ecran doit etre eteint au demarrage et le chemin casque muet. Appliquer le
volume en logiciel avant I2S ou avant encodage SBC ; limiter le niveau maximal
selon les ecouteurs. AUDIO_EN bas desactive DAC/ampli lors de la sortie Bluetooth.

## Valeurs et hypotheses

- Batterie protegee 1S de 1000 mAh, tension de charge 4,2 V, sans cellule LiHV.
  La NTC 103AT 10k est une sonde externe connectee entre J2.3 et J2.2, au contact
  de la cellule. Verifier sa courbe et les seuils de temperature avec le pack reel.
- BQ24074 : R11=3k donne environ 297 mA de charge nominale, hors limitations
  thermiques et de source ; R12=3k vise environ 30 mA de terminaison en USB500.
  EN1/EN2=00 au reset (100 mA), 10 apres configuration USB autorisant 500 mA,
  11 en suspension. Une charge seule a l'arret reste limitee a 100 mA avec
  cette configuration ; pas de detection BC1.2 ou de courant annonce USB-C.
  Le courant disponible pour la charge baisse lorsque le systeme consomme.
- TPS61085DGKR (U7, VSSOP-8 3 x 3 mm a pattes accessibles) et TLV62569DBVR
  (U9, SOT-23-5) remplacent le TPS63802. Ce sont deux circuits nus, avec leurs
  composants externes embarques sur le PCB du baladeur. Le courant de calcul
  retenu pour toute la chaine est 0,8 A a 3,3 V, SYS >= 2,8 V ; le courant
  maximal de 2 A du buck seul n'est pas le courant disponible de cette chaine.
- U7 : FREQ relie a IN (1,2 MHz), L1=4,7uH, Isat >=4 A ; D1=SS24,
  Schottky 2 A/40 V en SMA. R18=54,9k / R19=18,2k, 1%, donnent environ
  4,972 V. En incluant les tolerances de reference et des resistances,
  la plage calculee est 4,867..5,080 V, avant ripple et transitoires.
  C44/C46=2 x 22uF 10V en 1206, avec au moins 22uF effectifs combines a 5V.
  C8=10uF + C11=1uF filtrent SYS. C42=100nF assure le soft-start.
  R48=13k / C43=3,3nF sont le reseau de compensation initial TI ; valider
  la stabilite avec la charge a puissance approximativement constante du buck.
- U9 : L2=2,2uH, Isat >=3,5 A. R46=330k / R47=73,2k, 1%, donnent
  environ 3,305 V. Le pire cas haut calcule avec Vref=0,612V est 3,427 V,
  avant transitoires. C9=10uF et C10=100nF filtrent la sortie ; C47=4,7uF
  et C48=100nF filtrent son entree. Pas de connexion directe de VBUS a ce rail.
- SW11 active REG_EN ; R20 le rappelle a 0. U7 recoit REG_EN directement.
  R49=100k, C45=1uF et R50=1M retardent BUCK_EN. Cette temporisation RC
  aide au demarrage mais n'est pas une detection de regulation du 5V ; verifier
  les sequences sous charge et les tolerances. Les deux convertisseurs sont
  commandes a l'arret. Le rail intermediaire peut rester a SYS moins la diode
  quand U7 est arrete : BUCK_EN doit rester bas pour couper le 3,3 V.
- Le decouplage externe directement relie aux rails 3V3/3V3A totalise environ
  45,3uF nominaux, hors capacites internes aux modules. C11, ancien reservoir
  polarise de 100uF, est reutilise comme bypass ceramique SYS de 1uF.
  C12=2,2uF ; C14/C16/C18=1uF ; C33=4,7uF ; C36=2,2uF.
  Ce changement accompagne le filtre de sortie du TLV62569. Verifier capacites
  effectives, capacites des modules, cables et reponse aux appels de courant
  sur le prototype ; aucun ajout arbitraire de capacite importante au 3V3.
- Les broches HPVDD/HPVSS du PAM8908 sont des sorties de pompe, exclusivement
  decouplees vers GND. Le gain est fixe a -6 dB. Les entrees negatives ont aussi
  leur condensateur de couplage vers GND. Casque stereo uniquement, pas de HP.
- R45=2,2k limite le haut du slider RV1 10k a environ 2,71 V. Configurer et
  calibrer ADC1 de l'ESP32. Le pont batterie 330k/220k donne 0,4 x VBAT,
  soit 1,68 V a 4,2 V ; cette mesure ne remplace pas une jauge de charge.
- Le connecteur ecran suit l'ordre Waveshare 1 VCC, 2 GND, 3 DIN, 4 CLK,
  5 CS, 6 DC, 7 RST, 8 BL. BL est une commande logique du module avec
  transistor integre. Le schema n'est pas prevu pour une dalle nue.

## Empreintes a finaliser avant PCB

19 composants restent volontairement sans empreinte, clairement reperes par
le champ A_finaliser ; leurs connexions electriques sont dessinees.

| References | Choix a faire |
| --- | --- |
| L1, L2 | Choisir respectivement 4,7uH >=4A et 2,2uH >=3,5A, selon Isat, courant RMS, DCR et encombrement |
| J1 | Choisir un USB-C 16 contacts et adapter les numeros A/B et SH a l'empreinte reelle |
| J2 | Connecteur batterie/sonde 3 points, ordre et polarite a verifier avec le pack |
| J3 | Socket microSD, blindage SH a faire correspondre aux pattes reelles |
| J4 | Jack TRS stereo : 1 gauche/TIP, 2 droite/RING, 3 masse/SLEEVE |
| J5 | Connecteur du cable PH2.0 8 points du module ecran, orientation a confirmer |
| SW1 a SW4 | Boutons de service reset et boot, boitier a choisir |
| SW5 a SW10 | Contacts PCB adaptes aux membranes DS Lite / DS mesurees |
| SW11, RV1 | Interrupteur marche et potentiometre slider, mecanique a choisir |

Les empreintes deja attribuees sont locales dans libs/Project.pretty, y compris
VSSOP-8, SOT-23-5, diode SMA et condensateurs 1206.
Leurs numeros de pads ont ete compares aux broches des symboles dans la netlist.
Cela ne valide pas les dimensions, le paste mask ou les tolerances de fabrication.
Les condensateurs ordinaires sont notes 10V ; choisir les references X5R/X7R
avec capacite effective suffisante sous polarisation. Tous les condensateurs de cette revision sont non polarises.

## Verification

Export natif et ERC avec KiCad 10.0.6 : 8 pages, 438 broches connectees controlees,
94 reseaux nommes, aucune divergence par rapport aux connexions prevues, aucune
violation ERC. La connectivite de 112 composants P0 hors refonte alimentation
a ete comparee broche par broche et conservee. Les reglages ERC du projet existant sont conserves ; les quatre
controles ignores par cette configuration sont listes dans output/verification.json.
Aucune exclusion ERC supplementaire n'a ete ajoutee. L'ERC n'impose pas une
empreinte a tous les composants et ne prouve pas le fonctionnement du circuit.

Les huit pages du PDF natif ont ete inspectees visuellement. Les fichiers
generes sont dans output/ : schema.pdf, netlist.xml, erc.json, verification.json,
bom.csv. Le dossier output/ reste ignore par Git comme dans le projet initial.
docs/connexions-prevues.json conserve la table de cablage pour une revue future.

Un controle algebrique conservateur a 0,8A, SYS=2,8V, rendements supposes
80% pour le boost et 85% pour le buck, L1=-30% et frequence boost=900kHz,
donne environ 1,70A de pic de commutation, sous le seuil minimal de 2A du
TPS61085. Ce calcul ne constitue pas une simulation de boucle ni une mesure.
Choisir un pack protege et un connecteur supportant au moins 2A ; sous USB,
la limitation 500mA peut demander un appoint batterie lors des fortes charges.

Le schema ne valide pas encore l'integrite USB/SPI, la stabilite de l'alimentation,
les transitoires de charge, les bruits audio, l'autonomie ni les performances du
firmware. Dimensionner le cuivre thermique du chargeur, conserver un plan de masse
continu, separer les retours du casque des courants de commutation et respecter
les zones d'antenne des modules. Realiser ensuite une revue avant fabrication.

## Fiches techniques de reference

- [WROOM-32E, brochage et rappel GPIO16 pour PSRAM](https://documentation.espressif.com/esp32-wroom-32e_esp32-wroom-32ue_datasheet_en.pdf)
- [S3-MINI-1](https://www.espressif.com/sites/default/files/documentation/esp32-s3-mini-1_mini-1u_datasheet_en.pdf)
- [SN74CB3Q3257](https://www.ti.com/lit/ds/symlink/sn74cb3q3257.pdf)
- [BQ24074](https://www.ti.com/lit/ds/symlink/bq24074.pdf)
- [TPS61085, DGK-8, courant limite, compensation et soft-start](https://www.ti.com/lit/ds/symlink/tps61085.pdf)
- [TLV62569, DBV-5, seuils EN et filtre de sortie](https://www.ti.com/lit/ds/symlink/tlv62569.pdf)
- [PCM5102A](https://www.ti.com/lit/ds/symlink/pcm5102a.pdf)
- [PAM8908, sorties de pompe et application casque](https://www.diodes.com/datasheet/download/PAM8908.pdf)
- [Waveshare 18366](https://www.waveshare.com/product/displays/lcd-oled/2.4inch-lcd-module.htm)
- [Schema du module ecran](https://files.waveshare.com/upload/1/18/2.4inch_LCD_Module_Sch.pdf)

L'architecture audio s'inspire de la BOM montree pour Poket ; ce schema est une
nouvelle conception, sans copie des fichiers du depot Poket.

## Historique P1

L'etat P0 avant modification est sauvegarde dans `.history/avant-P1-*.zip`.
Le PCB, les tables de bibliotheques et les reglages .kicad_pro sont conserves.
La feuille 06_Decouplage est remplacee par 06_Regulation ; les capacites audio
sont deplacees pres du DAC et de l'amplificateur, et le reset S3 pres de U2.
Les symboles fonctionnels U3/U4/U5/J3/J4 sont redessines avec leurs numeros
de broches inchanges ; cela facilite les fils directs et ne modifie pas les
empreintes associees. Les nouveaux circuits ne comportent pas de pad central.
