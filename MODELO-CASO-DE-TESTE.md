# Modelo de Caso de Teste (Template e Instruções)

Esta página define o padrão e as instruções que o grupo utiliza para documentar a modelagem de casos de teste de caixa-preta do nosso aplicativo de saúde para idosos.

## 1. Instruções para Criação
Cada caso de teste deve ser mapeado diretamente aos requisitos (R) ou aos modos de falha (F) do FMEA de produto. Devem ser aplicadas as três técnicas obrigatórias:
* **Partição de Equivalência (PE):** Divisão dos dados de entrada em classes válidas e inválidas.
* **Análise de Valor de Borda (AVB):** Teste focado nos limites extremos dos campos (mínimo, máximo, imediatamente antes e depois).
* **Tabela de Decisão (TD):** Mapeamento de combinações complexas de regras de negócio e suas respectivas ações.

---

## 2. Template Padrão do Caso de Teste

| ID do Caso de Teste | [Ex: CT-01] |
| :--- | :--- |
| **Nome do Teste** | Descrição suscinta do objetivo do teste. |
| **Referência** | [Requisito R#x ou Modo de Falha F#x] |
| **Técnica Aplicada** | [Partição de Equivalência / Valor de Borda / Tabela de Decisão] |
| **Pré-condições** | Estado em que o sistema deve estar antes do início do teste. |
| **Dados de Entrada** | Valores específicos que serão digitados ou simulados. |
| **Passo a Passo** | 1. Primeiro passo.<br>2. Segundo passo. |
| **Resultado Esperado** | O que o software deve fazer se estiver funcionando corretamente. |