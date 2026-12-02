# Especificação e Fórmula Matemática de Identificação de Domínios e Interligações Multi-Aplicação (`Camada 3` sobre `Camadas 1 e 2`)

> **Escopo:** Modelo algébrico determinístico e normas operacionais para delimitar **Domínios de Negócio** e isolar **Interligações entre Domínios (Junções)** a partir exclusivamente de:
> 1. **Camada 1 (*Structural Comprehension*):** Identidades únicas e disjuntas de tabelas relacionais (com suas chaves estrangeiras `FK`) e de unidades executáveis de múltiplas aplicações (`C# OO`, `Oracle Forms / PL-SQL`, etc.).
> 2. **Camada 2 (*Call Flow Comprehension*):** Fluxos ponta a ponta viáveis ($M(P) > 0$) com suas operações DML, pré-condições (`guards`), bloqueios (`block`) e pré-requisitos entre fluxos ($S_{gate}$).
>
> **Público-alvo na etapa semântica pós-cálculo:** Modelos locais da família `Gemma` (ex.: `gemma3:4b` / `gemma3:12b`) operando com `temperature: 0.0`, `top_p: 0.1` e saída estruturada `format: json` (**zero matemática mental no LLM**).

---

## 1. Espaço de Identidades de Entrada ( Vínculo Estrito com as Camadas 1 e 2 )

### 1.1. Universo Disjunto da Camada 1 ($\mathcal{I}$)

O conjunto global de vértices estruturais $\mathcal{I}$ é a união disjunta entre as identidades persistentes do banco relacional e as identidades executáveis das múltiplas aplicações $a \in \mathcal{A}$:

$$
\mathcal{I} = \mathcal{I}_{db} \;\sqcup\; \mathcal{I}_{code}, \qquad \mathcal{I}_{code} = \bigsqcup_{a \in \mathcal{A}} \mathcal{I}_{code}^{(a)}, \qquad \mathcal{I}_{db} \cap \mathcal{I}_{code} = \emptyset
$$

Cada identidade preserva obrigatoriamente um prefixo tipado de origem que impede colisão entre camadas ou tecnologias:

1. **Identidade de Tabela Relacional ($t \in \mathcal{I}_{db}$):**
   $$
   ID_{db}(t) = H\big(\text{"DB\_REL"} \parallel SGBD \parallel Schema(t) \parallel Tabela(t)\big)
   $$
   Acompanhada pelo grafo direcionado de relacionamentos $E_{FK} \subseteq \mathcal{I}_{db} \times \mathcal{I}_{db}$, onde cada $fk = (t_{\text{origem}} \to t_{\text{destino}})$ registra:
   - $pk\_part(fk) \in \{0, 1\}$: vale `1` se todas as colunas da FK compõem a chave primária (PK) de $t_{\text{origem}}$ (entidade fraca / tabela detalhe dependente);
   - $not\_null(fk) \in \{0, 1\}$: vale `1` se a coluna de origem é obrigatória (`NOT NULL`);
   - $del(fk) \in \{\text{CASCADE}, \text{NO\_ACTION}, \text{SET\_NULL}\}$.

2. **Identidade de Método Orientado a Objetos / C# ($m \in \mathcal{I}_{code}^{(a)}$):**
   Classes isoladas não geram nós estruturais; apenas métodos com sua origem binária e ordenação canônica de tipos de parâmetros de entrada:
   $$
   ID_{code}(m) = H\big(\text{"CODE\_OO"} \parallel App(m) \parallel DLL(m) \parallel Vers\tilde{a}o(m) \parallel Namespace.Classe(m) \parallel OrdemTiposEntrada(m) \parallel DesambiguadorSobrecarga(m)\big)
   $$

3. **Identidade de Unidade Executável 4GL / PL-SQL ($u \in \mathcal{I}_{code}^{(a)}$):**
   $$
   ID_{PL}(u) = H\big(\text{"CODE\_4GL"} \parallel App(u) \parallel ModuloCan\hat{o}nico(u) \parallel EscopoBloco(u) \parallel Categoria(u) \parallel AssinaturaOuTrigger(u)\big)
   $$

Define-se a função de fonte $src: \mathcal{I} \to \{\text{DB}\} \cup \mathcal{A}$, que identifica a aplicação de origem de cada nó sem misturá-la ao conceito de domínio.

