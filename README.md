# STFake: clone compacto do ST-Link V2

Placa de gravação e depuração por SWD para microcontroladores STM32, feita para rodar o firmware oficial do **ST-Link V2**. Ela tem o formato de um dongle USB e foi projetada no **Altium Designer**.

> Projeto desenvolvido na disciplina 1ELE909/2ELE922 da Universidade Estadual de Londrina (UEL), em 2026.

## Destaques

- **Microcontrolador STM32F103R8H6** (Cortex-M3), da mesma família do ST-Link V2 original, no encapsulamento **TFBGA64 de 5 × 5 mm**
- **Placa de 6 camadas** com vias cegas e via-in-pad, para fazer o fan-out do BGA numa área pequena
- Passivos **0201**, para a placa caber atrás do conector USB
- **Conector USB-A macho** (Molex 48037-2200) soldado na placa e **regulador LDO de 3,3 V** (TI TLV7A0333)
- **Saída SWD de 3 vias** (SWCLK, SWDIO, GND) com resistores de 82 Ω em série
- **LEDs de status** vermelho/verde (como no ST-Link), LED de alimentação e **pontos de teste** para gravar o próprio STM32

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| [`STFake/`](STFake) | Projeto do Altium: esquemático, PCB, bibliotecas e modelos 3D |
| [Esquemático (PDF)](<STFake/Project Outputs for STFake/Schematic Print/Job1.PDF>) | Esquemático completo para leitura rápida |
| [Layout da PCB (PDF)](<STFake/Project Outputs for STFake/PCB Print/Job1.PDF>) | Impressão das camadas da placa |
| [Gerber](<STFake/Project Outputs for STFake/Gerber>) e [NC Drill](<STFake/Project Outputs for STFake/NC Drill>) | Arquivos de fabricação |
| [Pick and Place](<STFake/Project Outputs for STFake/Pick Place>) | Posição dos componentes para a montagem |
| [BOM](<STFake/Project Outputs for STFake/BOM>) | Lista de materiais (Digi-Key) e orçamento da PCBWay |

## Fabricação

O orçamento foi feito na PCBWay para **5 placas montadas** no modelo turnkey: 6 camadas, 1,6 mm, acabamento ENIG, vias cegas e via-in-pad. O total ficou em **US$ 600,32** sem impostos de importação. Os parâmetros estão em [Informações sobre orçamento](<STFake/Project Outputs for STFake/BOM/Informações sobre orçamento.md>).

## Créditos

- Circuito baseado no projeto de referência do ST-Link V2, da STMicroelectronics
- O firmware do ST-Link é da STMicroelectronics e não está neste repositório
- BOM gerada com o template de BOM da [FEDEVEL Academy](http://www.fedevel.com). O template não está neste repositório.

## Direitos

- Projeto (esquemático, layout, arquivos de fabricação e textos): © 2026 murilomjreis. Todos os direitos reservados.
- Os modelos 3D da pasta `STFake/3DModels` pertencem aos respectivos fabricantes e estão aqui só para a visualização da placa no Altium.
- ST-Link e STM32 são marcas da STMicroelectronics. Este é um projeto independente, sem ligação com a ST.
