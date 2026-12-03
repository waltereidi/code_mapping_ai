# Especificação e Fórmula Matemática de Mapeamento de Infraestrutura e Regras de Negócio $\leftrightarrow$ Call Flows (`Camada 3 — Tech Stack`)

> **Escopo:** Modelo algébrico determinístico para mapear **quais partes da regra de negócio envolvem quais Call Flows** e ancorá-las tanto na **infraestrutura técnica de execução** quanto na **infraestrutura física/organizacional hospitalar (`dados/infraestrutura`)**, cumprindo rigorosamente `information layer2.0.txt` (linha 67):
> - *"mapeamento de infraestrutura deve ser capaz de identificar quais partes da regra de negócio envolvem quais callflows"*
> - Integração nativa com `dados/infraestrutura` (`INFRA_ESTRUTURA.INFRA_ESTRUTURA`), `dados/historico_utilizacao` e `formula_mapeamento_dominio.md`.
>
> **Público-alvo na síntese semântica de regras:** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), **zero cálculo algébrico no LLM**.

---

## 1. Decomposição Canônica de Partes da Regra de Negócio ($\mathcal{R}$)

Na Camada 2, regras de negócio aparecem dispersas como guardas $G(e_i)$, bloqueios $block(e_i)$, portões $S_{gate}(u_i)$ e mutações condicionais $W_{db}(u_i)$ em múltiplos fluxos. Na Camada 3, extraem-se **Átomos Canônicos de Regra de Negócio** $r \in \mathcal{R}$ normalizando predicados equivalentes sob as identidades da Camada 1 ($\mathcal{I}_{db}, \mathcal{I}_{col}$):

$$
\boxed{
ID_{\text{rule}}(r) = \text{"L3\_RULE::"} \parallel H_{256}\Big(\text{"LAYER3\_BIZ\_RULE"} \parallel \text{ClasseRegra}(r) \parallel \text{AlvosL1Ordenados}(r) \parallel \text{ASTCanônica}(r)\Big)
}
$$

Cada parte da regra de negócio $r \in \mathcal{R}$ pertence a uma de quatro classes formais:
1. **`RULE_VALIDATION_BLOCK`:** Condição que aborta/impede a operação ($block(e) = 1$, ex.: `ON-CHECK-DELETE-MASTER`, `RAISE FORM_TRIGGER_FAILURE`, `RAISE_APPLICATION_ERROR`, `throw BusinessException`);
2. **`RULE_BRANCH_DECISION`:** Condição de roteamento funcional ($block(e) = 0$) que seleciona qual cálculo ou caminho de negócio executar (ex.: `IF V_DES_CONCEITO = 'I'`, `IF FLG_LEITO = 'S'`);
3. **`RULE_STATE_PRECONDITION` (`S_GATE` / `PARAM`):** Exigência de estado prévio persistido ou parâmetro institucional (`ExisteRegistro(T)`, `FUN_PARAMETRO('TRANCADO')`, permissão `FLG_SOMENTE_PESQUISA = 'N'`);
4. **`RULE_INVARIANT_MUTATION`:** Transformação persistente de estado sobre $(\mathcal{I}_{db}, \mathcal{I}_{col})$ (`INSERT`, `UPDATE`, `DELETE`, `MERGE`).

---

## 2. Matriz e Fórmula de Acoplamento Regra de Negócio $\leftrightarrow$ Call Flows

### 2.1. Intensidade de Envolvimento de uma Regra $r$ em um Call Flow $P$

Para cada regra atômica $r \in \mathcal{R}$ e cada Call Flow viável $P \in \mathcal{P}^*$, mede-se o peso estrutural $\Omega(r, P)$ com que $r$ governa $P$:

$$
\boxed{
\Omega(r, P) = M(P) \cdot \sum_{\substack{i \in \{0, \dots, k\} \\ r \in \text{Rules}(P, i)}} \kappa_{\text{classe}}(r) \cdot \Big(1 + \delta_{\text{mut}}(r, P, i)\Big)
}
$$

