# Especificação e Fórmula Matemática de Identidade Estrutural de Código (C# / 4GL) e Colunas Derivadas (`Camada 1 — Structural Comprehension`)

> **Escopo:** Modelo formal determinístico para mapear as identidades estruturais de unidades executáveis de código em `mapping/<aplicacao>/` e as **identidades hierárquicas de colunas de banco de dados extraídas do código**, cumprindo rigorosamente `information layer2.0.txt` (linhas 15–16, 34–39 e pré-requisito estrutural da linha 43):
> 1. **C# / OO:** Proibição de mapear classes isoladas como estrutura; inclusão obrigatória de `Aplicação`, `DLL`, `Versão` e `Namespace.Classe`; distinção posicional estrita pela **ordenação dos parâmetros de entrada** sem depender do nome do método (com tratamento algébrico anti-colisão para sobrecargas homomórficas);
> 2. **4GL / Oracle Forms:** Ancoragem estrutural de Camada 1 para que toda unidade do Call Flow na Camada 2 parta de uma identidade L1 válida;
> 3. **Colunas de Banco de Dados:** Extração a partir do código existente com identidade derivada **idêntica à da tabela pai somada ao nome canônico da coluna**.
>
> **Público-alvo na extração local (1 arquivo por vez):** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), cabendo ao motor determinístico toda normalização de tipos e geração de hashes.

---

## 1. Identificação da Fonte de Aplicação (`mapping/<app>/`)

Conforme `information layer2.0.txt` (linhas 15–16), cada subpasta imediata no primeiro nível de `mapping/` define uma aplicação $a \in \mathcal{A}$:

$$
\forall \text{ arquivo } f \text{ sob } \text{mapping}/\langle \text{pasta}_1 \rangle/\dots : \qquad App(f) = v_{\text{norm}}(\langle \text{pasta}_1 \rangle), \qquad src(u) = App(f)
$$

---

## 2. Identidade Estrutural de Métodos C# (`CODE_OO`)

### 2.1. Restrição de Granularidade Estrutural (Exclusão de Classes Isoladas)

Seja $\mathcal{C}(f)$ o conjunto de tipos (`class`, `struct`, `interface`) declarados no arquivo $f$ e $\mathcal{M}(c)$ o conjunto de métodos/construtores/handlers declarados em $c \in \mathcal{C}(f)$. A projeção estrutural de Camada 1 descarta classes sem métodos ou classes como nós autônomos:

$$
\mathcal{I}_{code}^{\text{OO}}(f) = \bigcup_{c \in \mathcal{C}(f)} \big\{\, ID_{code}(m) \;\big|\; m \in \mathcal{M}(c) \,\big\}, \qquad \mathcal{C}(f) \cap \mathcal{I}_{code}^{\text{OO}}(f) = \emptyset
$$

O nome qualificado `Namespace.Classe(m)` atua **exclusivamente como coordenada de escopo** embutida na identidade de cada método $m$ (fundindo automaticamente declarações `partial class` de `.cs` e `.Designer.cs` sob o mesmo `Namespace.Classe`).

### 2.2. Tupla Ordenada de Parâmetros de Entrada ($\tau_{\text{in}}(m)$)

Para um método $m$ com lista ordenada de parâmetros $(p_1, p_2, \dots, p_r)$, extrai-se a sequência posicional dos tipos CLR canônicos (ex.: `int` $\mapsto$ `System.Int32`, `string` $\mapsto$ `System.String`, `List<T>` $\mapsto$ `System.Collections.Generic.List<T>`, preservando qualificadores `ref`/`out`/`in`/`params`), **ignorando o nome do método e os nomes locais das variáveis**:

$$
\boxed{
\tau_{\text{in}}(m) =
\begin{cases}
\text{"()"}, & \text{se } r = 0 \\[4pt]
\text{"("} \parallel \text{TipoCanônico}(p_1) \parallel \text{","} \parallel \cdots \parallel \text{","} \parallel \text{TipoCanônico}(p_r) \parallel \text{")"}, & \text{se } r \geq 1
\end{cases}
}
$$

