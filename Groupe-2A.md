Le travail réalisé par le sous-groupe A consistait à monter les capteurs utilisés à deux cartes Arduino R4 Wifi et à les relier par MQTT à notre Rasberry Pi sur lequel fonctionnait notre jeu. Le résultat de ce travail a été deux systèmes Arduino différents, montés sur le Home Trainer : 
- Une première carte Arduino, fixé sur le dessus du guidon, auquel sont liés un capteur RFID et un gyroscope.
- Une seconde carte Arduino, fixé en dessous du guidon, relié à un oxymètre de pouls sur le manche droit du guidon, prélevant le rythme cardiaque et la concentration en oxygène du sang.

<img width="1480" height="660" alt="IMG_7693" src="https://github.com/user-attachments/assets/58c9c5f3-7b7c-4d52-a90f-afaaa083049f" />

## Aperçu

Le principe de notre montage est de créer un système d'authentification à l'aide du capteur RFID, pour ensuite envoyer nos données à notre Node-RED via MQTT. Ainsi, lors du démarrage de notre premier système comprenant le lecteur RFID, rien ne se passe. C'est lorsqu'une puce RFID est captée par le capteur que les données du gyroscope sont envoyées à Node-RED.
Ce système dispose également d'un callback MQTT, qui permet de se déconnecter. Lorsqu'un bouton est cliqué sur l'interface utilisateur, l'utilisateur se retrouve déconnecté, et notre système cesse d'envoyer les données du gyroscope à Node-RED. Il faut aller se reconnecter en utilisant une puce RFID pour retourner à l'état connecté, etc.
Ci-contre un schéma explicatif du fonctionnement de ce système : 

<img width="512" height="471" alt="schéma-montage" src="https://github.com/user-attachments/assets/17f3b200-b27d-47d8-a0ca-2c3e44553e3b" />

Pour offrir un contrôleur alternatif au gyroscope du guidon, nous avons également relié un joystick depuis l'application MicroBlue, qui permet de contrôler la direction que prend notre vélo sur le jeu. Comme la carte Arduino R4 Wifi dispose de la technologie Bluetooth, nous utilisons cette application pour nous connecter à ce système, ce qui nous permet de recevoir les données du gyroscope en Bluetooth, et de les envoyer par MQTT.

Pour notre second système, incluant l'oxymètre de pouls (SPO2), comme le capteur n'est pas monté sur le même système que le capteur RFID, les données sont envoyées en continu à Node-RED, qui s'occupe de les afficher sur l'interface uniquement lorsqu'un utilisateur est connecté. Les données envoyées sont le rythme cardiaque, la concentration en oxygène dans le sang et la température.

## Prérequis

Pour faire fonctionner le projet, nous utilisons le protocole MQTT couplé à Node-RED. Il s’agit d’un protocole d’échange de données simple d’utilisation qui permet à un client de communiquer directement à un serveur et de lui envoyer des données. Le serveur peut filtrer les messages reçus par topic, des sujets qui cloisonnent les données et séparant leur utilisation. Ce protocole est utilisé sur nos deux systèmes Arduino.

Ci-joint un [article clair](https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/) sur le fonctionnement de MQTT.

Dans notre cas, le client sera notre arduino et le serveur sera le serveur Node-RED hébergé sur le Raspberry Pi.

Node-RED est une application web légère permettant de créer facilement des flows. Basée sur le protocole MQTT, elle permet d’associer facilement des données d’entrées à des actions. Les flows ainsi créés sont basés sur des nœuds, que la communauté active de Node-RED a contribué à étendre, ce qui donne aujourd’hui une très grande variété d’utilisation à cette application.

