# Rule: Controle Físico ESP32 + Jogo 2D Godot

## Contexto do Projeto
- Estamos construindo um controle físico com ESP32 DevKit V1 (30 pinos, ESP-WROOM-32) para o jogo 2D em Godot deste repositório.
- Comunicação: USB Serial (115200 bps) -> Ponte em Python (`controller/bridge/`) -> Godot.
- A pasta `controller/` contém `firmware/` (ESP32) e `bridge/` (Python), isolada do editor do Godot via arquivo vazio `controller/.gdignore`.

## Materiais Disponíveis
- 1x ESP32 DevKit V1 (30 pinos)
- 1x Módulo Joystick Dual-Axis HW-504 (estilo PS2: GND, +5V, VRx, VRy, SW)
- 1x Protoboard
- 4x Botões táteis de cores variadas
- LEDs de cores variadas

## Regras Obrigatórias de Hardware (NÃO ALTERAR SEM AVISO)
- Placa: ESP32 DevKit V1 (ADC de 12 bits: leituras de `0` a `4095`).
- **SEGURANÇA ELÉTRICA:** Alimentar o pino `+5V` do joystick HW-504 em **3.3V** no ESP32 (NUNCA em 5V/VIN, para não danificar as entradas ADC).
- **LEDs:** Sempre usar resistor limitador de corrente (220Ω a 330Ω) em série nos pinos GPIO.
- **Pinout Oficial:**
  - Joystick `GND` -> `GND`
  - Joystick `+5V` -> `3.3V`
  - Joystick `VRx` -> `GPIO34` (ADC1_6, Input Only) — Eixo X (andar esquerda/direita)
  - Joystick `VRy` -> `GPIO35` (ADC1_7, Input Only) — Eixo Y (para cima = pulo)
  - Joystick `SW`  -> `GPIO32` (`INPUT_PULLUP`, ativo LOW) — Botão central opcional
  - Botão 1 (`B1`) -> `GPIO25` (`INPUT_PULLUP`, ativo LOW) — Ação reprogramável 1
  - Botão 2 (`B2`) -> `GPIO26` (`INPUT_PULLUP`, ativo LOW) — Ação reprogramável 2
  - Botão 3 (`B3`) -> `GPIO27` (`INPUT_PULLUP`, ativo LOW) — Ação reprogramável 3
  - Botão 4 (`B4`) -> `GPIO14` (`INPUT_PULLUP`, ativo LOW) — Botão extra (pausa / modo remap)
  - LED Status 1   -> `GPIO18` (`OUTPUT`, com resistor) — Indicador de conexão USB
  - LED Status 2   -> `GPIO19` (`OUTPUT`, com resistor) — Indicador de ação / modo remap
- **Pinos PROIBIDOS:** `GPIO1` (TX0), `GPIO3` (RX0), `GPIO2`, `GPIO5`, `GPIO12`, `GPIO15`.
- **Restrição Input-Only:** NUNCA configurar `INPUT_PULLUP` ou `OUTPUT` em `GPIO34`, `GPIO35`, `GPIO36` ou `GPIO39`.

## Requisitos de Firmware (ESP32)
1. **ADC e Calibração:** Usar `analogReadResolution(12)` (0–4095) e calibrar o ponto central do analógico nos primeiros 500 ms após o boot.
2. **Deadzone:** Aplicar zona morta ao redor do centro calibrado (ex.: ±250 a ±350 em 12-bit, ou ±0.15 se normalizado) para evitar drift.
3. **Pulo no Analógico para Cima:** Tratar o eixo Y com limiar claro + detecção de borda/histerese para ativar o pulo ao empurrar o analógico para cima.
4. **Botões e Debounce:** Aplicar debounce por software (25–40 ms) em `SW`, `B1`, `B2`, `B3` e `B4`. Inverter a lógica do `INPUT_PULLUP` (`!digitalRead(pin)`) para enviar sempre `1` = pressionado e `0` = solto.
5. **Protocolo USB Serial:** Enviar linhas CSV leves a ~60 Hz (a cada ~16 ms) em 115200 bps no formato:
   `X,Y,SW,B1,B2,B3,B4\n`

## Requisitos de Integração (Ponte Python + Godot)
1. **Botões Reprogramáveis:** O ESP32 envia apenas os IDs fixos (`B1`, `B2`, `B3`, `B4`, `SW`). O mapeamento para as ações do jogo fica configurável em `controller/bridge/mappings.json` ou no `InputMap` do Godot.
2. **Inspeção Prévia:** Antes de escrever a integração, ler `project.godot` na raiz do repositório para usar os nomes exatos das ações já configuradas em `[input]`.
3. **Isolamento do Godot:**
   - Garantir que `controller/.gdignore` exista para o Godot ignorar a pasta `controller/`.
   - Se usar ponte via UDP local (`127.0.0.1`), criar um script **Autoload** separado (ex.: `ControllerBridge.gd`) sem modificar os scripts originais do jogador.
