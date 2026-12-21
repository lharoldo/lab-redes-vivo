# lab-redes-vivo

Laboratório vivo de conectividade IoT — caixa demonstrativa com elementos físicos (carrinhos, torres, braço robótico, esteira) cada um operando sob uma arquitetura de rede diferente. Mostra em tempo real as facilidades e limitações de cada stack: WiFi 6, Thread/Matter, BLE Mesh, LoRaWAN, HaLow, NB-IoT, 802.15.4 puro, com IPv6 nativo e NAT64 onde aplicável.

Projeto didático de longo prazo, em construção colaborativa.

## Status atual

| | |
|---|---|
| Fase | **planejamento inicial** (maio 2026) |
| Tema unificador | a definir: mini-fábrica vs smart city — ver [docs/VISAO.md](docs/VISAO.md) |
| Estações projetadas | 9 (ver [docs/PROTOCOLOS.md](docs/PROTOCOLOS.md)) |
| Orçamento estimado v1 | R$ 5.000 a 8.500 — ver [docs/BOM.md](docs/BOM.md) |
| Próximo passo | decidir tema e fechar primeira estação (carrinho WiFi 6) como protótipo |

## Estrutura

| Pasta | Conteúdo |
|---|---|
| `docs/` | visão, arquitetura, BOM, protocolos, demonstrações, registro de decisões |
| `hw/` | modelos 3D STL, esquemas elétricos, gabaritos da caixa |
| `firmware/` | uma pasta por estação (carrinho-wifi, torre-halow, etc) |
| `dashboards/` | Grafana, visualização da mesh, faixa de espectro 2.4 GHz |
| `infra/` | configs border router, NAT64, ChirpStack, gateway HaLow |
| `scripts/` | utilitários de medição (latência, interferência, consumo) |

## Filosofia

1. **Cada elemento usa o protocolo que faz mais sentido didaticamente**, não o "melhor". O contraste é o que ensina.
2. **Tudo visível**: LEDs, voltímetros analógicos, faixa de espectro em tempo real. Slide cansa, agulha de relógio antigo marca.
3. **Demonstrações roteirizadas**, 10–15 min cada. Aluno vê coisa acontecendo, não vê texto.
4. **Stack aberta** sempre que possível. Matter > proprietary. Thread > Zigbee onde der.

## Como contribuir / continuar

Cada decisão arquitetural fica em [docs/REGISTRO_DECISOES.md](docs/REGISTRO_DECISOES.md) (ADRs). Antes de mudar protocolo, hardware ou tema, registrar lá com a justificativa.
