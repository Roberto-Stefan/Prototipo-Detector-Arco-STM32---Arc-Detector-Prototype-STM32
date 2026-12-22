
# Detecção de Faíscas e Arcos Elétricos com Fibra Óptica e STM32

[![Platform STM-32](https://img.shields.io/badge/Platform-STM32-blue?style=for-the-badge&logo=stmicroelectronics&logoColor=white)](https://www.st.com/content/st_com/en.html)
[![Platform Arduino](https://img.shields.io/badge/Platform-Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Language C++](https://img.shields.io/badge/Language-C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![Platform KiCad](https://img.shields.io/badge/Platform-KiCad-314CB6?style=for-the-badge&logo=kicad&logoColor=white)](https://www.kicad.org/)
[![Demo YouTube](https://img.shields.io/badge/DEMO-YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/shorts/aNd3oAMNutY)

🇺🇸 [English version](#english-version)

> **⚠️ AVISO:** este é um protótipo experimental e acadêmico, testado apenas com luz simulada. **Não o utilize para monitorar ou proteger redes e painéis elétricos reais.** Ele não substitui dispositivos de proteção certificados. Qualquer conclusão sobre seu desempenho depende de ensaios em laboratórios certificados.

Protótipo experimental que detecta a luz de faíscas e arcos em painéis elétricos, usando fibra óptica polimérica (PMMA), fotodiodo BPW34 e a placa NUCLEO-G474RE.

## Demonstração

Vídeo: *(https://youtube.com/shorts/aNd3oAMNutY)*

## Protótipo

| Fibra Óptica no Componente | Montagem em Protoboard |
|---|---|
| ![Posicionamento da fibra óptica no componente](images/fibra-no-componente.png) | ![Montagem em protoboard com a NUCLEO-G474RE](images/montagem-protoboard.png) |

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

#
### Autor :
Roberto L. Stefan - Engenheiro Eletricista

---


## English version

# Electric Spark and Arc Detection Using Optical Fiber and STM32

> **⚠️ WARNING:** this is an experimental academic prototype, tested only with simulated light. **Do not use it to monitor or protect real electrical grids or panels.** It does not replace certified protection devices. Any conclusion about its performance depends on testing in certified laboratories.

Experimental prototype that detects light from sparks and arcs in electrical panels, using polymer optical fiber (PMMA), a BPW34 photodiode and the NUCLEO-G474RE board.

## Demonstration

Video: *(https://youtube.com/shorts/aNd3oAMNutY)*

## Prototype

| Fiber on the Component | Breadboard Assembly |
|---|---|
| ![Optical fiber placement on the component](images/fibra-no-componente.png) | ![Breadboard assembly with the NUCLEO-G474RE](images/montagem-protoboard.png) |

## Tests

The tests were carried out in a laboratory, with an external light source simulating sparks in both sections.

| Section 1 | Section 2 |
|---|---|
| ![Detection in Section 1](images/deteccao-secao1.png) | ![Detection in Section 2](images/deteccao-secao2.png) |

The video shows one section. The `main.c` file in this repository reads one section.

## How it works

The fiber, with parts of its jacket removed, captures light from the side and guides it to the BPW34. The STM32 reads the signal through the ADC and turns on the visual indicator.

```mermaid
flowchart TD
    A[ADC initialization and calibration] --> B[Average of 16 readings]
    B --> C{Indicator off and reading < 3934?}
    C -- Yes --> D[Set PB5]
    C -- No --> E{Indicator on and reading > 3944?}
    E -- Yes --> F[Reset PB5]
    E -- No --> G[Wait 10 ms]
    D --> G
    F --> G
    G --> B
```

## Hardware

- NUCLEO-G474RE
- Two BPW34 photodiodes, one per section
- PMMA optical fiber
- Indicator LEDs per section (in `main.c`, output on PB5)
- Sensor signal on PA0 (ADC1_IN1)

## Firmware

The `firmware/main.c` file uses ST's HAL and BSP. It is not the complete project: to build it, create a project for the NUCLEO-G474RE with the BSP enabled, set PA0 as ADC1_IN1 (single-ended) and PB5 as output, and use this `main.c`.

## Two-zone version (not yet tested)

`firmware/main_2_zonas.c` was rewritten from `main.c`. Sensors on PA0 (A0) and PA1 (A1); LEDs on PB5 (D4) and PB4 (D5).

## Limitations and next steps

- Test and calibrate the two-zone version on the board.
- Capture short pulses (ADC with DMA or Analog Watchdog), since there is currently a 10 ms interval between readings.
- Keep the alarm active until a manual reset.
- Validate under real operating conditions.

## 
### Author
Roberto L. Stefan — Electrical Engineer
