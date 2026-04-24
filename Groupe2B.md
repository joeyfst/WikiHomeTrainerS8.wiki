# 🚴‍♂️ Groupe2B

## Description globale

Le travail réalisé par le sous-groupe B consistait à récupérer et exploiter les données émises par le vélo.

Le vélo envoie des données à l'application **BFREE** via Bluetooth.  
BFREE traite ces données puis les transmet via **MQTT** à **Node-RED**.

Node-RED agit ensuite comme un hub central :
- Traitement des données
- Envoi vers le jeu (temps réel)
- Envoi vers un dashboard (visualisation)

---

## Prérequis

- Node-RED : https://nodered.org/docs/getting-started/
- MQTT Broker (Mosquitto) : https://mosquitto.org/download/
- Arduino IDE : https://www.arduino.cc/en/software

## Architecture du système

<img width="720" height="480" alt="global" src="https://github.com/user-attachments/assets/22b3972d-ee4a-4696-a2a0-ca523d394051" />

> Vélo → Bluetooth → BFREE → MQTT → Node-RED → WebSocket → Jeu & Dashboard

---

## Logique générale

1. Le vélo envoie les données via Bluetooth à BFREE  
2. BFREE transmet les données via MQTT à Node-RED  
3. Node-RED traite les données  
4. Les données sont envoyées :
   - au jeu (WebSocket)
   - au dashboard (WebSocket)

---

## Le flow Node-RED

<img width="600" height="550" alt="nodered" src="https://github.com/user-attachments/assets/6934eb00-7e27-4e93-89fc-4a74416f8b0f" />

Le flow agit comme une passerelle de données entre les capteurs et les interfaces :

- **Authentification (`login`)** :  
  Gère les droits d'accès au système

- **Contrôle du jeu (`angle` & `speed`)** :  
  Traduit les mouvements du vélo en commandes temps réel via WebSockets

- **Monitoring Santé (`bpm`, `spO2`, `temperature`)** :  
  Centralise les données biométriques reçues en MQTT pour le dashboard

---

## Explications sur le code

### Acquisition des données (vélo)

La vitesse est récupérée depuis le vélo via BFREE et envoyée sur un canal MQTT au format JSON.

<img width="960" height="319" alt="speed" src="https://github.com/user-attachments/assets/2d28090e-82de-4302-9053-b175eb221784" />

---

### Acquisition des données (capteurs)

Les données suivantes sont récupérées via Arduino :
- Authentification RFID  
- Rythme cardiaque  
- SpO2  
- Température  

Puis elles sont envoyées à Node-RED.

---

### Envoi des données

Les données sont envoyées :
- via MQTT (capteurs, vélo)
- via WebSocket (vers les interfaces)

---

### Traitement côté Node-RED

Conversion des données en valeurs exploitables pour le jeu et le dashboard.

<img width="777" height="491" alt="users" src="https://github.com/user-attachments/assets/09af0051-a523-43ae-8db2-35abed07bbf9" />

La connexion fonctionne sous forme de **whitelist** :
- Les identifiants autorisés sont stockés dans un tableau
- Lorsqu’un badge est scanné, il est vérifié dans cette liste
- Si valide → accès autorisé au HomeTrainer

---

### Intégration dans le jeu

La vitesse du joueur dépend directement de la vitesse de pédalage.
(À noter qu'il est possible d'alterner le type de maniement entre gyroscope et joystick)

👉 https://github.com/AlexDesout/homeTrainerGame

---

### Intégration dans le dashboard

Les données (vitesse, BPM, SpO2, température) sont envoyées via WebSocket.

👉 https://github.com/AlexDesout/homeTrainerDashboard

---

### Communication WebSocket

Le fonctionnement est identique pour tous les envois :

**Étape 1 : Création de la WebSocket**

<img width="633" height="27" alt="wsLogin" src="https://github.com/user-attachments/assets/7233a52b-e5c9-4212-9d99-a5c4506c74fc" />

**Étape 2 : Ouverture de la connexion**

<img width="556" height="76" alt="wsOpen" src="https://github.com/user-attachments/assets/223db2b8-6830-42d1-9102-7ad6de3ec5c2" />

**Étape 3 : Réception des données**

<img width="617" height="69" alt="wsMessage" src="https://github.com/user-attachments/assets/4512015b-2011-4bb0-90ce-f4dac10df808" />

---

## Résultats

<img width="839" height="477" alt="dashboard" src="https://github.com/user-attachments/assets/cc6081c2-f7a8-4a57-8ae3-90a236f30b23" />

Le dashboard

<br>

<img width="720" height="480" alt="game" src="https://github.com/user-attachments/assets/b5183402-5987-4afc-b08d-ec0d1117f8ab" />

Le jeu