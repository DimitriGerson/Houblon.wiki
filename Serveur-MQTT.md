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
## Utiliser Mosquitto
mosquitto_sub -h localhost -t test/topic -u mqttuser