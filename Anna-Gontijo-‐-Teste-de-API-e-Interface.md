# API
***

### # 1. POST /medicamentos
Técnica: Valor Limite

### # 2.GET /medicamentos
Técnica: Particionamento de Equivalência

***

# Interface

***

### # 3.Cadastro de Medicamento
Técnica: Valor Limite

### # 4.Listagem de Medicamentos
Técnica: Cenários de Uso.

> > # INICIANDO TESTES 

## API
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 01 - Modelagem</h1><h2>Endpoint</h2>
Item | Valor
-- | --
Endpoint | POST /medicamentos
Técnica de Teste | Valor Limite
Objetivo | Verificar o comportamento do endpoint para diferentes tamanhos de entrada no campo nome

<h2>Justificativa da Técnica</h2><p>A técnica de Valor Limite foi utilizada para avaliar o comportamento do sistema com entradas representando limites mínimos e valores comuns para o campo nome do medicamento.</p></body></html><!--EndFragment-->
</body>
</html>

***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 01 - Documentação do Endpoint</h1><h2>Informações Gerais</h2>
Item | Valor
-- | --
Método | POST
Endpoint | /medicamentos
URL Base | http://localhost:3001
Content-Type | application/json

</body></html><!--EndFragment-->
</body>
</html># API Teste 01 - Documentação do Endpoint

## Informações Gerais

| Item         | Valor                 |
| ------------ | --------------------- |
| Método       | POST                  |
| Endpoint     | /medicamentos         |
| URL Base     | http://localhost:3001/ |
| Content-Type | application/json      |

## Descrição

Responsável por cadastrar medicamentos no sistema.

## Requisição

```json
{
  "nome": "Paracetamol"
}
```

## Resposta

```json
{
  "id": 1780358734771,
  "nome": "Paracetamol"
}
```

## Campos da Requisição

| Campo | Tipo   | Obrigatório | Descrição           |
| ----- | ------ | ----------- | ------------------- |
| nome  | String | Sim         | Nome do medicamento |

***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 01 - Implementação no Postman</h1><h2>Configuração da Requisição</h2>
Item | Valor
-- | --
Método | POST
URL | http://localhost:3001/medicamentos
Content-Type | application/json

