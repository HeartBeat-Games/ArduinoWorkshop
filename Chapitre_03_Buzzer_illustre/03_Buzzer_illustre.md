# Chapitre 03 — Arduino : produire un retour sonore

**Prérequis :** Chapitres 01 et 02 : sorties numériques, LED, bouton et conditions.  
**Dans la progression :** Réutiliser les sorties pour le son, puis associer plusieurs formes de feedback.

## Objectifs pédagogiques

Réaliser un montage électronique capable de produire un signal sonore avec Arduino Uno. À la fin de ce chapitre, tu pourras :

- Comprendre le fonctionnement d'un buzzer et distinguer un buzzer actif d'un buzzer passif.
- Commander un buzzer actif avec une sortie numérique.
- Programmer une alternance entre son et silence.
- Modifier la durée et le rythme des signaux sonores.
- Comprendre le principe de génération d'une fréquence avec un buzzer passif.
- Associer un retour sonore à un retour lumineux.

## 1. Comprendre le buzzer

Un buzzer est un composant électronique qui transforme un signal électrique en son. Il est notamment utilisé pour produire des bips, des alarmes et des signaux de confirmation.

Comme la LED, le buzzer est un composant de sortie (*output*). Arduino commande le composant, qui réagit dans le monde physique.

```text
Programme Arduino → Sortie numérique → Buzzer → Son
                     Digital Output             Feedback
```

Le son produit constitue un retour sonore (*audio feedback*). Dans un projet interactif, il peut indiquer qu'une action a été prise en compte, signaler une erreur ou prévenir l'utilisateur d'un changement d'état.

![Figure 03.01 — Anatomie d’un buzzer polarisé à deux bornes](images/01_anatomie_buzzer.png)

### Buzzer actif et buzzer passif

Il existe deux grandes catégories de buzzers. Elles ne se commandent pas de la même façon.

**Buzzer actif :** il possède un oscillateur interne. Lorsqu'il reçoit une alimentation continue adaptée, il produit un son dont la fréquence est généralement fixe. Il suffit donc de l'activer ou de le désactiver avec `digitalWrite()`.

**Buzzer passif :** il ne possède pas d'oscillateur interne. Arduino doit lui fournir un signal électrique périodique pour produire un son. En modifiant la fréquence de ce signal, on peut modifier la hauteur du son.

| Caractéristique | Buzzer actif | Buzzer passif |
| --- | --- | --- |
| Oscillateur intégré | Oui | Non |
| Signal de commande | Tension continue | Signal périodique |
| Fréquence sonore | Généralement fixe | Variable |
| Fonction Arduino | `digitalWrite()` | `tone()` et `noTone()` |
| Utilisation | Bips, alertes, rythmes | Notes, mélodies, effets sonores |

Le montage principal de ce cours utilise un buzzer actif à deux bornes. L'apparence des deux types de buzzers étant parfois très proche, vérifie la référence du composant avant de le brancher.

![Figure 03.02 — Comparaison entre buzzer actif et passif](images/02_actif_passif.png)

*Le marquage et la forme ne suffisent pas à distinguer les modèles. Pour un buzzer passif, `tone()` est une méthode de génération du signal périodique, pas la seule possible.*

## 2. Matériel et logiciels

| Matériel | Quantité | Fonction |
| --- | ---: | --- |
| Arduino Uno R3 | 1 | Commander le buzzer |
| Buzzer actif 5 V à deux bornes | 1 | Produire un signal sonore |
| Breadboard | 1 | Réaliser le montage sans soudure |
| Câbles Dupont mâle-mâle | Selon le montage | Relier la carte et le composant |
| Câble USB de données | 1 | Alimenter et programmer la carte |

**Logiciel :** Arduino IDE.

Pour la partie sur les fréquences, prévoir un buzzer passif piézoélectrique compatible avec Arduino. Pour l’alarme et les exercices, réutilise la LED, la résistance de 220 Ω ou 330 Ω et le bouton des chapitres précédents.

### Précaution électrique — obligatoire avant le branchement

**Ne connecte pas un buzzer de référence inconnue à une sortie Arduino.** Pour le cours, l’enseignant doit valider la fiche technique du modèle distribué : type (actif/passif), tension nominale, courant maximal, polarité et mode de commande. Si une de ces données manque, utilise un composant validé ou un montage de commande adapté avant de poursuivre.

