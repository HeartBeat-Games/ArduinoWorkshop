# Chapitre 01 — Arduino : allumer et faire clignoter une LED

**Prérequis :** Aucun. Arduino IDE installé et une carte Uno R3.  
**Dans la progression :** Première sortie numérique ; les chapitres suivants réutilisent ce montage.

## Objectifs pédagogiques

Réaliser un premier montage électronique programmable avec Arduino Uno. À la fin de ce chapitre, tu pourras :

- Identifier la polarité d'une LED et comprendre le rôle de sa résistance.
- Configurer une broche Arduino comme sortie numérique (*digital output*).
- Allumer et éteindre une LED à l'aide d'un programme.
- Téléverser un sketch sur la carte Arduino.
- Modifier la durée et le rythme d'un clignotement.

## 1. Comprendre la LED

Une LED (*Light Emitting Diode*, ou diode électroluminescente) est un composant électronique qui produit de la lumière lorsqu'un courant électrique la traverse dans le bon sens.

Une LED possède deux pattes. Contrairement à une résistance classique, elle est polarisée : son orientation dans le circuit est importante.

| Patte | Nom | Connexion dans notre montage |
| --- | --- | --- |
| Longue (+) | Anode | Sortie numérique Arduino, via une résistance |
| Courte (−) | Cathode | GND (masse) |

Sur une LED standard dont les pattes n'ont pas été coupées, la patte longue correspond généralement à l'anode. Le méplat du boîtier permet aussi généralement d'identifier la cathode.

Si la LED est branchée à l'envers, elle ne s'allume normalement pas dans ce montage.

![Anatomie d’une LED](images/02_anatomie_led.png)

*Repères externes de polarité ; dessin indicatif.*

## 2. Matériel et logiciels

| Matériel | Quantité | Fonction |
| --- | ---: | --- |
| Arduino Uno R3 | 1 | Exécuter le programme et commander la LED |
| LED classique | 1 | Produire de la lumière |
| Résistance de 220 Ω ou 330 Ω | 1 | Limiter le courant dans la LED |
| Breadboard | 1 | Réaliser le circuit sans soudure |
| Câbles Dupont mâle-mâle | Selon le montage | Relier la carte et les composants |
| Câble USB de données | 1 | Alimenter et programmer la carte |

**Logiciel :** Arduino IDE.

![Matériel nécessaire](images/03_materiel.png)

*Planche de reconnaissance du matériel, non utilisable comme plan de brochage. Choisir des câbles mâle-mâle.*

### Le rôle de la résistance

La résistance limite le courant qui traverse la LED. Sans elle, une LED ordinaire branchée directement sur une sortie 5 V risque d'être endommagée, ainsi que la broche Arduino.

Dans cet exercice, une résistance de **220 Ω ou 330 Ω** convient à une LED classique sur un Arduino Uno R3.

À titre d’exemple, avec une LED rouge de tension directe proche de 2 V et une alimentation de 5 V, une résistance de 330 Ω donne environ (5 − 2) / 330 = 0,009 A, soit 9 mA. Avec 220 Ω, le courant théorique serait d’environ 13,6 mA. Ces estimations dépendent de la tension directe de la LED et de la tension réelle de sortie.

**Limites électriques de l’Uno R3 :** la logique est de 5 V et le courant recommandé est de 20 mA par broche. La limite absolue de 40 mA du microcontrôleur ne doit jamais servir de valeur de fonctionnement. Les limites cumulées de courant de la carte s’appliquent également : n’alimente pas un ensemble de composants gourmands directement par ses sorties. Vérifie les caractéristiques de la LED et conserve une marge.

La résistance doit être montée en série avec la LED : le courant doit traverser les deux composants. Elle peut être placée avant ou après la LED, et n'a pas de polarité.

![Codes couleur des résistances](images/04_resistances.png)

## 3. Comprendre les sorties numériques

L'Arduino Uno R3 possède des broches numériques numérotées de 0 à 13. Une broche configurée comme sortie peut prendre deux états :

| État | Valeur logique | Tension approximative | Effet dans notre montage |
| --- | ---: | --- | --- |
| `HIGH` | 1 | 5 V | LED allumée |
| `LOW` | 0 | 0 V | LED éteinte |

GND (*ground*) est la référence de tension du circuit, soit 0 V.

![HIGH et LOW](images/06_high_low.png)

Nous utilisons la broche **D13**, car elle commande également la LED intégrée à l'Arduino Uno R3, généralement repérée par la lettre L. Il est donc possible de tester le programme avant même de brancher une LED externe.

D13 n'est pas la seule sortie utilisable : le même principe s'applique à d'autres broches numériques disponibles, à condition d'adapter le câblage et le code. Pour le cours, garde D13 pour la LED principale, D12 pour une deuxième LED, D2 pour le bouton, D8 pour le buzzer et A1 pour le potentiomètre. Laisse D0 (RX) et D1 (TX) libres : elles servent à la liaison série matérielle avec l’ordinateur.

![Repères Arduino Uno R3](images/01_brochage.png)

