# 📚 Documentation du projet

## Sommaire

- ### fichier-mqtttosqlitedailypy
- ### fichier-wifiutilspy
- ### fichier-mainpy
- ### fichier-networksetuppy
- ### fichier-techniquesensorspy
- ### fichier-mqttclientpy
- ### fichier-mqttutilspy
- ### fichier-bootpy

---

## Fichier: mqtt_to_sqlite_daily.py

## Fonction `open_db_for_today`

## Fonction `on_connect`

## Fonction `on_message`


## Fichier: wifi_utils.py

### Description du module
wifi_utils.py
Fonctions utilitaires pour la gestion du Wi-Fi sur ESP (MicroPython).

Rôle :
- Activer ou désactiver les modes Wi-Fi (AP ou STA).
- Démarrer un point d'accès (AP).
- Connecter l'ESP à un réseau existant (STA).
- Fournir un mode simulation pour tests sur PC.

Utilisation :
Importé par main.py pour configurer le réseau selon config.json.

## Fonction `disable_all_wifi`

Désactive tous les modes Wi-Fi actifs (AP et STA).

Cette fonction est appelée avant de changer de mode
pour éviter les conflits entre interfaces.

## Fonction `start_ap`

Démarre le point d'accès Wi-Fi (mode AP).

Args:
    cfg (dict): Configuration du point d'accès avec clés :
        - ssid (str): Nom du réseau AP.
        - password (str): Mot de passe.
        - channel (int): Canal Wi-Fi (par défaut 6).
        - hidden (bool): Réseau caché ou non.

Returns:
    network.WLAN: Objet AP actif si succès, sinon None.

## Fonction `start_sta`

Connecte l'ESP en mode Station (STA) à un réseau existant.

Args:
    cfg (dict): Configuration STA avec clés :
        - ssid (str): Nom du réseau Wi-Fi.
        - password (str): Mot de passe.

Returns:
    network.WLAN: Objet STA connecté si succès, sinon None.


## Fichier: main.py

### Description du module
main.py
Point d’entrée principal de l'application ESP32 (MicroPython).

Rôle :
- Charger la configuration système (via boot.py)
- Initialiser le Wi-Fi en mode AP ou STA
- Lancer le serveur web (si nécessaire)
- Lire les capteurs et publier les données via MQTT
- Gérer les erreurs, bascules automatiques et redémarrages sécurisés

Structure :
    - safe_restart()
        Redémarrage de l'ESP32 après un délai
    - read_and_publish_sensors()
        Lecture des capteurs + enregistrement + publication MQTT
    - mode_ap()
        Démarrage en point d'accès + serveur web + mesures
    - mode_sta()
        Connexion au Wi-Fi station + mesures
    - mode_unknown()
        Gestion des modes invalides → redémarrage
    - MODE_FUNCTIONS
        Dispatch dynamique AP/STA
    - main()
        Orchestration générale, appelée automatiquement après boot.py

Fonctionnement général :
    1. boot.py exécute l'initialisation et charge la configuration
    2. main.py récupère la configuration (mode, Wi-Fi, MQTT)
    3. main.py configure MQTT, Wi-Fi, serveur web selon le mode
    4. Les capteurs sont lus périodiquement, enregistrés et publiés
    5. Redémarrage automatique en cas d'erreur critique

Modules externes :
    - boot : logs + chargement config
    - wifi_utils : gestion AP / STA
    - network_setup : serveur web embarqué
    - technique_sensors : abstraction capteurs
    - mqtt_client : wrapper MQTT fiable

Compatibilité MicroPython :
    - machine.reset est encapsulé pour permettre les tests PC
    - time.sleep est utilisé pour temporiser le publish MQTT

Ce fichier constitue la boucle opérationnelle centrale du projet.

## Fonction `safe_restart`

Redémarrage sécurisé de l’ESP32.

Rôle :
    - Informer via les logs qu’un redémarrage va avoir lieu
    - Attendre 5 secondes (permet de lire l’erreur éventuelle)
    - Effectuer un reset matériel de l’ESP32

Utilisation :
    Appelé en cas d'erreur critique (ex : Wi-Fi impossible, mode inconnu).

Notes :
    - Sur PC (tests), machine.reset est mocké pour éviter un vrai reboot.

## Fonction `read_and_publish_sensors`

Lit les capteurs, sauvegarde les données et publie les valeurs via MQTT.

Args:
    mqtt (MQTTHandler): Instance configurée pour communiquer avec le broker.
    iterations (int): Nombre de cycles de mesures (défaut 2).

Fonctionnement :
    - Initialise la classe Techniques pour lire tous les capteurs
    - Enregistre les mesures dans data.json
    - Publie chaque valeur sur un topic MQTT dédié
    - Ajoute une pause de 10 secondes entre chaque cycle

Publication MQTT :
    Pour chaque mesure :
        topic = mqtt.topic + clé_de_mesure
        valeur = str(valeur_mesurée)

Gestion des erreurs :
    - Si la connexion MQTT échoue : log "MQTT non connecté"
    - Le programme continue son exécution

