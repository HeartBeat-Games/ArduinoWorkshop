# Chapitre 04 — Arduino × Unity : connecter le physique et le numérique

**Prérequis :** Chapitres 01 à 03 : entrées, sorties, câblage et conditions ; notions de base de l’éditeur Unity.  
**Dans la progression :** Assembler les acquis et ajouter une entrée analogique ainsi qu’une liaison série bidirectionnelle.

## Objectifs pédagogiques

Créer une communication bidirectionnelle entre une carte Arduino et une scène Unity. À la fin de ce chapitre, tu pourras :

- Contrôler la rotation d'un objet 3D avec un potentiomètre physique.
- Allumer et éteindre une LED physique à partir de deux boutons dans Unity.
- Envoyer et recevoir des données par une liaison série USB.
- Convertir la valeur d'un capteur en un paramètre utilisable dans Unity (mapping).

## 1. Comprendre la communication entre Arduino et Unity

Une carte Arduino contient un microcontrôleur capable de lire des capteurs et de commander des composants électroniques. Unity permet de créer des expériences interactives numériques. En reliant les deux par USB, on peut utiliser des objets physiques pour agir sur une scène virtuelle, mais aussi faire réagir des composants électroniques à des événements numériques.

```text
Potentiomètre → Arduino → USB → Unity → Rotation du cube
LED           ← Arduino ← USB ← Unity ← Boutons ON/OFF
```

Le potentiomètre est une **entrée analogique** (*analog input*) : sa position est convertie en une valeur numérique comprise entre 0 et 1023 sur un Arduino Uno R3 ou Nano classique.

La LED est une **sortie numérique** (*digital output*) : elle est allumée ou éteinte selon l'état de la broche qui la commande.

La communication série permet aux deux programmes d'échanger des données. Dans cet exercice, ils utilisent tous les deux un débit de **9 600 bauds**. Le protocole est volontairement simple : Arduino envoie une mesure par ligne, et Unity envoie un caractère `1` ou `0` pour commander la LED. Unity renvoie aussi régulièrement l’état demandé : ce message périodique maintient la liaison active. Sans nouvelle commande pendant 1,5 seconde, Arduino éteint la LED automatiquement. Une fin de ligne délimite chaque mesure ; plusieurs mesures peuvent arriver ensemble ou en plusieurs fragments.

![Figure 04.01 — Architecture de la communication bidirectionnelle Arduino–Unity](images/01_architecture.png)

## 2. Matériel et logiciels

| Matériel | Quantité | Fonction |
| --- | ---: | --- |
| Arduino Uno R3 ou Nano classique | 1 | Lire et commander les composants |
| Potentiomètre rotatif | 1 | Contrôler une valeur analogique |
| LED | 1 | Produire un retour lumineux |
| Résistance en série avec la LED | 1 | Limiter le courant |
| Breadboard | 1 | Réaliser le montage sans soudure |
| Câbles Dupont | Selon le montage | Relier les composants |
| Câble USB de données | 1 | Programmer la carte et communiquer |

Pour ce montage pédagogique, on peut utiliser un potentiomètre de 10 kΩ et une résistance de 220 Ω ou 330 Ω avec une LED ordinaire.

**Logiciels :** Arduino IDE, Unity Hub, Unity (projet Universal 3D), Visual Studio ou un éditeur C# compatible.

Les instructions Unity ci-dessous correspondent à une configuration Windows. Le nom du port et la compatibilité de l'API série peuvent varier selon le système et la version de Unity.

## 3. Réaliser le montage électronique

Débranche la carte Arduino pendant le câblage.

### Potentiomètre

**Nouvelle notion :** l’entrée analogique représente une tension variable, contrairement à l’entrée numérique du bouton. Sur l’Uno R3, le convertisseur analogique-numérique par défaut utilise 10 bits, soit 1 024 valeurs possibles de 0 à 1023.

