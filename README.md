## Chave Eletrônica RFID

**Controle de acesso com cartão RFID, display OLED e servo motor**

`C` · `Raspberry Pi Pico` · `Pico SDK` · `SPI (MFRC522)` · `I2C (SSD1306)` · `PWM (servo e buzzer)`

[Compilação](#compilação-e-gravação) · [Funcionamento](#funcionamento) · [Hardware](#hardware) · [Segurança](#segurança)

<img src="docs/arquitetura.png" alt="Diagrama de arquitetura da chave eletrônica RFID" width="820">

Sistema embarcado de controle de acesso: o leitor RFID lê o identificador (UID) do cartão, o Raspberry Pi Pico compara com os usuários cadastrados e responde com mensagem no display, LEDs, sinal sonoro e acionamento de um servo motor que simula a trava de uma porta.

**Residência tecnológica EmbarcaTech · Isabel Conceição Sousa**

> **Status do repositório:** o código-fonte das pastas `src/` e `inc/` está em atualização e será adicionado. A configuração de compilação (`CMakeLists.txt`) já descreve a organização final.

### Sumário

- [Descrição do problema](#descrição-do-problema)
- [Objetivo](#objetivo)
- [Tecnologias](#tecnologias)
- [Hardware](#hardware)
- [Estrutura de pastas](#estrutura-de-pastas)
- [Compilação e gravação](#compilação-e-gravação)
- [Funcionamento](#funcionamento)
- [Regras de acesso](#regras-de-acesso)
- [Decisões de projeto](#decisões-de-projeto)
- [Limitações e próximos passos](#limitações-e-próximos-passos)
- [Segurança](#segurança)

### Descrição do problema

Chaves físicas podem ser copiadas, perdidas e não registram quem entrou. Laboratórios, salas e armários compartilhados precisam de uma forma simples de liberar o acesso apenas a pessoas autorizadas.

### Objetivo

- ler o UID de cartões e tags RFID de 13,56 MHz;
- comparar o UID com uma lista de usuários autorizados;
- informar o resultado no display, nos LEDs e no buzzer;
- acionar um servo motor para simular a abertura da trava;
- permitir o cadastro de novos cartões por um botão físico.

### Tecnologias

| Tecnologia | Uso |
|---|---|
| C e Raspberry Pi Pico SDK | Firmware |
| SPI | Comunicação com o leitor MFRC522 |
| I2C | Comunicação com o display SSD1306 |
| PWM | Controle do servo motor e dos buzzers |
| CMake | Compilação, com saída `.uf2` |
| USB serial | Mensagens de acompanhamento |

### Hardware

| Componente | Interface | Função |
|---|---|---|
| Raspberry Pi Pico | – | Processamento e controle |
| Leitor RFID MFRC522 | SPI | Leitura do UID dos cartões |
| Display OLED SSD1306 | I2C | Mensagens de acesso e cadastro |
| LEDs | GPIO | Indicação de acesso autorizado ou negado |
| Buzzers | PWM | Sinal sonoro de confirmação ou recusa |
| Servo motor | PWM | Simulação da trava |
| Botão | GPIO | Entrada no modo de cadastro |

### Estrutura de pastas

```
chave-eletronica-rfid/
├── src/
│   ├── main/        # Lógica da aplicação (chave_eletronica_rfid.c)
│   ├── rfid/        # Leitura dos cartões (leitor_rfid.c)
│   ├── display/     # Mensagens no OLED (display_oled.c)
│   └── lib/         # Driver do MFRC522 (mfrc522.c)
├── inc/             # Suporte ao display SSD1306 (ssd1306_i2c.c)
├── docs/arquitetura.png
├── CMakeLists.txt
└── pico_sdk_import.cmake
```

### Compilação e gravação

Requer o Raspberry Pi Pico SDK (a extensão **Raspberry Pi Pico** do VS Code instala SDK, toolchain ARM e CMake).

```bash
mkdir build && cd build
cmake ..
make
```

Para gravar: segure o botão **BOOTSEL**, conecte o cabo USB, solte o botão e copie `chave_eletronica_rfid.uf2` para a unidade **RPI-RP2**.

### Funcionamento

1. Ao aproximar um cartão, o MFRC522 lê o UID e envia ao Pico pela interface SPI.
2. O Pico compara o UID com a lista de usuários cadastrados.
3. Acesso autorizado: mensagem no display, LED e sinal sonoro de confirmação e servo na posição de abertura.
4. Acesso negado: mensagem no display, LED e sinal sonoro de recusa, com a trava mantida fechada.
5. O botão físico permite cadastrar novos cartões na lista de usuários autorizados.

### Regras de acesso

- Somente UIDs cadastrados liberam o acesso.
- O cadastro aceita até 10 usuários.
- Os cadastros ficam em memória e são perdidos ao desligar a placa.

### Decisões de projeto

| Decisão | Motivo |
|---|---|
| Código dividido em módulos (RFID, display, aplicação) | Cada periférico pode ser testado e reaproveitado separadamente |
| Feedback em três canais (display, LED e som) | O usuário entende o resultado mesmo sem olhar para a tela |
| Servo no lugar de uma fechadura real | Permite demonstrar o funcionamento com segurança |

### Limitações e próximos passos

- Gravar os cadastros na memória flash para não perdê-los ao desligar.
- Registrar data e hora de cada acesso e enviar o histórico por Wi-Fi (Pico W).
- Adicionar uma senha ou um segundo fator além do cartão.

### Segurança

O UID de cartões RFID comuns pode ser copiado, então ele não é uma autenticação forte. Este é um projeto educacional e não deve ser usado como fechadura real sem medidas adicionais. Os UIDs cadastrados no código são ilustrativos.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
