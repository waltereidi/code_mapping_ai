# Especificação e Fórmula Matemática de Nomenclatura e Glossário Ubíquo do Call Flow (`Camada 3 — Tech Stack / Client Heuristics`)

> **Escopo:** Modelo algébrico e linguístico determinístico assistido por `Gemma` para construir o **Glossário Ubíquo ancorado em Call Flow**, atendendo rigorosamente a `information layer2.0.txt` (linhas 58–61):
> - *"mapeamento de nomenclatura deve ser feito a fim de nomear cada expressão linguística que ocorre dentro do call flow junto da nomenclatura ubíqua de objetos que existem neste call flow, aqui devem ser identificados nomes de telas, mensagens de texto em todo código fonte, e declaração de nomes de variáveis para que façam parte do glossário ubíquo dessa parte do call flow."*
>
> **Público-alvo na etapa de tradução/consolidação semântica:** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), alimentados apenas pelos candidatos já extraídos, limpos e ranqueados matematicamente.

---

## 1. Extração nos Três Canais Obrigatórios Ancorados no Call Flow

Seja $P = (u_0 \xrightarrow{e_1} u_1 \xrightarrow{e_2} \cdots \xrightarrow{e_k} u_k) \in \mathcal{P}^*$ um fluxo viável ($M(P) > 0$) da Camada 2. Para cada nó $u_i \in U(P)$ (com identidade estrutural na Camada 1), extraem-se evidências lexicais $\ell$ a partir de **três canais formais obrigatórios** $ch(\ell) \in \{\text{SCREEN}, \text{MSG}, \text{VAR}\}$:

1. **Canal 1 — Nomes de Telas e Controles Visuais (`SCREEN`):**
   - Títulos de janelas/formulários C# (`this.Text = "..."`, recursos `.resx`, `ui_event_bindings.label`);
   - Títulos de módulos, janelas, canvases e abas no Oracle Forms (`SET_WINDOW_PROPERTY(..., TITLE, '...')`, rótulos de `TAB_PAGE`, nomes de blocos de negócio);
   - Nomes funcionais no Controle de Acesso (`CA_OBJETO.NOM_OBJETO`, `telas_possivelmente_fora_de_uso.nome_funcional`).

2. **Canal 2 — Mensagens de Texto em Todo o Código-Fonte (`MSG`):**
   - Alertas e diálogos ao operador (`MessageBox.Show(...)`, `GET_ALERTA(...)`, `SHOW_ALERT`, `GET_NOTA`, `MESSAGE('...')`);
   - Exceções de regra de negócio (`throw new BusinessException("...")`, `RAISE_APPLICATION_ERROR(-20xxx, '...')` — ex.: `'Curso não encontrado para a área de programação !!!'` em `PR_RET_ANO_LETIVO`);
   - Validações de interface (`ErrorProvider`, `RequiredAttribute`, `ToolTip`).
   *(Filtros determinísticos excluem strings puramente técnicas: comandos SQL brutos, tags HTML/XML, strings de conexão, formatos de data `"dd/MM/yyyy"` e chaves técnicas sem texto natural).*

3. **Canal 3 — Declarações de Variáveis, Parâmetros e Símbolos de Dados (`VAR`):**
   - Identificadores de variáveis locais, parâmetros de métodos/procedures, propriedades de DTOs, itens `:BLOCO.ITEM`, `:GLOBAL.*` e nomes de tabelas/colunas ($\mathcal{I}_{db}, \mathcal{I}_{col}$) manipulados em $u_i$.

---

## 2. Normalização Morfológica Determinística ($\mathcal{N}_{\text{lex}}$)

Antes do cálculo de relevância, todo identificador técnico do canal `VAR` passa pelo operador determinístico de decomposição morfológica $\mathcal{N}_{\text{lex}}(s)$:

$$
\mathcal{N}_{\text{lex}}(s) = \text{StopFilter}\Big(\text{ExpandAbbrev}\big(\text{SplitCaseAndSnake}(\text{StripHungarian}(s))\big)\Big)
$$

Onde:
1. **`StripHungarian`:** Remove prefixos técnicos de tipo/escopo sem valor de negócio:
   - PL/SQL e Banco: `p_`, `v_`, `n` (`nSeqPessoa` $\to$ `SeqPessoa`), `d` (`dDatAno`), `b` (`bFAMEMA`), `r` (`rAreaProgramacao`), `c` (`cAnoLetivo`), `prc_`, `pr_`, `fun_`, `pkg_`, `vw_`, `seq_`, `flg_`, `cod_`, `nom_`, `des_`, `nro_`, `dat_`, `vlr_`, `qtd_`;
   - C# / WinForms / Web: `_`, `m_`, `btn`, `txt`, `lbl`, `cmb`, `cbo`, `chk`, `dgv`, `grd`, `uc`, `frm`, `dto`, `vm`.