Le branchement direct décrit dans ce cours est réservé à un buzzer dont la tension nominale et la consommation sont compatibles avec une sortie de l'Arduino Uno R3. Vérifie sa documentation : le courant de fonctionnement doit rester dans la limite recommandée de 20 mA par broche, avec une marge de sécurité. Un buzzer plus gourmand nécessite un circuit de commande adapté, par exemple un transistor, et éventuellement une alimentation séparée avec masse commune. Un modèle électromagnétique peut aussi nécessiter une protection contre les surtensions selon sa documentation. Si la référence ou le courant sont inconnus, ne le branche pas directement à D8.

Les modules à trois broches (`S`, `VCC`, `GND`) peuvent nécessiter un branchement différent. Ne transpose pas directement le schéma à deux bornes à un module sans vérifier sa documentation.

![Figure 03.03 — Vérification de la compatibilité électrique](images/03_compatibilite_electrique.png)

## 3. Comprendre les sorties numériques

Une broche numérique configurée comme sortie peut prendre deux états électriques.

| État | Valeur logique | Tension typique sur Arduino Uno R3 | Buzzer actif du montage |
| --- | ---: | --- | --- |
| `HIGH` | 1 | Proche de 5 V | Son |
| `LOW` | 0 | Proche de 0 V | Silence |

Pour configurer la broche D8 en sortie :

```cpp
pinMode(8, OUTPUT);
```

Pour activer le buzzer :

```cpp
digitalWrite(8, HIGH);
```

Pour le désactiver :

```cpp
digitalWrite(8, LOW);
```

Le principe est le même que pour allumer ou éteindre une LED au chapitre 01. Seule la nature du retour physique change : le buzzer produit un son au lieu de produire de la lumière.

## 4. Réaliser le montage électronique

### Identifier les bornes du buzzer

Sur un buzzer polarisé, le symbole `+` indique la borne positive. La borne négative doit être connectée à GND.

Ne te fie pas uniquement à la longueur des pattes : utilise les marquages et la documentation du composant.

### Branchement

Débranche le câble USB de l'Arduino avant d'assembler ou de modifier le circuit.

| Buzzer actif | Arduino Uno |
| --- | --- |
| Borne positive (+) | D8 |
| Borne négative (−) | GND |

1. Place le buzzer sur la breadboard de manière à ce que ses deux bornes soient sur des groupes de contacts distincts.
2. Relie la borne positive à la broche numérique D8.
3. Relie la borne négative à une broche GND de l'Arduino.
4. Vérifie la polarité et les connexions avant de reconnecter le câble USB.

### Schéma de principe

```text
Arduino Uno R3                   Buzzer actif 5 V

     D8  ──────────────────────────── (+)
                                       │
                                    [ BUZZER ]
                                       │
    GND  ──────────────────────────── (−)
```

La breadboard sert uniquement à établir les connexions. Dans sa zone centrale, les trous d'un même groupe sont reliés électriquement. Les deux bornes du buzzer ne doivent pas être insérées dans un même groupe connecté, sinon elles seront court-circuitées.

![Figure 03.04 — Schéma et exemple de câblage du buzzer sur D8](images/04_montage_buzzer.png)

*Les numéros de colonnes de la breadboard sont indicatifs : adapte l’espacement aux bornes du composant réel. Les groupes doivent rester distincts.*

## 5. Programmer le buzzer actif

Ouvre Arduino IDE et crée un nouveau programme (*sketch*).

```cpp
const int buzzerPin = 8;

void setup() {
    // Configurer la broche D8 comme sortie
    pinMode(buzzerPin, OUTPUT);
}

void loop() {
    // Activer le buzzer
    digitalWrite(buzzerPin, HIGH);

    // Attendre une seconde
    delay(1000);

    // Désactiver le buzzer
    digitalWrite(buzzerPin, LOW);

    // Attendre une seconde
    delay(1000);
}
```

### Déclarer la broche

```cpp
const int buzzerPin = 8;
```

La constante `buzzerPin` contient le numéro de la broche utilisée. Elle évite de répéter le numéro 8 partout dans le programme. Si le montage évolue, il suffit de modifier cette valeur.

### Configurer la sortie

