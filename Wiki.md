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

- **Acquisition des données :**  
  Lecture du capteur de rotation pour déterminer la vitesse du vélo  

- **Envoi MQTT :**  
  Les données sont envoyées à un broker MQTT sous forme de messages  

- **Traitement côté Node-RED :**  
  Conversion des données en valeurs exploitables pour le jeu  

- **Intégration dans le jeu :**  
  La vitesse du joueur dans le jeu dépend directement de la vitesse de pédalage  

> ℹ️ Le reste du code est disponible dans le repository pour plus de détails.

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