2. **`SplitCaseAndSnake`:** Segmenta `PascalCase`, `camelCase` e `SNAKE_CASE` em sequência ordenada de radicais lexicais (ex.: `p_cod_tipo_vinculo_previdencia` $\mapsto$ `["tipo", "vinculo", "previdencia"]`; `UCAgendaAcessoMn` $\mapsto$ `["agenda", "acesso", "manutencao"]`).
3. **`ExpandAbbrev`:** Aplica dicionário determinístico de siglas recorrentes verificadas no próprio código/mensagens (ex.: `mn` $\mapsto$ `manutenção`, `pesq` $\mapsto$ `pesquisa`, `solic` $\mapsto$ `solicitação`, `intern` $\mapsto$ `internação`, `pront` $\mapsto$ `prontuário`, `atend` $\mapsto$ `atendimento`, `afast` $\mapsto$ `afastamento`).
4. **`StopFilter`:** Remove ruído puramente algorítmico (`i`, `j`, `aux`, `temp`, `ret`, `obj`, `item`, `lista`, `result`, `sender`, `e`, `args`, `sql`, `cmd`, `conn`, `dr`, `dt`).

---

## 3. Fórmula de Saliência Ubíqua por Parte do Call Flow ($S_{\text{ubiq}}$)

Cada expressão normalizada $e$ observada no passo $u_i$ do fluxo $P$ recebe uma identidade lexical ancorada:

$$
ID_{\text{lex}}(e) = \text{"L3\_TERM::"} \parallel H_{256}\big(\text{"LAYER3\_UBIQ\_TERM"} \parallel v_{\text{norm}}(e)\big)
$$

### 3.1. Peso de Autoridade Semântica do Canal ($\omega_{\text{ch}}$)

Expressões vistas diretamente pelo usuário humano na tela ou em mensagens de negócio dominam sobre nomes internos de variáveis:

$$
\omega_{\text{ch}}(ch) =
\begin{cases}
1.00, & ch = \text{SCREEN} \quad (\text{títulos de tela, abas, menus e rótulos visuais}) \\
0.85, & ch = \text{MSG} \quad (\text{mensagens de regra de negócio, alertas e erros de validação}) \\
0.55, & ch = \text{VAR} \quad (\text{variáveis, parâmetros e colunas decompostos})
\end{cases}
$$

### 3.2. Equação de Relevância Contextual no Call Flow e na Subparte $(P, i)$

Para associar cada expressão $e$ à parte exata do Call Flow onde ela atua, combinando frequência ponderada local, posição funcional no fluxo e especificidade inter-fluxos (`IDF` estrutural):

$$
\boxed{
S_{\text{ubiq}}(e, P) =
M(P)^{\eta}
\cdot
\ln\!\left(1 + \sum_{i=0}^{k} \sum_{\substack{\ell \in \text{Lex}(u_i) \\ \mathcal{N}_{\text{lex}}(\ell) = e}} \omega_{\text{ch}}\big(ch(\ell)\big) \cdot \psi_{\text{papel}}(u_i)\right)
\cdot
\ln\!\left(1 + \frac{|\mathcal{P}^*|}{\big|\{ P' \in \mathcal{P}^* \mid e \in \text{Terms}(P') \}\big|}\right)
}
$$

Onde:
- $\eta = 0.25$ suaviza a ponderação pela viabilidade $M(P) > 0$ do fluxo;
- $\psi_{\text{papel}}(u_i) = 1 + 0.5\cdot I\big(W_{db}(u_i) \neq \emptyset \;\lor\; G_{\text{in}}(u_i) \neq \emptyset \;\lor\; i = 0\big)$ dá bônus de `1.5x` aos nós que são a **tela inicial ($i=0$)**, aplicam **regras condicionais ($G$)** ou executam **mutação de negócio ($W_{db}$)**;
- O fator logarítmico `IDF` penaliza palavras genéricas que aparecem em quase todos os fluxos do sistema (`"registro"`, `"código"`, `"data"`, `"usuário"`, `"salvar"`, `"consulta"`) e eleva ao topo os termos específicos daquela parte do negócio (ex.: `"acidente trabalho"`, `"vínculo previdência"`, `"área programação"`, `"conceito avaliação"`, `"solicitação leito NIR"`).

Retêm-se no Glossário Ubíquo do fluxo $P$ as expressões com $S_{\text{ubiq}}(e, P) \geq \tau_{\text{lex}}$ (ou top-$K$ por fluxo, padrão $K = 25$), mantendo o ponteiro exato `step_occurrences = [(P, i, u_i, channel, raw_token)]`.

---

## 4. Enriquecimento Externo Isolado (`dados/glpi_vocabulario_ubiquo`)

Quando houver corpus complementar de linguagem natural dos usuários (ex.: chamados operacionais em `dados/glpi_vocabulario_ubiquo/vocabulario_ubiquo.md`), o cruzamento por co-ocorrência de nome de tela/módulo apenas adiciona **sinônimos coloquiais do usuário** (`user_synonyms`, ex.: `"kamban aba interconsulta"`, `"evoluir a óbito"`, `"cartão banco de sangue"`), marcados obrigatoriamente com:

$$
\texttt{is\_code\_proven\_business\_rule} = \texttt{false}, \qquad \texttt{source\_origin} = \texttt{"EXTERNAL\_GLPI\_CORPUS"}
$$

