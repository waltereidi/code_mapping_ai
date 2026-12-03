# Especificação e Fórmula Matemática de Mapeamento de Setores por Call Flow (`Camada 3 — dados/acesso_por_tela`)

> **Escopo:** Modelo algébrico determinístico para identificar **quais partes de Call Flow são utilizadas por cada setor organizacional** a partir da pasta `dados/acesso_por_tela` (`input/acesso_por_tela`), cumprindo rigorosamente `information layer2.0.txt` (linha 68):
> - *"mapeamento de setores deve ser capaz de identificar quais partes de call flow são utilizados por cada setor devem ser feitos pela pasta `dados/acesso_por_tela`."*
> - Resolve o vínculo não-trivial entre o nome administrativo da tela em `CA_OBJETO` (`TELA_OBJETO`) e os *entrypoints* de código da Camada 1/2 ($\mathcal{I}_{code}$), propagando o uso setorial até as **subpartes específicas dos Call Flows** (consulta vs. gravação) e conectando-se aos Domínios (`formula_mapeamento_dominio.md`) e à Infraestrutura Física (`formula_mapeamento_l3_infraestrutura.md`).
>
> **Público-alvo na síntese executiva pós-cálculo:** Modelos locais da família `Gemma` (`temperature: 0.0`, `top_p: 0.1`, `format: json`), **zero cálculo matemático no LLM**.

---

## 1. Espaço de Entrada (`dados/acesso_por_tela`) e Identidades Setoriais

A consulta em `dados/acesso_por_tela/sql.txt` agrega o log real de acessos (`CA.CA_OBJETO_ACESSO` cruzado com `CA.CA_CLIENTE`, `PESSOA.PROFISSIONAL`, `PESSOA.ESTRUTURA_ORGANIZACIONAL`, `CA.CA_APLICACAO` e `CA.CA_OBJETO`), fornecendo tuplas:

$$
a_{\text{log}} = \big(\, s_{\text{org}},\; a_{\text{CA}},\; o_{\text{CA}},\; N_{\text{acessos}},\; t_{\text{ult}} \,\big)
$$

correspondentes a `(SETOR, APLICACAO, TELA_OBJETO, QTD_ACESSOS, ULTIMO_ACESSO)`.

Para cada setor organizacional distinto $s_{\text{org}}$, gera-se sua identidade canônica na Camada 3:

$$
\boxed{
ID_{\text{setor}}(s_{\text{org}}) = \text{"ORG\_SEC::"} \parallel H_{256}\Big(\text{"LAYER3\_ORG\_SECTOR"} \parallel v_{\text{norm}}(s_{\text{org}})\Big)
}
$$

---

## 2. Operador de Resolução Tela Administrativa $\longrightarrow$ Entrypoints de Código ($\Psi_{\text{tela}}$)

No arquivo `telas_efetivamente_utilizada_por_setor.md`, a coluna `TELA_OBJETO` contém o nome funcional descritivo (`CA_OBJETO.NOM_OBJETO`, ex.: `"MANUTENÇÃO"`, `"CONTROLE DO DRH"`, `"ANOTAÇÃO LAUDO"`), que pode se repetir em aplicações distintas (ex.: `"CADASTROS BÁSICOS"` em `AFASTAMENTO` vs. outra aplicação). Portanto, a chave de resolução é obrigatoriamente o **par composto** $(a_{\text{CA}}, o_{\text{CA}})$.

Seja $\mathcal{E}_{\text{UI}} \subseteq \mathcal{I}_{code}$ o conjunto de unidades de entrada de interface identificadas nas Camadas 1 e 2 (`Form`, `UserControl`, `Controller`, ou módulo Oracle Forms `WHEN-NEW-FORM-INSTANCE`), enriquecido pelos títulos extraídos em `formula_mapeamento_l3_nomenclatura_ubiqua.md`. Define-se o escore de correspondência $\sigma\big((a_{\text{CA}}, o_{\text{CA}}), u_0\big) \in [0, 1]$ em cascata determinística de 3 níveis:

