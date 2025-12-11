Le fonctionnement est le suivant :    
-ESP8266 en micro python se connecte et envoie ses metriques au broker MQTT(il faudra ajouter un watch dog pour les étapes critique comme la connexion et le wifi et l'envoie de message )  
-Le MQTT publie les messages  
-Telegraf est un collecteur universel qui reçoit des données (comme MQTT), les formate, et les envoie dans InfluxDB pour que Grafana puisse les afficher.  
-infludb est une bdd temporelle optimisé pour les iot 
-grafana est une interface graphique modulable.  
Pour lancer l'ensemble je vais me servir de docker et créer des containers séparé pour chaque services
Voici ce que cela pourra donner : 
1️⃣ Arborescence du projet

Sur ton Pi, crée un dossier par exemple iot-stack :

mkdir -p ~/iot-stack/telegraf
mkdir -p ~/iot-stack/mosquitto/config
mkdir -p ~/iot-stack/mosquitto/data
mkdir -p ~/iot-stack/mosquitto/log
mkdir -p ~/iot-stack/influxdb2
mkdir -p ~/iot-stack/grafana


telegraf/telegraf.conf → configuration de Telegraf

mosquitto/config/mosquitto.conf → configuration Mosquitto

mosquitto/data et mosquitto/log → persistance et logs

influxdb2/ → persistance InfluxDB

grafana/ → persistance Grafana

2️⃣ Installer Docker sur le Raspberry Pi
sudo apt update
sudo apt install -y docker.io docker-compose
sudo systemctl enable docker
sudo systemctl start docker
sudo usermod -aG docker $USER


Après usermod, tu devras te déconnecter/reconnecter pour que ton utilisateur puisse utiliser Docker sans sudo.

3️⃣ Créer le fichier docker-compose.yml

Place-le dans ~/iot-stack/docker-compose.yml :

version: '3.8'

services:

  mosquitto:
    image: eclipse-mosquitto:2
    container_name: mosquitto
    restart: unless-stopped
    ports:
      - "1883:1883"
      - "9001:9001"
    volumes:
      - ./mosquitto/config:/mosquitto/config
      - ./mosquitto/data:/mosquitto/data
      - ./mosquitto/log:/mosquitto/log

  influxdb:
    image: influxdb:2.7
    container_name: influxdb
    restart: unless-stopped
    ports:
      - "8086:8086"
    volumes:
      - ./influxdb2:/var/lib/influxdb2
    environment:
      - DOCKER_INFLUXDB_INIT_MODE=setup
      - DOCKER_INFLUXDB_INIT_USERNAME=admin
      - DOCKER_INFLUXDB_INIT_PASSWORD=admin123
      - DOCKER_INFLUXDB_INIT_ORG=home
      - DOCKER_INFLUXDB_INIT_BUCKET=capteurs
      - DOCKER_INFLUXDB_INIT_ADMIN_TOKEN=superToken123

  telegraf:
    image: telegraf:1.33
    container_name: telegraf
    restart: unless-stopped
    depends_on:
      - mosquitto
      - influxdb
    volumes:
      - ./telegraf/telegraf.conf:/etc/telegraf/telegraf.conf:ro

  grafana:
    image: grafana/grafana-oss
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000"
    volumes:
      - ./grafana:/var/lib/grafana

4️⃣ Configurer Mosquitto

Crée un fichier ~/iot-stack/mosquitto/config/mosquitto.conf minimal :

persistence true
persistence_location /mosquitto/data/
log_dest file /mosquitto/log/mosquitto.log
allow_anonymous true
listener 1883


Pour un usage domestique, allow_anonymous true suffit, sinon ajoute password_file et des utilisateurs.

5️⃣ Configurer Telegraf

Crée ~/iot-stack/telegraf/telegraf.conf :

[[inputs.mqtt_consumer]]
  servers = ["tcp://mosquitto:1883"]
  topics = ["esp8266/#"]
  data_format = "json"

[[outputs.influxdb_v2]]
  urls = ["http://influxdb:8086"]
  token = "superToken123"
  organization = "home"
  bucket = "capteurs"


Les noms mosquitto et influxdb correspondent aux noms de services Docker.

JSON → format courant pour ESP8266.

6️⃣ Démarrer la stack

Dans ~/iot-stack :

docker-compose up -d


Mosquitto → port 1883

InfluxDB → port 8086

Grafana → port 3000

Telegraf tourne en tâche de fond et transfère les messages MQTT vers InfluxDB

7️⃣ Vérifier que ça fonctionne
docker-compose logs -f mosquitto
docker-compose logs -f telegraf
docker-compose logs -f influxdb


MQTT → messages reçus

Telegraf → messages envoyés vers InfluxDB

Dans Grafana → créer un datasource InfluxDB avec :

URL : http://influxdb:8086

Token : superToken123

Organisation : home

Bucket : capteurs

✅ Résumé

Créer l’arborescence du projet

Installer Docker + Docker Compose

Configurer Mosquitto

Configurer Telegraf

Configurer InfluxDB (initialisation via variables d’environnement)

Lancer tout avec docker-compose up -d

Vérifier logs et connecter Grafana à InfluxDB  
# Structure du projet
📁 Structure du projet

Par exemple, crée un dossier iot-stack :

iot-stack/
├─ docker-compose.yml
├─ telegraf/
│  └─ telegraf.conf
├─ mosquitto/
│  ├─ config/
│  ├─ data/
│  └─ log/
├─ influxdb2/
└─ grafana/


docker-compose.yml → le fichier de définition de tous tes services

telegraf/telegraf.conf → configuration de Telegraf

mosquitto/config/ → configuration Mosquitto (ex. mosquitto.conf)

influxdb2/ → stockage persistant InfluxDB

grafana/ → stockage persistant Grafana

📌 Pourquoi mettre telegraf.conf dans un dossier séparé ?

Docker peut monter le fichier dans le conteneur Telegraf :

volumes:
  - ./telegraf/telegraf.conf:/etc/telegraf/telegraf.conf:ro


Cela permet de modifier la configuration sans reconstruire le conteneur.

Tu peux versionner ton fichier Telegraf dans Git facilement.

⚡ Étapes pour démarrer

Crée ton dossier et la structure ci-dessus.

Mets ton docker-compose.yml à la racine.

Mets ton telegraf.conf dans telegraf/.

Lance Docker :

docker-compose up -d


Vérifie que tout fonctionne :

docker-compose logs -f telegraf
docker-compose logs -f mosquitto


Grafana → http://localhost:3000

InfluxDB → http://localhost:8086

Mosquitto → port 1883

✅ Résumé

docker-compose.yml → à la racine

telegraf.conf → dans telegraf/

Docker monte ton fichier dans le conteneur → Telegraf l’utilise directement

Persistance pour InfluxDB et Grafana → dossiers influxdb2/ et grafana/
#Déplacer les containers
1️⃣ Volumes persistants dans Docker

Dans ton docker-compose.yml :

volumes:
  - ./influxdb2:/var/lib/influxdb2
  - ./grafana:/var/lib/grafana


./influxdb2 → contient toutes les données InfluxDB (mesures, retention, buckets)

./grafana → contient toute la configuration et dashboards Grafana

Docker stocke les données à l’intérieur du conteneur si tu n’utilises pas de volume, mais elles disparaissent si tu supprimes le conteneur.

Avec des volumes sur disque externe, tout reste intact même si tu supprimes ou mets à jour les conteneurs.

2️⃣ Déplacer le dossier iot-stack sur un disque dur externe

Oui, tu peux le faire facilement :

Débranche le conteneur Docker (stoppe-le) :

docker-compose down


Copie ton dossier iot-stack sur le disque externe, par exemple /media/pi/DisqueExterne/iot-stack :

cp -r ~/iot-stack /media/pi/DisqueExterne/iot-stack


Va dans le nouveau dossier :

cd /media/pi/DisqueExterne/iot-stack


Relance la stack :

docker-compose up -d


✅ Tes données InfluxDB et dashboards Grafana restent exactement comme avant, car elles sont sur le volume externe.

3️⃣ Points importants à vérifier

Le disque dur doit être monté automatiquement au démarrage du Raspberry Pi (ex. via /etc/fstab) si tu veux que Docker démarre sans problème.

Les permissions doivent permettre à Docker d’écrire dans les dossiers :

sudo chown -R pi:pi /media/pi/DisqueExterne/iot-stack


Dans docker-compose.yml, les chemins relatifs (./influxdb2) deviennent relatifs au nouveau dossier, donc tout fonctionne automatiquement.

4️⃣ Résumé pratique

Oui, tu peux déplacer iot-stack sur un disque dur externe.

Les volumes Docker pointent vers ces dossiers → tes données sont en sécurité.

Stoppe la stack avant de déplacer, puis relance-la.

Vérifie les permissions du disque pour Docker.