# Registro de decisões arquiteturais (ADR)

Cada decisão arquitetural significativa vira um item aqui, com data, contexto, alternativas, decisão e consequências. Padrão **enxuto** — não precisa ser longo, precisa ser claro.

## Template

```
## ADR-NNN — título curto

**Data**: AAAA-MM-DD
**Status**: proposto / decidido / revisado / depreciado
**Contexto**: por que a decisão precisa ser tomada
**Alternativas consideradas**:
- A: ...
- B: ...
- C: ...
**Decisão**: ...
**Consequências**: positivas e negativas
```

---

## ADR-001 — Cada estação usa um protocolo diferente por motivo didático

**Data**: 2026-05-14
**Status**: decidido
**Contexto**: poderíamos usar o "melhor" protocolo pra cada elemento físico (todos WiFi 6, por ex.), mas isso elimina o objetivo do laboratório.
**Alternativas**:
- A: cada estação usa o protocolo mais adequado tecnicamente
- B: cada estação usa o protocolo que ensina melhor
**Decisão**: **B**. Lab é didático, contraste é o que ensina.
**Consequências**: alguns elementos vão ter performance "pior" do que poderiam — isso vira parte da narrativa ("LoRa demora 2s pra mover, e está correto").

## ADR-002 — IPv6 sempre que possível, com NAT64 pra IPv4 externo

**Data**: 2026-05-14
**Status**: decidido
**Contexto**: protocolos como Thread/Matter são IPv6-only. Carrinho A (WiFi) pode ser dual-stack, mas dá pra forçar IPv6 puro também.
**Alternativas**:
- A: IPv4 padrão, IPv6 só onde obrigatório
- B: IPv6 padrão, IPv4 só onde obrigatório, NAT64 pra resto
**Decisão**: **B**. O lab é referência prática de IPv6, não vai repetir o "IPv4 forever" do mercado.
**Consequências**: cláusula configurar Jool/Tayga (NAT64) e Unbound (DNS64) no OpenWrt; alunos veem cabeçalho IPv6 no Wireshark.

## ADR-004 — ESP32 Super Mini + carrier shield com bornes (AliExpress) para todas as estações

**Data**: 2026-05-14
**Revisado**: 2026-05-15 (descoberta do carrier shield universal)
**Status**: decidido
**Contexto**: carrinhos têm espaço apertado (chassis 3D ~50×40mm). Dev boards oficiais Espressif ocupam muito e custam 3-4× mais. Existe no AliExpress carrier shield passivo (~R$19,60) que aceita qualquer Super Mini ESP32 (C3/S3/C6/H2) com bornes parafuso laterais — pinout compatível entre variantes.
**Alternativas**:
- A: Tudo dev board oficial Espressif (~R$30-90 por unidade)
- B: Super Mini soldada direto (~R$15-25 por unidade, sem bornes)
- C: Super Mini nos carrinhos, oficial nas estações fixas (decisão original)
- D: Super Mini em **todas** as estações + carrier shield com bornes nas fixas
**Decisão**: **D**. Carrier shield (~R$20) dá bornes parafuso pra sensor/motor/bateria sem solda, custa menos que dev board oficial, e como o pinout da Super Mini é compatível entre C3/S3/C6/H2, **a mesma shield serve pra qualquer estação**. Plugar/trocar o chip conforme protocolo.
**Consequências**:
- Economia maior que ADR-004 original (~R$150-200 no BOM completo)
- Flexibilidade total: pra mudar o protocolo de uma estação basta trocar a Super Mini, mantendo periféricos
- Risco de qualidade variável entre lotes — comprar 10 unidades de cada modelo numa só leva
- Antena PCB trace limita alcance, mas dentro da caixa (~1.5m) suficiente
- Sem PSRAM nas Super Mini — Matter/Thread no H2 fica apertado de RAM, monitorar heap
- Bornes parafuso são **didaticamente úteis**: aluno vê o fio entrando, não cabinho dupont escondido

## ADR-005 — Estratégia LoRa: LoRaWAN completo dentro da caixa + P2P raw para emergência

