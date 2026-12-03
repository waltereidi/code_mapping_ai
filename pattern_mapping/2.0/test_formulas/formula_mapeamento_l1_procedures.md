# Especificação e Fórmula Matemática de Identidade Estrutural de Procedures, Tabelas e Colunas (`Camada 1 — dados/procedures`)

> **Escopo:** Modelo algébrico determinístico e pipeline assistido por `Gemma` para mapear a pasta `dados/procedures` (`input/procedures`) na **Camada 1**, cumprindo `information layer2.0.txt` (linha 40):
> - *"a pasta `dados/procedures` deve possuir uma identidade única para cada tabela/coluna identificada e procedure."*
> - Reconciliação estrita com as identidades relacionais $\mathcal{I}_{db}$ (`formula_mapeamento_l1_tabelas_relacional.md`) e identidades derivadas de colunas $\mathcal{I}_{col}$ (`formula_mapeamento_l1_codigo_colunas.md`), preparando os nós estruturais para o Call Flow da Camada 2 (`formula_mapeamento_l2_procedures_callflow.md`).
>
> **Público-alvo na extração local (1 procedure por vez):** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`).

---

## 1. Pré-Processamento Determinístico de `dados/procedures`

### 1.1. Decodificação Física e Higienização (`HP01` a `HP04`)

O dump exportado de `ALL_SOURCE` (ex.: `export_202612011433.md`) apresenta linhas no formato `|SCHEMA|NOME_PROCEDURE|SCRIPT|` com codificação HTML/Markdown. Antes de qualquer análise sintática ou envio ao `Gemma`, aplica-se o operador determinístico $\mathcal{H}_{\text{proc}}(\text{SCRIPT})$:

1. **`HP01` (Decodificação de Entidades):** Substituir `<br>` $\to$ `\n`, `&quot;` $\to$ `"`, `&apos;` $\to$ `'`, `&gt;` $\to$ `>`, `&lt;` $\to$ `<`, `&#124;` $\to$ `|` e `&amp;` $\to$ `&`.
2. **`HP02` (Filtro de Schemas Internos do SGBD):** Descartar procedures cujo `SCHEMA` pertença a $\mathcal{S}_{\text{sys}} = \{\text{SYS}, \text{SYSTEM}, \text{CTXSYS}, \text{EXFSYS}, \text{MDSYS}, \text{ORDSYS}, \text{ORDPLUGINS}, \text{OUTLN}, \text{DBSNMP}, \text{WMSYS}, \text{XDB}\}$.
3. **`HP03` (Classificação de Corpo Opaco — `WRAPPED` / `EXTERNAL`):**
   Detectar via expressão regular cabeçalhos ofuscados (`PROCEDURE <nome> WRAPPED a000000...`), wrappers Java (`AS LANGUAGE JAVA NAME '...'`) ou bibliotecas C (`AS EXTERNAL NAME "..." LIBRARY ...`). Tais objetos recebem identidade estrutural válida com `"body_visibility": "OPAQUE_WRAPPED | EXTERNAL_NATIVE"`, **nunca sendo enviados ao LLM** (evitando desperdício de tokens em base64/hexadecimal ofuscado).
4. **`HP04` (Remoção de Comentários de Código):** Extrair metadados úteis de cabeçalho documentado (ex.: `-- Sistema: SIHOSP / Módulo: ATENDIMENTO`) e remover `-- ...` e `/* ... */` antes da extração de tabelas/colunas para não mapear SQL comentado (como `-- COMMIT;`).

---

## 2. Fórmula de Identidade Única de Procedure ($\mathcal{I}_{proc}$)

### 2.1. Assinatura Posicional e Modos de Passagem ($\tau_{\text{proc}}$)

