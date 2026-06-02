# Integrante 1 - Bruno Natã Gomes dos Santos

## API

### 1. POST /auth/register
Técnica: Particionamento de Equivalência

### Endpoint

POST http://localhost:3001/auth/register

### Partições de Equivalência — Cadastro

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Dados inválidos | Campos obrigatórios não preenchidos | Cadastro rejeitado |
| P2 | Email inválido | Email em formato incorreto | Cadastro rejeitado |
| P3 | Dados válidos | Nome, email e senha preenchidos corretamente | Usuário cadastrado com sucesso |

### CT01 — Partição P3: Dados válidos

#### Requisição

```json
{
  "name": "Bruno",
  "email": "bruno@email.com",
  "password": "123456"
}
```

#### Resultado esperado

201 Created

#### Resultado obtido

Usuário cadastrado com sucesso.

#### Evidência

Inserir print do Postman.


### 2. POST /auth/login
Técnica: Tabela de Decisão
### Endpoint

POST http://localhost:3001/auth/login

### Tabela de Decisão

| Usuário Existe | Senha Correta | Resultado Esperado |
|---------------|---------------|-------------------|
| Sim | Sim | Login realizado com sucesso |
| Sim | Não | Senha inválida |
| Não | Sim ou Não | Usuário não encontrado |

### Caso de Teste CT02

#### Objetivo

Validar o comportamento do sistema quando a senha informada é incorreta.

#### Requisição

```json
{
  "email": "bruno@email.com",
  "password": "senhaerrada"
}
```

#### Resultado Esperado

401 Unauthorized

Mensagem: Senha inválida

#### Resultado Obtido

Sistema retornou erro de autenticação conforme esperado.

#### Evidência

Inserir print do Postman (CT02).

---

### Caso de Teste CT03

#### Objetivo

Validar o comportamento do sistema quando um usuário inexistente tenta realizar login.

#### Requisição

```json
{
  "email": "naoexiste@email.com",
  "password": "123456"
}
```

#### Resultado Esperado

401 Unauthorized

Mensagem: Usuário não encontrado

#### Resultado Obtido

Sistema retornou erro de autenticação conforme esperado.

#### Evidência

Inserir print do Postman (CT03).

---

## Interface

### 3. Tela de Cadastro
Técnica: Tabela de Decisão





### Observação

A versão atual do sistema não possui interface gráfica para cadastro de usuários.

O cadastro foi validado através do endpoint:

POST /auth/register

Os testes referentes ao cadastro foram realizados via API utilizando o Postman.

### 4. Tela de Login
Técnica: Particionamento de Equivalência

### Objetivo

Validar o comportamento da interface de login para diferentes tipos de entrada.

### Partições de Equivalência

| Índice | Partição | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| P1 | Campos vazios | Email e senha não preenchidos | Login não realizado |
| P2 | Dados inválidos | Email ou senha incorretos | Exibir mensagem de erro |
| P3 | Dados válidos | Email e senha corretos | Acesso ao sistema |

### Caso de Teste CT04

#### Partição P1: Campos vazios

Email: vazio

Senha: vazia

Resultado esperado:

Login não realizado.

---

#### Partição P2: Dados inválidos

Email: usuario@email.com

Senha: senhaerrada

Resultado esperado:

Exibir mensagem de erro.

---

#### Partição P3: Dados válidos

Email: usuario@email.com

Senha: 123456

Resultado esperado:

Acesso ao sistema.

### Evidência

Inserir print da tela de login.
<img width="599" height="278" alt="teste1-robot" src="https://github.com/user-attachments/assets/356c0725-12bd-45f7-9fbe-20aa9f6dbd55" />

<img width="821" height="679" alt="teste-robot" src="https://github.com/user-attachments/assets/61bfa358-e24c-4a3f-8d52-8edbe47cae4b" />
![alt](url)
<img width="1010" height="689" alt="login- senha invalida" src="https://github.com/user-attachments/assets/166f6df4-5be1-4a82-9a04-2f956e70d03b" />
<img width="1003" height="616" alt="login- usuario inexistente" src="https://github.com/user-attachments/assets/2f41fe58-5f0e-4a2d-b02f-e9b375a75d19" />


<img width="1059" height="676" alt="Cadastro válido" src="https://github.com/user-attachments/assets/2581cfb5-5c89-4a59-aa9f-9917f9cd15eb" />