$$
\boxed{
\sigma\big((a_{\text{CA}}, o_{\text{CA}}),\, u_0\big) =
\begin{cases}
1.00, & \text{se } \text{CodObjetoCA}(a_{\text{CA}}, o_{\text{CA}}) = \text{ModuloOuClasse}(u_0) \quad (\text{vínculo exato por } \texttt{COD\_OBJETO}) \\[6pt]
0.90, & \text{se } App(u_0) \sim a_{\text{CA}} \;\land\; v_{\text{norm}}(\text{TituloTela}(u_0)) = v_{\text{norm}}(o_{\text{CA}}) \quad (\text{casamento exato App + Título}) \\[6pt]
\text{Jacc}_{\text{tok}}\big(\mathcal{N}_{\text{lex}}(o_{\text{CA}}),\, \mathcal{N}_{\text{lex}}(\text{TituloTela}(u_0))\big), & \text{se } App(u_0) \sim a_{\text{CA}} \quad (\text{similaridade lexical intra-aplicação}) \\[6pt]
0, & \text{caso contrário}
\end{cases}
}
$$

O conjunto resolvido de *entrypoints* da tela $(a_{\text{CA}}, o_{\text{CA}})$ é:

$$
\Psi_{\text{tela}}(a_{\text{CA}}, o_{\text{CA}}) = \big\{\, u_0 \in \mathcal{E}_{\text{UI}} \;\big|\; \sigma\big((a_{\text{CA}}, o_{\text{CA}}), u_0\big) \geq \tau_{\text{match}} \,\big\} \qquad (\tau_{\text{match}} = 0.75)
$$

*(Se $\Psi_{\text{tela}}(a_{\text{CA}}, o_{\text{CA}}) = \emptyset$, registra-se a tela em `unmapped_ca_screens` — por exemplo, relatórios `.rdf` ou executáveis externos fora da pasta `mapping/` — jamais inventando vínculo falso!)*

---

## 3. Fórmula Principal: Propagação Setor $\longrightarrow$ Partes do Call Flow

### 3.1. Peso Empírico de Utilização com Decaimento Temporal ($w_{\text{uso}}$)

