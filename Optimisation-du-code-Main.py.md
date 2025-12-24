
# main.py — Optimisé pour ESP8266 (MicroPython)
# - Imports paresseux des modules lourds
# - Sessions MQTT courtes
# - Purge des modules/instances après usage
# - Réduction des chaînes et des logs

import time
import gc
try:
    import machine
except ImportError:
    import types
    machine = types.SimpleNamespace(reset=lambda: None, deepsleep=lambda ms: None)

# boot peut rester en import global s'il est léger
import boot

def safe_restart():
    boot.log("Redémarrage dans 5 s...")
    time.sleep(5)
    machine.reset()

def _lazy_import(modname, attr=None):
    m = __import__(modname)
    return getattr(m, attr) if attr else m

def _purge_module(modname):
    import sys
    sys.modules.pop(modname, None)
    gc.collect()

def read_and_publish_sensors(mqtt_cfg, iterations=2):
    """
    Lecture séquentielle + publication en sessions courtes MQTT.
    Évite de garder plusieurs drivers en RAM en même temps.
    """
    # Import paresseux de l'abstraction capteurs
    tech_mod = _lazy_import('technique_sensors')
    Techniques = tech_mod.Techniques

    # Crée l'instance puis purge le module pour limiter les refs
    tech = Techniques("config.json")
    del tech_mod
    _purge_module('technique_sensors')

    # Topic de base en bytes
    base_topic = mqtt_cfg.get("topic", "esp/data")
    if isinstance(base_topic, str):
        base_topic = base_topic.encode()

    # Import paresseux du client MQTT (ta version optimisée)
    mqtt_mod = _lazy_import('mqtt_client')
    MQTTHandler = mqtt_mod.MQTTHandler

    for _ in range(iterations):
        gc.collect()
        data = tech.read_all()        # ⚠️ si read_all() importe plusieurs drivers à la fois,
                                      # envisager de lire capteur par capteur pour libérer entre chaque.
        # boot.log(str(data))          # éviter les logs volumineux

        # Session MQTT courte: connect -> publish -> disconnect
        handler = MQTTHandler(mqtt_cfg, verbose=False)
        try:
            if handler.connect():
                # Publie items; évite concaténation de strings
                for item in data:
                    valeur = item["value"]  # dict de mesures
                    # exemple: cle -> base_topic/cle
                    for cle, val in valeur.items():
                        # topic bytes
                        t = base_topic + b'/' + (cle.encode() if isinstance(cle, str) else cle)
                        # payload bytes
                        p = str(val)
                        if isinstance(p, str):
                            p = p.encode()
                        handler._client.publish(t, p)   # on minimise la surface API (évite prints)
                # petite pause si nécessaire
                time.sleep_ms(200)
        except Exception as e:
            # logs compacts
            try:
                boot.log("MQTT publish err: " + str(e))
            except:
                pass
        finally:
            handler.disconnect()
            del handler
            gc.collect()

        # Pause entre cycles
        time.sleep(10)

    # Libère l'instance capteurs et purge
    del tech
    gc.collect()
    # (techniques_sensors déjà purgé après import)

    # Purge module MQTT
    del mqtt_mod, MQTTHandler
    _purge_module('mqtt_client')

def mode_ap(cfg, mqtt_cfg):
    # Import paresseux du Wi-Fi AP
    wifi_utils = _lazy_import('wifi_utils')
    ap = wifi_utils.start_ap(cfg["ap"])
    del wifi_utils
    _purge_module('wifi_utils')

    if ap:
        # Serveur web optionnel — coûte RAM
        ns_mod = _lazy_import('network_setup')
        try:
            ns_mod.start_server(ap, "AP")
        finally:
            del ns_mod
            _purge_module('network_setup')
        read_and_publish_sensors(mqtt_cfg)
    else:
        boot.log("AP KO -> restart")
        safe_restart()

def mode_sta(cfg, mqtt_cfg):
    wifi_utils = _lazy_import('wifi_utils')
    sta = wifi_utils.start_sta(cfg["sta"])
    if not sta:
        boot.log("STA KO -> bascule AP")
        ap = wifi_utils.start_ap(cfg["ap"])
        del wifi_utils
        _purge_module('wifi_utils')
        if ap:
            # Pour ESP8266, éviter de maintenir AP + serveur si RAM critique
            machine.reset()  # relance proprement
        else:
            safe_restart()
    else:
        del wifi_utils
        _purge_module('wifi_utils')
        boot.log("STA OK")
        # Serveur en STA souvent inutile côté ESP8266 (RAM)
        # ns_mod = _lazy_import('network_setup'); ns_mod.start_server(sta, "STA"); ...
        read_and_publish_sensors(mqtt_cfg)

def mode_unknown(cfg, mqtt_cfg):
    boot.log("Mode inconnu: " + str(cfg.get("mode", "UNKNOWN")))
    safe_restart()

MODE_FUNCTIONS = {
    "AP": mode_ap,
    "STA": mode_sta
}

def main():
    cfg = boot.load_config()
    mode = cfg.get("mode","AP").upper()
    boot.log("Mode " + mode)

    # ⚠️ Ne PAS connecter MQTT ici: connecte dans read_and_publish_sensors par cycle.
    # Évite double connexion et RAM inutile.
    mqtt_cfg = cfg["mqtt"]
    boot.log("Démarrage: " + mode)

    fn = MODE_FUNCTIONS.get(mode, mode_unknown)
    try:
        fn(cfg, mqtt_cfg)
    except Exception as e:
        boot.log("Erreur: " + str(e))
    finally:
        # Ici, coupe réseau si nécessaire (libère un peu de RAM/énergie)
        try:
            import network
            sta = network.WLAN(network.STA_IF); ap = network.WLAN(network.AP_IF)
            if sta.active(): sta.active(False)
            if ap.active(): ap.active(False)
        except:
            pass
        time.sleep_ms(200)
        boot.log(str(cfg.get("DEEP_SLEEP_MS", 0)))
        machine.deepsleep(cfg.get("DEEP_SLEEP_MS", 0))

if __name__ == "__main__":
    main()
