# Análise e Controle de Risco de Produto

## Tabela FMEA

| ID | Função do Produto | Modo de Falha | Efeito da Falha | Possível Causa | S | O | D | RPN | Ação Recomendada |
|---|---|---|---|---|---:|---:|---:|---:|---|
| F1 | Cadastrar medicamento | Nome do medicamento não informado | Medicamento fica sem identificação | Falta de validação do campo nome | 8 | 6 | 4 | 192 | Criar teste para cadastro com nome vazio |
| F2 | Cadastrar medicamento | Medicamento duplicado | Usuário pode visualizar registros repetidos | Ausência de verificação de duplicidade | 6 | 5 | 5 | 150 | Criar teste para cadastro de medicamento repetido |
| F3 | Listar medicamentos | Lista retorna vazia mesmo com registros | Usuário não consegue visualizar medicamentos cadastrados | Falha no retorno da API | 7 | 3 | 4 | 84 | Criar teste de listagem após cadastro |
| F4 | Cadastrar medicamento | Medicamento não é persistido | Informação cadastrada é perdida | Falha no armazenamento dos dados | 9 | 4 | 4 | 144 | Criar teste para cadastrar e consultar o medicamento |
| F5 | Consultar medicamentos | Medicamento cadastrado não aparece na listagem | Usuário não consegue confirmar o cadastro | Falha na recuperação dos dados | 8 | 3 | 4 | 96 | Criar teste para validar exibição na listagem |

## Legenda

| Campo | Significado |
|---|---|
| S | Severidade |
| O | Ocorrência |
| D | Detecção |
| RPN | Severidade × Ocorrência × Detecção |

## Matriz FMEA

| Severidade / Ocorrência | Baixa | Média | Alta |
|---|---|---|---|
| Alta | F5 | F1, F4 | - |
| Média | F3 | F2 | - |
| Baixa | - | - | - |

## Riscos Prioritários

| Prioridade | Modo de Falha | RPN |
|---|---|---:|
| 1 | F1 - Nome do medicamento não informado | 192 |
| 2 | F2 - Medicamento duplicado | 150 |
| 3 | F4 - Medicamento não é persistido | 144 |


***
# Controle de Risco

| Teste | Modo de Falha Controlado | Descrição do Teste | Resultado Esperado |
|---|---|---|---|
| TF1 | F1 | Cadastrar medicamento com o campo nome vazio | O sistema deve impedir ou evidenciar o comportamento inadequado |
| TF2 | F2 | Cadastrar o mesmo medicamento mais de uma vez | O sistema deve identificar ou evidenciar duplicidade |
| TF3 | F3 | Consultar a lista de medicamentos após cadastro | A lista deve retornar os medicamentos cadastrados |
| TF4 | F4 | Cadastrar medicamento e consultar novamente em seguida | O medicamento deve permanecer disponível |
| TF5 | F5 | Cadastrar medicamento e verificar se aparece na listagem | O medicamento deve ser exibido corretamente |

***
# Monitoramento: Rastreabilidade

## Requisitos

| ID | Requisito |
|---|---|
| R1 | O sistema deve permitir cadastrar medicamentos |
| R2 | O sistema deve permitir listar medicamentos |
| R3 | O sistema deve exibir a tela de medicamentos |
| R4 | O sistema deve permitir abrir o modal de novo medicamento |
| R5 | O sistema deve exibir o botão de cadastro de medicamento |

## Modos de Falha

| ID | Modo de Falha |
|---|---|
| F1 | Nome do medicamento não informado |
| F2 | Medicamento duplicado |
| F3 | Lista retorna vazia mesmo com registros |
| F4 | Medicamento não é persistido |
| F5 | Medicamento cadastrado não aparece na listagem |

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5 |
|---|---|---|---|---|---|---|---|---|---|---|
| T1 | A | - | - | - | - | - | - | - | - | - |
| T2 | - | A | - | - | - | - | - | - | - | - |
| T3 | - | - | A | - | - | - | - | - | - | - |
| T4 | - | - | - | A | - | - | - | - | - | - |
| T5 | - | - | - | - | A | - | - | - | - | - |
| TF1 | - | - | - | - | - | A | - | - | - | - |
| TF2 | - | - | - | - | - | - | A | - | - | - |
| TF3 | - | - | - | - | - | - | - | A | - | - |
| TF4 | - | - | - | - | - | - | - | - | A | - |
| TF5 | - | - | - | - | - | - | - | - | - | A |

## Legenda

| Estado | Significado |
|---|---|
| P | Pendente |
| C | Em construção |
| I | Implementado |
| A | Aprovado |
| R | Reprovado |
| - | Não se aplica |