### 1.2. Universo de Fluxos Viáveis da Camada 2 ($\mathcal{P}^*$)

Da Camada 2 consomem-se apenas os caminhos ponta a ponta matematicamente viáveis:

$$
\mathcal{P}^* = \big\{\, P = (u_0 \xrightarrow{e_1} u_1 \xrightarrow{e_2} \cdots \xrightarrow{e_k} u_k) \;\big|\; u_i \in \mathcal{I}_{code} \;\land\; M(P) = C(P)\cdot V(P)\cdot \overline{R}(P) > 0 \,\big\}
$$

Para cada fluxo $P \in \mathcal{P}^*$, são conhecidos:
- $U(P) = \{u_0, \dots, u_k\} \subseteq \mathcal{I}_{code}$: identidades de código percorridas;
- $W_{db}(P) \subseteq \mathcal{I}_{db}$: tabelas que sofrem mutação no fluxo (`INSERT`, `UPDATE`, `DELETE`, `MERGE`);
- $R_{db}(P) \subseteq \mathcal{I}_{db}$: tabelas lidas no fluxo (`SELECT`), destacando $S_{gate}(P) \subseteq R_{db}(P)$ (pré-requisitos obrigatórios criados por outros fluxos);
- $db(P) = W_{db}(P) \cup R_{db}(P)$ e $V_{\text{all}}(P) = U(P) \cup db(P)$: pegada estrutural completa de Camada 1 do fluxo $P$.

---

## 2. Construção do Grafo Híbrido de Domínio $\mathcal{G}_{\text{dom}} = (\mathcal{I}, E_{\text{dom}}, W)$

O grafo não-direcionado ponderado $\mathcal{G}_{\text{dom}}$ acopla as identidades de múltiplas aplicações e do banco por meio de três famílias de arestas ponderadas:

$$
W(x, y) =
\begin{cases}
W_{db}(x, y), & \text{se } x, y \in \mathcal{I}_{db} \\[4pt]
W_{code\text{-}db}(x, y), & \text{se } x \in \mathcal{I}_{code},\; y \in \mathcal{I}_{db} \;\;(\text{simétrico para } y, x) \\[4pt]
W_{code\text{-}code}(x, y), & \text{se } x, y \in \mathcal{I}_{code}
\end{cases}
$$

### 2.1. Interação entre Relacionamentos do Banco (`FK`) e Fronteiras de Domínio: $W_{db}(t_i, t_j)$

Para qualquer par de tabelas distintas $t_i, t_j \in \mathcal{I}_{db}$, o peso combina a **coesão estrutural da chave estrangeira** (Camada 1) com a **afinidade transacional nos fluxos** (Camada 2), amortecendo tabelas *hub* referenciais:

$$
\boxed{
W_{db}(t_i, t_j) =
\alpha \cdot \max_{fk \in FK(t_i, t_j)}
\left[
\frac{\phi_{\text{est}}(fk)}
{\big(1 + \ln(1 + \text{deg}_{FK}^{\text{in}}(t_{\text{pai}}(fk)))\big)^{1 - pk\_part(fk)}}
\right]
+
(1 - \alpha)\cdot \Big( \beta J_W(t_i, t_j) + (1 - \beta) J_{RW}(t_i, t_j) \Big)
}
$$

Onde:
1. **Força Estrutural da FK ($\phi_{\text{est}}$):**
   $$
   \phi_{\text{est}}(fk) =
   \begin{cases}
   1.00, & \text{se } pk\_part(fk) = 1 \;\lor\; del(fk) = \text{CASCADE} \quad (\text{composição forte / item de agregado}) \\
   0.60, & \text{se } pk\_part(fk) = 0 \;\land\; not\_null(fk) = 1 \;\land\; del(fk) = \text{NO\_ACTION} \quad (\text{vínculo obrigatório}) \\
   0.25, & \text{caso contrário} \quad (\text{referência opcional / anulável / SET NULL})
   \end{cases}
   $$
   *(Se não houver FK direta entre $t_i$ e $t_j$, o termo estrutural vale `0`, mas $t_i$ e $t_j$ ainda podem se unir por $J_W$ se forem gravadas juntas nos mesmos fluxos).*

