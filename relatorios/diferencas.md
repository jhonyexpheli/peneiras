# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-04 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-02 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,23 | 2026-12-02 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,2% | 35 | 1 |
| Liquidez diária (R$) | 377 | 2,2% | 98 | 8 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 4 | 0 |
| Valor de mercado (R$) | 582 | 0,1% | 35 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 255 | -1,1% | 1,6% | 4 |
| 2 meses so dias com negocio | 255 | -1,1% | 1,6% | 4 |
| 21 pregoes | 255 | -1,2% | 2,1% | 13 |
| 42 pregoes | 255 | 29,4% | 30,1% | 222 |
| 63 pregoes | 255 | 17,3% | 20,9% | 200 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 0, saíram 0, continuaram 107.

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | MDIA3 | ALLD3 |
| 4 | ALLD3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | BMGB4 | BMGB4 |
| 7 | DEXP3 | DEXP3 |
| 8 | BLAU3 | FESA4 |
| 9 | FESA4 | GMAT3 |
| 10 | JHSF3 | VIVA3 |
| 11 | GMAT3 | BLAU3 |
| 12 | VIVA3 | JHSF3 |
| 13 | ABCB4 | ABCB4 |
| 14 | ALOS3 | ALOS3 |
| 15 | GOAU4 | GOAU4 |
| 16 | GGBR4 | GGBR4 |
| 17 | SYNE3 | SYNE3 |
| 18 | VALE3 | VALE3 |
| 19 | PFRM3 | DIRR3 (novo) |
| 20 | BBDC4 | PFRM3 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: TOKY3 6,05 → 4,43 (-27%); MAPT4 2,93 → 3,50 (19%); AALR3 0,53 → 0,48 (-9%); NUTR3 2,67 → 2,92 (9%); ENJU3 6,73 → 6,10 (-9%); WEST3 4,10 → 3,76 (-8%); OBTC3 5,43 → 5,01 (-8%); LJQQ3 1,32 → 1,22 (-8%)

**Liquidez diária (R$)**: DTCY3 251 → 26 (-89%); PEAB3 4.682 → 633 (-86%); CALI3 4.437 → 1.296 (-71%); GEPA3 319 → 481 (51%); ARND3 574 → 303 (-47%); USIM6 84 → 52 (-37%); COCE3 1.132 → 838 (-26%); MNDL3 4.905 → 3.817 (-22%)

**Volatilidade 1 ano (%)**: VBBR3 34,1 → 32,6 (-4%); REDE3 20,8 → 21,4 (3%); BHIA3 85,1 → 82,4 (-3%); CRPG5 57,2 → 55,8 (-2%); RAIL3 41,2 → 40,3 (-2%); LPSB3 54,4 → 53,7 (-1%); MNPR3 41,8 → 42,3 (1%); ENJU3 64,3 → 65,0 (1%)

**Maior queda 1 ano (%)**: EGIE3 -44,3 → -35,7 (-20%); CASH3 -37,4 → -41,3 (10%); OBTC3 -51,2 → -54,9 (7%); ALPA4 -33,8 → -35,8 (6%); BBSE3 -17,1 → -17,9 (5%); VULC3 -49,2 → -51,0 (4%); KLBN11 -23,8 → -24,7 (4%); FESA4 -45,3 → -46,7 (3%)

**Valor de mercado (R$)**: TOKY3 16,4 mi → 12,0 mi (-27%); MAPT4 2,7 mi → 3,2 mi (19%); AALR3 80,8 mi → 73,1 mi (-9%); NUTR3 35,4 mi → 38,7 mi (9%); ENJU3 138,0 mi → 125,1 mi (-9%); WEST3 45,6 mi → 41,8 mi (-8%); OBTC3 1,59 bi → 1,47 bi (-8%); LJQQ3 257,5 mi → 238,0 mi (-8%)

## Peneira FIIs

