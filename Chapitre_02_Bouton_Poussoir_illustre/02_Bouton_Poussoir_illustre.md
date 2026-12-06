# Chapitre 02 — Arduino : lire un bouton poussoir

**Prérequis :** Chapitre 01 : LED, résistance, sorties numériques et téléversement.  
**Dans la progression :** Associer une entrée physique et une sortie : action → traitement → feedback.

## Objectifs pédagogiques

Réaliser un montage électronique interactif avec Arduino Uno. À la fin de ce chapitre, tu pourras :

- Comprendre le fonctionnement d'un bouton poussoir.
- Configurer une broche Arduino comme entrée numérique (*digital input*).
- Utiliser la résistance interne de pull-up avec `INPUT_PULLUP`.
- Lire l'état d'un bouton avec `digitalRead()`.
- Utiliser une condition `if / else` pour commander une LED.
- Réaliser une interaction physique associant une entrée et une sortie.

## 1. Comprendre le bouton poussoir

Un bouton poussoir est un interrupteur momentané. Dans cet exercice, nous utilisons un bouton normalement ouvert : lorsqu'il est relâché, la connexion électrique est interrompue ; lorsqu'il est pressé, la connexion est établie.

![Circuit ouvert et circuit fermé](images/02_circuit_ouvert_ferme.png)

*Figure 02.02 — Exemple de principe indépendant d’Arduino : une LED alimentée à 5 V doit toujours comporter une résistance en série.*

Contrairement au programme Blink du chapitre 01, qui allume et éteint une LED automatiquement, le programme de cet exercice réagit à une action de l'utilisateur.

```text
Utilisateur → Bouton poussoir → Arduino → LED
               Entrée (Input)   Traitement  Sortie (Output)
```

La lumière produite par la LED constitue un retour visuel (*feedback*) : elle permet à l'utilisateur de constater que son action a été prise en compte.

![De l’action au feedback](images/03_input_processing_output.png)

*Figure 02.03 — Entrée, traitement et sortie : le programme commande la LED en réponse au bouton.*

### Les quatre pattes du bouton

Un bouton poussoir tactile à quatre pattes possède généralement deux paires de bornes reliées intérieurement. L'appui relie ces deux paires entre elles.

```text
       Bouton relâché           Bouton pressé

 A1 ───┬── o     o ──┬── B1   A1 ───┬── o─────o ──┬── B1
       │             │              │             │
 A2 ───┘             └── B2   A2 ───┘             └── B2
```

Ce dessin représente les connexions électriques, pas nécessairement la disposition physique des pattes. Utilise une borne du groupe A et une borne du groupe B. Si tu relies deux bornes du même groupe, elles seront connectées en permanence, même sans appuyer.

En cas de doute, vérifie les paires de bornes avec un multimètre en mode continuité, sur le bouton débranché.

![Anatomie du bouton poussoir](images/01_anatomie_bouton.png)

*Figure 02.01 — Exemple de bouton à quatre pattes ; les paires réelles dépendent du modèle et doivent être vérifiées au multimètre.*

## 2. Matériel et logiciels

| Matériel | Quantité | Fonction |
| --- | ---: | --- |
| Arduino Uno R3 | 1 | Lire le bouton et commander la LED |
| Bouton poussoir normalement ouvert | 1 | Détecter une action de l'utilisateur |
| LED classique | 1 | Produire un retour lumineux |
| Résistance de 220 Ω | 1 | Limiter le courant dans la LED |
| Breadboard | 1 | Réaliser le montage sans soudure |
| Câbles Dupont mâle-mâle | Selon le montage | Relier la carte et les composants |
| Câble USB de données | 1 | Alimenter et programmer la carte |

**Logiciel :** Arduino IDE.

Pour le troisième exercice, prévoir une deuxième LED et sa propre résistance de 220 Ω ou 330 Ω.

La résistance de 220 Ω est destinée à la LED. Dans notre montage, aucune résistance externe de 10 kΩ n'est nécessaire pour le bouton, car nous utilisons la résistance interne de l'Arduino.