```cpp
void setup() {
    pinMode(buzzerPin, OUTPUT);
}
```

La fonction `setup()` s'exécute une fois au démarrage ou à la réinitialisation de la carte. Elle configure ici la broche comme sortie.

### Répéter une séquence

La fonction `loop()` s'exécute continuellement. Chaque passage dans la boucle active le buzzer, attend une seconde, le désactive, puis attend une nouvelle seconde.

| Instruction | Rôle |
| --- | --- |
| `pinMode()` | Configurer une broche |
| `digitalWrite()` | Modifier l'état d'une sortie numérique |
| `HIGH` | Activer le buzzer actif de ce montage |
| `LOW` | Désactiver le buzzer |
| `delay()` | Attendre une durée en millisecondes |

### Résultat attendu

```text
Buzzer ON  ┌───────┐       ┌───────┐       ┌
           │       │       │       │       │
Buzzer OFF │       └───────┘       └───────┘
           0       1       2       3       4  Temps (s)
```

Une seconde de son, une seconde de silence : le cycle complet dure deux secondes, puis se répète.

![Figure 03.05 — Chronogramme du buzzer actif](images/05_chronogramme_sonore.png)

## 6. Téléverser et tester le programme

1. Relie Arduino à l'ordinateur avec le câble USB de données.
2. Dans Arduino IDE, sélectionne la carte **Arduino Uno** et le port correspondant.
3. Clique sur **Vérifier** pour compiler le programme.
4. Clique sur **Téléverser** pour envoyer le programme sur la carte.
5. Attends la fin du téléversement.
6. Vérifie que le buzzer émet un son pendant une seconde, puis reste silencieux pendant une seconde.

Le programme se lance automatiquement après le téléversement. Il continue à s'exécuter tant que la carte est alimentée.

## 7. Modifier le rythme sonore

La fonction `delay()` prend une durée exprimée en millisecondes.

| Valeur | Durée |
| ---: | --- |
| 100 | 0,1 seconde |
| 250 | 0,25 seconde |
| 500 | 0,5 seconde |
| 1000 | 1 seconde |
| 2000 | 2 secondes |

Pour produire un bip court toutes les secondes environ, remplace le contenu de `loop()` par :

```cpp
void loop() {
    digitalWrite(buzzerPin, HIGH);
    delay(100);

    digitalWrite(buzzerPin, LOW);
    delay(900);
}
```

La durée du son et celle du silence définissent ensemble le rythme. Modifier ces délais ne modifie pas directement la hauteur sonore d'un buzzer actif.

**À retenir :** `delay()` suspend l'exécution du programme principal. Pour gérer plusieurs interactions simultanément dans un projet plus complexe, on pourra utiliser `millis()` à la place. Ce point constitue un complément technique au montage de base.

## 8. Utiliser un buzzer passif

> Complément pédagogique : les exemples de code de cette section développent la distinction entre buzzer actif et passif introduite dans le tutoriel.

Un buzzer passif compatible avec Arduino peut produire différents sons si on lui fournit un signal périodique. Utilise de préférence un transducteur piézoélectrique prévu pour être piloté par une sortie logique ; vérifie les exigences électriques de ton composant.

Pour produire ce signal, Arduino propose la fonction `tone()`.

### Comprendre la fréquence

La fréquence indique le nombre d'oscillations d'un signal par seconde. Elle s'exprime en hertz (Hz).

```text
Fréquence basse :  ┌────┐    ┌────┐
                   │    │    │    │
                  ─┘    └────┘    └────

Fréquence haute :  ┌─┐ ┌─┐ ┌─┐ ┌─┐
                   │ │ │ │ │ │ │ │
                  ─┘ └─┘ └─┘ └─┘ └────
```

À durée égale, le second signal comporte davantage d'oscillations. En général, une fréquence plus basse correspond à un son plus grave et une fréquence plus élevée à un son plus aigu, dans les limites de fonctionnement du buzzer.

![Figure 03.06 — Comparaison des fréquences sur une même échelle de temps](images/06_frequence.png)

### Les fonctions tone() et noTone()

| Instruction | Rôle |
| --- | --- |
| `tone(8, 440)` | Générer un signal carré de 440 Hz sur D8 |
| `tone(8, 440, 200)` | Générer ce signal pendant 200 ms |
| `noTone(8)` | Arrêter la génération du signal |

