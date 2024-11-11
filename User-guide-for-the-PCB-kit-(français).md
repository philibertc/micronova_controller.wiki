
## Notice

### Ce dont vous avez besoin

- 1 WeMos D1 Mini (avec des broches mâles et femelles)
- 3 résistances d'environ 330 à 470 Ohms
- 3 PC817 ou équivalent (j'utilise des LTV-817A disponibles chez RS)
- Des borniers (un bornier de 3 et possiblement un bornier de 2 connecteurs) ou des broches mâles (une barrette de 3 et possiblement de 2)
- Quelques câbles (dont des câbles femelles type "breadboard")
- Une alimententation USB 5V ou un convertisseur buck 20V vers 3.3V (un LM2596 correspond
parfaitement)
- Éventuellement une barrette de 10 broches mâles (pour l'accès aux GPIOs non utilisés en haut du PCB)

### Étape 1 : Brasures et connections

Je vous recommande de commencer par souder les résistances et les optocoupleurs. Il n'y a pas de sens de branchement spécifique pour les résistances. Le petit point sur les optocoupleurs doit être aligné avec l'empreinte carrée.

Vous pouvez ensuite passer au microcontrôleur. Faites attention à bien souder les deux rangées de connecteurs
femelles pour ensuite clipser le microcontrôleur dessus. Si le WeMos est trop proche du PCB il
devient impossible d’y connecter un câble micro USB.

Pour finir, soudez les borniers ou les pins en bas à droite du PCB et éventuellement en haut à droite, sur les empreintes marquées "Power in" (seulement si vous utilisez une autre méthode d'alimentation que l'USB).

### Étape 2 : analyse du brochage du poêle

Sur la carte de contrôle du poêle, il y a un connecteur 4 broches noir :
<p align="center">
  <img src="https://user-images.githubusercontent.com/57588282/131531945-22b093b1-1757-4a82-a29e-b54d00d0ac6f.png" />
</p>
En voici le brochage :
<table><tr>
<td> <img src="https://user-images.githubusercontent.com/57588282/133886798-e9a35942-9dad-4a9d-a861-0ae5c7e25d59.png" alt="Connector" style="width: 250px;"/> </td>
<td> <img src="https://user-images.githubusercontent.com/57588282/133889340-4191e813-1f91-44b8-8232-8bea3f137c58.png" alt="Drawing" style="width: 250px;"/> </td>
</tr></table>
Si vous avez un multimètre, vous pouvez vérifier comme ceci : reliez le COM du voltmètre à la pin marquée GND sur le schéma et la sonde rouge (V) sur la pin marquée Serial, puis sur la pin 20V, et enfin sur la pin 5V.
Les mesures (dans l'ordre) doivent être 5V, puis 20V, et encore 5V.

5V va sur 5V (From heater), GND sur GND (From heater) et Serial sur Serial (From heater).
La broche 20V est utilisée seulement si vous voulez alimenter le circuit à l'aide d'un convertisseur buck via les broches "Power in" et non par USB.

### Étape 3 : téléversment du micrologiciel

#### Avec l'Arduino IDE

- Installer les cartes ESP8266 avec le gestionnaire de carte (URL des cartes supplémentaires: `http://arduino.esp8266.com/stable/package_esp8266com_index.json`),
- Installez les bibliothèques WifiManager et PubSubClient (disponibles sur Internet),
- Copiez le contenu de `micronova_controller.ino` (disponible sur https://github.com/philibertc/micronova_controller),
- Connectez le WeMos, non clipsé sur le circuit puis téléversez le programme

### Étape 4 : conﬁguration

Une fois l'ESP flashé et mis sous tension, attendez quelques secondes puis connectez-vous au réseau WiFi "Pellet heater controller" et configurez les options suivantes :

- Connectez-vous au réseau WiFi `Pellet heater controller`
- Allez sur 192.168.4.1
- Configurez vos informations d'identification WiFi.
- Configurez `mqtt_server` (l'IP de votre broker MQTT)
- Adaptez éventuellement `mqtt_port`
- Adaptez éventuellement `base_topic`
- Configurez éventuellement `mqtt_user` et `mqtt_pass`.
- Modifiez éventuellement `hydro_mode` de `0` à `1` si votre poêle chauffe de l'eau

### Contrôle via MQTT

La documentation est régulièrement mise à jour ici : github.com/philibertc/micronova_controller/wiki/Configuring-MQTT-on-your-home-automation-server.

### Un problème ou une question ?

Il y a un nouveau serveur Discord pour l'entraide : [Invitation ici](https://github.com/philibertc/micronova_controller/discussions/63)  
N’hésitez pas à me contacter via Tindie. Vous pouvez également créer une discussion publique sur GitHub (github.com/philibertc
/micronova_controller/discussions/).