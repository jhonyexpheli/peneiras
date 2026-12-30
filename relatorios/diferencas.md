# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-30 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-28 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,27 | 2026-12-28 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 25 | 1 |
| Liquidez diária (R$) | 371 | 3,5% | 128 | 20 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 5 | 4 |
| Valor de mercado (R$) | 582 | 0,0% | 25 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 238 | 8,2% | 11,6% | 142 |
| 2 meses so dias com negocio | 238 | 8,2% | 11,6% | 140 |
| 21 pregoes | 238 | -3,3% | 3,6% | 20 |
| 42 pregoes | 238 | 18,2% | 19,6% | 175 |
| 63 pregoes | 238 | 40,0% | 40,9% | 211 |

### O que muda no resultado do método

Ranqueados: 105 antes, 105 depois. Entraram 0, saíram 0, continuaram 105.

**Top 20**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | VIVA3 | VIVA3 |
| 7 | BMGB4 | FESA4 |
| 8 | GMAT3 | BMGB4 |
| 9 | FESA4 | GMAT3 |
| 10 | JHSF3 | JHSF3 |
| 11 | ABCB4 | BBDC4 |
| 12 | ALOS3 | ALOS3 |
| 13 | VULC3 | VULC3 |
| 14 | BLAU3 | BLAU3 |
| 15 | GOAU4 | GOAU4 |
| 16 | SYNE3 | SYNE3 |
| 17 | GGBR4 | GGBR4 |
| 18 | VALE3 | VALE3 |
| 19 | POMO4 | POMO4 |
| 20 | BBDC4 | ABCB4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: AZEV3 13,80 → 10,05 (-27%); MGLU3 10,07 → 8,08 (-20%); DOTZ3 5,57 → 6,33 (14%); COCE3 30,80 → 34,99 (14%); MRSA6B 46,00 → 51,00 (11%); MRSA5B 49,79 → 55,00 (10%); AZEV4 0,68 → 0,61 (-10%); HOOT4 7,07 → 7,79 (10%)

**Liquidez diária (R$)**: FIEI3 24 → 121 (400%); CALI3 1.728 → 4.321 (150%); MRSA6B 219 → 462 (111%); MRSA5B 237 → 499 (110%); RPAD6 207 → 0 (-100%); COCE3 1.779 → 3.043 (71%); GFSA3 344.306 → 555.481 (61%); PATI4 295 → 456 (55%)

**Volatilidade 1 ano (%)**: CGRA4 30,3 → 26,0 (-14%); BRAP3 26,6 → 25,3 (-5%); MGLU3 77,9 → 81,1 (4%); CBAV3 18,3 → 17,6 (-4%); BRAP4 30,7 → 30,0 (-2%); SUZB3 31,1 → 30,6 (-2%); PNVL3 38,5 → 37,9 (-2%); ALPA3 51,1 → 50,3 (-1%)

**Maior queda 1 ano (%)**: BAUH4 -24,1 → -1,7 (-93%); GOAU3 -33,0 → -23,7 (-28%); GOAU4 -34,8 → -25,7 (-26%); CALI3 -17,4 → -21,2 (22%); CGRA3 -28,2 → -30,5 (8%); CGRA4 -27,4 → -28,6 (4%); NEXP3 -52,8 → -54,5 (3%); ENMT3 -52,8 → -53,9 (2%)

**Valor de mercado (R$)**: AZEV3 1,53 bi → 1,12 bi (-27%); MGLU3 7,81 bi → 6,27 bi (-20%); DOTZ3 74,2 mi → 84,3 mi (14%); COCE3 2,10 bi → 2,38 bi (14%); MRSA6B 18,58 bi → 20,59 bi (11%); MRSA5B 19,05 bi → 21,04 bi (10%); AZEV4 75,6 mi → 67,8 mi (-10%); HOOT4 55,8 mi → 61,5 mi (10%)

## Peneira FIIs