L’installation de Node-RED se fait à partir de ce lien : [installation de Node-RED sur un Raspberry Pi](https://randomnerdtutorials.com/getting-started-node-red-raspberry-pi/)

Pour uploader notre code Arduino sur les cartes, nous utilisons l'[IDE Arduino](https://www.arduino.cc/en/software/) qui permet d'éditer du code, d'installer des librairies et d'uploader le code très facilement. L'installation de l'IDE se fait directement depuis la page du site. 
Les librairies que nous avons utilisées sont les suivantes : 

Système Arduino RFID : 

* arduino/arduinoMqttClient

* knolleary/PubSubClient

* arduino/ArduinoBLE

* mbed-syundo0730/I2Cdev

* electroniccats/MPU6050

* miguelbalboa/MFRC522

Système Arduino SPO2 : 

* arduino/arduinoMqttClient

* knolleary/PubSubClient

* dfrobot/DFRobot_BloodOxygen_S

Enfin, nous utilisons l'application mobile MicroBlue afin de nous connecter en bluetooth à notre carte Arduino, pour lui envoyer la position du joystick. L'application est gratuite et trouvable facilement sur l'Android Store.

## Composants

### Composants principaux 

Les premiers composants essentiels de notre système sont les deux cartes Arduino R4 Wifi, qui permettent d’alimenter, gérer et de communiquer avec le Raspberry Pi grâce à sa fonction wifi.

<img width="419" height="333" alt="arduino" src="https://github.com/user-attachments/assets/6845540b-e354-469c-8416-ffc449c108d3" />

Evidemment, nous avions également un Raspberry Pi qui hébergeait notre jeu et notre système Node-RED, sous la forme d'un serveur local.

<img width="256" height="256" alt="boitier-officiel-pour-raspberry-pi-4" src="https://github.com/user-attachments/assets/fbda5837-062b-4134-8d95-aa5b985517bf" />

### Capteurs

Le premier capteur que nous avons mis en place est le lecteur de puce [RFID-RC522](https://github.com/miguelbalboa/rfid). C’est un module RFID bon marché qui permet de lire et écrire des cartes ou badges 13,56 MHz. Il communique avec l’Arduino via SPI, consomme peu d’énergie et sert surtout pour des projets d’identification, contrôle d’accès ou détection sans contact. Dans notre cas, nous l’utiliserons à des fins d’identification.

<img width="512" height="346" alt="capteur-rfid" src="https://github.com/user-attachments/assets/82d02e07-6ff0-43fc-acfc-b3f0d631adc7" />

Nous avons ensuite le gyroscope [MPU6050](https://wiki.dfrobot.com/6_DOF_Sensor-MPU6050__SKU_SEN0142_). C’est un module combinant un accéléromètre 3 axes et un gyroscope 3 axes dans une seule puce. Il communique via I2C, mesure mouvements, inclinaisons et rotations, et est très utilisé pour des projets de stabilisation, robots, drones ou détection de gestes, grâce à sa petite taille et sa grande sensibilité. Il nous est d’ailleurs compliqué d’en tirer pour l’instant des résultats satisfaisants compte tenu de cette sensibilité.

<img width="400" height="400" alt="gyroscope" src="https://github.com/user-attachments/assets/614d4d2e-79e5-4cfe-9cbb-fc69835dec0f" />

Notre dernier capteur est l'oxymètre de pouls [MAX30102](https://www.dfrobot.com/product-2164.html). Il s'agit d'un capteur implémentant la technologie I2C, calculant la fréquence cardiaque et la concentration en oxygène dans le sang via un algorithme intégré, ce qui permet de récupérer très simplement ces informations. Sa facilité d'utilisation le rend le rend pratique pour des projets d’acquisition biomédicale, monitoring simple ou expérimentation pédagogique.
⚠️ Important : ce capteur n’est pas un dispositif médical, il est simplement utilisé dans de petits projets personnels ou scolaires, à notre instar.

<img width="400" height="400" alt="fermion-v20-pulse-oximeter-and-heart-rate-monitor-max30102-i2c-dfrobot-sen0344" src="https://github.com/user-attachments/assets/b3d88e15-ef53-450d-ae26-8894ea3d79c1" />

### Autres composants

* 2 grandes breadboards afin de faire tous les branchements entre capteurs et cartes Arduino.

<img width="409" height="367" alt="breadboard" src="https://github.com/user-attachments/assets/f70a9c6b-fa9e-4402-b5f4-8c5719d64cb7" />


* Un smartphone permettant d'installer l'application MicroBlue

## Circuits électriques

Circuit du système avec capteurs RFID et gyroscope : 

<img width="1000" height="800" alt="Circuit_1" src="https://github.com/user-attachments/assets/e0e35487-9b96-4b56-bf8c-6ae1b09dd3b4" />


Circuit du système avec capteur SPO2 : 
<img width="800" height="800" alt="Circuit_2" src="https://github.com/user-attachments/assets/1dfc1b73-e3a7-415b-9c4f-4714d93e0fb7" />


## Explications sur le code

Les codes sources de nos circuits se trouvent dans le dossier /arduino de ce dépôt Github. 

Pour les deux systèmes, le code consiste essentiellement à initialiser les capteurs et à envoyer les données via MQTT. Pour le système d'authentification, on vérifie que le capteur RFID reçoit une donnée : 

```c++
  if (!mqtt_client.connected()) {
    connectToMQTTBroker();
  }
  mqtt_client.loop();

  // A chaque loop on vérifie si une carte a été détectée
  if (!cardDetected) {
    String messageDeconnexion = "Aucun utilisateur connecté";
    mqtt_client.publish(mqtt_rfid_info, messageDeconnexion.c_str());

    while (!cardDetected) {
      // Si détection d'une nouvelle carte, l'id est publiée et cardDetected devient vraie
      if (mfrc522.PICC_IsNewCardPresent() && mfrc522.PICC_ReadCardSerial()) {
        cardDetected = true;
      }
    }
    mfrc522.PICC_DumpToSerial(&(mfrc522.uid));
    unsigned long uid = getID();
    if (uid != 0) {
      String uidUser = (String)uid;
      mqtt_client.publish(mqtt_rfid_info, uidUser.c_str());
    }
```

Lorsque c'est le cas, le booléen `cardDetected` devient true, ce qui permet d'accéder à la collecte des données du gyroscope et du joystick : 

```c++
// ── Gyroscope toutes les 100ms ─────────────────────────────
    if (now - lastPublishTime >= 100) {
      lastPublishTime = now;

      int16_t ax, ay, az, gx, gy, gz;
      mpu.getMotion6(&ax, &ay, &az, &gx, &gy, &gz);

      float dt = (now - lastGyroTime) / 1000.0;
      lastGyroTime = now;

      // Soustrait l'offset de calibration
      float gxDeg = (gx - gyroOffsetX) / 131.0;
      float gyDeg = (gy - gyroOffsetY) / 131.0;
      float gzDeg = (gz - gyroOffsetZ) / 131.0;

      angleX += gxDeg * dt;
      angleY += gyDeg * dt;
      angleZ += gzDeg * dt;

      // Angle guidon : X centré sur 0 au démarrage → -30 à +30
      float angleGuidon = constrain(angleX, -30, 30);

      Serial.print("X: ");
      Serial.print(angleX, 1);
      Serial.print("° | Y: ");
      Serial.print(angleY, 1);
      Serial.print("° | Z: ");
      Serial.print(angleZ, 1);
      Serial.print("° | Guidon: ");
      Serial.print(angleGuidon, 1);
      Serial.println("°");

      mqtt_client.publish(mqtt_gyroscope, String(angleGuidon, 1).c_str());
    }

    // listen for BLE peripherals to connect:
    BLEDevice central = BLE.central();
    // if a central is connected to peripheral:
    if (central) {
      Serial.print("Connected to central: ");
      // print the central's MAC address:
      Serial.println(central.address());
      // while the central is still connected to peripheral:
      if (central.connected()) {
        // Get BLE message
        BLEMessage msg = getBLEMessage();

        // AC TODO : Your control logic below (c.f. technical documentation for Microblue)
        if (msg.id == "t0") {
          if (msg.value == "onboard") {
            example = 1;
          } else if (msg.value == "rgbtoggle") {
            example = 2;
          } else if (msg.value == "rgbpwm") {
            example = 3;
          } else if (msg.value == "drive") {
            example = 4;
          }
        }
        if (example == 1) {
          // onboard_led(msg.id, msg.value);
        } else if (example == 2) {
          // rgb_toggle(msg.id, msg.value);
        } else if (example == 3) {
          // rgb_pwm(msg.id, msg.value);
        } else if (example == 4) {
          // joystick(msg.id, msg.value);
        }
      }
    }
```

Si un callback est reçu par le programme, le booléen redevient faux, ce qui réinitialise notre loop : 
```c++
// Callback via Node-RED, comme la seule utilisation du callback est pour la carte RFID, l'utilisateur est déconnecté dès
// qu'un signal est détecté
void mqttCallback(char *topic, byte *payload, unsigned int length) {
  Serial.println("Déconnexion en cours");
  String messageDeconnexion = "Aucun utilisateur connecté";
  mqtt_client.publish(mqtt_rfid_info, messageDeconnexion.c_str());
  cardDetected = false;
}
```