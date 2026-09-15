# VPN WireGuard sur Raspberry Pi avec PiVPN

> **Objectif :** accéder à distance au Raspberry Pi et aux services du réseau local depuis un téléphone, sans exposer directement Home Assistant, PostgreSQL, Docker, un NAS ou d'autres applications sur Internet.

## Important : installation native recommandée

PiVPN est un assistant qui installe et configure WireGuard sur le système Linux. Pour cette architecture, il est recommandé d'installer **PiVPN directement sur Raspberry Pi OS**, à côté de Docker, plutôt que dans un conteneur.

```text
Raspberry Pi OS
├── PiVPN / WireGuard
└── Docker
    ├── Home Assistant
    ├── PostgreSQL
    ├── Nginx
    └── autres services
```

WireGuard doit gérer une interface réseau, le routage IP et les règles du pare-feu. Une installation native rend cette configuration plus simple à administrer.

---

## 1. Prérequis

- Un Raspberry Pi avec Raspberry Pi OS
- Un accès administrateur par terminal ou SSH
- Une connexion Internet fonctionnelle
- Docker peut déjà être installé
- Une adresse IPv4 locale réservée pour le Raspberry Pi
- Un accès à l'administration de la box Internet
- L'application WireGuard sur le téléphone

### Exemple d'adressage

```text
Box Internet      : 192.168.1.1
Raspberry Pi      : 192.168.1.100
Réseau local      : 192.168.1.0/24
Port WireGuard    : 51820/UDP
```

Adaptez les adresses à votre propre réseau.

---

## 2. Réserver l'adresse IP du Raspberry Pi

Dans l'interface de la box, créez une réservation DHCP pour que le Raspberry Pi conserve toujours la même adresse, par exemple :

```text
192.168.1.100
```

Cette étape est importante car la redirection NAT pointera vers cette adresse.

Pour voir l'adresse actuelle du Raspberry Pi :

```bash
hostname -I
```

Pour voir la passerelle par défaut :

```bash
ip route
```

---

## 3. Mettre à jour Raspberry Pi OS

```bash
sudo apt update
sudo apt upgrade -y
sudo apt install curl -y
```

Redémarrez si une mise à jour importante du système l'exige :

```bash
sudo reboot
```

---

## 4. Installer PiVPN

La commande officielle lance l'assistant PiVPN :

```bash
curl -L https://install.pivpn.io | bash
```

Pendant l'assistant :

1. sélectionnez l'utilisateur qui administrera PiVPN ;
2. confirmez l'adresse IP locale fixe du Raspberry Pi ;
3. choisissez **WireGuard** ;
4. conservez le port `51820` si vous n'avez pas de raison de le modifier ;
5. choisissez un DNS pour les clients VPN ;
6. indiquez l'adresse publique ou le nom DNS demandé par l'assistant ;
7. terminez l'installation puis redémarrez si cela est proposé.

> PiVPN est l'assistant d'installation et d'administration. WireGuard est le moteur VPN réellement utilisé.

---

## 5. Vérifier l'installation

Afficher l'aide PiVPN :

```bash
pivpn -h
```

Afficher l'état de WireGuard :

```bash
sudo wg
```

Vérifier le service :

```bash
sudo systemctl status wg-quick@wg0
```

Vérifier l'écoute UDP :

```bash
sudo ss -lunp | grep 51820
```

---

## 6. Configurer la redirection NAT sur la box

Dans la rubrique **NAT**, **NAT/PAT** ou **Redirection de ports** de la box, ajoutez cette règle :

```text
Nom             : WireGuard
Protocole       : UDP
Port externe    : 51820
Adresse interne : 192.168.1.100
Port interne    : 51820
```

Utilisez impérativement **UDP**. N'ouvrez pas PostgreSQL, Home Assistant, SSH ou les ports des conteneurs Docker directement sur Internet.

### Si la connexion ne fonctionne pas

Vérifiez que la box possède une véritable IPv4 publique. Une connexion placée derrière un CGNAT peut empêcher une redirection entrante classique. Dans ce cas, contactez le fournisseur d'accès ou utilisez une solution de réseau maillé telle que Tailscale.

---

## 7. Créer le profil du téléphone

Sur le Raspberry Pi :

```bash
pivpn add
```

Saisissez un nom explicite, par exemple :

```text
telephone-gerson
```

Un profil différent doit être créé pour chaque appareil. Ne partagez pas une même configuration entre plusieurs téléphones ou ordinateurs.

Lister les profils :

