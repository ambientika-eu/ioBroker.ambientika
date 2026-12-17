🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · **IT** · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adattatore Ambientika per ioBroker

Adattatore ufficiale per ioBroker delle unità di ventilazione decentralizzata con recupero di calore **Ambientika**. Accedete con indirizzo e-mail e password dell'app Ambientika: l'adattatore trova tutte le unità dell'account, ne mostra i valori e permette di comandarle da ioBroker. Sviluppato e mantenuto da **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Alto Adige, il produttore di Ambientika.

## Stati per ogni unità

- Lettura e scrittura: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` e il pulsante `reset_filter`
- Sola lettura: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` e valori numerici (`*_num`) per i grafici
- Ogni unità è il dispositivo `ambientika.0.<serial>`, con il suo nome dall'app Ambientika.

**Unità accoppiate:** uno Slave funziona con il Master della sua zona. Impostate la modalità di funzionamento sul Master.

## Requisiti

- Le unità sono **configurate nell'app Ambientika** e lì funzionano.

## Installazione

1. In ioBroker Admin aprite **Adattatori**, cercate **Ambientika** e installatelo.
2. Aprite le impostazioni dell'istanza `ambientika.0`, inserite indirizzo e-mail e password dell'app Ambientika e salvate.
3. Le unità compaiono sotto `ambientika.0` entro pochi secondi.

## Con o senza cloud

Con il tipo di connessione **Cloud Ambientika** (predefinito) l'adattatore legge e comanda le unità tramite il cloud Ambientika. Il computer di ioBroker ha bisogno per questo di una connessione a Internet.

Senza cloud, per gli utenti esperti che vogliono essere indipendenti dai nostri server: fate funzionare la [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) in modalità locale con `HA_DISCOVERY_PROFILE=addon` sul vostro broker MQTT e scegliete nell'adattatore il tipo di connessione **Ambientika MQTT Bridge**. Le unità comunicano allora direttamente con il vostro server di casa. Gli stati sotto `ambientika.0.neuracell` restano vuoti in questa modalità.

## Altro

- Questa è la guida breve. Tutte le impostazioni, i valori e la risoluzione dei problemi completa si trovano nella [guida in inglese](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Planimetria con il flusso d'aria:** la [web app Ambientika](https://app.ambientika.it), gratuita, mostra le unità sulla vostra planimetria e l'aria che si muove tra di esse. Si accede con lo stesso account Ambientika.
- Assistenza: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; è un marchio registrato di S&uuml;dwind / Ambientika. In attesa di brevetto.*
