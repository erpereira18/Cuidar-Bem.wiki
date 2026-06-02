<html>
<body>
<!--StartFragment--><h1 data-start="139" data-end="168">Teste API 1 – POST /rotinas</h1>
<h2 data-start="170" data-end="181">Objetivo</h2>
<p data-start="183" data-end="315">Verificar se o endpoint <code data-start="207" data-end="222">POST /rotinas</code> cria uma nova rotina corretamente e retorna os dados cadastrados com um identificador único.</p>
<h2 data-start="317" data-end="336">Técnica de Teste</h2>
<p data-start="338" data-end="354"><strong data-start="338" data-end="354">Valor Limite</strong></p>
<p data-start="356" data-end="536">Foi utilizada a técnica de Valor Limite considerando diferentes tamanhos possíveis para o campo <code data-start="452" data-end="460">titulo</code>, verificando o comportamento da API para entradas mínimas, médias e longas.</p>
<h2 data-start="538" data-end="550">Modelagem</h2>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Caso de Teste | Entrada | Resultado Esperado
-- | -- | --
VL01 | "A" | Rotina criada com sucesso
VL02 | "Tomar água" | Rotina criada com sucesso
VL03 | Texto longo | Rotina criada com sucesso

</div></div>
<h2 data-start="800" data-end="827">Documentação do Endpoint</h2>
<h3 data-start="829" data-end="839">Método</h3>
<pre class="overflow-visible! px-0!" data-start="841" data-end="866"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>POST /rotinas</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="868" data-end="875">URL</h3>
<pre class="overflow-visible! px-0!" data-start="877" data-end="918"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>http://localhost:3001/rotinas</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="920" data-end="928">Body</h3>
<pre class="overflow-visible! px-0!" data-start="930" data-end="970"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "titulo": </span><span class="ͼz">"Tomar água"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h2 data-start="972" data-end="1008">Implementação do Teste no Postman</h2>
<h3 data-start="1010" data-end="1021">Passo 1</h3>
<p data-start="1023" data-end="1039">Abrir o Postman.</p>
<h3 data-start="1041" data-end="1052">Passo 2</h3>
<p data-start="1054" data-end="1080">Criar uma nova requisição.</p>
<h3 data-start="1082" data-end="1093">Passo 3</h3>
<p data-start="1095" data-end="1115">Selecionar o método:</p>
<pre class="overflow-visible! px-0!" data-start="1117" data-end="1133"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>POST</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="1135" data-end="1146">Passo 4</h3>
<p data-start="1148" data-end="1162">Inserir a URL:</p>
<pre class="overflow-visible! px-0!" data-start="1164" data-end="1205"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>http://localhost:3001/rotinas</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="1207" data-end="1218">Passo 5</h3>
<p data-start="1220" data-end="1231">Selecionar:</p>
<pre class="overflow-visible! px-0!" data-start="1233" data-end="1262"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute end-1.5 top-1 z-2 md:end-2 md:top-1"></div><div class="relative"><div class="pe-11 pt-3"><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>Body → raw → JSON</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="1264" data-end="1275">Passo 6</h3>
<p data-start="1277" data-end="1292">Inserir o JSON:</p>
<pre class="overflow-visible! px-0!" data-start="1294" data-end="1334"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "titulo": </span><span class="ͼz">"Tomar água"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="1336" data-end="1347">Passo 7</h3>
<p data-start="1349" data-end="1368">Clicar em <strong data-start="1359" data-end="1367">Send</strong>.</p>
<h2 data-start="1370" data-end="1383">Resultados</h2>
<h3 data-start="1385" data-end="1405">Resultado Obtido</h3>
<pre class="overflow-visible! px-0!" data-start="1407" data-end="1470"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>{</span><br><span>  "id": </span><span class="ͼy">1780418567856</span><span>,</span><br><span>  "titulo": </span><span class="ͼz">"Tomar água"</span><br><span>}</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="1472" data-end="1485">Evidência</h3>
<p data-start="1487" data-end="1521">A API retornou um objeto contendo:</p>
<ul data-start="1522" data-end="1583">
<li data-start="1522" data-end="1550">
ID gerado automaticamente;
</li>
<li data-start="1551" data-end="1583">
Título informado pelo usuário.
</li>
</ul>
<h3 data-start="1585" data-end="1598">Conclusão</h3>
<p data-start="1600" data-end="1706">O teste foi executado com sucesso. O endpoint criou corretamente a rotina e retornou os dados cadastrados.</p><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><h1 data-start="1713" data-end="1741">Teste API 2 – GET /rotinas</h1>
<h2 data-start="1743" data-end="1754">Objetivo</h2>
<p data-start="1756" data-end="1839">Verificar se o endpoint <code data-start="1780" data-end="1794">GET /rotinas</code> retorna corretamente as rotinas cadastradas.</p>
<h2 data-start="1841" data-end="1860">Técnica de Teste</h2>
<p data-start="1862" data-end="1897"><strong data-start="1862" data-end="1897">Particionamento de Equivalência</strong></p>
<p data-start="1899" data-end="1939">Foram consideradas as seguintes classes:</p>
<div class="TyagGW_tableContainer"><div tabindex="-1" class="group TyagGW_tableWrapper flex flex-col-reverse w-fit">
Classe | Tipo
-- | --
Lista vazia | Válida
Lista contendo uma rotina | Válida
Lista contendo múltiplas rotinas | Válida