Para cada rotina $p = (\text{Schema}, \text{Nome}, \text{Categoria}, \vec{P})$ onde $\text{Categoria} \in \{\text{PROCEDURE}, \text{FUNCTION}, \text{PACKAGE\_PROC}, \text{TRIGGER}\}$ e $\vec{P} = (q_1, \dots, q_m)$ é a lista ordenada de parâmetros formais, cada parâmetro $q_j$ possui modo $modo(q_j) \in \{\text{IN}, \text{OUT}, \text{IN\_OUT}\}$ e tipo declarado $\text{TipoDecl}(q_j)$:

$$
\tau_{\text{proc}}(p) = \Big(\, \big(modo(q_1),\, \text{TipoBase}(q_1)\big),\; \dots,\; \big(modo(q_m),\, \text{TipoBase}(q_m)\big) \,\Big)
$$

Onde referências ancoradas do PL/SQL são preservadas e normalizadas:
- `tabela.coluna%TYPE` $\mapsto$ `ANCHOR_COL(SchemaResolvido.TABELA.COLUNA)` (que **simultaneamente comprova a existência estrutural da tabela e da coluna!**);
- `tabela%ROWTYPE` $\mapsto$ `ANCHOR_ROW(SchemaResolvido.TABELA)`.

### 2.2. Identidade Canônica da Procedure

$$
\boxed{
ID_{proc}(p) = \text{"DB\_PROC::"} \parallel H_{256}\Big(\text{"LAYER1\_DB\_PROC"} \parallel SGBD \parallel Schema(p) \parallel PacoteOuRaiz(p) \parallel Nome(p) \parallel \tau_{\text{proc}}(p)\Big)
}
$$

Com propriedades estruturais garantidas:
- **Fonte Estrutural:** $src\big(ID_{proc}(p)\big) = \text{"DB"}$ (objeto executável residente no banco de dados);
- **Disjunção Universal:** $\mathcal{I}_{proc} \cap \mathcal{I}_{db} = \emptyset$ e $\mathcal{I}_{proc} \cap \mathcal{I}_{code}^{\text{OO}} = \emptyset$;
- **Suporte a Rotinas Externas Descobertas por Chamada (`Stubs L1`):** Quando o `SCRIPT` de uma procedure invoca uma `FUNCTION` ou `PACKAGE.PROC` não listada no dump parcial de `ALL_SOURCE` (ex.: `FUN_INCLUI_CONCEITO`, `FUN_RET_CONCEITO`, `FUN_PARAMETRO`), gera-se deterministicamente uma identidade estrutural pendente:
  $$
  ID_{proc}^{\text{stub}}(s_{\text{ctx}}, nome, aridade) = \text{"DB\_PROC\_STUB::"} \parallel H_{256}\Big(\text{"LAYER1\_DB\_STUB"} \parallel SGBD \parallel s_{\text{ctx}} \parallel nome \parallel aridade\Big)
  $$

---

## 3. Identidade Única de Tabelas e Colunas Identificadas em `dados/procedures`

### 3.1. Operador de Extração Estrutural Intra-Procedure

