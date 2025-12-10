# Commandes utiles

## Etat du serveur MQTT
systemctl status mosquitto
## Désactiver Mosquitto pour qu'il ne démarre plus au boot
sudo systemctl disable mosquitto
## Arrêter Mosquitto uniquement pour cette session
sudo systemctl stop mosquitto
## Redémarrer Mosquitto
sudo system restart moquitto
## Mise à jour et installation de Mosquitto
sudo apt upsate
sudo apt install mosquitto mosquitto-clients -y
## Vérification
which mosquitto_sub
## Utiliser Mosquitto qui écoute
mosquitto_sub -h localhost -t test/topic -u mqttuser -P dimgers
## Puis publier dans une autre fenêtre 
mosquitto_pub -h localhost -t test/topic -m "Hello MQTT" -u mqttuser -P dimgers
## Mon serveur mosquitto sur mon raspberry est à l'adresse ip suivante 192.168.1.159 et son mot de pass est dimitri
j'ai un deuxième utilisateur pour le serveur mosquitto c'est dimitri et son mot de pass 36773677
Pour avoir le mode verbose avec l'ensemble du chemin : mosquitto_sub -h localhost -t "#" -v -u mqttuser -P dimgers