# Arquitetura e Modelagem de Dados — App Planner Gamificado

## 1. Visão Geral da Arquitetura
* **Front-end:** React + Vite + Tailwind CSS + PWA (hospedado na **Vercel**).
* **Banco de Dados e Auth:** **Supabase** (PostgreSQL com autenticação e *Row Level Security* por usuário).
* **Ponte para Análise com IA:** **Google Sheets** + **Google Apps Script** (recebendo lançamentos estruturados para geração de relatórios e planos com IA).
* **Versionamento:** Git & GitHub (repositório público apenas com código, documentação e `.env.example`, sem chaves reais ou dados pessoais).

## 2. Modelagem das Tabelas (PostgreSQL / Supabase)

| Tabela | Colunas Principais | Observações |
| :--- | :--- | :--- |
| `tarefas` | `id`, `user_id`, `titulo`, `descricao`, `data_prevista`, `horario`, `categoria`, `prioridade`, `recorrencia`, `concluida`, `criado_em` | Gerencia tarefas do planner, notas rápidas e recorrências |
| `financas` | `id`, `user_id`, `data`, `tipo`, `categoria_id`, `conta_id`, `descricao`, `valor`, `forma_pagamento`, `necessidade`, `criado_em` | Lançamentos de receitas e despesas sincronizados com o Sheets |
| `contas_financeiras` | `id`, `user_id`, `nome`, `tipo`, `saldo_atual`, `limite`, `dia_vencimento`, `ativo` | Contas, carteiras e cartões de crédito |
| `caixinhas_guardado` | `id`, `user_id`, `nome`, `valor_guardado`, `meta_valor`, `atualizado_em` | Reservas / dinheiro guardado por objetivo |
| `categorias_financeiras` | `id`, `user_id`, `nome`, `tipo`, `necessidade_padrao`, `limite_mensal` | Categorias de receitas/despesas e tetos por categoria |
| `evolucao_academia` | `id`, `user_id`, `data`, `treinou`, `peso_kg`, `cintura_cm`, `quadril_cm`, `observacao` | Check-in de treino e medidas corporais |
| `livros` | `id`, `user_id`, `titulo`, `autor`, `capa_url`, `data_inicio`, `data_fim`, `classificacao` | Estante pessoal (data de fim nula indica leitura em andamento) |
| `perfil_gamificacao` | `id`, `user_id`, `nome_exibicao`, `titulo_classe`, `xp_total`, `nivel_atual`, `moedas_saldo`, `streak_dias`, `forca`, `inteligencia`, `sabedoria`, `vitalidade`, `ultimo_acesso` | Estado de progressão e atributos de RPG |
| `recompensas_loja` | `id`, `user_id`, `titulo`, `custo_moedas`, `icone`, `resgatada`, `data_resgate` | Recompensas pessoais criadas e resgatadas na Loja |

## 3. Estrutura da Planilha no Google Sheets (Análise com IA)
* **`Financas_IA`:** `Data` | `Tipo` | `Categoria` | `Descrição` | `Valor` | `Forma de Pagamento` | `Conta/Cartão` | `Necessidade`
* **`Contas_e_Caixinhas`:** Tabelas de acompanhamento de saldos/cartões e reservas/caixinhas com progresso.
* **`Academia_IA`:** `Data` | `Treinou?` | `Peso (kg)` | `Cintura (cm)` | `Quadril (cm)` | `Observação`
* **`Dashboard_Graficos`:** KPIs dinâmicos e gráficos de despesas por categoria, classificação de necessidade e evolução de peso.