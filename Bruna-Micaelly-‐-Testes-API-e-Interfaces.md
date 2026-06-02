# Primeiro teste de API

## Modelagem de teste de API - Valor Limite

### Endpoint

```http
POST /auth/register
```

### Valores Limite

| Índice | Valor Limite | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| VL1 | Campos vazios | Todos os campos sem preenchimento | Usuário criado com sucesso |
| VL2 | 1 caractere | Menor quantidade de caracteres possível em cada campo | Usuário criado com sucesso |
| VL3 | Dados válidos | Dados normalmente utilizados pelo usuário | Usuário criado com sucesso |

---

# Casos de teste

## CT01 - VL1: Campos vazios

### Body (Request)

```json
{
  "name": "",
  "email": "",
  "password": ""
}
```

### Resultado esperado

```http
201 - Usuário criado com sucesso
```

---

## CT02 - VL2: Um caractere em cada campo

### Body (Request)

```json
{
  "name": "A",
  "email": "a",
  "password": "1"
}
```

### Resultado esperado

```http
201 - Usuário criado com sucesso
```

---

## CT03 - VL3: Dados válidos

### Body (Request)

```json
{
  "name": "Bruna Silva",
  "email": "bruna@email.com",
  "password": "123456"
}
```

### Resultado esperado

```http
201 - Usuário criado com sucesso
```

---

# Documentação do Endpoint

### Endpoint

```http
POST /auth/register
```

### Descrição

Responsável pelo cadastro de novos usuários no sistema.

### Requisição

#### Headers

| Chave | Valor |
|---------|---------|
| Content-Type | application/json |

#### Body

```json
{
  "name": "string",
  "email": "string",
  "password": "string"
}
```

### Resposta de Sucesso

```json
{
  "id": 1780362047175,
  "name": "Bruna Silva",
  "email": "bruna@email.com",
  "password": "123456"
}
```

---

# Implementação no Postman

### Endpoint

```http
POST http://localhost:3001/auth/register
```

### Testes

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});
```

---

# Relatório de Execução

### Resultado obtido

```http
201 - Usuário criado com sucesso
```

### Status

Aprovado

### Evidência

<img width="1883" height="967" alt="d60f17bf-3d2c-4f40-84fe-f33854ba6852" src="https://github.com/user-attachments/assets/48d01bd2-d31a-4029-945f-66c8966d4d2b" />

# Segundo teste de API

# Segundo teste de API

## Modelagem de teste de API - Particionamento de Equivalência

### Endpoint

```http
POST /auth/login
```

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Login válido | Usuário existente e senha correta | Login realizado com sucesso |
| P2 | Usuário inexistente | Email não cadastrado | Usuário não encontrado |
| P3 | Senha inválida | Senha incorreta | Senha inválida |

---

# Casos de teste

## CT01 - Login válido

```json
{
  "email": "bruna@email.com",
  "password": "123456"
}
```

Resultado esperado:

```http
201 - Login realizado com sucesso
```

---

## CT02 - Usuário inexistente

```json
{
  "email": "usuarioinexistente@email.com",
  "password": "123456"
}
```

Resultado esperado:

```http
401 - Usuário não encontrado
```

---

## CT03 - Senha inválida

```json
{
  "email": "bruna@email.com",
  "password": "999999"
}
```

Resultado esperado:

```http
401 - Senha inválida
```

---

# Documentação do Endpoint

### Endpoint

```http
POST /auth/login
```

### Body

```json
{
  "email": "string",
  "password": "string"
}
```

### Resposta de Sucesso

```json
{
  "message": "Login realizado com sucesso"
}
```

### Resposta de Erro

```json
{
  "message": "Usuário não encontrado",
  "statusCode": 401
}
```

ou

```json
{
  "message": "Senha inválida",
  "statusCode": 401
}
```

---

# Implementação no Postman

### Endpoint

```http
POST http://localhost:3001/auth/login
```

### Testes

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Login realizado com sucesso");
});
```

---

# Relatório de Execução

## CT01 - Login válido

Aprovado

## CT02 - Usuário inexistente

Aprovado

## CT03 - Senha inválida

Aprovado

### Evidências


<img width="1885" height="900" alt="4a35ad0f-4e21-47c2-b3ad-0f62c7d82942" src="https://github.com/user-attachments/assets/9ebd2a0a-a2d3-4d86-96c0-0dceab0e5a27" />

<img width="1560" height="889" alt="44adf4a9-23dd-46c6-8c8d-e929b82c3e7f" src="https://github.com/user-attachments/assets/a6407271-8522-455e-8bc5-1da6fa0685e4" />

<img width="1898" height="887" alt="db644db8-3912-4379-989c-0403d859a21f" src="https://github.com/user-attachments/assets/2451f346-ef71-473f-b4d9-acf626acc070" />