Consequentemente, quaisquer dois métodos com tipos invertidos — ex.: `(System.Int32, System.String)` vs. `(System.String, System.Int32)` — produzem $\tau_{\text{in}}(m_1) \neq \tau_{\text{in}}(m_2)$ mesmo sem consultar seus nomes.

### 2.3. Equação de Identidade C# e Resolução de Homomorfismo Intra-Classe

Seja $\mathcal{G}_{\text{hom}}(c, \tau) = \{ m' \in \mathcal{M}(c) \mid \tau_{\text{in}}(m') = \tau \}$ o grupo de métodos da mesma classe $c$ e mesma DLL que compartilham exatamente a mesma tupla ordenada de entrada (por exemplo, `btnSalvar_Click(object, EventArgs)` e `btnExcluir_Click(object, EventArgs)`, ou `Ativar(int)` e `Inativar(int)`).

Define-se a **Chave Primária de Distinção Posicional** $\kappa_{\text{pos}}(m)$ e o **Selo de Bijeção** $\delta_{\text{bij}}(m)$:

$$
\kappa_{\text{pos}}(m) = \Big( App(m),\; DLL(m),\; Vers\tilde{a}o(m),\; Namespace.Classe(m),\; \tau_{\text{in}}(m) \Big)
$$

$$
\delta_{\text{bij}}(m) =
\begin{cases}
\text{"UNIQUE\_SIG"}, & \text{se } \big|\mathcal{G}_{\text{hom}}(Classe(m), \tau_{\text{in}}(m))\big| = 1 \\[4pt]
\text{"SLOT\_"} \parallel H_{64}\big(\text{NomeMetodo}(m) \parallel \text{AridadeGenérica}(m)\big), & \text{se } \big|\mathcal{G}_{\text{hom}}(Classe(m), \tau_{\text{in}}(m))\big| \geq 2
\end{cases}
$$

A identidade estrutural única de Camada 1 para métodos C# — 100% compatível com `formula_mapeamento_dominio.md` — é:

$$
\boxed{
ID_{code}(m) = \text{"CODE\_OO::"} \parallel H_{256}\Big(\text{"LAYER1\_CODE\_OO"} \parallel App(m) \parallel DLL(m) \parallel Vers\tilde{a}o(m) \parallel Namespace.Classe(m) \parallel \tau_{\text{in}}(m) \parallel \delta_{\text{bij}}(m)\Big)
}
$$

> **Propriedade Garantida:**
> 1. Dois métodos sobrecarregados na mesma classe (`Calcular(int, decimal)` vs. `Calcular(decimal, int)` vs. `Calcular(int)`) têm $|\mathcal{G}_{\text{hom}}| = 1$ em cada assinatura e são distinguidos **exclusivamente** por $\tau_{\text{in}}(m)$ (`UNIQUE_SIG`), cumprindo estritamente a regra da linha 37.
> 2. Dois métodos funcionalmente distintos na mesma classe com parâmetros idênticos (`Salvar(object, EventArgs)` vs. `Cancelar(object, EventArgs)`) não colidem graças a $\delta_{\text{bij}}(m)$, impedindo colapso de arestas na Camada 2.

### 2.4. Resolução de `DLL(m)` e `Versão(m)` no Projeto

Os metadados binários de $m$ são extraídos deterministicamente dos manifestos do projeto onde o arquivo $f$ reside (`.csproj`, `AssemblyInfo.cs`, `packages.config` ou cabeçalho de descompilação):
- $DLL(m) = \text{AssemblyName}(\text{Projeto}(f)) \parallel \text{".dll"}$ (fallback: `NomePastaProjeto.dll` se `.csproj` ausente);
- $Vers\tilde{a}o(m) = \text{AssemblyVersion}(\text{Projeto}(f))$ (fallback canônico: `"0.0.0.0"` quando não versionado no fonte).

---

## 3. Identidade Estrutural de Unidades 4GL / Oracle Forms (`CODE_4GL`)

