# 🚴‍♂️ HomeTrainer

![Aperçu du prototype](./images/preview.jpg)

> **Description courte :**  
> Le **HomeTrainer** est un système interactif qui utilise un vélo connecté pour contrôler un jeu vidéo en temps réel, où l’utilisateur doit pédaler et éviter des obstacles.

---

## 📌 Project Overview

### 🔍 Description globale

Le projet **HomeTrainer** transforme un vélo classique en contrôleur de jeu interactif.  
Les données générées par le pédalage (vitesse, cadence, etc.) sont récupérées par un microcontrôleur puis envoyées à une interface de jeu.

L’utilisateur avance dans le jeu en pédalant et doit éviter des obstacles en temps réel, ce qui rend l’expérience immersive et ludique.

---

### 🧩 Architecture du système

<img width="720" height="480" alt="global" src="https://github.com/user-attachments/assets/717b8d92-4fba-4237-a58c-bede7899a8d7" />

Vélo → Capteurs → Microcontrôleur → MQTT → Node-RED

---

## ⚙️ Prérequis

Il est nécessaire d'avoir :

- [Node-RED](https://nodered.org/docs/getting-started/)
- [MQTT Broker (Mosquitto)](https://mosquitto.org/download/)
- [Arduino IDE](https://www.arduino.cc/en/software)
- [Git](https://git-scm.com/)

---

## 🧰 Les composant nécessaires

### 🔌 Capteurs et modules

- Capteur de vitesse (ex : capteur effet Hall ou encodeur)
- [Optionnel] Capteur de rotation (cadence)
- Microcontrôleur (Arduino / ESP32)
- Module Wi-Fi (si Arduino)

---

### 🧱 Composants électroniques

- Résistances (ex : 220Ω, 10kΩ)
- Boutons poussoirs (contrôles supplémentaires)
- LEDs (feedback visuel)
- Breadboard
- Fils de connexion

---

## 🔧 Fonctionnement du système

### ⚡ Logique générale

1. Le cycliste pédale → le capteur détecte la rotation  
2. Le microcontrôleur calcule la vitesse/cadence  
3. Les données sont envoyées via MQTT  
4. Node-RED récupère et traite les données  
5. Le jeu adapte la vitesse et les obstacles en fonction des données  

---

### 🔌 Schéma électrique

![Schéma électrique](./images/circuit.png)

📍 Réalisé avec :
- https://wokwi.com/
- https://app.cirkitdesigner.com/project

---

## 🔄 Node-RED Flow


<img width="600" height="550" alt="nodered" src="https://github.com/user-attachments/assets/6934eb00-7e27-4e93-89fc-4a74416f8b0f" />

Le flow agit comme une passerelle de données entre les capteurs et les interfaces :

* **Authentification (`login`)** : Gère les droits d'accès au système.
* **Contrôle du jeu (`angle` & `speed`)** : Traduit les mouvements du vélo (inclinaison et pédalage) en commandes temps réel via **WebSockets**.
* **Monitoring Santé (`bpm`, `spO2`, `temperature`)** : Centralise les données biométriques reçues en **MQTT** pour l'affichage sur le Dashboard.

---

## 💻 Explications sur le code

### 🔑 Parties importantes

- **Acquisition des données (vélo) :**  
  La vitesse est récupérée depuis le vélo via BFREE et est envoyée sur un canal MQTTcau format JSON
<img width="960" height="319" alt="speed" src="https://github.com/user-attachments/assets/2d28090e-82de-4302-9053-b175eb221784" />

- **Acquisition des données (capteurs) :**  
  L'authentification RFID, la vitesse, le rythme cardiaque, La concentration d'oxygène dans le sang (Sp02) et la température sont récupérées via les capteurs sur la carte Arduino et ensuite envoyées à Node-RED

- **Envoi MQTT :**  
  Les différentes données sont ensuite envoyées à Node-RED en MQTT ou en websocket

- **Traitement côté Node-RED :** Conversion des données en valeurs exploitables pour le jeu.

<img width="777" height="491" alt="users" src="https://github.com/user-attachments/assets/09af0051-a523-43ae-8db2-35abed07bbf9" />
  
  
  La connexion fonctionne sous forme de whitelist : les identifiants valides sont stockés dans un tableau. Lorsque l'on authentifie son badge, on vérifie s'il est contenu dans ce tableau. Si c'est le cas, on transmet l'autorisation d'utilisation du HomeTrainer à tous les sites web.

- **Intégration dans le jeu :**  
  La vitesse du joueur dans le [jeu](https://github.com/AlexDesout/homeTrainerGame) dépend directement de la vitesse de pédalage

- **Intégration dans le dashboard :**  
  La vitesse, le rythme cardiaque, la Sp02 et la température sont envoyées à [l'interface du dashboard](https://github.com/AlexDesout/homeTrainerDashboard) via Websocket

À noter que l'envoi de données depuis Node-RED sur les différents sites fonctionne de la même manière :

<img width="633" height="27" alt="wsLogin" src="https://github.com/user-attachments/assets/7233a52b-e5c9-4212-9d99-a5c4506c74fc" />

**Étape 1 :** La référence à la WebSocket est créée.

<img width="556" height="76" alt="wsOpen" src="https://github.com/user-attachments/assets/223db2b8-6830-42d1-9102-7ad6de3ec5c2" />

**Étape 2 :** Ce qu'il se passe lorsque la connexion entre Node-RED et le site se fait.

<img width="617" height="69" alt="wsMessage" src="https://github.com/user-attachments/assets/4512015b-2011-4bb0-90ce-f4dac10df808" />

**Étape 3 :** Ce qu'il se passe lors de la réception de données via la WebSocket. C'est ici que se situe tout le traitement des données sur le ,site web

---

## 📸 Résultats

![Gameplay](./images/result1.jpg)
![Setup](./images/result2.jpg)

---

## 🚀 Améliorations possibles

- Ajouter un système de résistance dynamique sur le vélo  
- Intégrer un mode multijoueur  
- Ajouter des capteurs (fréquence cardiaque, puissance)  
- Améliorer les graphismes du jeu  
- Ajouter un système de score et progression  

---

## 📁 Ressources utiles

- https://wokwi.com/  
- https://app.cirkitdesigner.com/project  
- https://nodered.org/  
- https://mqtt.org/  