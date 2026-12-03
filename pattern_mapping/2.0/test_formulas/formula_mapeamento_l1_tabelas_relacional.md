# Especificação e Fórmula Matemática de Identidade e Relacionamento de Tabelas (`Camada 1 — Structural Comprehension`)

> **Escopo:** Modelo algébrico determinístico de identidade estrutural de banco de dados relacional e grafo direcionado de integridade referencial (`FK`), atendendo às especificações da **Camada 1** em `information layer2.0.txt` (linhas 28–32):
> - Regra global de identidade relacional disjunta e inconfundível (`DB_REL`);
> - Mapeamento das tabelas existentes via `input/tabelas_sistema` (`dados/tabelas_sistema`);
> - Mapeamento das relações entre tabelas via `input/relacionamento_tabelas` (`dados/relacionamento_tabelas`), alimentando diretamente a Camada 2 ($R_{db}, W_{db}, S_{gate}$) e a Camada 3 (`formula_mapeamento_dominio.md`).
>
> **Público-alvo na etapa semântica opcional:** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), **sem nenhum cálculo de hash ou grafo dentro do LLM**.

---

## 1. Universo de Entrada e Higienização Estrutural

### 1.1. Fontes de Alimentação (`input/` $\leftrightarrow$ `dados/`)

Consomem-se os dois conjuntos tabulares extraídos do catálogo do SGBD:

1. **Catálogo de Tabelas ($T_{\text{raw}}$ — `dados/tabelas_sistema`):**
   Tuplas $(s, t)$ correspondentes a `(SCHEMA_NOME, TABELA)` oriundas de `ALL_TABLES`.
2. **Catálogo de Colunas de Chaves Estrangeiras ($R_{\text{raw}}$ — `dados/relacionamento_tabelas`):**
   Tuplas $(s_o, t_o, c_o, k_{fk}, s_d, t_d, c_d, k_{pk}, r_{del}, pos)$ correspondentes a `(SCHEMA_ORIGEM, TABELA_ORIGEM, COLUNA_ORIGEM, NOME_FK, SCHEMA_DESTINO, TABELA_DESTINO, COLUNA_DESTINO, CONSTRAINT_REFERENCIADA, DELETE_RULE, POSITION)`.

### 1.2. Filtro de Schemas Internos do SGBD ($\mathcal{S}_{\text{sys}}$)

Para impedir contaminação do grafo estrutural por dicionários internos do Oracle, define-se o conjunto de schemas de sistema:

$$
\mathcal{S}_{\text{sys}} = \{\text{SYS}, \text{SYSTEM}, \text{CTXSYS}, \text{EXFSYS}, \text{MDSYS}, \text{ORDSYS}, \text{ORDPLUGINS}, \text{OUTLN}, \text{DBSNMP}, \text{WMSYS}, \text{XDB}, \text{SYSMAN}\}
$$

O conjunto de tabelas relacionais válidas de negócio na coleta é:

$$
T_{\text{cat}} = \{\, (v_{\text{norm}}(s), v_{\text{norm}}(t)) \in T_{\text{raw}} \mid v_{\text{norm}}(s) \notin \mathcal{S}_{\text{sys}} \,\}
$$

onde $v_{\text{norm}}(x) = \text{UPPER}(\text{TRIM}(x))$ é a normalização lexical canônica.

---

## 2. Modelo de Identidade Inconfundível de Tabela Relacional ($\mathcal{I}_{db}$)

### 2.1. Função de Identidade Estrutural Primária

Para cada tabela $(s, t) \in T_{\text{cat}}$, sua identidade única e imutável na Camada 1 é definida por hash criptográfico determinístico (`SHA-256` truncado em 128 bits ou completo em hexadecimal, precedido por namespace legível):

$$
\boxed{
ID_{db}(s, t) = \text{"DB\_REL::"} \parallel H_{256}\Big(\text{"LAYER1\_DB\_REL"} \parallel SGBD \parallel s \parallel t\Big)
}
$$