Onde:
- $\kappa_{\text{classe}}(r) = 1.00$ para `RULE_VALIDATION_BLOCK` e `RULE_INVARIANT_MUTATION`, `0.80` para `RULE_STATE_PRECONDITION` e `0.65` para `RULE_BRANCH_DECISION`;
- $\delta_{\text{mut}}(r, P, i) = I\big(\exists j \geq i \text{ em } P \text{ tal que } W_{db}(u_j) \neq \emptyset\big)$ vale `1` quando a regra protege ou efetiva uma gravação real no banco de dados (dobrando seu peso frente a regras puramente visuais).

### 2.2. Grafo Bipartido e Classificação Topológica da Regra no Sistema

Seja $\mathcal{P}^*(r) = \{ P \in \mathcal{P}^* \mid \Omega(r, P) > 0 \}$ o conjunto exato de Call Flows envolvidos pela parte da regra de negócio $r$, e $\mathcal{A}(r) = \bigcup_{P \in \mathcal{P}^*(r)} \mathcal{A}(P)$ as aplicações que a exercem. Calcula-se o **Índice de Transversalidade de Regra** $H_{\text{cf}}(r)$ (entropia normalizada de Shannon sobre os fluxos):

$$
p(P \mid r) = \frac{\Omega(r, P)}{\sum_{P' \in \mathcal{P}^*(r)} \Omega(r, P') + \varepsilon}, \qquad
H_{\text{cf}}(r) =
\begin{cases}
0, & \text{se } |\mathcal{P}^*(r)| \leq 1 \\[6pt]
-\dfrac{1}{\ln |\mathcal{P}^*(r)|} \sum_{P \in \mathcal{P}^*(r)} p(P \mid r)\ln p(P \mid r), & \text{se } |\mathcal{P}^*(r)| \geq 2
\end{cases}
$$