### Programme complet

Après avoir débranché l'USB, remplace le buzzer actif par un buzzer passif à deux bornes compatible avec la commande directe. Respecte ses indications de câblage et reconnecte la carte.

```cpp
const int buzzerPin = 8;

void setup() {
    pinMode(buzzerPin, OUTPUT);
}

void loop() {
    // Produire un son de 440 Hz
    tone(buzzerPin, 440);
    delay(1000);

    // Arrêter le son
    noTone(buzzerPin);
    delay(1000);
}
```

Modifie la fréquence de `tone()` pour comparer plusieurs hauteurs de son, par exemple 330, 440 et 660 Hz. La fonction `tone()` n'attend pas la fin du son : lorsqu'on indique une durée, le signal s'arrête automatiquement au terme de celle-ci, tandis que le reste du programme peut continuer.

### Limites de tone() sur l’Uno R3

- Le signal électrique est carré, avec des durées haute et basse égales (rapport cyclique de 50 %).
- Une seule tonalité peut être générée à la fois. Il est possible de changer la fréquence sur la même broche ; pour changer de broche, arrête d’abord la tonalité précédente avec `noTone()`.
- La fréquence minimale documentée est de 31 Hz. La plage réellement audible dépend du transducteur utilisé.
- `tone()` est non bloquante ; les appels à `delay()` du programme d’exemple, eux, suspendent la boucle principale.

## 9. Associer une LED et un buzzer

Le tutoriel présente une alarme associant une LED et un buzzer. Nous pouvons construire cette extension en réutilisant le montage du cours sur la LED.

Un même événement peut ainsi déclencher deux retours physiques : un signal lumineux et un signal sonore.

### Branchement complémentaire

Conserve le buzzer actif sur D8 et GND. Ajoute une LED sur D13 avec sa résistance en série (220 Ω ou 330 Ω).

| Composant | Connexion |
| --- | --- |
| Buzzer actif (+) | D8 |
| Buzzer actif (−) | GND |
| Anode LED | D13 via une résistance de 220 Ω ou 330 Ω |
| Cathode LED | GND |

```text
D8  ─────────────── Buzzer actif (+ vers −) ──┐
                                              │
D13 ─── Résistance ─── LED (anode → cathode) ──┤
                                              │
GND ──────────────────────────────────────────┘
```

![Figure 03.07 — Schéma de câblage LED et buzzer](images/07_montage_led_buzzer.png)

*Exemple de placement : adapte les colonnes à l’écartement réel des pattes. Relie les deux masses à GND de la carte.*

### Programmer une alarme intermittente

Ce programme est un exemple complémentaire reconstitué pour mettre en pratique l'extension présentée dans le tutoriel.

```cpp
const int buzzerPin = 8;
const int ledPin = 13;

void setup() {
    pinMode(buzzerPin, OUTPUT);
    pinMode(ledPin, OUTPUT);
}

void loop() {
    // Activer le son et la lumière
    digitalWrite(buzzerPin, HIGH);
    digitalWrite(ledPin, HIGH);
    delay(500);

    // Désactiver le son et la lumière
    digitalWrite(buzzerPin, LOW);
    digitalWrite(ledPin, LOW);
    delay(500);
}
```

La LED et le buzzer s'activent ensemble, puis se désactivent ensemble. Le cycle se répète chaque seconde.

Cette association est un exemple de feedback multimodal : plusieurs formes de retour sont utilisées pour communiquer un même état à l'utilisateur.

### Déclencher le feedback à partir d'une entrée

Pour passer d'une alarme automatique à une alarme interactive, réutilise le bouton du chapitre 02 entre D2 et GND avec `INPUT_PULLUP`. Dans `loop()`, lis D2 et utilise une condition `if / else` pour commander le buzzer actif sur D8. Évite `delay()` si le son doit s'arrêter dès le relâchement. Cette extension réunit une entrée et une sortie sonore.

![Figure 03.08 — Principe du feedback multimodal à partir du bouton](images/08_feedback_multimodal.png)

Sur l’Uno R3, `tone()` interfère avec le PWM (`analogWrite()`) sur D3 et D11. Cela ne gêne pas une LED simplement allumée ou éteinte par `digitalWrite()`. Pour une future LED à luminosité variable pendant un son, choisis par exemple D9 et adapte le câblage et le code. D13 reste la LED principale ON/OFF du cours.