Para satisfazer a invariante global da Camada 2 (*"todos os mapeamentos de call flow devem ser originados de um mapeamento com identidade estrutural do nível anterior"*), cada Program Unit, Trigger ou Bloco PL/SQL de um módulo `.sql`/`.fmb` em `mapping/<app>/` recebe na Camada 1:

$$
\boxed{
ID_{PL}(u) = \text{"CODE\_4GL::"} \parallel H_{256}\Big(\text{"LAYER1\_CODE\_4GL"} \parallel App(u) \parallel ModuloCan\hat{o}nico(u) \parallel EscopoBloco(u) \parallel Categoria(u) \parallel \tau_{\text{4GL}}(u)\Big)
}
$$

onde $\tau_{\text{4GL}}(u)$ é a assinatura posicional de tipos canônicos (para `PROCEDURE`/`FUNCTION` locais) ou `NomeTrigger(Alvo)` (para triggers de Form/Bloco/Item).

---

## 4. Identidade Derivada de Colunas de Tabelas a partir do Código ($\mathcal{I}_{col}$)

### 4.1. Regra de Composição Estrita Pai + Coluna (Linha 38)

Conforme `information layer2.0.txt` (linha 38), `dados/tabelas_sistema` não lista todas as colunas não-FK das tabelas; elas devem ser descobertas através do código existente (queries `SELECT`, `INSERT`, `UPDATE`, `DELETE`, `MERGE`, mapeamentos ORM `[Column]`, `DataReader["COL"]`, `:BLOCO.ITEM` com Data Block vinculado a tabela) e receber uma **identidade idêntica à da tabela pai somada ao nome da coluna**.

Seja $ID_{db}(s, t)$ a identidade da tabela pai obtida por `formula_mapeamento_l1_tabelas_relacional.md` (via $\mathcal{R}_{\text{tab}}$) e $c_{\text{norm}} = v_{\text{norm}}(\text{nome\_coluna})$ o identificador canônico da coluna. Define-se a identidade estrutural composta da coluna:

$$
\boxed{
ID_{col}(s, t, c) = ID_{db}(s, t) \parallel \text{"::COL::"} \parallel c_{\text{norm}}
}
$$

### 4.2. Propriedades Algébricas de $ID_{col}$

1. **Herança Literal da Identidade Pai (Prefixo Exato):**
   A função de projeção $\pi_{\text{tab}}\big(ID_{col}(s, t, c)\big) = \text{split}(ID_{col}, \text{"::COL::"})[0] = ID_{db}(s, t)$ recupera em tempo $O(1)$ e **sem consulta a tabela auxiliar** exatamente a identidade relacional da tabela pai.
2. **Idempotência Multi-Aplicação:**
   Se um método C# em `App_A` lê `SIHOSP.ATENDIMENTO.DAT_ENTRADA`, um Form em `App_B` grava `:ATENDIMENTO.DAT_ENTRADA` e uma procedure em `dados/procedures` referencia `atendimento.dat_entrada%TYPE`, os três convergem **exatamente para a mesma identidade** $ID_{col}(\text{SIHOSP}, \text{ATENDIMENTO}, \text{DAT\_ENTRADA})$, registrando no metadado `evidence_sources` o conjunto de unidades $u \in \mathcal{I}_{code} \cup \mathcal{I}_{proc}$ que comprovaram sua existência.
3. **Expansão Proibida de `SELECT *`:**
   Quando o código executa `SELECT * FROM T` sem listar colunas explícitas, **não se inventam colunas**; apenas colunas efetivamente referenciadas em projeções, filtros `WHERE`, `JOIN`, `ORDER BY`, `GROUP BY`, `DataReader["..."]`, `%TYPE` ou `relacionamento_tabelas` geram entradas em $\mathcal{I}_{col}$.

---

## 5. Normas Obrigatórias de Funcionamento (`NC01` a `NC06`)