![Figure 04.03 — Comparaison entre une entrée analogique et une entrée numérique](images/03_analogique_numerique.png)

Un potentiomètre rotatif possède trois connexions : deux extrémités reliées à l'alimentation et à la masse, et un curseur dont la tension varie lorsque l'on tourne le bouton.

| Patte du potentiomètre | Broche Arduino |
| --- | --- |
| Une extrémité | GND |
| Patte centrale (curseur) | A1 |
| Autre extrémité | 5V |

```text
5V ─────┐
        │
   Potentiomètre ── curseur ── A1
        │
GND ────┘
```

![Figure 04.02 — Potentiomètre : bornes et curseur](images/02_potentiometre.png)

### LED

Réutilise le circuit du chapitre 01 sans changer de broche : la LED principale reste sur D13.

La LED possède une polarité : l'anode (+) est généralement la patte longue, la cathode (−) la patte courte. Elle doit être associée à une résistance de limitation du courant.

| Connexion | Broche Arduino |
| --- | --- |
| Anode (+), via une résistance | D13 |
| Cathode (−) | GND |

```text
D13 ── Résistance ── Anode LED ── Cathode LED ── GND
```

Laisse D0 (RX) et D1 (TX) libres pour la liaison série. Si tu conserves le bouton D2, la seconde LED D12 ou le buzzer D8 des chapitres précédents, ils ne sont pas utilisés par ce programme : débranche-les pour ce test, carte hors tension. Les deux composants partagent la masse de l'Arduino. Vérifie le montage avant de reconnecter le câble USB. Ce câblage est prévu pour les cartes classiques à logique 5 V.

![Figure 04.04 — Schéma de connexion : potentiomètre sur A1 et LED sur D13](images/04_montage_potentiometre_led.png)

## 4. Programmer Arduino

Ouvre Arduino IDE et crée un nouveau sketch. Le programme lit le potentiomètre, transmet une mesure toutes les 50 ms et traite les commandes reçues sans utiliser `delay()`.

Cette version utilise `millis()` pour cadencer les envois, et vérifie que le tampon d’émission a suffisamment de place. Elle ajoute un délai de surveillance (*timeout*) : si Unity cesse d’envoyer des commandes valides, la LED revient à l’état éteint.

```cpp
const int potPin = A1;
const int ledPin = 13;
const unsigned long sendInterval = 50; // ms
const unsigned long commandTimeout = 1500; // ms
unsigned long lastSend = 0;
unsigned long lastCommand = 0;
bool commandActive = false;

void setup() {
    Serial.begin(9600);
    pinMode(potPin, INPUT);
    pinMode(ledPin, OUTPUT);
    digitalWrite(ledPin, LOW);
}

void loop() {
    // Traiter au plus 32 octets par tour de boucle.
    for (int i = 0; i < 32 && Serial.available() > 0; i++) {
        int cmd = Serial.read();
        if (cmd == '1' || cmd == '0') {
            digitalWrite(ledPin, cmd == '1' ? HIGH : LOW);
            lastCommand = millis();
            commandActive = true;
        }
    }

    unsigned long now = millis();

    // Sans commande valide récente, éteindre la LED.
    if (commandActive && now - lastCommand >= commandTimeout) {
        digitalWrite(ledPin, LOW);
        commandActive = false;
    }

    // Envoyer environ 20 mesures par seconde, sans delay().
    if (now - lastSend >= sendInterval) {
        lastSend = now;
        // 1023 + CR + LF = 6 octets au maximum.
        if (Serial.availableForWrite() >= 6) {
            Serial.println(analogRead(potPin));
        }
    }
}
```

### Comprendre le programme

`setup()` configure la liaison et les broches ; `loop()` répète la lecture et les envois. Comme dans les chapitres précédents, les sorties sont commandées avec `digitalWrite()`.

