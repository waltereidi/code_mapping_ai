# Especificação e Fórmula Matemática de Identificação e Escopo de Aplicações (`Camada 3 — Tech Stack`)

> **Escopo:** Modelo algébrico determinístico para identificar, isolar e agrupar **Aplicações** e distinguir artefatos de **Banco de Dados** vs. **Aplicações de Código**, atendendo rigorosamente a `information layer2.0.txt` (linhas 14–16, 53 e 55–56):
> - *"definições de como identificar uma aplicação : através da fonte descrita no primeiro nível estrutural dos dados, se é banco de dados ou possui um nome de aplicação"*
> - Garantia de ortogonalidade entre **Aplicação** (fronteira física de implantação/código) e **Domínio de Negócio** (`formula_mapeamento_dominio.md`).
>
> **Público-alvo na síntese descritiva pós-cálculo:** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), **zero inferência matemática no LLM**.

---

## 1. Função Estrutural de Origem Primária ($src_{L1}$)

Todo vértice estrutural $x \in \mathcal{I}_{L1} = \mathcal{I}_{db} \sqcup \mathcal{I}_{col} \sqcup \mathcal{I}_{proc} \sqcup \mathcal{I}_{code}$ carrega desde a Camada 1 um discriminador imutável de fonte determinado **exclusivamente pela pasta física de alimentação** (`input/` vs. `mapping/<pasta_nivel_1>/`):

$$
\boxed{
src_{L1}(x) =
\begin{cases}
\langle \text{DB}, \;\text{SGBD} \rangle, & \text{se } x \in \mathcal{I}_{db} \cup \mathcal{I}_{col} \cup \mathcal{I}_{proc} \quad (\text{origem em } \texttt{input/} \text{ ou } \texttt{dados/}) \\[6pt]
\langle \text{APP}, \;v_{\text{norm}}(d_1(x)) \rangle, & \text{se } x \in \mathcal{I}_{code} \quad (\text{origem em } \texttt{mapping/}d_1(x)\texttt{/}\dots)
\end{cases}
}
$$

Onde $d_1(x)$ é o nome da subpasta imediata no **primeiro nível** abaixo de `mapping/` (conforme `information layer2.0.txt`, linhas 15–16: *"cada subpasta no primeiro nível representa o código fonte de uma aplicação"*).

Define-se o conjunto finito de aplicações de código do ecossistema:

$$
\mathcal{A} = \big\{\, a \;\big|\; \exists x \in \mathcal{I}_{code} \text{ tal que } src_{L1}(x) = \langle \text{APP}, a \rangle \,\big\}
$$

E a identidade canônica de cada aplicação (ou motor de banco) na Camada 3:

$$
\boxed{
ID_{app}(s) =
\begin{cases}
\text{"APP\_DB::"} \parallel H_{256}(\text{"LAYER3\_DB\_SOURCE"} \parallel SGBD), & \text{se } s = \langle \text{DB}, SGBD \rangle \\[4pt]
\text{"APP\_SYS::"} \parallel H_{256}(\text{"LAYER3\_APP\_SOURCE"} \parallel a), & \text{se } s = \langle \text{APP}, a \rangle
\end{cases}
}
$$

---

## 2. Particionamento Estrutural, Bibliotecas Compartilhadas e Reconciliação com `CA`

### 2.1. Pegada Estrutural Própria vs. Dependências Compartilhadas

Em monólitos corporativos C# e 4GL, uma mesma DLL compilada ou biblioteca utilitária $b$ (`DLL(m)`) pode aparecer referenciada por múltiplas aplicações $a_1, a_2 \in \mathcal{A}$ (ou residir em uma subpasta de componentes compartilhados como `BennerComponentes`). Para cada binário/módulo $b$, calcula-se sua multiplicidade de hospedagem:

$$
\mathcal{A}_{\text{host}}(b) = \big\{\, a \in \mathcal{A} \;\big|\; \exists u \in \mathcal{I}_{code}^{(a)} \text{ invocando ou declarando } b \,\big\}
$$

Classificando cada aplicação/raiz $a \in \mathcal{A}$ em dois papéis arquiteturais determinísticos:

$$
\text{PapelApp}(a) =
\begin{cases}
\text{SHARED\_LIBRARY}, & \text{se } \text{EntrypointsUI}(a) = \emptyset \;\land\; \big|\{ a' \in \mathcal{A} \setminus \{a\} \mid E(a' \to a) \neq \emptyset \}\big| \geq 2 \\[4pt]
\text{STANDALONE\_APPLICATION}, & \text{caso contrário}
\end{cases}
$$

### 2.2. Reconciliação com o Catálogo Institucional (`CA.CA_APLICACAO`)

Quando dados do Controle de Acesso (`dados/acesso_por_tela` ou `CA.CA_APLICACAO`) estão disponíveis, associa-se cada pasta de aplicação $a \in \mathcal{A}$ ao seu registro administrativo $a_{\text{CA}}$ por correspondência determinística das telas/módulos contidos em $a$:

$$
\text{ScoreMatch}(a, a_{\text{CA}}) = \frac{\big|\text{TelasExtraidas}(a) \cap \text{ObjetosCA}(a_{\text{CA}})\big|}{\big|\text{TelasExtraidas}(a)\big| + \varepsilon}
$$

atribuindo $a \leftrightarrow a_{\text{CA}}^*$ quando $\text{ScoreMatch}(a, a_{\text{CA}}^*) \geq \tau_{\text{app}}$ (padrão `0.50`), sem jamais fundir aplicações distintas de `mapping/` caso `CA_APLICACAO` agrupe menus heterogêneos.

---

## 3. Classificação de Call Flows por Fronteira de Aplicação

Para cada fluxo viável $P = (u_0 \to u_1 \to \cdots \to u_k) \in \mathcal{P}^*$ ($M(P) > 0$) vindo da Camada 2, define-se a projeção de fontes executáveis percorridas:

$$
\mathcal{S}_{\text{exec}}(P) = \big\{\, src_{L1}(u_i) \;\big|\; u_i \in U(P) \,\big\}, \qquad
\mathcal{A}(P) = \big\{\, a \in \mathcal{A} \;\big|\; \langle \text{APP}, a \rangle \in \mathcal{S}_{\text{exec}}(P) \,\big\}
$$

Todo Call Flow $P \in \mathcal{P}^*$ recebe uma classificação exata e mutuamente exclusiva de fronteira tecnológica:

$$
\boxed{
\text{TipoFronteira}(P) =
\begin{cases}
\text{DB\_INTERNAL\_FLOW}, & \text{se } |\mathcal{A}(P)| = 0 \;\land\; \langle \text{DB}, SGBD \rangle \in \mathcal{S}_{\text{exec}}(P) \quad (\text{jobs/procedures puras de banco}) \\[4pt]
\text{MONO\_APP\_FLOW}, & \text{se } |\mathcal{A}(P)| = 1 \;\land\; \langle \text{DB}, SGBD \rangle \notin \mathcal{S}_{\text{exec}}(P) \quad (\text{código + SQL direto em 1 app}) \\[4pt]
\text{HYBRID\_APP\_DBPROC\_FLOW}, & \text{se } |\mathcal{A}(P)| = 1 \;\land\; \langle \text{DB}, SGBD \rangle \in \mathcal{S}_{\text{exec}}(P) \quad (\text{1 app delegando lógica a } \texttt{dados/procedures}) \\[4pt]
\text{CROSS\_APP\_INTEGRATION\_FLOW}, & \text{se } |\mathcal{A}(P)| \geq 2 \quad (\text{integração direta entre múltiplas aplicações, ex.: Forms } \leftrightarrow \text{ .NET})
\end{cases}
}
$$

### 3.1. Matriz de Acoplamento entre Aplicações ($C_{\text{app}}$)

O grau de dependência operacional da aplicação $a_1$ sobre $a_2$ ($a_1 \neq a_2$, seja por chamada direta em código, seja por dependência de estado $S_{gate}$ em tabelas escritas por $a_2$) é:

$$
\boxed{
C_{\text{app}}(a_1 \to a_2) =
\underbrace{\sum_{\substack{P \in \mathcal{P}^* \\ (u \to v) \in P,\, src(u)=a_1,\, src(v)=a_2}} M(P)}_{\text{Acoplamento Síncrono de Chamada}}
\;+\;
\gamma_{\text{db}} \cdot \big|\, S_{gate}(a_1) \cap W_{db}(a_2) \,\big|
}
$$

onde $\gamma_{\text{db}} = 0.50$ pondera cada tabela gravada por $a_2$ que funciona como pré-requisito obrigatório de leitura para os fluxos de $a_1$.

---

## 4. Normas Obrigatórias de Funcionamento (`NA01` a `NA05`)

1. **`NA01` (Soberania da Fonte L1):** É proibido inferir o nome da aplicação por heurística semântica de nomes de tabelas; a aplicação decorre estritamente de $src_{L1}(x)$ definido na Camada 1 (`DB` para `input/` e `d_1(x)` para `mapping/`).
2. **`NA02` (Separação Estrita Banco vs. Aplicação):** Tabelas ($\mathcal{I}_{db}$) e procedures armazenadas ($\mathcal{I}_{proc}$) possuem sempre `source_kind = "DB"`. Mesmo que apenas uma aplicação $a$ escreva na tabela $t$, $t$ pertence ao **Domínio** governado pelos fluxos de $a$, mas sua **Fonte de Aplicação/Tecnologia** permanece `"DB"`.
3. **`NA03` (Relação $N:M$ entre Aplicações e Domínios):** Uma aplicação grande (ex.: `SIHOSP_FORMS`) pode abranger múltiplos domínios, e um único domínio (ex.: `Agendamento Ambulatorial`) pode ser operado por múltiplas aplicações (`SIHOSP_FORMS` + `AgendamentoNet` + `DB_PROC`), cruzando-se ambos pela matriz $M_{App \times Dom}(a, D_c) = |D_c^{\text{final}} \cap \mathcal{I}_{code}^{(a)}|$.
4. **`NA04` (Rastreamento de Tecnologias por Aplicação):** Para cada $a \in \mathcal{A}$, consolida-se automaticamente o perfil de *Tech Stack* (`.NET Framework / C#`, `Oracle Forms 10g`, `Oracle Reports`, `PL/SQL Stored Procedures`) a partir dos prefixos das identidades contidas (`CODE_OO`, `CODE_4GL`, `DB_PROC`).
5. **`NA05` (Determinismo Completo):** A identificação e o agrupamento de aplicações não dependem do LLM; o `Gemma` apenas redige o sumário arquitetural do catálogo JSON consolidado.

---

## 5. Schema JSON de Saída (`L3_APPLICATIONS_AND_TECH_STACK`)

```json
{
  "layer": 3,
  "mapping_kind": "L3_APPLICATION_IDENTIFICATION",
  "database_sources": [
    {
      "app_id": "APP_DB::01f9...",
      "source_type": "DB",
      "sgbd": "ORACLE",
      "tables_count": 1810,
      "procedures_count": 284
    }
  ],
  "applications": [
    {
      "app_id": "APP_SYS::77b2...",
      "source_type": "APPLICATION",
      "application_name": "ACTIVITY.NET",
      "ca_catalog_match": "PESSOAS",
      "role": "STANDALONE_APPLICATION",
      "tech_stack": ["CSHARP_OO", "ORACLE_SQL_CLIENT"],
      "assemblies": ["Activity.Net.exe@1.0.0.0"],
      "l1_code_units_count": 34,
      "l2_viable_flows_count": 9,
      "participating_domains": ["DOM_012"],
      "db_tables_written": ["DB_REL::..."],
      "db_tables_read": ["DB_REL::..."],
      "db_procedures_called": ["DB_PROC::..."]
    }
  ],
  "inter_application_coupling": [
    {
      "from_app": "ACTIVITY.NET",
      "to_app": "SIHOSP_FORMS",
      "direct_call_weight": 0.0,
      "shared_sgate_tables_count": 2,
      "total_coupling_score": 1.0
    }
  ]
}
```
