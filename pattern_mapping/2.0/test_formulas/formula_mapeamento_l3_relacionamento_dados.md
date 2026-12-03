# Especificação e Fórmula Matemática de Relacionamento Dinâmico de Dados no Call Flow (`Camada 3 — Tech Stack`)

> **Escopo:** Modelo algébrico determinístico para mapear **como, onde e sob quais condições tabelas e colunas trabalham juntas dentro de cada Call Flow**, cumprindo rigorosamente `information layer2.0.txt` (linhas 63–65):
> - *"mapeamento de relacionamento de dados deve identificar de qual parte do call flow ocorreu, este mapeamento identifica como as tabelas e quais tabelas e colunas precisam trabalhar juntas e sobre quais condições as fazem, isto envolve identificar predicados e condições de joins presentes no call flow."*
> - Diferencia-se do mapeamento estático de FKs da Camada 1 (`formula_mapeamento_l1_tabelas_relacional.md`) por capturar **joins explícitos em queries**, **joins implícitos em memória entre passos distintos do fluxo** e **predicados combinados (código + SQL)** ancorados na coordenada exata $(P, i)$ do Call Flow.
>
> **Público-alvo na extração local (Fase 1) e síntese (Fase 3):** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), com resolução algébrica 100% determinística.

---

## 1. Coordenada Exata de Ocorrência no Call Flow ($\text{Loc}$)

Seja $P = (u_0 \xrightarrow{e_1} u_1 \xrightarrow{e_2} \cdots \xrightarrow{e_k} u_k) \in \mathcal{P}^*$ um fluxo viável ($M(P) > 0$). Todo evento de acoplamento de dados $\rho$ é indexado obrigatoriamente pela sua coordenada espaço-temporal dentro de $P$:

$$
\boxed{
\text{Loc}(\rho) = \Big(\, P,\;\; [i_{\text{ini}},\, i_{\text{fim}}],\;\; \big(u_{i_{\text{ini}}}, \dots, u_{i_{\text{fim}}}\big),\;\; O_{\text{step}}(P, i_{\text{fim}}) \,\Big)
}
$$

- Se o relacionamento ocorre dentro de uma única query SQL executada no passo $i$, então $i_{\text{ini}} = i_{\text{fim}} = i$.
- Se o relacionamento ocorre por transporte de chave em memória entre uma leitura no passo $i$ e uma consulta/escrita no passo $j > i$, então $[i_{\text{ini}}, i_{\text{fim}}] = [i, j]$ registra o segmento exato do Call Flow que acopla as duas tabelas!

---

## 2. As Três Famílias Formais de Co-Trabalho entre Tabelas e Colunas

Dados $t_a, t_b \in \mathcal{I}_{db}$ e pares de colunas $(c_a, c_b) \in \mathcal{I}_{col}(t_a) \times \mathcal{I}_{col}(t_b)$, identificam-se três mecanismos formais de interação $E_{\text{data}}(P)$:

### 2.1. Família 1 — Joins Relacionais Explícitos Intra-Passo ($J_{\text{SQL}}(P, i)$)

Extraídos da árvore sintática (AST) de cada comando `SELECT`, `UPDATE`, `DELETE`, `MERGE` ou `INSERT ... SELECT` em $u_i$:

1. **ANSI Join:** `FROM T1 JOIN T2 ON pred_on` (`INNER`, `LEFT OUTER`, `RIGHT OUTER`, `FULL OUTER`);
2. **Equi-Join / Non-Equi-Join Clássico no `WHERE`:** `FROM T1, T2 WHERE T1.C1 = T2.C2` (muito frequente em PL/SQL legado, ex.: `ITEM_AVALIACAO, ITEM_COMPOSICAO, COMPOSICAO_AVALIACAO` em `PR_GERA_CONCEITO`);
3. **Outer Join Legado Oracle `(+)`:** `WHERE A.COL(+) = B.COL` $\mapsto$ normalizado canonicamente para `B LEFT OUTER JOIN A ON B.COL = A.COL`;
4. **Auto-Junção Hierárquica (`CONNECT BY`):** `START WITH p_start CONNECT BY PRIOR T.C_PAI = T.C_FILHO` $\mapsto$ aresta reflexiva recursiva $(T.C_{\text{PAI}} \xrightarrow{\text{HIERARCHY}} T.C_{\text{FILHO}})$;
5. **Subqueries Correlacionadas (`EXISTS` / `IN` / Escalar):** `WHERE EXISTS (SELECT 1 FROM T2 WHERE T2.FK = T1.PK)` $\mapsto$ `SEMI_JOIN` (ou `ANTI_JOIN` para `NOT EXISTS` / `NOT IN`).

