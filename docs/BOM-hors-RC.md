# BOM du schéma actuel, hors résistances et condensateurs

Générée le 18/12/2026 depuis un nouvel export natif de `KiCAD_MP3.kicad_sch`.
L'ancien CSV n'a pas servi de source. Projet : `esp32-mp3`.

131 composants dans le schéma ; 102 résistances/condensateurs exclus.
Cette BOM contient **29 composants, regroupés en 24 lignes** :
10 références fabricant identifiées (14 pièces) et 14 lignes à compléter (15 pièces).
Les inductances, ferrites, diodes et la sonde NTC sont conservées.
NTC1 est externe au PCB et reste comptée pour l'assemblage.

Le [CSV principal](../KiCAD_MP3.csv) utilise un séparateur point-virgule et UTF-8 avec BOM pour Excel français.
Il contient aussi les valeurs, feuilles, empreintes et codes fournisseur déjà présents dans le projet.
« Référence identifiée » décrit l'identification du composant ; ce statut ne constitue pas une validation du routage.

## Références identifiées

| Repères | Qté | Désignation | Référence fabricant | Fabricant | Source |
| --- | ---: | --- | --- | --- | --- |
| J5 | 1 | Connecteur FPC écran, 14 contacts, pas 0,5 mm | FFC2B35-14-T | GCT (Global Connector Technology) | [Fabricant](https://gct.co/connector/ffc2b35) |
| Q1 | 1 | MOSFET N du rétroéclairage | AO3400A | Alpha & Omega Semiconductor | [Fabricant](https://www.aosmd.com/products/mosfets/low-voltage-mosfets-12v-30v/ao3400a) |
| SW6, SW7, SW8, SW9, SW10 | 5 | Boutons de navigation | TL3315NF160Q | E-Switch | [Fabricant](https://www.e-switch.com/product/tl3315-series-ultra-low-profile-smt-tactile-switch/?part-number=TL3315NF160Q) |
| U1 | 1 | Module microcontrôleur Wi-Fi / Bluetooth | ESP32-S31-WROOM-1-N16R16V | Espressif Systems | [Fabricant](https://documentation.espressif.com/esp32-s31-wroom-1_wroom-1u_datasheet_en.pdf) |
| U4 | 1 | DAC audio I2S stéréo | PCM5102APWR | Texas Instruments | [Fabricant](https://www.ti.com/product/PCM5102A/part-details/PCM5102APWR) |
| U5 | 1 | Amplificateur casque stéréo | PAM8908JER | Diodes Incorporated | [Fabricant](https://www.diodes.com/datasheet/download/PAM8908.pdf) |
| U6 | 1 | Chargeur LiPo 1S avec PowerPath | BQ24074RGTR | Texas Instruments | [Fabricant](https://www.ti.com/product/BQ24074/part-details/BQ24074RGTR) |
| U7 | 1 | Convertisseur boost vers 5 V | TPS61085DGKR | Texas Instruments | [Fabricant](https://www.ti.com/product/TPS61085/part-details/TPS61085DGKR) |
| U8 | 1 | Protection ESD du port USB | USBLC6-2SC6 | STMicroelectronics | [Fabricant](https://www.st.com/en/protections-and-emi-filters/usblc6-2.html) |
| U9 | 1 | Régulateur buck vers 3,3 V | TLV62569DBVR | Texas Instruments | [Fabricant](https://www.ti.com/product/TLV62569/part-details/TLV62569DBVR) |

Le schéma actuel comporte cinq TL3315NF160Q : SW6 UP, SW7 DOWN,
SW8 LEFT, SW9 RIGHT, SW10 CENTER. SW12 ne figure plus dans le schéma.
Le connecteur d'écran est le GCT 14 contacts, pas l'ancien Hirose 10 contacts.

## Références à compléter

| Repères | Qté | Désignation | Valeur du schéma | État |
| --- | ---: | --- | --- | --- |
| D1 | 1 | Diode Schottky 2 A / 40 V | SS24 2A 40V | Fabricant à choisir |
| FB1, FB2 | 2 | Ferrite de filtrage audio | 600R@100MHz >=200mA | Référence et fabricant à choisir |
| J1 | 1 | Connecteur USB-C USB 2.0 | USB-C USB2 peripherique | Référence et fabricant à choisir |
| J2 | 1 | Connecteur batterie et sonde NTC | LiPo protegee + NTC externe | Référence et fabricant à choisir |
| J3 | 1 | Connecteur microSD | microSD SDMMC 4 bits | Référence et fabricant à choisir |
| J4 | 1 | Jack casque stéréo TRS 3,5 mm | Jack stereo TRS 3.5mm | Référence et fabricant à choisir |
| L1 | 1 | Inductance du boost | 4.7uH Isat>=4A | Référence et fabricant à choisir |
| L2 | 1 | Inductance du buck | 2.2uH Isat>=3.5A | Référence et fabricant à choisir |
| NTC1 | 1 | Sonde de température de batterie | 10k 103AT sur cellule | Référence complète et fabricant à confirmer |
| SW1 | 1 | Bouton RESET | RESET U1 | Référence et fabricant à choisir |
| SW2 | 1 | Bouton BOOT | BOOT U1 | Référence et fabricant à choisir |
| SW11 | 1 | Interrupteur marche / arrêt | ON/OFF | Référence et fabricant à choisir |
| SW13 | 1 | Bouton volume + | VOL_P | Référence et fabricant à choisir |
| SW14 | 1 | Bouton volume - | VOL_M | Référence et fabricant à choisir |

D1 porte la désignation SS24, utilisée par plusieurs fabricants ; aucun fabricant
n'est imposé dans le schéma. NTC1 n'indique qu'un type 103AT, sans référence complète.
Les autres lignes de cette section n'ont pas encore de MPN sélectionnée.

Cette nomenclature couvre les symboles du schéma. La dalle LCD, la cellule LiPo,
la carte microSD et le boîtier ne sont pas des symboles séparés de cette netlist.
Les liens mécaniques et d'achat correspondants restent dans `docs/Display/`,
`docs/Battery/` et `CAD/`. Aucune référence commerciale n'a été déduite du seul
nom d'un contrôleur d'écran ou d'un lien vendeur.

Les schémas, bibliothèques et empreintes ne sont pas modifiés pour cette mise à jour.
