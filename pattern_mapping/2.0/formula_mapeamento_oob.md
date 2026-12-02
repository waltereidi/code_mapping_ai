
\[
ID(m)=H(DLL \parallel Versão \parallel Namespace.Classe \parallel Assinatura(m))
\]

## 2. Fórmula principal de mapeamento e viabilidade

Para qualquer caminho candidato:

\[
P=(m_0 \xrightarrow{e_1} m_1 \xrightarrow{e_2} \cdots \xrightarrow{e_k} m_k)
\]

A IA deve calcular o valor de mapeamento e viabilidade:

\[
\boxed{
M(P)=C(P)\cdot V(P)\cdot \overline{R}(P)
}
\]

Onde:

### 2.1. Consistência de ordem

\[
C(P)=
I\left(
\forall i\in\{1,\ldots,k\},
O(m_{i-1})\leq O(m_i)
\right)
\]

### 2.2. Viabilidade e estado acumulado

\[
\boxed{
V(P)=
\prod_{i=1}^{k}
\left[
\left(
\prod_{c\in G(e_i)\cup S_{gate}(m_i)}
sat(c)
\right)
\cdot
(1-block(e_i))
\right]
}
\]

### 2.3. Relevância estrutural média

\[
\boxed{
\overline{R}(P)=
\frac{1}{|P|}
\sum_{i=0}^{k}
\left[
\frac{1+out\_deg(m_i)}
{1+\ln(1+in\_deg(m_i))}
\cdot
I\left(in\_deg(m_i)\leq\theta_{util}\right)
\right]
}
\]

## 3. Índice de ordem dos métodos

O índice de ordem de cada nó é definido por:

\[
\boxed{
O(m)=
10^6\cdot wave(m)
+
10^4\cdot depth(m)
+
10^2\cdot call\_order_{local}(m)
+
DML\_rank(m)
}
\]

## 4. Definição dos termos

### 4.1. Identificação e ordem (O)

- \(wave(m)\in\mathbb{N}\): onda topológica global do módulo (menor onda = executa antes).
- \(depth(m)\in\mathbb{N}\): distância a partir do ponto de entrada (\(in\_deg=0\)).
- \(call\_order_{local}(m)\in\mathbb{N}\): posição sequencial da chamada dentro do método chamador.
- \(DML\_rank(m)\in\{0,1,2,3,4\}\):
  - 0 = sem banco;
  - 1 = INSERT;
  - 2 = SELECT;
  - 3 = UPDATE;
  - 4 = DELETE/relatório.
- \(I(\cdot)\in\{0,1\}\): vale 1 se a condição for verdadeira e 0 se for falsa.

### 4.2. Estado acumulado e bloqueios (V)

- \(G(e_i)\): conjunto de pré-condições (if/validações) na aresta \(e_i=(m_{i-1}\rightarrow m_i)\).
- \(S_{gate}(m_i)\): pré-requisitos de estado produzidos por outros fluxos (ex.: tabela/parâmetro que precisa existir antes).
- \(sat(c)\in\{0,0.5,1\}\):
  - 1 = condição comprovadamente atendida pelas etapas anteriores;
  - 0.5 = depende de preenchimento do usuário ou parâmetro não verificado;
  - 0 = condição violada.
- \(block(e_i)\in\{0,1\}\): vale 1 se houver retorno antecipado silencioso, exceção com rollback ativada ou módulo inativo; caso contrário, 0.

### 4.3. Filtro de ruído e relevância (R)

- \(in\_deg(m_i)\): grau de entrada no grafo agregado de chamadas.
- \(out\_deg(m_i)\): grau de saída no grafo agregado de chamadas
