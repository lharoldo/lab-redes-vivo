# Arquitetura

## Visão de blocos

```
┌─────────────────────────────────────────────────────────────────────┐
│                    CAIXA (1.5m × 1m × 0.6m)                         │
│                                                                     │
│  ┌────────────┐  ┌────────────┐  ┌────────────┐  ┌────────────┐    │
│  │ Carrinho A │  │ Carrinho B │  │ Carrinho C │  │ Carrinho D │    │
│  │  WiFi 6    │  │  Thread    │  │ BLE Mesh   │  │  LoRaWAN   │    │
│  │  ESP32-S3  │  │  ESP32-H2  │  │  ESP32-C3  │  │ Heltec V3  │    │
│  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘  └─────┬──────┘    │
│        │               │               │               │            │
│        │               │               │               │            │
│  ┌─────▼───────────────▼───────────────▼───────────────▼─────┐    │
│  │ Torre HaLow │ Braço EtherCAT │ Esteira TWT │ Sensor NB-IoT │    │
│  │ Newracom    │ ESP32 + EL2008 │ ESP32-C6    │ SIM7080G       │    │
│  │             │                │             │ Botão Sigfox   │    │
│  └─────┬───────────────┬────────────┬─────────────┬──────────┘    │
│        │               │            │             │                │
│  ┌─────┴───────────────┴────────────┴─────────────┴─────────┐    │
│  │     INFRAESTRUTURA (no fundo da caixa) — fase 1 autocontida    │
│  │                                                                │
│  │  ┌──────────────┐  ┌────────────────────────────────────┐   │
│  │  │  OpenWrt     │  │  Pi 4 (existente)  — BACKBONE      │   │
│  │  │  MT7621      │  │    • Mosquitto MQTT broker         │   │
│  │  │  NAT64       │  │    • ChirpStack v4 (LoRaWAN NS)    │   │
│  │  │  DNS64       │  │    • OTBR + SkyConnect (Thread)    │   │
│  │  │  DHCPv6+RA   │  │    • Node-RED (lógica/dashboard)   │   │
│  │  └──────────────┘  └────────────────────────────────────┘   │
│  │                                                                │
│  │  ┌──────────────┐  ┌────────────────────────────────────┐   │
│  │  │ Switch 8p    │  │  BTT Pi V1.2 (existente) — TELEMETRIA  │
│  │  │ Gigabit      │  │    • InfluxDB 2.x                   │   │
│  │  │ (backbone L2)│  │    • Grafana                        │   │
│  │  │              │  │    • só Ethernet (WiFi morto)       │   │
│  │  └──────────────┘  └────────────────────────────────────┘   │
│  └─────────────────────────────────────────────────────────────┘    │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │   DISPLAY CENTRAL 32" — Pi 5 dedicado (kiosk Chromium)  │   │
│  │   Grafo da mesh ao vivo + faixa de espectro 2.4 GHz     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │   BOTOEIRA DE DEMONSTRAÇÕES                             │   │
│  │   [Atenuar WiFi] [Desligar AP] [Interferir 2.4] [Reset] │   │
│  └─────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
                                 │
                                 │ (Ethernet uplink — opcional na fase 1)
                                 ▼
                         Internet externa (só pra updates / IPv4 via NAT64)
                         Fase 1: lab funciona offline. Cloud/VPN → ADR-007 futuro.
```

## Atribuição de cargas por SBC (fase 1)

| SBC | Modelo | RAM | Função | Carga estimada |
|---|---|---|---|---|
| **Pi 5 (display)** | RPi 5 8GB (novo) | 8 GB | Kiosk Chromium → grafo da mesh | ~1 GB |
| **Pi 4 (backbone)** | RPi 4 4GB (existente) | 4 GB | Mosquitto + ChirpStack + OTBR + Node-RED | ~2 GB |
| **BTT Pi (telemetria)** | BTT Pi V1.2 (existente, sem WiFi) | 1 GB | InfluxDB + Grafana | ~600 MB |
| **OpenWrt** | MT7621 ou similar | 256 MB | Router + NAT64/DNS64 + DHCPv6 | ~80 MB |

> Separação de responsabilidades intencional: restart do display não derruba MQTT/Thread/LoRaWAN; restart do backbone não perde dados históricos (ficam no BTT Pi); reset de telemetria não afeta operação.

## Stack lógica

### Plano de dados — onde os pacotes andam

```
Estação 1 WiFi 6 (S3)  ──► AP da caixa ──► OpenWrt ──► Mosquitto (Pi 4)
Estação 2 Thread (H2)  ──► Mesh ──► OTBR (Pi 4) ──► IPv6 6LoWPAN → IPv6 nativo
Estação 3 BLE Mesh     ──► Mesh ──► Proxy node (ESP32-C3) ──► Mosquitto (Pi 4)
Estação 4 LoRaWAN      ──► TTGO single-ch GW ──► ChirpStack (Pi 4) ──► Mosquitto
Torre HaLow            ──► Gateway HaLow ──► OpenWrt ──► Mosquitto
Braço EtherCAT         ──► Switch TSN ──► Master (Pi 4) ──► OPC-UA → dashboard
Esteira TWT (C6)       ──► AP ──► OpenWrt ──► Mosquitto
Estação 8 Cellular     ──► Operadora ──► UDP/MQTT → Mosquitto (via internet)
Estação 9 LoRa P2P     ──► E32 UART ──► ESP32 ponte ──► Mosquitto (Pi 4)
```

### Plano de controle — quem fala com quem

- **MQTT broker local** (no Pi 5 com ChirpStack): central de tópicos
  - tópico raiz `lab/<estacao>/+`
  - ex: `lab/carrinho-thread/comando`, `lab/torre-halow/status`
- **Matter fabric** independente do MQTT — pra demos de interoperabilidade
- **Botoeira de demonstrações** publica em `lab/control/<acao>` → todas estações escutam

## Redes IP

| Subnet | Propósito | Família | Notas |
|---|---|---|---|
| `192.168.10.0/24` | LAN administrativa (Pi, OpenWrt, switch) | IPv4 | gateway 192.168.10.1 |
| `fd00:lab::/64` | LAN dual-stack | IPv6 ULA | SLAAC ativado |
| `fd00:lab:thread::/64` | Subnet Thread/Matter | IPv6 ULA | só roteia para `fd00:lab::/64` via OTBR |
| `64:ff9b::/96` | Prefixo NAT64 (RFC 6052) | IPv6 | tradução pra internet IPv4 |
| `10.10.0.0/16` | rede LoRaWAN gateway (interna ChirpStack) | IPv4 | | <!-- gh-confere:ok -->

## Cores físicas de cabos (convenção do lab)

| Cor | Significado |
|---|---|
| Vermelho | alimentação 5V/12V |
| Preto | GND |
| Branco | dados Ethernet |
| Azul | dados serial/debug |
| Verde | botão/sensor digital |
| Amarelo | PWM motor/servo |

## Decisões pendentes

1. **Tema unificador** — ver [VISAO.md](VISAO.md) hipóteses A vs B
2. **Sistema operacional do display central** — Raspberry Pi OS + Chromium kiosk vs Debian + Wayland kiosk
3. **Ferramenta de visualização da mesh** — Cytoscape.js × D3.js × vis.js × custom
4. **MQTT broker local** — Mosquitto (simples) vs EMQX (mais features) vs NanoMQ (leve)
5. **Como expor a caixa em feiras itinerantes** — caster + cabo de alimentação único, ou bateria onboard

> Decisões fechadas vão pra [REGISTRO_DECISOES.md](REGISTRO_DECISOES.md) (ADR).