| Instruction | Fonction |
| --- | --- |
| `Serial.begin(9600)` | Initialise la liaison série |
| `analogRead(potPin)` | Lit le potentiomètre, de 0 à 1023 |
| `Serial.println(analogRead(potPin))` | Envoie la valeur en texte avec une fin de ligne |
| `Serial.available()` | Nombre d’octets disponibles en réception |
| `Serial.read()` | Lit un octet reçu, interprété ici comme un caractère |
| `Serial.availableForWrite()` | Place libre dans le tampon d’émission |
| `millis()` | Temps écoulé depuis le démarrage, en millisecondes |
| `now - lastCommand >= commandTimeout` | Détecte une absence de commandes valides depuis 1 500 ms |
| `now - lastSend >= sendInterval` | Vérifie si 50 ms se sont écoulées |

Le test de temps utilise des entiers non signés, afin que le calcul reste correct lors du débordement de `millis()` pour cet intervalle court. Les commandes `'1'` et `'0'` sont des caractères textuels, pas les octets numériques bruts 1 et 0. Les autres caractères, par exemple une fin de ligne du moniteur, sont ignorés.

### Le format des messages et le débit

| Instruction | Octets transmis |
| --- | --- |
| `Serial.print(512)` | Caractères `5`, `1`, `2` |
| `Serial.println(512)` | Caractères `5`, `1`, `2`, `\r`, `\n` |
| `Serial.write(1)` | Octet de valeur 1 |
| `Serial.write('1')` | Caractère ASCII `1` (octet de valeur 49) |

![Figure 04.06 — Format des messages série et codes ASCII](images/06_messages_serie.png)

Avec le réglage série 8N1 par défaut, chaque octet occupe 10 bits sur la liaison : 9 600 bauds permettent théoriquement 960 octets/s dans chaque sens. À 20 mesures/s de six octets maximum, Arduino utilise environ 120 octets/s, soit 12,5 % du débit théorique d’émission. La vérification `availableForWrite()` évite d’attendre de la place dans le tampon d’émission ; si le tampon est plein, une mesure est simplement ignorée.

### Tester la communication dans Arduino IDE

1. Sélectionne la carte et son port dans Arduino IDE, puis téléverse le programme.
2. Ouvre le moniteur série à 9 600 bauds.
3. Tourne le potentiomètre : les valeurs doivent varier entre environ 0 et 1023.
4. Envoie `1` : la LED s’allume, puis s’éteint automatiquement après environ 1,5 s si aucune autre commande valide n’arrive. Envoie `1` puis `0` rapidement pour vérifier l’arrêt immédiat. Ce comportement est volontaire : le moniteur série n’envoie pas encore les commandes périodiques de Unity.
5. Note le port de la carte (par exemple `COM3`) et **ferme le moniteur série** avant d’ouvrir Unity.

![Figure 04.05 — Moniteur série à 9 600 bauds — reconstitution pédagogique](images/05_moniteur_serie.png)

Ne passe à Unity que lorsque ces deux tests fonctionnent.

## 5. Préparer Unity

1. Crée un projet **Universal 3D** dans Unity Hub, pour un usage dans l’éditeur sur Windows. Le rendu URP n’est pas nécessaire à la liaison série, mais correspond au tutoriel.
2. Ajoute un cube à la scène : `GameObject > 3D Object > Cube`.
3. Dans la fenêtre Project, crée un script C# appelé `ArduinoConnector`.
4. Ouvre le script dans ton éditeur de code.

### Configurer la compatibilité .NET

Pour accéder à la classe `SerialPort`, utilise l'espace de noms `System.IO.Ports`.

Dans la configuration de Unity utilisée ici, il faut sélectionner le profil `.NET Framework` :

`Edit > Project Settings > Player > Other Settings > API Compatibility Level > .NET Framework`

Ce réglage dépend de la version de Unity et de la plateforme ciblée. Le cours vise l’éditeur Unity sur Windows ; ne suppose pas que `System.IO.Ports` sera disponible sur toutes les plateformes de compilation, notamment WebGL.