### 2.2. Família 2 — Joins Transacionais Implícitos em Memória Inter-Passos ($J_{\text{MEM}}(P, i \to j)$)

Em arquiteturas OO (C# Services/Repositories) e 4GL (Oracle Forms Data Blocks / PL/SQL Cursores `FOR R1 IN C1 LOOP`), tabelas trabalham juntas **sem compartilhar o mesmo comando SQL**, conectadas por variáveis de programa, propriedades de DTO, `:BLOCO.ITEM` ou `:GLOBAL.*` no estado propagado $\Sigma$:

$$
\boxed{
(t_a.c_a \xrightarrow{\text{MEM}(v)} t_b.c_b) \in J_{\text{MEM}}(P, i \to j)
\iff
\begin{cases}
i \leq j \text{ no caminho viável } P, \\
u_i \text{ projeta } t_a.c_a \mapsto \text{símbolo } v \in \Sigma_i, \\
v \notin \bigcup_{m = i}^{j-1} Kill(u_m) \quad (\text{valor preservado até } j), \\
u_j \text{ consome } v \text{ em filtro } \text{WHERE } (t_b.c_b \;op\; v) \text{ ou escrita } \text{INSERT/UPDATE}(t_b.c_b \leftarrow v)
\end{cases}
}
$$

*(Exemplo real verificado em `dados/procedures`: em `PR_GERA_CONCEITO`, o cursor `C1` lê `ITEM_AVALIACAO.SEQ_ITEM_AVALIACAO` em `R1`, `FUN_INCLUI_CONCEITO` retorna `nSeqconceito` de `CONCEITO.SEQ_CONCEITO`, e o `INSERT INTO DETALHE_CONCEITO` grava ambos juntos — $J_{\text{MEM}}$ captura exatamente essa tríade `ITEM_AVALIACAO + CONCEITO -> DETALHE_CONCEITO`!)*

### 2.3. Família 3 — Co-Mutação Atômica e Relações Master-Detail 4GL ($J_{\text{MD}}(P, i \to j)$)

No Oracle Forms, blocos vinculados por `Find_Relation` / `Query_Master_Details` ou `ON-CHECK-DELETE-MASTER` geram relacionamento explícito de coordenação mestre-detalhe $(t_{\text{master}}.c_m \leftrightarrow t_{\text{detail}}.c_d)$ com a condição de junção declarada na propriedade `Join_Condition` do bloco.

---

## 3. Equação da Condição Efetiva de Co-Trabalho ($\Gamma_{\text{eff}}$) e Força Colunar

### 3.1. Predicado Condicional Efetivo ($\Gamma_{\text{eff}}(\rho)$)

Para que o relacionamento $\rho$ no passo $i$ (ou intervalo $[i, j]$) do fluxo $P$ efetivamente ocorra em tempo de execução, **duas camadas de condições precisam ser satisfeitas simultaneamente**:
1. **Guarda Imperativa Acumulada do Call Flow ($\Gamma_{\text{code}}(P, i)$):** conjunção simplificada de todas as pré-condições de código $G(e_1) \land \cdots \land G(e_i)$ que governam a chegada até $u_i$ (ex.: `R1.SEQ_ITEM_AVALIACAO_EQUIVALENTE IS NOT NULL` e `V_DES_CONCEITO = 'I'`);
2. **Predicados Relacionais SQL ($\Gamma_{\text{sql}}(\rho)$):** conjunção da condição de junção $\pi_{\text{join}}(\rho)$ (`ON` / equi-join) com os predicados seletivos de filtro $\pi_{\text{filter}}(\rho)$ (`WHERE`, `HAVING`, `START WITH`, expressões `DECODE`/`NVL`/`CASE`, ex.: `NOM_ITEM_COMPOSICAO NOT LIKE 'PROBLEMA%'` e `NVL(ano_letivo.seq_turma, 0) = NVL(nSeqTurma, 0)`).

A **Condição Completa de Co-Trabalho** é a forma conjuntiva acoplada:

$$
\boxed{
\Gamma_{\text{eff}}(\rho) = \Gamma_{\text{code}}(P, i_{\text{fim}}) \;\land\; \pi_{\text{join}}(\rho) \;\land\; \pi_{\text{filter}}(\rho)
}
$$

### 3.2. Índice de Acoplamento Funcional Colunar ($W_{\text{col}}$)

Agregando sobre todos os fluxos viáveis $P \in \mathcal{P}^*$, a intensidade com que o par de colunas $(c_a, c_b)$ trabalha junto no sistema é dada por:

$$
\boxed{
W_{\text{col}}(c_a, c_b) = \sum_{P \in \mathcal{P}^*} M(P) \cdot \sum_{\substack{\rho \in E_{\text{data}}(P) \\ \text{cols}(\rho) = (c_a, c_b)}} \omega_{\text{mec}}\big(\text{tipo}(\rho)\big) \cdot \omega_{\text{op}}\big(\text{efeito}(\rho)\big)
}
$$

Onde:
- $\omega_{\text{mec}}(\text{JOIN\_EXPLICITO}) = 1.00$, $\omega_{\text{mec}}(\text{MASTER\_DETAIL\_4GL}) = 0.95$, $\omega_{\text{mec}}(\text{JOIN\_MEMORIA}) = 0.85$, $\omega_{\text{mec}}(\text{SEMI\_ANTI\_JOIN}) = 0.70$;
- $\omega_{\text{op}} = 1.00$ quando a junção alimenta escrita (`INSERT`/`UPDATE`/`DELETE`/`MERGE`) ou bloqueio de integridade (`block = 1`), e $\omega_{\text{op}} = 0.50$ quando alimenta apenas projeção de consulta/relatório.

---

## 4. Reconciliação com as FKs da Camada 1 (Diagnóstico de Integridade)

Cruzando cada par dinâmico $(t_a.c_a, t_b.c_b)$ com o catálogo estático $E_{FK}$ da Camada 1 (`formula_mapeamento_l1_tabelas_relacional.md`), classifica-se deterministicamente cada relação:

| Classe de Reconciliação | Critério Algébrico | Significado Arquitetural |
| :--- | :--- | :--- |
| **`CONFIRMED_PHYSICAL_FK`** | $(c_a, c_b) \in E_{FK} \;\land\; W_{\text{col}}(c_a, c_b) > 0$ | FK declarada no banco e ativamente exercida pelos fluxos. |
| **`IMPLICIT_LOGICAL_FK`** | $(c_a, c_b) \notin E_{FK} \;\land\; W_{\text{col}}(c_a, c_b) > 0$ | **Relacionamento real descoberto no código sem constraint FK física no SGBD** (essencial em bancos legados e integrações cross-schema). |
| **`DORMANT_PHYSICAL_FK`** | $(c_a, c_b) \in E_{FK} \;\land\; W_{\text{col}}(c_a, c_b) = 0$ | FK existente no catálogo do banco, mas sem nenhum fluxo viável mapeado exercendo-a. |

---

## 5. Normas Obrigatórias de Funcionamento (`NRD01` a `NRD06`)

1. **`NRD01` (Proibição de Relacionamento Desancorado de Fluxo):** Todo registro emitido neste mapeamento deve conter `flow_id` ($P$), `step_range` ($[i_{\text{ini}}, i_{\text{fim}}]$) e `unit_ids` ($u_i \in \mathcal{I}_{code} \cup \mathcal{I}_{proc}$).
2. **`NRD02` (Uso Estrito de Identidades `ID_db` e `ID_col` da Camada 1):** Tabelas e colunas referenciadas em $\pi_{\text{join}}$ e $\pi_{\text{filter}}$ devem apontar para suas identidades canônicas da Camada 1 (`DB_REL::...` e `DB_REL::...::COL::...`).
3. **`NRD03` (Preservação de Semântica de Nulos nos Predicados):** Expressões `NVL(col, 0) = NVL(var, 0)`, `DECODE(...)`, `IS NULL` e outer joins `(+)` devem ser preservados integralmente em $\pi_{\text{join}}$ e $\pi_{\text{filter}}$, nunca simplificados para igualdade ingênua `col = var`.
4. **`NRD04` (Separação entre Condição de Junção e Predicado de Filtro):** O schema deve separar estruturalmente `join_condition` (como as duas tabelas se ligam) de `filter_predicates` (sob quais valores de domínio/status elas trabalham juntas) e `code_guards` (qual condição imperativa do Call Flow habilitou aquele passo).
5. **`NRD05` (Rastreamento de Variável Ponte em $J_{\text{MEM}}$):** Em junções inter-passos, o símbolo intermediário (`nSeqconceito`, `:GLOBAL.seq_instituicao`, `dto.SeqPaciente`) deve ser explicitado em `bridge_symbol`.
6. **`NRD06` (Cálculo Determinístico + Síntese `Gemma`):** O parser SQL/AST e o propagador de estado $\Sigma$ montam $\mathcal{H}_{\text{data}}$ deterministicamente; o `Gemma` traduz opcionalmente $\Gamma_{\text{eff}}(\rho)$ para explicação funcional legível.

---

## 6. Schema JSON de Saída (`L3_CALLFLOW_DATA_RELATIONSHIPS`)

```json
{
  "layer": 3,
  "mapping_kind": "L3_DATA_RELATIONSHIPS_IN_CALLFLOW",
  "co_working_events": [
    {
      "event_id": "DREL_000891",
      "flow_id": "FLOW_AVAL_004",
      "step_range": [2, 2],
      "executing_units": ["DB_PROC::c72a..."],
      "order_tuple": [1, 2, 1, 2],
      "mechanism": "EXPLICIT_SQL_JOIN",
      "join_operator": "INNER_EQUI_JOIN",
      "reconciliation_status": "CONFIRMED_PHYSICAL_FK",
      "left_table_id": "DB_REL::11a0...",
      "left_columns": ["DB_REL::11a0...::COL::SEQ_AVALIACAO", "DB_REL::11a0...::COL::SEQ_ITEM_COMPOSICAO"],
      "right_table_id": "DB_REL::22b1...",
      "right_columns": ["DB_REL::22b1...::COL::SEQ_AVALIACAO", "DB_REL::22b1...::COL::SEQ_ITEM_COMPOSICAO"],
      "join_condition": "COMPOSICAO_AVALIACAO.SEQ_AVALIACAO = ITEM_AVALIACAO.SEQ_AVALIACAO AND COMPOSICAO_AVALIACAO.SEQ_ITEM_COMPOSICAO = ITEM_AVALIACAO.SEQ_ITEM_COMPOSICAO",
      "sql_filter_predicates": [
        "ITEM_AVALIACAO.SEQ_AVALIACAO = nSeq_avaliacao",
        "ITEM_COMPOSICAO.NOM_ITEM_COMPOSICAO NOT LIKE 'PROBLEMA%'",
        "ITEM_COMPOSICAO.NOM_ITEM_COMPOSICAO NOT LIKE 'CONTIN.%'",
        "ITEM_COMPOSICAO.NOM_ITEM_COMPOSICAO NOT LIKE 'ESTAÇÃO%'"
      ],
      "active_code_guards": []
    },
    {
      "event_id": "DREL_000892",
      "flow_id": "FLOW_AVAL_004",
      "step_range": [1, 5],
      "executing_units": ["DB_PROC_STUB::...", "DB_PROC::c72a..."],
      "order_tuple": [1, 5, 4, 1],
      "mechanism": "IMPLICIT_MEMORY_BRIDGE_JOIN",
      "bridge_symbol": "nSeqconceito",
      "reconciliation_status": "CONFIRMED_PHYSICAL_FK",
      "left_table_id": "DB_REL::44d0...",
      "left_columns": ["DB_REL::44d0...::COL::SEQ_CONCEITO"],
      "right_table_id": "DB_REL::33c2...",
      "right_columns": ["DB_REL::33c2...::COL::SEQ_CONCEITO"],
      "join_condition": "DETALHE_CONCEITO.SEQ_CONCEITO := nSeqconceito (FROM CONCEITO.SEQ_CONCEITO)",
      "sql_filter_predicates": ["DES_CONCEITO := 'S'"],
      "active_code_guards": [
        "R1.SEQ_ITEM_AVALIACAO_EQUIVALENTE IS NOT NULL",
        "V_DES_CONCEITO == 'I'"
      ]
    }
  ]
}
```
