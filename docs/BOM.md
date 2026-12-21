# Bill of Materials (BOM) — estimativa v1

> Preços em R$ aproximados, **maio 2026**. Mercado nacional **não tem oferta consistente** de ESP32-C6/H2 modernos (Eletrogate/Curto Circuito/Robocore raramente têm) — canal real é **AliExpress** (vendedores com envio do Brasil entregam 3-7 dias; importação padrão 20-40 dias). FilipeFlop não existe mais (absorvida pela Robocore em 2026).

## Hardware existente reaproveitado (custo zero)

| Item | Qtd | Origem | Papel no lab |
|---|---|---|---|
| TTGO LoRa32 V3 (SX1276 + ESP32) | 2 | Projeto loralh em standby — TTGOs na gaveta separados pro projeto | Estação 4: 1 end-device LoRaWAN + 1 single-channel gateway |
| Ebyte E32-900T30D (1W, SMA) | 2 | Estoque pessoal Haroldo | Estação 9: botão emergência P2P (1 dentro, 1 fora da caixa) |
| ESP32 + módulo SIM (modelo a confirmar com foto) | 1 | Estoque pessoal Haroldo | Estação 8: cellular (NB-IoT/CAT-M/2G — depende do módulo) |

## Eletrônica por estação

> **Arquitetura ESP32 (ADR-004 revisado 2026-05-15)**: todas as estações usam **Super Mini ESP32** (C3/C6/H2) + **carrier shield com bornes parafuso** (~R$20 no AliExpress). Pinout compatível entre variantes → mesma shield serve pra qualquer chip; basta trocar a Super Mini pra mudar o protocolo da estação. Bornes parafuso ajudam didaticamente (fio visível) e dispensam solda pra sensor/motor/bateria.

| Item | Qtd | R$ unit | Total | Notas |
|---|---|---|---|---|
| Carrier shield universal Super Mini (bornes parafuso) | 10 | 20 | 200 | AliExpress; aceita C3/S3/C6/H2; sobra estoque pra spare |
| ESP32-S3 Super Mini (carrinho WiFi + cam externa) | 1 | 25 | 25 | OV2640 em módulo separado (+R$15) |
| ESP32-H2 Super Mini (carrinho Thread) | 5 | 20 | 100 | pacote — sobra pra spare e segunda estação |
| ESP32-C3 Super Mini (carrinho BLE Mesh) | 1 | 15 | 15 | |
| ESP32-C6 Super Mini (esteira TWT + border router companion) | 5 | 22 | 110 | pacote — sobra pra spare e segunda estação |
| SpotPear ESP32-P4 + ESP32-C6 (estação alta performance / cam) | 1 | 120 | 120 | Ethernet+PoE+MIPI; opcional pro display |
| Antena LoRa SMA 915 MHz 5 dBi (estação 9) | 2 | 25 | 50 | pareada com E32 existente |
| Módulo HaLow (Newracom NRC7292) + ESP32-S3 | 1 | 1200 | 1200 | importado |
| EtherCAT slave board (braço) | 1 | 800 | 800 | EL2008 ou equivalente compatível com mini-servos |
| **Subtotal eletrônica** | | | **2.740** | LoRa e cellular zerados — hardware existente cobre |

## Mecânica + estrutura

| Item | Qtd | R$ unit | Total |
|---|---|---|---|
| Chassis carrinho impressão 3D (PLA, ~200g cada) | 4 | 25 | 100 |
| Motor TT + roda (par) | 4 | 30 | 120 |
| Driver TB6612 ou L298N | 4 | 25 | 100 |
| Servo SG90 (braço, 5 unidades) | 5 | 25 | 125 |
| Servo MG996 (base do braço) | 1 | 60 | 60 |
| Esteira impressa + rolamentos | 1 | 200 | 200 |
| Motor DC + driver da esteira | 1 | 80 | 80 |
| Bateria LiPo 3.7V 1000mAh (carrinhos) | 4 | 40 | 160 |
| Carregador LiPo + protetor | 4 | 25 | 100 |
| **Subtotal mecânica** | | | **1.045** |

## Visualização

