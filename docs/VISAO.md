# Visão

## Problema

Ensinar IoT/conectividade hoje é frequentemente teórico — slides de comparativo, tabelas, no máximo um ESP32 num protoboard. Aluno não enxerga **diferença real** entre Wi-Fi 6, Thread, BLE Mesh, LoRa, HaLow ou NB-IoT até deployar profissionalmente.

Faltam:
- Comparação **lado a lado** em ambiente controlado
- **Visualização** do que está acontecendo na rede (latência, mesh, alcance, consumo)
- Demonstração de **falhas e recuperação** (interferência, perda de nó, AP fora)
- Tudo **portátil** — uma caixa que entra na sala de aula e sai

## Solução

Caixa transportável (~1,5 m × 1 m × 0,6 m) contendo:

- **4 carrinhos 3D-printed** movendo-se sob protocolos diferentes (WiFi 6, Thread, BLE Mesh, LoRaWAN)
- **Torre de status** (LEDs verticais) via HaLow
- **Braço robótico** via TSN/EtherCAT (contraste wireless × industrial)
- **Esteira** via Wi-Fi 6 TWT (demo de baixo consumo)
- **Sensor ambiental** via NB-IoT (direto pra operadora, sem gateway)
- **Botão emergência** via Sigfox/LoRaWAN (mínimo uplink)
- **Display central 32"** com grafo da mesh ao vivo
- **Visualizador de espectro 2,4 GHz** em LEDs endereçáveis
- **Botoeira de demonstrações** (atenuar WiFi, desligar AP, ligar interferência)

## Tema unificador — a decidir

Sem narrativa, vira feira de protocolos. Com narrativa, vira história memorável. Duas hipóteses fortes:

### Hipótese A — Mini-fábrica
- Carrinhos = AGVs movendo peças
- Esteira = linha de montagem
- Braço = célula de soldagem
- Torre = andon (sinalização de status)
- Sensores = ambiente fabril (poeira, temperatura, vibração)
- Botão = parada de emergência

**Pró**: encaixa direto com a experiência em telemetria de máquinas industriais reais. Conteúdo de Indústria 4.0.
**Contra**: tema "trabalho", menos lúdico para públicos jovens.

### Hipótese B — Smart city
- Carrinhos = veículos autônomos / VLT
- Esteira = passarela rolante
- Braço = guindaste
- Torre = poste inteligente
- Sensores = qualidade do ar
- Botão = botão de emergência cidadão

**Pró**: apelo público mais amplo, encaixa em feiras de tecnologia.
**Contra**: mais distante da prática profissional do laboratório.

**Decisão**: pendente. Discutir antes de gastar em mecânica e estética da caixa, já que muda visualização e cores.

## Público-alvo

Decrescente de profundidade:
1. **Pós-graduação / extensão** em IoT, telecomunicações — demonstrações longas, perguntas técnicas, alunos mexem nos parâmetros
2. **Graduação Eng. Elétrica/Computação/Telecom** — demos roteirizadas de 30 min, conceitos visuais
3. **Técnico de eletrônica/automação** — demos de 15 min, foco no "vê isso aqui? não é mágica"
4. **Feiras / visitas técnicas / escolas técnicas** — demos de 5 min, narrativa lúdica, "uau"

## O que NÃO é

- Não é projeto comercial — é didático.
- Não é simulador. Os pacotes são reais, a interferência é real, a bateria descarrega de verdade.
- Não é vitrine de hardware caro — usa o mais simples possível em cada estação pra que o conceito brilhe, não o componente.
- Não é "vai estar pronto até a próxima feira". É iteração contínua — primeira versão é uma estação, evolui ao longo de meses.
