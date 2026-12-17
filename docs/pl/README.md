🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · **PL** · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adapter Ambientika dla ioBroker

Oficjalny adapter ioBroker dla zdecentralizowanych urządzeń wentylacyjnych z odzyskiem ciepła **Ambientika**. Zaloguj się adresem e-mail i hasłem aplikacji Ambientika: adapter znajduje wszystkie urządzenia konta, pokazuje ich wartości i pozwala sterować nimi z ioBroker. Opracowane i utrzymywane przez **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Południowy Tyrol, producenta Ambientika.

## Stany dla każdego urządzenia

- Odczyt i zapis: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` oraz przycisk `reset_filter`
- Tylko odczyt: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` oraz wartości liczbowe (`*_num`) do wykresów
- Każde urządzenie to urządzenie `ambientika.0.<serial>`, ze swoją nazwą z aplikacji Ambientika.

**Urządzenia sprzężone:** Slave pracuje z Masterem swojej strefy. Tryb pracy ustawia się na Masterze.

## Wymagania

- Urządzenia są **skonfigurowane w aplikacji Ambientika** i tam działają.

## Instalacja

1. W ioBroker Admin otwórz **Adaptery**, wyszukaj **Ambientika** i zainstaluj adapter.
2. Otwórz ustawienia instancji `ambientika.0`, wpisz adres e-mail i hasło aplikacji Ambientika i zapisz.
3. Urządzenia pojawią się pod `ambientika.0` w ciągu kilku sekund.

## Z chmurą lub bez

Przy rodzaju połączenia **Chmura Ambientika** (domyślnie) adapter odczytuje urządzenia i steruje nimi przez chmurę Ambientika. Komputer z ioBroker potrzebuje do tego połączenia z internetem.

Bez chmury, dla zaawansowanych użytkowników, którzy chcą być niezależni od naszych serwerów: uruchom [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) w trybie lokalnym z `HA_DISCOVERY_PROFILE=addon` na swoim brokerze MQTT i wybierz w adapterze rodzaj połączenia **Ambientika MQTT Bridge**. Urządzenia komunikują się wtedy bezpośrednio z Twoim serwerem domowym. Stany pod `ambientika.0.neuracell` pozostają w tym trybie puste.

## Więcej

- To jest skrócona instrukcja. Wszystkie ustawienia, wartości i pełne rozwiązywanie problemów znajdują się w [instrukcji po angielsku](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Rzut mieszkania z przepływem powietrza:** bezpłatna [aplikacja internetowa Ambientika](https://app.ambientika.it) pokazuje urządzenia na Twoim własnym rzucie i powietrze przepływające między nimi. Logowanie odbywa się tym samym kontem Ambientika.
- Wsparcie: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; jest zastrzeżonym znakiem towarowym S&uuml;dwind / Ambientika. Zgłoszono do opatentowania.*