2. **Amortecimento Seletivo de *Hub* Referencial:**
   - $\text{deg}_{FK}^{\text{in}}(t_{\text{pai}})$ é o número total de FKs no banco que apontam para $t_{\text{pai}}$.
   - Se $t_{\text{pai}}$ é um *hub* transversal (ex.: `CA_CLIENTE`, `PESSOA`, `UNIDADE_SAUDE`, com dezenas ou centenas de FKs entrantes) e $pk\_part(fk) = 0$, o denominador $1 + \ln(1 + \text{deg}_{FK}^{\text{in}})$ reduz drasticamente a força da FK, tratando-a como **referência entre domínios**.
   - Se $pk\_part(fk) = 1$ (tabela filha cuja existência depende da PK do pai), o expoente $1 - pk\_part(fk) = 0$ anula a penalidade ($1^0 = 1$), preservando os detalhes legítimos junto ao pai.

3. **Co-Mutação Transacional Ponderada ($J_W$) e Co-Participação ($J_{RW}$):**
   $$
   J_W(t_i, t_j) = \frac{\sum_{P \in \mathcal{P}^*} M(P)\cdot I\big(t_i \in W_{db}(P) \land t_j \in W_{db}(P)\big)}{\sum_{P \in \mathcal{P}^*} M(P)\cdot I\big(t_i \in W_{db}(P) \lor t_j \in W_{db}(P)\big) + \varepsilon}
   $$
   $$
   J_{RW}(t_i, t_j) = \frac{\sum_{P \in \mathcal{P}^*} M(P)\cdot \mu(P, t_i)\cdot \mu(P, t_j)}{\sqrt{\sum_{P \in \mathcal{P}^*} M(P)\cdot \mu(P, t_i)^2}\cdot \sqrt{\sum_{P \in \mathcal{P}^*} M(P)\cdot \mu(P, t_j)^2} + \varepsilon}
   $$
   onde $\mu(P, t) = \max_{op \in ops(P, t)} \omega_{\text{DML}}(op)$.

---

### 2.2. Soberania Fluxo–Dados Multi-Aplicação: $W_{code\text{-}db}(u, t)$

Para conectar métodos de múltiplas aplicações ($u \in \mathcal{I}_{code}^{(a)}$) às tabelas que eles governam ($t \in \mathcal{I}_{db}$), diferenciando **donos do estado** de **consumidores de consulta**:

$$
\boxed{
W_{code\text{-}db}(u, t) =
r_{\text{norm}}(u)
\cdot
\omega_{\text{DML}}^*(u, t)
\cdot
\eta_{\text{ref}}(u, t)
\cdot
\sum_{\substack{P \in \mathcal{P}^* \\ u \in U(P),\, t \in db(P)}} M(P)\cdot \lambda^{\text{dist}_P(u, t)}
}
$$

Onde:
- **Peso de Soberania DML ($\omega_{\text{DML}}$):**
  $$
  \omega_{\text{DML}}(op) =
  \begin{cases}
  1.00, & op \in \{\text{INSERT}, \text{MERGE}\} \\
  0.85, & op = \text{UPDATE} \\
  0.75, & op = \text{DELETE} \\
  0.20, & op = \text{SELECT obrigatório } (t \in S_{gate}) \\
  0.10, & op = \text{SELECT auxiliar}
  \end{cases}
  $$
  Para um método $u$ que participa de caminhos até $t$, $\omega_{\text{DML}}^*(u, t)$ assume o maior $\omega_{\text{DML}}$ exercido sobre $t$ pelos passos alcançados a partir de $u$ nos fluxos $P$.
- **Decaimento Topológico no Fluxo ($\lambda^{\text{dist}_P(u, t)}$):**
  $\text{dist}_P(u, t) \in \mathbb{N}$ é a menor distância em número de chamadas dentro do fluxo $P$ entre $u$ e a unidade que executa o DML em $t$ (valendo `0` quando o próprio $u$ executa o SQL). Com $\lambda \in (0, 1]$ (padrão `0.85`), camadas de interface e serviço (`Form -> Service -> Repository`) sem SQL próprio herdam a ancoragem de domínio do repositório que acionam.
