# Baladeur MP3 - revision P2

Schema KiCad 10 mis a jour le 17/12/2026, 7 pages A3 : vue d'ensemble et six feuilles
fonctionnelles. La revision P2 remplace les deux modules ESP32 par un
ESP32-S31-WROOM-1-N16R16V. Le numero et l'UUID de U1 sont conserves.
La conception reste a valider sur prototype.

## Architecture dessinee

| Feuille | Contenu |
| --- | --- |
| Controle | ESP32-S31-WROOM-1-N16R16V pour MP3, Bluetooth Classic A2DP Source et USB MSC |
| Alimentation | LiPo 1S protegee 4,2 V, NTC 10k 103AT, BQ24074 power-path ; conversion SYS vers 5 V puis 3,3 V sur la feuille Regulation |
| USB | USB-C OTG peripherique, resistances CC 5,1k, ESD, detection VBUS active haute et commandes BOOT/RESET |
| MicroSD | SDMMC slot 0 en 4 bits a 3,3 V, connexion directe au S31 via resistances serie 0R |
| Audio | PCM5102A, filtres et couplages d'entree, PAM8908 et jack TRS stereo |
| Regulation | TPS61085DGKR boost ~5 V, TLV62569DBVR buck 3,3 V, commande marche et retard EN |
| Interface | Dalle ST7789P3 IPS 2,0 pouces 14P, connecteur GCT FFC2B35-14-T et commande LED par AO3400A, fleches et A/B TL3315NF160Q, boutons volume +/-, mesure batterie |

Les etiquettes globales de meme nom relient les feuilles et les composants.
Tous les elements sont de vrais symboles connectes, avec broches et numerotation.
Les resistances, capacites, filtres audio, pompes et boutons sont maintenant relies
par des fils. Les labels globaux servent surtout aux interfaces entre feuilles ;
les reseaux internes emploient des labels locaux. Les numeros de broches
fonctionnels et les UUID des composants existants ont ete conserves.

## Fonctionnement a implementer en firmware

U1 lit les MP3, emet vers un casque Bluetooth Classic via A2DP Source et expose
la microSD en USB Mass Storage avec TinyUSB. Pour le transfert USB, arreter la
lecture, synchroniser puis demonter le volume local, et donner au PC l'acces aux
secteurs de la carte. Remonter le volume apres ejection ou deconnexion. Le
firmware doit traiter les retraits intempestifs et exclure l'acces local en MSC.

Le SDMMC slot 0 utilise GPIO20 a GPIO25, en 4 bits et a 3,3 V. Demarrer a
20 MHz, avec R29 a R33 et R63 en 0R cote S31. L'ecran utilise un bus SPI distinct.
Suivre le plan de brochage dans la feuille Controle et la table de connexions.

Le port USB-C utilise DP/DM de l'USB OTG. Maintenir BOOT (GPIO61), appuyer sur
RESET, relacher RESET puis BOOT pour entrer dans le chargeur ROM. Pour TinyUSB
en mode auto-alimente, la detection VBUS active haute arrive sur GPIO2 via
100k/130k. Mesurer le seuil et le delai de disparition de VBUS au debranchement,
ainsi que le courant residuel dans l'entree lorsque le 3,3 V est coupe.

AUDIO_EN commande XSMT du DAC et EN de l'amplificateur. Garder la sortie jack
muette au demarrage et en mode Bluetooth. Appliquer le volume en logiciel
avant I2S ou avant encodage SBC.

## Valeurs et hypotheses

- Batterie protegee 1S de 1000 mAh, tension de charge 4,2 V, sans cellule LiHV.
  La NTC 103AT 10k est une sonde externe connectee entre J2.3 et J2.2, au contact
  de la cellule. Verifier sa courbe et les seuils de temperature avec le pack reel.
- BQ24074 : R11=3k donne environ 297 mA de charge nominale, hors limitations
  thermiques et de source ; R12=3k vise environ 30 mA de terminaison en USB500.
  EN1/EN2=00 au reset (100 mA), 10 apres configuration USB autorisant 500 mA,
  11 en suspension. Une charge seule a l'arret reste limitee a 100 mA avec
  cette configuration. La conception ne comporte pas de detection BC1.2 ni de courant annonce USB-C.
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
- SW11 active REG_EN du buck. Le TPS61085 est active par SYS, y compris lorsque
  le buck 3,3 V est coupe. R58, C45 et R50 forment la commande EN du buck.
