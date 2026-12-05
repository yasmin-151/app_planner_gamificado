# Documento de Requisitos — App Planner Gamificado

## 1. Visão Geral do Projeto
* **Objetivo:** Aplicativo pessoal (uso próprio, sem fins comerciais) estilo *planner* com gamificação, controle financeiro integrado ao Google Sheets para análise com IA, acompanhamento de evolução física na academia e estante de leituras.
* **Plataforma:** Aplicação web responsiva (*Mobile-First*, frame base Android `412 × 917`) configurada como **PWA** (instalável no celular e acessível no navegador do PC).
* **Stack Definida:** React + Vite + Tailwind CSS + Supabase (PostgreSQL) + Google Apps Script / Google Sheets + Vercel.
* **Navegação Principal (5 abas na barra inferior):** Tarefas, Academia, Perfil, Financeiro e Livros (com acesso à Loja de recompensas a partir do Perfil).

## 2. Requisitos Funcionais

### Módulo 1 — Tarefas & Planner
* **RF01:** Criar, editar, concluir e excluir tarefas com título, descrição/notas rápidas, data, horário (opcional), categoria, prioridade (*Baixa, Média, Alta*) e recorrência.
* **RF02:** Exibir tarefas do dia selecionado (com seletor de dias da semana), destacar pendências/atrasadas e mostrar o progresso diário (ex.: quantidade concluída e bônus por zerar o dia).
* **RF03:** Permitir notas rápidas ou checklists simples no dia.

### Módulo 2 — Academia & Evolução Física (Aba 2)
* **RF04:** Registrar *check-in* de treino do dia e lançar peso corporal (`kg`), medidas principais (`cintura` e `quadril` em `cm`), data e observação.
* **RF05:** Exibir resumo das métricas atuais, gráfico de evolução ao longo do tempo e histórico recente de registros.

### Módulo 3 — Gamificação & Loja (Aba 3 + Loja)
* **RF06:** Calcular e exibir XP, Nível atual, barra de progresso para o próximo nível e saldo de moedas virtuais.
* **RF07:** Exibir os 4 atributos de RPG do personagem: **Força (FOR)**, **Inteligência (INT)**, **Sabedoria (SAB)** e **Vitalidade (VIT)**.
* **RF08:** Manter contador de ofensiva (*streak*) de dias ativos/consistentes.
* **RF09:** Disponibilizar uma **Loja** de recompensas pessoais (com criação de novas recompensas, filtros de disponibilidade/resgate e botão de resgate usando moedas).

### Módulo 4 — Financeiro & Integração com IA (Aba 4)
* **RF10:** Exibir resumo do mês (saldo disponível, entradas, saídas e barra de progresso do teto mensal) e alternar por seleção interna limpa entre **Lançamentos**, **Contas & Cartão**, **Guardado** e **Categorias**.
* **RF11:** Registrar *Receitas* e *Despesas* com: `Data`, `Tipo`, `Categoria`, `Descrição`, `Valor`, `Forma de Pagamento`, `Conta/Cartão` e `Necessidade` (*Essencial, Desejo, Meta/Reserva*).
* **RF12:** Gerenciar contas/carteiras e cartões (saldos, limites, fechamento/vencimento), reservas/caixinhas ("dinheiro guardado" com meta e progresso) e categorias com limites mensais.
* **RF13:** Sincronizar lançamentos financeiros (e dados relevantes) com o Google Sheets via *Google Apps Script* e gerar resumo formatado para copiar e colar na IA.

### Módulo 5 — Livros (Aba 5)
* **RF14:** Cadastrar, filtrar (*Todos, Lendo, Concluídos*) e gerenciar livros com `capa`, `título`, `autor`, `data de início`, `data de fim` (vazia = lendo agora) e `classificação` (1 a 5 estrelas).

## 3. Regras de Negócio
* **Pontuação e Moedas (base inicial ajustável na v1):**
  * Tarefa *Baixa* / *Média* / *Alta*: valores progressivos de XP e moedas conforme prioridade.
  * Bônus diário: recompensa extra de XP e moedas ao concluir as tarefas do dia.
  * Treino concluído / check-in físico: recompensa de XP, moedas e incremento no atributo **Força (FOR)**.
  * Livro concluído: recompensa de XP, moedas e incremento no atributo **Inteligência (INT)**.
  * Controle financeiro e constância de rotina: contribuem para **Sabedoria (SAB)**, **Vitalidade (VIT)** e ofensiva (*streak*).
* **Progressão de Nível:** Fórmula configurável de XP necessário para avançar de nível (ex.: $XP_{necessário} = Nível \times 250$).
* **Regras Financeiras:** Saldo mensal calculado a partir das movimentações do período e acompanhamento do percentual utilizado em relação ao teto mensal e aos limites por categoria.

## 4. Requisitos Não Funcionais
* **RNF01 — Privacidade e Segurança:** Autenticação privada no Supabase com *Row Level Security* (RLS) ativo nas tabelas; nenhum segredo ou dado pessoal vai para o repositório público.
* **RNF02 — Agilidade (*Mobile-First*):** Fluxos diretos e rápidos no celular (`412 × 917`) com suporte a PWA e responsividade para PC.
* **RNF03 — Custo Zero:** Uso de camadas gratuitas (Vercel, Supabase, Google Sheets / Google Apps Script).