Universo: 576 antes, 579 depois (576 em comum; só na base nova: AUMT11, RBIC11, VIML11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 576 | 0,0% | 17 | 0 |
| Liquidez diária (R$) | 356 | 0,7% | 38 | 13 |
| Volatilidade 1 ano (%) | 320 | 0,1% | 2 | 0 |
| Maior queda 1 ano (%) | 345 | 0,0% | 5 | 3 |
| DY 12 meses (%) | 380 | 0,2% | 11 | 0 |
| P/VP | 467 | 0,1% | 16 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 201 | -6,5% | 16,6% | 136 |
| 2 meses so dias com negocio | 201 | -4,8% | 16,6% | 136 |
| 21 pregoes | 201 | -8,9% | 19,7% | 146 |
| 42 pregoes | 201 | -0,2% | 0,7% | 5 |
| 63 pregoes | 201 | -8,9% | 10,3% | 105 |

### O que muda no resultado do método

Ranqueados: 62 antes, 63 depois. Entraram 1, saíram 0, continuaram 62.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| AJFI11 | Liquidez média diária R$ 0,45 mi abaixo de R$ 0,5 mi | 11º (tijolo) |

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | PSEC11 |
| 2 | CPTS11 | JSAF11 |
| 3 | PSEC11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | BCIA11 | HFOF11 |
| 6 | HFOF11 | KFOF11 |
| 7 | KFOF11 | BCIA11 |
| 8 | GARE11 | GARE11 |
| 9 | RINV11 | SNEL11 |
| 10 | SNEL11 | RINV11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | SEED11 |
| 13 | SEED11 | RZLC11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | VCJR11 |
| 3 | VCJR11 | RZAK11 |
| 4 | RBRR11 | RBRR11 |
| 5 | VRTA11 | VRTA11 |
| 6 | RECR11 | HSAF11 |
| 7 | RBRY11 | RBRY11 |
| 8 | VGIR11 | PORD11 |
| 9 | HSAF11 | RECR11 |
| 10 | BTCI11 | VGIR11 |
| 11 | PORD11 | KCRE11 |
| 12 | KCRE11 | BTCI11 |
| 13 | XPCI11 | XPCI11 |
| 14 | ICRI11 | ICRI11 |
| 15 | CLIN11 | CLIN11 |
| 16 | KNHY11 | KNIP11 |
| 17 | KNIP11 | HGCR11 |
| 18 | HREC11 | KNHY11 |
| 19 | HGCR11 | HREC11 |
| 20 | KNUQ11 | KNSC11 (novo) |

**Top 20 tijolo**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | FAED11 | FAED11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | JSRE11 |
| 5 | JSRE11 | TVRI11 |
| 6 | HGRE11 | HGRE11 |
| 7 | RCRB11 | RCRB11 |
| 8 | VILG11 | VILG11 |
| 9 | RBRP11 | RBRP11 |
| 10 | FATN11 | FATN11 |
| 11 | TJKB11 | AJFI11 (novo) |
| 12 | HGRU11 | HGRU11 |
| 13 | BRCO11 | BRCO11 |
| 14 | KNHF11 | KNHF11 |
| 15 | CPSH11 | LVBI11 |
| 16 | LVBI11 | CPSH11 |
| 17 | XPLG11 | XPLG11 |
| 18 | PMLL11 | TJKB11 |
| 19 | HGBS11 | PMLL11 |
| 20 | HGLG11 | HGBS11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: BRIP11 400,50 → 449,00 (12%); BLCA11 93,73 → 83,99 (-10%); PRSV11 25,02 → 27,49 (10%); CJCT11 80,14 → 87,49 (9%); RBDS11 1,75 → 1,90 (9%); HOFC11 34,30 → 31,54 (-8%); BGRB11 130,00 → 120,00 (-8%); PLRI11 5,50 → 5,10 (-7%)

**Liquidez diária (R$)**: LPLP11 870 → 0 (-100%); HIRE11 17 → 0 (-100%); APXM11 41.716 → 0 (-100%); PDBM11 3 → 5 (95%); DVLP11 7.217 → 1.311 (-82%); RBTS11 397 → 95 (-76%); VHFA11 97.907 → 26.476 (-73%); XLPR11 20.635 → 13.358 (-35%)

**Volatilidade 1 ano (%)**: EGAF11 15,1 → 16,7 (11%); BLCA11 33,4 → 35,1 (5%); HSAF11 16,3 → 16,8 (4%); CJCT11 32,6 → 33,7 (3%); PCIP11 20,9 → 21,5 (3%); BTHI11 29,5 → 28,8 (-3%); RECT11 17,6 → 18,0 (3%); SAPI11 17,0 → 17,4 (2%)

**Maior queda 1 ano (%)**: PDBM11 -5,0 → -8,7 (74%); BLCA11 -14,7 → -20,0 (36%); EMET11 -33,1 → -26,0 (-21%); GSFI11 -10,4 → -12,0 (15%); EGAF11 -29,9 → -32,6 (9%); BBFO11 -20,7 → -21,6 (4%); GCRI11 -15,4 → -15,9 (3%); HGRE11 -16,5 → -16,9 (2%)

**DY 12 meses (%)**: BLCA11 10,46 → 11,67 (12%); CJCT11 3,96 → 3,62 (-8%); BGRB11 4,62 → 5,00 (8%); PLRI11 11,23 → 12,11 (8%); OCRE11 6,46 → 6,03 (-7%); BNFS11 18,60 → 19,77 (6%); CBOP11 8,72 → 9,26 (6%); RENV11 17,02 → 18,01 (6%)

**P/VP**: BRIP11 0,75 → 0,84 (12%); BLCA11 0,78 → 0,70 (-10%); PRSV11 0,28 → 0,30 (10%); CJCT11 0,99 → 1,08 (9%); RBDS11 0,07 → 0,08 (9%); HOFC11 0,56 → 0,52 (-8%); PLRI11 0,48 → 0,44 (-7%); EGAF11 0,74 → 0,69 (-7%)

