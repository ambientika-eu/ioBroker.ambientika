🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · **NL** · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Ambientika-adapter voor ioBroker

Officiële ioBroker-adapter voor de decentrale ventilatie-units met warmteterugwinning van **Ambientika**. Meld u aan met het e-mailadres en wachtwoord van de Ambientika-app: de adapter vindt alle units van het account, toont hun waarden en laat u ze vanuit ioBroker besturen. Ontwikkeld en onderhouden door **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Zuid-Tirol, de fabrikant van Ambientika.

## Toestanden per unit

- Lezen en schrijven: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` en de knop `reset_filter`
- Alleen lezen: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` en getalwaarden (`*_num`) voor grafieken
- Elke unit is het apparaat `ambientika.0.<serial>`, met zijn naam uit de Ambientika-app.

**Gekoppelde units:** een Slave werkt met de Master van zijn zone. Stel de bedrijfsmodus in op de Master.

## Voorwaarden

- De units zijn **ingesteld in de Ambientika-app** en werken daar.

## Installatie

1. Open in ioBroker Admin **Adapters**, zoek naar **Ambientika** en installeer de adapter.
2. Open de instellingen van de instantie `ambientika.0`, vul het e-mailadres en wachtwoord van de Ambientika-app in en sla op.
3. De units verschijnen binnen enkele seconden onder `ambientika.0`.

## Met of zonder cloud

Met het verbindingstype **Ambientika-cloud** (standaard) leest en bestuurt de adapter de units via de Ambientika-cloud. De ioBroker-computer heeft daarvoor een internetverbinding nodig.

Zonder cloud, voor gevorderde gebruikers die onafhankelijk van onze servers willen zijn: laat de [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) in de lokale modus met `HA_DISCOVERY_PROFILE=addon` op uw MQTT-broker draaien en kies in de adapter het verbindingstype **Ambientika MQTT Bridge**. De units communiceren dan rechtstreeks met uw thuisserver. De toestanden onder `ambientika.0.neuracell` blijven in deze modus leeg.

## Meer

- Dit is de korte handleiding. Alle instellingen, waarden en de volledige probleemoplossing staan in de [Engelse handleiding](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Plattegrond met luchtstroom:** de gratis [Ambientika-webapp](https://app.ambientika.it) toont de units op uw eigen plattegrond en de lucht die ertussen stroomt. U meldt zich aan met hetzelfde Ambientika-account.
- Ondersteuning: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; is een geregistreerd handelsmerk van S&uuml;dwind / Ambientika. Patent aangevraagd.*
