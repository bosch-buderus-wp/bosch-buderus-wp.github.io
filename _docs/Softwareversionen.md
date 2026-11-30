---
title: "Bosch/Buderus-Wärmepumpen: Firmware und Updates"
headline: "Softwareversionen"
excerpt: "Softwareversionen und Updates für Bosch CS5800/6800i und Buderus WLW176/186i: Was sich geändert hat, wo ihr den Softwarestand findet und wer das Update installiert."
permalink: /docs/sw-versionen/
toc: true
---

Die Bosch CS5800/6800i und Buderus WLW176/186i Wärmepumpen erhalten in unregelmäßigen Abständen neue Softwareversionen für die Inneneinheit, die Außeneinheit und das Bedienfeld.
Leider kann eine neue Softwareversion nicht Over-the-Air installiert werden.
Eine Aktualisierung kann nur durch den Kundendienst vor Ort erfolgen.

Die aktuell installierte Softwareversion kann im Servicemenü unter _Info &rarr; Systemkomponenten_ abgerufen werden.

[![Softwareversion der Außeneinheit](/assets/images/SW-Versionen-Außeneinheit.jpg)](/assets/images/SW-Versionen-Außeneinheit.jpg)

## 5.27

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 23.03.03-5.27 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 23.03.03-5.27 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.07

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> März 2023

Keine weiteren Informationen bekannt

## 5.35

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 23.08.08-5.35 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 23.08.08-5.35 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.07

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> August 2023

Keine weiteren Informationen bekannt

## 7.10.0

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 7.10.0 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 7.10.0 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.09

Verbesserungen:

- **EEBus**:
  Ab dieser Version wird §14a EnWG über EEBus unterstützt.
  Dazu ist aber Buderus MX400 bzw. Bosch K 40 RF zwingend erforderlich.

## 9.6.0 / 9.6.1

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 9.6.0 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 9.6.1 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.10

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> August 2024

Verbesserungen:

- **Stromverbrauchsschätzung**:
  Die Wärmepumpe misst den Stromverbrauch nicht, sondern schätzt ihn anhand des aktuellen Betriebszustands.
  Die Schätzung war in vorigen Softwareversionen sehr ungenau.
  Vor allem bei niedriger Modulation lag der geschätzte Wert mind. 10% über dem realen Wert und somit wurde eine viel zu niedrige Arbeitszahl berechnet.
  In dieser Version wurde die Abschätzung wesentlich verbessert.
  Die Abweichung ist in der Regel kleiner 5% und somit ist auch die berechnete Arbeitszahl nun recht exakt.
- **Kompressorheizung**:
  Die Kompressorheizung (Kurbelgehäuseheizung) bringt den abgekühlten Kompressor im Standby auf Betriebstemperatur.
  In vorigen Softwareversionen wurde die Kompressorheizung automatisch aktiviert, wenn die Kompressortemperatur (TR1) abzüglich der Außenlufteintrittstemperatur (TL2) unter 20 K fiel.
  Das führte oft zu unnötig vielen Aufwärmphasen und einem unnötig hohen Stromverbrauch.
  In dieser Version wurde die Grenze auf 6 K abgesenkt, was die unnötigen Aufwärmphasen und somit auch den Stromverbrauch reduziert.

## 9.10.0 / 9.7.0

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 9.10.0 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 9.7.0 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.10

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> Dezember 2024

Verbesserungen:

- **Abtauen**:
  Im Vergleich zu vorigen Versionen taut die Wärmepumpe nun etwas früher, aber dafür kürzer ab.
  Damit vereist der Verdampfer nicht mehr so stark und die Arbeitszahl wird leicht verbessert.

## 9.12.0 / 9.7.0

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 9.12.0 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 9.7.0 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.12

Verbesserungen:

- **4-Wege-Ventil nach Stromausfall**:
  Bei älteren Versionen der Außeneinheit konnte das 4-Wege-Ventil VR4 nach einem Stromausfall in Mittelstellung verbleiben. Der dadurch entstehende unbeabsichtigte Druckausgleich kann zu den Meldungen [5184, 5161 oder 5162](/docs/fehler/#5161-5162-und-5184-kein-druckaufbau-nach-stromausfall) führen.

## 9.15.0 / 12.11.1

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 9.15.0 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 12.11.1 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.12

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> Oktober 2025

Verbesserungen:

- Aktuelle **Thermische Leistung** als Entität über [ems-esp](/docs/smarthome/ems-esp/) abrufbar.
  Ab dieser Version muss man für sein Smarthome die Wärmeleistung nicht mehr über die Ableitung der Energie berechnen, sondern kann direkt [boiler/hppower](/docs/smarthome/entities#leistung) verwenden.
- **Ladedelta beim WW** kann auf 4K reduziert werden (vorher 6K, Nutzen: Verzögerung zur Effizienzsteigerung)
- **Eingänge** haben umfangreiche Konfigurationsmöglichkeiten für SG-Ready, PV, EMS, ... bekommen
- **Lüfter am Kompressor** (PL3 Gebläse) lässt sich am Gerät anzeigen und per [ems-esp](/docs/smarthome/ems-esp/) als individuelle Entitäten anlegen/auslesen
- **Bypass Abfrage** hinzugefügt
- Anzahl der Stufen beim **Heizprogramm** von 2 auf 4 erhöht

## 9.16.0 / 12.11.1

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 9.16.0 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 12.11.1 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.12

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> Mai 2026

Änderungen noch unbekannt

## 9.17.2 / 12.17.1

{: .notice}
<i class="fa-solid fa-fan" style="color: #646464;"></i> Außeneinheit: 9.17.2 \
<i class="fa-solid fa-mobile-button fa-rotate-180" style="color: #646464;"></i> Inneneinheit: 12.17.1 \
<i class="fa-solid fa-tv" style="color: #646464;"></i> Bedienfeld: 47.12

<i class="fa-solid fa-calendar-days" style="color: #646464;"></i> Juli 2026

Änderungen noch unbekannt
