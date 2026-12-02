Conversation Log
analise a pasta C:\Users\walte\OneDrive\Documentos\metadados_sihosp
e identifique o paradigma de desenvolvimento desta linguagem e gere uma formula de mapeamento equivalente ao codigo c# com fim de mapear todo seu fluxo de chamadas e condicinais
1. Diagnóstico do Paradigma em metadados_sihosp

A análise direta dos 249 módulos .sql (644.758 linhas e 33.876 blocos extraídos de binários .fmb/.rdf) e das 3 bases .csv do Controle de Acesso (CA) na raiz de metadados_sihosp (documentados também em 01-ESPECIFICACAO-METADADOS-FAMEMA.md e 06-ESPECIFICACAO-METADADOS-INTERFACES-E-FLUXOS.md) revela que a tecnologia é Oracle Forms 10g & Oracle Reports com PL/SQL e SQL Embutido.

O paradigma não é Orientado a Objetos, mas sim uma Arquitetura Híbrida 4GL Tripla:

Procedural Orientado a Eventos de Gatilhos (Event-Driven Trigger-Based 4GL): A lógica reside em Program Units (PROCEDURE/FUNCTION, ex.: PRC_CONNECTA em calogon.sql, GET_ALERTA em shag0001.sql) e em Triggers anônimas ou rotuladas (WHEN-NEW-FORM-INSTANCE, WHEN-BUTTON-PRESSED, ON-CHECK-DELETE-MASTER em safa0001.sql).
Máquina de Estados Reativa a Blocos de Dados (Data-Block Master-Detail): Não existem DTOs nem classes DAO separadas. Os próprios controles visuais (:BLOCO.CAMPO) são acoplados às tabelas Oracle, e comandos Built-in de navegação (GO_BLOCK + EXECUTE_QUERY, Find_Relation + Query_Master_Details em safa0001.sql e camenu.sql) disparam cadeias implícitas de consultas e triggers.
Estado Global Compartilhado e Despacho de Telas (Stateful Client-Server Session): A passagem de dados entre arquivos .sql ocorre via variáveis globais :GLOBAL.* (ex.: :GLOBAL.logado gravado em calogon.sql e validado em camenu.sql), listas de parâmetros (ParamList 
→
→ :PARAMETER.* em shag0001.sql) e chamadas CALL_FORM, OPEN_FORM, NEW_FORM, RUN_REPORT_OBJECT e WEB.SHOW_DOCUMENT (sgti0001.sql).

Particularidade física dos arquivos .sql em metadados_sihosp (Pré-processamento obrigatório no passe de 1 arquivo por vez): Os .sql são extrações brutas de binários .fmb separadas por -- ====... contendo: (a) 1 caractere prefixo residual de comprimento binário no início de blocos (vProcedure, 2BEGIN, zBEGIN em safa0001.sql e shag0001.sql); (b) tabelas de símbolos compilados ("<anonymous>"RECSTAT... em safa0001.sql) que devem ser ignoradas como código; (c) rótulos de trigger no bloco imediatamente seguinte ()ON-CHECK-DELETE-MASTER (TIPO_AFASTAMENTO)); e (d) boilerplate WEBUTIL repetido em quase todos os módulos (calogon.sql).

2. Isomorfismo Estrutural: C# OO 
↔
↔ Oracle Forms / PL-SQL (SIHOSP)

Para manter 100% de compatibilidade matemática com a fórmula do C# (permitindo inclusive unir fluxos híbridos .NET 
↔
↔ SIHOSP pelo banco Oracle e pelo CA), cada conceito OO mapeia-se bijetivamente:

Conceito na Fórmula C# OO	Equivalente Exato em metadados_sihosp (Oracle Forms / PL-SQL)
Assembly / DLL	Módulo .sql normalizado sem sufixo de versão/data (shti0010_v3.sql 
↦
↦ SHTI0010) ou SCHEMA.PACKAGE
Namespace.Classe	Escopo dentro do Form: MODULO.BLOCO_DADOS (ex.: SHAG0001.TIPO_AGENDA), MODULO.PROGRAM_UNITS ou MODULO.FORM_LEVEL
partial class (.cs + .Designer.cs)	Fusão dos blocos PL/SQL fragmentados + rótulos de Trigger adjacentes + permissões da tela nos 3 CSVs do CA
Método 
𝑚
m	Unidade Executável 
𝑢
u: PROCEDURE/FUNCTION local, Trigger de Bloco/Item/Form, Bloco Anônimo BLK_#n ou Procedure de Banco
Propriedades / DTOs (obj.Campo)	Bind variables :BLOCO.ITEM, :GLOBAL.*, :PARAMETER.* e variáveis de runtime :SYSTEM.*
Polimorfismo (interface/override)	Despacho Dinâmico 4GL: CALL_FORM(:CA_OBJETO.cod_objeto) (camenu.sql), roteamento de abas GET_CANVAS_PROPERTY(..., TOPMOST_TAB_PAGE) (sgti0001.sql) e relações Master-Detail Find_Relation 
→
→ Query_Master_Details
Boilerplate auto(m) (InitializeComponent)	Blocos injetados do WEBUTIL.* (ShowBeans, CustomEventHandler, WHEN-CUSTOM-ITEM-EVENT (WEBUTIL.*)) e rotinas padrão Clear_All_Master_Details
Exceção / Retorno Abrupto (
𝑏
𝑙
𝑜
𝑐
𝑘
=
1
block=1)	RAISE FORM_TRIGGER_FAILURE, Check_Package_Failure, EXIT_FORM em erro, violação ON-CHECK-DELETE-MASTER ou exceção PL/SQL não absorvida
3. Fórmula Matemática Equivalente Completa para SIHOSP
3.1. Identidade Canônica da Unidade Executável 
𝐼
𝐷
PL
(
𝑢
)
ID
PL
	​

