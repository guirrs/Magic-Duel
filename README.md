# Magic Duel
# Magic Duel ⚔️ - Jogo de Duelo Mágico em C

<p align="center">
  <img src="https://img.shields.io/badge/status-concluído-green" alt="Status: Concluído">
  <img src="https://img.shields.io/badge/linguagem-C-blue" alt="Linguagem: C">
  <img src="https://img.shields.io/badge/paradigma-estruturado-orange" alt="Paradigma: Estruturado">
</p>

> **Nota:** Este projeto foi desenvolvido como um exercício prático para aplicar e consolidar conceitos fundamentais da **linguagem C** e da **programação estruturada**, focando na lógica de jogo, manipulação de dados e modularização do código.

## 📄 Sobre o Projeto

O **Magic Duel** é um jogo de RPG de texto baseado em turnos, onde dois magos se enfrentam em um duelo até que a vida de um deles chegue a zero. O projeto foi desenvolvido inteiramente em **C**, utilizando uma abordagem estruturada para organizar a lógica do jogo, o estado dos personagens e as interações do usuário.

O sistema foi projetado com foco na **modularidade**, separando as funcionalidades em diferentes arquivos de cabeçalho (`.h` ) e de implementação (`.c`). Essa organização permite um gerenciamento mais claro do código, facilitando a manutenção e a expansão de novas funcionalidades, como diferentes magias ou mecânicas de jogo.

---

## ✨ Funcionalidades Principais

*   **Sistema de Turnos:** O jogo alterna o controle entre o Jogador 1 e o Jogador 2.
*   **Atributos de Personagem:** Cada mago possui pontos de **Vida**, **Mana** e **Defesa**.
*   **Menu de Ações:** A cada turno, o jogador pode escolher entre três ações estratégicas:
    1.  **Ataque Normal:** Causa dano direto ao oponente.
    2.  **Ataque Especial:** Um ataque mais poderoso que consome Mana.
    3.  **Aumentar Defesa:** Aumenta o atributo de defesa, reduzindo o dano recebido nos próximos ataques.
*   **Lógica de Combate:** O dano causado é calculado com base no ataque do agressor e na defesa do alvo.
*   **Gerenciamento de Recursos:** Os jogadores devem gerenciar sua Mana para usar ataques especiais, adicionando uma camada tática ao duelo.
*   **Feedback em Tempo Real:** O console exibe o status de ambos os jogadores (Vida, Mana, Defesa) após cada ação, mantendo os jogadores informados sobre o estado da partida.

---

## 🛠️ Arquitetura e Tecnologias

O projeto foi construído utilizando **C puro**, sem bibliotecas externas, e compilado com **GCC**. A estrutura do código foi organizada de forma modular para separar as responsabilidades.

| Arquivo | Responsabilidade | Conceitos Aplicados |
| :--- | :--- | :--- |
| **`main.c`** | Orquestra o fluxo principal do jogo (game loop), inicializa os jogadores e controla os turnos. | `while`, `if/else`, chamadas de função. |
| **`jogadores.c` / `.h`** | Define a `struct` do jogador e implementa as funções que modificam seus atributos (receber dano, gastar mana, etc.). | `struct`, ponteiros, funções, encapsulamento de dados. |
| **`funcoes.c` / `.h`** | Contém a lógica central das ações do jogo, como os cálculos de ataque, defesa e a exibição do menu. | Funções, `switch/case`, operadores lógicos e aritméticos. |
| **`Makefile`** | Automatiza o processo de compilação do projeto, gerenciando as dependências entre os arquivos. | Compilação separada, regras de compilação, automação de build. |

---

## 🚀 Como Compilar e Executar

O projeto utiliza um `Makefile` para automatizar a compilação. Certifique-se de ter o `gcc` e o `make` instalados no seu sistema.

1.  Clone o repositório:
    ```bash
    git clone https://github.com/guirrs/Magic-Duel.git
    ```
2.  Navegue até o diretório do projeto:
    ```bash
    cd Magic-Duel
    ```
3.  Execute o comando `make` para compilar o projeto. Ele irá gerar o arquivo executável `magic_duel`.
    ```bash
    make
    ```
4.  Inicie o jogo:
    ```bash
    ./magic_duel
    ```
5.  Siga as instruções no console para jogar.

---

## 📜 Licença

Este projeto está sob a licença MIT.
