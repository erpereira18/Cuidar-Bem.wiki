# Modelagem de Casos de Teste (Caixa-Preta)

Esta página centraliza a modelagem dos 30 casos de teste do sistema, distribuídos igualmente entre os 5 integrantes do grupo (6 testes por integrante, cobrindo as 3 técnicas obrigatórias).

---

## 📑 Técnicas de Teste Mapeadas

### 🔹 1. Partição de Equivalência (PE) - 10 Casos de Teste

#### [CT-PE-01] Cadastro de Idade do Usuário (Integrante 1)
* **Referência:** Requisito R3 (Tela de Perfil)
* **Pré-condições:** Usuário na tela de edição de perfil de saúde.
* **Classes de Equivalência:** Inválida (Menor que 60 anos) | Válida (60 a 120 anos) | Inválida (Maior que 120 anos).
* **Dados de Entrada:** Idade = `45`
* **Passo a Passo:** 1. Digitar '45' no campo idade. 2. Clicar em salvar.
* **Resultado Esperado:** O sistema bloqueia o salvamento e exibe o alerta: "O aplicativo é exclusivo para o público idoso (acima de 60 anos)".

#### [CT-PE-02] Input do Campo de Horário do Remédio (Integrante 1)
* **Referência:** Requisito R1 (Cadastro de Medicamentos)
* **Dados de Entrada:** Hora = `25:00`
* **Resultado Esperado:** Sistema não aceita a digitação e mantém o formato padrão de relógio (00:00 às 23:59).

#### [CT-PE-03] Upload de Imagem de Bula Pesada (Integrante 2)
* **Referência:** Modo de Falha F3 (Crash por estouro de memória)
* **Dados de Entrada:** Arquivo PDF de `25MB`
* **Resultado Esperado:** O app exibe mensagem de erro informando o limite de 5MB, impedindo o crash da interface.

#### [CT-PE-04] Nome do Medicamento em Branco (Integrante 2)
* **Referência:** Requisito R1 (Cadastro de Medicamentos)
* **Dados de Entrada:** Nome = `""` (vazio)
* **Resultado Esperado:** O botão salvar permanece desabilitado, indicando campo obrigatório.

#### [CT-PE-05] Máscara de Telefone de Emergência (Integrante 3)
* **Referência:** Requisito R3 (Tela de Perfil)
* **Dados de Entrada:** Telefone = `"TEXTO_ABC"`
* **Resultado Esperado:** O campo rejeita caracteres alfabéticos, aceitando estritamente números.

#### [CT-PE-06] Quantidade de Comprimidos por Dose (Integrante 3)
* **Referência:** Requisito R1 (Cadastro de Medicamentos)
* **Dados de Entrada:** Dose = `-2`
* **Resultado Esperado:** Mensagem de erro informando que a dosagem deve ser maior que zero.

#### [CT-PE-07] Formato de E-mail do Cuidador (Integrante 4)
* **Referência:** Requisito R3 (Tela de Perfil)
* **Dados de Entrada:** E-mail = `"cuidador_link.com"` (sem @)
* **Resultado Esperado:** Alerta de erro: "Por favor, insira um e-mail válido".

#### [CT-PE-08] Carregamento de Relatório Sem Dados (Integrante 4)
* **Referência:** Requisito R4 (Histórico)
* **Dados de Entrada:** Selecionar data futura onde não há registros.
* **Resultado Esperado:** Exibir tela limpa com a mensagem amigável: "Nenhum remédio agendado para esta data".

#### [CT-PE-09] Código de Token de Autenticação (Integrante 5)
* **Referência:** Modo de Falha F7 (Vazamento de prontuário por sessão expirada)
* **Dados de Entrada:** Token = `"EXPIRADO_123"`
* **Resultado Esperado:** O sistema redireciona imediatamente para a tela de Login.

#### [CT-PE-10] Tamanho do Nome do Idoso (Integrante 5)
* **Referência:** Modo de Falha F13 (Quebra de layout por overflow)
* **Dados de Entrada:** Nome = `"Augusto"` (Mais de 50 caracteres repetidos)
* **Resultado Esperado:** O input trunca o texto no limite de 40 caracteres, protegendo a interface.

---

### 🔹 2. Análise de Valor de Borda (BVA) - 10 Casos de Teste

#### [CT-AVB-01] Limite Mínimo de Idade no Perfil (Integrante 1)
* **Referência:** Requisito R3 (Tela de Perfil)
* **Dados de Entrada:** Idade = `60` (Limite exato da borda válida)
* **Resultado Esperado:** Cadastro realizado com sucesso sem alertas de bloqueio.

#### [CT-AVB-02] Limite Imediatamente Antes da Idade Mínima (Integrante 1)
* **Referência:** Requisito R3 (Tela de Perfil)
* **Dados de Entrada:** Idade = `59` (Borda inválida)
* **Resultado Esperado:** O sistema recusa o cadastro por não atingir a faixa mínima permitida do app.

