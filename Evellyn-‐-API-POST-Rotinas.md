# Teste de API - POST /rotinas

## Técnica utilizada
Tabela de Decisão

| Condições | CT01 | CT02 | CT03 | CT04 |
|------------|------|------|------|------|
| Nome preenchido | Sim | Não | Sim | Sim |
| Frequência preenchida | Sim | Sim | Não | Sim |
| Horário preenchido | Sim | Sim | Sim | Não |
| Resultado esperado | Cadastro realizado | Erro de validação | Erro de validação | Erro de validação |

## Resultado dos testes

| Caso | Cenário | Resultado Esperado | Resultado Obtido | Status |
|-------|----------|----------|----------|----------|
| CT01 | Todos os campos preenchidos | Cadastro realizado | 201 Created | Aprovado |
| CT02 | Nome vazio | Erro de validação | 201 Created | Reprovado |
| CT03 | Frequência vazia | Erro de validação | 201 Created | Reprovado |
| CT04 | Horário vazio | Erro de validação | 201 Created | Reprovado |

## Observação

Durante os testes foi observado que a API aceita o cadastro de rotinas mesmo quando alguns campos estão vazios. Por esse motivo os casos CT02, CT03 e CT04 foram considerados reprovados.
<img width="1124" height="604" alt="API POST ROTINA" src="https://github.com/user-attachments/assets/e6a32937-9f7d-4dea-a1a9-e882fa617a07" />
