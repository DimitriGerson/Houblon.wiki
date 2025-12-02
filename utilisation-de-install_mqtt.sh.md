Pour utiliser install_mqtt.sh

passer le fichier en mode executable :
```bash 
chmod +x install_mqtt.sh
```
Lancer le bash
```bash
sudo ./install_mqtt.sh
```
Le serveur demande un nom d'utilisateur et un mot de passe

pour tester le serveur :
```bash
mosquitto_sub -h localhost -t test/topic -u mqttuser -P dimgers
```
cela crée un listener sur le test/topic
dans un autre fenêtre du terminal
```bash
mosquitto_pub -h localhost -t test/topic -m "Hello MQTT" -u mqttuser -P dimgers
```
pour faire une publication
on verra Hello MQTT dans le premier terminal.
Pour connaître l'état du server MQTT : 
sudo systemctl status mosquitto
Pour arrêter Mosquitto seulement pour cette session stopper temporairement
sudo systemctl stop mosquitto
Pour désactiver Mosquitto pour qu'il ne démarre plus au boot
sudo systemctl disable mosquitto
Pour redémarrer Mosquitto
sudo systemctl restart mosquitto 
Pour désinstaller complètement Mosquitto
sudo apt remove --purge mosquitto mosquitto-client -y
sudo rm -rf /etc/mosquitto
