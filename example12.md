---
generator: pandoc
title: AES
viewport: 'width=device-width, initial-scale=1.0, user-scalable=yes'
---

O *Advanced Encryption Standard* (AES) []{.citation cites="AES-FIPS"} é
um padrão definido pelo Instituto Nacional de Padrões e Tecnologia dos
EUA (NIST) para proteção criptográfica de dados eletrônicos. Ele foi
definido em 2001, após um longo processo aberto de padronização para
substituição do *Data Encryption Standard* (DES), datado dos anos 70.
Ele é uma padronização da família de cifradores de bloco
Rijndael []{.citation cites="DaemenRijmen2002"}, baseados em uma rede
SPN. No algoritmo abaixo, [r]{.math .inline} é a rodada atual, [R]{.math
.inline} é o número de rodadas, [k_0]{.math .inline}, [k_r]{.math
.inline} e [k\_{R}]{.math .inline} são as chaves das respectivas
rodadas.

[x]{.math .inline} (texto claro), [k_0, k_1, \\ldots, k_R]{.math
.inline} (subchaves) [y]{.math .inline} (texto cifrado) [x \\leftarrow
\\texttt{AddRoundKey}(x, k_0)]{.math .inline} [x \\leftarrow]{.math
.inline} `SubBytes`[(x)]{.math .inline} [x \\leftarrow]{.math .inline}
`ShiftRows`[(x)]{.math .inline} [x \\leftarrow]{.math .inline}
`MixColumns`[(x)]{.math .inline} [x \\leftarrow]{.math .inline}
`AddRoundKey`[(x, k_r)]{.math .inline} [x \\leftarrow]{.math .inline}
`SubBytes`[(x)]{.math .inline} [x \\leftarrow]{.math .inline}
`ShiftRows`[(x)]{.math .inline} [x \\leftarrow]{.math .inline}
`AddRoundKey`[(x, k_R)]{.math .inline} [y \\leftarrow x]{.math .inline}
[y]{.math .inline}

**SubBytes.** Substituir cada byte do estado de acordo com uma [S]{.math
.inline}-box ([x_i \\leftarrow S(x_i)]{.math .inline}).

**ShiftRows.** As linhas da matriz sofrem deslocamentos cíclicos, salvo
a primeira linha. A segunda é deslocada uma célula para a esquerda, a
terceira, duas células para a esquerda, e a quarta, três células para a
esquerda.

**MixColumns.** Multiplicação de cada coluna do estado por uma matriz
involutória circulante MDS [MC=(2,3,1,1)]{.math .inline}, ou seja, cada
coluna [c_i]{.math .inline} do estado é trocada pela coluna [m_i = (MC
\\times c_i)]{.math .inline}. Essa multiplicação é realizada
interpretando os bytes que compõem o estado como polinômios de um *corpo
finito* (Seção [\[sec:fundamentos\]](#sec:fundamentos)).

**AddRoundKey.** Adição em módulo 2 (ou uma operação lógica de ou
exclusivo, i.e. XOR) de cada bit do estado com cada bit correspondente
da chave da rodada atual.
