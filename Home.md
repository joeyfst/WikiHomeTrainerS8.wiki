# 🚴‍♂️ HomeTrainer

### Description globale

Le projet **HomeTrainer** est un jeu vidéo qui a pour but d'inciter des étudiants à réaliser une activité sportive pour leur santé de manière ludique. Pour cela, il utilise un véritable vélo comme contrôleur dont la vitesse de pédalage et l'angle du guidon permettent de contrôler le vélo dans le jeu. Pendant la session de jeu, la fréquence cardiaque, la concentration d'oxygène dans le sang et la température sont prélevées afin de montrer au joueur les efforts physiques réalisés.


Au sein du jeu, l’utilisateur avance en pédalant et doit éviter des obstacles en temps réel, tout en amassant des points en récoltants des pièces et des étoiles.

---

### Powerpoint de présentation

👉 [Lien de la présentation](https://canva.link/y79jr9ryam9y9su)

### Vidéos de démonstration

👉 [Première vidéo de présentation](https://drive.google.com/file/d/1LEE1j-MH5IKfh5TVkUq4-2Ccnt9KHJ6D/view?usp=sharing)

👉 [Seconde vidéo de présentation](https://drive.google.com/file/d/1szg4Y__xUZ-3eXhnw4vHe5r1RN4BGS06/view?usp=sharing)

---

### Faire fonctionner le système

**_L'ensemble des ressources sont présentes dans le repository de ce projet, ou sont des projets externes à cloner et à lancer en local_**

#### Matériel requis
* **1 PC** (pour l'affichage du jeu et du dashboard)
* **1 Raspberry Pi** (pour héberger le broker MQTT et Node-RED)
* **1 Vélo avec connectivité Bluetooth** (protocole BFREE)
* **Microcontrôleurs (2 cartes Arduino R4 Wifi) & Capteurs**

#### Procédure d'installation

1. **Branchements :** Reproduisez les branchements électroniques détaillés sur la page [Wiki groupe 2A](https://github.com/joeyfst/WikiHomeTrainerS8/wiki/Groupe-2A).
2. **Arduino :** Copiez le code source Arduino (dans le repository) sur les microcontrôleurs.
3. **Logiciel Bfree :** Installez et lancez l'application [Bfree](https://github.com/bfree-trainer/bfree) pour assurer la liaison Bluetooth entre le vélo et le système. Bien penser à mettre la valeur **_'homeTrainerCastres/groupe2B/speed'_** pour la valeur **publishMessage**
4. **Backend :** 
   - Importez le flux JSON (dans le repository) dans **Node-RED**.
   - Assurez-vous que votre broker [MQTT (Mosquitto)](https://randomnerdtutorials.com/how-to-install-mosquitto-broker-on-raspberry-pi/) est actif sur le Raspberry Pi et que [Node-RED est installé sur le Raspberry Pi](https://randomnerdtutorials.com/getting-started-node-red-raspberry-pi/).
5. **Frontend :** Clonez les dépôts du [Dashboard](https://github.com/AlexDesout/homeTrainerDashboard) et du [Jeu](https://github.com/AlexDesout/homeTrainerGame) sur votre PC local.
6. Vers l'infini et l'au-delà 🚀
---