# Bestehende Installation erweitern

Seit Version v0.15 unterstützt SOLECTRUS die Visualisierung des Stromverbrauchs einer Wärmepumpe. Dazu wird der Stromverbrauch der Wärmepumpe aus dem Hausverbrauch herausgerechnet und separat dargestellt. In der [Live-Demo](https://demo.solectrus.de/heatpump_power/day) ist das zu sehen.

Die Anbindung kann entweder per [MQTT-Collector](https://github.com/solectrus/mqtt-collector) oder per [Shelly-Collector](https://github.com/solectrus/shelly-collector) erfolgen.

Die folgende Anleitung erklärt, wie die Wärmepumpe in eine **bestehende** Installation von SOLECTRUS integriert werden kann und ist eine Zusammenfassung der Ergebnisse aus der [Beta-Testphase](https://github.com/orgs/solectrus/discussions/2861). Sie setzt voraus, dass SOLECTRUS bereits installiert und in Betrieb ist. Für eine Erstinstallation ist es hingegen besser, den [Konfigurator](https://solectrus.de/faq/installation/) zu verwenden.


## 0. MQTT-Broker vorbereiten (nur bei MQTT-Verwendung)

Stelle sicher, dass der Wärmepumpenstromverbrauch per MQTT verfügbar ist. Da das total individuell ist, kann hier keine konkrete Anleitung gegeben werden. Üblicherweise ist ioBroker oder ähnliches zu verwenden.


## 1. MQTT-Collector aktualisieren (nur bei MQTT-Verwendung)

Stelle sicher, dass in der `docker-compose.yml` diese Zeile steht:

```
image: ghcr.io/solectrus/mqtt-collector:latest
```

Wichtig ist das Tag `latest`, so dass die erforderliche Version v0.2.0 (oder neuer) verwendet wird.


Ergänze in der `.env`:

```
MQTT_TOPIC_HEATPUMP_POWER=somewhere/HEATPUMP/POWER
```

Wesentlich ist, das korrekte Topic anzugeben, unter dem der Stromverbrauch der Wärmepumpe zu finden ist. Die Angabe hier ist nur ein Beispiel. Was genau da einzutragen, ist bei jedem individuell verschieden.

Weil diese Anleitung sich auf bestehende Installationen bezieht, entspricht diese Schreibweise der **alten** Konfiguration, also nicht der neuen [Sensor-Konfiguration](https://github.com/solectrus/mqtt-collector/wiki/Konfiguration), die mit Version 0.15 eingeführt wurde.

In der `docker-compose.yml` muss nun unter `services.mqtt-collector.environment` folgende Zeile ergänzt werden:

```
- MQTT_TOPIC_HEATPUMP_POWER
```

Damit wird dem MQTT-Collector-Container die neue Variable bekannt gemacht.

Anschließend muss das neue Docker-Image geholt und dann neu gestartet werden:

```bash
docker compose pull
docker compose up -d
```

Nun beobachte die Logs des MQTT-Collector-Containers. Da sollte jetzt auch der Stromverbrauch der Wärmepumpe auftauchen. Wenn das nicht der Fall sein sollte, bitte nicht weiter machen, sondern erst die Ursache klären und beheben.

Der MQTT-Collector schreibt den Wert in das gleiche _Measurement_ der InfluxDB wie alle anderen Werte. Das ist konfigurierbar. Bitte merke dir, welches _Measurement_ das ist - siehe Variable `INFLUX_MEASUREMENT` bzw. `INFLUX_MEASUREMENT_PV`. Im Folgenden wird davon ausgegangen, dass es `my-pv-measurement` heißt.

Bevor es weitergeht, solltest du nach Möglichkeit prüfen, ob der neue Messwert wirklich in InfluxDB ankommt und im erwarteten _Measurement_/_Field_ steht.


## 2. Shelly-Collector installieren (nur bei Shelly-Verwendung)

In der `docker-compose.yml` muss ein Service für den Shelly-Collector ergänzt werden. Füge folgende Zeilen hinzu, achte dabei auf korrekte Einrückung:

```yaml
  shelly-collector:
    image: ghcr.io/solectrus/shelly-collector:latest
    depends_on:
      influxdb:
        condition: service_healthy
    links:
      - influxdb
    environment:
      - INFLUX_SCHEMA
      - INFLUX_HOST
      - INFLUX_TOKEN=${INFLUX_TOKEN_WRITE}
      - INFLUX_ORG
      - INFLUX_BUCKET
      - INFLUX_PORT
      - INFLUX_MEASUREMENT=${INFLUX_MEASUREMENT_PV}
      - SHELLY_HOST
      - SHELLY_INTERVAL
    restart: unless-stopped
    logging:
      options:
        max-size: "10m"
        max-file: "3"
    labels:
      - 'com.centurylinklabs.watchtower.scope=solectrus'
```

Die Angaben `depends_on` und `links` gehen davon aus, dass InfluxDB im gleichen Docker-Compose-Netzwerk läuft. Das ist bei einer Standard-Installation der Fall. Falls deine InfluxDB woanders laufen sollte (selten!), dann lasse beide Angaben weg.

Das Label dient dazu, dass der Watchtower-Service den Shelly-Collector auch aktualisiert, wenn es eine neue Version gibt. Wenn du Watchtower nicht verwendest, lasse das Label weg.

In der `.env` muss außerdem ergänzt werden:

```
SHELLY_HOST=192.168.xxx.yyy
SHELLY_INTERVAL=5
```

Die IP-Adresse muss natürlich der des Shellys entsprechen. Das Intervall ist der Turnus in Sekunden, mit der der Shelly-Collector den Stromverbrauch abfragt. Sinnvoll ist es, dass die Verbrauchwerte der Wärmepumpe im gleichen Rhythmus abgefragt werden (zumindest nicht langsamer), wie der Hausverbrauch. Da eine exakte Synchronisierung nicht machbar ist, sollte das Intervall klein sein, also im Bereich weniger Sekunden. Ein Intervall von 5 Sekunden funktioniert der Erfahrung nach gut.

Anschließend Docker-Image holen und SOLECTRUS neu starten:

```bash
docker compose pull
docker compose up -d
```

Nun die Logs des Shelly-Collector-Containers beobachten. Da sollte jetzt der Stromverbrauch der Wärmepumpe auftauchen. Wenn das nicht der Fall sein sollte, bitte nicht weiter machen, sondern erst die Ursache klären und beheben.

Der Shelly-Collector schreibt den Wert in das gleiche _Measurement_ der InfluxDB, wie alle anderen Werte. Das ist konfigurierbar, du kannst also auch ein anderes angeben. Du musst dem Dashboard aber mitteilen, in welchem _Measurement_ der Wert zu finden ist. Ich gehe im Folgenden davon aus, dass es `my-pv-measurement` heißt.

Bevor es weitergeht, solltest du nach Möglichkeit prüfen, ob der neue Messwert wirklich in InfluxDB ankommt und im erwarteten _Measurement_/_Field_ steht.


## 3. SOLECTRUS updaten auf neue Version:

In der `docker-compose.yml` muss diese Zeile stehen, was normalerweise immer der Fall ist:

```
image: ghcr.io/solectrus/solectrus:latest
```


In der `.env` ergänzen:

```
INFLUX_SENSOR_HEATPUMP_POWER=my-pv-measurement:heatpump_power
INFLUX_EXCLUDE_FROM_HOUSE_POWER=HEATPUMP_POWER
```

Damit wird festgelegt, dass das Dashboard in der InfluxDB den Stromverbrauch der Wärmepumpe im Measurement "my-pv-measurement" und dort im _Field_ `heatpump_power` findet (im gleichen _Bucket_ wie die anderen Messwerte, die SOLECTRUS anzeigt). Falls dein _Measurement_ anders heißen sollte, musst du es hier anpassen. Außerdem wird der Stromverbrauch der Wärmepumpe aus dem Hausverbrauch herausgerechnet.

In der `docker-compose.yml` unter `services.app.environment` folgende Zeilen ergänzen:

```
- INFLUX_SENSOR_HEATPUMP_POWER
- INFLUX_EXCLUDE_FROM_HOUSE_POWER
```

Damit werden dem App-Container die neuen Variablen bekannt gemacht.

Anschließend SOLECTRUS neu starten:

```
docker compose up -d
```

Jetzt bitte unbedingt die Logs des App-Containers beobachten. Da findet sich beim Start ein paar Warnungen über fehlende Sensoren, die aber vorerst ignoriert werden können. Ansonsten sollte SOLECTRUS wie gewohnt starten.

Langfristig empfehlenswert ist es, die Warnungen zu beheben und vollständig auf die neue Sensor-Konfiguration umzustellen. Welche ENV-Einträge konkret anzulegen sind, wird im Log aufgeführt.


## 4. Fertig

Das war's schon ;-) Wenn alles richtig gemacht wurde, erscheint im SOLECTRUS-Dashboard der Stromverbrauch der Wärmepumpe und der Hausverbrauch reduziert sich entsprechend.
