🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · **FR** · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adaptateur Ambientika pour ioBroker

Adaptateur officiel pour ioBroker des unités de ventilation décentralisée avec récupération de chaleur **Ambientika**. Connectez-vous avec l'adresse e-mail et le mot de passe de l'application Ambientika : l'adaptateur trouve toutes les unités du compte, affiche leurs valeurs et permet de les commander depuis ioBroker. Développé et maintenu par **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tyrol du Sud, le fabricant d'Ambientika.

## États par unité

- Lecture et écriture : `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` et le bouton `reset_filter`
- Lecture seule : `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` et des valeurs numériques (`*_num`) pour les graphiques
- Chaque unité est l'appareil `ambientika.0.<serial>`, avec son nom de l'application Ambientika.

**Unités couplées :** un Slave fonctionne avec le Master de sa zone. Réglez le mode de fonctionnement sur le Master.

## Prérequis

- Les unités sont **configurées dans l'application Ambientika** et y fonctionnent.

## Installation

1. Dans ioBroker Admin, ouvrez **Adaptateurs**, recherchez **Ambientika** et installez-le.
2. Ouvrez les réglages de l'instance `ambientika.0`, saisissez l'adresse e-mail et le mot de passe de l'application Ambientika et enregistrez.
3. Les unités apparaissent sous `ambientika.0` en quelques secondes.

## Avec ou sans cloud

Avec le type de connexion **Cloud Ambientika** (par défaut), l'adaptateur lit et commande les unités via le cloud Ambientika. L'ordinateur ioBroker a besoin pour cela d'une connexion Internet.

Sans cloud, pour les utilisateurs avancés qui veulent être indépendants de nos serveurs : faites fonctionner l'[Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) en mode local avec `HA_DISCOVERY_PROFILE=addon` sur votre broker MQTT et choisissez dans l'adaptateur le type de connexion **Ambientika MQTT Bridge**. Les unités communiquent alors directement avec votre serveur domestique. Les états sous `ambientika.0.neuracell` restent vides dans ce mode.

## En savoir plus

- Ceci est le guide abrégé. Tous les réglages, toutes les valeurs et le dépannage complet se trouvent dans le [guide en anglais](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Plan avec le flux d'air :** l'[application web Ambientika](https://app.ambientika.it), gratuite, montre les unités sur votre propre plan et l'air qui circule entre elles. On s'y connecte avec le même compte Ambientika.
- Assistance : info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; est une marque déposée de S&uuml;dwind / Ambientika. Brevet en instance.*
