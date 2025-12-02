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