(u)
𝐼
𝐷
PL
(
𝑢
)
=
𝐻
(
ModuloCan
o
ˆ
nico
(
𝑢
)
∥
EscopoBloco
(
𝑢
)
∥
Categoria
(
𝑢
)
∥
AssinaturaOuTrigger
(
𝑢
)
)
ID
PL
	​

(u)=H(ModuloCan
o
ˆ
nico(u)∥EscopoBloco(u)∥Categoria(u)∥AssinaturaOuTrigger(u))
Para PROCEDURE/FUNCTION: AssinaturaOuTrigger(u) = Nome(TiposCanônicosParâmetros).
Para Triggers nomeadas: NomeTrigger(Alvo) (ex.: ON-CHECK-DELETE-MASTER(TIPO_AFASTAMENTO)).
Para blocos PL/SQL anônimos sem cabeçalho explícito no dump: BLK#<Indice>:<PapelInferido>:<HashASTCurto>.
3.2. Grafo de Arestas Resolvidas 
𝐸
res
PL
E
res
PL
	​

 (Explícitas + Reativas do Motor Forms)

Diferente do C#, em Oracle Forms o conjunto global de arestas é a união de 4 mecanismos de invocação:

𝐸
res
PL
=
𝐸
plsql_call
∪
𝐸
inter_form
∪
𝐸
reactive_builtin
∪
𝐸
db_trigger
E
res
PL
	​

=E
plsql_call
	​

∪E
inter_form
	​

∪E
reactive_builtin
	​

∪E
db_trigger
	​

𝐸
plsql_call
E
plsql_call
	​

: chamadas diretas a procedures/functions locais (PRC_*, PR_VERIFICA_*) ou de banco (FUN_PARAMETRO, FUN_CA_PARAMETRO, SIHOSP.*).
𝐸
inter_form
E
inter_form
	​

: chamadas entre arquivos via CALL_FORM, OPEN_FORM, NEW_FORM, RUN_PRODUCT, RUN_REPORT_OBJECT e WEB.SHOW_DOCUMENT, conectando a unidade chamadora ao gatilho inicial (WHEN-NEW-FORM-INSTANCE) do módulo .sql de destino e transportando :GLOBAL.*, ParamList e modo QUERY_ONLY.
𝐸
reactive_builtin
E
reactive_builtin
	​

: arestas implícitas disparadas pelos Built-ins do Oracle Forms dentro do mesmo arquivo:
GO_BLOCK('B') + EXECUTE_QUERY 
→
𝑒
e
	​

 PRE-QUERY(B) 
→
→ SELECT(Tabela(B)) 
→
→ POST-QUERY(B) 
→
→ Query_Master_Details(B -> Detalhe);
DELETE_RECORD em B 
→
𝑒
e
	​

 ON-CHECK-DELETE-MASTER(B) 
→
→ PRE-DELETE(B) 
→
→ DELETE(Tabela(B));
COMMIT_FORM 
→
𝑒
e
	​

 WHEN-VALIDATE-RECORD(B) 
→
→ PRE-INSERT / PRE-UPDATE(B) 
→
→ INSERT / UPDATE(Tabela(B)).
𝐸
db_trigger
E
db_trigger
	​

: triggers de tabela no banco Oracle disparadas por INSERT/UPDATE/DELETE.
3.3. Equação Principal de Mapeamento e Viabilidade

Para qualquer caminho candidato 
𝑃
=
(
𝑢
0
→
𝑒
1
𝑢
1
→
𝑒
2
⋯
→
𝑒
𝑘
𝑢
𝑘
)
P=(u
0
	​

e
1
	​

	​

u
1
	​

e
2
	​

	​

⋯
e
k
	​

	​

u
k
	​

):

𝑀
SIHOSP
(
𝑃
)
=
𝐶
(
𝑃
)
⋅
𝑉
(
𝑃
)
⋅
𝑅
‾
(
𝑃
)
M
SIHOSP
	​

(P)=C(P)⋅V(P)⋅
R
(P)
	​

A) Consistência Topológica 
𝐶
(
𝑃
)
C(P) (com suporte a ciclos camenu <-> calogon)

Sobre os Componentes Fortemente Conexos (Tarjan SCC) de 
𝐸
res
PL
E
res
PL
	​

 e ondas de Kahn 
𝑤
𝑎
𝑣
𝑒
(
𝑢
)
wave(u):