**Data**: 2026-05-15
**Status**: decidido
**Contexto**: o Haroldo tem **4 dispositivos LoRa** já em mãos: 2× TTGO LoRa32 V3 (SX1276 + ESP32, ex-projeto loralh) e 2× Ebyte E32-900T30D (UART transparente, 1W, antena SMA). LoRaWAN clássico precisa de gateway de 8 canais (~R$2.500) — inviável. E32 não fala LoRaWAN MAC nativamente. Quais estações usam o quê?
**Alternativas**:
- A: 2× TTGO em LoRaWAN completo (1 device + 1 single-channel GW → ChirpStack local); 2× E32 em P2P raw
- B: 2× TTGO em P2P (estilo loralh), 2× E32 em P2P (alcance) — sem LoRaWAN no lab
- C: Comprar gateway LoRaWAN multi-channel + TTN; abandonar single-channel GW
**Decisão**: **A**. ChirpStack no Pi 5 ensina os 4 papéis LoRaWAN (device, GW, NS, app) sem dependência externa nem TTN. Single-channel GW é limitação assumida e didática ("gateway de verdade tem 8 canais simultâneos"). E32 com 1W + antena externa preenche o vazio da estação 9 (emergência) saindo fisicamente da caixa — demo de alcance real.
**Consequências**:
- **Estação 4** vira LoRaWAN completo (forma física carrinho/torre a decidir depois)
- **Estação 9** vira "botão emergência long-range" — 1× E32 dentro + 1× E32 fora (sala/corredor)
- Loralh em **standby** — TTGOs realocados pro lab; daemon Ollama no ia-haroldo deixa de ler RSSI
- Banda do TTGO precisa ser confirmada (AU915 vs EU868). Se for EU868, irradiação só dentro da Faraday cage
- ChirpStack v4 no Pi 5 via Docker; decoder JS pra CayenneLPP; integração com MQTT broker do lab

## ADR-006 — Drop Sigfox do escopo do lab

**Data**: 2026-05-15
**Status**: decidido
**Contexto**: estação 9 originalmente proposta como Sigfox (ou LoRaWAN ABP) pra ensinar "uplink mínimo, anos em pilha". Sigfox no BR depende de subscrição paga (~R$120/ano por device) + módulo WIO-E5 ou similar (~R$250). Ganho didático real é curto: 12 bytes uplink, 4 downlinks/dia, sem controle de fluxo.
**Alternativas**:
- A: Manter Sigfox; pagar subscrição
- B: Trocar por LoRaWAN ABP no mesmo TTGO da estação 4 (redundante didaticamente)
- C: Trocar por LoRa P2P raw com Ebyte E32 (alcance real, hardware já existe)
**Decisão**: **C**. E32 P2P entrega narrativa de alcance LoRa que a estação 4 (LoRaWAN dentro da caixa) não consegue mostrar. Sigfox é didaticamente fraco fora do contexto europeu/asiático onde é mainstream — no BR é nicho.
**Consequências**:
- Economia direta de R$250 (módulo) + R$120/ano (subscrição evitada)
- Estação 9 deixa de ensinar "ultra-narrow-band" — esse conceito não é mais coberto pelo lab
- Se algum aluno perguntar "e Sigfox?", abrir slide e explicar por que ficou de fora (Sigfox SA faliu/reestruturou em 2022, futuro incerto)

## ADR-007 — Infra autocontida na fase 1: Pi 4 + BTT Pi + Pi 5, sem cloud/VPN

**Data**: 2026-05-15
**Status**: decidido
**Contexto**: o Haroldo tem RPi 4 e BTT Pi V1.2 sobrando, além do Pi 5 novo (display). Considerou-se rodar ChirpStack como LXC no homelab (Floripa, CT 105 WireGuard) via VPN — arquitetura realista de produção (gateway local, NS na nuvem). Risco: lab depende de internet pra demos itinerantes; downlink LoRaWAN pode falhar se latência VPN > 800 ms.
**Alternativas**:
- A: Infra toda local na caixa (Pi 4 backbone + BTT Pi telemetria + Pi 5 display)
- B: ChirpStack no homelab via WG; Pi 4 como fallback local
- C: ChirpStack no homelab via WG; sem fallback (cloud-only)
**Decisão**: **A** pra fase 1. Versão enxuta primeiro (ver convenção do projeto): lab precisa funcionar offline em feiras, escolas e laboratórios sem garantia de internet. Quando v1 estabilizar e quisermos demonstrar "edge × cloud split" como conceito didático extra, abrir ADR sucessor (versão B ou C) com WG → homelab.
**Consequências**:
- **Pi 4 (existente)** vira backbone: Mosquitto + ChirpStack + OTBR + Node-RED
- **BTT Pi V1.2 (existente)** vira telemetria: InfluxDB + Grafana. Limitação: WiFi morto, só Ethernet — exige switch interno (já no BOM)
- **Pi 5 (BOM)** fica isolado pro kiosk do display 32"
- Restart do display não derruba MQTT/Thread/LoRaWAN
- Restart do backbone não perde histórico (fica no BTT Pi)
- Lab autocontido — feira sem WiFi, sala fechada, escola com firewall: tudo funciona
- Economia BOM: R$0 adicional pra Pi 4 e BTT Pi (hardware existente)
- Backlog: ADR-008 "Cloud NS via WG → homelab" pra fase 2

## Decisões pendentes (sem ADR ainda)

- Tema unificador — mini-fábrica vs smart city (ver [VISAO.md](VISAO.md))
- Sistema operacional do display central
- Ferramenta de visualização da mesh em tempo real
- MQTT broker local (Mosquitto vs EMQX vs NanoMQ)
- Estratégia de mobilidade (bateria onboard ou só cabo único)
- Forma física da estação 4 LoRaWAN (carrinho, torre, nó fixo) — depende do tema unificador
- Forma física da estação 9 emergência (botão dentro × LED fora? ou inverso?)
