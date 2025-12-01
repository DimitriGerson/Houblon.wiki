# 📚 Documentation du projet

## Sommaire

- ###-fichier-wifi_utils.py
- ###-fichier-main.py
- ###-fichier-network_setup.py
- ###-fichier-technique_sensors.py
- ###-fichier-mqtt_client.py
- ###-fichier-mqtt_utils.py
- ###-fichier-boot.py

---

## Fichier: wifi_utils.py

wifi_utils.py
Fonctions utilitaires pour la gestion du Wi-Fi sur ESP (MicroPython).

Rôle :
- Activer ou désactiver les modes Wi-Fi (AP ou STA).
- Démarrer un point d'accès (AP).
- Connecter l'ESP à un réseau existant (STA).
- Fournir un mode simulation pour tests sur PC.

Utilisation :
Importé par main.py pour configurer le réseau selon config.json.

### disable_all_wifi

Désactive tous les modes Wi-Fi actifs (AP et STA).

Cette fonction est appelée avant de changer de mode
pour éviter les conflits entre interfaces.

### start_ap

Démarre le point d'accès Wi-Fi (mode AP).

Args:
    cfg (dict): Configuration du point d'accès avec clés :
        - ssid (str): Nom du réseau AP.
        - password (str): Mot de passe.
        - channel (int): Canal Wi-Fi (par défaut 6).
        - hidden (bool): Réseau caché ou non.

Returns:
    network.WLAN: Objet AP actif si succès, sinon None.

### start_sta

Connecte l'ESP en mode Station (STA) à un réseau existant.

Args:
    cfg (dict): Configuration STA avec clés :
        - ssid (str): Nom du réseau Wi-Fi.
        - password (str): Mot de passe.

Returns:
    network.WLAN: Objet STA connecté si succès, sinon None.


## Fichier: main.py

main.py
Programme principal pour l'ESP32 sous MicroPython.

Rôle :
- Charger la configuration depuis config.json.
- Choisir le mode réseau (AP ou STA) et initialiser le Wi-Fi.
- Lancer le serveur web.
- Lire les capteurs et sauvegarder les mesures.
- Gérer les bascules et redémarrages en cas d'erreur.

Fonctionnalités :
- Mode AP : création d'un point d'accès et démarrage du serveur.
- Mode STA : connexion au réseau Wi-Fi existant, sinon fallback en AP.
- Lecture des capteurs via la classe Techniques.
- Sauvegarde des mesures dans data.json.
- Redémarrage sécurisé en cas d'échec critique.

Utilisation :
Exécuter ce fichier après boot.py. Il s'appuie sur :
- boot.py pour la configuration et les logs.
- wifi_utils.py pour la gestion Wi-Fi.
- technique_sensors.py pour la lecture des capteurs.
- network_setup.py pour le serveur web.

### safe_restart

Redémarre l'ESP32 après un délai de 5 secondes.
Utilisé en cas d'erreur critique.

### main

Point d'entrée principal :
- Charge la configuration
- Sélectionne le mode réseau (AP ou STA)
- Lance le serveur web
- Gère la lecture des capteurs et la sauvegarde des données


## Fichier: network_setup.py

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

### stop_server

Arrête le serveur web en définissant le flag global.

### start_server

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


## Fichier: mqtt_client.py



## Fichier: mqtt_utils.py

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

### mqtt_connect

Établit une connexion MQTT avec le broker.

Args:
    client_id (str): Identifiant unique pour le client MQTT.
    broker (str): Adresse IP ou nom de domaine du broker MQTT.
    port (int): Port du broker (par défaut 1883).

Returns:
    MQTTClient: Instance connectée au broker.

### mqtt_publish

Publie un message sur un topic MQTT.

Args:
    client (MQTTClient): Instance MQTT connectée.
    topic (str): Nom du topic (ex. "maison/salon").
    message (str): Message à envoyer.


## Fichier: boot.py

boot.py
Initialisation minimale pour l'ESP (MicroPython).
- Gestion des logs
- Chargement de la configuration avec fallback
- Préparation avant main.py

### log

Écrit un message dans le log et l'affiche.

Args:
    msg (str): Message à enregistrer.

### clear_old_log

Supprime le fichier log s'il dépasse 100 Ko.

### load_config

Charge la configuration depuis config.json.

Returns:
    dict: Configuration complète ou valeurs par défaut (fallback).

### main

Point d'entrée du boot.
- Nettoie les logs
- Affiche un message de démarrage

