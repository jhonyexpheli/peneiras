# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-23 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-21 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,29 | 2026-12-21 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 24 | 3 |
| Liquidez diária (R$) | 372 | 1,9% | 67 | 14 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 3 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 4 | 1 |
| Valor de mercado (R$) | 582 | 0,0% | 24 | 3 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 240 | 4,3% | 9,0% | 111 |
| 2 meses so dias com negocio | 240 | 4,3% | 9,0% | 112 |
| 21 pregoes | 240 | -1,7% | 1,9% | 7 |
| 42 pregoes | 240 | 23,1% | 23,8% | 199 |
| 63 pregoes | 240 | 32,6% | 33,9% | 209 |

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
| 6 | BMGB4 | VIVA3 |
| 7 | VIVA3 | BMGB4 |
| 8 | FESA4 | FESA4 |
| 9 | JHSF3 | JHSF3 |
| 10 | GMAT3 | GMAT3 |
| 11 | ALOS3 | ALOS3 |
| 12 | ABCB4 | ABCB4 |
| 13 | BLAU3 | BLAU3 |
| 14 | VULC3 | VULC3 |
| 15 | GOAU4 | GOAU4 |
| 16 | GGBR4 | GGBR4 |
| 17 | SYNE3 | SYNE3 |
| 18 | BRBI11 | BRBI11 |
| 19 | VALE3 | VALE3 |
| 20 | POMO4 | POMO4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: OSXB3 1,00 → 0,49 (-51%); JFEN3 2,13 → 2,73 (28%); GSHP3 3,60 → 2,76 (-23%); DTCY3 2,00 → 1,60 (-20%); AGXY3 0,16 → 0,14 (-12%); VIVR3 2,42 → 2,71 (12%); PFRM3 8,85 → 7,95 (-10%); NUTR3 2,64 → 2,88 (9%)

**Liquidez diária (R$)**: CASN3 22 → 0 (-100%); JFEN3 19.923 → 32.631 (64%); RPAD6 564 → 207 (-63%); COCE5 142.660 → 229.955 (61%); TXRX3 62 → 31 (-50%); RPAD3 219 → 112 (-49%); BRSR5 486 → 716 (47%); PATI3 1.100 → 1.500 (36%)

**Volatilidade 1 ano (%)**: CEBR5 27,3 → 24,8 (-9%); CGRA4 33,0 → 30,5 (-8%); JFEN3 80,8 → 84,9 (5%); PATI3 83,5 → 80,7 (-3%); PFRM3 42,7 → 44,1 (3%); SYNE3 40,9 → 39,9 (-3%); DTCY3 92,3 → 94,7 (3%); AGXY3 59,4 → 60,6 (2%)

**Maior queda 1 ano (%)**: GSHP3 -34,5 → -42,3 (22%); DTCY3 -40,7 → -45,8 (12%); NEXP3 -44,8 → -49,2 (10%); DEXP3 -29,7 → -27,8 (-7%); LPSB3 -55,7 → -53,0 (-5%); DXCO3 -48,3 → -50,2 (4%); RDOR3 -33,6 → -32,3 (-4%); RNEW4 -54,7 → -56,8 (4%)

**Valor de mercado (R$)**: OSXB3 3,1 mi → 1,5 mi (-51%); JFEN3 5,5 mi → 7,0 mi (28%); GSHP3 6,9 mi → 5,3 mi (-23%); DTCY3 51,9 mi → 41,5 mi (-20%); AGXY3 3,2 mi → 2,8 mi (-12%); VIVR3 11,8 mi → 13,2 mi (12%); PFRM3 1,10 bi → 984,3 mi (-10%); NUTR3 35,0 mi → 38,1 mi (9%)

## Peneira FIIs

