# Especificação e Fórmula Matemática de Call Flow para Procedures de Banco e Costura Híbrida (`Camada 2 — dados/procedures`)

> **Escopo:** Modelo algébrico de **Call Flow Comprehension** para integrar a pasta `dados/procedures` (`input/procedures`) aos fluxos ponta a ponta de aplicações C# (`formula_mapeamento_oob.md`) e Oracle Forms (`formula_mapeamento_oracleforms.md`), cumprindo `information layer2.0.txt` (linhas 42–48):
> - Invariante de Camada 2: todo mapeamento de Call Flow parte obrigatoriamente de uma identidade estrutural da Camada 1 ($\mathcal{I}_{proc} \cup \mathcal{I}_{code} \cup \mathcal{I}_{db}$), vinculando objetos internos descobertos (cursores, sub-blocos `BEGIN..EXCEPTION..END`, SQL dinâmico) à sua identidade estrutural pai (`origin_l1_id`);
> - Costura inter-tecnologia `C# / Oracle Forms` $\longrightarrow$ `Procedure PL/SQL` $\longrightarrow$ `Procedure/Function Filha` $\longrightarrow$ `Tabelas Relacionais`, na **mesma escala algébrica** $M(P) = C(P)\cdot V(P)\cdot \overline{R}(P)$ exigida pela Camada 3 (`formula_mapeamento_dominio.md`).
>
> **Público-alvo na Fase 1 (extração sintática de 1 procedure por vez):** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), com **zero matemática mental no LLM**.

---

## 1. Ancoragem Estrutural Obrigatória na Camada 1

Seja $\mathcal{I}_{L1} = \mathcal{I}_{db} \sqcup \mathcal{I}_{code} \sqcup \mathcal{I}_{proc}$ o universo de identidades emitido na Camada 1. Na Camada 2:

1. Todo nó principal de procedure $p$ usa diretamente seu $ID_{proc}(p) \in \mathcal{I}_{proc}$ (`formula_mapeamento_l1_procedures.md`).
2. Quando a decomposição de controle intra-procedure identifica sub-objetos executáveis finos $x$ (ex.: cursor parametrizado `cAreaProgramacaoCurso`, sub-bloco absorvedor `BEGIN ... EXCEPTION WHEN OTHERS ... END` em `PR_GERA_CONCEITO`, ou job agendado em `DBMS_SCHEDULER.CREATE_JOB`), a identidade de Call Flow de $x$ é derivada obrigatoriamente de $ID_{proc}(p)$:

$$
\boxed{
ID_{L2}(x) = ID_{proc}(p) \parallel \text{"::SUB::"} \parallel CategoriaSub(x) \parallel OrdemLocal(x), \qquad origin\_l1(ID_{L2}(x)) = ID_{proc}(p) \in \mathcal{I}_{proc}
}
$$

Isso garante matematicamente a regra global das linhas 43–44: $\forall v \in V_{L2},\; origin\_l1(v) \in \mathcal{I}_{L1}$.

---

## 2. Grafo Unificado de Chamadas Trans-Fronteira ($E_{\text{res}}^{\text{PROC}}$)

As procedures de `dados/procedures` conectam-se ao grafo global da Camada 2 por quatro famílias de arestas direcionadas:

$$
\boxed{
E_{\text{res}}^{\text{PROC}} = E_{\text{oo}\to\text{proc}} \;\cup\; E_{\text{4gl}\to\text{proc}} \;\cup\; E_{\text{proc}\to\text{proc}} \;\cup\; E_{\text{dml\_trig}\to\text{proc}}
}
$$

