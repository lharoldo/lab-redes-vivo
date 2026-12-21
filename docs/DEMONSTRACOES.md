# Roteiros de demonstrações

Cada demo é independente, 10-15 min, com narrativa clara e payoff visual. Ordem sugerida em apresentação completa de 90 min: 1 → 2 → 5 → 3 → 6 → 4.

## 1. Latência real comparada

**Pergunta provocadora**: "Por que não usamos Wi-Fi em tudo, se é mais rápido?"

**Setup**: 4 carrinhos parados, alinhados na largada.

**Roteiro**:
1. Apresentador dispara comando "**FRENTE**" via botão único.
2. O comando vai pelos 4 protocolos em paralelo, do display central.
3. Carrinhos arrancam em ordem dramática:
   - WiFi 6: ~50 ms (quase instantâneo, "pum")
   - Thread: ~150 ms
   - BLE Mesh: ~300 ms
   - LoRaWAN: ~2-5 s (paradeiro pra ter graça)
4. Display mostra **tempo exato** de cada um — alunos veem o gap.

**Variante**: comando longo (continuar andando até parar). Carrinhos fazem um circuito; WiFi vai liso, LoRa parece sapo (anda-para-anda).

**Mensagem**: latência é função do protocolo, não só da física. Cada um é otimizado pra **algo diferente**.

## 2. Mesh self-healing

**Pergunta**: "O que acontece se eu desligar o roteador no meio da rede?"

**Setup**: carrinho B (Thread) andando em circuito. Outros carrinhos Thread (sim, podemos ter mais de um) estão espalhados como roteadores intermediários.

**Roteiro**:
1. Carrinho B publica posição a cada 100 ms — display mostra trajetória ao vivo.
2. Apresentador **tira fisicamente um dos roteadores Thread** intermediários.
3. **Trajetória continua sem perder pacotes** — Thread reroteou em <5 s.
4. Em paralelo, carrinho A WiFi: se desligamos o único AP, **para imediatamente**.

**Mensagem**: mesh é redundante por design. WiFi infraestrutura tem ponto único de falha.

## 3. Microondas attack — interferência 2.4 GHz

**Pergunta**: "E se chega um microondas na cozinha?"

**Setup**: todos protocolos rodando em paralelo.

**Roteiro**:
1. Display mostra contagem de pacotes/s de cada estação.
2. Apresentador liga o **gerador de interferência 2.4 GHz** (microondas didático ou ESP em modo jammer).
3. **WiFi cai bruscamente** (canais 1-11 afetados).
4. **Thread + BLE caem parcialmente** (compartilham 2.4 GHz mas com FHSS resistente).
5. **HaLow (900 MHz) e LoRa (915 MHz) continuam impassíveis**.
6. Torre HaLow ainda muda de cor obedecendo comandos.

**Mensagem**: a faixa de operação importa. Sub-GHz é menos congestionada por design.

## 4. Bateria — consumo brutalmente diferente

**Pergunta**: "Qual protocolo deixa o sensor durar 5 anos com 1 pilha?"

**Setup**: 4 sensores idênticos (mesma pilha CR2032), cada um publicando "estou vivo" sob protocolo diferente, contínuo. Medidor de tensão em cada um.

**Roteiro** (acelerado — versão didática usa supercap pra durar minutos visíveis):
1. WiFi: tensão cai em 2 min até desligar.
2. Thread sleepy device: tensão cai em 20 min.
3. BLE Mesh LPN: tensão cai em 40 min.
4. LoRa ABP: tensão estável por 3 h+ (a aula acaba antes dele).

**Variante longa**: deixar rodar **uma semana** com pilhas reais e mostrar o gráfico no fim.

**Mensagem**: economia de energia não vem de "ligar e desligar" — vem do protocolo dormir do jeito certo.

## 5. IPv6 fim-a-fim com NAT64

**Pergunta**: "Como um sensor só-IPv6 fala com a API IPv4 da internet?"

**Setup**: ESP32-H2 no carrinho B, configurado **sem stack IPv4** (cuidado: flag `LWIP_IPV4=0`).

**Roteiro**:
1. Mostra log do ESP32-H2 — só IPv6.
2. Ele resolve `api.openweathermap.org` (que tem só A em DNS público).
3. **DNS64 do OpenWrt** sintetiza um AAAA com prefixo `64:ff9b::` + IPv4 embedded.
4. ESP envia HTTP request a esse IPv6 sintético.
5. **NAT64** no OpenWrt traduz pra IPv4 real, abre conexão, devolve resposta IPv6.
6. ESP recebe tempo de Florianópolis e exibe.

**Tela paralela**: Wireshark mostrando os dois lados — pacotes IPv6 dentro, IPv4 fora.

**Mensagem**: IPv6 não é só pro futuro — já dá pra rodar dispositivos puros IPv6 hoje, com tradução transparente.

## 6. Matter com múltiplos hubs

**Pergunta**: "Por que Matter é importante? Não é só mais um protocolo?"

**Setup**: 1 lâmpada Matter (pode ser uma das torres LED da caixa). Hubs: Apple HomePod, Google Nest, Home Assistant em Pi 5.

**Roteiro**:
1. Lâmpada está pareada em **uma única fabric** Matter, com 3 hubs.
2. Apresentador comanda pela Apple Home (Siri/app): liga.
3. **Lâmpada acende E o status reflete em tempo real no Google Home E no HA**.
4. **Desliga o WiFi do HomePod**: continua funcionando pelos outros hubs.
5. **Desliga o roteador inteiro**: ainda funciona local — Thread mesh não depende da internet.

**Mensagem**: a era dos ecossistemas fechados (só Hue, só TP-Link, só Tuya) está acabando. Matter dá interoperabilidade real.

## 7 (extra). TWT — sensor que dorme 99% do tempo

**Pergunta**: "Como Wi-Fi 6 pode competir com Thread em consumo?"

**Setup**: ESP32-C6 (esteira) com sensor de presença, configurado com TWT 30 s.

**Roteiro**:
1. Mostra captura Wireshark com timestamps das transmissões — só 1 frame a cada 30 s.
2. Medidor de corrente: <1 mA médio.
3. Compara com modo "AlwaysOn" — 50+ mA constantes.
4. Mostra que sensor **mantém associação AP** mesmo dormindo 30 s.

**Mensagem**: Wi-Fi não é necessariamente caro em energia se você usa as ferramentas certas.

## 8 (extra). Sigfox — uplink mínimo de 12 bytes

**Pergunta**: "Quanto dura uma pilha CR2032 num botão de pânico Sigfox?"

**Setup**: botão físico vermelho conectado a módulo Sigfox.

**Roteiro**:
1. Aperta botão.
2. ~6 s depois, alerta aparece no backend Sigfox (web).
3. Mostra contagem de **bytes transmitidos no ano**: <300 bytes.
4. Bateria: estimativa de **5+ anos**.

**Mensagem**: nem toda IoT precisa de bandwidth. Pra alarmes simples, **menos é mais**.

## Suporte audiovisual recomendado

- Headset/lapel pro apresentador
- Câmera vertical no carrinho LoRa (mostra que ele "pensa muito" antes de andar)
- Webcam grand-angular cobrindo a caixa toda → projetada no telão atrás
- Display central da caixa **clonado** pro projetor
