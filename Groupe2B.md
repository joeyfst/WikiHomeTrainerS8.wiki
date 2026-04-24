Le travail réalisé par le sous-groupe B consistait à récupérer les données émises par le vélo. Le vélo envoie des données à l'application BFREE via Bluetooth. BFREE traite les données et les envoies via MQTT à Node-RED. Ensuite Node-RED traite les différentes données reçues en les envoyants au jeu et au dashboard
## 🔄 Le flow Node-RED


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

## Explications sur le code

Les codes sources de nos circuits se trouvent dans le dossier /arduino de ce dépôt Github. 

Pour les deux systèmes, le code consiste essentiellement à initialiser les capteurs et à envoyer les données via MQTT.  