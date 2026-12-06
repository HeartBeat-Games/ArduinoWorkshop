# JAM — Arduino × Unity

## Support de cours illustré · V3

Ce cours propose une initiation progressive à l’électronique programmable et à la création d’interactions entre le monde physique et le monde numérique. Il est conçu autour de l’Arduino Uno R3, puis de sa communication avec Unity.

**Contenu :** 4 chapitres au format Markdown, 37 illustrations et 12 exercices de compréhension (3 par chapitre).

## Comment utiliser le cours

1. Décompresser l’intégralité de l’archive dans un même dossier.
2. Ouvrir ce fichier `README.md` dans un lecteur Markdown (par exemple l’aperçu Markdown de Visual Studio Code).
3. Suivre les chapitres dans l’ordre proposé et réaliser les exercices.
4. Conserver les dossiers `images` à côté de leur fichier Markdown : les illustrations utilisent des chemins relatifs.

## Sommaire

### [Chapitre 01 — Arduino : allumer et faire clignoter une LED](Chapitre_01_LED_illustre/01_LED_illustre.md)

10 illustrations · 3 exercices.

- 1. Comprendre la LED
- 2. Matériel et logiciels
- 3. Comprendre les sorties numériques
- 4. Écrire le premier programme Arduino
- 5. Téléverser le programme sur Arduino
- 6. Réaliser le montage avec une LED externe
- 7. Modifier le rythme du clignotement
- 8. Vérifications et dépannage
- 9. À retenir
- 10. Exercices de compréhension
  - Exercice 1 — Comprendre le montage (2 min)
  - Exercice 2 — Accélérer le clignotement (5 min)
  - Exercice 3 — Créer un signal lumineux (5 min)

### [Chapitre 02 — Arduino : lire un bouton poussoir](Chapitre_02_Bouton_Poussoir_illustre/02_Bouton_Poussoir_illustre.md)

8 illustrations · 3 exercices.

- 1. Comprendre le bouton poussoir
- 2. Matériel et logiciels
- 3. Comprendre les entrées numériques
- 4. Utiliser INPUT_PULLUP
- 5. Réaliser le montage électronique
- 6. Programmer le bouton poussoir
- 7. Téléverser et tester le programme
- 8. Vérifications et dépannage
- 9. À retenir
- 10. Exercices de compréhension
  - Exercice 1 — Prédire les états (2 min)
  - Exercice 2 — Inverser le comportement (5 min)
  - Exercice 3 — Choisir deux retours lumineux (5 à 10 min)

### [Chapitre 03 — Arduino : produire un retour sonore](Chapitre_03_Buzzer_illustre/03_Buzzer_illustre.md)

8 illustrations · 3 exercices.

- 1. Comprendre le buzzer
- 2. Matériel et logiciels
- 3. Comprendre les sorties numériques
- 4. Réaliser le montage électronique
- 5. Programmer le buzzer actif
- 6. Téléverser et tester le programme
- 7. Modifier le rythme sonore
- 8. Utiliser un buzzer passif
- 9. Associer une LED et un buzzer
- 10. Vérifications et dépannage
- 11. À retenir
- 12. Exercices de compréhension
  - Exercice 1 — Comprendre le composant (2 min)
  - Exercice 2 — Modifier le rythme (5 min)
  - Exercice 3 — Créer un feedback interactif (5 à 10 min)

### [Chapitre 04 — Arduino × Unity : connecter le physique et le numérique](Chapitre_04_Arduino_Unity_illustre/04_Arduino_Unity_illustre.md)

11 illustrations · 3 exercices.

- 1. Comprendre la communication entre Arduino et Unity
- 2. Matériel et logiciels
- 3. Réaliser le montage électronique
- 4. Programmer Arduino
- 5. Préparer Unity
- 6. Programmer la connexion série dans Unity
- 7. Le mapping : transformer une donnée en interaction
- 8. Contrôler la LED depuis Unity
- 9. Vérifications et dépannage
- 10. À retenir
- 11. Exercices de compréhension
  - Exercice 1 — Comprendre le protocole (3 min)
  - Exercice 2 — Modifier le mapping (5 min)
  - Exercice 3 — Faire réagir le monde physique (5 à 10 min)

## Repères de câblage communs

| Composant | Broche Arduino Uno R3 |
| --- | --- |
| LED principale (avec résistance en série) | D13 |
| LED secondaire (avec résistance en série) | D12 |
| Bouton poussoir | D2 |
| Buzzer compatible | D8 |
| Curseur du potentiomètre | A1 |
| Alimentation du potentiomètre | 5V et GND |
| Liaison série matérielle (à réserver) | D0 / RX et D1 / TX |

## Prérequis matériels et logiciels

Arduino Uno R3, câble USB de données, breadboard, fils Dupont, LED et résistances de 220 Ω ou 330 Ω, bouton poussoir, buzzer adapté et potentiomètre linéaire de 10 kΩ. Arduino IDE est utilisé dans tous les chapitres ; Unity et un éditeur C# sont nécessaires au chapitre 04. Les listes et précautions détaillées figurent dans chaque chapitre.

## Références et validation

Les chapitres contiennent leurs propres liens vers la documentation officielle Arduino. Voir notamment [Arduino Uno R3](https://docs.arduino.cc/hardware/uno-rev3/) et [la référence du langage Arduino](https://docs.arduino.cc/language-reference/en/).

Les schémas sont pédagogiques et les interfaces logicielles illustrées sont des reconstitutions. Les montages et le script Unity doivent encore être validés sur le matériel et dans l’environnement du cours. Vérifier la référence et les caractéristiques électriques du buzzer avant tout branchement direct à une sortie Arduino.

## Organisation des fichiers

Chaque dossier de chapitre contient le support Markdown et son sous-dossier `images/`. Les quatre chapitres illustrés sont conservés sans modification dans cette archive ; seul ce README est ajouté.
