<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Análise e Controle de Risco de Produto</h1><h2>Tabela FMEA</h2>
ID | Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação
-- | -- | -- | -- | -- | -- | -- | -- | -- | --
F1 | Cadastrar medicamento | Nome não informado | Medicamento sem identificação | Falta de validação | 8 | 6 | 4 | 192 | Validar campo nome
F2 | Cadastrar medicamento | Nome duplicado | Duplicidade de registros | Ausência de verificação | 6 | 5 | 5 | 150 | Verificar existência prévia
F3 | Listar medicamentos | Lista vazia incorretamente | Usuário não visualiza registros | Erro na consulta | 7 | 3 | 4 | 84 | Testar retorno da API
F4 | Cadastrar medicamento | Dados não persistidos | Perda de informação | Falha no armazenamento | 9 | 4 | 4 | 144 | Validar gravação após cadastro
F5 | Consultar medicamentos | Medicamento não exibido | Informação indisponível | Falha de recuperação | 8 | 3 | 4 | 96 | Testar listagem após cadastro

</body></html><!--EndFragment-->
</body>
</html>

***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Matriz FMEA</h1>
Severidade \ Ocorrência | Baixa (1-3) | Média (4-6) | Alta (7-10)
-- | -- | -- | --
Alta (8-10) | F5 | F1, F4 | -
Média (5-7) | F3 | F2 | -
Baixa (1-4) | - | - | -

<h2>Riscos Prioritários</h2><ol><li><p>F1 - Nome não informado</p></li><li><p>F2 - Nome duplicado</p></li><li><p>F4 - Dados não persistidos</p></li></ol></body></html><!--EndFragment-->
</body>
</html>

***
# Controle de Risco

## TF1

Modo de Falha Controlado:
F1

Descrição:
Cadastrar medicamento com nome vazio.

Resultado esperado:
Sistema impedir cadastro.

---

## TF2

Modo de Falha Controlado:
F2

Descrição:
Cadastrar medicamento já existente.

Resultado esperado:
Sistema identificar duplicidade.

---

## TF3

Modo de Falha Controlado:
F3

Descrição:
Consultar medicamentos sem registros cadastrados.

Resultado esperado:
Retornar lista vazia.

---

## TF4

Modo de Falha Controlado:
F4

Descrição:
Cadastrar medicamento e consultar posteriormente.

Resultado esperado:
Registro deve permanecer disponível.

---

## TF5

Modo de Falha Controlado:
F5

Descrição:
Cadastrar medicamento e validar exibição na listagem.

Resultado esperado:
Medicamento deve aparecer na consulta.

***
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Monitoramento: Rastreabilidade</h1>
Teste | R1 | R2 | R3 | R4 | R5 | F1 | F2 | F3 | F4 | F5
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
T1 | A | - | - | - | - | - | - | - | - | -
T2 | - | A | - | - | - | - | - | - | - | -
T3 | - | - | A | - | - | - | - | - | - | -
T4 | - | - | - | A | - | - | - | - | - | -
T5 | - | - | - | - | A | - | - | - | - | -
TF1 | - | - | - | - | - | A | - | - | - | -
TF2 | - | - | - | - | - | - | A | - | - | -
TF3 | - | - | - | - | - | - | - | A | - | -
TF4 | - | - | - | - | - | - | - | - | A | -
TF5 | - | - | - | - | - | - | - | - | - | A

</body></html><!--EndFragment-->
</body>
</html>

***