#### [CT-AVB-03] Limite Máximo do Alarme de Repetição (Integrante 2)
* **Referência:** Requisito R1 (Cadastro de Medicamentos)
* **Dados de Entrada:** Intervalo = `24` horas
* **Resultado Esperado:** Sistema salva o agendamento para disparar uma vez por dia com sucesso.

#### [CT-AVB-04] Limite Acima do Máximo do Alarme (Integrante 2)
* **Referência:** Requisito R1 (Cadastro de Medicamentos)
* **Dados de Entrada:** Intervalo = `25` horas
* **Resultado Esperado:** O sistema impede a configuração e ajusta automaticamente para o teto de 24 horas.

#### [CT-AVB-05] Limite Máximo de Caracteres da Dosagem (Integrante 3)
* **Referência:** Requisito R1 (Cadastro de Medicamentos)
* **Dados de Entrada:** Dosagem = `999` ml
* **Resultado Esperado:** O sistema valida o valor como aceitável dentro das bordas físicas de medição do app.

#### [CT-AVB-06] Limite Mínimo do Volume do Alarme (Integrante 3)
* **Referência:** Modo de Falha F11 (Som não toca por conflito)
* **Dados de Entrada:** Volume do som = `1` (Mínimo audível)
* **Resultado Esperado:** O aplicativo força a saída do áudio nativo na potência mínima sem mutar o canal.

#### [CT-AVB-07] Tamanho Máximo de Fonte Customizada (Integrante 4)
* **Referência:** Requisito R5 (Acessibilidade)
* **Dados de Entrada:** Escala de fonte = `32px` (Limite máximo da UI)
* **Resultado Esperado:** A interface renderiza o layout aplicando a quebra de linha responsiva sem ocultar botões.

#### [CT-AVB-08] Limite de Contatos de Emergência (Integrante 4)
* **Referência:** Requisito R3 (Tela de Perfil)
* **Dados de Entrada:** Adicionar o `5º` contato (Limite máximo permitido)
* **Resultado Esperado:** O contato é salvo e o botão "Adicionar Novo" fica oculto.

#### [CT-AVB-09] Limite de Carregamento Offline (Integrante 5)
* **Referência:** Modo de Falha F10 (Falha de cache offline)
* **Dados de Entrada:** Timeout de rede definido na borda exata de `10` segundos.
* **Resultado Esperado:** Exatamente no décimo segundo sem resposta da API, o app ativa o modo cache local offline.

#### [CT-AVB-10] Limite de Cliques Rápidos Consecutivos (Integrante 5)
* **Referência:** Modo de Falha F4 (Histórico duplicado por cliques rápidos)
* **Dados de Entrada:** Intervalo entre cliques = `100ms` (Tempo limite do Debounce)
* **Resultado Esperado:** O sistema bloqueia o segundo clique e executa apenas a primeira requisição.

---

### 🔹 3. Tabela de Decisão (TD) - 10 Casos de Teste

As regras abaixo cruzam o **Estado da Bateria**, as **Permissões de Áudio** e o **Status do App** para determinar as ações do sistema.

#### [CT-TD-01 a 05] Matriz de Decisão do Disparo do Alarme (Integrantes 1, 2 e 3)
* **Referência:** Modo de Falha F1 (Alarme não dispara em background)

| Condições | C1 (Int. 1) | C2 (Int. 1) | C3 (Int. 2) | C4 (Int. 2) | C5 (Int. 3) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Horário do Remédio Atingido? | Sim | Sim | Sim | Sim | Não |
| App Aberto em Primeiro Plano?| Sim | Não | Não | Não | Sim |
| Modo Economia de Bateria Ativo?| Não | Não | Sim | Sim | Não |
| Permissão de Notificação Concedida?| Sim | Sim | Sim | Não | Sim |
| **Ação Esperada do Sistema** | **Dispara Alerta** | **Dispara Alerta** | **Acorda Background** | **Bloqueado pelo SO** | **Nenhuma Ação** |

#### [CT-TD-06 a 10] Matriz de Autenticação e Armazenamento (Integrantes 4 e 5)
* **Referência:** Requisito R4 (Histórico) e Modo de Falha F6 (Perda de dados)

| Condições | C6 (Int. 4) | C7 (Int. 4) | C8 (Int. 5) | C9 (Int. 5) | C10 (Int. 5) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Usuário Autenticado? | Sim | Sim | Não | Sim | Não |
| Conexão com Internet Ativa? | Sim | Não | Sim | Não | Não |
| Registro Salvo no Cache Local? | Não | Sim | Não | Não | Sim |
| **Ação Esperada do Sistema** | **Envia para Nuvem** | **Lê do Cache** | **Tela de Login** | **Erro de Rede** | **Tela de Login** |