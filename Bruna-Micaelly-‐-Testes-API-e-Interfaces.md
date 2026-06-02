****Primeiro teste de API****

**_Endpoint: POST /auth/register_**

> # Modelagem de teste de API - Valor Limite

**Endpoint:** POST /auth/register

| Índice | Valor Limite | Descrição | Resultado Esperado |
|---------|---------|---------|---------|
| VL1 | Campos vazios | Todos os campos sem preenchimento | Usuário criado com sucesso |
| VL2 | 1 caractere | Menor quantidade de caracteres possível em cada campo | Usuário criado com sucesso |
| VL3 | Dados válidos | Dados normalmente utilizados pelo usuário | Usuário criado com sucesso |

# **CASOS DE TESTE:**

CT01- Campos Vazios

```
{
  "name": "",
  "email": "",
  "password": ""
}
```
_**Resultado esperado:**_
```
201 - Usuário criado
```

CT02 - Um caractere

```
{
  "name": "A",
  "email": "a",
  "password": "1"
}
```
_**Resultado esperado:**_

```
201 - Usuário criado
```
CT03 - Dados válidos
```
{
  "name": "Bruna Silva",
  "email": "bruna@email.com",
  "password": "123456"
}
```

