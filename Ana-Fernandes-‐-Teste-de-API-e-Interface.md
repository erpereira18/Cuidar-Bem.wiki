<html>
<body>
<!--StartFragment--><html><head></head><body><h1 data-path-to-node="2" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">API Teste 01 - Modelagem</h1><h2 data-path-to-node="3" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Endpoint</h2><p data-path-to-node="4" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;"><code data-path-to-node="4" data-index-in-node="0" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">POST /rotinas</code></p><h2 data-path-to-node="5" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Justificativa da Técnica</h2><p data-path-to-node="6" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Utilizaremos a técnica de <b data-path-to-node="6" data-index-in-node="26" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Análise de Valor Limite (AVL)</b> focando no campo de agendamento <code data-path-to-node="6" data-index-in-node="88" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">horario</code>. A regra de negócio define que o sistema aceita apenas cadastros dentro do período comercial de funcionamento, iniciando estritamente às <code data-path-to-node="6" data-index-in-node="233" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">06:00</code> e encerrando às <code data-path-to-node="6" data-index-in-node="255" style="font-family: &quot;Google Sans Text&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">22:00</code>. Testar os valores exatamente nos limites e imediatamente fora deles garante que a API bloqueie agendamentos inválidos de forma precisa.</p><h2 data-path-to-node="8" style="font-family: &quot;Google Sans&quot;, sans-serif !important; line-height: 1.15 !important; margin-top: 0px !important;">Partições e Limites Identificados — Campo: horario</h2>
Índice | Limite / Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Fora do limite inferior | Valor imediatamente antes do início (05:59) | Horário antes do período permitido
P2 | Limite inferior exato | Horário de início exato permitido (06:00) | Registrado com sucesso
P3 | Limite superior exato | Horário de término exato permitido (22:00) | Registrado com sucesso
P4 | Fora do limite superior | Valor imediatamente após o término (22:01) | Horário após o período permitido


</body></html><!--EndFragment-->
</body>
</html>

CT01 — Partição P2: Limite inferior exato

JSON
{
  "nome": "Ana",
  "horario": "06:00"
}

CT02 — Partição P1: Fora do limite inferior

JSON
{
  "nome": "Ana",
  "horario": "05:59"
}

CT03 — Partição P4: Fora do limite superior

{
  "nome": "Ana",
  "horario": "22:01"
}