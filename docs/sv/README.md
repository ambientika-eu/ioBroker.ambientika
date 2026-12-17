🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · **SV** · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Ambientika-adapter för ioBroker

Officiell ioBroker-adapter för **Ambientikas** decentrala ventilationsaggregat med värmeåtervinning. Logga in med e-postadress och lösenord för Ambientika-appen: adaptern hittar alla aggregat i kontot, visar deras värden och låter dig styra dem från ioBroker. Utvecklad och underhållen av **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Sydtyrolen, tillverkaren av Ambientika.

## Tillstånd per aggregat

- Läsa och skriva: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` och knappen `reset_filter`
- Endast läsa: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` och talvärden (`*_num`) för diagram
- Varje aggregat är enheten `ambientika.0.<serial>`, med sitt namn från Ambientika-appen.

**Kopplade aggregat:** en Slave arbetar tillsammans med zonens Master. Ställ in driftläget på Mastern.

## Förutsättningar

- Aggregaten är **konfigurerade i Ambientika-appen** och fungerar där.

## Installation

1. Öppna **Adapters** i ioBroker Admin, sök efter **Ambientika** och installera adaptern.
2. Öppna inställningarna för instansen `ambientika.0`, ange e-postadress och lösenord för Ambientika-appen och spara.
3. Aggregaten visas under `ambientika.0` inom några sekunder.

## Med eller utan moln

Med anslutningstypen **Ambientika cloud** (standard) läser och styr adaptern aggregaten via Ambientikas moln. ioBroker-datorn behöver en internetanslutning för det.

Utan moln, för avancerade användare som vill vara oberoende av våra servrar: kör [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) i lokalt läge med `HA_DISCOVERY_PROFILE=addon` på din MQTT-broker och välj anslutningstypen **Ambientika MQTT Bridge** i adaptern. Aggregaten kommunicerar då direkt med din hemserver. Tillstånden under `ambientika.0.neuracell` förblir tomma i det här läget.

## Mer

- Det här är den korta guiden. Alla inställningar, värden och den fullständiga felsökningen finns i den [engelska guiden](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Planritning med luftflöde:** den kostnadsfria [Ambientika-webbappen](https://app.ambientika.it) visar aggregaten på din egen planritning och luften som rör sig mellan dem. Du loggar in med samma Ambientika-konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; är ett registrerat varumärke som tillhör S&uuml;dwind / Ambientika. Patentsökt.*
