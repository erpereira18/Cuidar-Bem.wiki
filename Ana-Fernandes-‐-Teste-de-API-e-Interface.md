# Modelagem de Teste de API — Análise de Valor Limite

## Endpoint
POST /rotinas

## Análise de Valor Limite — Campo: horario
Regra de negócio: O horário permitido para agendar uma rotina deve estar entre o início do dia comercial às 06:00 e o término às 22:00.

| Índice | Limite | Descrição | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| P1 | Fora do limite inferior | Horário imediatamente anterior ao permitido (05:59) | Horário antes do período permitido |
| P2 | Limite inferior exato | Horário de início exato permitido (06:00) | Registrado com sucesso |
| P3 | Limite superior exato | Horário de término exato permitido (22:00) | Registrado com sucesso |
| P4 | Fora do limite superior | Horário imediatamente posterior ao permitido (22:01) | Horário após o período permitido |

## Casos de teste

### CT01 — Partição P1: Fora do limite inferior
```json
{
  "nome": "Ana",
  "horario": "05:59"
}
### CT02 — Partição P2: Limite inferior exato
{
  "nome": "Ana",
  "horario": "06:00"
}
#### CT03 — Partição P3: Limite superior exato
{
  "nome": "Ana",
  "horario": "22:00"
}
### CT04 — Partição P4: Fora do limite superior
{
  "nome": "Ana",
  "horario": "22:01"
}

# Documentação da API — Cadastro de Rotina

## Endpoint
POST /rotinas

## Descrição
Responsável pelo cadastro de novas rotinas de cuidados no sistema.

## Requisição
### Headers
* `Content-Type`: `application/json`

### Body
```json
{
  "nome": "string",
  "horario": "HH:MM"
}


# Relatório de Execução de Testes — API de Cadastro de Rotina

## Endpoint testado
POST /rotinas

## Ambiente de testes
* **Ferramenta:** Postman
* **Ambiente:** Local (localhost)
* **Base URL:** http://localhost:8080
* **Data de execução:** 01/06/2026

---

## Casos de Teste e Evidências

### CT01 — Cadastro com dados válidos (Limite inferior)
* **Resultado esperado:** 201 — Registrado com sucesso
* **Resultado obtido:** 201 — Registrado com sucesso
* **Status:** Aprovado
* **Evidência (Response Body - Postman):**
```json
{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "id": 1780360423267,
    "nome": "Ana",
    "horario": "06:00"
  }
}