Universo: 582 antes, 582 depois (582 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 582 | 0,0% | 18 | 0 |
| Liquidez diária (R$) | 357 | 2,0% | 70 | 13 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 346 | 0,0% | 1 | 0 |
| DY 12 meses (%) | 384 | 0,2% | 12 | 1 |
| P/VP | 467 | 0,1% | 15 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 195 | -4,5% | 6,9% | 48 |
| 2 meses so dias com negocio | 195 | -4,4% | 7,4% | 59 |
| 21 pregoes | 195 | -9,5% | 16,4% | 131 |
| 42 pregoes | 195 | -2,0% | 2,5% | 5 |
| 63 pregoes | 195 | -2,2% | 9,3% | 92 |

### O que muda no resultado do método

Ranqueados: 59 antes, 59 depois. Entraram 0, saíram 0, continuaram 59.

**Top 13 fof**: 13 de 13 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | JSAF11 | JSAF11 |
| 3 | CPTS11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | XPSF11 | XPSF11 |
| 6 | HFOF11 | HFOF11 |
| 7 | GARE11 | KFOF11 |
| 8 | KFOF11 | GARE11 |
| 9 | RINV11 | RINV11 |
| 10 | SNEL11 | SNEL11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SNME11 | SNME11 |

**Top 20 papel**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | RZAK11 |
| 3 | VGIR11 | VRTA11 |
| 4 | VRTA11 | VGIR11 |
| 5 | IRIM11 | IRIM11 |
| 6 | BTCI11 | BTCI11 |
| 7 | PORD11 | PORD11 |
| 8 | RBRY11 | RBRY11 |
| 9 | CLIN11 | CLIN11 |
| 10 | KCRE11 | KCRE11 |
| 11 | XPCI11 | XPCI11 |
| 12 | HGCR11 | HGCR11 |
| 13 | HREC11 | HREC11 |
| 14 | KNIP11 | KNIP11 |
| 15 | KNHY11 | KNHY11 |
| 16 | MCCI11 | MCCI11 |
| 17 | MXRF11 | KNUQ11 |
| 18 | KNSC11 | MXRF11 |
| 19 | AFHI11 | AFHI11 |
| 20 | KNUQ11 | KNSC11 |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | TVRI11 |
| 5 | JSRE11 | JSRE11 |
| 6 | RCRB11 | RCRB11 |
| 7 | RBRP11 | RBRP11 |
| 8 | FATN11 | FATN11 |
| 9 | PLAG11 | PLAG11 |
| 10 | VILG11 | VILG11 |
| 11 | AJFI11 | TJKB11 |
| 12 | XPLG11 | AJFI11 |
| 13 | TJKB11 | XPLG11 |
| 14 | BRCO11 | BRCO11 |
| 15 | KNHF11 | KNHF11 |
| 16 | CPSH11 | CPSH11 |
| 17 | LVBI11 | LVBI11 |
| 18 | HGRE11 | HGRE11 |
| 19 | HGBS11 | HGBS11 |
| 20 | HGRU11 | HGRU11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: LPLP11 227,40 → 185,00 (-19%); XLPR11 61,20 → 69,99 (14%); AROA11 1,23 → 1,40 (14%); HGAG11 15,00 → 13,00 (-13%); KNRE11 0,16 → 0,18 (12%); RECD11 5,61 → 5,00 (-11%); CJCT11 89,48 → 98,98 (11%); XPCM11 6,78 → 6,10 (-10%)

**Liquidez diária (R$)**: IVBP11 220.028 → 677.527 (208%); AURB11 130.657 → 254.417 (95%); HRDF11 2.275 → 766 (-66%); BFCC11 5 → 8 (50%); RSPD11 9.965 → 14.496 (45%); RECD11 1.979 → 2.819 (42%); DAMT11 256 → 159 (-38%); BGRB11 9.268 → 12.783 (38%)

**Volatilidade 1 ano (%)**: TJKB11 19,1 → 17,9 (-6%); XPCM11 35,4 → 37,0 (4%); XLPR11 46,4 → 48,4 (4%); CJCT11 33,7 → 35,1 (4%); EMET11 71,8 → 68,9 (-4%); AZPL11 7,3 → 7,6 (4%); FIIB11 12,7 → 13,1 (3%); BTHI11 26,5 → 25,7 (-3%)

**Maior queda 1 ano (%)**: XPCM11 -31,0 → -35,9 (16%); ZAVI11 -19,3 → -20,2 (4%); FVPQ11 -49,5 → -51,3 (4%); FIIP11 -26,6 → -25,6 (-4%); RBIR11 -36,5 → -37,4 (2%); HGAG11 -58,9 → -57,8 (-2%); RECD11 -44,0 → -44,4 (1%); SPTW11 -49,5 → -49,7 (1%)

**DY 12 meses (%)**: VVMR11 0,26 → 0,20 (-24%); LPLP11 34,62 → 41,40 (20%); NEWU11 5,60 → 6,53 (17%); XLPR11 10,93 → 9,56 (-13%); RECD11 16,27 → 18,25 (12%); AROA11 7,28 → 6,40 (-12%); KNRE11 0,77 → 0,69 (-10%); CJCT11 3,65 → 3,30 (-10%)

**P/VP**: LPLP11 0,89 → 0,72 (-19%); AROA11 1,30 → 1,48 (14%); HGAG11 0,64 → 0,55 (-13%); KNRE11 0,47 → 0,53 (12%); CJCT11 1,11 → 1,23 (11%); XPCM11 0,42 → 0,38 (-10%); EMET11 1,00 → 1,10 (10%); VVRI11 0,84 → 0,78 (-8%)