- **Atenuação em Leitura de *Hub* ($\eta_{\text{ref}}$):**
  $$
  \eta_{\text{ref}}(u, t) =
  \begin{cases}
  1, & \text{se } \omega_{\text{DML}}^*(u, t) \geq 0.75 \quad (\text{fluxo escreve em } t) \\
  \dfrac{1}{1 + \ln(1 + \text{deg}_{FK}^{\text{in}}(t))}, & \text{caso contrário} \quad (\text{fluxo apenas lê } t)
  \end{cases}
  $$
- **Filtro de Ruído e Utilitários ($r_{\text{norm}}(u)$):**
  $$
  r_{\text{norm}}(u) = I\big(in\_deg(u) \leq \theta_{util}\big) \cdot \big(1 - auto(u)\big)
  $$
  Garante peso zero para código gerado automaticamente (`InitializeComponent`, `Dispose`, `WEBUTIL`) e utilitários transversais de infraestrutura ($in\_deg > \theta_{util}$).

---

### 2.3. Acoplamento Intra-Fluxo de Código: $W_{code\text{-}code}(u, v)$

Entre unidades executáveis $u, v \in \mathcal{I}_{code}$ conectadas por chamadas resolvidas nos fluxos viáveis:

$$
\boxed{
W_{code\text{-}code}(u, v) =
r_{\text{norm}}(u)\cdot r_{\text{norm}}(v)
\cdot
\sum_{\substack{P \in \mathcal{P}^* \\ (u \to v) \in P \;\lor\; (v \to u) \in P}} M(P)
}
$$

---

## 3. Fórmula Principal de Delimitação de Domínios e Isolamento de Junções

A identificação opera em **duas etapas algébricas acopladas**: primeiro particionam-se os núcleos de alta densidade e, em seguida, extraem-se as junções pequenas como interligações explícitas.

### 3.1. Etapa A — Particionamento Macro por Modularidade com Barreira de Condutância

Seja $s(x) = \sum_{z \in \mathcal{I}} W(x, z)$ a força total do vértice $x$, $W_{\text{tot}} = \frac{1}{2}\sum_{x, y \in \mathcal{I}} W(x, y)$ a massa total do grafo e $\text{vol}(D) = \sum_{x \in D} s(x)$ o volume estrutural de um candidato a domínio $D$.

Busca-se a partição $\mathcal{D}_0 = \{D_1, D_2, \dots, D_m\}$ (via algoritmo de Leiden) que maximiza a **Modularidade Multicamada**:

$$
\boxed{
Q(\mathcal{D}_0) = \frac{1}{2W_{\text{tot}}} \sum_{c=1}^{m} \sum_{x, y \in D_c} \left( W(x, y) - \gamma_{\text{res}} \cdot \frac{s(x)\cdot s(y)}{2W_{\text{tot}}} \right)
}
$$

Sujeita à **Condição de Fronteira por Condutância ($\Phi$)** entre quaisquer dois domínios distintos $D_a \neq D_b$:

$$
\boxed{
\Phi(D_a, D_b) = \frac{W(D_a, D_b)}{\min\big(\text{vol}(D_a),\, \text{vol}(D_b)\big)} < \tau_{\text{cut}}
}
$$

onde $W(D_a, D_b) = \sum_{x \in D_a,\, y \in D_b} W(x, y)$.
- Se $\Phi(D_a, D_b) \geq \tau_{\text{cut}}$, o acoplamento entre $D_a$ e $D_b$ é denso demais perante o tamanho do menor grupo, devendo ser fundidos no mesmo domínio.
- Se $\Phi(D_a, D_b) < \tau_{\text{cut}}$, a ligação entre eles é estreita o bastante para caracterizar **fronteira entre domínios distintos**.

Classifica-se inicialmente o conjunto de **Domínios Maiores Âncora** $\mathcal{D}_{\text{major}} \subseteq \mathcal{D}_0$ como os grupos que possuem massa mínima $|D_c| \geq \tau_{\text{min}}$ ou autonomia funcional própria ($\text{Auto}(D_c) \geq \tau_{\text{auto}}$ com escrita em banco $|D_c \cap \mathcal{I}_{db}| \geq 1$).

---

### 3.2. Etapa B — Fórmula de Identificação de Junções Pequenas como Interligações ($I_{\text{jun}}$)