Notes :
    - Compatible MicroPython + mode test PC
    - Pensé pour fonctionner aussi bien en AP qu’en STA

## Fonction `mode_ap`

Démarre l'ESP32 en mode Point d'Accès (AP).

Args:
    cfg (dict): Configuration complète chargée depuis config.json.
    mqtt (MQTTHandler): Gestionnaire MQTT déjà initialisé.

Fonctionnement :
    - Active le point d’accès Wi-Fi avec ssid/password de cfg["ap"]
    - Démarre le serveur web embarqué
    - Lance la lecture des capteurs + publication MQTT

Cas d'erreur :
    - Si l’AP ne peut pas démarrer → redémarrage sécurisé

Utilisation :
    Mode utile si l’ESP doit servir de réseau indépendant
    (ex : configuration initiale, absence de Wi-Fi local).

## Fonction `mode_sta`

Démarre l'ESP32 en mode Point d'Accès (AP).

Args:
    cfg (dict): Configuration complète chargée depuis config.json.
    mqtt (MQTTHandler): Gestionnaire MQTT déjà initialisé.

Fonctionnement :
    - Active le point d’accès Wi-Fi avec ssid/password de cfg["ap"]
    - Démarre le serveur web embarqué
    - Lance la lecture des capteurs + publication MQTT

Cas d'erreur :
    - Si l’AP ne peut pas démarrer → redémarrage sécurisé

Utilisation :
    Mode utile si l’ESP doit servir de réseau indépendant
    (ex : configuration initiale, absence de Wi-Fi local).

## Fonction `mode_unknown`

Gestion des modes Wi-Fi invalides ou non reconnus.

Args:
    cfg (dict): Configuration chargée depuis le fichier JSON.
    mqtt (MQTTHandler): Instance active du gestionnaire MQTT.

Fonctionnement :
    - Enregistre un log indiquant que le mode est invalide
    - Déclenche un redémarrage sécurisé

Utilité :
    - Garantir que l’ESP ne reste pas bloqué dans un état incohérent

## Fonction `main`

Fonction principale exécutée après boot.py.

Rôle :
    - Charger la configuration complète (Wi-Fi, MQTT…)
    - Initialiser le gestionnaire MQTT
    - Sélectionner le mode réseau (AP/STA)
    - Démarrer la logique correspondante via MODE_FUNCTIONS
    - Nettoyer la connexion MQTT avant sortie

Étapes :
    1. Lecture config → mode Wi-Fi (AP/STA)
    2. Initialisation MQTT
    3. Log du mode choisi
    4. Appel dynamique de la fonction correspondant au mode
    5. Déconnexion MQTT propre

Notes :
    - Toute erreur critique dans un mode déclenche un restart.
    - La sélection dynamique permet d'ajouter d'autres modes facilement.


## Fichier: network_setup.py

### Description du module
network_setup.py
Gestion du serveur web embarqué sur ESP (MicroPython).

Rôle :
- Démarrer un serveur HTTP simple pour l'ESP.
- Fournir des pages HTML pour :
    - Arrêter le serveur
    - Redémarrer l'ESP
    - Télécharger des fichiers JSON présents sur l'ESP
- Afficher des informations réseau (IP, mode).

Limitations :
- Téléchargement des fichiers à améliorer (actuellement basique).
- HTML statique, à paramétrer pour personnalisation.

Utilisation :
Appelé par main.py après configuration du réseau.

## Fonction `stop_server`

Arrête le serveur web en définissant le flag global.

## Fonction `start_server`

Démarre un serveur HTTP minimaliste sur l'ESP.

Args:
    net: Objet réseau (AP ou STA) configuré.
    mode (str): Mode réseau ("AP" ou "STA").
    port (int): Port d'écoute (par défaut 8080).

Fonctionnalités :
- Affiche l'IP et le mode.
- Gère les requêtes GET pour :
    /stop      → Arrêter le serveur
    /restart   → Redémarrer l'ESP
    /download?file=xxx.json → Télécharger un fichier JSON
- Génère une page HTML avec :
    - IP et mode
    - Liste des fichiers JSON disponibles
    - Boutons STOP et REDEMARRER

Boucle :
- Accepte les connexions jusqu'à ce que stop_server_flag soit True.


## Fichier: technique_sensors.py

### Description du module
technique_sensors.py
Gestion des capteurs pour l'ESP (MicroPython).

Rôle :
- Charger la configuration des capteurs depuis un fichier JSON.
- Fournir des méthodes pour lire différents types de capteurs :
    - Analogiques
    - Digitaux
    - DHT22 (température et humidité)
- Sauvegarder les mesures dans un fichier JSON avec horodatage.

Utilisation :
Instancier la classe Techniques avec le chemin du fichier de configuration.
Exemple :
    tech = Techniques("config.json")
    data = tech.read_all()
    tech.save_measure(data)

## Classe `Techniques`

Classe pour gérer la lecture des capteurs et la sauvegarde des mesures.

### Méthode `__init__`

Initialise la classe en chargeant la configuration des capteurs.

Args:
    config_file (str): Chemin du fichier JSON contenant la configuration.

### Méthode `get_machine`

