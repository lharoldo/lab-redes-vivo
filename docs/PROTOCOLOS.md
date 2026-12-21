# Protocolos por estação

Cada estação na caixa usa um protocolo **escolhido pelo que ele ensina melhor**, não pelo "mais adequado tecnicamente" (esse exercício é parte da aula).

## Tabela mestre

| # | Estação | Protocolo PHY/MAC | Stack rede | Stack app | Hardware proposto | Conceito didático principal |
|---|---|---|---|---|---|---|
| 1 | Carrinho A (rápido, com câmera) | **Wi-Fi 6** | IPv4/IPv6 dual | MQTT 5 | ESP32-S3 + cam | alta banda, baixa latência, alto consumo |
| 2 | Carrinho B (mesh-aware) | **802.15.4 / Thread** | IPv6 (6LoWPAN) | Matter | ESP32-H2 | mesh auto-cura, IPv6 fim-a-fim, sleepy device |
| 3 | Carrinho C (mesh proprietary) | **BLE Mesh** | (não-IP) | Bluetooth Mesh model | ESP32-C3 | mesh sem IP, friend/LPN, contraste com Thread |
| 4 | Estação LoRaWAN (forma a decidir — carrinho, torre etc) | **LoRaWAN** | (não-IP no rádio; IPv6 do GW pra frente) | LoRaWAN MAC → MQTT | TTGO LoRa32 V3 (end-device) + TTGO LoRa32 V3 (single-channel GW) + ChirpStack no Pi 5 | stack LoRaWAN completa (device → GW → NS → app), OTAA × ABP, ADR, duty cycle |
| 5 | Torre de status (LEDs verticais) | **HaLow (802.11ah)** | IPv4/IPv6 | MQTT | módulo Newracom + ESP32 | sub-GHz, penetração, longo alcance, banda OK |
| 6 | Braço robótico | **Ethernet TSN ou EtherCAT** | TCP/IP + tempo-real | proprietary | EtherCAT module + servos | determinismo industrial × wireless |
| 7 | Esteira (sensor de presença) | **Wi-Fi 6 com TWT** | IPv6 | MQTT 5 | ESP32-C6 | TWT — sleep negociado, economia real |
| 8 | Sensor ambiente | **Cellular** (NB-IoT/CAT-M/2G — confirmar com módulo do Haroldo) | IPv4 da operadora (IPv6 só se NB-IoT + plano IoT) | UDP/MQTT | ESP32 + módulo SIM existente (foto pendente) | conectividade celular, sem gateway local, dependência operadora |
| 9 | Botão de emergência long-range | **LoRa P2P raw (Ebyte)** | proprietary UART transparente | bytes crus | 2× Ebyte E32-900T30D (1W, antena SMA) — 1 dentro da caixa, 1 fora (sala/corredor) | alcance LoRa de verdade fora da caixa, contraste com LoRaWAN da estação 4 |

## Camadas por estação

```
┌──────────────────────────────────────────────────────────────────────┐
│ APP    │ MQTT 5 │ Matter │ BT Mesh │ LoRaWAN │ MQTT 5 │ MQTT/UDP │ bytes │
├────────┼────────┼────────┼─────────┼─────────┼────────┼──────────┼───────┤
│ REDE   │ IPv6   │ IPv6   │   —     │   —     │ IPv6   │ IPv4/v6  │   —   │
│        │        │ 6LoWPAN│         │         │        │ (op)     │       │
├────────┼────────┼────────┼─────────┼─────────┼────────┼──────────┼───────┤
│ MAC    │ 802.11ax│ 802.15.4│ BT LE  │ LoRa MAC│ 802.11ax│ NB-IoT/  │ Ebyte │
│        │        │         │ Mesh   │         │ TWT     │ CAT-M/2G │ propr │
├────────┼────────┼────────┼─────────┼─────────┼────────┼──────────┼───────┤
│ PHY    │ 2,4/5G │ 2,4 GHz │ 2,4 GHz│ 915 MHz │ 2,4/5G │ celular  │915MHz │
└──────────────────────────────────────────────────────────────────────────┘
```

Comparação rápida para alunos:

| Métrica | Wi-Fi 6 | Thread | BLE Mesh | LoRaWAN | HaLow | TWT | Cellular | LoRa P2P |
|---|---|---|---|---|---|---|---|---|
| Banda típica | 1+ Gbps | 250 kbps | 1 Mbps | 0,3-50 kbps | 78-347 Mbps | mesma WiFi | 26 kbps - 4G | 0,3-19 kbps |
| Latência | <50 ms | 100-200 ms | 100-300 ms | 1-10 s | <100 ms | 1-30 s (sleep) | 1-10 s | 100-500 ms |
| Alcance indoor | 30 m | 10-30 m mesh | 10 m | 1-2 km | 100-300 m | 30 m | celular | 0,5-2 km (1W) |
| Consumo idle | 50-100 mW | 1-5 mW | 1 mW | 0,01 mW | 5-10 mW | 0,1 mW | 0,1-1 mW | 0,01 mW |
| Mesh nativo | ✗ | ✓ | ✓ | ✗ | ✗ | ✗ | ✗ | ✗ |
| IPv6 nativo | ✓ | ✓ | ✗ | ✗* | ✓ | ✓ | ✓** | ✗ |
| Banda BR livre | sim | sim | sim | 915MHz | 902-928MHz | sim | celular paga | 902-907,5 MHz |

*LoRaWAN tem IPv6 só do gateway pra frente (UDP packet forwarder); device é payload binário.
**NB-IoT IPv6 só com plano IoT da operadora.