- Le S31 demande une source capable de fournir au moins 600 mA. C1 = 22 uF
  et C2 = 100 nF decouplent le module. Verifier le rail 3,3 V en charge,
  les transitoires et la capacite effective sur le prototype.

- Les broches HPVDD/HPVSS du PAM8908 sont des sorties de pompe, exclusivement
  decouplees vers GND. Le gain est fixe a -6 dB. Les entrees negatives ont aussi
  leur condensateur de couplage vers GND. Casque stereo uniquement, pas de HP.
- Le pont batterie 330k/220k donne 0,4 x VBAT, soit 1,68 V a 4,2 V.
  Configurer et calibrer l'ADC1 du S31.

- J5 est le GCT FFC2B35-14-T, Farnell 3933420 : 14 contacts au pas de
  0,5 mm, contacts inferieurs, nappe 0,30 mm, hauteur du connecteur 2,0 mm.
  Brochage de l'ecran JIE XIN IPS ST7789P3 2,0 pouces, 240x320 :
  1 NC, 2 GND, 3 LEDK, 4 LEDA, 5 GND, 6 RESET, 7 DC, 8 SDA,
  9 SCL, 10 VCC, 11 IOVCC, 12 CS, 13 GND, 14 NC.
  RESET suit MAIN_EN ; SDA/SCL sont les donnees et l'horloge SPI,
  et ne sont pas un bus I2C. NC1/NC14 restent ouverts, sans SDO.
  VCC et IOVCC partagent le +3V3 et C36/C37 places pres de leurs broches.
  Les trois GND de la dalle et les ancrages MP rejoignent GND.
  Le retroeclairage conserve Q1 AO3400A, R67=10R, R68=330R et R43=100k.
  TFT_BL est actif haut/PWM ; la valeur R67 reste initiale, faute de
  courant nominal/Vf specifie par le vendeur. Mesurer le courant et la
  luminosite sur la dalle reelle. Les limites du retroeclairage ne sont
  pas deduites de la seule alimentation logique 2,8..3,3 V annoncee.
  Le dessin vendeur indique un FPC de 0,30+/-0,05 mm et un pas de 0,5 mm.
  Verifier le cote conducteur et l'arrivee de la broche 1 sur la pastille 1
  du connecteur lors de l'integration mecanique. Le firmware utilise ST7789P3.
  Sources et tableau de raccordement : docs/GCT-ST7789P3-14P.md.

## Empreintes a finaliser avant PCB

11 composants restent volontairement sans empreinte, clairement reperes par
le champ A_finaliser ; leurs connexions electriques sont dessinees.

| References | Choix a faire |
| --- | --- |
| L1, L2 | Choisir respectivement 4,7uH >=4A et 2,2uH >=3,5A, selon Isat, courant RMS, DCR et encombrement |
| J1 | Choisir un USB-C 16 contacts et adapter les numeros A/B et SH a l'empreinte reelle |
| J2 | Connecteur batterie/sonde 3 points, ordre et polarite a verifier avec le pack |
| J3 | Socket microSD, blindage SH a faire correspondre aux pattes reelles |
| J4 | Jack TRS stereo : 1 gauche/TIP, 2 droite/RING, 3 masse/SLEEVE |
| SW1, SW2 | Boutons de service reset et boot, boitier a choisir |
| SW13, SW14 | Boutons volume +/-, empreintes a choisir |
| SW11 | Interrupteur marche, mecanique a choisir |

Les empreintes deja attribuees sont locales dans libs/Project.pretty, y compris
VSSOP-8, SOT-23-5, diode SMA et condensateurs 1206.
Leurs numeros de pads ont ete compares aux broches des symboles dans la netlist.
Cela ne valide pas les dimensions, le paste mask ou les tolerances de fabrication.
Les condensateurs ordinaires sont notes 10V ; choisir les references X5R/X7R
avec capacite effective suffisante sous polarisation. Tous les condensateurs de cette revision sont non polarises.

