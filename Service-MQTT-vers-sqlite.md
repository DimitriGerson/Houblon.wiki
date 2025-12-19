Création d'un script en python sur le raspberry

à expliquer

# Mettre le script en tache de fond

2️⃣ Créer le service systemd
sudo nano /etc/systemd/system/mqtt_sqlite.service

📄 Contenu du fichier (copie exactement)
[Unit]
Description=MQTT to SQLite daily logger
After=network.target mosquitto.service

[Service]
Type=simple
User=pi
WorkingDirectory=/home/pi/mqtt_sqlite
ExecStart=/usr/bin/python3 /home/pi/mqtt_sqlite/mqtt_to_sqlite_daily.py
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target


👉 Explication rapide :

User=pi → droits corrects

Restart=always → redémarre si crash

After=network.target → attend le réseau

WorkingDirectory → important pour les chemins

Sauvegarde :

Ctrl + O → Entrée
Ctrl + X

3️⃣ Activer le service
sudo systemctl daemon-reload
sudo systemctl enable mqtt_sqlite.service
sudo systemctl start mqtt_sqlite.service

4️⃣ Vérifier que ça tourne
Statut
sudo systemctl status mqtt_sqlite.service


Tu dois voir :

Active: active (running)

Logs en temps réel (très utile)
journalctl -u mqtt_sqlite.service -f


Tu verras :

Connecté au broker MQTT
maison/etage/chambre1/temperature = 16.4

5️⃣ Tester après reboot (important)
sudo reboot


Après redémarrage :

sudo systemctl status mqtt_sqlite.service


➡️ Le script tourne tout seul 🎉