## 3. Comprendre les entrées numériques

Une broche numérique configurée comme entrée permet à Arduino de lire un état électrique.

| État | Valeur logique | Tension typique sur Arduino Uno R3 |
| --- | ---: | --- |
| `HIGH` | 1 | Proche de 5 V (dans ce montage) |
| `LOW` | 0 | Proche de 0 V (dans ce montage) |

Une entrée reconnaît des plages de tension, pas uniquement deux valeurs exactes. Dans ce montage, on utilise les deux niveaux proches des rails d’alimentation.

Dans cet exercice, la broche **D2** reçoit le signal du bouton et la broche **D13** commande la LED.

La fonction `digitalRead()` permet de lire une entrée :

```cpp
int buttonState = digitalRead(2);
```

La variable `buttonState` contient l'état électrique lu sur la broche D2.

### Le problème des entrées flottantes

Si une entrée configurée avec `INPUT` n'est reliée ni à une tension de référence ni à GND, son état peut devenir indéterminé. Arduino peut alors lire des valeurs instables, même lorsque personne ne touche le bouton.

On parle d'entrée flottante (*floating input*).

Pour éviter ce problème, nous utilisons `INPUT_PULLUP`.

## 4. Utiliser INPUT_PULLUP

Arduino Uno dispose de résistances internes de pull-up que l'on peut activer directement dans le programme :

```cpp
pinMode(2, INPUT_PULLUP);
```

La résistance interne relie faiblement l'entrée à 5 V. Lorsque le bouton est relâché, l'entrée est donc maintenue à `HIGH`. Lorsque le bouton est pressé, il relie D2 à GND et l'entrée passe à `LOW`.

### Principe électrique

```text
           5 V (interne à Arduino)
             │
       [Résistance pull-up]
             │
 D2 ─────────┴──────── [Bouton] ───── GND
```

La résistance pull-up interne (environ 20 à 50 kΩ sur l’Uno R3) limite le courant lorsque le bouton est pressé. Une résistance externe de pull-up n’est donc pas nécessaire ici ; la résistance de protection de la LED reste indispensable.

![Fonctionnement du pull-up interne](images/04_input_pullup.png)

*Figure 02.04 — Bouton ouvert : D2 est proche de 5 V ; bouton fermé : D2 est proche de 0 V.*

### Une logique inversée

| Action | État lu sur D2 | Valeur logique brute | LED souhaitée |
| --- | --- | ---: | --- |
| Bouton relâché | `HIGH` | 1 | Éteinte |
| Bouton pressé | `LOW` | 0 | Allumée |

**Avec `INPUT_PULLUP`, un bouton pressé correspond à `LOW`, et non à `HIGH`.**

![Tableau visuel de la logique inversée](images/05_logique_inversee.png)

*Figure 02.05 — Les états de D2 et de D13 sont opposés dans ce programme.*

Une autre méthode consiste à utiliser une résistance externe de pull-down et à câbler le bouton vers 5 V. Dans ce cas, la logique est différente. Nous n'utilisons pas cette méthode dans cet exercice : le câblage et le code suivants reposent uniquement sur `INPUT_PULLUP`.

## 5. Réaliser le montage électronique

Débranche le câble USB avant de modifier le câblage.

### Branchement du bouton

| Borne | Connexion |
| --- | --- |
| Première paire de bornes du bouton | D2 |
| Seconde paire de bornes du bouton | GND |

Le bouton ne doit pas être relié directement à 5 V dans ce montage.

### Branchement de la LED

| Composant | Connexion |
| --- | --- |
| Résistance de 220 Ω | Entre D13 et l'anode de la LED |
| Anode (+), généralement la patte longue | Résistance |
| Cathode (−), généralement la patte courte | GND |

### Schéma de principe