1. **`NC01` (Proibição de Nó de Classe Isolada):** Interfaces, classes abstratas, DTOs sem métodos de negócio e classes de serviço **não** entram em $\mathcal{I}_{code}$ como nós independentes; apenas métodos executáveis entram.
2. **`NC02` (Invariância ao Nome de Parâmetro Local):** Renomear `void Salvar(int codPaciente)` para `void Salvar(int idPaciente)` mantém $\tau_{\text{in}}(m) = \text{"(System.Int32)"}$ inalterado e preserva o mesmo $ID_{code}(m)$.
3. **`NC03` (Sensibilidade Estrita à Ordem dos Tipos):** `(System.Int32, System.DateTime)` e `(System.DateTime, System.Int32)` geram obrigatoriamente identidades distintas.
4. **`NC04` (Ancoragem Obrigatória de Coluna em Tabela Pai):** Nenhuma coluna pode receber identidade solta `COL::NOME`; se o alias SQL em uma query com múltiplas tabelas for ambíguo (`SELECT SEQ_PESSOA FROM A, B` sem alias `a.`/`b.`), a coluna só é vinculada se apenas uma das tabelas do `FROM` já possuir a coluna comprovada ou aguarda resolução no passe global, marcando `"table_resolution": "AMBIGUOUS"` caso contrário.
5. **`NC05` (Rastreabilidade para Camada 2):** Todo arquivo processado emite um mapa local `local_symbol -> ID_code(m)` usado diretamente por `formula_mapeamento_oob.md` e `formula_mapeamento_oracleforms.md`.
6. **`NC06` (Extração `Gemma` Estritamente Sintática):** O modelo `Gemma` extrai apenas os nomes literais de tipos, métodos e pares `(tabela, coluna)` presentes no código de 1 arquivo por vez; a montagem de $\tau_{\text{in}}$, $\delta_{\text{bij}}$, $ID_{code}$ e $ID_{col}$ ocorre em script determinístico pós-extração.

---

## 6. Prompt `Gemma` (Camada 1 — Extração Estrutural de Código e Colunas) e Schema JSON

### 6.1. Prompt Operacional (1 Arquivo por Vez)

```markdown
Você é um Extrator Estrutural Determinístico de Camada 1 (C# / OO e SQL).
Leia APENAS o arquivo fornecido e retorne EXCLUSIVAMENTE um JSON válido com:
1. Os metadados de namespace e classe APENAS como contexto dos métodos (NÃO crie identidades para classes vazias ou propriedades automáticas sem lógica).
2. Para cada método ou construtor com corpo executável:
   - `method_name`: nome literal do método;
   - `ordered_input_types`: lista ordenada EXATA dos tipos dos parâmetros de entrada, na ordem em que aparecem, ignorando os nomes das variáveis;
   - `referenced_table_columns`: lista de objetos `{ "schema": "string|null", "table": "string", "columns": ["COL1", "COL2"] }` extraídos de comandos SQL, atributos ORM, DataReader ou bindings de dados presentes neste método.

REGRAS ESTRITAS:
- Proibido inventar colunas quando houver `SELECT *`.
- Proibido alterar a ordem dos parâmetros de entrada.
```

### 6.2. Contrato JSON Consolidado Gerado pelo Motor da Camada 1

```json
{
  "layer": 1,
  "mapping_kind": "L1_CODE_METHODS_AND_DERIVED_COLUMNS",
  "application_name": "AgendamentoNet",
  "code_identities": [
    {
      "code_id": "CODE_OO::81d4...",
      "source_kind": "APPLICATION",
      "application": "AGENDAMENTONET",
      "dll_name": "Famema.Agendamento.dll",
      "dll_version": "1.4.0.0",
      "namespace_class": "Famema.Agendamento.UCAgendaAcessoMn",
      "ordered_input_signature": "(System.Int32,System.DateTime)",
      "homomorphic_slot": "UNIQUE_SIG",
      "lexical_method_name": "CarregarHorarios",
      "is_auto_boilerplate": false
    }
  ],
  "derived_column_identities": [
    {
      "column_id": "DB_REL::5e20...::COL::DAT_AGENDA",
      "parent_table_id": "DB_REL::5e20...",
      "schema": "SIHOSP",
      "table_name": "HORARIO_AGENDA",
      "column_name": "DAT_AGENDA",
      "evidence_code_ids": ["CODE_OO::81d4..."]
    }
  ]
}
```