Para impedir que **junções pequenas na Camada 1** (tabelas associativas de fronteira, *adapters*, *handlers* de notificação cruzada ou micro-grupos de passagem) sejam absorvidas indevidamente por um domínio maior ou virem falsos micro-domínios, avalia-se cada subgrafo conexo candidato de fronteira $S \subset \mathcal{I}$ (seja um micro-grupo residual $S \in \mathcal{D}_0 \setminus \mathcal{D}_{\text{major}}$, seja um vértice/subgrafo articulador na borda entre dois ou mais membros de $\mathcal{D}_{\text{major}}$).

Seja $\mathcal{N}(S) = \{ D_c \in \mathcal{D}_{\text{major}} \mid W(S, D_c) > 0 \}$ o conjunto de domínios maiores vizinhos de $S$. O indicador formal de **Interligação Inter-Domínio** $I_{\text{jun}}(S) \in \{0, 1\}$ é definido por:

$$
\boxed{
I_{\text{jun}}(S) = I\Big(
|\mathcal{N}(S)| \geq 2
\;\land\;
\rho_{\text{tam}}(S) \leq \theta_{\text{jun}}
\;\land\;
P_{\text{part}}(S) \geq \tau_{\text{bridge}}
\;\land\;
\text{Auto}(S) < \tau_{\text{auto}}
\Big)
}
$$

Onde os três índices estruturais de $S$ são:

1. **Razão de Massa Relativa ($\rho_{\text{tam}}$):** verifica se a junção é pequena em relação ao menor domínio maior que ela conecta:
   $$
   \rho_{\text{tam}}(S) = \frac{|S|}{\min_{D_c \in \mathcal{N}(S)} |D_c|}
   $$

2. **Coeficiente de Participação Multidomínio de Guimerà-Amaral ($P_{\text{part}}$):** mede a divisão de forças de $S$ entre os domínios maiores ($0$ quando preso a um único domínio; $\ge 0.32$ quando tracionado significativamente por 2 ou mais domínios):
   $$
   P_{\text{part}}(S) = 1 - \sum_{D_c \in \mathcal{D}_{\text{major}}} \left( \frac{W(S, D_c)}{\sum_{D_k \in \mathcal{D}_{\text{major}}} W(S, D_k) + \varepsilon} \right)^{\!2}
   $$

3. **Índice de Autonomia Endógena de Fluxo ($\text{Auto}$):** mede a fração da viabilidade de fluxos que iniciam, validam e gravam **integralmente dentro de $S$**, sem atravessar nem exigir entidades externas:
   $$
   \text{Auto}(S) = \frac{\sum_{P \in \mathcal{P}^* :\, V_{\text{all}}(P) \subseteq S} M(P)}{\sum_{P \in \mathcal{P}^* :\, V_{\text{all}}(P) \cap S \neq \emptyset} M(P) + \varepsilon}
   $$

#### Decomposição Estrutural Final do Sistema

Aplicando $I_{\text{jun}}$, todo o universo $\mathcal{I}^*$ (vértices ativos) decompõe-se sem ambiguidade em:

1. **Domínios Finais Purificados ($\mathcal{D}_{\text{final}}$):**
   $$
   D_c^{\text{final}} = D_c \setminus \bigcup_{S :\, I_{\text{jun}}(S) = 1} S, \qquad \forall D_c \in \mathcal{D}_{\text{major}}
   $$
2. **Mapa de Interligações entre Domínios ($\mathcal{L}$):**
   Para cada par de domínios $(D_a^{\text{final}}, D_b^{\text{final}})$:
   $$
   \mathcal{L}(D_a, D_b) = \Big(\, \mathcal{J}_{\text{nós}}(D_a, D_b), \;\; E_{\text{inter}}(D_a, D_b), \;\; \text{Dir}(D_a, D_b) \,\Big)
   $$
   - $\mathcal{J}_{\text{nós}}(D_a, D_b) = \{\, S \mid I_{\text{jun}}(S) = 1 \;\land\; D_a, D_b \in \mathcal{N}(S) \,\}$: identidades da Camada 1 que atuam como **pontes estruturais** (tabelas associativas inter-domínio e métodos adaptadores).
   - $E_{\text{inter}}(D_a, D_b) = \{\, (x, y) \in E_{\text{dom}} \mid x \in D_a^{\text{final}},\, y \in D_b^{\text{final}} \,\}$: **acoplamentos diretos de corte** (FKs referenciais cruzadas, chamadas pontuais entre módulos e leituras de pré-requisito $S_{gate}$).
   - $\text{Dir}(D_a, D_b)$: direção de precedência de negócio (*Upstream $\to$ Downstream*), dada por:
     $$
     D_a \prec_{\text{dom}} D_b \iff \Big( W_{db}(D_a^{\text{final}}) \cap S_{gate}(D_b^{\text{final}}) \neq \emptyset \Big) \;\lor\; \Big( \exists (t_b \xrightarrow{fk} t_a) \in E_{FK} \text{ com } t_a \in D_a^{\text{final}},\, t_b \in D_b^{\text{final}} \Big)
     $$

