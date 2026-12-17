🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · **DA** · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Ambientika-adapter til ioBroker

Officiel ioBroker-adapter til **Ambientikas** decentrale ventilationsenheder med varmegenvinding. Log ind med e-mailadresse og adgangskode til Ambientika-appen: adapteren finder alle kontoens enheder, viser deres værdier og lader dig styre dem fra ioBroker. Udviklet og vedligeholdt af **Südwind GmbH** (SUEDWIND S.R.L.), Eppan, Sydtyrol, producenten af Ambientika.

## Tilstande pr. enhed

- Læse og skrive: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` og knappen `reset_filter`
- Kun læse: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` og talværdier (`*_num`) til diagrammer
- Hver enhed er enheden `ambientika.0.<serial>`, med sit navn fra Ambientika-appen.

**Koblede enheder:** en Slave kører sammen med zonens Master. Indstil driftstilstanden på Masteren.

## Forudsætninger

- Enhederne er **sat op i Ambientika-appen** og virker der.

## Installation

1. Åbn **Adapters** i ioBroker Admin, søg efter **Ambientika**, og installer adapteren.
2. Åbn indstillingerne for instansen `ambientika.0`, angiv e-mailadresse og adgangskode til Ambientika-appen, og gem.
3. Enhederne vises under `ambientika.0` inden for få sekunder.

## Med eller uden cloud

Med forbindelsestypen **Ambientika cloud** (standard) læser og styrer adapteren enhederne via Ambientika-clouden. ioBroker-computeren skal have en internetforbindelse til det.

Uden cloud, til avancerede brugere, der vil være uafhængige af vores servere: kør [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) i lokal tilstand med `HA_DISCOVERY_PROFILE=addon` på din MQTT-broker, og vælg forbindelsestypen **Ambientika MQTT Bridge** i adapteren. Enhederne kommunikerer så direkte med din hjemmeserver. Tilstandene under `ambientika.0.neuracell` forbliver tomme i denne tilstand.

## Mere

- Dette er den korte vejledning. Alle indstillinger, værdier og den fulde fejlfinding står i den [engelske vejledning](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Plantegning med luftstrøm:** den gratis [Ambientika-webapp](https://app.ambientika.it) viser enhederne på din egen plantegning og luften, der bevæger sig mellem dem. Du logger ind med den samme Ambientika-konto.
- Support: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; er et registreret varemærke tilhørende S&uuml;dwind / Ambientika. Patentanmeldt.*