![Figure 04.07 — Réglage de la compatibilité .NET — reconstitution pédagogique](images/07_configuration_unity_dotnet.png)

## 6. Programmer la connexion série dans Unity

Le tutoriel lit une ligne à chaque image avec `ReadLine()`. Si aucune ligne n'est prête, Unity peut attendre ; une valeur invalide peut également provoquer une erreur avec `int.Parse()`. La version ci-dessous conserve le comportement du tutoriel, mais lit uniquement les caractères déjà reçus, rassemble les lignes complètes et valide chaque mesure.

Remplace le contenu de `ArduinoConnector.cs` par ce script. Le port sera modifiable dans l'Inspector, sans changer le code.

```csharp
using System;
using System.IO.Ports;
using UnityEngine;

public class ArduinoConnector : MonoBehaviour
{
    [SerializeField] private string portName = "COM3";
    [SerializeField] private int baudRate = 9600;
    [SerializeField] private float maxAngle = 360f;

    private SerialPort serial;
    private string buffer = "";
    private bool ready;
    private bool ledRequested;
    private float lastMeasure;
    private float nextSend;
    private const float heartbeatInterval = 0.25f;
    private const float receiveTimeout = 1.5f;
    private const float startupTimeout = 5f;

    void OnEnable()
    {
        buffer = "";
        ready = false;
        ledRequested = false;
        lastMeasure = Time.realtimeSinceStartup;
        nextSend = lastMeasure;
        try
        {
            serial = new SerialPort(portName, baudRate);
            serial.WriteTimeout = 100;
            serial.Open();
        }
        catch (Exception e)
        {
            ConnectionError(e);
        }
    }

    void Update()
    {
        if (serial == null) return;

        try
        {
            if (!serial.IsOpen)
                throw new InvalidOperationException("Port série fermé.");
            // Lire les caractères disponibles, sans attendre une ligne.
            buffer += serial.ReadExisting();

            // Une ligne peut arriver en plusieurs fragments.
            int end;
            while ((end = buffer.IndexOf('\n')) >= 0)
            {
                string line = buffer.Substring(0, end).Trim();
                buffer = buffer.Substring(end + 1);

                // Ignorer les lignes invalides ou hors plage.
                if (int.TryParse(line, out int value) &&
                    value >= 0 && value <= 1023)
                {
                    ready = true;
                    lastMeasure = Time.realtimeSinceStartup;
                    float angle = value / 1023f * maxAngle;
                    transform.rotation = Quaternion.Euler(0, angle, 0);
                }
            }

            // Protection si des données sans fin de ligne arrivent.
            if (buffer.Length > 256)
                throw new FormatException("Trame série trop longue.");

            float now = Time.realtimeSinceStartup;
            // Si la carte ne répond plus, arrêter les envois.
            float limit = ready ? receiveTimeout : startupTimeout;
            if (now - lastMeasure >= limit)
                throw new TimeoutException("Aucune mesure Arduino récente.");

            // Renvoyer l'état de la LED toutes les 250 ms.
            if (ready && now >= nextSend)
            {
                Send(ledRequested ? "1" : "0");
                nextSend = now + heartbeatInterval;
            }
        }
        catch (Exception e)
        {
            ConnectionError(e);
        }
    }

    public void turnOn()
    {
        if (!ready) return;
        ledRequested = true;
        Send("1");
    }

    public void turnOff()
    {
        ledRequested = false;
        Send("0");
    }

    private void Send(string command)
    {
        // Attendre la première mesure valide après l'ouverture du port.
        if (!ready || serial == null || !serial.IsOpen) return;
        try
        {
            serial.Write(command);
        }
        catch (Exception e)
        {
            ConnectionError(e);
        }
    }

    private void ConnectionError(Exception e)
    {
        Debug.LogError("Connexion Arduino : " + e.Message);
        ClosePort();
    }

    private void ClosePort()
    {
        ready = false;
        ledRequested = false;
        if (serial == null) return;
        try { serial.Dispose(); }
        catch (Exception e) { Debug.LogWarning(e.Message); }
        serial = null;
        buffer = "";
    }

    void OnDisable()
    {
        // Demander l’arrêt avant de libérer le port.
        turnOff();
        ClosePort();
    }
}
```