impedindo que relatos de suporte sejam confundidos com regras implementadas no código-fonte.

---

## 5. Normas Obrigatórias de Funcionamento (`NL01` a `NL06`)

1. **`NL01` (Ancoragem Obrigatória em Identidade L1/L2):** Nenhum termo entra no glossário sem apontar para pelo menos um par $(P, u_i)$ onde $u_i \in \mathcal{I}_{code} \cup \mathcal{I}_{proc}$ e $P \in \mathcal{P}^*$.
2. **`NL02` (Cobertura Tripla Verificável):** Todo Call Flow $P$ que possua interface gráfica e validações deve auditar separadamente a contagem extraída de `screen_names`, `source_messages` e `variable_declarations`.
3. **`NL03` (Preservação do Par Literal $\leftrightarrow$ Ubíquo):** O glossário nunca apaga o símbolo original do código (`nSeqAreaProgramacao`, `SAFA0001`, `MSG_-20918`); ele pareia o símbolo técnico exato à expressão ubíqua correspondente (`"Área de Programação Acadêmica"`).
4. **`NL04` (Alimentação Direta para Resolução de Telas e Domínios):** Os nomes de telas extraídos no Canal `SCREEN` alimentam diretamente o vinculador de `formula_mapeamento_l3_setores.md` e a rotulagem de `formula_mapeamento_dominio.md`.
5. **`NL05` (Imunidade contra Textos de Boilerplate):** Mensagens e variáveis oriundas de unidades com $auto(u) = 1$ (`WEBUTIL.*`, `InitializeComponent`) têm peso multiplicado por `0`.
6. **`NL06` (Síntese `Gemma` Estritamente Factual):** O modelo `Gemma` recebe o pacote JSON já filtrado e ranqueado por $S_{\text{ubiq}}$ de um fluxo/domínio por vez e consolida apenas a definição em linguagem natural de cada termo, sem inventar objetos ausentes.

---

## 6. Prompt `Gemma` e Schema JSON de Saída (`L3_UBIQUITOUS_GLOSSARY`)

### 6.1. Prompt Operacional para Consolidação Semântica (`Gemma`)

```markdown
Você é um Especialista em Linguagem Ubíqua (DDD) e Engenharia Reversa Factual.
Você receberá um JSON contendo os nomes de telas (`SCREEN`), mensagens literais do código (`MSG`) e variáveis decompostas (`VAR`) já ranqueados matematicamente para um Call Flow específico (`flow_id`).

Sua tarefa é retornar EXCLUSIVAMENTE um JSON válido preenchendo para cada entrada:
1. `ubiquitous_expression`: Nome natural claro em português usado pelo negócio.
2. `contextual_meaning_in_flow`: Explicação curta (1 frase) do papel desse conceito nesta parte do Call Flow, baseando-se nas mensagens e telas associadas.

REGRAS ESTRITAS:
- Proibido inventar termos, telas ou regras que não constem nas evidências `raw_evidences` fornecidas.
- Mantenha itens marcados com `is_code_proven_business_rule: false` estritamente separados como vocabulário complementar de usuário.
```

### 6.2. Schema JSON Gerado

```json
{
  "layer": 3,
  "mapping_kind": "L3_CALLFLOW_UBIQUITOUS_NOMENCLATURE",
  "flow_id": "FLOW_AVAL_004",
  "screen_identities_in_flow": [
    {
      "code_id": "CODE_4GL::...",
      "technical_screen_id": "AVAL0012",
      "screen_titles": ["Geração de Conceitos por Avaliação"],
      "ca_object_name": "CONCEITOS DA AVALIAÇÃO"
    }
  ],
  "ubiquitous_glossary": [
    {
      "term_id": "L3_TERM::8b12...",
      "normalized_stem": "item avaliacao equivalente",
      "ubiquitous_expression": "Item de Avaliação Equivalente",
      "contextual_meaning_in_flow": "Critério de avaliação anterior cujo conceito insuficiente ('I') condiciona o reaproveitamento na geração do novo conceito do estudante.",
      "salience_score": 4.82,
      "is_code_proven_business_rule": true,
      "flow_step_evidences": [
        {
          "step_index": 2,
          "unit_id": "DB_PROC::c72a...",
          "channel": "VAR",
          "raw_token": "R1.SEQ_ITEM_AVALIACAO_EQUIVALENTE"
        }
      ]
    },
    {
      "term_id": "L3_TERM::f104...",
      "normalized_stem": "curso area programacao",
      "ubiquitous_expression": "Vínculo Curso–Área de Programação",
      "contextual_meaning_in_flow": "Configuração anual obrigatória que associa a área de programação ao curso do estudante; sua ausência bloqueia o fluxo.",
      "salience_score": 5.41,
      "is_code_proven_business_rule": true,
      "flow_step_evidences": [
        {
          "step_index": 3,
          "unit_id": "DB_PROC::...",
          "channel": "MSG",
          "raw_token": "Curso não encontrado para a área de programação !!!"
        }
      ]
    }
  ]
}
```
