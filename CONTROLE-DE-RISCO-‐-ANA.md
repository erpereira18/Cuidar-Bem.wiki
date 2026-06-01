# Controle de Risco Baseado em Testes

Esta página descreve as ações de controle de qualidade criadas a partir dos modos de falha críticos levantados na nossa tabela FMEA de produto.

---

### Ação de Controle 1: Teste de Disparo em Segundo Plano
* **Descrição sucinta do teste:** Simular o agendamento de 10 medicamentos diferentes, fechar completamente o aplicativo (forçar parada) e alterar o relógio do sistema operacional. O teste valida se o serviço de background acorda o app e dispara o som e o alerta visual na hora exata em 100% das vezes.
* **Referência ao modo de falha:** Controla a **Falha 1** (Alarme de medicamento não dispara no horário devido a travamento de background).

### Ação de Controle 2: Teste de Validação de Chave Estrangeira e Relacionamento
* **Descrição sucinta do teste:** Inserir registros de remédios e usuários diretamente no banco de dados com IDs clonados ou nulos. O teste automatizado deve validar se o banco bloqueia dados inconsistentes, impedindo que o alarme do Usuário A puxe o texto do remédio do Usuário B.
* **Referência ao modo de falha:** Controla a **Falha 2** (Alarme dispara com o nome do remédio trocado por erro no banco).

### Ação de Controle 3: Teste de Simulação Offline (Cache Test)
* **Descrição sucinta do teste:** Abrir o aplicativo conectado à internet para carregar o histórico de rotinas, desativar o Wi-Fi/Dados móveis do aparelho e fechar o aplicativo. Abrir o aplicativo novamente e tentar ler os dados anteriores. O teste passa se os dados forem exibidos via cache local sem exibir tela em branco ou crash.
* **Referência ao modo de falha:** Controla a **Falha 10** (Falha ao carregar histórico quando o aparelho está offline).

### Ação de Controle 4: Teste de Estresse de Cliques (Debounce Test)
* **Descrição sucinta do teste:** Clicar rapidamente 5 vezes seguidas no botão "Marcar como tomado" no histórico de cuidados. O sistema deve processar apenas o primeiro clique e desabilitar o botão imediatamente, garantindo que apenas uma requisição seja enviada para a API.
* **Referência ao modo de falha:** Controla a **Falha 8** (Relatório de remédios mostrando dados duplicados por cliques repetidos).

### Ação de Controle 5: Teste de Consistência de Interface com Fontes Grandes
* **Descrição sucinta do teste:** Configurar o tamanho de fonte do sistema do celular no modo "Muito Grande" (Acessibilidade nativa) e alternar a orientação da tela do app entre paisagem e retrato. O layout não deve quebrar, ocultar botões de ação ou sobrepor textos.
* **Referência ao modo de falha:** Controla a **Falha 9** (Letras diminuem ou quebram layout quando a tela gira).