### Comprendre le script

| Instruction | Fonction |
| --- | --- |
| `[SerializeField]` | Rend un champ privé modifiable dans l'Inspector |
| `OnEnable()` | Ouvre la liaison lorsque le composant est activé |
| `Update()` | Traite les données disponibles à chaque image |
| `ReadExisting()` | Lit le texte déjà disponible, sans attendre une fin de ligne |
| `buffer` | Garde les fragments de ligne entre deux images |
| `IndexOf('\n')` | Repère la prochaine fin de ligne |
| `int.TryParse()` | Vérifie si une ligne peut être convertie en entier |
| `Quaternion.Euler()` | Définit l’orientation du cube |
| `serial.Write()` | Envoie un caractère de commande |
| `Time.realtimeSinceStartup` | Horloge indépendante de Time.timeScale |
| `heartbeatInterval` | Renvoie l’état demandé toutes les 250 ms |
| `receiveTimeout` | Interrompt la liaison si les mesures cessent pendant 1,5 s |
| `OnDisable()` et `Dispose()` | Libèrent la connexion lors de la désactivation |

Le caractère `\n` indique une fin de ligne. `Trim()` retire notamment le retour chariot `\r` ajouté par `Serial.println()`. La lecture n'attend pas une ligne complète, contrairement à `ReadLine()` ; l'ouverture, l'écriture et la fermeture du port peuvent néanmoins prendre du temps. Cette version est adaptée à un prototype de cours, pas à une liaison industrielle ni à une reconnexion automatique.

### Surveillance de la communication

Après la première mesure valide, Unity répète la commande `1` ou `0` toutes les 250 ms. Arduino actualise son compteur à chaque commande valide. Si aucun message n’arrive pendant 1,5 s, la LED s’éteint. Unity ferme aussi le port après 1,5 s sans mesure valide (5 s au démarrage pour laisser la carte s’initialiser). La désactivation du script tente d’envoyer `0` avant la fermeture du port. Ce dernier envoi n’est pas garanti : le délai de surveillance côté Arduino reste la protection principale.

![Figure 04.11 — Chronogramme : commandes périodiques et arrêt automatique après 1,5 s](images/11_surveillance_timeout.png)

Ces mécanismes ne constituent pas une sécurité certifiée : ne pilote pas de moteurs ou d’actionneurs dangereux avec ce seul dispositif. Un arrêt matériel indépendant peut être nécessaire.

### Configurer le cube

1. Ajoute `ArduinoConnector` au cube.
2. Dans l'Inspector, renseigne **Port Name** avec le port identifié dans Arduino IDE ; laisse **Baud Rate** à 9600 et **Max Angle** à 360.
3. Vérifie que le moniteur série est fermé et lance Play.
4. Attends que les premières mesures arrivent : l'ouverture du port peut réinitialiser une carte Uno R3.

Le script agit sur `transform.rotation`, donc sur le cube auquel il est attaché.

![Figure 04.08 — Configuration du composant ArduinoConnector — reconstitution pédagogique](images/08_inspector_arduino_connector.png)

## 7. Le mapping : transformer une donnée en interaction

Le potentiomètre fournit une valeur de 0 à 1023. Unity utilise des angles exprimés en degrés. Il faut donc convertir cette plage de valeurs en une rotation de 0 à 360° autour de l'axe Y.

```text
Valeur normalisée = Valeur Arduino / 1023
Angle = Valeur normalisée × 360
```

| Valeur Arduino | Angle approximatif |
| ---: | ---: |
| 0 | 0° |
| 256 | 90° |
| 512 | 180° |
| 768 | 270° |
| 1023 | 360° |

