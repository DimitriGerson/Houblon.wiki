Sur ton Raspberry Pi en SSH (Linux), tu as plusieurs commandes simples 👍

1️⃣ Taille d’un fichier précis
ls -lh nom_du_fichier


-l : format détaillé

-h : taille lisible (Ko, Mo, Go)

Exemple :

ls -lh backup.tar.gz

2️⃣ Taille exacte en octets
stat nom_du_fichier


Regarde la ligne Size.

3️⃣ Taille avec du (utile surtout pour dossiers, mais marche aussi pour fichiers)
du -h nom_du_fichier


⚠️ du indique l’espace disque réellement utilisé, ce qui peut être légèrement différent de la taille logique du fichier.

4️⃣ Taille de tous les fichiers d’un dossier
ls -lh


ou uniquement les tailles :

du -h *  

Pour éteindre proprement ton Raspberry Pi (sans risquer de corrompre la carte SD), voici les méthodes sûres 👇

✅ En SSH (méthode recommandée)
Arrêt immédiat
sudo shutdown now

Arrêt avec message (optionnel)
sudo shutdown -h now

Arrêt programmé (ex : 5 minutes)
sudo shutdown -h +5


Annuler un arrêt programmé :

sudo shutdown -c

✅ Commande simple (équivalente)
sudo poweroff