```text
 Arduino Uno R3

 D2  ─────────── [Bouton poussoir] ────┐
                                      │
 D13 ─── [220 Ω] ─── [LED + vers −] ──┤
                                      │
 GND ─────────────────────────────────┘
```

Les deux circuits partagent la même masse GND. La résistance est en série avec la LED.

![Schéma électrique et placement sur breadboard](images/06_montage_bouton_led.png)

*Figure 02.06 — Exemple de placement pour un bouton dont les paires sont disposées de part et d’autre de la rainure. Vérifie la continuité des paires avant de brancher. A = anode ; K = cathode. Les deux fils GND peuvent utiliser deux broches GND de la carte. Les broches sont représentées de façon fonctionnelle, pas à leur emplacement physique.*

### Utiliser la breadboard

Sur une breadboard classique, les trous sont reliés par groupes de cinq de chaque côté de la rainure centrale. Les groupes opposés ne sont pas reliés entre eux.

1. Place le bouton de façon à séparer ses deux groupes de bornes électriques, généralement à cheval sur la rainure centrale lorsque son format le permet.
2. Relie une borne du premier groupe à D2 et une borne du second groupe au rail de masse.
3. Relie le rail de masse à une broche GND de l'Arduino. Vérifie que le rail n'est pas interrompu au milieu.
4. Insère les deux pattes de la LED dans des groupes de trous distincts.
5. Relie D13 à l'anode à travers la résistance de 220 Ω, puis relie la cathode à GND.
6. Vérifie l'ensemble des connexions avant de rebrancher la carte en USB.

Le plan de la figure 02.06 utilise deux broches GND de la carte au lieu d’un rail de masse : les deux méthodes sont équivalentes. Les coordonnées sont un exemple à adapter à la taille et à l’orientation du bouton réel.

## 6. Programmer le bouton poussoir

Ouvre Arduino IDE et crée un nouveau sketch.

Le programme doit lire l'état du bouton en continu, allumer la LED si le bouton est pressé et l'éteindre dès qu'il est relâché.

```cpp
const int buttonPin = 2;
const int ledPin = 13;

void setup() {
    // Configurer le bouton en entrée avec pull-up interne
    pinMode(buttonPin, INPUT_PULLUP);

    // Configurer la LED en sortie numérique
    pinMode(ledPin, OUTPUT);
}

void loop() {
    // Lire l'état électrique du bouton
    int buttonState = digitalRead(buttonPin);

    // Si le bouton est pressé (LOW)
    if (buttonState == LOW) {
        digitalWrite(ledPin, HIGH);
    }
    else {
        // Sinon, le bouton est relâché
        digitalWrite(ledPin, LOW);
    }
}
```

### Déclarer les broches

```cpp
const int buttonPin = 2;
const int ledPin = 13;
```

Ces deux constantes associent un nom à chaque numéro de broche. `const` indique que la valeur ne doit pas être modifiée pendant l'exécution du programme, et `int` indique un nombre entier.

L'utilisation de noms rend le programme plus lisible et permet de modifier facilement le choix des broches.

### Configurer les entrées et les sorties

Dans `setup()`, la broche du bouton est configurée avec `INPUT_PULLUP` et celle de la LED avec `OUTPUT`.

### Lire le bouton

```cpp
int buttonState = digitalRead(buttonPin);
```

Cette instruction est exécutée à chaque passage dans `loop()`. Le programme obtient donc régulièrement une nouvelle valeur du bouton.

### Utiliser une condition

```cpp
if (buttonState == LOW) {
    digitalWrite(ledPin, HIGH);
}
else {
    digitalWrite(ledPin, LOW);
}
```

`if` signifie « si ». Le programme vérifie si la valeur lue est égale à `LOW`. Si c'est vrai, il allume la LED. Dans le cas contraire, le bloc `else` (« sinon ») éteint la LED.

Attention à ne pas confondre `=` qui affecte une valeur à une variable et `==` qui compare deux valeurs.

![Organigramme du programme](images/07_organigramme.png)

*Figure 02.07 — Le test de la condition est répété à chaque passage dans loop().*

