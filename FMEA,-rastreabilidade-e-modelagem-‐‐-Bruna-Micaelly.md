# Análise e Controle de Risco de Produto

## Tabela FMEA

| ID | Função | Modo de Falha | Efeito da Falha | Causa Potencial | S | O | D | RPN | Ação de Controle |
|----|---------|---------|---------|---------|----|----|----|----|---------|
| F1 | Cadastro de Usuário | Cadastro com campos vazios | Informações incompletas no sistema | Falta de validação dos campos obrigatórios | 8 | 5 | 3 | 120 | Teste de validação de campos obrigatórios |
| F2 | Cadastro de Usuário | Cadastro com e-mail inválido | Usuário não recebe comunicações do sistema | Ausência de validação do formato do e-mail | 6 | 4 | 3 | 72 | Teste de validação de e-mail |
| F3 | Login | Usuário inexistente consegue acessar o sistema | Acesso indevido | Falha na validação das credenciais | 10 | 2 | 2 | 40 | Teste de autenticação |
| F4 | Login | Senha incorreta aceita pelo sistema | Comprometimento da segurança | Erro na validação da senha | 10 | 2 | 2 | 40 | Teste de senha inválida |
| F5 | Login | Acesso com campos vazios | Comportamento inesperado do sistema | Falta de validação dos campos obrigatórios | 9 | 4 | 2 | 72 | Teste de campos obrigatórios |

### Legenda

| Sigla | Significado |
|---------|---------|
| S | Severidade |
| O | Ocorrência |
| D | Detecção |
| RPN | Risk Priority Number (S × O × D) |

---

## Matriz FMEA

| Severidade \ Ocorrência | Baixa (1-3) | Média (4-6) | Alta (7-10) |
|---------|---------|---------|---------|
| Alta (8-10) | F3, F4 | F1, F5 | - |
| Média (5-7) | F2 | - | - |
| Baixa (1-4) | - | - | - |

---

## Conclusão

A análise FMEA identificou os principais riscos relacionados ao cadastro e autenticação de usuários do sistema Cuidar Bem. Os modos de falha levantados estão associados à validação de dados e controle de acesso. As ações propostas têm como objetivo reduzir a probabilidade de ocorrência das falhas por meio de testes funcionais e automatizados.

---

# Controle de Risco

## TF1 - Validação de Campos Vazios no Cadastro

**Modo de Falha Controlado:** F1

**Descrição do Teste:** Verificar se o sistema trata corretamente tentativas de cadastro com todos os campos vazios.

**Resultado Esperado:** O sistema deve impedir o cadastro ou exibir mensagem de validação.

---

## TF2 - Validação de E-mail Inválido

**Modo de Falha Controlado:** F2

**Descrição do Teste:** Verificar se o sistema rejeita endereços de e-mail em formato inválido.

**Resultado Esperado:** O sistema deve solicitar um endereço de e-mail válido.

---

## TF3 - Login com Usuário Inexistente

**Modo de Falha Controlado:** F3

**Descrição do Teste:** Verificar se o sistema impede autenticação utilizando usuário não cadastrado.

**Resultado Esperado:** Exibir mensagem de erro e bloquear o acesso.

---

## TF4 - Login com Senha Inválida

**Modo de Falha Controlado:** F4

**Descrição do Teste:** Verificar se o sistema rejeita autenticação quando a senha informada não corresponde ao usuário.

**Resultado Esperado:** Exibir mensagem de erro e bloquear o acesso.

---

## TF5 - Login com Campos Vazios

**Modo de Falha Controlado:** F5

**Descrição do Teste:** Verificar se o sistema exige preenchimento dos campos obrigatórios antes da autenticação.

**Resultado Esperado:** O sistema deve impedir o envio do formulário.

---

# Monitoramento: Rastreabilidade

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|---------|
| T1 - Cadastro válido | A | - | - | - | - | - | - | - | - | - |
| T2 - Cadastro valor mínimo | A | - | - | - | - | - | - | - | - | - |
| T3 - Cadastro campos vazios | A | - | - | - | - | A | - | - | - | - |
| T4 - Login válido | - | A | - | - | - | - | - | - | - | - |
| T5 - Login senha inválida | - | A | - | - | - | - | - | - | A | - |
| TF1 | - | - | - | - | - | A | - | - | - | - |
| TF2 | - | - | - | - | - | - | A | - | - | - |
| TF3 | - | - | - | - | - | - | - | A | - | - |
| TF4 | - | - | - | - | - | - | - | - | A | - |
| TF5 | - | - | - | - | - | - | - | - | - | A |

---

## Legenda

| Símbolo | Significado |
|---------|---------|
| P | Pendente |
| C | Em Construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se Aplica |

---

## Requisitos

| ID | Descrição |
|---------|---------|
| R1 | Permitir cadastro de usuários |
| R2 | Permitir autenticação de usuários |
| R3 | Validar dados de entrada |
| R4 | Garantir segurança no login |
| R5 | Validar campos obrigatórios |