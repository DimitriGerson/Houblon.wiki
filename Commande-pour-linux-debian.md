# Pour rendre un script exécutable  
chmod +x nomduscript.sh  
# Pour lancer le script  
./nomduscript.sh
# Pour ouvrir rshell
la commande pour lancer le rshell
rshell --port /dev/ttyUSB0 --baud 115200 --buffer-size 128 --editor nano
# ESP8266 branché voir le port usb
dmesg | tail -20