Retourne le module machine si disponible, sinon None.
Utilisé pour la compatibilité avec MicroPython.

### Méthode `read_analog`

Lit un capteur analogique sur la broche spécifiée.

Args:
    pin (int): Numéro de la broche.

Returns:
    int: Valeur analogique lue (0-4095) ou valeur simulée si machine indisponible.

### Méthode `read_digital`

Lit un capteur digital sur la broche spécifiée.

Args:
    pin (int): Numéro de la broche.

Returns:
    int: 0 ou 1 selon l'état du capteur.

### Méthode `read_dht22`

Lit un capteur DHT22 (température et humidité).

Args:
    pin (int): Numéro de la broche.

Returns:
    dict: Données avec température, humidité et statut.

### Méthode `read_bme280`

Lit un capteur BME280 (température et pression).
Humidité toujours à 0 si le capteur est un BMP280.

### Méthode `read_sensor`

Lit un capteur en fonction de son type.

Args:
    sensor (dict): Dictionnaire avec "type" et "pin".

Returns:
    Valeur lue par le capteur.

### Méthode `read_all`

Lit tous les capteurs définis dans la configuration.

Returns:
    list: Liste de dictionnaires avec nom, type et valeur.

### Méthode `save_measure`

Sauvegarde les mesures dans un fichier JSON avec horodatage.

Args:
    data (list): Liste des mesures à sauvegarder.
    filename (str): Nom du fichier de sortie (par défaut data.json).


## Fichier: mqtt_client.py

## Classe `MQTTHandler`

Classe pour gérer la connexion et la publication de données vers un serveur MQTT.

Cette classe encapsule les opérations courantes pour :
- Se connecter à un broker MQTT
- Publier des messages sur un topic
- Se déconnecter proprement

Attributes:
    server (str): Adresse IP ou nom du serveur MQTT.
    port (int): Port du serveur MQTT (par défaut 1883).
    client_id (str): Identifiant unique du client MQTT.
    topic (str): Topic sur lequel publier les messages.
    client (MQTTClient): Instance du client MQTT.

### Méthode `__init__`

Initialise le client MQTT avec les paramètres fournis.

Args:
    config (dict): Dictionnaire contenant les clés suivantes :
        - "server" (str): Adresse du serveur MQTT.
        - "port" (int, optionnel): Port du serveur (par défaut 1883).
        - "client_id" (str, optionnel): Identifiant du client (par défaut "esp8266").
        - "topic" (str, optionnel): Topic pour la publication (par défaut "esp/data").

Raises:
    KeyError: Si la clé "server" est absente du dictionnaire.

config doit contenir :
{
    "server": "192.168.1.20",
    "port": 1883,
    "client_id": "ESP8266_01",
    "topic": "mesures/capteurs"
}

### Méthode `connect`

Établit la connexion avec le serveur MQTT.

Returns:
    bool: True si la connexion réussit, False sinon.

Affiche un message en cas de succès ou d'erreur.

### Méthode `publish`

Publie des données sur le topic MQTT configuré.

Args:
    data (dict | str): Données à envoyer. Si un dictionnaire est fourni,
                       il sera converti en JSON.

Affiche un message en cas de succès ou d'erreur.
data doit être un dictionnaire ou string

### Méthode `disconnect`

Ferme la connexion avec le serveur MQTT.

Cette méthode ignore les exceptions pour éviter les plantages.


## Fichier: mqtt_utils.py

### Description du module
mqtt_utils.py
Utilitaires pour la communication MQTT avec MicroPython.

Rôle :
- Établir une connexion MQTT avec un broker.
- Publier des messages sur un topic spécifique.

Utilisation :
Exemple :
    from mqtt_utils import mqtt_connect, mqtt_publish

    client = mqtt_connect("esp8266", "192.168.1.10", 1883)
    mqtt_publish(client, "maison/salon", "Température: 22°C")

## Fonction `mqtt_connect`

Établit une connexion MQTT avec le broker.

Args:
    client_id (str): Identifiant unique pour le client MQTT.
    broker (str): Adresse IP ou nom de domaine du broker MQTT.
    port (int): Port du broker (par défaut 1883).

Returns:
    MQTTClient: Instance connectée au broker.

## Fonction `mqtt_publish`

Publie un message sur un topic MQTT.

Args:
    client (MQTTClient): Instance MQTT connectée.
    topic (str): Nom du topic (ex. "maison/salon").
    message (str): Message à envoyer.


## Fichier: boot.py

### Description du module
boot.py
Initialisation minimale pour l'ESP (MicroPython).
- Gestion des logs
- Chargement de la configuration avec fallback
- Préparation avant main.py

## Fonction `log`

Écrit un message dans le log et l'affiche.

Args:
    msg (str): Message à enregistrer.

## Fonction `clear_old_log`

Supprime le fichier log s'il dépasse 100 Ko.

## Fonction `load_config`

Charge la configuration depuis config.json.

Returns:
    dict: Configuration complète ou valeurs par défaut (fallback).

## Fonction `main`

Point d'entrée du boot.
- Nettoie les logs
- Affiche un message de démarrage

