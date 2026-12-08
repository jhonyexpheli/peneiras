# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-08 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-04 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,35 | 2026-12-04 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 34 | 0 |
| Liquidez diária (R$) | 378 | 1,9% | 76 | 12 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 11 | 0 |
| Valor de mercado (R$) | 582 | 0,1% | 34 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 253 | 0,9% | 3,2% | 15 |
| 2 meses so dias com negocio | 253 | 0,9% | 3,1% | 15 |
| 21 pregoes | 253 | -0,6% | 1,9% | 8 |
| 42 pregoes | 253 | 29,0% | 29,1% | 223 |
| 63 pregoes | 253 | 22,2% | 23,9% | 203 |

### O que muda no resultado do método

Ranqueados: 107 antes, 108 depois. Entraram 1, saíram 0, continuaram 107.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| EUCA4 | Liquidez média diária R$ 0,9 mi abaixo de R$ 1 mi | 6º  |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | BMGB4 | EUCA4 (novo) |
| 7 | DEXP3 | BMGB4 |
| 8 | GMAT3 | DEXP3 |
| 9 | VIVA3 | VIVA3 |
| 10 | JHSF3 | GMAT3 |
| 11 | ALOS3 | JHSF3 |
| 12 | BLAU3 | FESA4 |
| 13 | FESA4 | BLAU3 |
| 14 | GOAU4 | ALOS3 |
| 15 | ABCB4 | ABCB4 |
| 16 | SYNE3 | GOAU4 |
| 17 | BBDC4 | BBDC4 |
| 18 | GGBR4 | SYNE3 |
| 19 | POMO4 | GGBR4 |
| 20 | VULC3 | VULC3 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: RCSL4 0,51 → 0,43 (-16%); RNEW4 0,74 → 0,63 (-15%); NUTR3 3,40 → 2,90 (-15%); INEP3 1,17 → 1,02 (-13%); INEP4 1,18 → 1,03 (-13%); MGLU3 9,92 → 8,67 (-13%); RNEW3 0,77 → 0,68 (-12%); RCSL3 1,47 → 1,34 (-9%)

**Liquidez diária (R$)**: BRKM6 87 → 269 (209%); BRSR5 1.095 → 648 (-41%); CEEB3 14.733 → 20.741 (41%); WEST3 24.503 → 33.215 (36%); COCE3 838 → 557 (-34%); CGRA3 52.597 → 69.861 (33%); BMKS3 9.490 → 12.504 (32%); WHRL3 16.355 → 21.533 (32%)

**Volatilidade 1 ano (%)**: ENGI11 33,5 → 31,9 (-5%); SCAR3 40,6 → 39,1 (-4%); RNEW4 58,4 → 60,4 (4%); ENGI4 41,9 → 40,4 (-3%); CBAV3 20,5 → 19,9 (-3%); LOGN3 36,3 → 35,3 (-3%); RNEW3 55,2 → 56,6 (2%); INEP4 64,0 → 65,4 (2%)

**Maior queda 1 ano (%)**: LAND3 -22,0 → -24,6 (12%); RNEW4 -48,9 → -54,7 (12%); AGRO3 -26,7 → -29,7 (11%); FESA3 -33,1 → -36,1 (9%); WHRL3 -40,6 → -44,1 (9%); RNEW3 -45,5 → -49,3 (8%); HAGA4 -19,9 → -21,4 (7%); CEBR6 -20,8 → -22,2 (7%)

**Valor de mercado (R$)**: RCSL4 16,2 mi → 13,7 mi (-16%); RNEW4 362,5 mi → 308,6 mi (-15%); NUTR3 45,0 mi → 38,4 mi (-15%); INEP3 64,5 mi → 56,3 mi (-13%); INEP4 61,4 mi → 53,6 mi (-13%); MGLU3 7,70 bi → 6,73 bi (-13%); RNEW3 363,9 mi → 321,4 mi (-12%); RCSL3 46,8 mi → 42,6 mi (-9%)

## Peneira FIIs

Universo: 579 antes, 580 depois (579 em comum; só na base nova: ).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,0% | 18 | 2 |
| Liquidez diária (R$) | 355 | 1,0% | 42 | 9 |
| Volatilidade 1 ano (%) | 320 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 344 | 0,0% | 6 | 0 |
| DY 12 meses (%) | 382 | 0,2% | 15 | 2 |
| P/VP | 470 | 0,1% | 17 | 3 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 202 | -8,3% | 15,8% | 137 |
| 2 meses so dias com negocio | 202 | -6,7% | 15,9% | 137 |
| 21 pregoes | 202 | -11,1% | 20,9% | 153 |
| 42 pregoes | 202 | -0,8% | 1,0% | 2 |
| 63 pregoes | 202 | -8,3% | 10,2% | 107 |

### O que muda no resultado do método

