# Projeto Final: Meu Plano, com Meu Assistente

## 1. Apresentação

Este projeto apresenta um sistema pessoal de planejamento, execução e acompanhamento construído com **Notion** e **ChatGPT**. O objetivo do assistente é atuar como um copiloto de produtividade para transformar metas amplas em planos de ação estruturados, adaptados à rotina real e preparados para lidar com imprevistos.

**Problema resolvido:** muitas pessoas definem metas importantes (como estudos ou certificações), mas abandonam o planejamento por falta de clareza sobre os próximos passos, sobrecarga na rotina semanal ou ausência de planos alternativos quando surgem obstáculos. A combinação entre uma estrutura visual no Notion e um assistente de IA orientado por habilidades (*skills*) resolve esse problema ao conectar definição de metas, execução diária e revisões periódicas.

---

## 2. Ferramentas e Recursos

### Notion
* **Bases de dados *in-line*:** organização centralizada em uma única página para facilitar a visualização e o acompanhamento diário.
* **Propriedades personalizadas:** uso de campos de *Status*, *Número*, *Texto*, *Seleção* (etapas, prioridades e impacto) e *Data* (prazos).
* **Relações:** auto-relação na base de tarefas para mapear dependências e encadeamento lógico entre atividades.
* **Templates (Modelos):** criação de um *Template de Tarefa* com checklist padrão (`Definir meta da tarefa`, `Executar atividade`, `Revisar entrega`) para agilizar o cadastro.
* **Visualizações e Botões:** uso de múltiplas visualizações (Tabela e Quadro/Calendário) e botão de ação rápida para inserção de novas tarefas.

### ChatGPT
* **Engenharia de Prompt estruturada por *Skills*:** instrução mestre que divide a atuação do assistente em cinco competências específicas de planejamento.
* **Análise e adaptação de rotina:** cálculo de disponibilidade semanal e distribuição equilibrada de carga de estudo/trabalho.

---

## 3. Estrutura do Planner

O Planner foi organizado em uma página principal contendo três bases de dados interligadas aos quatro pilares do desafio (**Plano de ação**, **Rotina**, **Obstáculos** e **Acompanhamento**):

![Planner de Estudos no Notion](notion-planner.png)

### A. Base de Dados: `Objetivo e Acompanhamento`
Centraliza a meta principal e o progresso geral.
* **Nome (Título):** descrição clara do objetivo (ex.: *Obter a certificação Cloud Fundamentos em 6 semanas estudando 1h por dia*).
* **Status (Status):** `Não iniciado`, `Em andamento`, `Concluído`.
* **Progresso (Número):** percentual de avanço atual (ex.: `25%`).
* **Próximos passos (Texto):** resumo das ações definidas na última revisão.

### B. Base de Dados: `Plano de Ação e Rotina`
Reúne o desdobramento operacional das fases, tarefas, prazos e prioridades.
* **Tarefa (Título):** ação específica a ser executada.
* **Etapa (Seleção):** `Fase 1 - Planeamento`, `Fase 2 - Fundamentos`, `Fase 3 - Revisão`, `Fase 4 - Prova`.
* **Prioridade (Seleção):** `Alta`, `Média`, `Baixa`.
* **Prazos (Data):** data limite de entrega de cada atividade.
* **Status (Status):** `Não iniciada`, `Em curso`, `Concluída`.
* **Dependência (Relação):** conexão com a própria base de dados para indicar quais tarefas dependem de entregas anteriores.
* **Texto (Texto):** observações complementares da tarefa.

### C. Base de Dados: `Obstáculos e Alternativas`
Mapeia riscos previstos e estratégias de contingência para evitar a paralisação do plano.
* **Obstáculo previsto (Título):** descrição do bloqueio (ex.: *Falta de tempo durante a semana por excesso de trabalho*).
* **Impacto (Seleção):** `Alto`, `Médio`, `Baixo`.
* **Plano alternativo (Texto):** ação de contorno (ex.: *Reduzir a sessão diária de 60 para 25 minutos e compensar 1 hora no sábado de manhã*).

---

## 4. Skills Criadas

O assistente foi configurado com cinco habilidades principais para cobrir todo o ciclo de vida de um planejamento:

| Skill | Descrição | Função no Fluxo |
| :--- | :--- | :--- |
| **1. Esclarecer e registar um objetivo** | Faz perguntas direcionadas para refinar ideias vagas em metas mensuráveis e com prazo. | Gerar o registro inicial para a base `Objetivo e Acompanhamento`. |
| **2. Transformar objetivo em plano de ação** | Desdobra a meta em fases sequenciais, tarefas acionáveis, prioridades e dependências. | Alimentar a base `Plano de Ação e Rotina`. |
| **3. Adaptar o plano à rotina** | Distribui a carga horária conforme os dias e horários livres disponíveis na semana. | Ajustar prazos e volume de estudo/trabalho à realidade do usuário. |
| **4. Antecipar obstáculos e definir alternativas** | Identifica gargalos prováveis (cansaço, falta de tempo, dificuldade técnica) e propõe planos B. | Preencher a base `Obstáculos e Alternativas`. |
| **5. Revisar o progresso de um objetivo** | Analisa o status atual das tarefas, identifica atrasos e recomenda ajustes de rota. | Atualizar os campos de `Progresso` e `Próximos passos`. |

---

## 5. Demonstração Prática

Abaixo está um exemplo real de execução da **Skill 1 (Esclarecer e registar um objetivo)** combinada com a **Skill 3 (Adaptar o plano à rotina)** utilizando um cenário fictício de estudos para certificação em nuvem.

![Demonstração do assistente no ChatGPT - Skill 1](chatgpt-skill1.png)

### Prompt Utilizado
> *"Quero tirar minha primeira certificação de Cloud (Fundamentos) em 6 semanas. Trabalho o dia todo e tenho cerca de 1 hora livre por noite durante a semana e 2 horas aos sábados. Como podemos estruturar isso?"*

### Resultado Obtido (Resposta do Assistente)
> **Skill 1 — Esclarecer e registar um objetivo**
>
> Vamos estruturar isso como um projeto de 6 semanas, considerando sua jornada de trabalho e evitando uma rotina de estudos excessivamente pesada. Minha recomendação é trabalhar com aproximadamente **7 horas semanais** (**42 horas disponíveis** no total):
>
> * **Meta:** conquistar a primeira certificação de Cloud em nível Fundamentos.
> * **Prazo:** 6 semanas.
> * **Disponibilidade:** 1 hora por noite, de segunda a sexta, e 2 horas aos sábados.
>
> **Prévia da distribuição semanal:**
> * **Segunda e Terça (1h/dia):** Conteúdo novo
> * **Quarta (1h):** Revisão e anotações
> * **Quinta (1h):** Conteúdo novo
> * **Sexta (1h):** Exercícios e questões
> * **Sábado (2h):** Revisão geral e simulado
> * **Domingo:** Livre (descanso ou recuperação)