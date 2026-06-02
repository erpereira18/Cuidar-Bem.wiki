API
***

# 1. POST /medicamentos
Técnica: Valor Limite

# 2.GET /medicamentos
Técnica: Particionamento de Equivalência

***

# Interface

***

# 3.Cadastro de Medicamento
Técnica: Valor Limite

# 4.Listagem de Medicamentos
Técnica: Cenários de Uso.

> > # INICIANDO TESTES

<html>
<body>
<!--StartFragment--><h1><span>Modelagem de Teste de API – Valor Limite</span></h1><h2><span>Endpoint</span></h2><p class="isSelectedEnd"><span>POST /medicamentos</span></p><h2><span>Técnica Utilizada</span></h2><p class="isSelectedEnd"><span>Valor Limite</span></p><h2><span>Casos de Teste</span></h2>

![alt](<img width="702" height="214" alt="image" src="https://github.com/user-attachments/assets/5c0f32ef-e81d-44aa-9d88-1bd16c06d7e2" />)

<h2><span>Justificativa````</span></h2><p><span>O teste foi modelado utilizando Valor Limite para verificar o comportamento do sistema com diferentes tamanhos de entrada para o campo nome do medicamento.</span></p><!--EndFragment-->
</body>
</html>

## # Documentação do Endpoint
Endpoint

### POST /medicamentos

Descrição

Responsável pelo cadastro de medicamentos no sistema.

URL

http://localhost:3001/medicamentos

Método

POST

Headers

Content-Type: application/json

Body

{
"nome": "Paracetamol"
}

Resposta de Sucesso

{
"id": 1780358734771,
"nome": "Paracetamol"
}