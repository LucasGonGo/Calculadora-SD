# Calculadora em SystemVerilog

Implementação de uma calculadora sequencial com 8 dígitos em displays de 7 segmentos. Suporta as operações soma, subtração, multiplicação, backspace e confirmação (=). Inclui testbench e scripts de simulação para ModelSim/Questa.

## Arquitetura

- Topo: [`calc_top`](src/calc_top.sv) integra [`calc`](src/calc.sv) (lógica/FSM) e [`ctrl`](src/ctrl.sv) (exibição).
- Núcleo: [`calc`](src/calc.sv) usa uma FSM com estados ESPERA_A, OP, ESPERA_B, RESULT e ERRO, constrói números decimais e executa operações (+, -, ×).
- Exibição: [`ctrl`](src/ctrl.sv) recebe `dig` e `pos` e atualiza 8 displays instanciando [`display`](src/display.sv).
- Teste/Simulação: [`tb_calc_top`](src/tb_calc_top.sv), [`sim.do`](src/sim.do), [`wave.do`](src/wave.do).

Sinais no topo ([`calc_top`](src/calc_top.sv)):
- Entradas: `cmd[3:0]`, `reset`, `clock`
- Saídas: `displays[7:0][6:0]`, `status[1:0]`

## Mapeamento de comandos

- Dígitos 0–9: 0000–1001
- +: 1010
- -: 1011
- ×: 1100
- =: 1110
- Backspace: 1111

Status ([`calc`](src/calc.sv)):
- 00 erro
- 01 ocupado
- 10 pronto
- 11 imprimindo

## Como simular (ModelSim/Questa)

1. Abra o terminal na pasta `src`.
2. Execute:
   ```sh
   vsim -do sim.do
   ```
O script compila tudo, carrega o testbench [`tb_calc_top`](src/tb_calc_top.sv), aplica as ondas de [`wave.do`](src/wave.do) e roda 500 ns. O testbench cobre:
- 123 + 1 =
- 50 - 15 =
- 6 × 2 =
- Backspace em 456 → 45

## Estrutura

- [`src/calc_top.sv`](src/calc_top.sv) — Integração topo.
- [`src/calc.sv`](src/calc.sv) — FSM e operações.
- [`src/ctrl.sv`](src/ctrl.sv) — Controle dos displays.
- [`src/display.sv`](src/display.sv) — Decoder 7 segmentos (0–9).
- [`src/tb_calc_top.sv`](src/tb_calc_top.sv) — Testbench.
- [`src/sim.do`](src/sim.do) — Script de simulação.
- [`src/wave.do`](src/wave.do) — Sinais/ondas.