Isso classifica deterministicamente cada parte da regra de negócio quanto à sua distribuição arquitetural na infraestrutura:
- **`LOCAL_FLOW_RULE`** ($|\mathcal{P}^*(r)| = 1$): regra exclusiva de um único Call Flow;
- **`SHARED_INTRA_APP_RULE`** ($|\mathcal{P}^*(r)| \geq 2 \;\land\; |\mathcal{A}(r)| = 1$): regra reutilizada por múltiplos fluxos da mesma aplicação (via método compartilhado ou duplicada em múltiplas telas!);
- **`CENTRALIZED_DB_INFRA_RULE`** ($|\mathcal{P}^*(r)| \geq 2 \;\land\; origin(r) \in \mathcal{I}_{proc} \cup E_{FK}$): regra centralizada na infraestrutura de banco (`Procedure` / `FK`), garantindo consistência entre múltiplas aplicações;
- **`DIVERGENT_DUPLICATED_RULE`** ($|\mathcal{A}(r)| \geq 2 \;\land\; origin(r) \subseteq \mathcal{I}_{code}$): **mesma regra de negócio reimplementada em códigos de aplicações diferentes** (ex.: validação C# duplicando validação Oracle Forms — alerta crítico de governança!).

---

## 3. Ancoragem na Infraestrutura Física (`dados/infraestrutura`) e Técnica

### 3.1. Árvore Hierárquica de Infraestrutura Física ($\mathcal{T}_{\text{infra}}$)

A partir de `dados/infraestrutura` (`INFRA_ESTRUTURA.INFRA_ESTRUTURA` com `DAT_HORA_FIM IS NULL`), constrói-se a floresta enraizada $\mathcal{T}_{\text{infra}} = (V_{\text{infra}}, E_{\text{comp}})$:

$$
ID_{\text{infra}}(n) = \text{"INFRA\_LOC::"} \parallel H_{256}\Big(\text{"LAYER3\_PHYS\_INFRA"} \parallel \text{SEQ\_INFRA\_ESTRUTURA}(n)\Big)
$$

Cada nó físico $n \in V_{\text{infra}}$ (ex.: `FAMEMA -> ADMINISTRAÇÃO -> NTI`, `ALA A -> A 01 HCI`, `EXTERNO DOMICILIAR -> INTERNAÇÃO DOMICILIAR`) possui:
- Caminho hierárquico $\text{Path}(n) = (n_{\text{raiz}}, \dots, n)$ via `SEQ_INFRA_ESTRUTURA_COMPOR`;
- Vetor tipado de papéis físicos hospitalares $\vec{\phi}_{\text{hosp}}(n) = \big(\text{FLG\_SETOR}(n),\, \text{FLG\_ALA}(n),\, \text{FLG\_ENFERMARIA}(n),\, \text{FLG\_LEITO}(n)\big) \in \{0, 1\}^4$.

### 3.2. Função de Vinculação Infraestrutura Física $\leftrightarrow$ Regras e Call Flows ($B_{\text{infra}}$)

Um nó ou classe de infraestrutura $n \in V_{\text{infra}}$ vincula-se ao par $(r, P)$ por três evidências determinísticas ordenadas por precisão:

$$
\boxed{
B_{\text{infra}}(n, r, P) =
\omega_{\text{dir}} \cdot I_{\text{dir}}(n, r, P)
\;+\;
\omega_{\text{flg}} \cdot I_{\text{flg}}(n, r, P)
\;+\;
\omega_{\text{setor}} \cdot I_{\text{setor}}(n, P)
}
$$

Onde:
1. **Vínculo Estrutural/Literal Direto ($I_{\text{dir}}$, $\omega_{\text{dir}} = 1.00$):** A regra $r$ ou o fluxo $P$ manipula `INFRA_ESTRUTURA.INFRA_ESTRUTURA` (ou tabelas com FK para `SEQ_INFRA_ESTRUTURA`, como `CA_CLIENTE_AGENDA`, `MOVIMENTACAO_INTERNACAO`, `LEITO_HISTORICO`, `MAPA_CIRURGICO`) filtrando códigos/raízes específicas (ex.: `FAMEMA` vs. `FAMAR` vs. `HCI`);
2. **Vínculo por Papel Hospitalar de Infraestrutura ($I_{\text{flg}}$, $\omega_{\text{flg}} = 0.85$):** A regra $r$ testa flags estruturais (`FLG_LEITO = 'S'`, `FLG_ENFERMARIA = 'S'`, `FLG_ALA = 'S'`, `FLG_SETOR = 'S'`) ou opera exclusivamente sobre entidades daquele tipo físico (ex.: `NIR_SOLICITACAO_LEITO` e `CENSO` acoplam-se ao subconjunto $\{n \in V_{\text{infra}} \mid \text{FLG\_LEITO}(n) = 1 \lor \text{FLG\_ENFERMARIA}(n) = 1\}$);
3. **Vínculo Organizacional Induzido por Setor ($I_{\text{setor}}$, $\omega_{\text{setor}} = 0.70$):** Herança a partir dos setores que executam os Call Flows de $P$ em `formula_mapeamento_l3_setores.md` alinhados ao nó físico correspondente em $\mathcal{T}_{\text{infra}}$.

### 3.3. Vitalidade Operacional da Regra na Infraestrutura de Banco (`historico_utilizacao`)

Quando `dados/historico_utilizacao` (`EXECUCOES`, `LEITURAS_LOGICAS`, `ESCRITAS_FISICAS`, `ALTERACOES`) está presente, cada regra $r$ e fluxo $P$ recebe o indicador empírico de atividade real em produção:

$$
\text{Vitalidade}(r) = \max_{t \in \text{TabelasAlvo}(r)} \ln\big(1 + \text{Execucoes}(t) + \text{Alteracoes}(t)\big)
$$

Sinalizando regras potencialmente inativas/legadas quando $\text{Vitalidade}(r) \leq \theta_{\text{inativo}}$ **e** todos os schemas de $\text{TabelasAlvo}(r)$ pertencem à coleta ativa (`confianca == ALTA`, evitando falso positivo para schemas externos como `BENNER.*` ou `RUBI.*`).

---

## 4. Normas Obrigatórias de Funcionamento (`NI01` a `NI05`)

1. **`NI01` (Rastreabilidade Bidirecional Regra $\leftrightarrow$ Call Flow):** O artefato de saída deve permitir consultar tanto `Dado uma Regra de Negócio r -> Quais Call Flows P e Aplicações ela envolve?` quanto `Dado um Call Flow P -> Quais Regras de Negócio r (próprias e compartilhadas) o compõem?`.
2. **`NI02` (Detecção de Duplicação de Regra Entre Aplicações):** Sempre que a mesma expressão lógica sobre a mesma tabela/coluna (`ID_col`) aparecer em códigos de duas aplicações distintas (`DIVERGENT_DUPLICATED_RULE`), ela deve ser destacada explicitamente para refatoração/governança.
3. **`NI03` (Respeito à Vigência da Infraestrutura Física):** Apenas nós com `DAT_HORA_FIM IS NULL` em `INFRA_ESTRUTURA` participam do mapa ativo, preservando a hierarquia `CAMINHO_COMPLETO` sem ciclos (`CONNECT BY NOCYCLE`).
4. **`NI04` (Proteção contra Falso Inativo em Schemas Externos):** Se uma regra opera sobre tabelas `DB_REL_EXT` fora do banco monitorado (ex.: `BENNER`, `SENIOR_FAMAR`, `RUBI`), seu status de atividade deve ser `"CONCLUSIVENESS_EXTERNAL_SCHEMA"` e nunca `"INACTIVE"`.
5. **`NI05` (Síntese `Gemma` Factual):** O modelo `Gemma` traduz a `ASTCanônica(r)` e a lista de `involved_callflows` em enunciado claro de regra de negócio sem alterar os vínculos calculados.

---

## 5. Schema JSON de Saída (`L3_INFRASTRUCTURE_AND_BUSINESS_RULES`)

```json
{
  "layer": 3,
  "mapping_kind": "L3_INFRASTRUCTURE_BUSINESS_RULE_TO_CALLFLOW",
  "business_rules_matrix": [
    {
      "rule_id": "L3_RULE::4e91...",
      "rule_class": "RULE_VALIDATION_BLOCK",
      "governance_topology": "CENTRALIZED_DB_INFRA_RULE",
      "canonical_predicate": "NOT (nQtde == 0) ON PROGRAMACAO.AREA_PROGRAMACAO_CURSO",
      "ubiquitous_statement": "Bloqueia a determinação do ano letivo do estudante caso a área de programação não possua curso vinculado no ano informado.",
      "target_l1_tables": ["DB_REL::...", "DB_REL::..."],
      "target_l1_columns": ["DB_REL::...::COL::SEQ_AREA_PROGRAMACAO", "DB_REL::...::COL::DAT_ANO"],
      "involved_callflows": [
        {
          "flow_id": "FLOW_PROG_002",
          "application": "PROGRAMACAO_FORMS",
          "involvement_weight": 1.64,
          "step_indices": [3]
        },
        {
          "flow_id": "FLOW_SIGA_011",
          "application": "SIGAWEB_NET",
          "involvement_weight": 1.42,
          "step_indices": [2]
        }
      ],
      "technical_infrastructure_hosts": ["DB_PROC::...", "APP_SYS::..."],
      "physical_infrastructure_bindings": [
        {
          "infra_id": "INFRA_LOC::...",
          "root": "FAMEMA",
          "full_path": "FAMEMA -> ENSINO",
          "binding_kind": "SECTOR_INDUCED",
          "binding_score": 0.70
        }
      ],
      "production_vitality": {
        "status": "ACTIVE_HIGH",
        "log_score": 16.49
      }
    }
  ]
}
```
