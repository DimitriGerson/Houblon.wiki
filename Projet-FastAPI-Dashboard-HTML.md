✅ Arborescence du projet

iot-dashboard/  
├── app.py                # API FastAPI  
├── requirements.txt      # Dépendances  
├── dashboard/  
│   └── index.html        # Front HTML/JS  
└── mqtt_data.db          # Base SQLite (déjà créée par ton script)  


✅ 1. Fichier requirements.txt  
```txt 
fastapi  
uvicorn  
paho-mqtt  
chart.js  
```

Installation :
```shell
pip install -r requirements.txtAfficher plus de lignes
```

✅ 2. Fichier app.py
```python 
#!/usr/bin/env python3
import asyncio
import threading
import time
import sqlite3
from fastapi import FastAPI, WebSocket
from fastapi.responses import FileResponse
from fastapi.staticfiles import StaticFiles
from paho.mqtt import client as mqtt

app = FastAPI(title="IoT Dashboard API")

# Cache des dernières valeurs MQTT
latest_values = {}
clients = set()

DB_PATH = "mqtt_data.db"
MQTT_HOST = "localhost"
MQTT_PORT = 1883

# --- MQTT ---
def on_connect(c, u, f, rc):
    print("[MQTT] Connecté")
    c.subscribe(("capteurs/#", 1))

def on_message(c, u, msg):
    payload = msg.payload.decode("utf-8", "replace")
    envelope = {"topic": msg.topic, "payload": payload, "ts": int(time.time())}
    latest_values[msg.topic] = envelope
    # Push aux clients WebSocket
    for ws in list(clients):
        asyncio.get_event_loop().create_task(ws.send_json(envelope))

def start_mqtt():
    cli = mqtt.Client("fastapi-subscriber")
    cli.on_connect = on_connect
    cli.on_message = on_message
    cli.connect(MQTT_HOST, MQTT_PORT, 60)
    cli.loop_forever()

@app.on_event("startup")
def startup():
    threading.Thread(target=start_mqtt, daemon=True).start()

# --- REST ---
@app.get("/messages")
def list_messages(limit: int = 50):
    conn = sqlite3.connect(DB_PATH)
    conn.row_factory = sqlite3.Row
    rows = conn.execute("SELECT topic, payload_text, ts FROM mqtt_messages ORDER BY ts DESC LIMIT ?", (limit,)).fetchall()
    conn.close()
    return {"count": len(rows), "items": [dict(r) for r in rows]}

@app.get("/last")
def last(topic: str):
    return latest_values.get(topic, {"error": "Topic inconnu"})

# --- WebSocket ---
@app.websocket("/ws")
async def ws_endpoint(ws: WebSocket):
    await ws.accept()
    clients.add(ws)
    try:
        while True:
            await asyncio.sleep(30)
            await ws.send_json({"type": "ping", "ts": int(time.time())})
    except:
        clients.remove(ws)

# --- Dashboard statique ---
app.mount("/", StaticFiles
```
Lancer :
```shell
uvicorn app:app --host 0.0.0.0 --port 8000
```

✅ 3. Fichier dashboard/index.html
```html

<!doctype html>
<html lang="fr">
<head>
<meta charset="utf-8">
<title>IoT Dashboard</title>
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
<style>
body { font-family: Arial; margin: 20px; }
#log { white-space: pre; background: #f4f4f4; padding: 10px; height: 150px; overflow-y: scroll; }
canvas { max-width: 600px; }
</style>
</head>
<body>
<h1>Tableau de bord IoT</h1>
<h2>Dernières mesures</h2>
<div id="log"></div>
<h2>Graphique</h2>
<canvas id="chart"></canvas>

<script>
const logDiv = document.getElementById("log");
const log = (m) => { logDiv.textContent += m + "\n"; logDiv.scrollTop = logDiv.scrollHeight; };

// Graphique Chart.js
const ctx = document.getElementById('chart').getContext('2d');
const chart = new Chart(ctx, {
    type: 'line',
    data: { labels: [], datasets: [{ label: 'Température', data: [], borderColor: 'blue', fill: false }] },
    options: { scales: { y: { beginAtZero: false } } }
});

// Charger l'historique
fetch("/messages?limit=20")
.then(r => r.json())
.then(data => {
    data.items.reverse().forEach(item => {
        log(`[${item.topic}] ${item.payload_text}`);
        if(item.topic.includes("temperature")) {
            chart.data.labels.push(new Date(item.ts*1000).toLocaleTimeString());
            chart.data.datasets[0].data.push(parseFloat(item.payload_text));
        }
    });
    chart.update();
});

// WebSocket temps réel
const ws = new WebSocket(`ws://${location.host}/ws`);
ws.onopen = () => log("WebSocket connecté");
ws.onmessage = (ev) => {
    const msg = JSON.parse(ev.data);
    if(msg.type === "ping") return;
    log(`[LIVE] ${msg.topic}: ${msg.payload}`);
    if(msg.topic.includes("temperature")) {
        chart.data.labels.push(new Date(msg.ts*1000).toLocaleTimeString());
        chart.data.datasets[0].data.push(parseFloat(msg.payload));
        if(chart.data.labels.length > 20) {
            chart.data.labels.shift();
            chart.data.datasets[0].data.shift();
        }
               chart.update();
    }
};
</script>
</body>
```

✅ Résultat  

Accède à http://localhost:8000 → tableau + graphique.  
Historique via /messages (BDD SQLite).  
Temps réel via /ws (WebSocket).  
Dernières valeurs MQTT via /last.  