</div></div>
<h2 data-start="2401" data-end="2428">Documentação do Endpoint</h2>
<h3 data-start="2430" data-end="2440">Método</h3>
<pre class="overflow-visible! px-0!" data-start="2442" data-end="2466"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GET /rotinas</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="2468" data-end="2475">URL</h3>
<pre class="overflow-visible! px-0!" data-start="2477" data-end="2518"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>http://localhost:3001/rotinas</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="2520" data-end="2528">Body</h3>
<p data-start="2530" data-end="2541">Não possui.</p>
<h2 data-start="2543" data-end="2579">Implementação do Teste no Postman</h2>
<h3 data-start="2581" data-end="2592">Passo 1</h3>
<p data-start="2594" data-end="2610">Abrir o Postman.</p>
<h3 data-start="2612" data-end="2623">Passo 2</h3>
<p data-start="2625" data-end="2651">Criar uma nova requisição.</p>
<h3 data-start="2653" data-end="2664">Passo 3</h3>
<p data-start="2666" data-end="2686">Selecionar o método:</p>
<pre class="overflow-visible! px-0!" data-start="2688" data-end="2703"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>GET</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="2705" data-end="2716">Passo 4</h3>
<p data-start="2718" data-end="2732">Inserir a URL:</p>
<pre class="overflow-visible! px-0!" data-start="2734" data-end="2775"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>http://localhost:3001/rotinas</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="2777" data-end="2788">Passo 5</h3>
<p data-start="2790" data-end="2809">Clicar em <strong data-start="2800" data-end="2808">Send</strong>.</p>
<h2 data-start="2811" data-end="2824">Resultados</h2>
<h3 data-start="2826" data-end="2855">Evidência 1 – Lista vazia</h3>
<p data-start="2857" data-end="2891">Resposta obtida antes do cadastro:</p>
<pre class="overflow-visible! px-0!" data-start="2893" data-end="2907"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[]</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="2909" data-end="2947">Evidência 2 – Lista com uma rotina</h3>
<p data-start="2949" data-end="2981">Resposta obtida após o cadastro:</p>
<pre class="overflow-visible! px-0!" data-start="2983" data-end="3058"><div class="relative w-full mt-4 mb-1"><div class=""><div class="relative"><div class="h-full min-h-0 min-w-0"><div class="h-full min-h-0 min-w-0"><div class="border border-token-border-light border-radius-3xl corner-superellipse/1.1 rounded-3xl"><div class="h-full w-full border-radius-3xl bg-token-bg-elevated-secondary corner-superellipse/1.1 overflow-clip rounded-3xl lxnfua_clipPathFallback"><div class="pointer-events-none absolute inset-x-4 top-12 bottom-4"><div class="pointer-events-none sticky z-40 shrink-0 z-1!"><div class="sticky bg-token-border-light"></div></div></div><div class="relative"><div class=""><div class="relative z-0 flex max-w-full"><div id="code-block-viewer" dir="ltr" class="q9tKkq_viewer cm-editor z-10 light:cm-light dark:cm-light flex h-full w-full flex-col items-stretch ͼs ͼ16"><div class="cm-scroller"><pre class="cm-content q9tKkq_readonly m-0"><code><span>[</span><br><span>  {</span><br><span>    "id": </span><span class="ͼy">1780418567856</span><span>,</span><br><span>    "titulo": </span><span class="ͼz">"Tomar água"</span><br><span>  }</span><br><span>]</span></code></pre></div></div></div></div></div></div></div></div></div><div class=""><div class=""></div></div></div></div></div></pre>
<h3 data-start="3060" data-end="3073">Conclusão</h3>
<p data-start="3075" data-end="3192">O endpoint retornou corretamente as rotinas cadastradas, atendendo às classes de equivalência previstas para o teste.</p>
<!--EndFragment-->
</body>
</html>