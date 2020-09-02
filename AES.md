```math
ax+b
```

O *Advanced Encryption Standard* (AES) [@AES-FIPS] é um padrão definido
pelo Instituto Nacional de Padrões e Tecnologia dos EUA (NIST) para
proteção criptográfica de dados eletrônicos. Ele foi definido em 2001,
após um longo processo aberto de padronização para substituição do *Data
Encryption Standard* (DES), datado dos anos 70. Ele é uma padronização
da família de cifradores de bloco Rijndael [@DaemenRijmen2002], baseados
em uma rede SPN. No algoritmo abaixo, $r$ é a rodada atual, $R$ é o
número de rodadas, $`k_0`$, $k_r$ e $k_{R}$ são as chaves das respectivas
rodadas.

$x$ (texto claro), $k_0, k_1, \ldots, k_R$ (subchaves) $y$ (texto
cifrado) $x \leftarrow \texttt{AddRoundKey}(x, k_0)$ $x \leftarrow$
`SubBytes`$(x)$ $x \leftarrow$ `ShiftRows`$(x)$ $x \leftarrow$
`MixColumns`$(x)$ $x \leftarrow$ `AddRoundKey`$(x, k_r)$ $x \leftarrow$
`SubBytes`$(x)$ $x \leftarrow$ `ShiftRows`$(x)$ $x \leftarrow$
`AddRoundKey`$(x, k_R)$ $y \leftarrow x$ $y$

**SubBytes.** Substituir cada byte do estado de acordo com uma $S$-box
($x_i \leftarrow S(x_i)$).

**ShiftRows.** As linhas da matriz sofrem deslocamentos cíclicos, salvo
a primeira linha. A segunda é deslocada uma célula para a esquerda, a
terceira, duas células para a esquerda, e a quarta, três células para a
esquerda.

**MixColumns.** Multiplicação de cada coluna do estado por uma matriz
involutória circulante MDS $MC=(2,3,1,1)$, ou seja, cada coluna $c_i$ do
estado é trocada pela coluna $m_i = (MC \times c_i)$. Essa multiplicação
é realizada interpretando os bytes que compõem o estado como polinômios
de um *corpo finito*
(Seção [\[sec:fundamentos\]](#sec:fundamentos){reference-type="ref"
reference="sec:fundamentos"}).

**AddRoundKey.** Adição em módulo 2 (ou uma operação lógica de ou
exclusivo, i.e. XOR) de cada bit do estado com cada bit correspondente
da chave da rodada atual.
