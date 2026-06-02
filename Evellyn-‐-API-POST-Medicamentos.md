<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API</h1><h2>Endpoint</h2><p>POST /medicamentos</p><h2>Técnica de Teste</h2><p>Tabela de Decisão</p><h3>Tabela de Decisão</h3>
Condição | CT01
-- | --
Nome preenchido | Sim
Dosagem preenchida | Sim
Horário preenchido | Sim
Resultado esperado | Cadastro realizado com sucesso

<h3>Requisição</h3><pre><code class="language-json">{
  "nome": "Dipirona",
  "dosagem": "500mg",
  "horario": "08:00"
}
</code></pre><h3>Resultado Esperado</h3><p>Retornar status HTTP 201 (Created) e cadastrar o medicamento com sucesso.</p><h3>Resultado Obtido</h3><p>Retornado status HTTP 201 (Created) com cadastro realizado.</p><h3>Status</h3><p>Aprovado.</p></body></html><!--EndFragment-->
</body>
</html>
<img width="1220" height="718" alt="Captura de tela 2026-06-01 224916" src="https://github.com/user-attachments/assets/f13049f4-efe1-4077-88ec-5eab6c96d064" />
