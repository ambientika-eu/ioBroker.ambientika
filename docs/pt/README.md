🌐 [EN](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md) · [DE](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/de/README.md) · [IT](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/it/README.md) · [FR](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/fr/README.md) · [ES](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/es/README.md) · [NL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/nl/README.md) · [PL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/pl/README.md) · **PT** · [SV](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sv/README.md) · [DA](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/da/README.md) · [CS](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/cs/README.md) · [SL](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/docs/sl/README.md)

![Logo](https://raw.githubusercontent.com/ambientika-eu/ioBroker.ambientika/main/admin/ambientika.png)

# Adaptador Ambientika para ioBroker

Adaptador oficial para o ioBroker das unidades de ventilação descentralizada com recuperação de calor **Ambientika**. Inicie sessão com o endereço de e-mail e a palavra-passe da app Ambientika: o adaptador encontra todas as unidades da conta, mostra os seus valores e permite controlá-las a partir do ioBroker. Desenvolvido e mantido pela **Südwind GmbH** (SUEDWIND S.R.L.), Appiano, Tirol do Sul, o fabricante da Ambientika.

## Estados por unidade

- Leitura e escrita: `operating_mode`, `fan_speed`, `humidity_level`, `light_sensor_level` e o botão `reset_filter`
- Só leitura: `temperature`, `humidity`, `air_quality`, `filters_status`, `humidity_alarm`, `night_alarm`, `online` e valores numéricos (`*_num`) para gráficos
- Cada unidade é o dispositivo `ambientika.0.<serial>`, com o seu nome da app Ambientika.

**Unidades acopladas:** um Slave funciona com o Master da sua zona. Defina o modo de funcionamento no Master.

## Requisitos

- As unidades estão **configuradas na app Ambientika** e funcionam nela.

## Instalação

1. No ioBroker Admin abra **Adaptadores**, procure **Ambientika** e instale-o.
2. Abra as definições da instância `ambientika.0`, introduza o endereço de e-mail e a palavra-passe da app Ambientika e guarde.
3. As unidades aparecem em `ambientika.0` em poucos segundos.

## Com ou sem cloud

Com o tipo de ligação **Cloud Ambientika** (predefinido) o adaptador lê e controla as unidades através da cloud Ambientika. O computador do ioBroker precisa para isso de uma ligação à Internet.

Sem cloud, para os utilizadores avançados que querem ser independentes dos nossos servidores: ponha a [Ambientika Local App](https://github.com/ambientika-eu/ambientika-local-app) a funcionar em modo local com `HA_DISCOVERY_PROFILE=addon` no seu broker MQTT e escolha no adaptador o tipo de ligação **Ambientika MQTT Bridge**. As unidades comunicam então diretamente com o seu servidor doméstico. Os estados em `ambientika.0.neuracell` ficam vazios neste modo.

## Mais

- Este é o guia resumido. Todas as definições, os valores e a resolução de problemas completa estão no [guia em inglês](https://github.com/ambientika-eu/ioBroker.ambientika/blob/main/README.md).
- **Planta com o fluxo de ar:** a [aplicação web Ambientika](https://app.ambientika.it), gratuita, mostra as unidades na sua própria planta e o ar a circular entre elas. O acesso faz-se com a mesma conta Ambientika.
- Suporte: info@ambientika.eu · [www.ambientika.eu](https://www.ambientika.eu)

*NeuraCell-X&reg; é uma marca registada da S&uuml;dwind / Ambientika. Patente pendente.*