---

## 4. Tabela de Hiperparâmetros Padrão Recomendados

| Símbolo | Valor Padrão | Papel na Equação e Justificativa |
| :---: | :---: | :--- |
| $\alpha$ | `0.35` | Equilíbrio em $W_{db}$: `35%` topologia estática de `FK` (Camada 1) e `65%` comportamento transacional real nos fluxos (Camada 2). |
| $\beta$ | `0.75` | Prioriza co-escrita $J_W$ (`75%`) sobre simples co-participação $J_{RW}$ (`25%`) entre tabelas. |
| $\lambda$ | `0.85` | Fator de propagação da tabela ao longo da cadeia de chamadas do fluxo (`UI -> Service -> DAO`). |
| $\theta_{util}$ | `30` | Corte de grau de entrada para descartar métodos utilitários transversais (idêntico à Camada 2). |
| $\gamma_{\text{res}}$ | `1.0` | Resolução da modularidade de Leiden (`1.0` escala padrão; `1.2–1.5` se desejar subdomínios mais granulares). |
| $\tau_{\text{cut}}$ | `0.15` | Barreira máxima de condutância $\Phi$: cortes com menos de `15%` do volume do menor grupo mantêm os domínios separados. |
| $\tau_{\text{min}}$ | `6` | Massa mínima padrão de identidades L1 (tabelas + métodos) para um domínio âncora sem verificação extra de autonomia. |
| $\theta_{\text{jun}}$ | `0.10` | Junção pequena: subgrafo $S$ com tamanho até `10%` do menor domínio maior vizinho. |
| $\tau_{\text{bridge}}$ | `0.32` | Limiar de participação multidomínio $P_{\text{part}}$ (equivale a pelo menos `20% / 80%` de tração dividida entre $\ge 2$ domínios). |
| $\tau_{\text{auto}}$ | `0.25` | Limiar mínimo de autonomia endógena $\text{Auto}(S)$: abaixo de `25%`, $S$ depende estruturalmente dos domínios vizinhos. |
| $\varepsilon$ | $10^{-9}$ | Constante de estabilidade numérica para evitar divisão por zero. |

---

## 5. Normas Obrigatórias de Funcionamento (`ND01` a `ND08`)