Universo: 581 antes, 581 depois (581 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 581 | 0,0% | 7 | 0 |
| Liquidez diária (R$) | 357 | 0,7% | 47 | 17 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 345 | 0,0% | 3 | 2 |
| DY 12 meses (%) | 383 | 0,2% | 7 | 0 |
| P/VP | 468 | 0,1% | 6 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 196 | -4,5% | 8,2% | 75 |
| 2 meses so dias com negocio | 196 | -4,0% | 8,4% | 77 |
| 21 pregoes | 196 | -9,5% | 15,8% | 134 |
| 42 pregoes | 196 | -0,0% | 0,7% | 11 |
| 63 pregoes | 196 | -2,8% | 8,3% | 86 |

### O que muda no resultado do método

Ranqueados: 61 antes, 60 depois. Entraram 0, saíram 1, continuaram 60.

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| SEED11 | 14º (fof) | Liquidez média diária R$ 0 mi abaixo de R$ 0,5 mi |

**Top 15 fof**: 14 de 15 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | CPTS11 | JSAF11 |
| 3 | JSAF11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | XPSF11 | HFOF11 |
| 6 | HFOF11 | XPSF11 |
| 7 | KFOF11 | BCIA11 |
| 8 | BCIA11 | KFOF11 |
| 9 | GARE11 | GARE11 |
| 10 | RINV11 | SNEL11 |
| 11 | SNEL11 | RINV11 |
| 12 | HGBL11 | HGBL11 |
| 13 | RZLC11 | RZLC11 |
| 14 | SEED11 | SNME11 |
| 15 | SNME11 |  |

**Top 20 papel**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | RZAK11 | RZAK11 |
| 2 | VRTA11 | HSAF11 |
| 3 | HSAF11 | VRTA11 |
| 4 | IRIM11 | IRIM11 |
| 5 | VGIR11 | VGIR11 |
| 6 | BTCI11 | PORD11 |
| 7 | PORD11 | RBRY11 |
| 8 | RBRY11 | BTCI11 |
| 9 | CLIN11 | CLIN11 |
| 10 | KCRE11 | KCRE11 |
| 11 | XPCI11 | XPCI11 |
| 12 | HGCR11 | HGCR11 |
| 13 | HREC11 | KNIP11 |
| 14 | KNIP11 | HREC11 |
| 15 | KNSC11 | KNHY11 |
| 16 | MCCI11 | MCCI11 |
| 17 | KNHY11 | KNSC11 |
| 18 | MXRF11 | MXRF11 |
| 19 | KNUQ11 | AFHI11 |
| 20 | AFHI11 | KNUQ11 |

**Top 20 tijolo**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | TVRI11 |
| 5 | TVRI11 | JSRE11 |
| 6 | RCRB11 | RCRB11 |
| 7 | RBRP11 | RBRP11 |
| 8 | FATN11 | PLAG11 |
| 9 | VILG11 | VILG11 |
| 10 | PLAG11 | FATN11 |
| 11 | AJFI11 | AJFI11 |
| 12 | XPLG11 | TJKB11 |
| 13 | TJKB11 | XPLG11 |
| 14 | HGRE11 | HGRE11 |
| 15 | KNHF11 | KNHF11 |
| 16 | CPSH11 | CPSH11 |
| 17 | HGRU11 | BRCO11 |
| 18 | BRCO11 | HGRU11 |
| 19 | LVBI11 | LVBI11 |
| 20 | HGBS11 | PMLL11 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: VVRI11 5,50 → 6,39 (16%); EDGA11 16,60 → 14,00 (-16%); FISC11 69,15 → 60,00 (-13%); RBDS11 1,69 → 1,80 (7%); FPAB11 219,99 → 207,03 (-6%); VIML11 51,70 → 54,60 (6%); ONDA11 6,85 → 6,50 (-5%); URHF11 57,80 → 55,01 (-5%)

**Liquidez diária (R$)**: BTRU11 412.774 → 1,0 mi (146%); TSER11 3 → 0 (-100%); SEED11 1,9 mi → 0 (-100%); PDBM11 572 → 928 (62%); CPOF11 13,2 mi → 20,0 mi (51%); RZLC11 1,7 mi → 2,5 mi (48%); NEWL11 325.596 → 476.634 (46%); INHF11 271.985 → 147.989 (-46%)

**Volatilidade 1 ano (%)**: EDGA11 39,8 → 43,3 (9%); HLOG11 14,6 → 15,2 (4%); ANCR11 95,1 → 92,8 (-2%); FISC11 74,1 → 75,4 (2%); IBBP11 37,5 → 36,9 (-2%); SPXS11 18,5 → 18,8 (1%); BTCI11 19,4 → 19,6 (1%); PQDP11 19,4 → 19,1 (-1%)

**Maior queda 1 ano (%)**: VXXV11 -0,6 → -0,8 (40%); HLOG11 -10,2 → -13,9 (36%); TELM11 -11,8 → -11,2 (-5%); BLMG11 -29,6 → -30,7 (4%); ZAVI11 -21,8 → -22,5 (3%); KOPA11 -80,3 → -78,0 (-3%); HGBL11 -13,9 → -14,2 (2%); JFLL11 -39,4 → -40,1 (2%)

**DY 12 meses (%)**: EDGA11 4,74 → 5,60 (18%); FISC11 10,33 → 11,90 (15%); VVRI11 3,45 → 2,97 (-14%); FPAB11 11,19 → 11,89 (6%); ONDA11 15,45 → 16,28 (5%); VIML11 8,89 → 8,42 (-5%); URHF11 20,47 → 21,51 (5%); HLOG11 10,72 → 11,21 (5%)

**P/VP**: VVRI11 0,71 → 0,83 (16%); EDGA11 0,40 → 0,33 (-16%); FISC11 0,62 → 0,54 (-13%); RBDS11 0,07 → 0,07 (7%); FPAB11 0,61 → 0,58 (-6%); VIML11 0,41 → 0,44 (6%); URHF11 0,60 → 0,57 (-5%); SMRE11 0,55 → 0,57 (4%)

