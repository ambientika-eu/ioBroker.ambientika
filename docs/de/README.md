🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · **DE** · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Ambientika-Adapter für ioBroker

Offizieller ioBroker-Adapter für die dezentralen Lüftungsgeräte mit Wärmerückgewinnung von **Ambientika**. Melden Sie sich mit E-Mail-Adresse und Passwort der Ambientika App an: Der Adapter findet alle Geräte des Kontos, zeigt ihre Werte und lässt sie von ioBroker aus steuern. Entwickelt und gepflegt von der **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Südtirol, dem Hersteller von Ambientika.

## Zustände je Gerät

- Lesen und schreiben: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` und die Taste `reset_filter`
- Nur lesen: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` und Zahlenwerte (`*_num`) für Diagramme
- Jedes Gerät ist das Gerät `ambientika.0.<serial>`, mit seinem Namen aus der Ambientika App.

**Gekoppelte Geräte:** Ein Slave läuft mit dem Master seiner Zone. Stellen Sie die Betriebsart am Master ein.

## Voraussetzungen

- Die Geräte sind **in der Ambientika App eingerichtet** und laufen dort.

## Installation

1. In ioBroker Admin **Adapter** öffnen, nach **Ambientika** suchen und installieren.
2. Die Einstellungen der Instanz `ambientika.0` öffnen, E-Mail-Adresse und Passwort der Ambientika App eintragen und speichern.
3. Die Geräte erscheinen nach wenigen Sekunden unter `ambientika.0`.

## Mit oder ohne Cloud

Mit der Verbindungsart **Ambientika Cloud** (Standard) liest und steuert der Adapter die Geräte über die Ambientika Cloud. Der ioBroker-Rechner braucht dafür eine Internetverbindung.

Ohne Cloud, für Power-User, die unabhängig von unseren Servern sein wollen: die [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) im lokalen Modus mit `HA_DISCOVERY_PROFILE=addon` an Ihrem MQTT-Broker betreiben und im Adapter die Verbindungsart **Ambientika MQTT Bridge** wählen. Die Geräte sprechen dann direkt mit Ihrem Heimserver. Die Zustände unter `ambientika.0.neuracell` bleiben in diesem Modus leer.

## Mehr

- Dies ist die Kurzanleitung. Alle Einstellungen, Werte und die vollständige Fehlersuche stehen in der [englischen Anleitung](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Grundriss mit Luftströmung:** Die kostenlose [Ambientika Web-App](https://app.ambientika.it) zeigt die Geräte im eigenen Grundriss und die Luft, die zwischen ihnen strömt. Angemeldet wird mit demselben Ambientika-Konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; ist eine eingetragene Marke von S&uuml;dwind / Ambientika. Zum Patent angemeldet.*