| Instruction | Fonction |
| --- | --- |
| `pinMode(buttonPin, INPUT_PULLUP)` | Configurer une entrée avec pull-up interne |
| `pinMode(ledPin, OUTPUT)` | Configurer une sortie numérique |
| `digitalRead(buttonPin)` | Lire l'état du bouton |
| `buttonState == LOW` | Vérifier si le bouton est pressé |
| `if / else` | Choisir un comportement selon une condition |
| `digitalWrite(ledPin, HIGH)` | Allumer la LED |
| `digitalWrite(ledPin, LOW)` | Éteindre la LED |

Contrairement au programme Blink du chapitre 01, aucun `delay()` n'est nécessaire ici. La boucle peut ainsi lire régulièrement le bouton et réagir sans attente programmée.

## 7. Téléverser et tester le programme

1. Connecte l'Arduino Uno à l'ordinateur avec le câble USB de données.
2. Dans Arduino IDE, sélectionne **Arduino Uno** dans le menu des cartes et choisis le port série associé.
3. Clique sur **Vérifier** pour compiler le programme.
4. Clique sur **Téléverser** pour transférer le programme vers la carte.
5. Observe la LED en appuyant sur le bouton puis en le relâchant.

Le comportement attendu est le suivant :

| Situation | Résultat attendu |
| --- | --- |
| Bouton relâché | LED éteinte |
| Appui sur le bouton | LED allumée |
| Bouton maintenu | LED maintenue allumée |
| Relâchement | LED éteinte |

La LED intégrée à la carte Uno R3, repérée par la lettre L, est également commandée par D13. Elle constitue un indicateur supplémentaire pour vérifier le programme.

### Observer les données dans le moniteur série

Le moniteur série permet de voir ce que la carte lit, indépendamment de la LED. Ajoute `Serial.begin(9600);` dans `setup()`, puis `Serial.println(buttonState);` après la déclaration de `buttonState` dans `loop()`. Pour limiter le défilement pendant ce test seulement, ajoute `delay(100);` à la fin de `loop()`. Téléverse, ouvre le moniteur série à 9 600 bauds et compare l’état au repos et pendant l’appui. Retire le délai après le diagnostic.

Le programme suit un **état** (maintenu ou relâché), et non un événement unique d’appui.

### État, événement et rebond mécanique

Avec `INPUT_PULLUP`, le passage de HIGH à LOW indique un appui ; le passage inverse indique un relâchement. Maintenir le bouton ne doit pas compter comme plusieurs appuis.

```text
Temps →       repos      appui maintenu     repos
D2 HIGH       ─────┐                       ┌─────
D2 LOW             └───────────────────────┘
Événement          ↑                       ↑
                  appui                 relâchement
```

Un bouton mécanique peut produire plusieurs transitions rapides au moment du contact : c’est le rebond (*bounce*).

```text
Signal brut     HIGH ─────┐ ┌─┐ ┌─┐
                LOW       └─┘ └─┘ └────────────
Signal filtré   HIGH ─────────────────┐
                LOW                   └────────
                                      ↑ état stable
```

