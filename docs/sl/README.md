🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · **SL**

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adapter Ambientika za ioBroker

Uradni adapter za ioBroker za decentralne prezračevalne naprave z rekuperacijo toplote **Ambientika**. Prijavite se z e-poštnim naslovom in geslom aplikacije Ambientika: adapter najde vse naprave računa, prikaže njihove vrednosti in omogoča upravljanje iz ioBrokerja. Razvija in vzdržuje **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Južna Tirolska, proizvajalec naprav Ambientika.

## Stanja za vsako napravo

- Branje in pisanje: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` in gumb `reset_filter`
- Samo branje: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` in številske vrednosti (`*_num`) za grafe
- Vsaka naprava je naprava `ambientika.0.<serial>`, s svojim imenom iz aplikacije Ambientika.

**Povezane naprave:** Slave deluje z napravo Master svojega območja. Način delovanja nastavite na napravi Master.

## Pogoji

- Naprave so **nastavljene v aplikaciji Ambientika** in tam delujejo.

## Namestitev

1. V ioBroker Admin odprite **Adapters**, poiščite **Ambientika** in namestite adapter.
2. Odprite nastavitve instance `ambientika.0`, vnesite e-poštni naslov in geslo aplikacije Ambientika ter shranite.
3. Naprave se v nekaj sekundah prikažejo pod `ambientika.0`.

## Z oblakom ali brez njega

Z vrsto povezave **Ambientika cloud** (privzeto) adapter naprave bere in upravlja prek oblaka Ambientika. Računalnik z ioBrokerjem za to potrebuje internetno povezavo.

Brez oblaka, za napredne uporabnike, ki želijo biti neodvisni od naših strežnikov: zaženite [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) v lokalnem načinu s `HA_DISCOVERY_PROFILE=addon` na svojem posredniku MQTT in v adapterju izberite vrsto povezave **Ambientika MQTT Bridge**. Naprave nato komunicirajo neposredno z vašim domačim strežnikom. Stanja pod `ambientika.0.neuracell` ostanejo v tem načinu prazna.

## Več

- To so kratka navodila. Vse nastavitve, vrednosti in celotno odpravljanje težav so v [angleških navodilih](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Tloris s tokom zraka:** brezplačna [spletna aplikacija Ambientika](https://app.ambientika.it) prikazuje naprave na vašem tlorisu in zrak, ki se giblje med njimi. Prijavite se z istim računom Ambientika.
- Podpora: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; je registrirana blagovna znamka podjetja S&uuml;dwind / Ambientika. V postopku patentiranja.*