𝐶
(
𝑃
)
=
𝐼
(
∀
𝑖
∈
{
1
,
…
,
𝑘
}
:
𝑒
𝑖
∈
𝐸
res
PL
∧
𝑤
𝑎
𝑣
𝑒
(
𝑢
𝑖
−
1
)
≤
𝑤
𝑎
𝑣
𝑒
(
𝑢
𝑖
)
∧
visitas
𝑃
(
𝑢
𝑖
)
≤
𝜅
loop
)
C(P)=I(∀i∈{1,…,k}:e
i
	​

∈E
res
PL
	​

∧wave(u
i−1
	​

)≤wave(u
i
	​

)∧visitas
P
	​

(u
i
	​

)≤κ
loop
	​

)
B) Propagação de Estado 4GL (
Σ
𝑖
Σ
i
	​

), Lógica Trivalente SQL e Viabilidade 
𝑉
(
𝑃
)
V(P)

O estado acumulado 
Σ
𝑖
Σ
i
	​

 propaga simultaneamente :GLOBAL.*, :PARAMETER.*, :BLOCO.ITEM, :SYSTEM.*, modo de permissão CA (QUERY_ONLY vs NO_QUERY_ONLY) e escritas em banco 
𝑊
𝑑
𝑏
W
db
	​

:

Σ
𝑖
=
(
Σ
𝑖
−
1
∖
𝐾
𝑖
𝑙
𝑙
(
𝑢
𝑖
−
1
)
)
∪
𝐺
(
𝑒
𝑖
)
∪
𝑃
𝑜
𝑠
𝑡
(
𝑢
𝑖
)
Σ
i
	​

=(Σ
i−1
	​

∖Kill(u
i−1
	​

))∪G(e
i
	​

)∪Post(u
i
	​

)

Os portões externos de cada passo unem pré-requisitos de dados/sessão (
𝑆
𝑔
𝑎
𝑡
𝑒
S
gate
	​

) e autorização institucional dos CSVs do CA (
𝐴
𝐶
𝐴
A
CA
	​

):

𝑆
𝑔
𝑎
𝑡
𝑒
(
𝑢
𝑖
)
=
{
ExisteRegistro
(
𝑇
)
∣
𝑇
∈
𝑅
𝑑
𝑏
obrig
(
𝑢
𝑖
)
∖
⋃
𝑗
<
𝑖
𝑊
𝑑
𝑏
(
𝑢
𝑗
)
}
∪
{
Definido
(
𝑔
)
∣
𝑔
∈
GlobalLido
(
𝑢
𝑖
)
∖
⋃
𝑗
<
𝑖
GlobalEscrito
(
𝑢
𝑗
)
}
S
gate
	​

