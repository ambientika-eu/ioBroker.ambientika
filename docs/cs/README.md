🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · **CS** · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adaptér Ambientika pro ioBroker

Oficiální adaptér ioBroker pro decentrální větrací jednotky s rekuperací tepla **Ambientika**. Přihlaste se e-mailovou adresou a heslem aplikace Ambientika: adaptér najde všechny jednotky účtu, zobrazí jejich hodnoty a umožní je ovládat z ioBroker. Vyvíjí a spravuje **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Jižní Tyrolsko, výrobce Ambientika.

## Stavy pro každou jednotku

- Čtení a zápis: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` a tlačítko `reset_filter`
- Pouze čtení: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` a číselné hodnoty (`*_num`) pro grafy
- Každá jednotka je zařízení `ambientika.0.<serial>`, se svým názvem z aplikace Ambientika.

**Spřažené jednotky:** Slave běží s Masterem své zóny. Provozní režim nastavujte na Masteru.

## Předpoklady

- Jednotky jsou **nastavené v aplikaci Ambientika** a fungují v ní.

## Instalace

1. V ioBroker Admin otevřete **Adapters**, vyhledejte **Ambientika** a adaptér nainstalujte.
2. Otevřete nastavení instance `ambientika.0`, zadejte e-mailovou adresu a heslo aplikace Ambientika a uložte.
3. Jednotky se během několika sekund objeví pod `ambientika.0`.

## S cloudem nebo bez něj

S typem připojení **Ambientika cloud** (výchozí) adaptér čte a ovládá jednotky přes cloud Ambientika. Počítač s ioBroker k tomu potřebuje připojení k internetu.

Bez cloudu, pro pokročilé uživatele, kteří chtějí být nezávislí na našich serverech: provozujte [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) v lokálním režimu s `HA_DISCOVERY_PROFILE=addon` na svém MQTT brokeru a v adaptéru zvolte typ připojení **Ambientika MQTT Bridge**. Jednotky pak komunikují přímo s vaším domácím serverem. Stavy pod `ambientika.0.neuracell` zůstávají v tomto režimu prázdné.

## Další

- Toto je stručný návod. Všechna nastavení, hodnoty a úplné řešení potíží najdete v [anglickém návodu](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Půdorys s prouděním vzduchu:** bezplatná [webová aplikace Ambientika](https://app.ambientika.it) ukazuje jednotky na vašem vlastním půdorysu a vzduch, který mezi nimi proudí. Přihlašuje se stejným účtem Ambientika.
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; je registrovaná ochranná známka společnosti S&uuml;dwind / Ambientika. Podána patentová přihláška.*
