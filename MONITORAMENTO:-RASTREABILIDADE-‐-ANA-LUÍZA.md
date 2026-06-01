# Monitoramento: Rastreabilidade

Esta página apresenta a **Matriz de Rastreabilidade** do nosso projeto de auxílio à saúde e medicamentos para idosos. Como o grupo é composto por 5 integrantes, a matriz possui uma linha para cada teste, totalizando 25 testes de aceite e 25 testes de controle de falhas (5 de cada por integrante), mapeados com os requisitos do sistema (R) e modos de falha (F).

---

## 1. Identificadores de Referência

### Requisitos do Sistema (R)
* **R1:** Cadastro e agendamento de medicamentos.
* **R2:** Disparo de alertas visuais e sonoros de remédios.
* **R3:** Tela de Perfil do usuário e contatos de emergência.
* **R4:** Histórico e relatórios de medicamentos tomados.
* **R5:** Funções de acessibilidade (fontes grandes e alto contraste).

### Modos de Falha do FMEA (F)
* **F1:** Alarme não dispara no horário por travamento de background.
* **F2:** Alarme dispara com dados trocados por erro de banco.
* **F3:** Interface/Botões travados por erro de renderização de script.
* **F4:** Histórico duplicado por cliques repetidos no botão.
* **F5:** Quebra de layout e sumiço de textos ao girar a tela.

---

## 2. Legenda dos Estados
* **P:** Pendente | **C:** Em construção | **I:** Implementado | **A:** Aprovado | **-:** Não se aplica

---

## 3. Matriz de Rastreabilidade

| Teste | Integrante | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1** | Integrante 1 | A | - | - | - | - | - | - | - | - | - |
| **T2** | Integrante 1 | A | - | - | - | - | - | - | - | - | - |
| **T3** | Integrante 1 | A | - | - | - | - | - | - | - | - | - |
| **T4** | Integrante 1 | A | - | - | - | - | - | - | - | - | - |
| **T5** | Integrante 1 | A | - | - | - | - | - | - | - | - | - |
| **T6** | Integrante 2 | - | I | - | - | - | - | - | - | - | - |
| **T7** | Integrante 2 | - | I | - | - | - | - | - | - | - | - |
| **T8** | Integrante 2 | - | I | - | - | - | - | - | - | - | - |
| **T9** | Integrante 2 | - | I | - | - | - | - | - | - | - | - |
| **T10** | Integrante 2 | - | I | - | - | - | - | - | - | - | - |
| **T11** | Integrante 3 | - | - | A | - | - | - | - | - | - | - |
| **T12** | Integrante 3 | - | - | A | - | - | - | - | - | - | - |
| **T13** | Integrante 3 | - | - | A | - | - | - | - | - | - | - |
| **T14** | Integrante 3 | - | - | A | - | - | - | - | - | - | - |
| **T15** | Integrante 3 | - | - | A | - | - | - | - | - | - | - |
| **T16** | Integrante 4 | - | - | - | C | - | - | - | - | - | - |
| **T17** | Integrante 4 | - | - | - | C | - | - | - | - | - | - |
| **T18** | Integrante 4 | - | - | - | C | - | - | - | - | - | - |
| **T19** | Integrante 4 | - | - | - | C | - | - | - | - | - | - |
| **T20** | Integrante 4 | - | - | - | C | - | - | - | - | - | - |
| **T21** | Integrante 5 | - | - | - | - | I | - | - | - | - | - |
| **T22** | Integrante 5 | - | - | - | - | I | - | - | - | - | - |
| **T23** | Integrante 5 | - | - | - | - | I | - | - | - | - | - |
| **T24** | Integrante 5 | - | - | - | - | I | - | - | - | - | - |
| **T25** | Integrante 5 | - | - | - | - | I | - | - | - | - | - |
| **TF1** | Integrante 1 | - | - | - | - | - | P | - | - | - | - |
| **TF2** | Integrante 1 | - | - | - | - | - | P | - | - | - | - |
| **TF3** | Integrante 1 | - | - | - | - | - | P | - | - | - | - |
| **TF4** | Integrante 1 | - | - | - | - | - | P | - | - | - | - |
| **TF5** | Integrante 1 | - | - | - | - | - | P | - | - | - | - |
| **TF6** | Integrante 2 | - | - | - | - | - | - | A | - | - | - |
| **TF7** | Integrante 2 | - | - | - | - | - | - | A | - | - | - |
| **TF8** | Integrante 2 | - | - | - | - | - | - | A | - | - | - |
| **TF9** | Integrante 2 | - | - | - | - | - | - | A | - | - | - |
| **TF10** | Integrante 2 | - | - | - | - | - | - | A | - | - | - |
| **TF11** | Integrante 3 | - | - | - | - | - | - | - | I | - | - |
| **TF12** | Integrante 3 | - | - | - | - | - | - | - | I | - | - |
| **TF13** | Integrante 3 | - | - | - | - | - | - | - | I | - | - |
| **TF14** | Integrante 3 | - | - | - | - | - | - | - | I | - | - |
| **TF15** | Integrante 3 | - | - | - | - | - | - | - | I | - | - |
| **TF16** | Integrante 4 | - | - | - | - | - | - | - | - | C | - |
| **TF17** | Integrante 4 | - | - | - | - | - | - | - | - | C | - |
| **TF18** | Integrante 4 | - | - | - | - | - | - | - | - | C | - |
| **TF19** | Integrante 4 | - | - | - | - | - | - | - | - | C | - |
| **TF20** | Integrante 4 | - | - | - | - | - | - | - | - | C | - |
| **TF21** | Integrante 5 | - | - | - | - | - | - | - | - | - | I |
| **TF22** | Integrante 5 | - | - | - | - | - | - | - | - | - | I |
| **TF23** | Integrante 5 | - | - | - | - | - | - | - | - | - | I |
| **TF24** | Integrante 5 | - | - | - | - | - | - | - | - | - | I |
| **TF25** | Integrante 5 | - | - | - | - | - | - | - | - | - | I |