🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · **ES** · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · [PT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pt/README.md) · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adaptador Ambientika para ioBroker

Adaptador oficial para ioBroker de los equipos de ventilación descentralizada con recuperación de calor **Ambientika**. Inicie sesión con el correo electrónico y la contraseña de la app Ambientika: el adaptador encuentra todos los equipos de la cuenta, muestra sus valores y permite controlarlos desde ioBroker. Desarrollado y mantenido por **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tirol del Sur, el fabricante de Ambientika.

## Estados por equipo

- Lectura y escritura: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` y el botón `reset_filter`
- Solo lectura: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` y valores numéricos (`*_num`) para gráficos
- Cada equipo es el dispositivo `ambientika.0.<serial>`, con su nombre de la app Ambientika.

**Equipos acoplados:** un Slave funciona con el Master de su zona. Ajuste el modo de funcionamiento en el Master.

## Requisitos

- Los equipos están **configurados en la app Ambientika** y funcionan allí.

## Instalación

1. En ioBroker Admin abra **Adaptadores**, busque **Ambientika** e instálelo.
2. Abra los ajustes de la instancia `ambientika.0`, introduzca el correo electrónico y la contraseña de la app Ambientika y guarde.
3. Los equipos aparecen bajo `ambientika.0` en pocos segundos.

## Con o sin nube

Con el tipo de conexión **Nube de Ambientika** (predeterminado) el adaptador lee y controla los equipos a través de la nube de Ambientika. El ordenador de ioBroker necesita para ello una conexión a Internet.

Sin la nube, para los usuarios avanzados que quieren ser independientes de nuestros servidores: haga funcionar la [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) en modo local con `HA_DISCOVERY_PROFILE=addon` en su broker MQTT y elija en el adaptador el tipo de conexión **Ambientika MQTT Bridge**. Los equipos se comunican entonces directamente con su servidor doméstico. Los estados bajo `ambientika.0.neuracell` quedan vacíos en este modo.

## Más

- Esta es la guía breve. Todos los ajustes, los valores y la solución de problemas completa están en la [guía en inglés](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Plano con el flujo de aire:** la [aplicación web Ambientika](https://app.ambientika.it), gratuita, muestra los equipos en su propio plano y el aire que se mueve entre ellos. Se accede con la misma cuenta de Ambientika.
- Soporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; es una marca registrada de S&uuml;dwind / Ambientika. Patente en trámite.*