| Item | Qtd | R$ unit | Total |
|---|---|---|---|
| Display 32" 1080p + Raspberry Pi 5 8GB | 1 | 2000 | 2000 |
| Fita LED WS2812 endereçável (5m) — espectro 2.4 | 1 | 150 | 150 |
| Fita LED endereçável transparente — cabos visíveis da mesh | 1 | 100 | 100 |
| Voltímetros analógicos didáticos (0-5 V) | 6 | 50 | 300 |
| Torre LEDs 1m (status global) | 1 | 80 | 80 |
| **Subtotal visualização** | | | **2.630** |

## Infraestrutura local

> **Fase 1 autocontida** (ADR-007): Pi 4 e BTT Pi V1.2 existentes cobrem backbone e telemetria. Pi 5 novo é só pro display.

| Item | Qtd | R$ unit | Total | Notas |
|---|---|---|---|---|
| Roteador OpenWrt MT7621 (NAT64 + DNS64 + DHCPv6) | 1 | 400 | 400 | |
| Raspberry Pi 5 8GB (display 32" kiosk) | 1 | 800 | 800 | já no bloco Visualização — listado aqui só pra contexto |
| Raspberry Pi 4 4GB (backbone: Mosquitto + ChirpStack + OTBR + Node-RED) | 1 | 0 | 0 | existente — ADR-007 |
| BTT Pi V1.2 (telemetria: InfluxDB + Grafana, Ethernet only) | 1 | 0 | 0 | existente, WiFi morto — ADR-007 |
| Silicon Labs SkyConnect (USB Thread/Zigbee) | 1 | 350 | 350 | espeta no Pi 4 |
| Gateway HaLow (kit Newracom) | 1 | 1200 | 1200 | |
| Switch gigabit 8-portas | 1 | 250 | 250 | backbone L2 da caixa |
| **Subtotal infra** | | | **2.200** | -R$800 vs original (Pi 4 e BTT Pi reaproveitados; Pi 5 LoRaWAN era duplicação) |

## RF — instrumentação / interferência

| Item | Qtd | R$ unit | Total |
|---|---|---|---|
| HackRF One + cabos + antenas | 1 | 1500 | 1500 |
| RTL-SDR Blog v4 | 2 | 250 | 500 |
| Atenuadores 20 dB SMA | 4 | 60 | 240 |
| Gerador de interferência 2.4 GHz (microondas didático ou ESP-jammer) | 1 | 200 | 200 |
| Faraday cage pequena (caixa metálica blindada) | 1 | 400 | 400 |
| **Subtotal RF** | | | **2.840** |

## Caixa / móvel

| Item | Qtd | R$ unit | Total |
|---|---|---|---|
| Caixa MDF + acrílico transparente (1.5×1×0.6m) | 1 | 800 | 800 |
| Rodízios industriais com freio | 4 | 40 | 160 |
| Iluminação LED branca interna | kit | 150 | 150 |
| Fonte 12V 10A + 5V 5A bench supply | 1 | 250 | 250 |
| Cablagem, conectores, dupont, chicotes | kit | 200 | 200 |
| **Subtotal caixa** | | | **1.560** |

## Resumo

| Bloco | R$ |
|---|---|
| Eletrônica | 2.740 |
| Mecânica | 1.045 |
| Visualização | 2.630 |
| Infra local | 2.200 |
| RF / instrumentação | 2.840 |
| Caixa / móvel | 1.560 |
| **TOTAL v1 completo** | **R$ 13.015** |

## Versões enxutas

| Versão | O que corta | Total estimado |
|---|---|---|
| **v0 — protótipo único** | só 1 carrinho (Thread) + Pi border router + display tablet | **R$ 2.000** |
| **v1 mini** | 3 protocolos (Thread, WiFi 6, LoRa) + display tablet + sem HaLow/NB-IoT/Sigfox | **R$ 5.500** |
| **v1 completo** | 9 estações, tudo acima | **R$ 13.940** |
| **v2 expansão** | + Matter Hub HomePod, sensor de espectro pro, + segunda caixa portátil | **R$ 20k+** |

## Estratégia de aquisição

1. **Começar pela v0** — 1 carrinho Thread + Pi 5 + display que já existe. Validar a arquitetura de visualização.
2. **v1 mini** — adicionar carrinhos WiFi 6 e LoRa pra ter o "shootout" de 3 protocolos. Já vira demo defensável em sala.
3. **v1 completo** — quando houver demanda de visitas / feiras / disciplinas pagantes.
4. **HaLow e NB-IoT** ficam por último — caros e dependem de fornecedor específico.