De cada procedure $p$ com corpo legível (`body_visibility == "CLEAR_PLSQL"`), extraem-se quatro fontes sintáticas de evidência de dados:
1. **Âncoras de Tipagem (`%TYPE` / `%ROWTYPE`):** `acidente_trabalho.nro_cnpj_empregador%TYPE`, `ca.ca_cliente.seq_cliente%TYPE`, `pessoa.ano_letivo%ROWTYPE`;
2. **Cursores Explícitos (`CURSOR c IS SELECT ...`):** tabelas do `FROM`/`JOIN` e colunas de projeção, `WHERE`, `CONNECT BY PRIOR` e `START WITH`;
3. **Comandos SQL e DML Estáticos (`SELECT INTO`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`):** tabelas alvo e colunas lidas/escritas;
4. **SQL Dinâmico Literal (`EXECUTE IMMEDIATE '...'`):** quando a string SQL é constante literal no código, extrai-se a tabela e colunas normalmente com flag `"via_dynamic_sql": true`.

### 3.2. Convergência Exata de Identidades ($\mathcal{I}_{db}$ e $\mathcal{I}_{col}$)

Para toda tabela $(s_{?}, t)$ e coluna $c$ identificadas na procedure $p$ pertencente ao schema $s_{\text{proc}} = Schema(p)$:

1. **Identidade da Tabela (Unificada com `tabelas_sistema`):**
   Resolve-se a tabela no contexto do schema dono da procedure via $\mathcal{R}_{\text{tab}}(s_{?}, t, s_{\text{proc}})$:
   $$
   \boxed{
   ID_{db}^{(p)}(s_{?}, t) = \mathcal{R}_{\text{tab}}\big(v_{\text{norm}}(s_{?}),\, v_{\text{norm}}(t),\, s_{\text{proc}}\big)
   }
   $$
   *(Assim, `UPDATE sigaweb.pessoa` resolve para `ID_db("SIGAWEB", "PESSOA")`, enquanto `FROM ITEM_AVALIACAO` dentro de `AVALIACAO.PR_GERA_CONCEITO` resolve exatamente para `ID_db("AVALIACAO", "ITEM_AVALIACAO")` já cadastrado a partir de `dados/tabelas_sistema`!)*

2. **Identidade da Coluna (Idêntica à Tabela Pai + Nome da Coluna):**
   $$
   \boxed{
   ID_{col}^{(p)}(s_{?}, t, c) = ID_{db}^{(p)}(s_{?}, t) \parallel \text{"::COL::"} \parallel v_{\text{norm}}(c)
   }
   $$

3. **Vínculo Estrutural Triplo da Camada 1 ($\mathcal{E}_{L1}^{\text{proc}}$):**
   Cada procedure $p$ registra seu perfil estrutural de acesso a dados:
   $$
   \mathcal{E}_{L1}^{\text{proc}}(p) = \Big\{\, \big(ID_{proc}(p),\; ID_{db}^{(p)}(s_{?}, t),\; ID_{col}^{(p)}(s_{?}, t, c),\; papel\big) \,\Big\}
   $$
   onde $papel \in \{\text{TYPE\_ANCHOR}, \text{READ\_PROJ}, \text{READ\_FILTER}, \text{WRITE\_INSERT}, \text{WRITE\_UPDATE}, \text{WRITE\_DELETE}\}$.

---

## 4. Normas Obrigatórias de Funcionamento (`NP01` a `NP06`)

1. **`NP01` (Proibição de Duplicar Identidade de Tabela):** Uma tabela identificada dentro de `dados/procedures` **jamais** recebe um hash diferente do seu `ID_db` em `dados/tabelas_sistema`; ambas apontam para o **mesmo nó** em $\mathcal{I}_{db}$ (ou $\mathcal{I}_{db}^{\text{ext}}$ se pertencer a schema externo como `VETOR.R034FUN`).
2. **`NP02` (Aproveitamento Obrigatório de `%TYPE` na Assinatura):** Declarações de parâmetros como `p_seq_atendimento atendimento.seq_atendimento%TYPE` devem gerar `ID_col` mesmo que a coluna não reapareça explicitamente em um `SELECT` (ex.: usada apenas como variável ou repassada a outra rotina).
3. **`NP03` (Desambiguação de Colunas em Cursores Multi-Tabela):** Em cursores com junção sem alias em alguma coluna (ex.: `SELECT SEQ_ITEM_AVALIACAO, ITEM_AVALIACAO.SEQ_AVALIACAO FROM ITEM_AVALIACAO, ITEM_COMPOSICAO`), o vinculador cruza primeiro com colunas já conhecidas das tabelas participantes antes de atribuir a tabela pai.
4. **`NP04` (Isolamento de Objetos `WRAPPED`):** Procedures `WRAPPED` geram `ID_proc(p)` apenas pelo cabeçalho (`SCHEMA`, `NOME_PROCEDURE`), com lista vazia de colunas internas e sem falha de pipeline.
5. **`NP05` (Registro de I/O de Sistema de Arquivos quando Presente):** Chamadas a `UTL_FILE` ou `TEXT_IO` (ex.: `ALLAN.GERA_ARQUIVO`, `ALLAN.P_GERA_TXT`) são anotadas como metadado `"uses_external_file_io": true` na identidade da procedure, evitando confundi-las com tabelas relacionais.
6. **`NP06` (Execução Determinística + `Gemma` por Unidade):** Como cada linha de `export_202612011433.md` é uma procedure autocontida de tamanho reduzido, um parser SQL/PLSQL determinístico (ou `Gemma` processando **1 procedure por vez** após `HP01–HP04`) extrai os fatos sintáticos, e o script gera todos os hashes.

---

## 5. Prompt `Gemma` (Camada 1 — 1 Procedure Limpa por Vez) e Schema JSON

### 5.1. Prompt Operacional

```markdown
Você é um Analisador Estrutural PL/SQL de Camada 1.
Você receberá o código limpo de UMA ÚNICA procedure Oracle (`schema` e `procedure_name`).
Retorne EXCLUSIVAMENTE um JSON válido contendo:
1. `parameters`: lista ordenada `{ "position": 1, "name": "...", "mode": "IN|OUT|IN_OUT", "raw_type": "...", "anchored_table": "string|null", "anchored_column": "string|null" }`.
2. `table_column_usages`: lista de `{ "schema": "string|null", "table": "string", "column": "string|null", "role": "TYPE_ANCHOR|READ_PROJ|READ_FILTER|WRITE_INSERT|WRITE_UPDATE|WRITE_DELETE" }`.
3. `called_routines`: lista de procedures/functions chamadas `{ "schema": "string|null", "package": "string|null", "routine_name": "string", "arg_count": 0 }`.

REGRAS ESTRITAS:
- Ignore qualquer código comentado.
- Se um comando fizer `SELECT * FROM T`, registre `column: null` para `T` (proibido adivinhar nomes de colunas não escritas no texto).
```

### 5.2. Contrato JSON de Saída (`L1_PROCEDURES`)

```json
{
  "layer": 1,
  "mapping_kind": "L1_DATABASE_PROCEDURES",
  "procedures": [
    {
      "proc_id": "DB_PROC::c72a...",
      "source_kind": "DB",
      "schema": "AVALIACAO",
      "procedure_name": "PR_GERA_CONCEITO",
      "body_visibility": "CLEAR_PLSQL",
      "positional_signature": [
        { "mode": "IN", "type": "ANCHOR_COL(AVALIACAO.AVALIACAO.SEQ_AVALIACAO)" },
        { "mode": "IN", "type": "ANCHOR_COL(AVALIACAO.TIPO_AVALIACAO.SEQ_TIPO_AVALIACAO)" },
        { "mode": "IN", "type": "ANCHOR_COL(AVALIACAO.AVALIACAO.DAT_ANO)" },
        { "mode": "IN", "type": "ANCHOR_COL(PESSOA.ESTUDANTE.SEQ_PESSOA)" },
        { "mode": "IN", "type": "ANCHOR_COL(PESSOA.ESTUDANTE.SEQ_ESTUDANTE)" },
        { "mode": "IN", "type": "NUMBER" }
      ],
      "referenced_tables": ["DB_REL::11a0...", "DB_REL::22b1...", "DB_REL::33c2..."],
      "referenced_columns": [
        {
          "column_id": "DB_REL::33c2...::COL::DES_CONCEITO",
          "parent_table_id": "DB_REL::33c2...",
          "role": "WRITE_INSERT"
        }
      ],
      "discovered_routine_stubs": ["DB_PROC_STUB::90f1..."]
    }
  ]
}
```
