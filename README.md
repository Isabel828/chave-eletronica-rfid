## Chave eletrônica com RFID — EmbarcaTech

Projeto acadêmico em C para Raspberry Pi Pico, com leitura de cartões RFID MFRC522, display OLED SSD1306, LEDs de status, buzzers e servo motor para simulação de controle de acesso.

<img src="docs/arquitetura.png" alt="Diagrama de arquitetura da chave eletrônica RFID" width="820">

### Funcionalidades
- Leitura do UID de cartões RFID e comparação com usuários cadastrados.
- Feedback de acesso autorizado ou negado via OLED, LEDs e sinal sonoro.
- Acionamento de servo para simular abertura da trava.
- Cadastro de até dez usuários via botão físico (armazenamento em memória, sem persistência).

### Tecnologias
C, Raspberry Pi Pico SDK, CMake, SPI, I2C, PWM, MFRC522 e SSD1306.

### Organização
- `src/main/`: lógica da aplicação.
- `src/rfid/`: leitura RFID.
- `src/display/`: mensagens no OLED.
- `src/lib/`: driver MFRC522.
- `inc/`: suporte ao SSD1306.
- `CMakeLists.txt`: configuração de compilação.

### Compilação
Requer Pico SDK, toolchain ARM e CMake.

```bash
mkdir build && cd build
cmake ..
make
```

Grave o arquivo `chave_eletronica_rfid.uf2` gerado na placa em modo BOOTSEL.

### Observações de segurança
Os UIDs de cartões não são autenticação forte, pois podem ser clonados. O projeto é educacional e não deve ser usado como fechadura de segurança real sem medidas adicionais. Os UIDs cadastrados no código são ilustrativos.

### Contexto e créditos
Projeto acadêmico da residência EmbarcaTech. Driver MFRC522 e suporte ao SSD1306 baseados em bibliotecas de código aberto.

### Autora

Isabel Conceição Sousa · [LinkedIn](https://www.linkedin.com/in/isabel-sousa-49b588197) · [GitHub](https://github.com/Isabel828)
