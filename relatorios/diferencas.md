# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-24 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-22 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,27 | 2026-12-22 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,2% | 24 | 1 |
| Liquidez diária (R$) | 372 | 2,5% | 95 | 14 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 6 | 1 |
| Valor de mercado (R$) | 582 | 0,1% | 24 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 240 | 6,1% | 10,3% | 122 |
| 2 meses so dias com negocio | 240 | 6,1% | 10,3% | 122 |
| 21 pregoes | 240 | -1,7% | 2,5% | 13 |
| 42 pregoes | 240 | 24,3% | 25,0% | 199 |
| 63 pregoes | 240 | 35,2% | 35,8% | 215 |

### O que muda no resultado do método

Ranqueados: 105 antes, 105 depois. Entraram 0, saíram 0, continuaram 105.

**Top 20**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | VIVA3 | VIVA3 |
| 7 | BMGB4 | GMAT3 |
| 8 | FESA4 | JHSF3 |
| 9 | JHSF3 | FESA4 |
| 10 | GMAT3 | BMGB4 |
| 11 | ALOS3 | ALOS3 |
| 12 | ABCB4 | VULC3 |
| 13 | BLAU3 | BLAU3 |
| 14 | VULC3 | GOAU4 |
| 15 | GOAU4 | ABCB4 |
| 16 | GGBR4 | GGBR4 |
| 17 | SYNE3 | SYNE3 |
| 18 | BRBI11 | VALE3 |
| 19 | VALE3 | BBDC4 (novo) |
| 20 | POMO4 | WIZC3 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: OSXB3 0,49 → 0,28 (-43%); ESTR4 1,50 → 1,79 (19%); AZEV3 14,51 → 17,22 (19%); JFEN3 2,73 → 3,10 (14%); PGMN3 2,75 → 2,40 (-13%); ETER3 3,45 → 3,86 (12%); WIZC3 6,32 → 5,59 (-12%); CEAB3 7,90 → 7,00 (-11%)

**Liquidez diária (R$)**: COCE3 412 → 1.345 (227%); PEAB3 1.111 → 1.711 (54%); EQPA7 67 → 31 (-54%); PATI4 632 → 295 (-53%); EQPA5 66 → 33 (-50%); RPAD3 112 → 152 (36%); EKTR4 10.315 → 6.807 (-34%); DOHL4 5.141 → 6.763 (32%)

**Volatilidade 1 ano (%)**: ETER3 37,1 → 38,8 (5%); WIZC3 40,1 → 41,9 (4%); CEEB3 28,4 → 27,2 (-4%); INTB3 44,4 → 43,0 (-3%); EALT4 32,0 → 32,6 (2%); PGMN3 54,3 → 55,4 (2%); MOTV3 31,4 → 30,8 (-2%); KLBN3 25,9 → 25,4 (-2%)

**Maior queda 1 ano (%)**: OSXB3 -57,9 → -87,7 (51%); PEAB3 -21,0 → -25,0 (19%); CGRA3 -40,7 → -37,0 (-9%); DEXP4 -29,0 → -27,1 (-6%); ALPA4 -44,0 → -46,5 (6%); CGRA4 -38,0 → -35,9 (-6%); WIZC3 -44,2 → -45,6 (3%); DEXP3 -27,8 → -27,0 (-3%)

**Valor de mercado (R$)**: OSXB3 1,5 mi → 881.451 (-43%); ESTR4 13,3 mi → 15,9 mi (19%); AZEV3 1,61 bi → 1,92 bi (19%); JFEN3 7,0 mi → 7,9 mi (14%); PGMN3 1,99 bi → 1,74 bi (-13%); ETER3 213,1 mi → 238,5 mi (12%); WIZC3 1,01 bi → 893,9 mi (-12%); CEAB3 2,44 bi → 2,16 bi (-11%)

## Peneira FIIs