<h2>Body</h2><pre><code class="language-json">{
  "nome": "Paracetamol"
}
</code></pre><h2>Script de Validação</h2><pre><code class="language-javascript">pm.test("Status Code de sucesso", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

pm.test("Deve retornar um ID", function () {
    const resposta = pm.response.json();
    pm.expect(resposta.id).to.not.be.undefined;
});

pm.test("Deve retornar o nome informado", function () {
    const resposta = pm.response.json();
    pm.expect(resposta.nome).to.eql("Paracetamol");
});
</code></pre><h2>Execução</h2><ol><li><p>Abrir o Postman.</p></li><li><p>Criar uma requisição POST.</p></li><li><p>Informar a URL do endpoint.</p></li><li><p>Adicionar o Header Content-Type: application/json.</p></li><li><p>Informar o Body da requisição.</p></li><li><p>Executar a requisição.</p></li><li><p>Validar os resultados.</p></li></ol></body></html><!--EndFragment-->
</body>
</html>


***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 01 - Relatório de Execução</h1><h2>Ambiente de Teste</h2>
Item             | Valor
-----------------| ---------------------
Ferramenta       | Postman
Backend          | http://localhost:3001
Data de Execução | Preencher
Executor         | Anna Luiza

<h2>Evidências</h2><p>Inserir captura de tela da execução realizada no Postman contendo:</p><ul><li><p>URL da requisição</p></li><li><p>Body enviado</p></li><li><p>Status Code retornado</p></li><li><p>Response Body</p></li></ul><h2>Conclusão</h2><p>O endpoint POST /medicamentos apresentou comportamento conforme esperado, cadastrando corretamente o medicamento informado e retornando um identificador único para o registro criado.</p></body></html><!--EndFragment-->
</body>
</html># API Teste 01 - Relatório de Execução

## Ambiente de Teste

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Backend          | http://localhost:3001/ |
| Data de Execução | Preencher             |
| Executor         | Anna Luiza            |

## Resultado da Execução

### CT01 - Cadastro de Medicamento Válido

#### Request

```json
{
  "nome": "Paracetamol"
}
```

#### Resultado Esperado

Medicamento cadastrado com sucesso.

#### Resultado Obtido

```json
{
  "id": 1780358734771,
  "nome": "Paracetamol"
}
```

#### Status

✅ Aprovado

---

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Evidências

Inserir captura de tela da execução realizada no Postman contendo:

* URL da requisição
* Body enviado
* Status Code retornado
* Response Body

## Conclusão

O endpoint POST /medicamentos apresentou comportamento conforme esperado, cadastrando corretamente o medicamento informado e retornando um identificador único para o registro criado.

***
[
    {
        "id": 1780358734771,
        "nome": "Paracetamol"
    },
    {
        "id": 1780360027474,
        "nome": "Paracetamol"
    }
]


***

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 02 - Documentação do Endpoint</h1><h2>Informações Gerais</h2>
Item | Valor
-- | --
Método | GET
Endpoint | /medicamentos
URL Base | http://localhost:3001
Body | Não aplicável

</body></html><!--EndFragment-->
</body>
</html># API Teste 02 - Documentação do Endpoint

## Informações Gerais

| Item     | Valor                 |
| -------- | --------------------- |
| Método   | GET                   |
| Endpoint | /medicamentos         |
| URL Base | http://localhost:3001/ |
| Body     | Não aplicável         |

## Descrição

Responsável por listar todos os medicamentos cadastrados no sistema.

## Requisição

Este endpoint não exige envio de body.

## Exemplo de Requisição

GET http://localhost:3001/medicamentos

## Exemplo de Resposta

```json
[
  {
    "id": 1780358734771,
    "nome": "Paracetamol"
  },
  {
    "id": 1780360027474,
    "nome": "Paracetamol"
  }
]
```

## Campos da Resposta

| Campo | Tipo   | Descrição                          |
| ----- | ------ | ---------------------------------- |
| id    | Number | Identificador único do medicamento |
| nome  | String | Nome do medicamento cadastrado     |


***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 02 - Implementação no Postman</h1><h2>Configuração da Requisição</h2>
Item | Valor
-- | --
Método | GET
URL | http://localhost:3001/medicamentos
Body | Não aplicável

<h2>Passo a Passo</h2><ol><li><p>Abrir o Postman.</p></li><li><p>Criar uma nova requisição.</p></li><li><p>Selecionar o método GET.</p></li><li><p>Informar a URL: <a href="http://localhost:3001/medicamentos">http://localhost:3001/medicamentos</a>.</p></li><li><p>Clicar em Send.</p></li><li><p>Verificar se a resposta retornada é uma lista.</p></li></ol><h2>Script de Validação</h2><pre><code class="language-javascript">pm.test("Status Code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Resposta deve ser uma lista", function () {
    const resposta = pm.response.json();
    pm.expect(resposta).to.be.an("array");
});

pm.test("Lista deve conter mais de um medicamento", function () {
    const resposta = pm.response.json();
    pm.expect(resposta.length).to.be.above(1);
});

pm.test("Medicamentos devem possuir id e nome", function () {
    const resposta = pm.response.json();

    resposta.forEach(function (medicamento) {
        pm.expect(medicamento).to.have.property("id");
        pm.expect(medicamento).to.have.property("nome");
    });
});
</code></pre></body></html><!--EndFragment-->
</body>
</html>


***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Teste 02 - Relatório de Execução</h1><h2>Ambiente de Teste</h2>
Item | Valor
-- | --
Ferramenta | Postman
Backend | http://localhost:3001
Endpoint | GET /medicamentos
Data de Execução | Preencher
Executor | Anna Luiza

<h2>Conclusão</h2><p>O endpoint GET /medicamentos apresentou comportamento conforme esperado, retornando corretamente a lista de medicamentos cadastrados no sistema.</p></body></html><!--EndFragment-->
</body>
</html># API Teste 02 - Relatório de Execução

## Ambiente de Teste

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Backend          | http://localhost:3001/ |
| Endpoint         | GET /medicamentos     |
| Data de Execução | Preencher             |
| Executor         | Anna Luiza            |

## Caso de Teste Executado

| Caso de Teste | Partição                           | Resultado Esperado                | Resultado Obtido                  | Status   |
| ------------- | ---------------------------------- | --------------------------------- | --------------------------------- | -------- |
| CT01          | P3 - Lista com vários medicamentos | Retornar lista com mais de 1 item | Retornou lista com 2 medicamentos | Aprovado |

## Response Body