Pour détecter un appui unique, on attend que l’état lu reste stable pendant un court intervalle (par exemple 30 ms, à adapter au bouton), puis on compare l’état stable au précédent. L’exemple officiel [Debounce](https://docs.arduino.cc/built-in-examples/digital/Debounce/) utilise `millis()` pour éviter de bloquer la boucle. Le programme de base de ce chapitre reste volontairement simple : pour une LED qui suit le bouton, un filtrage n’est généralement pas nécessaire.

![État, événements et anti-rebond](images/08_etat_evenement_antirebond.png)

*Figure 02.08 — Les signaux électriques de D2 restent actifs à LOW. Les impulsions d’événement sont des indicateurs logiques, pas des tensions supplémentaires sur D2. Le filtre valide l’appui après stabilisation.*

## 8. Vérifications et dépannage

| Problème | Vérification |
| --- | --- |
| La LED reste toujours allumée | Vérifier que D2 n'est pas connecté en permanence à GND et que les fils utilisent deux groupes de bornes distincts du bouton. |
| La LED ne s'allume jamais | Vérifier le branchement sur D2, la masse commune, la polarité de la LED et sa résistance. |
| Le comportement est inversé | Vérifier l'utilisation de `INPUT_PULLUP` et de la condition `buttonState == LOW`. |
| L'état du bouton est instable au repos | Vérifier que `INPUT_PULLUP` est bien configuré et que les fils sont correctement insérés. |
| La LED intégrée fonctionne, mais pas la LED externe | Vérifier la connexion D13, la résistance, la polarité et les groupes de trous de la breadboard. |
| Le téléversement échoue | Vérifier le modèle de carte, le port série, le câble USB et les erreurs de compilation. |

## 9. À retenir

- Un bouton poussoir normalement ouvert établit une connexion pendant l'appui.
- `INPUT_PULLUP` stabilise l'état d'une entrée sans résistance externe de pull-up.
- Avec un bouton câblé entre l'entrée et GND, `LOW` signifie pressé et `HIGH` signifie relâché.
- `digitalRead()` lit une entrée, tandis que `digitalWrite()` commande une sortie.
- Une condition `if / else` permet de choisir une réaction en fonction d'une action de l'utilisateur.

Dans une expérience interactive, un bouton peut servir à déclencher une action, valider un choix ou contrôler un élément de jeu. La LED fournit un feedback physique immédiat.

> Pour aller plus loin : dans ce montage, la LED suit l'état du bouton. Si tu souhaites compter les appuis ou basculer une LED à chaque appui, il faudra détecter les changements d'état et traiter les rebonds mécaniques du bouton (*debounce*), afin qu'un seul appui ne soit pas interprété plusieurs fois.

### Documentation officielle Arduino

- [InputPullupSerial](https://docs.arduino.cc/built-in-examples/digital/InputPullupSerial/)
- [Digital Pins](https://docs.arduino.cc/learn/microcontrollers/digital-pins/)
- [digitalRead()](https://docs.arduino.cc/language-reference/en/functions/digital-io/digitalread/)
- [State Change Detection](https://docs.arduino.cc/built-in-examples/digital/StateChangeDetection/)
- [Debounce](https://docs.arduino.cc/built-in-examples/digital/Debounce/)

**Ressource :** *Arduino Push Button Tutorial for Beginners | Control LED with Arduino UNO* (vidéo fournie). Le code de base est reconstitué ; le diagnostic série et les exercices sont des compléments.

**Note de validation :** les sketches complets ont été vérifiés syntaxiquement avec un compilateur C++ et une API Arduino simulée. Cette vérification ne remplace pas une compilation pour Uno R3 avec le cœur Arduino AVR, ni un essai sur la carte.

## 10. Exercices de compréhension

### Exercice 1 — Prédire les états (2 min)

Avec le bouton relié entre D2 et GND et `INPUT_PULLUP`, note l’état électrique de D2 et l’état de la LED lorsque le bouton est relâché, puis pressé. Justifie l’inversion logique.

**Validation :** compare tes prédictions avec le moniteur série et la LED.

### Exercice 2 — Inverser le comportement (5 min)

Sans modifier le câblage, fais en sorte que la LED soit allumée au repos et éteinte pendant l’appui. Modifie la condition ou les deux commandes de sortie.

**Validation :** teste les deux états et explique quelle partie du code a changé.

### Exercice 3 — Choisir deux retours lumineux (5 à 10 min)

Ajoute une deuxième LED sur D12 avec sa propre résistance de 220 Ω ou 330 Ω et une connexion GND. Configure D12 comme sortie. Au repos, allume la première LED et éteins la seconde ; pendant l’appui, inverse les deux sorties.

**Validation :** une seule LED est allumée à la fois, et le comportement suit le bouton, sans délai ni mémorisation.
