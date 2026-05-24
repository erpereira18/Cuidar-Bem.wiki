# Plano de Qualidade — Projeto de Cuidado e Rotina de Medicamentos para Idosos

Este documento apresenta o Plano de Qualidade para o sistema de auxílio à saúde e organização de medicamentos, fundamentado nos critérios internacionais estabelecidos pela norma **ISO/IEC 25010**.

---

## 1. Índice dos Atributos de Qualidade Relevantes
Com base nas características do público-alvo (idosos) e na criticidade do domínio (saúde), foram selecionados os seguintes atributos essenciais para o projeto:
1. Adequação Funcional 
2. Usabilidade — *Foco em Acessibilidade*
3. Confiabilidade
4. Segurança 

---

## 2. Identificação e Justificativa dos Atributos

### 1. Adequação Funcional
* **Justificativa:** O sistema lida com a saúde humana. Se as funções de agendamento de medicamentos falharem ou omitirem um alerta, o impacto na rotina do idoso pode ser grave. O software precisa garantir que tudo o que foi proposto (alertas, histórico, dosagens) seja entregue com precisão total.

### 2. Usabilidade
* **Justificativa:** Sendo um sistema focado em idosos, a usabilidade (especialmente a subcaracterística de **Acessibilidade**) é o ponto mais crítico do projeto. O aplicativo deve possuir alta legibilidade, contrastes adequados, navegação simplificada e tolerância a erros do usuário (comandos acidentais), evitando que barreiras tecnológicas impeçam o uso do sistema.

### 3. Confiabilidade
* **Justificativa:** O aplicativo de medicamentos precisa estar disponível no momento exato em que o idoso precisa tomar o remédio. Instabilidades frequentes ou perda de dados de rotina invalidam a utilidade do sistema, gerando desconfiança por parte do usuário e de seus familiares.

### 4. Segurança
* **Justificativa:** O software gerencia dados sensíveis de saúde, histórico médico e prontuários de rotina. Garantir a privacidade das informações e que apenas cuidadores autorizados ou o próprio paciente visualizem esses dados é um requisito ético e legal.

---

## 3. Metas Quantitativas e Critérios Mensuráveis

| Atributo (ISO 25010) | Critério Mensurável | Meta Quantitativa |
| :--- | :--- | :--- |
| **Adequação Funcional** | Taxa de acerto no envio de notificações de medicamentos. | 100% dos alarmes agendados devem disparar no horário correto em ambiente de teste. |
| **Usabilidade** | Índice de Facilidade de Uso (Escala SUS) e Tamanho de Fonte. | Pontuação mínima de **85 pontos** na escala SUS. Suporte a fontes de tamanho flexível (mínimo de 18px para textos principais). |
| **Confiabilidade** | Tempo de atividade (*Uptime*) e persistência dos dados locais. | 99% de disponibilidade do serviço durante os testes; Zero perda de cronogramas salvos após reinicialização. |
| **Segurança** | Criptografia de autenticação e proteção de rotas privadas. | 100% das senhas armazenadas com hash forte no banco; Zero acesso a telas internas sem login ativo. |

---

## 4. Métricas e Metodologia para Validação

### Adequação Funcional
* **Métrica:** Cobertura de Testes Funcionais (número de funções validadas / número de funções totais).
* **Metodologia:** Execução de uma matriz de rastreabilidade onde cada funcionalidade (ex: "Criar novo lembrete") passa por cenários de teste de sucesso e de falha.

### Usabilidade
* **Métrica:** Taxa de Sucesso na Tarefa (TST) e Tempo Médio de Conclusão.
* **Metodologia:** Realização de testes de caixa-preta simulando a navegação de um usuário idoso. Mede-se quantos cliques e quanto tempo ele leva para entender como marcar um medicamento como "tomado".

### Confiabilidade e Segurança
* **Métrica:** Número de falhas críticas por hora e validação de vulnerabilidades de rotas.
* **Metodologia:** Monitoramento de logs do console em busca de exceções sem tratamento (*uncaught errors*) e testes manuais de invasão de URL (tentar acessar a tela de perfil sem estar autenticado).

---

## 5. Ferramentas e Procedimentos de Medição (No Escopo do Projeto)
Para validar o plano no ambiente prático da disciplina, serão utilizadas as seguintes ferramentas:
* **Google Lighthouse / Inspecionar Elemento:** Utilizado na aba de *Acessibilidade* para verificar se os contrastes de cores das telas atendem aos padrões WCAG (essencial para o público idoso) e se as tags HTML estão estruturadas corretamente.
* **Formulários Google (Google Forms):** Aplicação de questionários baseados na metodologia *System Usability Scale* (SUS) coletando feedbacks de usuários de teste.
* **Testes Manuais de Rotas:** Procedimento sistemático de tentar forçar acessos indevidos no navegador para comprovar que os Middlewares de proteção estão bloqueando usuários anônimos.

---