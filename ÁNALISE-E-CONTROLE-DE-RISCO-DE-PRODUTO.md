# Análise e Controle de Risco de Produto (FMEA)

Esta página apresenta a análise FMEA do produto de controle de rotina e medicamentos para idosos, fundamentada nos conceitos de gestão da qualidade de Carpinetti (2016) e Lozada et al. (2018). Focamos estritamente nos modos de falha do software (produto).

As métricas utilizadas para o cálculo do RPN (Número de Prioridade de Risco) seguem a escala de 1 a 10 para:
* **Severidade (S):** O impacto da falha para o idoso/cuidador (1 = quase imperceptível, 10 = perigoso para a saúde).
* **Ocorrência (O):** A frequência com que a falha pode acontecer (1 = quase impossível, 10 = inevitável).
* **Detecção (D):** A facilidade de encontrar a falha antes do usuário (1 = o sistema detecta sozinho, 10 = impossível detectar antes de ir para produção).
* **RPN:** Multiplicação de Severidade × Ocorrência × Detecção.

---

## 1. Tabela FMEA do Produto

| Função do Sistema | Modo de Falha (O que falha) | Efeito da Falha (Impacto) | S | Causa da Falha (Por que falha) | O | Controle Atual / Ação | D | RPN |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **1. Alarme de Remédio** | Notificação de medicamento não dispara no horário. | Idoso esquece de tomar o remédio, prejudicando o tratamento. | 9 | Travamento do serviço de background do app. | 4 | Implementar rotina de verificação e reiniciar serviço. | 5 | **180** |
| **2. Alarme de Remédio** | Notificação dispara com o nome do remédio trocado. | Idoso toma a medicação errada (Risco grave). | 10 | Bug na busca de dados relacionais do banco. | 2 | Validação de chaves estrangeiras via banco. | 4 | **80** |
| **3. Cadastro de Rotina** | Aplicativo fecha sozinho ao tentar salvar novo remédio. | Usuário perde o progresso do agendamento. | 6 | Estouro de memória por imagem da bula pesada demais. | 3 | Validação de tamanho de arquivo no front-end. | 3 | **54** |
| **4. Tela de Perfil** | Botão "Editar Perfil" não responde ao clique. | Impedimento de atualizar dados cadastrais ou contatos de emergência. | 5 | Erro de renderização de script na UI (erro de TypeScript). | 3 | Ajuste estrito de tipos e tratamento com try-catch. | 2 | **30** |
| **5. Tela de Perfil** | Foto do perfil do idoso desaparece após atualização. | Quebra na identificação visual do usuário pelo cuidador. | 4 | Falha na persistência do link do Storage. | 4 | Implementar fallback de imagem padrão. | 3 | **48** |
| **6. Banco de Dados** | Aplicativo perde os dados agendados se o celular desligar. | Desconfiguração completa da rotina de saúde do usuário. | 8 | Falha de sincronização do banco local (SQLite/Room) com a nuvem. | 2 | Rollback de transações em banco de dados. | 5 | **80** |
| **7. Login / Segurança** | Middleware permite acesso às rotas sem autenticação ativa. | Vazamento de prontuário e dados médicos sensíveis. | 8 | Token expira mas a validação de rota falha no front-end. | 2 | Testes automatizados de validação de rota privada. | 4 | **64** |
| **8. Histórico de Cuidados**| Relatório de remédios tomados mostra dados duplicados. | Confusão para o médico ou cuidador sobre a dosagem real tomada. | 7 | Registro duplo gerado por cliques repetidos no botão. | 5 | Desabilitar botão (disabled) após o primeiro clique. | 2 | **70** |
| **9. Acessibilidade (UI)**| Letras diminuem sozinhas se a tela girar. | Idoso perde a capacidade de ler as instruções na tela. | 7 | Falha de responsividade em layouts fixos. | 4 | Uso de medidas relativas (rem/em) no CSS. | 3 | **84** |
| **10. Histórico de Cuidados**| Falha ao carregar o histórico quando o celular está offline. | Falta de informação em uma consulta médica de emergência. | 8 | Falta de cache de dados local para uso offline. | 4 | Implementar Service Workers ou banco local em cache. | 4 | **128** |
| **11. Alarme de Remédio** | O som do alarme não toca (fica apenas visual). | Idoso com baixa visão não percebe o alerta do remédio. | 8 | Conflito de permissões de áudio com o sistema operacional. | 3 | Teste de permissão de mídia na inicialização do app. | 4 | **96** |
| **12. Cadastro de Rotina**| Campo de dosagem aceita letras em vez de números. | Cadastro inválido impedindo o cálculo correto de comprimidos. | 5 | Falha de validação de entrada de dados (Input Sanitization). | 5 | Máscara de input rígida no front-end. | 2 | **50** |
| **13. Tela de Perfil** | E-mail do usuário aparece cortado na tela em celulares menores.| Impossibilidade de conferir se o cadastro está correto. | 4 | Falha no controle de quebra de linha (flex-wrap / overflow). | 5 | Revisão do CSS com Tailwind (truncate ou normal-case). | 2 | **40** |
| **14. Login / Segurança** | Senha do usuário fica visível em texto aberto ao digitar. | Exposição da senha para pessoas próximas (risco de privacidade). | 6 | Propriedade do input configurada errada (`type="text"`). | 2 | Configuração padrão para `type="password"`. | 1 | **12** |
| **15. Banco de Dados** | App não atualiza o status do remédio após o clique. | Usuário toma o remédio duas vezes achando que não marcou. | 9 | Erro de timeout na requisição HTTP com a API. | 3 | Adicionar indicador de carregamento (Spinner) e retry automático. | 3 | **81** |

---

## 2. Matriz FMEA (Representação Gráfica)

Abaixo está a distribuição dos riscos mapeados cruzando **Severidade × Ocorrência**. Nosso foco de mitigação imediata está na Zona Vermelha (Crítica).

* **Zona Vermelha (Risco Alto - Agir imediatamente):** Falha 1 (RPN 180), Falha 10 (RPN 128)
* **Zona Amarela (Risco Médio - Planejar melhorias):** Falhas 2, 3, 5, 6, 7, 8, 9, 11, 12, 15
* **Zona Verde (Risco Baixo - Monitorar):** Falhas 4, 13, 14