Ranqueados: 63 antes, 63 depois. Entraram 0, saíram 0, continuaram 63.

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | JSAF11 | JSAF11 |
| 3 | CPTS11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | HFOF11 | HFOF11 |
| 6 | KFOF11 | KFOF11 |
| 7 | BCIA11 | BCIA11 |
| 8 | GARE11 | GARE11 |
| 9 | RINV11 | RINV11 |
| 10 | SNEL11 | SNEL11 |
| 11 | HGBL11 | HGBL11 |
| 12 | SEED11 | SEED11 |
| 13 | RZLC11 | RZLC11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | VCJR11 | VCJR11 |
| 3 | RZAK11 | RZAK11 |
| 4 | VRTA11 | VRTA11 |
| 5 | RBRR11 | RBRR11 |
| 6 | HSAF11 | PORD11 |
| 7 | PORD11 | HSAF11 |
| 8 | RBRY11 | RBRY11 |
| 9 | RECR11 | RECR11 |
| 10 | VGIR11 | VGIR11 |
| 11 | KCRE11 | KCRE11 |
| 12 | BTCI11 | BTCI11 |
| 13 | XPCI11 | ICRI11 |
| 14 | CLIN11 | XPCI11 |
| 15 | ICRI11 | CLIN11 |
| 16 | HGCR11 | HGCR11 |
| 17 | KNHY11 | KNHY11 |
| 18 | KNIP11 | KNIP11 |
| 19 | HREC11 | HREC11 |
| 20 | MCCI11 | KNSC11 (novo) |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | FAED11 | FAED11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | JSRE11 |
| 5 | TVRI11 | TVRI11 |
| 6 | HGRE11 | HGRE11 |
| 7 | RCRB11 | RCRB11 |
| 8 | VILG11 | FATN11 |
| 9 | FATN11 | RBRP11 |
| 10 | RBRP11 | VILG11 |
| 11 | AJFI11 | AJFI11 |
| 12 | HGRU11 | TJKB11 |
| 13 | TJKB11 | HGRU11 |
| 14 | KNHF11 | KNHF11 |
| 15 | BRCO11 | CPSH11 |
| 16 | XPLG11 | LVBI11 |
| 17 | CPSH11 | BRCO11 |
| 18 | LVBI11 | PMLL11 |
| 19 | HGBS11 | XPLG11 |
| 20 | PMLL11 | HGBS11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: OBAL11 1.095,00 → 1.847,22 (69%); KNRE11 0,22 → 0,17 (-23%); CNES11 1,47 → 1,71 (16%); PLRI11 5,10 → 5,73 (12%); RBRI11 165,00 → 150,00 (-9%); AROA11 1,35 → 1,23 (-9%); BNFS11 30,50 → 33,13 (9%); RZEO11 125,00 → 135,00 (8%)

**Liquidez diária (R$)**: OXRL11 5.400 → 0 (-100%); ICNE11 36 → 0 (-100%); TRNT11 33.249 → 16.319 (-51%); LAFI11 550 → 400 (-27%); NVHO11 736 → 535 (-27%); CARE11 10.341 → 7.966 (-23%); BGRB11 12.015 → 9.274 (-23%); RBRI11 155 → 189 (22%)

**Volatilidade 1 ano (%)**: BNFS11 29,0 → 30,2 (4%); DAMT11 97,2 → 93,7 (-4%); CNES11 55,9 → 57,7 (3%); RBHG11 24,8 → 25,4 (3%); EQIR11 11,8 → 12,1 (3%); FCFL11 22,4 → 22,9 (2%); GCRI11 19,5 → 19,0 (-2%); RZLC11 4,8 → 4,9 (2%)

**Maior queda 1 ano (%)**: FZDA11 -29,0 → -33,5 (16%); GSFI11 -12,0 → -13,4 (12%); BRIP11 -52,3 → -47,9 (-8%); GARE11 -15,2 → -14,2 (-6%); ZAVC11 -13,0 → -12,2 (-6%); NSLU11 -23,0 → -21,8 (-5%); KCRE11 -17,9 → -18,7 (5%); REIT11 -53,8 → -56,1 (4%)

**DY 12 meses (%)**: OBAL11 17,11 → 8,47 (-50%); KNRE11 0,56 → 0,73 (30%); CNES11 4,08 → 3,51 (-14%); PLRI11 12,11 → 10,78 (-11%); AROA11 6,63 → 7,28 (10%); DOVL11 13,99 → 12,72 (-9%); BNFS11 20,09 → 18,50 (-8%); VTOT11 18,30 → 19,54 (7%)

**P/VP**: OBAL11 0,59 → 1,00 (69%); KNRE11 0,65 → 0,50 (-23%); GSFI11 0,70 → 0,85 (21%); CNES11 0,23 → 0,27 (15%); PLRI11 0,44 → 0,50 (12%); RBRI11 0,59 → 0,54 (-9%); AROA11 1,43 → 1,30 (-9%); BNFS11 0,44 → 0,48 (9%)