1. **`ND01` (Independência entre Aplicação e Domínio):**
   A aplicação de cada identidade é lida de $src(x)$ na Camada 1; o domínio é inferido exclusivamente por $\mathcal{G}_{\text{dom}}$. Quando fluxos de múltiplas aplicações ($a_1 \neq a_2$, ex.: C# `.NET` e Oracle Forms) escrevem nas mesmas identidades $\mathcal{I}_{db}$, ambos convergem obrigatoriamente para o **mesmo domínio**, registrando participação multi-aplicação $\mathcal{A}(D_c) = \{ src(u) \mid u \in D_c^{\text{final}} \cap \mathcal{I}_{code} \}$.
2. **`ND02` (Soberania da Escrita sobre a Leitura):**
   Nenhuma tabela pode ser puxada para um domínio apenas porque fluxos desse domínio fazem `SELECT` nela, caso outro domínio detenha os fluxos viáveis de `INSERT`/`UPDATE`/`MERGE` sobre essa tabela. Leituras cruzadas sem escrita conjunta geram pré-requisitos $S_{gate}$ na fronteira $\mathcal{L}(D_a, D_b)$.
3. **`ND03` (Interpretação Dual das Chaves Estrangeiras):**
   - FKs com $pk\_part = 1$ ou `ON DELETE CASCADE` reforçam a **coesão interna** do agregado no domínio pai.
   - FKs `NO ACTION` / `SET NULL` apontando para tabelas sem co-escrita ($J_W \approx 0$) ou com alto $\text{deg}_{FK}^{\text{in}}$ atuam como **fronteiras referenciais externas**, sendo alocadas em $E_{\text{inter}}(D_a, D_b)$.
4. **`ND04` (Imunidade contra *Hubs* Globais):**
   Tabelas *hub* (auditoria de usuário, pessoa base, parâmetros gerais, estrutura física) nucleiam seus **próprios domínios cadastrais/infraestruturais** junto aos métodos que nelas escrevem, mas nunca fundem os domínios consumidores graças ao amortecimento $\big(1 + \ln(1 + \text{deg}_{FK}^{\text{in}})\big)$ nas arestas de referência e leitura.
5. **`ND05` (Classificação Estrita de Junções Pequenas como Interligações):**
   Qualquer identidade isolada ou pequeno grupo conexo $S \subset \mathcal{I}$ que satisfaça $I_{\text{jun}}(S) = 1$ **não pertence a nenhum domínio** e **não constitui um domínio próprio**. Ele deve ser emitido na coleção `inter_domain_junctions`, preservando a rastreabilidade exata de quais domínios maiores ele interliga.
6. **`ND06` (Preservação de Domínios Pequenos Autônomos):**
   É proibido descartar ou rebaixar a junção um grupo pequeno $S$ quando ele possuir escrita em tabelas próprias e fluxos fechados ($\text{Auto}(S) \geq \tau_{\text{auto}}$) ou baixa divisão externa ($P_{\text{part}}(S) < \tau_{\text{bridge}}$). Nesse caso, $I_{\text{jun}}(S) = 0$ e $S$ é homologado como domínio independente legítimo.
7. **`ND07` (Exclusão de Fluxos Mortos e Boilerplate):**
   Caminhos com $M(P) = 0$ na Camada 2 e unidades marcadas com $auto(u) = 1$ ou $in\_deg(u) > \theta_{util}$ não geram arestas em $\mathcal{G}_{\text{dom}}$. Utilitários compartilhados de infraestrutura são reportados separadamente como `shared_technical_utilities`, jamais como interligações de negócio.
8. **`ND08` (Determinismo Algébrico antes do Modelo `Gemma`):**
   100% do cálculo de pesos $W$, partição $Q(\mathcal{D}_0)$, condutância $\Phi$ e extração $I_{\text{jun}}(S)$ é executado por script determinístico. O modelo de linguagem (`Gemma`) recebe apenas o JSON consolidado de cada domínio $D_c^{\text{final}}$ e de cada interligação $\mathcal{L}(D_a, D_b)$ para produzir o nome ubíquo do domínio, o resumo das regras e a descrição semântica das fronteiras.

---

## 6. Pipeline Determinístico de Execução (5 Passos)

1. **Passo 1 — Carga e Validação de Identidades (Camada 1):**
   Carregar $\mathcal{I}_{db}$, $E_{FK}$ (da pasta `input/`) e $\mathcal{I}_{code}^{(a)}$ de todas as aplicações mapeadas (da pasta `mapping/`), verificando unicidade de hashes e calculando $\text{deg}_{FK}^{\text{in}}(t)$ para toda tabela $t \in \mathcal{I}_{db}$.
2. **Passo 2 — Projeção dos Fluxos Viáveis (Camada 2 $\to$ Grafo $\mathcal{G}_{\text{dom}}$):**
   Filtrar $\mathcal{P}^* = \{ P \mid M(P) > 0 \}$, computar $J_W$, $J_{RW}$, $W_{db}$, $W_{code\text{-}db}$ e $W_{code\text{-}code}$, descartando nós com $r_{\text{norm}}(u) = 0$.
3. **Passo 3 — Descoberta Macro de Domínios:**
   Executar otimização de modularidade de Leiden sobre $\mathcal{G}_{\text{dom}}$ obtendo $\mathcal{D}_0$; verificar pares adjacentes com $\Phi(D_a, D_b) \geq \tau_{\text{cut}}$ para eventual fusão e separar $\mathcal{D}_{\text{major}}$.
4. **Passo 4 — Varredura de Fronteira e Extração de Junções ($I_{\text{jun}}$):**
   Avaliar todos os micro-grupos residuais $S \in \mathcal{D}_0 \setminus \mathcal{D}_{\text{major}}$ e os vértices/subgrafos articuladores na fronteira de $\mathcal{D}_{\text{major}}$ (aqueles com $P_{\text{part}}(\{x\}) \geq \tau_{\text{bridge}}$). Remover dos domínios todo $S$ com $I_{\text{jun}}(S) = 1$, consolidando $D_c^{\text{final}}$ e $\mathcal{L}(D_a, D_b)$.
5. **Passo 5 — Enriquecimento Semântico via `Gemma`:**
   Enviar um lote JSON por domínio $D_c^{\text{final}}$ e suas interligações incidentes $\mathcal{L}$ ao modelo `Gemma` usando o contrato da Seção 7.

---

## 7. Schema JSON Consolidado e Prompt para Modelo `Gemma`

### 7.1. Estrutura JSON Gerada pelo Motor Algébrico (Entrada/Saída da Camada 3)

```json
{
  "domains": [
    {
      "domain_id": "DOM_001",
      "ubiquitous_name": "preenchido_pelo_gemma",
      "business_summary": "preenchido_pelo_gemma",
      "participating_applications": ["SIHOSP_FORMS", "Famema.Agendamento.dll@1.4.0.0"],
      "metrics": {
        "l1_tables_count": 6,
        "l1_code_units_count": 48,
        "l2_viable_flows_count": 19,
        "l2_total_preconditions": 64,
        "internal_volume": 142.8,
        "endogenous_autonomy": 0.84
      },
      "owned_tables": ["ID_DB_AGENDA", "ID_DB_HORARIO_AGENDA", "ID_DB_ITEM_AGENDA"],
      "code_identities": ["ID_CODE_...", "ID_PL_..."],
      "viable_flows": ["FLOW_..."]
    }
  ],
  "inter_domain_junctions": [
    {
      "junction_id": "JUN_001_004",
      "connected_domains": ["DOM_001", "DOM_004"],
      "direction": "DOM_004 -> DOM_001",
      "semantic_contract": "preenchido_pelo_gemma",
      "metrics": {
        "relative_size_rho": 0.031,
        "participation_coeff": 0.49,
        "endogenous_autonomy": 0.0,
        "conductance_cut": 0.042
      },
      "bridge_l1_identities": ["ID_DB_CA_AGENDA_ACESSO", "ID_CODE_UCAgendaAcessoMn_Salvar"],
      "direct_boundary_edges": [
        { "kind": "FK_REF | S_GATE | CROSS_CALL", "from": "ID_DB_CA_AGENDA_ACESSO", "to": "ID_DB_CA_CLIENTE" }
      ]
    }
  ]
}
```

### 7.2. Prompt Operacional para o Modelo `Gemma` (Rotulagem Semântica sem Alucinação)

```markdown
Você é um Arquiteto de Domínio (DDD) Factual.
Você receberá um JSON contendo um domínio já delimitado matematicamente (`domain_id`) e suas interligações de fronteira (`inter_domain_junctions`), extraídos das Camadas 1 e 2.

Sua única tarefa é retornar EXCLUSIVAMENTE um JSON válido preenchendo:
1. `ubiquitous_name`: Nome curto e claro do domínio de negócio em português, baseado nas tabelas com escrita (`owned_tables`), assinaturas de métodos e pré-condições reais fornecidas.
2. `business_summary`: Resumo objetivo das responsabilidades governadas por este domínio e de como as aplicações listadas em `participating_applications` atuam sobre ele.
3. `junction_contracts`: Lista com `{ "junction_id": "...", "semantic_contract": "..." }` explicando o papel de integração de cada junção/fronteira entre este domínio e os domínios vizinhos, sem tratá-la como parte interna do domínio.

REGRAS ESTRITAS:
- Proibido alterar membros dos conjuntos `owned_tables`, `code_identities` ou `bridge_l1_identities`.
- Proibido inventar tabelas, regras ou aplicações ausentes no JSON recebido.
```