Universo: 581 antes, 581 depois (581 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 581 | 0,0% | 20 | 1 |
| Liquidez diária (R$) | 355 | 0,8% | 40 | 14 |
| Volatilidade 1 ano (%) | 315 | 0,2% | 3 | 0 |
| Maior queda 1 ano (%) | 343 | 0,0% | 2 | 0 |
| DY 12 meses (%) | 383 | 0,3% | 13 | 1 |
| P/VP | 468 | 0,2% | 19 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 195 | -5,0% | 7,9% | 68 |
| 2 meses so dias com negocio | 195 | -4,5% | 7,9% | 70 |
| 21 pregoes | 195 | -9,2% | 15,6% | 131 |
| 42 pregoes | 195 | -0,2% | 0,8% | 7 |
| 63 pregoes | 195 | -2,4% | 8,9% | 87 |

### O que muda no resultado do método

Ranqueados: 60 antes, 60 depois. Entraram 0, saíram 0, continuaram 60.

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | JSAF11 |
| 2 | JSAF11 | PSEC11 |
| 3 | CPTS11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | HFOF11 | XPSF11 |
| 6 | XPSF11 | HFOF11 |
| 7 | BCIA11 | BCIA11 |
| 8 | KFOF11 | GARE11 |
| 9 | GARE11 | KFOF11 |
| 10 | SNEL11 | RINV11 |
| 11 | RINV11 | SNEL11 |
| 12 | HGBL11 | HGBL11 |
| 13 | RZLC11 | RZLC11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | RZAK11 | RZAK11 |
| 2 | HSAF11 | HSAF11 |
| 3 | VRTA11 | VRTA11 |
| 4 | IRIM11 | IRIM11 |
| 5 | VGIR11 | VGIR11 |
| 6 | PORD11 | PORD11 |
| 7 | RBRY11 | RBRY11 |
| 8 | BTCI11 | BTCI11 |
| 9 | CLIN11 | CLIN11 |
| 10 | KCRE11 | KCRE11 |
| 11 | XPCI11 | XPCI11 |
| 12 | HGCR11 | HGCR11 |
| 13 | KNIP11 | HREC11 |
| 14 | HREC11 | KNHY11 |
| 15 | KNHY11 | KNIP11 |
| 16 | MCCI11 | MCCI11 |
| 17 | KNSC11 | KNSC11 |
| 18 | MXRF11 | KNUQ11 |
| 19 | AFHI11 | MXRF11 |
| 20 | KNUQ11 | AFHI11 |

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
| 8 | PLAG11 | FATN11 |
| 9 | VILG11 | PLAG11 |
| 10 | FATN11 | VILG11 |
| 11 | AJFI11 | AJFI11 |
| 12 | TJKB11 | XPLG11 |
| 13 | XPLG11 | TJKB11 |
| 14 | HGRE11 | BRCO11 |
| 15 | KNHF11 | KNHF11 |
| 16 | CPSH11 | CPSH11 |
| 17 | BRCO11 | LVBI11 |
| 18 | HGRU11 | HGRE11 |
| 19 | LVBI11 | HGRU11 |
| 20 | PMLL11 | PMLL11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: PLRI11 5,12 → 6,99 (37%); KOPA11 136,11 → 149,90 (10%); MFII11 25,98 → 28,57 (10%); FYTO11 7,05 → 7,67 (9%); EDGA11 14,00 → 15,10 (8%); DAMA11 4,25 → 3,96 (-7%); JSCR11 7,22 → 7,70 (7%); PRSV11 27,00 → 25,23 (-7%)

**Liquidez diária (R$)**: RBTS11 70 → 0 (-100%); JGPX11 102.201 → 0 (-100%); PLAG11 515.457 → 799.438 (55%); FLCR11 116.560 → 171.193 (47%); CPOF11 20,0 mi → 26,5 mi (32%);  87 → 114 (31%); VXXV11 22,3 mi → 29,0 mi (30%); PDBM11 928 → 1.160 (25%)

**Volatilidade 1 ano (%)**: FYTO11 15,8 → 17,9 (14%); ZAVI11 25,5 → 23,1 (-10%); KOPA11 42,9 → 40,0 (-7%); HGBL11 19,6 → 20,5 (5%); JSCR11 22,2 → 23,1 (4%); VCRI11 17,8 → 18,5 (4%); ICRI11 20,8 → 21,4 (3%); MFII11 40,0 → 41,2 (3%)

**Maior queda 1 ano (%)**: ZAVI11 -22,5 → -19,3 (-14%); TJKB11 -12,6 → -11,0 (-13%); RSPD11 -33,9 → -35,5 (5%); KNRE11 -56,8 → -59,5 (5%); BLCA11 -20,0 → -20,8 (4%); HGAG11 -60,7 → -58,9 (-3%); FVPQ11 -48,6 → -49,8 (2%); TORD11 -55,9 → -56,4 (1%)

**DY 12 meses (%)**: PLRI11 12,07 → 8,84 (-27%); MFII11 32,56 → 29,61 (-9%); FYTO11 17,02 → 15,65 (-8%); EDGA11 5,60 → 5,19 (-7%); DAMA11 13,00 → 13,95 (7%); KNRE11 0,77 → 0,82 (6%); HUSC11 12,29 → 13,06 (6%); JSCR11 16,07 → 15,06 (-6%)

**P/VP**: PLRI11 0,45 → 0,62 (37%); KOPA11 0,14 → 0,15 (10%); MFII11 0,27 → 0,29 (10%); FYTO11 0,69 → 0,76 (9%); EDGA11 0,33 → 0,36 (8%); DAMA11 0,64 → 0,60 (-7%); JSCR11 0,76 → 0,81 (7%); PRSV11 0,31 → 0,29 (-7%)