```bash
pivpn list
```

---

## 8. Importer le profil sur le téléphone

Afficher le QR code du profil :

```bash
pivpn -qr
```

Choisissez `telephone-gerson` si PiVPN demande de sélectionner un client.

Sur Android ou iPhone :

1. installez l'application **WireGuard** depuis la boutique officielle ;
2. ouvrez l'application ;
3. sélectionnez **Ajouter un tunnel** ;
4. sélectionnez **Scanner depuis un QR code** ;
5. scannez le QR code affiché sur le terminal du Raspberry Pi ;
6. donnez un nom au tunnel ;
7. activez le tunnel.

> Le QR code contient une clé privée. Ne le photographiez pas et ne l'envoyez pas par messagerie.

---

## 9. Tester depuis l'extérieur

Pour faire un vrai test :

1. désactivez le Wi-Fi du téléphone ;
2. utilisez la connexion 4G ou 5G ;
3. activez le tunnel WireGuard ;
4. essayez d'accéder au Raspberry Pi ou à une application locale.

Exemples :

```text
http://192.168.1.100
http://192.168.1.50:8080
http://192.168.1.30
```

Ces adresses ne fonctionneront que si un service répond effectivement sur la machine et le port concernés.

Vérifier côté Raspberry Pi qu'un client a établi une connexion :

```bash
sudo wg
```

Rechercher notamment la présence d'un `latest handshake` récent et de compteurs de transfert.

---

## 10. Ajouter d'autres appareils

Créez un profil indépendant pour chaque client :

```bash
pivpn add
```

Exemples de noms :

```text
telephone-gerson
portable-gerson
tablette-gerson
```

Puis affichez le QR code ou récupérez le fichier `.conf` correspondant.

---

## 11. Révoquer un appareil perdu

Si un téléphone ou un ordinateur est perdu, supprimez immédiatement son profil :

```bash
pivpn remove
```

Sélectionnez ensuite le client concerné. Les autres clients continueront de fonctionner.

---

## 12. Commandes utiles

```bash
# Afficher l'aide
pivpn -h

# Ajouter un client
pivpn add

# Lister les clients
pivpn list

# Afficher un QR code
pivpn -qr

# Voir les clients actuellement connectés
pivpn clients

# Supprimer ou révoquer un client
pivpn remove

# Diagnostic PiVPN
pivpn debug

# Sauvegarder les configurations
pivpn backup

# État détaillé WireGuard
sudo wg

# Redémarrer WireGuard
sudo systemctl restart wg-quick@wg0

# Voir les journaux du service
sudo journalctl -u wg-quick@wg0 --no-pager
```

---

## 13. Sécurité minimale

- N'exposez que le port VPN nécessaire, généralement `51820/UDP`.
- Ne publiez jamais directement PostgreSQL (`5432`), Redis (`6379`) ou Elasticsearch (`9200`).
- Conservez une configuration différente par client.
- Révoquez immédiatement un appareil perdu.
- Installez régulièrement les mises à jour :

```bash
sudo apt update
sudo apt upgrade -y
```

- Sauvegardez la configuration PiVPN :

```bash
pivpn backup
```

- Ne publiez jamais les clés privées ni les QR codes dans le wiki.
- Le VPN donne potentiellement accès au réseau local : limitez les clients aux appareils et personnes autorisés.

---

## 14. Schéma final

```text
Téléphone en 4G/5G
        │
        │ Tunnel WireGuard chiffré
        ▼
     Internet
        │
        │ 51820/UDP
        ▼
Box Internet, règle NAT
        │
        ▼
Raspberry Pi, PiVPN + WireGuard
        │
        ├── Raspberry Pi
        ├── PC Windows et applications Docker
        ├── Home Assistant
        ├── NAS
        └── autres services du réseau local
```

---

## 15. Sources

- [Documentation officielle PiVPN](https://docs.pivpn.io/)
- [Commandes PiVPN pour WireGuard](https://docs.pivpn.io/wireguard/)
- [Installation officielle de WireGuard](https://www.wireguard.com/install/)

---

## Résumé

```text
1. Réserver une IP locale fixe au Raspberry Pi
2. Installer PiVPN et choisir WireGuard
3. Rediriger 51820/UDP de la box vers le Raspberry Pi
4. Créer un client avec pivpn add
5. Afficher son QR code avec pivpn -qr
6. Scanner le QR code dans l'application WireGuard
7. Tester en 4G/5G, Wi-Fi désactivé
8. Créer un profil différent par appareil
```