Como o histórico de `CA_OBJETO_ACESSO` acumula registros desde 2006 até o presente (ex.: telas com último acesso em `2006` vs. telas acessadas diariamente), define-se a força de utilização da tela $(a_{\text{CA}}, o_{\text{CA}})$ pelo setor $s$ relativa à data de referência da coleta $T_{\text{ref}} = \max_{(s', a', o')} t_{\text{ult}}(s', a', o')$:

$$
\boxed{
w_{\text{uso}}(s, a_{\text{CA}}, o_{\text{CA}}) = \ln\big(1 + N_{\text{acessos}}(s, a_{\text{CA}}, o_{\text{CA}})\big) \cdot \exp\!\Big(-\lambda_{\text{rec}} \cdot \Delta_{\text{anos}}\big(T_{\text{ref}},\, t_{\text{ult}}(s, a_{\text{CA}}, o_{\text{CA}})\big)\Big)
}
$$

Onde $\Delta_{\text{anos}}(T_{\text{ref}}, t_{\text{ult}}) = \frac{T_{\text{ref}} - t_{\text{ult}}}{365.25 \text{ dias}}$ e $\lambda_{\text{rec}} = \frac{\ln 2}{3.0} \approx 0.231$ (meia-vida de `3 anos`: acessos recentes preservam peso $\approx 1.0$, enquanto acessos parados há 12 anos decaem a $2^{-4} = 0.0625$, sendo classificados separadamente como `HISTORICAL_LEGACY_USAGE`).

### 3.2. Identificação das Partes Específicas do Call Flow Utilizadas pelo Setor

Uma única tela $u_0$ costuma disparar **múltiplos Call Flows ou sub-ramos distintos** na Camada 2 (por exemplo: o subfluxo de *Pesquisa/Consulta*, o subfluxo de *Inclusão/Alteração*, o subfluxo de *Exclusão* e o subfluxo de *Despacho `CALL_FORM` para uma tela secundária*).

Para cada Call Flow viável $P = (u_0 \to u_1 \to \cdots \to u_k) \in \mathcal{P}^*$ iniciado em $u_0 \in \Psi_{\text{tela}}(a_{\text{CA}}, o_{\text{CA}})$, e para cada **subparte / unidade interna** $u_i \in U(P)$, a afinidade de utilização pelo setor $s$ é dada por:

$$
\boxed{
U_{\text{setor}}(s, P, u_i) =
\max_{(a_{\text{CA}}, o_{\text{CA}}) :\, u_0 \in \Psi_{\text{tela}}}
\Big[
w_{\text{uso}}(s, a_{\text{CA}}, o_{\text{CA}})
\cdot
\sigma\big((a_{\text{CA}}, o_{\text{CA}}), u_0\big)
\cdot
\pi_{\text{perm}}(s, a_{\text{CA}}, o_{\text{CA}}, P, u_i)
\cdot
M(P)^{\eta}
\Big]
}
$$

Onde o **Filtro de Permissão de Subparte ($\pi_{\text{perm}} \in \{0, 0.5, 1\}$)** distingue exatamente quais partes do Call Flow o setor pode efetivamente alcançar:
1. Se o perfil do setor em `CA` para $(a_{\text{CA}}, o_{\text{CA}})$ possui `FLG_SOMENTE_PESQUISA = 'S'` (modo `QUERY_ONLY`), então:
   - Subpartes de leitura/consulta ($W_{db}(P_{\leq i}) = \emptyset$) recebem $\pi_{\text{perm}} = 1.0$;
   - Subpartes de mutação/gravação ($W_{db}(u_i) \neq \emptyset$) recebem **$\pi_{\text{perm}} = 0.0$** (bloqueadas pela guarda institucional $A_{\text{CA}}(u_i)$ da Camada 2!).
2. Se o fluxo $P$ salta via `CALL_FORM` / `ShowDialog` de $u_0$ (tela A) para uma tela secundária $u_j$ (tela B):
   - A subparte em $u_j$ só recebe $\pi_{\text{perm}} = 1.0$ para o setor $s$ se $s$ **também apresenta acesso registrado (ou permissão ativa)** à tela B em `dados/acesso_por_tela`; caso contrário, a execução do setor $s$ trunca-se na fronteira antes de $u_j$!
3. Quando os flags individuais de `FLG_SOMENTE_PESQUISA` não constam na agregação resumida de `acesso_por_tela`, assume-se $\pi_{\text{perm}} = 1.0$ para consulta e $\pi_{\text{perm}} = 0.85$ para escrita nas telas de manutenção onde $N_{\text{acessos}} > 0$.

---

## 4. Agregação Setor $\times$ Domínio e Ponte com Infraestrutura Física

### 4.1. Participação do Setor nos Domínios de Negócio ($D_c^{\text{final}}$)

Combinando $U_{\text{setor}}$ com os domínios delimitados em `formula_mapeamento_dominio.md`, obtém-se a matriz de governança operacional **Setor $\times$ Domínio**:

$$
\boxed{
M_{\text{Setor}\times\text{Dom}}(s, D_c) = \sum_{\substack{P \in \mathcal{P}^*(D_c)}} \max_{u_i \in U(P) \cap D_c^{\text{final}}} U_{\text{setor}}(s, P, u_i)
}
$$

E a **Fração de Dedicação Setorial** $\widehat{p}(D_c \mid s) = \frac{M_{\text{Setor}\times\text{Dom}}(s, D_c)}{\sum_{D_m} M_{\text{Setor}\times\text{Dom}}(s, D_m) + \varepsilon}$, identificando quais domínios compõem a rotina nuclear de cada setor (ex.: `ADMINISTRAÇÃO DE PESSOAL` $\to$ `Afastamentos`, `Protocolo/Documentos`, `DRH`).

### 4.2. Ponte Setor Organizacional $\leftrightarrow$ Infraestrutura Física (`dados/infraestrutura`)

Como `SETOR` em `acesso_por_tela` provém de `PESSOA.ESTRUTURA_ORGANIZACIONAL` e os locais físicos em `dados/infraestrutura` provêm de `INFRA_ESTRUTURA.INFRA_ESTRUTURA`, o alinhamento determinístico $\Lambda_{\text{org}\leftrightarrow\text{infra}}(s_{\text{org}}, n_{\text{infra}})$ combina igualdade/inclusão lexical normalizada (`SETOR_OU_LOCAL` vs. `SETOR`, ex.: `DIVISÃO DE RECURSOS HUMANOS` / `AFASTAMENTOS DRH` $\leftrightarrow$ `ADMINISTRAÇÃO DE PESSOAL`) e vínculo de lotação nas tabelas `PESSOA`/`CA_CLIENTE`, fechando o ciclo completo **Local Físico $\leftrightarrow$ Setor $\leftrightarrow$ Tela $\leftrightarrow$ Subparte de Call Flow $\leftrightarrow$ Regra de Negócio $\leftrightarrow$ Tabela/Domínio**.

---

## 5. Normas Obrigatórias de Funcionamento (`NS01` a `NS06`)

1. **`NS01` (Resolução Obrigatória pelo Par `(APLICACAO, TELA_OBJETO)`):** É proibido casar `TELA_OBJETO` isoladamente pelo nome sem filtrar pela `APLICACAO`, pois nomes genéricos como `"MANUTENÇÃO"`, `"ESTATÍSTICAS"` e `"CADASTROS BÁSICOS"` existem em dezenas de módulos distintos.
2. **`NS02` (Granularidade de Subparte do Call Flow):** O mapeamento não deve parar no nível macro da tela; ele deve listar explicitamente quais fluxos $P$ e quais passos/subpartes $u_i$ (consulta, validação, gravação, relatório, sub-tela chamada) são acionados pelo setor, cortando sub-telas para as quais o setor não tem acesso registrado.
3. **`NS03` (Separação Uso Ativo vs. Uso Histórico Legado):** Acessos com $\Delta_{\text{anos}} > 5$ anos em relação a $T_{\text{ref}}$ (ex.: registros encerrados em 2006–2011) devem ser preservados com `"usage_lifecycle": "HISTORICAL_DORMANT"`, distinguindo-os dos fluxos atualmente operados pelo setor (`"ACTIVE_CURRENT"`).
4. **`NS04` (Transparência sobre Telas Não Resolvidas no Código):** Todo par `(APLICACAO, TELA_OBJETO)` presente em `acesso_por_tela` cujo código-fonte não esteja na pasta `mapping/` deve ser contabilizado em `unmapped_ca_screens` com seu volume de acessos, servindo de auditoria de cobertura do repositório.
5. **`NS05` (Detecção de Fluxos Órfãos de Usuário):** Call Flows viáveis ($M(P) > 0$) no código cuja tela inicial $u_0$ possua `0` acessos em todos os setores de `acesso_por_tela` recebem a flag `"zero_sector_access_in_ca": true` (candidatos a código morto/funcionalidade desativada).
6. **`NS06` (Síntese `Gemma` Pós-Cálculo):** O script gera integralmente os tensores $U_{\text{setor}}$ e $M_{\text{Setor}\times\text{Dom}}$; o modelo `Gemma` apenas descreve em linguagem natural o perfil operacional de cada setor usando o Glossário Ubíquo.

---

## 6. Schema JSON de Saída (`L3_SECTOR_CALLFLOW_USAGE`)

```json
{
  "layer": 3,
  "mapping_kind": "L3_SECTOR_TO_CALLFLOW_MAPPING",
  "reference_max_timestamp": "2018-10-04T14:05:57Z",
  "sectors": [
    {
      "sector_id": "ORG_SEC::31e8...",
      "sector_name": "ADMINISTRAÇÃO DE PESSOAL",
      "operational_summary": "preenchido_pelo_gemma",
      "matched_physical_infra_nodes": ["INFRA_LOC::..."],
      "domain_dedication": [
        { "domain_id": "DOM_003", "score": 41.2, "share": 0.54 },
        { "domain_id": "DOM_007", "score": 24.8, "share": 0.32 }
      ],
      "utilized_callflow_parts": [
        {
          "ca_application": "CONTROLE DOCUMENTO",
          "ca_screen_object": "PROTOCOLO DRH",
          "raw_access_count": 7513,
          "last_access": "2018-07-23T14:33:37Z",
          "usage_lifecycle": "ACTIVE_CURRENT",
          "resolved_entrypoint_id": "CODE_4GL::...",
          "resolution_confidence": 0.90,
          "flow_id": "FLOW_DOC_002",
          "reached_subparts": [
            { "step_index": 0, "unit_id": "CODE_4GL::...", "subpart_role": "ENTRYPOINT_QUERY", "sector_affinity": 8.87 },
            { "step_index": 2, "unit_id": "CODE_4GL::...", "subpart_role": "DML_MUTATION", "sector_affinity": 7.54 }
          ],
          "pruned_subparts_no_sector_access": []
        },
        {
          "ca_application": "AFASTAMENTO",
          "ca_screen_object": "MANUTENÇÃO",
          "raw_access_count": 1386,
          "last_access": "2010-07-28T15:26:38Z",
          "usage_lifecycle": "HISTORICAL_DORMANT",
          "resolved_entrypoint_id": "CODE_4GL::...",
          "resolution_confidence": 0.90,
          "flow_id": "FLOW_SAFA_001",
          "reached_subparts": [
            { "step_index": 0, "unit_id": "CODE_4GL::...", "subpart_role": "ENTRYPOINT_QUERY", "sector_affinity": 1.09 }
          ],
          "pruned_subparts_no_sector_access": ["CODE_4GL::..."]
        }
      ]
    }
  ],
  "unmapped_ca_screens": [],
  "zero_sector_access_flows": ["FLOW_ICOM_006"]
}
```