Dans le script, `1023f` et `360f` sont des nombres flottants : ils évitent de tronquer la division à un entier. Le champ `maxAngle` permet de changer la plage de rotation depuis l’Inspector.

La valeur du capteur détermine directement l'orientation du cube : il ne s'agit pas d'une vitesse de rotation. Les orientations 0° et 360° sont identiques.

![Figure 04.09 — Mapping de la mesure analogique vers la rotation du cube](images/09_mapping_rotation.png)

Lance le mode Play et tourne le potentiomètre. Le cube doit suivre sa position.

## 8. Contrôler la LED depuis Unity

Le script possède deux fonctions publiques : `turnOn()` et `turnOff()`. Elles transmettent respectivement les caractères `1` et `0` à Arduino, et mémorisent l’état à renouveler périodiquement.

### Créer l'interface

1. Dans la scène, crée deux boutons UI dans un Canvas.
2. Nomme les boutons `ON` et `OFF` et modifie leur texte pour les identifier.
3. Sélectionne le bouton ON dans la Hierarchy.
4. Dans l'Inspector, repère le composant Button et sa section `On Click()`.
5. Clique sur `+` pour ajouter un événement.
6. Fais glisser le cube (qui possède le script `ArduinoConnector`) dans le champ objet de l'événement.
7. Sélectionne la fonction `ArduinoConnector > turnOn()`.
8. Recommence pour le bouton OFF en sélectionnant `ArduinoConnector > turnOff()`.

![Figure 04.10 — Événements On Click des boutons ON et OFF — reconstitution pédagogique](images/10_boutons_unity_on_off.png)

### Tester le système complet

Lance le mode Play et attends une première mesure valide. Tourne le potentiomètre pour orienter le cube, puis clique sur ON et OFF pour allumer et éteindre la LED physique.

| Sens de communication | Donnée | Résultat |
| --- | --- | --- |
| Arduino → Unity | Nombre de 0 à 1023, suivi d'une fin de ligne | Rotation du cube |
| Unity → Arduino | Caractère `1` | LED allumée |
| Unity → Arduino | Caractère `0` | LED éteinte |
| Unity → Arduino | Répétition de `1` ou `0` toutes les 250 ms | Maintien de l’état demandé |
| Absence de commande valide pendant 1,5 s | Timeout côté Arduino | LED éteinte |

Tu as maintenant créé un système interactif bidirectionnel : une action physique influence le monde numérique, et une action numérique déclenche une réaction physique.

## 9. Vérifications et dépannage

| Problème | Vérification |
| --- | --- |
| Arduino n'apparaît pas | Vérifier le câble USB de données, la carte sélectionnée et le port |
| Unity ne peut pas ouvrir le port | Vérifier le nom du port et fermer le moniteur série Arduino |
| `System.IO.Ports` n'est pas reconnu | Vérifier le profil de compatibilité et la plateforme Unity |
| Le cube ne tourne pas | Tester les valeurs dans le moniteur série et vérifier que le script est attaché au cube |
| La LED ne s'allume pas | Vérifier la polarité, la résistance, D13, GND et les événements des boutons |
| Aucune mesure ou trame série invalide | Vérifier le débit, tester le sketch dans Arduino IDE, puis fermer le moniteur et relancer Play |
| Le port se déconnecte | Consulter la Console, arrêter Play, rebrancher la carte, vérifier son port et relancer Play |
| La LED s’éteint seule | Vérifier les messages périodiques, les mesures reçues et l’absence de pause prolongée du programme |

## 10. À retenir

- Une entrée analogique fournit une mesure numérique d’une tension variable.
- Un protocole série définit le sens, le format et la signification des messages.
- Le débit doit être identique sur les deux programmes ; le port doit être libre.
- `millis()` permet de cadencer les mesures sans suspendre la boucle Arduino.
- Le mapping transforme la mesure brute en un paramètre utilisable dans Unity.
- La LED constitue un feedback physique déclenché depuis le monde numérique.
- Un message périodique et un délai de surveillance permettent de revenir à l’état éteint en cas d’arrêt de la communication.