Onde:
1. **$E_{\text{oo}\to\text{proc}}$ (C# / OO $\to$ Banco):** Chamadas via `CommandType.StoredProcedure`, `OracleCommand("SCHEMA.PR_...")`, `ExecuteNonQuery` / `ExecuteReader` com bloco `BEGIN PR_...(:p1); END;` ou Dapper/EF `FromSqlRaw`, ligando $m \in \mathcal{I}_{code}^{\text{OO}}$ a $p \in \mathcal{I}_{proc}$.
2. **$E_{\text{4gl}\to\text{proc}}$ (Oracle Forms / Reports $\to$ Banco):** Invocações diretas em triggers ou Program Units do Forms a procedures/functions do banco (ex.: `PR_GRAVA_SENHA`, `SET_ACIDENTE_TRABALHO`, `FUN_PARAMETRO`), ligando $u \in \mathcal{I}_{code}^{\text{4GL}}$ a $p \in \mathcal{I}_{proc}$.
3. **$E_{\text{proc}\to\text{proc}}$ (Intra-Banco):** Chamadas de uma procedure $p_1$ para outra procedure/function $p_2 \in \mathcal{I}_{proc} \cup \mathcal{I}_{proc}^{\text{stub}}$ (ex.: `PR_GERA_CONCEITO` $\xrightarrow{seq=1}$ `FUN_INCLUI_CONCEITO` e `PR_GERA_CONCEITO` $\xrightarrow{seq=5}$ `FUN_RET_CONCEITO`), incluindo agendamentos assíncronos via `DBMS_SCHEDULER` / `DBMS_JOB`.
4. **$E_{\text{dml\_trig}\to\text{proc}}$ (Reação de Banco):** Quando um passo executa `INSERT`/`UPDATE`/`DELETE` em $t \in \mathcal{I}_{db}$ que possui trigger de banco chamando $p$, injeta-se a aresta reativa implícita.

---

## 3. Propagação de Estado Trans-Fronteira ($\Sigma_i$) e Semântica PL/SQL de Banco

Ao cruzar uma aresta $e_i = (u_{i-1} \to p)$ rumo à procedure $p$ com parâmetros formais $(q_1, \dots, q_m)$ e argumentos reais $(a_1, \dots, a_m)$, a transição de estado opera em 3 passos determinísticos:

### 3.1. Binding de Entrada (`IN` / `IN OUT`), Execução Interna e Retorno (`OUT` / `IN OUT`)

1. **Projeção de Entrada ($\Sigma_{\text{entry}}$):**
   $$
   \Sigma_{\text{entry}}(p) = \Sigma_{i-1} \;\cup\; \bigcup_{j :\, modo(q_j) \in \{\text{IN}, \text{IN\_OUT}\}} \big\{\, q_j \equiv \text{aval}(a_j, \Sigma_{i-1}) \,\big\}
   $$
2. **Transição Interna na Procedure:**
   Para cada instrução/sub-passo interno $s_r$ de $p$:
   $$
   \Sigma^{(r)} = \big(\Sigma^{(r-1)} \setminus Kill(s_{r-1})\big) \;\cup\; G(s_r) \;\cup\; Post(s_r)
   $$
   Acumulando leituras obrigatórias $R_{db}^{\text{obrig}}(p)$ (como todo `SELECT ... INTO` sem `EXCEPTION` absorvedor, que exige `COUNT == 1`) e escritas efetivas $W_{db}(p)$ (`INSERT`, `UPDATE`, `DELETE`, `MERGE`).
3. **Retro-Propagação ao Chamador ($\Sigma_i$ pós-chamada):**
   - Argumentos passados como `OUT` ou `IN OUT` (ex.: `nSeqAnoLetivo OUT`, `nSeqEstudante OUT` em `PR_RET_ANO_LETIVO`) atualizam os símbolos correspondentes no chamador:
     $$
     Kill_{\text{call}}(e_i) = \{\, a_j \mid modo(q_j) \in \{\text{OUT}, \text{IN\_OUT}\} \,\}, \qquad
     Post_{\text{call}}(e_i) = \{\, a_j \equiv \text{aval}(q_j, \Sigma_{\text{exit}}(p)) \,\} \cup W_{db}(p)
     $$
   - **Semântica Transacional (`COMMIT` / `ROLLBACK` / `RAISE_APPLICATION_ERROR`):**
     - `RAISE_APPLICATION_ERROR(-20xxx, msg)` ou `RAISE` não absorvido ativa $block(e) = 1$ no ramo correspondente e injeta a **negação null-safe** da condição de erro nos passos subsequentes (ex.: em `PR_RET_ANO_LETIVO`, para concluir sem erro `-20918` e `-20919`, o fluxo viável herda obrigatoriamente `!(nQtde == 0)` e `!(nSeqEstudante IS NULL OR nSeqCurso IS NULL)`!).
     - Se $p$ contém `PRAGMA AUTONOMOUS_TRANSACTION`, suas escritas $W_{db}(p)$ persistem mesmo se o chamador sofrer rollback posterior (`autonomous_commit: true`).

---

## 4. Equação Unificada de Viabilidade para Fluxos com Procedures

Para qualquer caminho ponta a ponta $P = (u_0 \xrightarrow{e_1} u_1 \xrightarrow{e_2} \cdots \xrightarrow{e_k} u_k)$ onde um subconjunto não-vazio de vértices pertence a $\mathcal{I}_{proc}$:

$$
\boxed{
M_{\text{PROC}}(P) = C(P) \cdot V(P) \cdot \overline{R}(P)
}
$$

### 4.1. Consistência Topológica e Ordem Unificada ($C(P)$ e $O(u)$)

Sobre a condensação DAG de Componentes Fortemente Conexos (Tarjan SCC + ondas de Kahn $wave(u)$) do grafo global $\mathcal{I}_{code} \cup \mathcal{I}_{proc}$:

$$
C(P) = I\Big(\forall i \in \{1, \dots, k\}:\; e_i \in E_{\text{res}}^{\text{GLOBAL}} \;\land\; wave(u_{i-1}) \leq wave(u_i) \;\land\; \text{visitas}_P(u_i) \leq \kappa_{\text{loop}}\Big)
$$

Com índice posicional compatível com `formula_mapeamento_oob.md` e `formula_mapeamento_oracleforms.md`:

$$
O_{\text{step}}(P, i) = \big(wave(u_i),\; i,\; seq_{\text{local}}(e_i),\; DML\_rank(u_i)\big) \in \mathbb{N}^4
$$

onde $DML\_rank(u_i) \in \{0 \text{ (sem banco)}, 1 \text{ (INSERT/MERGE)}, 2 \text{ (SELECT)}, 3 \text{ (UPDATE)}, 4 \text{ (DELETE)}\}$.

### 4.2. Viabilidade Trivalente Normalizada ($V(P)$)

Seja $\mathcal{C}(P) = \{ (c, i) \mid i \in \{1, \dots, k\},\; c \in G(e_i) \cup S_{gate}(u_i) \}$ o conjunto total de pré-condições de código e pré-requisitos de banco ao longo do caminho, com $N_c = |\mathcal{C}(P)|$:

$$
S_{gate}(u_i) = \Big\{\, \text{ExisteRegistro}(T) \;\Big|\; T \in R_{db}^{\text{obrig}}(u_i) \setminus \bigcup_{j < i} W_{db}(u_j) \,\Big\} \;\cup\; \Big\{\, \text{DB\_PARAM}(k) \;\Big|\; k \in \text{ParamBancoLido}(u_i) \,\Big\}
$$

$$
\boxed{
V(P) = \left( \prod_{i=1}^{k} \big(1 - block(e_i)\big) \right) \cdot
\begin{cases}
1, & \text{se } N_c = 0 \\[6pt]
\left( \prod_{(c, i) \in \mathcal{C}(P)} sat_{\text{SQL}}(c \mid \Sigma_{i-1}) \right)^{\!\frac{1}{N_c}}, & \text{se } N_c > 0
\end{cases}
}
$$

onde $sat_{\text{SQL}}(c \mid \Sigma_{i-1}) \in \{0, 0.5, 1\}$ respeita a lógica trivalente de `NULL` do Oracle (`TRUE` comprovado por $\Sigma_{i-1}$ vale `1.0`; dependente de entrada externa/parâmetro de banco vale `0.5`; contraditório com $\Sigma_{i-1}$ vale `0.0`).
- **Caso Especial `OPAQUE_WRAPPED`:** Se $u_i \in \mathcal{I}_{proc}$ é `WRAPPED` ou `DB_PROC_STUB`, aplica-se fator conservador $block = 0$ e $sat_{\text{opaque}} = 0.5$ com flag `"contains_opaque_proc": true`, impedindo tanto falso descarte ($M=0$) quanto falsa certeza ($V=1$).

### 4.3. Relevância Estrutural Média ($\overline{R}(P)$)

$$
\boxed{
\overline{R}(P) = \frac{1}{k + 1} \sum_{i=0}^{k} \left[ \frac{1 + \ln\big(1 + out\_deg(u_i) + |W_{db}(u_i)|\big)}{1 + \ln\big(1 + in\_deg(u_i)\big)} \cdot I\big(in\_deg(u_i) \leq \theta_{util}\big) \cdot \big(1 - auto(u_i)\big) \right]
}
$$

*(Note o termo $+ |W_{db}(u_i)|$ no numerador: procedures folha de persistência como `SET_ACIDENTE_TRABALHO` ou `PR_GRAVA_SENHA` possuem $out\_deg = 0$ para outras rotinas, mas gravam tabelas críticas de negócio; somar $|W_{db}(u_i)|$ valoriza justamente sua soberania transacional!)*

---

## 5. Normas Obrigatórias de Funcionamento (`NCP01` a `NCP06`)

1. **`NCP01` (Proibição de Procedure Órfã de Camada 1):** Nenhuma procedure ou função pode participar de $P$ sem ter sido registrada previamente em $\mathcal{I}_{proc}$ ou $\mathcal{I}_{proc}^{\text{stub}}$ na Camada 1.
2. **`NCP02` (Herança de Mutação `W_db` para o Fluxo Chamador):** Quando um método C# ou Form chama `SET_ACIDENTE_TRABALHO`, a tabela `SIHOSP.ACIDENTE_TRABALHO` integra $W_{db}(P)$ do fluxo ponta a ponta com distância topológica $\text{dist}_P(u_{\text{caller}}, \text{ACIDENTE\_TRABALHO}) = 1$, garantindo que `formula_mapeamento_dominio.md` agrupe a tela, a procedure e a tabela no **mesmo domínio**!
3. **`NCP03` (Tratamento de Consultas Hierárquicas `CONNECT BY`):** Cursores PL/SQL com `START WITH ... CONNECT BY PRIOR` (ex.: `PR_RET_ANO_LETIVO`) geram guarda `EXISTS_HIERARCHY(Tabela, StartCond)` em $G(e)$ sem criar laço infinito no grafo de chamadas de código.
4. **`NCP04` (Utilitários Transversais de Banco):** Funções de infraestrutura chamadas acima de $\theta_{util} = 30$ módulos (ex.: `FUN_PARAMETRO`, `FUN_CA_PARAMETRO`, `PR_GRAVA_LOG`) têm sua condição registrada em $G(e)$, mas são filtradas de $\overline{R}(P)$ e `W_code-code` via $I(in\_deg \leq \theta_{util})$.
5. **`NCP05` (Contabilização Exata de Transformações e Pré-Condições):** Cada fluxo $P$ exporta `preconditions_count` ($N_c$) e `data_transformations_count` (número de mutações em variáveis `OUT`, cursores transformadores e comandos `W_db`).
6. **`NCP06` (Extração `Gemma` Fase 1 $\to$ Linker Determinístico Fase 2):** O `Gemma` extrai apenas os ramos `IF/ELSIF/ELSE`, `FOR IN CURSOR`, `SELECT INTO`, `EXCEPTION`, `RAISE_APPLICATION_ERROR` e `DML` de 1 procedure por vez; a costura com C#/Forms e o cálculo de $M_{\text{PROC}}(P)$ são 100% determinísticos.

---

## 6. Schema JSON da Fase 1 (Extração de Call Flow Intra-Procedure para `Gemma`)

```json
{
  "layer": 2,
  "mapping_kind": "L2_PROCEDURE_CALL_FLOW_UNIT",
  "origin_l1_proc_id": "DB_PROC::c72a...",
  "schema": "LACERDA",
  "procedure_name": "PR_RET_ANO_LETIVO",
  "dml_reads": [
    {
      "table_id": "DB_REL::...",
      "columns": ["SEQ_PESSOA", "SEQ_FUNCAO"],
      "where_guard": "PROGRAMA_PESSOA.SEQ_PROGRAMA = nSeqPrograma",
      "mandatory_single_row_select_into": true,
      "is_hierarchical_connect_by": false
    }
  ],
  "dml_writes": [],
  "early_blocks": [
    {
      "seq_local": 3,
      "guards": ["nSeqFuncao == FUN_PARAMETRO('ESTUDANTE')", "nQtde == 0"],
      "error_code": -20918,
      "error_message": "Curso não encontrado para a área de programação !!!",
      "block": 1
    }
  ],
  "call_sites": [
    {
      "seq_local": 2,
      "target_proc_id": "DB_PROC_STUB::...",
      "target_routine": "FUN_PARAMETRO",
      "passed_args": ["'ESTUDANTE'"],
      "guards": ["COUNT(PROGRAMA_PESSOA WHERE SEQ_PROGRAMA = nSeqPrograma) == 1"],
      "block": 0
    }
  ],
  "out_parameter_mutations": [
    {
      "param_name": "nSeqEstudante",
      "guards": ["!(nQtde == 0)", "!(nSeqEstudante IS NULL OR nSeqCurso IS NULL)"],
      "source_table_column_id": "DB_REL::...::COL::SEQ_ESTUDANTE"
    }
  ]
}
```
