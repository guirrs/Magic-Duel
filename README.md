# Magic Duel ⚔️ - Jogo Interativo com Hardware em C

<p align="center">
  <img src="https://img.shields.io/badge/status-concluído-green" alt="Status: Concluído">
  <img src="https://img.shields.io/badge/plataforma-microcontrolador-blue" alt="Plataforma: Microcontrolador">
  <img src="https://img.shields.io/badge/linguagem-C-purple" alt="Linguagem: C">
</p>

> **Nota:** Este projeto é uma implementação de um jogo de RPG em C que integra **hardware físico**, como sensores e displays, para criar uma experiência de jogo interativa. O desenvolvimento foca na comunicação entre um módulo de controle (as ações do jogador ) e um módulo de console (a lógica do jogo).

## 📄 Sobre o Projeto

O **Magic Duel** é um jogo de RPG interativo onde dois magos se enfrentam em um duelo por turnos. **O objetivo de cada jogador é reduzir os pontos de vida do adversário a zero**, utilizando um conjunto de ações mágicas.

Diferente de um jogo tradicional, as ações são executadas a partir de **componentes físicos**, como botões e sensores, e o resultado da batalha é exibido em um **display LCD**.

O projeto foi desenvolvido em **C** para um **microcontrolador**, com uma arquitetura que divide o sistema em duas responsabilidades principais:

1.  **Módulo de Controle (`main.controle`):** Uma unidade de hardware responsável por capturar as ações do jogador. Ele lê os botões de ação e um sensor de temperatura/umidade (DHT) para determinar o tipo e a intensidade das ações.
2.  **Módulo de Console (`main.console`):** O "cérebro" do jogo. Ele recebe os comandos do módulo de controle, processa a lógica do combate (dano, defesa, turnos) e envia o estado atualizado do jogo para ser exibido no hardware.

Essa arquitetura simula um sistema embarcado real, onde a interface do usuário (hardware) é desacoplada da lógica de processamento.

---

## ✨ Funcionalidades e Mecânicas

*   **Controle via Hardware:** As ações do jogador são escolhidas através de botões físicos.
*   **Ataques Baseados em Sensor (DHT):** A mecânica de ataque utiliza um sensor de temperatura e umidade para criar uma jogabilidade única:
    *   **Ataque de Fogo:** A força do ataque é determinada pela **temperatura**. O jogador deve aquecer o sensor para causar mais dano.
    *   **Defesa de Gelo:** A eficácia da defesa é baseada na **umidade**. O jogador deve aumentar a umidade no sensor para fortalecer sua defesa.
*   **Sistema de Turnos:** O jogo alterna o controle entre os dois jogadores.
*   **Atributos de Personagem:** Cada mago possui pontos de **Vida** e **Mana**.
*   **Feedback Visual em LCD:** O status do jogo (Vida, Mana, alertas) é exibido em tempo real em um ou mais displays LCD.

---

## 🎮 Como Jogar: O Menu de Ações

Em seu turno, o jogador utiliza os botões físicos para escolher uma das seguintes ações:

| Ação | Botão | Como Executar | Efeito no Jogo |
| :--- | :--- | :--- | :--- |
| 🔥 **Ataque de Fogo** | Botão 1 | Pressione e **aqueça o sensor DHT** (com ar quente, por exemplo). | Causa dano ao oponente. A força do ataque é proporcional à temperatura lida no sensor. |
| ❄️ **Defesa de Gelo** | Botão 2 | Pressione e **aumente a umidade no sensor DHT** (soprando perto dele). | Aumenta seu atributo de defesa, reduzindo o dano recebido no próximo turno. |
| ⚡ **Ataque de Raio** | Botão 3 | Apenas pressione o botão. | Causa uma quantidade fixa de dano. A mecânica completa não foi finalizada devido ao prazo do projeto. |

---

## 🛠️ Arquitetura e Tecnologias

O sistema é projetado para rodar em um microcontrolador (como um ESP32 ou Arduino) programado em C.

| Componente | Hardware Utilizado | Responsabilidade | Conceitos Aplicados |
| :--- | :--- | :--- | :--- |
| **`main.controle`** | `Microcontrolador`, `Botões`, `Sensor DHT11/22` | Ler as entradas físicas do jogador (botões) e os dados do sensor (temperatura/umidade). Enviar os comandos para o módulo `main.console`. | Leitura de I/O digital, comunicação serial/I2C, leitura de sensores. |
| **`main.console`** | `Microcontrolador`, `Display LCD 16x2` | Receber os comandos, aplicar a lógica do jogo (cálculo de dano, turnos), gerenciar os `structs` dos jogadores e exibir o status no LCD. | `structs`, ponteiros, `switch/case`, gerenciamento de estado, controle de display. |
| **`funcoes.c` / `.h`** | N/A | Abstrai as regras de combate e as modificações nos atributos dos jogadores, sendo reutilizado por ambos os módulos. | Modularização, encapsulamento de lógica. |
| **`Makefile`** | N/A | Automatiza a compilação do firmware para o microcontrolador-alvo. | Compilação cruzada (cross-compilation), gerenciamento de dependências. |

---

## 🚀 Como Replicar o Projeto

### Montagem do Hardware

*   **Módulo de Controle:**
    *   1x Microcontrolador
    *   3x Botões (Push-buttons)
    *   1x Sensor de Temperatura e Umidade (DHT11 ou DHT22)
*   **Módulo de Console:**
    *   1x Microcontrolador
    *   1x Display LCD I2C 16x2

*A pinagem exata dependerá do microcontrolador escolhido. Conecte os botões a pinos digitais, o sensor DHT a um pino de dados e o display LCD aos pinos I2C (SDA/SCL).*

### Compilação e Upload

1.  Clone o repositório:
    ```bash
    git clone https://github.com/guirrs/Magic-Duel.git
    ```
2.  Navegue até o diretório do projeto:
    ```bash
    cd Magic-Duel
    ```
3.  Configure o `Makefile` para a sua placa e porta serial.
4.  Execute `make flash` (ou um comando similar ) para compilar e fazer o upload do firmware.
    ```bash
    make flash
    ```

---

## 📜 Licença

Este projeto está sob a licença MIT.

O projeto original:  https://github.com/Jvmlins2/ProjetoX
