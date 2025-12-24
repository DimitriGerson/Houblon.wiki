Voici la classe mqtt_client refaite en prenant en compte l'utilisation de lazy import


# mqtt_client.py — version optimisée pour MicroPython/ESP8266
# Objectif: RAM/flash minimales, fiabilité, sessions courtes.

class MQTTHandler:
    def __init__(self, config, verbose=False):
        self.server = config["server"]
        self.port = config.get("port", 1883)
        self.client_id = config.get("client_id", "esp8266")
        self.topic = config.get("topic", b"esp/data")
        if isinstance(self.topic, str):
            self.topic = self.topic.encode()
        self.user = config.get("user", None)
        self.password = config.get("password", None)
        self._client = None
        self._verbose = verbose

    def _log(self, *a):
        if self._verbose:
            try:
                print(*a)
            except:
                pass

    def connect(self):
        # import paresseux pour réduire le pic RAM à l'import du module entier
        from umqtt.simple import MQTTClient
        self._client = MQTTClient(
            client_id=self.client_id,
            server=self.server,
            port=self.port,
            user=self.user,
            password=self.password,
            keepalive=30,
        )
        try:
            self._client.connect()
            self._log("MQTT: connected")
            return True
        except Exception as e:
            self._log("MQTT: connect error", e)
            # libère l'instance si échec
            try:
                self._client = None
            except:
                pass
            return False

    def publish(self, data):
        # data: bytes|str|dict — dict -> ujson
        if self._client is None:
            if not self.connect():
                return False
        try:
            if isinstance(data, dict):
                import ujson as json  # MicroPython-friendly
                data = json.dumps(data)
            if isinstance(data, str):
                data = data.encode()
            self._client.publish(self.topic, data)
            self._log("MQTT: published")
            return True
        except Exception as e:
            self._log("MQTT: publish error", e)
            return False

    def disconnect(self):
        c = self._client
        self._client = None
        if c is not None:
            try:
                c.disconnect()
            except:
                pass

    # session courte pratique (connect→publish→disconnect)
    def publish_once(self, data):
        ok = False
        try:
            if self.connect():
                ok = self.publish(data)
        finally:
            self.disconnect()
        return ok


Il faut ensuite utiliser la compression
mpy-cross -O3 --march=xtensa mqtt_client.py