Pour le JAM, ce même principe permet de transformer un capteur en contrôleur d’objet, d’animation ou de jeu, et de déclencher un retour physique depuis un événement numérique.

Références techniques : [Microsoft — SerialPort.ReadExisting()](https://learn.microsoft.com/en-us/dotnet/api/system.io.ports.serialport.readexisting?view=netframework-4.8) ; [Unity — profils de compatibilité .NET](https://docs.unity3d.com/Manual/dotnetProfileSupport.html).

### Documentation officielle Arduino

- [AnalogReadSerial](https://docs.arduino.cc/built-in-examples/basics/AnalogReadSerial/)
- [analogRead()](https://docs.arduino.cc/language-reference/en/functions/analog-io/analogread/)
- [Blink Without Delay](https://docs.arduino.cc/built-in-examples/digital/BlinkWithoutDelay/)
- [millis()](https://docs.arduino.cc/language-reference/en/functions/time/millis/)
- [Serial.begin()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/begin/)
- [Serial.read()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/read/)
- [Serial.println()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/println/)
- [Serial.write()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/write/)
- [Serial.availableForWrite()](https://docs.arduino.cc/language-reference/en/functions/communication/serial/availableForWrite/)
- [Uno R3 — brochage](https://docs.arduino.cc/hardware/uno-rev3/)

**Ressource :** *How to Connect Arduino to Unity – Step-by-Step Tutorial* (vidéo fournie). Montage, protocole, mapping et interface issus du tutoriel ; les deux programmes ont été adaptés pour cadencer les mesures, gérer les lignes fragmentées et limiter les erreurs.

**Note de validation :** les sketches complets ont été vérifiés syntaxiquement avec un compilateur C++ et une API Arduino simulée. Cette vérification ne remplace pas une compilation pour Uno R3 avec le cœur Arduino AVR, ni un essai sur la carte. Le délai de surveillance a également été simulé côté Arduino ; le script C# reste à compiler et tester dans Unity sur le poste du cours.

## 11. Exercices de compréhension

### Exercice 1 — Comprendre le protocole (3 min)

Indique ce qui circule dans chacun des deux sens : Arduino → Unity, puis Unity → Arduino. Explique à quoi servent la fin de ligne, le débit commun et la fermeture du moniteur série avant Play.

**Validation :** identifie le message qui correspond à une mesure et les deux commandes de la LED. Vérifie les trois messages avec le moniteur série avant de le fermer. Explique aussi pourquoi la LED s’éteint seule si tu envoies un seul `1`.

### Exercice 2 — Modifier le mapping (5 min)

Dans l'Inspector, règle `Max Angle` sur 180. Prédiction : quel angle correspond à une mesure proche de 512 ? Tourne le potentiomètre à mi-course et compare.

**Validation :** le cube parcourt environ un demi-tour sur la course complète ; à mi-course, son orientation est proche de 90°. Tu peux expliquer le calcul.

### Exercice 3 — Faire réagir le monde physique (5 à 10 min)

Configure les deux boutons Unity. Inverse leurs fonctions dans les événements `On Click()` : ON appelle temporairement `turnOff()` et OFF appelle `turnOn()`. Teste, explique la différence entre le texte du bouton et la commande envoyée, puis rétablis le comportement initial.

**Validation :** les deux boutons pilotent réellement la LED sur D13 et le cube continue à suivre le potentiomètre. En quittant Play avec la LED allumée, vérifie qu’elle s’éteint et que le port est libéré. Relance Play, allume la LED, puis mets l’éditeur en pause plus de 1,5 s sans débrancher l’Arduino : la LED doit s’éteindre faute de commandes. Arrête Play après ce test.