Onde:
- O prefixo explícito `"DB_REL::"` e a semente de domínio `"LAYER1_DB_REL"` classificam formalmente o objeto como **estrutura persistente de banco relacional**, garantindo disjunção estrita ($\mathcal{I}_{db} \cap \mathcal{I}_{code} = \emptyset$, $\mathcal{I}_{db} \cap \mathcal{I}_{proc} = \emptyset$):
  $$
  \forall x \in \mathcal{I}_{db},\; \forall y \in \mathcal{I} \setminus \mathcal{I}_{db} : \quad ID(x) \neq ID(y)
  $$
- $src\big(ID_{db}(s, t)\big) = \text{"DB"}$ (fonte estrutural de banco de dados para a Camada 3).

### 2.2. Resolução de Tabelas Não Qualificadas e Tabelas Externas à Coleta ($\mathcal{I}_{db}^{\text{ext}}$)

Como códigos legados (PL/SQL, Oracle Forms e C#) frequentemente referenciam tabelas sem prefixo de schema (`SELECT ... FROM AGENDA`) ou tabelas em outros bancos/DBLinks (`BENNER.*`, `RUBI.*`, `SENIOR_FAMAR.*`, `VETOR.*`), define-se o operador determinístico de resolução $\mathcal{R}_{\text{tab}}(s_{?}, t, s_{\text{ctx}})$:

$$
\boxed{
\mathcal{R}_{\text{tab}}(s_{?}, t, s_{\text{ctx}}) =
\begin{cases}
ID_{db}(s_{?}, t), & \text{se } s_{?} \neq \varnothing \;\land\; (s_{?}, t) \in T_{\text{cat}} \\[4pt]
ID_{db}^{\text{ext}}(s_{?}, t), & \text{se } s_{?} \neq \varnothing \;\land\; (s_{?}, t) \notin T_{\text{cat}} \\[4pt]
ID_{db}(s_{\text{ctx}}, t), & \text{se } s_{?} = \varnothing \;\land\; (s_{\text{ctx}}, t) \in T_{\text{cat}} \\[4pt]
ID_{db}(s^*, t), & \text{se } s_{?} = \varnothing \;\land\; \exists!\, s^* \text{ tal que } (s^*, t) \in T_{\text{cat}} \\[4pt]
ID_{db}^{\text{amb}}(t), & \text{se } s_{?} = \varnothing \;\land\; |\{s \mid (s, t) \in T_{\text{cat}}\}| > 1 \;\;(\text{exige sinônimo/prioridade})
\end{cases}
}
$$

onde $ID_{db}^{\text{ext}}(s, t) = \text{"DB\_REL\_EXT::"} \parallel H_{256}(\text{"LAYER1\_DB\_EXT"} \parallel SGBD \parallel s \parallel t)$ preserva a identidade relacional sem perder fluxos que cruzam schemas fora da coleta parcial.

---

## 3. Construção Algébrica do Multigrafo de Relacionamentos (`FK`)

### 3.1. Agregação de Chaves Estrangeiras Simples e Compostas

Em `dados/relacionamento_tabelas`, constraints compostas aparecem distribuídas em múltiplas linhas com o mesmo `(SCHEMA_ORIGEM, TABELA_ORIGEM, NOME_FK)` (ex.: `AOB_APL_FK` com `SEQ_SISTEMA` e `SEQ_APLICACAO`). Agrupam-se as linhas pela chave de constraint $k = (s_o, t_o, k_{fk})$:

$$
\boxed{
fk(k) = \Big(\, u_{\text{orig}} = ID_{db}(s_o, t_o),\;\; u_{\text{dest}} = ID_{db}(s_d, t_d),\;\; \vec{C}_{\text{orig}}(k),\;\; \vec{C}_{\text{dest}}(k),\;\; del(k),\;\; pk\_part(k),\;\; not\_null(k) \,\Big)
}
$$

Onde:
- $\vec{C}_{\text{orig}}(k) = (c_{o,1}, \dots, c_{o,m})$ e $\vec{C}_{\text{dest}}(k) = (c_{d,1}, \dots, c_{d,m})$ são as tuplas ordenadas de colunas pareadas por posição;
- A identidade única da própria aresta estrutural de relacionamento é:
  $$
  ID_{fk}(k) = \text{"DB\_FK::"} \parallel H_{256}\Big(ID_{db}(s_o, t_o) \parallel k_{fk} \parallel ID_{db}(s_d, t_d)\Big)
  $$

### 3.2. Cálculo dos Atributos Estruturais Exigidos pela Camada 3

Para alimentar sem lacunas a equação $W_{db}(t_i, t_j)$ em `formula_mapeamento_dominio.md`:

1. **Regra de Exclusão Normalizada ($del(k)$):**
   $$
   del(k) =
   \begin{cases}
   \text{CASCADE}, & \text{se } \text{DELETE\_RULE} = \text{"CASCADE"} \\
   \text{SET\_NULL}, & \text{se } \text{DELETE\_RULE} = \text{"SET NULL"} \\
   \text{NO\_ACTION}, & \text{caso contrário}
   \end{cases}
   $$

2. **Grau de Entrada Referencial ($\text{deg}_{FK}^{\text{in}}$ — Detector de *Hubs*):**
   Para toda tabela $t \in \mathcal{I}_{db}$, contabiliza-se o número de constraints distintas de tabelas terceiras que apontam para $t$ (excluindo auto-relacionamentos $u_{\text{orig}} = u_{\text{dest}}$, como `CA_CLIENTE.SEQ_CLIENTE_INATIVACAO`):
   $$
   \boxed{
   \text{deg}_{FK}^{\text{in}}(t) = \big|\{\, fk(k) \in E_{FK} \mid u_{\text{dest}}(k) = t \;\land\; u_{\text{orig}}(k) \neq t \,\}\big|
   }
   $$

3. **Participação na Chave Primária ($pk\_part(k)$) e Obrigatoriedade ($not\_null(k)$):**
   Seja $PK(t) \subseteq Cols(t)$ o conjunto de colunas da chave primária de $t$:
   - **Modo Completo** (quando `ALL_CONS_COLUMNS` para `constraint_type = 'P'` e `ALL_TAB_COLUMNS.NULLABLE` estão presentes em `input/`):
     $$
     pk\_part(k) = I\big(\text{set}(\vec{C}_{\text{orig}}(k)) \subseteq PK(u_{\text{orig}})\big), \qquad
     not\_null(k) = \prod_{c \in \vec{C}_{\text{orig}}(k)} I\big(\text{NULLABLE}(u_{\text{orig}}, c) = \text{'N'}\big)
     $$
   - **Modo de Inferência Estrutural Determinística** (fallback quando `input/` contém apenas as 2 queries atuais de `tabelas_sistema` e `relacionamento_tabelas`, onde $PK(t)$ só é observável diretamente para tabelas que são *destino* de alguma FK):
     Seja $PK_{\text{obs}}(t) = \bigcup_{fk : u_{\text{dest}}(fk) = t} \text{set}(\vec{C}_{\text{dest}}(fk))$. Então:
     $$
     \widehat{pk\_part}(k) =
     \begin{cases}
     I\big(\text{set}(\vec{C}_{\text{orig}}(k)) \subseteq PK_{\text{obs}}(u_{\text{orig}})\big), & \text{se } PK_{\text{obs}}(u_{\text{orig}}) \neq \emptyset \\[4pt]
     1, & \text{se } PK_{\text{obs}}(u_{\text{orig}}) = \emptyset \;\land\; \big(del(k) = \text{CASCADE} \;\lor\; |\vec{C}_{\text{orig}}(k)| \geq 2 \text{ em tabela associativa}\big) \\[4pt]
     0, & \text{caso contrário}
     \end{cases}
     $$
     e $\widehat{not\_null}(k) = \max\big(\widehat{pk\_part}(k),\, I(\text{coluna sem sufixo anulável } \notin \{\text{\_EXCLUI, \_ALTERA, \_INATIVACAO, \_PAI, \_COMPOR}\})\big)$, marcando `"inferred_metadata": true` no contrato JSON.

---

## 4. Normas Obrigatórias de Funcionamento (`NT01` a `NT06`)

1. **`NT01` (Exclusividade da Identidade Relacional):** Nenhum objeto fora de `tabelas_sistema` / `relacionamento_tabelas` (ou referências SQL a tabelas externas `DB_REL_EXT`) pode receber o prefixo `"DB_REL::"`. Views, sequences e procedures possuem espaços de nomes disjuntos.
2. **`NT02` (Preservação de Auto-Relacionamentos Hierárquicos):** Constraints onde $u_{\text{orig}} = u_{\text{dest}}$ (ex.: `INFRA_ESTRUTURA.SEQ_INFRA_ESTRUTURA_COMPOR` ou `AREA_PROGRAMACAO.SEQ_AREA_PROGRAMACAO_COMPOR`) são preservadas em $E_{FK}$ com flag `"is_self_hierarchy": true`, mas não inflam $\text{deg}_{FK}^{\text{in}}(t)$.
3. **`NT03` (Fusão Obrigatória de FKs Compostas):** É proibido emitir 3 arestas separadas para uma única FK composta de 3 colunas (ex.: `SEQ_SISTEMA`, `SEQ_APLICACAO`, `SEQ_OBJETO` em `COB_AOB_FK`); ela constitui **uma única aresta** $fk(k)$ com cardinalidade colunar $m = 3$.
4. **`NT04` (Imutabilidade Incremental):** A identidade $ID_{db}(s, t)$ depende apenas de `(SGBD, Schema, Tabela)` normalizados; adicionar novas colunas ou novas FKs no banco **jamais altera** o $ID_{db}$ já emitido.
5. **`NT05` (Compatibilidade de Pasta `input/` vs `dados/`):** O carregador deve resolver automaticamente `input/tabelas_sistema` (ou alias `dados/tabelas_sistema`) e `input/relacionamento_tabelas` (ou alias `dados/relacionamento_tabelas`).
6. **`NT06` (Zero Uso de LLM na Construção do Grafo):** Como `tabelas_sistema` e `relacionamento_tabelas` já são metadados tabulares determinísticos do SGBD, 100% desta fórmula executa via parser algébrico direto (custo de tokens = `0`). O modelo `Gemma` só é acionado opcionalmente se desejar classificar o papel cadastral/transacional preliminar de tabelas órfãs sem código.

---

## 5. Schema JSON de Saída (Contrato Camada 1 — Banco Relacional)

```json
{
  "layer": 1,
  "mapping_kind": "L1_RELATIONAL_TABLES_AND_FKS",
  "sgbd": "ORACLE",
  "tables": [
    {
      "table_id": "DB_REL::a9f3...",
      "source_kind": "DB",
      "schema": "CA",
      "table_name": "CA_CLIENTE_OBJETO",
      "is_external_uncollected": false,
      "fk_in_degree": 0,
      "fk_out_degree": 3,
      "observed_pk_columns": ["SEQ_SISTEMA", "SEQ_APLICACAO", "SEQ_OBJETO", "SEQ_CLIENTE"]
    }
  ],
  "foreign_keys": [
    {
      "fk_id": "DB_FK::44c1...",
      "constraint_name": "COB_AOB_FK",
      "from_table_id": "DB_REL::a9f3...",
      "to_table_id": "DB_REL::71b0...",
      "from_columns": ["SEQ_SISTEMA", "SEQ_APLICACAO", "SEQ_OBJETO"],
      "to_columns": ["SEQ_SISTEMA", "SEQ_APLICACAO", "SEQ_OBJETO"],
      "referenced_pk_constraint": "CA_APLICACAO_OBJETO_PK",
      "delete_rule": "CASCADE",
      "pk_part": 1,
      "not_null": 1,
      "is_self_hierarchy": false,
      "inferred_metadata": true
    }
  ]
}
```