## Verification

KiCad 10.0.8 exporte la netlist P2 et ne signale aucune violation ERC avec la
configuration du projet. Les liaisons USB, SDMMC, I2S, BOOT/RESET et les 61
numeros de pads du S31 ont ete compares au cablage attendu. Des PWR_FLAG
declarent les sources sur VBUS, GND, +3V3, 5V et les deux rails audio filtres.

`docs/connexions-prevues.json` et `KiCAD_MP3.csv` correspondent au schema P2.
Le firmware USB/SD et A2DP, les transitoires d'alimentation et le routage
USB/SDMMC restent a valider sur prototype.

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

- [ESP32-S31-WROOM-1, brochage et empreinte](https://documentation.espressif.com/esp32-s31-wroom-1_wroom-1u_datasheet_en.pdf)
- [USB MSC sur microSD](https://docs.espressif.com/projects/esp-usb/en/latest/esp32s31/usb_device.html#usb-mass-storage-device-msc)
- [Emission Bluetooth A2DP](https://docs.espressif.com/projects/esp-idf/en/latest/esp32s31/api-reference/bluetooth/esp_a2dp.html)

- [BQ24074](https://www.ti.com/lit/ds/symlink/bq24074.pdf)
- [TPS61085, DGK-8, courant limite, compensation et soft-start](https://www.ti.com/lit/ds/symlink/tps61085.pdf)
- [TLV62569, DBV-5, seuils EN et filtre de sortie](https://www.ti.com/lit/ds/symlink/tlv62569.pdf)
- [PCM5102A](https://www.ti.com/lit/ds/symlink/pcm5102a.pdf)
- [PAM8908, sorties de pompe et application casque](https://www.diodes.com/datasheet/download/PAM8908.pdf)
- [Ecran ST7789P3 2 pouces 14P](https://fr.aliexpress.com/item/1005012658388684.html)
- [GCT FFC2B35](https://gct.co/connector/ffc2b35)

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


## Mise a jour ecran du 16/12/2026

J5 remplace le connecteur Waveshare 8 contacts. Son symbole, son empreinte et son
modele STEP sont locaux dans libs/. Les trois composants ajoutes sont Q1, R67
et R68. La feuille Interface conserve les boutons et la mesure batterie.

References :
- https://fr.aliexpress.com/item/1005012947694483.html#nav-description
- https://www.hirose.com/en/product/p/CL0586-0522-3-55
- https://www.aosmd.com/sites/default/files/res/datasheets/AO3400A.pdf


## Boutons fleches et A/B - 16/12/2026

SW6 (UP), SW7 (DOWN), SW8 (LEFT), SW9 (RIGHT), SW10 (A) et SW12 (B)
sont des E-Switch TL3315NF160Q : SMD, boitier 4,5 x 4,5 mm, hauteur 0,55 mm,
force nominale 160gf, SPST-NO. Reference Mouser : 612-TL3315NF160Q. Les broches physiques 1/2 sont communes et
rejoignent l'entree filtree ; les broches 3/4 sont communes et vont a GND.
Les rappels 10k, resistances serie 1k, capacites 100nF et GPIO sont conserves.
Le symbole quatre broches et l'empreinte sont locaux dans libs/.
Le dessin de fabrication E-Switch P010337 Rev B et les dimensions de l'empreinte sont
conserves dans docs/Buttons/. SW13/SW14 restent les commandes volume.

Le TL3315NF160Q remplace le MPTSL-62K-V. Adapter la hauteur des poussoirs
du boitier a sa hauteur de 0,55 mm. Les anciens fichiers MPTSL sont conserves
pour historique et ne sont plus affectes aux composants du schema.


## Mise a jour ecran du 17/12/2026

Le connecteur J5 GCT FFC2B35-14-T remplace le Hirose 10 contacts pour
la nouvelle dalle ST7789P3 2,0 pouces 14P. Les passifs, Q1 et les GPIO
sont conserves. Symbole et empreinte sont locaux ; aucun modele 3D Hirose
n'est reutilise pour le GCT. Les dessins sources sont dans docs/Display/.
Les mentions FH12/10P du paragraphe historique du 16/12 concernent l'ancien ecran.