(u
i
	​

)={ExisteRegistro(T)
	​

T∈R
db
obrig
	​

(u
i
	​

)∖
j<i
⋃
	​

W
db
	​

(u
j
	​

)}∪{Definido(g)
	​

g∈GlobalLido(u
i
	​

)∖
j<i
⋃
	​

GlobalEscrito(u
j
	​

)}
𝐴
𝐶
𝐴
(
𝑢
𝑖
)
=
{
{
FLG_SOMENTE_PESQUISA
(
Tela
(
𝑢
𝑖
)
)
=
’N’
∧
ModoChamada
=
NO_QUERY_ONLY
}
,
	
se 
𝑊
𝑑
𝑏
(
𝑢
𝑖
)
≠
∅


{
PermissaoAtivaCA
(
Tela
(
𝑢
𝑖
)
)
}
,
	
se 
𝑊
𝑑
𝑏
(
𝑢
𝑖
)
=
∅
A
CA
	​

(u
i
	​

)={
{FLG_SOMENTE_PESQUISA(Tela(u
i
	​

))=’N’∧ModoChamada=NO_QUERY_ONLY},
{PermissaoAtivaCA(Tela(u
i
	​

))},
	​

se W
db
	​

(u
i
	​

)

=∅
se W
db
	​

(u
i
	​

)=∅
	​


Seja 
𝐶
PL
(
𝑃
)
=
{
(
𝑐
,
𝑖
)
∣
𝑖
∈
{
1
,
…
,
𝑘
}
,
𝑐
∈
𝐺
(
𝑒
𝑖
)
∪
𝑆
𝑔
𝑎
𝑡
𝑒
(
𝑢
𝑖
)
∪
𝐴
𝐶
𝐴
(
𝑢
𝑖
)
}
C
PL
	​

(P)={(c,i)∣i∈{1,…,k},c∈G(e
i
	​

)∪S
gate
	​

(u
i
	​

)∪A
CA
	​

(u
i
	​

)} com 
𝑁
𝑐
=
∣
𝐶
PL
(
𝑃
)
∣
N
c
	​

=∣C
PL
	​

(P)∣:

𝑉
(
𝑃
)
=
(
∏
𝑖
=
1
𝑘
(
1
−
𝑏
𝑙
𝑜
𝑐
𝑘
(
𝑒
𝑖
)
)
)
⋅
{
1
,
	
se 
𝑁
𝑐
=
0


(
∏
(
𝑐
,
𝑖
)
∈
𝐶
PL
(
𝑃
)
𝑠
𝑎
𝑡
SQL
(
𝑐
∣
Σ
𝑖
−
1
)
)
1
𝑁
𝑐
,
	
se 
𝑁
𝑐
>
0
V(P)=(
i=1
∏
k
	​

(1−block(e
i
	​

)))⋅
⎩
⎨
⎧
	​

1,
	​

(c,i)∈C
PL
	​

(P)
∏
	​

sat
SQL
	​

(c∣Σ
i−1
	​

)
	​

N
c
	​

1
	​

,
	​

se N
c
	​

=0
se N
c
	​

>0
	​

	​


Atenção crítica em 
𝑠
𝑎
𝑡
SQL
sat
SQL
	​

 (Semântica de NULL do Oracle PL/SQL): Em PL/SQL, qualquer comparação x = v ou x <> v quando x IS NULL avalia para UNKNOWN (caindo no ELSE!). Logo, a negação de uma guarda IF x = 'S' para o ramo ELSE ou pós-Guard Clause deve ser gerada como (x <> 'S' OR x IS NULL) (ou NVL(x, '§') <> 'S'), e nunca apenas x <> 'S'.

C) Relevância Estrutural Média 
𝑅
‾
(
𝑃
)
R
(P)
𝑅
‾
(
𝑃
)
=
1
𝑘
+
1
∑
𝑖
=
0
𝑘
[
1
+
ln
⁡
(
1
+
𝑜
𝑢
𝑡
_
𝑑
𝑒
𝑔
dom
(
𝑢
𝑖
)
)
1
+
ln
⁡
(
1
+
𝑖
𝑛
_
𝑑
𝑒
𝑔
(
𝑢
𝑖
)
)
⋅
𝐼
(
𝑖
𝑛
_
𝑑
𝑒
𝑔
(
𝑢
𝑖
)
≤
𝜃
𝑢
𝑡
𝑖
𝑙
)
⋅
(
1
−
𝑎
𝑢
𝑡
𝑜
forms
(
𝑢
𝑖
)
)
]
R
(P)=
k+1
1
	​

i=0
∑
k
	​

[
1+ln(1+in_deg(u
i
	​

))
1+ln(1+out_deg
dom
	​

(u
i
	​

))
	​

⋅I(in_deg(u
i
	​

)≤θ
util
	​

)⋅(1−auto
forms
	​

(u
i
	​

))]
	​


Onde 
𝑎
𝑢
𝑡
𝑜
forms
(
𝑢
𝑖
)
=
1
auto
forms
	​

(u
i
	​

)=1 descarta automaticamente o ruído dos blocos WEBUTIL.* e utilitários visuais genéricos (DO_NOTA, DO_ALERTA, SET_WINDOW_PROPERTY isolado).

D) Tupla de Ordem 
𝑂
step
(
𝑃
,
𝑖
)
O
step
	​

(P,i)

Idêntica ao C#, garantindo ordenação unificada entre ambos os ecossistemas:

𝑂
step
(
𝑃
,
𝑖
)
=
(
𝑤
𝑎
𝑣
𝑒
(
𝑢
𝑖
)
,
𝑖
,
𝑠
𝑒
𝑞
local
(
𝑒
𝑖
)
,
𝐷
𝑀
𝐿
intra
(
𝑢
𝑖
)
)
∈
𝑁
4
O
step
	​

(P,i)=(wave(u
i
	​

),i,seq
local
	​

(e
i
	​

),DML
intra
	​

(u
i
	​

))∈N
4
4. Mapeamento Completo de Todos os Operadores Condicionais de Oracle Forms / PL-SQL

Todo desvio explícito ou implícito presente nos 249 arquivos .sql de metadados_sihosp é capturado pelas 10 regras de extração abaixo:

#	Construção PL/SQL & Oracle Forms	Exemplo Real em metadados_sihosp	Guarda Gerada em 
𝐺
(
𝑒
)
G(e) / Código Seguinte	Efeito em 
𝑏
𝑙
𝑜
𝑐
𝑘
(
𝑒
)
block(e) / Estado
1	Aborto RAISE FORM_TRIGGER_FAILURE e RETURN	IF :CA_ACESSO.seq_instituicao IS NULL THEN RAISE FORM_TRIGGER_FAILURE; END IF; (calogon.sql)
IF (recstat = 'NEW' or recstat = 'INSERT') THEN RETURN; END IF; (safa0001.sql)	Código seguinte herda a negação null-safe: :CA_ACESSO.seq_instituicao IS NOT NULL e !(recstat IN ('NEW','INSERT'))	Ramo THEN gera aresta terminal com block = 1
2	Guarda Pós-Built-in Check_Package_Failure / Form_Success	Go_Block(detail); Check_Package_Failure; Execute_Query; (safa0001.sql)	Execute_Query herda Form_Success == TRUE sobre Go_Block(detail)	Se NOT Form_Success: block = 1 (RAISE Form_Trigger_Failure)
3	Desvio IF / ELSIF / ELSE e CASE WHEN	Cascatas de negócio em censo.sql e calogon.sql	Ramo 
𝑗
j recebe 
¬
𝑐
1
∧
⋯
∧
¬
𝑐
𝑗
−
1
∧
𝑐
𝑗
¬c
1
	​

∧⋯∧¬c
j−1
	​

∧c
j
	​

 (respeitando OR x IS NULL na negação). Reconverge para [] após END IF; se sem RETURN/RAISE.	block = 0
4	Roteamento de Abas e Estado :SYSTEM.*	IF GET_CANVAS_PROPERTY('PASTA', TOPMOST_TAB_PAGE) = 'CABO' THEN PR_VERIFICA_CABO; GO_BLOCK('CABO'); (sgti0001.sql)
IF :SYSTEM.RECORD_STATUS IN ('NEW','INSERT') (shag0001.sql)	Injeta ActiveTab('PASTA') == 'CABO' ou :SYSTEM.RECORD_STATUS IN ('NEW','INSERT')	Atualiza ActiveBlock := 'CABO' em 
Σ
𝑖
Σ
i
	​

 para o EXECUTE_QUERY da linha seguinte!
5	Cursor Implícito SELECT ... INTO (Condicional Oculto!)	SELECT nom_pessoa INTO :GLOBAL.nom_instituicao FROM pessoa.pessoa WHERE ... (calogon.sql)	Linhas seguintes herdam obrigatoriamente COUNT(pessoa WHERE ...) == 1	Se sem bloco EXCEPTION absorvedor: falha por NO_DATA_FOUND/TOO_MANY_ROWS tem block = 1
6	Atributos de Cursor %FOUND, %NOTFOUND, %ROWCOUNT	OPEN cur; FETCH cur INTO v; IF (cur%found) THEN ... RAISE Form_Trigger_Failure; END IF; (safa0001.sql)	Traduz cur%found pela query do cursor: EXISTS(SELECT 1 FROM ITEM_AFASTAMENTO ...); pós-IF herda NOT EXISTS(...)!	Impede exclusão de mestre com filhos (block = 1 se existir detalhe)
7	Sub-blocos BEGIN ... EXCEPTION WHEN ... END; Absorvedores vs. Fatais	BEGIN SELECT ... EXCEPTION WHEN OTHERS THEN bFAMEMA := FALSE; END; (calogon.sql e censo.sql)	Se o EXCEPTION não dá RAISE/RETURN, o fluxo continua após o END; com pós-condição disjuntiva: (SucessoQuery) OR (FalhaQuery && bFAMEMA == FALSE)!	block = 0 se absorvido; block = 1 se contiver RAISE
8	Funções Condicionais SQL e Parâmetros de Banco	DECODE(seq_pessoa, 9041, 9039, seq_pessoa) = nInstituicao (calogon.sql), NVL, NVL2, COALESCE, fun_parametro('TRANCADO') (censo.sql)	Expande DECODE/NVL em predicado lógico explícito e registra DB_PARAM('TRANCADO') em 
𝐺
(
𝑒
)
G(e)	sat = 0.5 até cruzar com a tabela PARAMETRO
9	Confirmação Interativa (SHOW_ALERT / GET_ALERTA / GET_NOTA)	IF GET_ALERTA(..., 'Saber mais..') = ALERT_BUTTON1 THEN DELETE_RECORD; END IF; (shag0001.sql)	["UserAlertChoice('ALERTA_PADRAO') == ALERT_BUTTON1"]	Avaliado sempre com sat = 0.5 (decisão humana em runtime)
10	Laços PL/SQL (FOR r IN cur, WHILE, LOOP ... EXIT WHEN / CONTINUE WHEN)	FOR R1 IN C1 LOOP ... END LOOP; (censo.sql)	Corpo de FOR r IN C1 exige EXISTS(Query(C1)); instruções após EXIT WHEN c; ou CONTINUE WHEN c; dentro do laço herdam !(c)	0 (se cursor vazio, corpo não executa e fluxo segue após END LOOP)
faça um md com as especificações

Criei a especificação completa em SPEC_MAPEAMENTO_FLUXO_SIHOSP_PLSQL_FORMS.md, totalmente compatível e alinhada com SPEC_MAPEAMENTO_FLUXO_OO_IA_GRATUITA.md.

Estrutura consolidada no arquivo
Diagnóstico do Paradigma e Higienização (H01–H05): Regras exatas para limpar artefatos dos dumps .fmb 
→
→ .sql (prefixos binários residuais de 1 caractere, tabelas DIANA "<anonymous>"..., blocos comentados, associação de rótulos de trigger adjacentes e filtro auto_forms para WEBUTIL.* e Clear_All_Master_Details).
Tabela de Isomorfismo (C# OO 
↔
↔ Oracle Forms / PL-SQL): Equivalência bijetiva entre assemblies, classes/blocos de dados, partial class/fragmentos .sql, métodos/triggers, DTOs/:GLOBAL/:PARAMETER e polimorfismo/despacho 4GL.
Semântica PL/SQL (R01–R06) e Catálogo das 10 Famílias Condicionais: Negação null-safe trivalente do Oracle, RAISE FORM_TRIGGER_FAILURE, Check_Package_Failure, rastreamento de foco GO_BLOCK 
→
→ EXECUTE_QUERY, cursores implícitos (SELECT INTO) e explícitos (%FOUND/%NOTFOUND), sub-blocos EXCEPTION absorvedores vs. fatais, DECODE/NVL/FUN_PARAMETRO e alertas SHOW_ALERT/GET_ALERTA.
Prompts Prontos (Fases 1 e 3), JSON Schema, Exemplo Few-Shot e Equações da Fase 2: Contrato completo de extração de 1 arquivo .sql por vez para modelos gratuitos e cálculo unificado de 
𝑀
SIHOSP
(
𝑃
)
=
𝐶
(
𝑃
)
⋅
𝑉
(
𝑃
)
⋅
𝑅
‾
(
𝑃
)
M
SIHOSP
	​

(P)=C(P)⋅V(P)⋅
R
(P) com costura entre módulos .sql e .NET via tabelas Oracle e Controle de Acesso (CA).
Como os 249 arquivos `.sql` foram extraídos diretamente de binários `.fmb`/`.rdf` em seções separadas por `-- ====...`, o extrator (ou pré-processador de chunks enviado à IA) **DEVE** aplicar estas 5 regras ao ler 1 arquivo por vez:
- **`H01` (Limpeza de Prefixo Binário Residual):** Remova o caractere isolado de controle/comprimento colado antes de palavras-chave no início do bloco (ex.: `vProcedure` $\to$ `PROCEDURE`, `2BEGIN` $\to$ `BEGIN`, `zBEGIN` $\to$ `BEGIN`, `XIF` $\to$ `IF`, `]if` $\to$ `if`, `)ON-CHECK-...` $\to$ `ON-CHECK-...`).
- **`H02` (Descarte de Tabelas de Símbolos Compilados):** Ignore blocos compostos apenas por tokens entre aspas gerados pelo compilador DIANA do Forms (ex.: `"<anonymous>"RECSTAT"STARTITM"...` ou `"CHECK_PACKAGE_FAILURE"FORM_SUCCESS"...`).
- **`H03` (Associação de Rótulos de Trigger Adjacentes):** Quando um bloco contiver apenas o cabeçalho da trigger (ex.: `ON-CHECK-DELETE-MASTER (TIPO_AFASTAMENTO)` ou `WHEN-CUSTOM-ITEM-EVENT (WEBUTIL.*)`), vincule esse nome como identificador da unidade PL/SQL imediatamente anterior/associada.
- **`H04` (Descarte Estrito de Código Comentado):** Remova blocos `/* ... */` e linhas `-- ...` **antes** de mapear chamadas (`CALL_FORM`, `LOGON`, `SELECT`), evitando extrair fluxos legados desativados.
- **`H05` (Marcação de Boilerplate `auto_forms`):** Marque `"is_auto_boilerplate": true` para os blocos padrão do `WEBUTIL` (`WebUtil_Core.ShowBeans`, `WEBUTIL_CORE.CustomEventHandler`, `WHEN-CUSTOM-ITEM-EVENT (WEBUTIL.*)`) e rotinas estruturais geradas pelo Forms Builder (`Clear_All_Master_Details`).
---
## 3. Tabela de Equivalência Isomórfica (`C# OO` $\leftrightarrow$ `Oracle Forms / PL-SQL`)
Esta equivalência garante que `M_CSHARP(P)` e `M_SIHOSP(P)` operem na **mesma escala matemática** e se conectem em um **Grafo Unificado** pelas tabelas Oracle e pelo Controle de Acesso (`CA`):
| Dimensão Estrutural | Modelo C# Orientado a Objetos | Modelo Equivalente `SIHOSP` (Oracle Forms / PL-SQL) |
| :--- | :--- | :--- |
| **Módulo / Binário** | `Assembly / DLL` | Arquivo `.sql` normalizado sem sufixo de versão/data (`shti0010_v3.sql` $\mapsto$ `SHTI0010`) ou `SCHEMA.PACKAGE` |
| **Agrupador Lógico** | `Namespace.Classe` | `MODULO.BLOCO_DADOS` (ex.: `SAFA0001.TIPO_AFASTAMENTO`), `MODULO.PROGRAM_UNITS` ou `MODULO.FORM_LEVEL` |
| **Fusão de Fragmentos** | `partial class` (`.cs` + `.Designer.cs`) | União de todos os blocos PL/SQL do `.sql` + rótulos de triggers + permissões da tela nos 3 CSVs do `CA` |
| **Nó Executável** | Método $m$ | **Unidade Executável $u$**: `PROCEDURE`/`FUNCTION`, Trigger nomeada, Bloco PL/SQL `BLK_#n` ou Procedure de Banco |
| **Transporte de Estado** | Campos, Parâmetros e DTOs (`obj.Prop`) | Bind variables `:BLOCO.ITEM`, `:GLOBAL.*`, `:PARAMETER.*` e estado `:SYSTEM.*` |
| **Despacho Dinâmico** | Polimorfismo (`interface` / `virtual` / `override`) | `CALL_FORM(:CA_OBJETO.cod_objeto)`, roteamento de abas `GET_CANVAS_PROPERTY(..., TOPMOST_TAB_PAGE)` e relações `Find_Relation` $\to$ `Query_Master_Details` |
| **Filtro `auto`** | `InitializeComponent`, `Dispose`, getters/setters | Boilerplate `WEBUTIL.*`, `Clear_All_Master_Details` e wrappers puramente visuais (`DO_NOTA`/`DO_ALERTA`) |
| **Anulação ($block=1$)** | `return` vazio em guarda, `throw`, `Rollback` | `RAISE FORM_TRIGGER_FAILURE`, falha em `Check_Package_Failure`, `RETURN` em guarda, violação `ON-CHECK-DELETE-MASTER` ou exceção não absorvida |
---
## 4. Regras Semânticas e Catálogo Completo de Operadores Condicionais PL/SQL & Forms
### 4.1. Regras Críticas de Lógica PL/SQL e Máquina de Estados Forms (`R01` a `R06`)
1. **`R01` (Negação *Null-Safe* em Lógica Trivalente Oracle):** Em PL/SQL, se `x` for `NULL`, tanto `x = 'S'` quanto `x <> 'S'` resultam em `UNKNOWN` (caindo no `ELSE`). Sempre negue comparações de variáveis anuláveis como `"(x <> 'S' OR x IS NULL)"` (ou `"NVL(x, '§') <> 'S'"`).
2. **`R02` (Negação de *Guard Clauses* do Forms):** Após `IF (cond) THEN RAISE FORM_TRIGGER_FAILURE; END IF;` ou `IF (cond) THEN RETURN; END IF;`, registre um bloqueio (`block: 1` ou saída antecipada) para `cond` e adicione a **negação null-safe** de `cond` em todas as chamadas e comandos seguintes do bloco.
3. **`R03` (Guarda Pós-Built-in `Check_Package_Failure`):** A chamada `Check_Package_Failure;` equivale a `IF NOT Form_Success THEN RAISE Form_Trigger_Failure; END IF;`. Todas as instruções abaixo herdam `"Form_Success == TRUE"`.
4. **`R04` (Rastreamento do Bloco em Foco `ActiveBlock`):** Ao encontrar `GO_BLOCK('NOME_BLOCO')` ou `GO_ITEM('NOME_BLOCO.ITEM')`, atualize o foco corrente para `'NOME_BLOCO'`. Assim, o `EXECUTE_QUERY`, `DELETE_RECORD` ou `COMMIT_FORM` subsequente será ligado exatamente ao bloco `'NOME_BLOCO'`.
5. **`R05` (`SELECT ... INTO` é um Operador Condicional Oculto):** Todo `SELECT col INTO var FROM T WHERE c` exige implicitamente `"COUNT(T WHERE c) == 1"` para avançar à linha seguinte; zero linhas desvia para `NO_DATA_FOUND` e múltiplas linhas para `TOO_MANY_ROWS`.
6. **`R06` (Sub-blocos `BEGIN ... EXCEPTION ... END;` Absorvedores vs. Fatais):**
   - Se o bloco `EXCEPTION WHEN ...` **não** contém `RAISE`, `RAISE FORM_TRIGGER_FAILURE` nem `RETURN` (ex.: apenas atribui `bFAMEMA := FALSE;` ou valor default), o erro é **absorvido** e o código após `END;` continua executando normalmente!
   - Se contiver `RAISE` / `RAISE FORM_TRIGGER_FAILURE`, marque `block: 1`.
### 4.2. Tabela Normativa dos 10 Grupos de Operadores Condicionais (`SIHOSP`)
| # | Categoria PL/SQL & Forms | Construção no Código `.sql` | Como Gravar em `guards` ($G(e)$) | `block` / Efeitos `post_conditions` |
| :- | :--- | :--- | :--- | :--- |
| **1** | **Abortos Nativos Forms** | `IF c THEN RAISE FORM_TRIGGER_FAILURE; END IF;`<br>`IF c THEN RETURN; END IF;`<br>`EXIT_FORM(NO_VALIDATE);` | Ramo de aborto: `["c"]`.<br>Linhas seguintes no bloco herdam `["NOT_NULLSAFE(c)"]`. | `RAISE FORM_TRIGGER_FAILURE` $\to$ `block: 1`.<br>`EXIT_FORM` encerra o módulo atual. |
| **2** | **Status de Execução Forms** | `Check_Package_Failure;`<br>`IF NOT Form_Success THEN ...`<br>`IF FORM_FAILURE / FORM_FATAL THEN ...` | Instruções seguintes herdam `["Form_Success == TRUE"]`. | Falha $\to$ `block: 1`. |
| **3** | **Desvios `IF / ELSIF / ELSE` e `CASE`** | `IF c1 THEN A; ELSIF c2 THEN B; ELSE D; END IF;`<br>`CASE x WHEN v1 THEN A; ELSE B; END CASE;` | `A`: `["c1"]`<br>`B`: `["NOT_NULLSAFE(c1)", "c2"]`<br>`D`: `["NOT_NULLSAFE(c1)", "NOT_NULLSAFE(c2)"]`<br>Pós-`END IF` sem `RETURN`/`RAISE`: reconverge para `[]`. | `block: 0` |
| **4** | **Roteamento de Abas e Variáveis `:SYSTEM.*`** | `GET_CANVAS_PROPERTY('PASTA', TOPMOST_TAB_PAGE) = 'ABA'`<br>`:SYSTEM.TAB_NEW_PAGE`<br>`:SYSTEM.RECORD_STATUS IN ('NEW','INSERT','CHANGED')`<br>`:SYSTEM.CURSOR_BLOCK`, `:SYSTEM.MODE` | `["ActiveTab('PASTA') == 'ABA'"]`<br>`[":SYSTEM.RECORD_STATUS IN ('NEW','INSERT')"]` | Combinado com `GO_BLOCK('B')`, define `ActiveBlock = 'B'` em `post_conditions`. |
| **5** | **Cursor Implícito (`SELECT INTO`)** | `SELECT c INTO :GLOBAL.x FROM T WHERE p;` | Instruções seguintes herdam `["COUNT(T WHERE p) == 1"]`. | Sem `EXCEPTION` absorvedor: `block: 1` se `COUNT != 1`; grava `:GLOBAL.x` em `post_conditions`. |
| **6** | **Atributos de Cursor Explícito e `SQL%`** | `CURSOR%FOUND`, `CURSOR%NOTFOUND`, `CURSOR%ROWCOUNT`<br>`SQL%FOUND`, `SQL%NOTFOUND`, `SQL%ROWCOUNT` | Substitua pelo predicado da query do cursor: `cur%FOUND` $\to$ `"EXISTS(Query(cur))"`; `cur%NOTFOUND` $\to$ `"NOT EXISTS(Query(cur))"`. | Em `ON-CHECK-DELETE-MASTER`: se `cur%FOUND` dispara `RAISE` $\implies$ `block: 1`. |
| **7** | **Sub-blocos `BEGIN ... EXCEPTION WHEN ... END;`** | `BEGIN S1; EXCEPTION WHEN NO_DATA_FOUND THEN S2; WHEN OTHERS THEN S3; END;` | `S2`: `["NO_DATA_FOUND_IN(S1)"]`<br>`S3`: `["OTHER_ERROR_IN(S1)"]` | Se sem `RAISE`: reconverge após `END;` (`block: 0`) com união disjuntiva dos estados de `S1`/`S2`/`S3`. Se com `RAISE`: `block: 1`. |
| **8** | **Funções Condicionais SQL e Parâmetros Dinâmicos** | `DECODE(col, v1, r1, def)`<br>`NVL(a, b)`, `NVL2(a, r1, r2)`, `COALESCE`, `NULLIF`, `LNNVL`<br>`IN`, `NOT IN`, `BETWEEN`, `LIKE`<br>`FUN_PARAMETRO('CHAVE')`, `FUN_CA_PARAMETRO('CHAVE')` | Expanda `DECODE`/`NVL` como expressão condicional explícita e inclua `"DB_PARAM('CHAVE') == valor_esperado"` em `guards`. *(Cuidado: `x NOT IN (a, b)` exige `a IS NOT NULL AND b IS NOT NULL`)*. | Avaliado com `sat = 0.5` até cruzamento com a tabela `PARAMETRO`. |
| **9** | **Alertas e Decisão Humana (`SHOW_ALERT`)** | `SHOW_ALERT('ALERTA') = ALERT_BUTTON1`<br>`GET_ALERTA(msg, op1, op2) = ALERT_BUTTON1`<br>`GET_NOTA(...) = ALERT_BUTTON1` | `["UserAlertChoice('ALERTA') == ALERT_BUTTON1"]` | Sempre `sat = 0.5` (confirmação interativa do operador). |
| **10** | **Laços PL/SQL (`FOR`, `WHILE`, `LOOP`)** | `FOR r IN cur LOOP S; END LOOP;`<br>`FOR i IN a..b LOOP S; END LOOP;`<br>`WHILE c LOOP S; END LOOP;`<br>`EXIT WHEN c;` / `CONTINUE WHEN c;` | `FOR r IN cur`: `S` exige `["EXISTS(Query(cur))"]`.<br>`FOR i IN a..b`: exige `["a <= b"]`.<br>`WHILE c`: exige `["c"]`.<br>Código abaixo de `EXIT WHEN c;` ou `CONTINUE WHEN c;` na iteração herda `["NOT_NULLSAFE(c)"]`. | `block: 0` |
---
## 5. Prompt Operacional da Fase 1 (Extração 1 Arquivo `.sql` por Vez)
Use o prompt abaixo como **System Prompt** ao entregar cada arquivo `.sql` de `metadados_sihosp` ao modelo gratuito:
```markdown
Você é um Analisador Estático Especialista em Oracle Forms 10g, Oracle Reports e PL/SQL (ecossistema SIHOSP).
Sua tarefa é ler O ÚNICO ARQUIVO .sql fornecido e retornar EXCLUSIVAMENTE um objeto JSON válido seguindo o schema definido, sem texto fora do JSON.
REGRAS OBRIGATÓRIAS DE EXTRAÇÃO:
1. HIGIENIZAÇÃO:
   - Ignore comentários (/* ... */ e -- ...) e tabelas de símbolos entre aspas ("<anonymous>"...).
   - Limpe prefixos residuais de 1 caractere colados antes de BEGIN, DECLARE, PROCEDURE, FUNCTION, IF ou nomes de triggers.
   - Marque `is_auto_boilerplate: true` para blocos WEBUTIL.* e Clear_All_Master_Details.
2. FLUXO E OPERADORES CONDICIONAIS:
   - Se encontrar `IF (c) THEN RAISE FORM_TRIGGER_FAILURE;` ou `RETURN;`, crie um item em `early_blocks` (`block: 1`) com `[c]` e adicione a negação null-safe `"(NOT (c) OR campos_nulos)"` nas chamadas subsequentes.