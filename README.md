# Detecção de faíscas e arcos elétricos com fibra óptica e STM32

> **⚠️ AVISO:** este é um protótipo experimental e acadêmico, testado apenas com luz simulada. **Não o utilize para monitorar ou proteger redes e painéis elétricos reais.** Ele não substitui dispositivos de proteção certificados. Qualquer conclusão sobre seu desempenho depende de ensaios em laboratórios certificados.

Protótipo experimental que detecta a luz de faíscas e arcos em painéis elétricos, usando fibra óptica polimérica (PMMA), fotodiodo BPW34 e a placa NUCLEO-G474RE.

## Demonstração

Vídeo: *(cole o link aqui)*

## Protótipo

![Posicionamento da fibra óptica no componente](images/fibra-no-componente.png)

![Montagem em protoboard com a NUCLEO-G474RE](images/montagem-protoboard.png)

## Testes

Os testes foram feitos em laboratório, com uma fonte de luz externa simulando as faíscas nas duas seções.

| Seção 1 | Seção 2 |
|---|---|
| ![Detecção na Seção 1](images/deteccao-secao1.png) | ![Detecção na Seção 2](images/deteccao-secao2.png) |

O vídeo demonstra uma seção. O `main.c` deste repositório implementa a leitura de uma seção.

## Como funciona

A fibra, com trechos sem revestimento, capta lateralmente a luz e a conduz até o BPW34. O STM32 lê o sinal pelo ADC e aciona o indicador visual.

```mermaid
flowchart TD
    A[Inicialização e calibração do ADC] --> B[Média de 16 leituras]
    B --> C{Indicador desligado e leitura < 3934?}
    C -- Sim --> D[Liga PB5]
    C -- Não --> E{Indicador ligado e leitura > 3944?}
    E -- Sim --> F[Desliga PB5]
    E -- Não --> G[Espera 10 ms]
    D --> G
    F --> G
    G --> B
```

## Hardware

- NUCLEO-G474RE
- Dois fotodiodos BPW34, um por seção
- Fibra óptica PMMA
- LEDs indicadores por seção (no `main.c`, saída em PB5)
- Sinal do sensor em PA0 (ADC1_IN1)

## Firmware

O arquivo `firmware/main.c` usa a HAL e o BSP da ST. Ele não é o projeto completo: para compilar, crie um projeto para a NUCLEO-G474RE com o BSP habilitado, configure PA0 como ADC1_IN1 (single-ended) e PB5 como saída, e use este `main.c`.

## Versão para duas zonas (ainda não testada)

`firmware/main_2_zonas.c` foi reescrito a partir do `main.c`. Sensores em PA0 (A0) e PA1 (A1); LEDs em PB5 (D4) e PB4 (D5).

## Limitações e próximos passos

- Testar e calibrar na placa a versão de duas zonas.
- Capturar pulsos curtos (ADC com DMA ou Analog Watchdog), pois hoje há um intervalo de 10 ms entre as leituras.
- Manter o alarme ativo até um reset manual.
- Validar em condições reais de operação.
