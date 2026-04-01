# RF1
**Cadastro de receita médica**
* O sistema deve permitir que o usuário cadastre as receitas médicas com o nome, quantidade e horário do medicamento. 
* Classificação: Funcional 
* Referência: Usuário 5, premissas.

**Critério de aceitação:**

 ``` gherkin

Dado que o usuário está na tela de cadastro
 
Quando ele preencher os dados da receita corretamente

Então o sistema deve salvar a receita com sucess.
```


# RF2 
**Simplificação das instruções**
* O sistema deve apresentar as instruções da receita em linguagem simples e acessível.
* Classificação: Funcional 
* Referência: Usuário 2, Premissas. 

**Critério de aceitação:**

 ``` gherkin
Dado que existe uma receita cadastrada
 
Quando o usuário visualizar as instruções
 
Então o sistema deve exibir as instuções em linguagem simplificada. 
```

# RF3 
**Checklist diário de medicamentos**
* O sistema deve gerar um checklist diario com os horários dos medicamentos.
* Classificação: Fincional
* Referência: Usuário 1, Premissas.

**Critério de aceitação:**

 ``` gherkin
Dado que o usuário possui medicamentos cadastrados

Quando ele acessar o checklist diário

Então o istsema deve exibir os medicamentos organizados por horário.
```