## 10. Vérifications et dépannage

| Problème | Vérification |
| --- | --- |
| Aucun son | Vérifier le branchement de GND, la polarité et la broche D8. |
| Un clic mais pas de son continu | Vérifier si le composant est passif ; essayer le programme avec `tone()` si le matériel est compatible. |
| Son continu | Vérifier la commande `LOW`, les délais et le branchement sur D8 plutôt que sur 5 V. |
| Son trop faible ou irrégulier | Vérifier la référence, la tension nominale, la consommation et les contacts de la breadboard. |
| Le programme ne se téléverse pas | Vérifier le câble USB, la carte sélectionnée et le port dans Arduino IDE. |
| La carte chauffe ou redémarre | Débrancher immédiatement et vérifier les courts-circuits et la consommation du buzzer. |
| La LED ne s'allume pas dans l'alarme | Vérifier la polarité, la résistance et le branchement sur D13. |

Ne change jamais les connexions du circuit lorsqu'il est alimenté. Évite de placer le buzzer près de l'oreille pendant les tests.

## 11. À retenir

- Un buzzer est un composant de sortie qui produit un retour sonore.
- Un buzzer actif compatible peut être contrôlé par `HIGH` et `LOW`.
- Un buzzer passif nécessite un signal périodique, que la fonction `tone()` permet de générer.
- `delay()` permet de modifier la durée d'un son et d'un silence, tandis que la fréquence détermine la hauteur du signal sonore.
- Le son et la lumière peuvent être associés pour produire un feedback multimodal.
- Vérifie toujours les caractéristiques électriques d'un composant avant de le connecter à une broche Arduino.

Référence technique : [Arduino — tone()](https://docs.arduino.cc/language-reference/en/functions/advanced-io/tone/).

### Documentation officielle Arduino

- [Uno R3 — caractéristiques et brochage](https://docs.arduino.cc/hardware/uno-rev3/)
- [tone()](https://docs.arduino.cc/language-reference/en/functions/advanced-io/tone/)
- [noTone()](https://docs.arduino.cc/language-reference/en/functions/advanced-io/notone/)
- [Tone Melody](https://docs.arduino.cc/built-in-examples/digital/toneMelody/)

**Ressource :** *How to Connect a Buzzer to Arduino UNO – Beginner Tutorial*, Tech Inventor Hub (vidéo fournie). Le montage actif et le rythme reprennent le tutoriel ; les programmes sont reconstitués, et les extensions et exercices sont des compléments.

**Note de validation :** les sketches complets ont été vérifiés syntaxiquement avec un compilateur C++ et une API Arduino simulée. Cette vérification ne remplace pas une compilation pour Uno R3 avec le cœur Arduino AVR, ni un essai sur la carte. La référence exacte du buzzer doit être validée avant le montage.

## 12. Exercices de compréhension

### Exercice 1 — Comprendre le composant (2 min)

Pour un buzzer actif, puis un buzzer passif, indique quelle fonction utiliser pour produire un son et pourquoi. Comment vérifier que le branchement direct à D8 est adapté ?

**Validation :** tu distingues la commande ON/OFF, la génération d’une fréquence et les conditions électriques de branchement.

### Exercice 2 — Modifier le rythme (5 min)

Avec un buzzer actif compatible, programme un bip de 200 ms suivi d’un silence de 800 ms. Si tu disposes uniquement d’un buzzer passif, utilise `tone()` puis `noTone()` aux mêmes durées. Le cycle doit se répéter.

**Validation :** le signal se répète environ une fois par seconde. Explique pourquoi modifier la durée du bip n’est pas équivalent à modifier sa fréquence sonore.

### Exercice 3 — Créer un feedback interactif (5 à 10 min)

Reprends le bouton sur D2 et la LED sur D13. Ajoute le buzzer actif compatible sur D8 : pendant l’appui, la LED et le buzzer s’activent ensemble ; au relâchement, les deux s’arrêtent. Si ton buzzer est passif, utilise `tone()` et `noTone()` à la place des deux commandes du buzzer.

**Validation :** les deux sorties suivent l’état du bouton, sans attente programmée. Tu sais expliquer le lien entre entrée, traitement et feedback.