```json
[
  {
    "id": 1780358734771,
    "nome": "Paracetamol"
  },
  {
    "id": 1780360027474,
    "nome": "Paracetamol"
  }
]
```

## Resumo dos Resultados

| Total de Testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 1               | 1         | 0          |

## Evidências
![alt](u
<img width="1023" height="648" alt="Captura de tela 2026-06-01 233408" src="https://github.com/user-attachments/assets/3923892f-9c08-4745-abe6-10fe7126b964" />
<img width="1023" height="649" alt="Captura de tela 2026-06-01 233328" src="https://github.com/user-attachments/assets/a902daac-296f-4c62-8653-33de8043fc6d" />
rl)

![POST Medicamentos](caminho-da-imagem-post)

![GET Medicamentos](caminho-da-imagem-get)

## Conclusão

O endpoint GET /medicamentos apresentou comportamento conforme esperado, retornando corretamente a lista de medicamentos cadastrados no sistema.

***
> > # INICIANDO TESTES 

## INTERFACE

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI Teste 01 - Relatório de Execução</h1><h2>Ambiente de Teste</h2>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:3000/medicamentos
Executor | Anna Luiza

<h2>Conclusão</h2><p>Os testes automatizados de interface da tela de medicamentos foram executados com sucesso. A tela foi aberta corretamente e o modal de cadastro de novo medicamento foi exibido conforme esperado.</p></body></html><!--EndFragment-->
</body>
</html>

***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI Teste 02 - Modelagem</h1><h2>Tela Testada</h2>
Item | Valor
-- | --
Tela | Listagem de Medicamentos
URL | http://localhost:3000/medicamentos
Técnica de Teste | Cenário de Uso
Objetivo | Validar a exibição da tela e das funcionalidades disponíveis ao usuário

<h2>Justificativa</h2><p>A técnica de Cenário de Uso foi aplicada para validar as principais ações executadas por um usuário ao acessar a funcionalidade de medicamentos.</p></body></html><!--EndFragment-->
</body>
</html>

***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI Teste 02 - Modelagem</h1><h2>Tela Testada</h2>
Item | Valor
-- | --
Tela | Listagem de Medicamentos
URL | http://localhost:3000/medicamentos
Técnica de Teste | Cenário de Uso
Objetivo | Validar a exibição da tela e das funcionalidades disponíveis ao usuário

<h2>Justificativa</h2><p>A técnica de Cenário de Uso foi aplicada para validar as principais ações executadas por um usuário ao acessar a funcionalidade de medicamentos.</p></body></html><!--EndFragment-->
</body>
</html>
***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>UI Teste 02 - Implementação</h1><h2>Ferramentas Utilizadas</h2>
Item | Valor
-- | --
Framework | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome

<h2>Arquivo de Teste</h2><pre><code class="language-text">tests/robot/listagem_medicamentos.robot
</code></pre><h2>Código Implementado</h2><pre><code class="language-robot">*** Settings ***
Library    SeleniumLibrary

*** Variables ***
${URL}        http://localhost:3000/medicamentos
${BROWSER}    chrome

*** Test Cases ***
CT01 - Deve exibir a tela de listagem de medicamentos
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Page Should Contain    Medicamentos
    Close Browser

CT02 - Deve exibir botao para cadastrar novo medicamento
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window
    Page Should Contain Button    + Novo
    Close Browser
</code></pre><h2>Comando de Execução</h2><pre><code class="language-powershell">python -m robot tests\robot\listagem_medicamentos.robot
</code></pre></body></html><!--EndFragment-->
</body>
</html>

***
<html>
<body>
| item      | valor           | 
| -----     | ------          | 
| Framework | Robot Framework | 
| Biblioteca| SeleniumLibrary | 
| Navegador | Google Chrome   |
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:3000/medicamentos
Executor | Anna Luiza

<h2>Saída da Execução</h2><pre><code class="language-text">Listagem Medicamentos

CT01 - Deve exibir a tela de listagem de medicamentos | PASS |
CT02 - Deve exibir botao para cadastrar novo medicamento | PASS |

2 tests, 2 passed, 0 failed
</code></pre><h2>Conclusão</h2><p>Os testes automatizados da funcionalidade de listagem de medicamentos foram executados com sucesso, validando a exibição da tela e das ações disponíveis ao usuário.</p></body></html><!--EndFragment-->
</body>
</html>


***