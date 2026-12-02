---
title: "Wärmepumpe in Home Assistant einbinden"
headline: "Home Assistant"
excerpt: "Bosch CS5800/6800i und Buderus WLW176/186i in Home Assistant einbinden: EMS-ESP mit MQTT sowie Custom Integrations für die lokale API oder die Cloud über HACS."
permalink: /docs/smarthome/ha
toc: true
smarthome_access: [ems-esp-mqtt, local-api, cloud]
---

{% include smarthome-access.html %}

Die folgenden Projekte dienen als Referenzen; darunter findet ihr die ausführliche Anleitung für EMS-ESP.

## Custom Integrations über HACS

{: #custom-integrations}

Diese Community-Projekte lassen sich über HACS beziehungsweise den Marketplace installieren und benötigen kein EMS-ESP-Gateway:

| Integration                                                                                                 | Zugang                                                                                               | Hinweise                                                                                                                                                                                                                                      |
| ----------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [Bosch/Buderus Home Comfort (SoftwareSchmied)](https://github.com/SoftwareSchmied/ha-bosch-buderus-heating) | Inoffizielle Cloud-API (PointT) und [lokale API](/docs/smarthome/local-api), einzeln oder kombiniert | Cloud mit derselben SingleKey ID wie die Bosch/Buderus App, darüber auch die Steuerung. Lokal nur lesend, mit häufiger aktualisierten Werten; bei Cloud-Ausfall zeigt der lokale Zugang weiter Werte und Störungen. Im Marketplace verfügbar. |
| [Bosch K 40 RF / MX400 (luc-ass)](https://github.com/luc-ass/ha-bosch-k40rf)                                | Lokale API (nur lesend)                                                                              | Liest das Gateway im Heimnetz aus; Beta-Projekt, als benutzerdefiniertes Repository installierbar.                                                                                                                                            |
| [Bosch K 40 RF / MX400 (smoki3)](https://github.com/smoki3/ha_bosch_k40rf)                                  | Lokale API (nur lesend)                                                                              | Liest das Gateway im Heimnetz aus; als benutzerdefiniertes Repository installierbar.                                                                                                                                                          |

Über die lokale API ist **nur lesender Zugriff** möglich; Einstellungen lassen sich darüber nicht ändern.
Sowohl die lokale API als auch die Cloud-Verbindung bieten **weniger Entitäten als EMS-ESP**.
Wer den vollen von EMS-ESP unterstützten Funktionsumfang mit zusätzlichen Messwerten, Einstellungen und Kommandos nutzen möchte, sollte [EMS-ESP](/docs/smarthome/ems-esp/) verwenden.
Dafür benötigt ihr zusätzliche Hardware: ein EMS-ESP-Gateway, das mit dem EMS-Bus der Wärmepumpe verbunden wird.

Die lokalen Integrationen setzen ein Bosch K 40 RF oder Buderus MX400 mit Firmware `15.00.01` oder neuer voraus.
Informationen zum lokalen Zugang und zur Token-Erstellung findet ihr unter [Lokale API](/docs/smarthome/local-api).
Die beiden lokalen Projekte sind Alternativen und verwenden dieselbe Integrationskennung; installiert daher nur eines davon.
Den aktuellen Funktionsumfang und die unterstützten Anlagen findet ihr in der jeweiligen Projektbeschreibung.

### HACS und Marketplace

Ab Home Assistant **2026.11** ist HACS laut [HACS-Dokumentation](https://www.hacs.xyz/docs/marketplace/) als **Marketplace** unter _Einstellungen → Marketplace_ eingebaut.
Eine separate HACS-Installation entfällt damit.
Bei Home Assistant **2026.10 oder älter** müsst ihr HACS zunächst nach der [Installationsanleitung](https://www.hacs.xyz/docs/use/download/download/) einrichten.

Sucht anschließend nach der gewünschten Integration.
Falls sie nicht im Katalog enthalten ist, fügt ihre oben verlinkte GitHub-Adresse hinzu:

- Im Marketplace nutzt ihr _Add from link_ und verbindet bei Bedarf euer GitHub-Konto, wie in der [Marketplace-Anleitung](https://next.home-assistant.io/integrations/marketplace/#custom-repositories) beschrieben.
- In HACS öffnet ihr das Drei-Punkte-Menü, wählt _Benutzerdefinierte Repositories_ und fügt die Adresse mit der Kategorie _Integration_ hinzu.

Installiert das Projekt und startet Home Assistant neu, wenn ihr dazu aufgefordert werdet.
Danach öffnet ihr _Einstellungen → Geräte & Dienste → Integration hinzufügen_ und folgt der Einrichtung des jeweiligen Projekts.

## Einbindung mit EMS-ESP

Die folgenden Abschnitte setzen voraus, dass ihr bereits [EMS-ESP](/docs/smarthome/ems-esp/) installiert habt.

### EMS-ESP einrichten

Nach erfolgreicher [Installation](https://www.home-assistant.io/installation) von Home Assistant, erhält man folgenden Onboarding-Screen.

[![Home Assistant Onboarding-Screen](/assets/images/HA-Onboarding.png)](/assets/images/HA-Onboarding.png)

Mit Klick auf _MEIN SMARTHOME ERSTELLEN_ wird man aufgefordert ein Benutzerkonto anzulegen und eine Adresse auszuwählen.
Im nächsten Schritt kann man Home Assistant optionale Telemetriedaten zur Verfügung stellen.
Im letzten Schritt werden Geräte angezeigt, die Home Assistant bereits während der Installation im Heimnetz identifizieren konnte - z.B. Fritzbox und Smart Plugs von Shelly.

Home Assistant kann _ems-esp_ nicht direkt identifizieren.
Dies lässt sich schnell ändern, indem man _Integration hinzufügen_ unter _Einstellungen &rarr; Geräte & Dienste_ auswählt.
In der Anbietersuche gibt man _MQTT_ ein.

[![Home Assistant: MQTT Integration](/assets/images/HA-MQTT.png)](/assets/images/HA-MQTT.png)

Daraufhin öffnet sich ein Dialog, indem man das _offizielle Add-on Mosquitto Mqtt Broker_ installieren kann.
Hat man die MQTT-Integration erfolgreich aufgeschlossen, so erhält man eine Übersicht aller über das MQTT-Discovery identifizierten Geräte:

- ems-esp Boiler = Wärmepumpe
- ems-esp = Gateway Module
- ems-esp Thermostat = Thermostat

Nach Bestätigung gelangt man zurück zur Übersicht, in der nun alle verfügbaren Entitäten dargestellt werden.
Eine Erklärung wichtiger Messwerte und Einstellungen findet ihr in der [Übersicht der EMS-ESP-Entitäten](/docs/smarthome/entities).

[![Home Assistant: Übersicht](/assets/images/HA-Overview.png)](/assets/images/HA-Overview.png)

Ein detailliertere Installationsanleitung kann man auch direkt bei [ems-esp](https://bbqkees-electronics.nl/wiki-archive/gateway/home-assistant-configuration.html) finden.

### Messwerteverlauf visualisieren

Und dann kann es auch schon mit den ersten Messwerten losgehen!
Um die Funktionsweise der Wärmepumpe genauer zu verstehen und die Effizienz zu überwachen, macht es Sinn, sich einige Messwerte grafisch darstellen zu lassen.
Mit Klick auf [_Verlauf_](https://my.home-assistant.io/redirect/history/) im Menü links kann man _Entitäten auswählen_, deren Verlauf man angezeigt bekommen möchte.
Im nachfolgenden Verlauf werden die folgenden Messwerte dargestellt:

- _Boiler Gewählte Vorlauftemperatur_: die gewünschte Vorlauftemperatur, die sich aus der [eingestellten Heizkurve](/docs/einstellungen#heizkurve) und der Außentemperatur ergibt.
  Im dargestellten Beispiel lag die Außentemperatur bei -2..-4 °C und die Sollvorlauftemperatur bei 32..35 °C.
- _Boiler Aktuelle Vorlauftemperatur_: die reale Vorlauftemperatur, die wie im Diagramm zu sehen um die gewählte Vorlauftemperatur schwingt.
  Die Ausreißer nach unten sind [Abtauvorgänge](/docs/technischer-aufbau/#abtauvorgang), da die Luftfeuchtigkeit bei ca. 90% lag.

[![Verlauf von Messwerten](/assets/images/HA-History_FlowTemp.png)](/assets/images/HA-History_FlowTemp.png)

[![Diesen Verlauf direkt in Home Assistant öffnen](https://my.home-assistant.io/badges/history.svg "Diesen Verlauf direkt in Home Assistant öffnen")](http://homeassistant.local:8123/history?entity_id=sensor.boiler_curflowtemp%2Cnumber.boiler_selflowtemp)

### Arbeitszahl/COP mit Helfer-Entitäten

Interessante Einsicht in die Effizienz der Anlage bietet insbesondere die Arbeitszahl, die manchmal auch als COP bezeichnet wird.
Die Arbeitszahl ist nicht direkt über _ems-esp_ verfügbar, kann aber einfach eingerichtet werden.
Die Arbeitszahl ist der Quotient aus der thermischen Leistungsabgabe _Q_ und der elektrischen Leistungsaufnahme _P_.
Zur Berechnung benötigt man 3 [Helfer-Entitäten](https://my.home-assistant.io/redirect/helpers/):

<figure class="third">
  <a href="/assets/images/HA-Helper_PowerTotal.png">
  <img src="/assets/images/HA-Helper_PowerTotal.png" alt="Helfer Entität für aktuelle thermische Leistungsabgabe"></a>
  <a href="/assets/images/HA-Helper_PowerConsTotal.png">
  <img src="/assets/images/HA-Helper_PowerConsTotal.png" alt="Helfer Entität für aktuelle elektrische Leistungsaufnahme"></a>
  <a href="/assets/images/HA-Helper_Arbeitszahl.png">
  <img src="/assets/images/HA-Helper_Arbeitszahl.png" alt="Helfer Entität für aktuelle Arbeitszahl"></a>
</figure>

1. **Thermische Leistungsabgabe** als _Ableitungssensor_ der thermischen Energie
   - Art: Helfer &rarr; Ableitungssensor
   - Name: _boiler_powertotal_
   - Eingangssensor: _ems-esp Boiler Gesamtenergie_
   - Genauigkeit: _2_ decimals
   - Zeitfenster: mindestens _10 Minuten_, um die Messungenauigkeit etwas zu glätten
   - Zeiteinheit: _Stunden_
2. **Elektrische Leistungsaufnahme** als _Ableitungssensor_ der elektrischen Energie
   - Art: Helfer &rarr; Ableitungssensor
   - Name: _boiler_powerconstotal_
   - Eingangssensor: _ems-esp Boiler Gesamtmessung_
   - Genauigkeit: _2_ decimals
   - Zeitfenster: mindestens _10 Minuten_, um die Messungenauigkeit etwas zu glätten
   - Zeiteinheit: _Stunden_
3. **Arbeitszahl** als _Template für einen Sensor_
   - Art: Helfer &rarr; Template &rarr; Template für einen Sensor
   - Name: _boiler_az_
   - Zustandstemplate:
     {% raw %}
     ```jinja
     {% set q = states('sensor.boiler_powertotal') | float %}
     {% set p = states('sensor.boiler_powerconstotal') | float %}
     {% if q >= 0 and p > 0 %}
     {{ (q / p) | round(2) }}
     {% else %}
       0
     {% endif %}
     ```
     {% endraw %}
   - Geräteklasse: _Leistungsfaktor_
   - Gerät: _ems-esp Boiler_

Wie bereits oben für den Vorlauf beschrieben, können wir die 3 neuen Helfer-Entitäten auch über einen frei wählbaren Zeitraum im Verlauf betrachten:

[![Verlauf von Messwerten](/assets/images/HA-History_Arbeitszahl.png)](/assets/images/HA-History_Arbeitszahl.png)

[![Diesen Verlauf direkt in Home Assistant öffnen](https://my.home-assistant.io/badges/history.svg "Diesen Verlauf direkt in Home Assistant öffnen")](http://homeassistant.local:8123/history?entity_id=sensor.boiler_powerconstotal%2Csensor.boiler_powertotal%2Csensor.boiler_az)

Das Diagramm zeigt die 3 Helfer-Entitäten bei -5 °C Außentemperatur.
Die elektrische Leistungsaufnahme schwankt zwischen 530 W und 1600 W.
Mit Hilfe der Umgebungswärme werden daraus zwischen 2000 W und 4700 W gewonnen.
Die Arbeitszahl liegt bei ca. 3 im Normalbetrieb, und fällt stark ab, wenn der Abtauvorgang einsetzt, da thermische Energie zum Abtauen "verloren" geht.

Vermutlich wollt ihr aber nicht nur die aktuelle Arbeitszahl sehen, sondern diese auch über die gesamte Laufzeit eurer Wärmepumpe auswerten.
Dazu legt ihr euch einfach eine weitere Helfer-Entität für die **Jahresarbeitszahl** an:

- Art: Helfer &rarr; Template &rarr; Template für einen Sensor
- Name: _boiler_jaz_
- Zustandstemplate:
  {% raw %}
  ```jinja
  {% set q = states('sensor.boiler_nrgsupptotal') | float %}
  {% set p = states('sensor.boiler_nrgconstotal') | float %}
  {% if q >= 0 and p > 0 %}
  {{ (q / p) | round(2) }}
  {% else %}
    0
  {% endif %}
  ```
  {% endraw %}
- Geräteklasse: _Leistungsfaktor_
- Gerät: _ems-esp Boiler_

### Fehler am Ableitungssensor beheben

Solange die Wärmepumpe läuft und sich dadurch _ems-esp Boiler Gesamtenergie_ über die Zeit ändert, funktionieren die Helfer-Entitäten wie erwartet.
Ist die Wärmepumpe jedoch aus, erfolgt keine Veränderung der _ems-esp Boiler Gesamtenergie_ mehr.
In diesem Fall würde man erwarten, dass der oben erstellte Ableitungssensor _boiler_powertotal_ für die Leistungsabgabe 0 kW ausgibt und die daraus berechnete Arbeitszahl 0 ist.
Jedoch reicht Home Assistant jegliche Aktualisierungen bei gleichbleibendem Wert nicht weiter.
Dies führt leider dazu, dass der Ableitungssensor nicht aktualisiert wird und dadurch dessen Wert niemals 0 kW erreicht und die Arbeitszahl fälschlicherweise in die Höhe schnellt.

Abhilfe hierfür schafft eine erzwungene Aktualisierung (_force_update_) mittels folgender Automation.
Dazu öffnet man _Einstellungen &rarr; Automationen & Szenen_ und wählt dann unten rechts _AUTOMATION ERSTELLEN_ und _Neue Automation erstellen_ aus.
Dann klickt man oben rechts auf die 3 Punkte und drückt auf _In YAML bearbeiten_ und fügt die folgende Konfiguration in das Textfeld ein:

{% raw %}

```yaml
alias: "WP MQTT: Set force_update on boiler_nrgtotal if missing"
description: >-
  This automation adds 'force_update: true' to the discovery message of
  'boiler_nrgtotal' when the flag is missing or false, preserving all other
  content.
triggers:
  - topic: homeassistant/sensor/ems-esp/boiler_nrgtotal/config
    trigger: mqtt
conditions:
  - condition: template
    value_template: >
      {% set payload = trigger.payload | from_json %} {{ not
      payload.get('force_update', False) }}
    enabled: true
    alias: Only if force_update flag is false or missing entirely
actions:
  - data:
      topic: homeassistant/sensor/ems-esp/boiler_nrgtotal/config
      payload: >
        {% set payload = trigger.payload | from_json %}{{ dict(payload,
        force_update=true) | to_json }}
      retain: false
    action: mqtt.publish
    enabled: true
mode: single
```

{% endraw %}

Nach dem _Speichern_ wird automatisch _force_update_ für _boiler_nrgtotal_ aktiviert und sowohl die Helfer-Entität für die Leistungsabgabe als auch die Arbeitszahl funktionieren wie erwartet - auch wenn die Wärmepumpe aus ist.

### Wärmepumpen Dashboard

Um auf einen Blick alle relevanten Messwerte zu erhalten, empfiehlt es sich im nächsten Schritt ein Dashboard zu erstellen.
Ein einfaches Dashboard für die Wärmepumpe sieht beispielsweise so aus:

[![Einfaches Home Assistant Dashboard](/assets/images/HA-SimpleDashboard.png)](/assets/images/HA-SimpleDashboard.png)

Die Konfiguration für dieses Dashboard findet ihr hier: [https://github.com/bosch-buderus-wp/home-assistant/blob/main/dashboards/simple-dashboard.yaml](https://github.com/bosch-buderus-wp/home-assistant/blob/main/dashboards/simple-dashboard.yaml).
Um die Konfiguration zu übernehmen, erstellt euch einfach ein neues Dashboard in der Dashboard-Übersicht:

[![Dashboard-Übersicht anzeigen](https://my.home-assistant.io/badges/lovelace_dashboards.svg "Dashboard-Übersicht anzeigen")](https://my.home-assistant.io/redirect/lovelace_dashboards/)

und klickt dann oben rechts auf den Stift, dann auf die 3 Punkte und dann auf _Raw-Konfigurationseditor_.
Dort könnt ihr dann die Konfiguration reinkopieren, speichern und das Dashboard direkt nutzen.

Für die Darstellung und Bedienung gibt es auch diese Community-Projekte:

- [Heatpump Hydraulic Card](https://github.com/Sturmi77/heatpump-hydraulic-card) zeigt ein animiertes Hydraulikschema im Dashboard und bietet eine Voreinstellung für Bosch/Buderus mit EMS-ESP.
- [EMS-ESP-Manager](https://github.com/Sascha883/EMS-ESP-Manager) ergänzt Home Assistant um ein Bedienpanel mit Heizungs-, Warmwasser- und Energieübersicht sowie Einstellmöglichkeiten über EMS-ESP.

Installation und Voraussetzungen findet ihr in den jeweiligen Projektbeschreibungen.