*Schéma simplifié ; vérifier les inscriptions sur la carte et le [brochage officiel](https://docs.arduino.cc/hardware/uno-rev3/).*

## 4. Écrire le premier programme Arduino

Ouvre Arduino IDE et crée un nouveau sketch (programme Arduino).

L'objectif est d'allumer la LED pendant une seconde, puis de l'éteindre pendant une seconde, et de répéter cette séquence indéfiniment.

```cpp
void setup() {
    // Configurer la broche 13 comme sortie numérique
    pinMode(13, OUTPUT);
}

void loop() {
    // Allumer la LED
    digitalWrite(13, HIGH);

    // Attendre une seconde
    delay(1000);

    // Éteindre la LED
    digitalWrite(13, LOW);

    // Attendre une seconde
    delay(1000);
}
```

Ce programme est appelé **Blink**. Dans l’exemple officiel, Arduino utilise `LED_BUILTIN` à la place du nombre 13 pour désigner la LED intégrée. Sur l’Uno R3, les deux correspondent à la même broche. Pour une LED externe, nous gardons D13 explicitement afin que le code corresponde au câblage.

### La structure d'un sketch

Un programme Arduino possède deux fonctions principales :

- `setup()` : exécutée une seule fois au démarrage ou à la réinitialisation de la carte. Elle permet notamment de configurer les broches.
- `loop()` : exécutée en boucle après `setup()`. Elle contient les instructions que la carte répète continuellement.

![Structure d’un sketch Arduino](images/07_sketch.png)

### Les instructions utilisées

| Instruction | Explication |
| --- | --- |
| `pinMode(13, OUTPUT);` | Configure la broche 13 comme sortie. |
| `digitalWrite(13, HIGH);` | Place la sortie 13 à l'état haut. |
| `digitalWrite(13, LOW);` | Place la sortie 13 à l'état bas. |
| `delay(1000);` | Suspend l’exécution du programme principal pendant 1 000 millisecondes. |

Le premier argument de `pinMode()` et de `digitalWrite()` correspond au numéro de la broche utilisée.

Les lignes commençant par `//` sont des commentaires : elles expliquent le code mais ne sont pas exécutées.

## 5. Téléverser le programme sur Arduino

![Repères dans Arduino IDE](images/08_ide.png)

*Illustration simplifiée, et non capture réelle ; l’interface peut varier selon la version.*

1. Connecte l'Arduino Uno à l'ordinateur à l'aide du câble USB.
2. Dans Arduino IDE, sélectionne la carte **Arduino Uno** dans le menu Outils ou dans le sélecteur de carte.
3. Sélectionne le port série associé à la carte. Sous Windows, il apparaît généralement sous la forme `COM3`, `COM4`, etc. Le numéro dépend de ton ordinateur.
4. Clique sur **Vérifier** pour compiler le programme et détecter d'éventuelles erreurs.
5. Clique sur **Téléverser** pour transférer le programme vers la carte.
6. Attends la confirmation du téléversement.

La LED intégrée à l'Arduino Uno doit maintenant clignoter : une seconde allumée, une seconde éteinte.

La carte exécute ensuite ce programme tant qu'elle est alimentée, sans qu'il soit nécessaire de laisser Arduino IDE ouvert.

## 6. Réaliser le montage avec une LED externe

Débranche le câble USB de l'Arduino avant d'effectuer le câblage.

### Principe du circuit

```text
Arduino Uno R3

D13 ─── Résistance 220 Ω ─── Anode (+)
                              LED
GND ─────────────────────── Cathode (−)
```

| Connexion | Destination |
| --- | --- |
| D13 | Une extrémité de la résistance |
| Autre extrémité de la résistance | Anode de la LED (patte longue) |
| Cathode de la LED (patte courte) | GND |

### Utiliser la breadboard

La breadboard permet de connecter les composants sans soudure. Sur une breadboard standard, les trous d'un même groupe de cinq sont reliés électriquement. Les deux groupes séparés par la rainure centrale ne sont pas reliés entre eux. Les rails latéraux, lorsqu’ils existent, servent souvent à distribuer 5 V et GND ; ils peuvent être interrompus au milieu. Les couleurs ne créent aucune connexion : vérifie les continuités du modèle utilisé.

![Connexions internes de la breadboard](images/05_breadboard.png)

1. Place la LED sur la breadboard en mettant ses deux pattes dans deux groupes de trous distincts et non reliés.
2. Relie une extrémité de la résistance au même groupe de trous que l'anode.
3. Place l'autre extrémité de la résistance dans un groupe libre.
4. Relie ce groupe à la broche D13 avec un câble Dupont.
5. Relie le groupe de trous de la cathode à GND avec un deuxième câble.
6. Vérifie la polarité de la LED et l'absence de court-circuit.
7. Reconnecte le câble USB.

![Schéma de câblage LED sur D13](images/09_montage_led.png)

*Exemple de placement des composants. Les trois groupes de trous utilisés sont les colonnes 2, 6 et 9, côté A–E.*

La LED externe doit clignoter au même rythme que la LED intégrée. Il n'est pas nécessaire de téléverser à nouveau le programme si Blink est déjà chargé.

## 7. Modifier le rythme du clignotement

La fonction `delay()` utilise des millisecondes : 1 000 ms correspondent à une seconde.

Dans le programme initial, la séquence complète dure deux secondes :

```text
Temps :  0       1       2       3       4 s
HIGH     ┌───────┐       ┌───────┐       ┌
LOW      │       └───────┘       └───────┘
         ON      OFF     ON      OFF
```

![Chronogramme de Blink](images/10_blink.png)

*Tensions nominales approximatives ; durée du cycle : 2 s.*

En modifiant les valeurs des deux `delay()`, on peut changer la vitesse de clignotement ou créer des rythmes asymétriques.

| Durée allumée | Durée éteinte | Comportement |
| ---: | ---: | --- |
| 1000 ms | 1000 ms | Clignotement régulier, cycle de 2 s |
| 500 ms | 500 ms | Clignotement plus rapide |
| 100 ms | 100 ms | Clignotement très rapide |
| 200 ms | 1000 ms | Flash court suivi d'une pause |

Par exemple :

```cpp
void setup() {
    pinMode(13, OUTPUT);
}

void loop() {
    digitalWrite(13, HIGH);
    delay(200);

    digitalWrite(13, LOW);
    delay(1000);
}
```

Après chaque modification, téléverse le nouveau programme pour observer le résultat.

## 8. Vérifications et dépannage

| Problème | Vérification |
| --- | --- |
| La carte n'est pas détectée | Vérifier le câble USB de données et la connexion. |
| Le téléversement échoue | Vérifier le modèle de carte, le port série et les erreurs de compilation. |
| La LED intégrée clignote, mais pas la LED externe | Vérifier le câblage, la polarité, la résistance et les connexions de la breadboard. |
| La LED ne s'éteint jamais | Vérifier qu'elle est reliée à D13 et non à la broche 5V permanente. |
| Le rythme ne change pas | Vérifier que le programme modifié a bien été téléversé. |

Ne retire pas la résistance pour essayer de résoudre un problème de luminosité.

## 9. À retenir

- Une LED est un composant polarisé : son anode et sa cathode ne sont pas interchangeables.
- Une résistance en série limite le courant.
- Une sortie numérique peut prendre deux états : `HIGH` et `LOW`.
- `setup()` configure la carte, tandis que `loop()` répète les actions.
- `digitalWrite()` commande une sortie et `delay()` permet de gérer les durées.

Dans une expérience interactive, une LED peut servir de retour visuel (*feedback*) : confirmer une action, signaler un changement d'état ou transmettre une information à l'utilisateur.

> Pour aller plus loin : `delay()` empêche la boucle principale de continuer pendant l’attente, mais les interruptions restent actives. Les signaux PWM déjà configurés et la réception série par interruption peuvent continuer ; le tampon de réception reste limité. Pour lire des capteurs et traiter des commandes simultanément, nous utiliserons `millis()` au chapitre 04.

Pour aller plus loin : [documentation Arduino Uno R3](https://docs.arduino.cc/hardware/uno-rev3/).

### Documentation officielle Arduino

- [Uno R3 — caractéristiques et brochage](https://docs.arduino.cc/hardware/uno-rev3/)
- [Blink](https://docs.arduino.cc/built-in-examples/basics/Blink/)
- [digitalWrite()](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalwrite/)
- [delay()](https://docs.arduino.cc/language-reference/en/functions/time/delay/)
- [Blink Without Delay](https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay/)

**Ressource :** *How to Connect an LED to Arduino UNO | Beginner Tutorial* (vidéo fournie). Le montage et Blink reprennent le tutoriel ; le calcul de courant et les exercices sont des compléments.

**Note de validation :** les sketches complets ont été vérifiés syntaxiquement avec un compilateur C++ et une API Arduino simulée. Cette vérification ne remplace pas une compilation pour Uno R3 avec le cœur Arduino AVR, ni un essai sur la carte.

## 10. Exercices de compréhension

### Exercice 1 — Comprendre le montage (2 min)

Avant de brancher l’USB, indique à quoi servent la résistance et GND. Si la LED est montée à l’envers, quel comportement attends-tu ?

**Validation :** tu peux identifier le trajet D13 → résistance → LED → GND, puis vérifier la polarité sans retirer la résistance.

### Exercice 2 — Accélérer le clignotement (5 min)

Modifie uniquement les deux appels à `delay()` pour obtenir un cycle complet d’une seconde, avec autant de temps allumé qu’éteint. Téléverse et observe.

**Validation :** mesure environ cinq cycles en cinq secondes ; explique pourquoi la durée du cycle est la somme des deux délais.

### Exercice 3 — Créer un signal lumineux (5 min)

Programme un flash de 100 ms suivi de 900 ms d’obscurité. Avant de téléverser, prédis le nombre de flashs par seconde. Compare le résultat avec l’exercice 2.

**Validation :** le cycle a la même durée, mais la LED est allumée moins longtemps. Tu sais modifier le rythme sans changer le câblage.
