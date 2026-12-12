# Bibliotheques embarquees

Ces symboles, empreintes et modeles proviennent des bibliotheques officielles
de la communaute KiCad installees avec KiCad 10.0.6. Seuls les elements utilises
sont embarques. Les empreintes affectees et les modeles presents utilisent
exclusivement des chemins `${KIPRJMOD}`. Les composants sans empreinte restent
reperes dans `../docs/CONCEPTION.md`.

Sources : [symboles](https://gitlab.com/kicad/libraries/kicad-symbols),
[empreintes](https://gitlab.com/kicad/libraries/kicad-footprints),
[modeles 3D](https://gitlab.com/kicad/libraries/kicad-packages3D).
Le fichier `provenance.json` associe chaque symbole a sa bibliotheque d'origine.

Licence des bibliotheques : **CC BY-SA 4.0 avec exception KiCad**.
Le texte CC BY-SA 4.0 est fourni dans `LICENSE-CC-BY-SA-4.0.txt`.
[Notice officielle et exception](https://www.kicad.org/libraries/license/).
L'exception officielle est reproduite ci-dessous :

> To the extent that the creation of electronic designs that use 'Licensed Material' can be considered to be 'Adapted Material', then the copyright holder waives article 3 of the license with respect to these designs and any generated files which use data provided as part of the 'Licensed Material'.

Modifications locales du 10/12/2026 : suppression de l'heritage des symboles,
localisation des empreintes et des modeles, separation des broches GND groupees
du WROOM (1, 15, 38, 39). La broche 27 du WROOM R2 est representee comme
PSRAM_CS, passive, pour son rappel externe de 10k preconise par Espressif ;
elle reste reservee a la PSRAM. Les symboles locaux SN74CB3Q3257 et TPS63802DLA
sont dessines d'apres les brochages TI et places dans cette meme bibliotheque.
Les ajouts et modifications de cette bibliotheque sont fournis sous CC BY-SA 4.0
avec la meme exception KiCad.

Les modeles 3D du S3-MINI (empreinte commune S2-MINI) et du BQ24074 n'etaient
pas presents dans l'installation : les references vers ces fichiers absents
ont ete retirees. Les empreintes sont presentes. Les 11 autres modeles STEP
utilises sont inclus ; aucun telechargement n'est necessaire pour ces modeles.

## Revision P1 - 11/12/2026

TPS63802 retire du schema et de la bibliotheque de symboles utilisee.
Ajouts : TPS61085DGK_P1 et TLV62569DBV_P1 d'apres les fiches TI ; empreintes
KiCad standard VSSOP-8 3x3 et SOT-23-5. Les brochages sont compares aux pads
de ces empreintes ; il n'y a pas de pad central sur ces deux references.
Ajout de la diode SMA, des condensateurs 1206 et de leurs modeles disponibles.

PCM5102A_P1, PAM8908_P1, SN74CB3Q3257_P1, MicroSD_SPI_P1 et Jack_TRS_P1 :
presentation fonctionnelle avec numeros et types de broches conserves, pour
dessiner des liaisons directes. Passifs horizontaux locaux R_H, C_H, C_H_R,
L_H et FB_H et diode Schottky_H ; valeurs et numeros physiques dans la BOM.
Ces ajouts sont fournis sous la meme CC BY-SA 4.0 avec exception KiCad.
Des empreintes/modeles de la revision precedente peuvent rester dans le dossier.

## Revision P2 - 12/12/2026

Le symbole ESP32-S31-WROOM-1 a ete dessine a partir du brochage Espressif.
L'empreinte provient de la bibliotheque KiCad Espressif, sous CC BY-SA 4.0
avec la meme exception que ci-dessus. Elle conserve la zone d'exclusion de
l'antenne. L'empreinte locale a ete integree sans lien vers le modele STEP externe.
[Source de l'empreinte](https://github.com/espressif/kicad-libraries/blob/main/footprints/Espressif.pretty/ESP32-S31-WROOM-1.kicad_mod)
[Licence Espressif](https://github.com/espressif/kicad-libraries/blob/main/LICENSE.md)
