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

<html>
<body>
<!--StartFragment--><h1><span>Modelagem de Teste de API – Valor Limite</span></h1><h2><span>Endpoint</span></h2><p class="isSelectedEnd"><span>POST /medicamentos</span></p><h2><span>Técnica Utilizada</span></h2><p class="isSelectedEnd"><span>Valor Limite</span></p><h2><span>Casos de Teste</span></h2>
Caso de Teste | Entrada | Resultado Esperado

-- | -- | --
CT01 | Nome com tamanho normal ("Paracetamol") | Medicamento cadastrado com sucesso
CT02 | Nome vazio ("") | Medicamento cadastrado pelo sistema
CT03 | Nome com apenas 1 caractere ("A") | Medicamento cadastrado com sucesso

<h2><span>Justificativa</span></h2><p><span>O teste foi modelado utilizando Valor Limite para verificar o comportamento do sistema com diferentes tamanhos de entrada para o campo nome do medicamento.</span></p><!--EndFragment-->
</body>
</html>

***
