# Monitoramento: Rastreabilidade

Esta página apresenta a **Matriz de Rastreabilidade** do nosso projeto de auxílio à saúde e medicamentos para idosos. O objetivo desta matriz é mapear e garantir que cada requisito de software e cada modo de falha (identificado no nosso FMEA) possuam testes correspondentes, acompanhando o estado atual de cada validação.

---

## 1. Legenda de Índices e Identificadores

### Requisitos do Sistema (R)
* **R1:** Cadastro e agendamento de medicamentos (nome, dosagem e horário).
* **R2:** Disparo de alertas visuais e sonoros de medicamentos.
* **R3:** Tela de Perfil do usuário (dados cadastrais e contatos de emergência).
* **R4:** Histórico de medicamentos tomados (relatório diário).
* **R5:** Controle de acessibilidade (tamanho de fonte flexível e alto contraste).

### Modos de Falha do FMEA (F)
* **F1:** Alarme de medicamento não dispara no horário (serviço de background trava).
* **F2:** Alarme dispara com o nome do remédio trocado (erro no banco).
* **F3:** Botão "Editar Perfil" não responde ao clique (erro de interface).
* **F4:** Relatório de remédios mostra dados duplicados (cliques repetidos).
* **F5:** Letras diminuem sozinhas ou layout quebra ao girar a tela (falha de responsividade).

### Testes de Aceite - Requisitos (T)
* **T1:** Validação do fluxo de cadastro completo de um novo remédio.
* **T2:** Teste de interface do Perfil do Usuário e salvamento de dados.
* **T3:** Verificação da geração do relatório de histórico.

### Testes de Controle - Falhas (TF)
* **TF1:** Teste de persistência e disparo em Segundo Plano (Background).
* **TF2:** Teste de consistência de chaves estrangeiras no Banco de Dados.
* **TF3:** Teste de estresse de cliques repetidos (Debounce).
* **TF4:** Teste de consistência de layout com fontes grandes (Acessibilidade).

---

## 2. Legenda dos Estados dos Testes
* **P:** Pendente (Não iniciado)
* **C:** Em construção
* **I:** Implementado (Pronto para rodar)
* **A:** Aprovado (Passou no teste)
* **R:** Reprovado (Encontrou erro)
* **-:** Não se aplica

---

## 3. Matriz de Rastreabilidade

A tabela abaixo cruza cada linha de teste com as colunas de requisitos (R) e modos de falha (F), indicando o progresso atual do desenvolvimento do nosso produto.

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **T1** |  A  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |
| **T2** |  -  |  -  |  I  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |
| **T3** |  -  |  -  |  -  |  C  |  -  |  -  |  -  |  -  |  -  |  -  |
| **TF1** |  -  |  -  |  -  |  -  |  -  |  P  |  -  |  -  |  -  |  -  |
| **TF2** |  -  |  -  |  -  |  -  |  -  |  -  |  A  |  -  |  -  |  -  |
| **TF3** |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  C  |  -  |
| **TF4** |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  -  |  I  |