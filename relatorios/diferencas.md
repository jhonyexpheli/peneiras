# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-05 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-03 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,23 | 2026-12-03 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 26 | 0 |
| Liquidez diária (R$) | 377 | 2,0% | 86 | 15 |
| Volatilidade 1 ano (%) | 396 | 0,0% | 0 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 7 | 1 |
| Valor de mercado (R$) | 582 | 0,0% | 26 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 255 | -0,9% | 2,3% | 4 |
| 2 meses so dias com negocio | 255 | -0,9% | 2,3% | 4 |
| 21 pregoes | 255 | -1,8% | 2,1% | 4 |
| 42 pregoes | 255 | 30,7% | 31,1% | 223 |
| 63 pregoes | 255 | 19,3% | 22,5% | 199 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 0, saíram 0, continuaram 107.

**Top 20**: 17 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | BMGB4 | BMGB4 |
| 7 | DEXP3 | DEXP3 |
| 8 | FESA4 | GMAT3 |
| 9 | GMAT3 | VIVA3 |
| 10 | VIVA3 | JHSF3 |
| 11 | BLAU3 | ALOS3 |
| 12 | JHSF3 | BLAU3 |
| 13 | ABCB4 | FESA4 |
| 14 | ALOS3 | GOAU4 |
| 15 | GOAU4 | ABCB4 |
| 16 | GGBR4 | SYNE3 |
| 17 | SYNE3 | BBDC4 (novo) |
| 18 | VALE3 | GGBR4 |
| 19 | DIRR3 | POMO4 (novo) |
| 20 | PFRM3 | VULC3 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: INEP3 0,99 → 1,17 (18%); INEP4 1,00 → 1,18 (18%); NUTR3 2,92 → 3,40 (16%); OSXB3 1,23 → 1,42 (15%); ECOM3 0,94 → 0,83 (-12%); DASA3 3,71 → 3,37 (-9%); CALI3 30,84 → 28,12 (-9%); MAPT4 3,50 → 3,80 (9%)

**Liquidez diária (R$)**: DOHL4 1.460 → 3.218 (120%); CALI3 1.296 → 2.635 (103%); NEXP3 2.135 → 3.612 (69%); BRKM6 192 → 87 (-55%); BMIN4 1.413 → 711 (-50%); INEP4 21.321 → 30.144 (41%); CEEB3 23.694 → 14.733 (-38%); CEED3 133 → 86 (-36%)

**Volatilidade 1 ano (%)**: INEP4 61,9 → 64,0 (4%); ECOM3 70,0 → 72,4 (3%); INEP3 69,5 → 71,4 (3%); NUTR3 76,5 → 78,1 (2%); POMO4 40,9 → 41,5 (2%); NEXP3 43,2 → 43,9 (2%); OSXB3 88,6 → 89,8 (1%); REDE3 21,4 → 21,7 (1%)

**Maior queda 1 ano (%)**: DOHL3 -0,8 → -5,2 (580%); ENGI3 -29,2 → -27,5 (-6%); POMO4 -52,5 → -55,5 (6%); NEXP3 -40,7 → -42,9 (5%); OBTC3 -54,9 → -57,8 (5%); POMO3 -52,6 → -55,3 (5%); KLBN4 -23,9 → -25,1 (5%); CASH3 -41,3 → -43,1 (5%)

**Valor de mercado (R$)**: INEP3 54,6 mi → 64,5 mi (18%); INEP4 52,0 mi → 61,4 mi (18%); NUTR3 38,7 mi → 45,0 mi (16%); OSXB3 3,9 mi → 4,5 mi (15%); ECOM3 37,6 mi → 33,2 mi (-12%); DASA3 4,66 bi → 4,23 bi (-9%); CALI3 215,5 mi → 196,5 mi (-9%); MAPT4 3,2 mi → 3,5 mi (9%)

## Peneira FIIs

Universo: 579 antes, 579 depois (579 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,0% | 14 | 2 |
| Liquidez diária (R$) | 356 | 0,6% | 31 | 9 |
| Volatilidade 1 ano (%) | 320 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 346 | 0,0% | 3 | 1 |
| DY 12 meses (%) | 382 | 0,2% | 9 | 1 |
| P/VP | 469 | 0,1% | 14 | 2 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 202 | -7,2% | 16,6% | 140 |
| 2 meses so dias com negocio | 202 | -6,0% | 16,7% | 140 |
| 21 pregoes | 202 | -10,8% | 20,9% | 155 |
| 42 pregoes | 202 | -0,1% | 0,6% | 7 |
| 63 pregoes | 202 | -8,7% | 10,3% | 109 |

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
| 9 | SNEL11 | RINV11 |
| 10 | RINV11 | SNEL11 |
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
| 4 | RBRR11 | VRTA11 |
| 5 | VRTA11 | RBRR11 |
| 6 | HSAF11 | HSAF11 |
| 7 | RBRY11 | PORD11 |
| 8 | PORD11 | RBRY11 |
| 9 | RECR11 | RECR11 |
| 10 | VGIR11 | VGIR11 |
| 11 | KCRE11 | KCRE11 |
| 12 | BTCI11 | BTCI11 |
| 13 | XPCI11 | XPCI11 |
| 14 | ICRI11 | CLIN11 |
| 15 | CLIN11 | ICRI11 |
| 16 | KNIP11 | HGCR11 |
| 17 | HGCR11 | KNHY11 |
| 18 | KNHY11 | KNIP11 |
| 19 | HREC11 | HREC11 |
| 20 | KNSC11 | MCCI11 (novo) |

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
| 8 | VILG11 | VILG11 |
| 9 | RBRP11 | FATN11 |
| 10 | FATN11 | RBRP11 |
| 11 | AJFI11 | AJFI11 |
| 12 | HGRU11 | HGRU11 |
| 13 | BRCO11 | TJKB11 |
| 14 | KNHF11 | KNHF11 |
| 15 | LVBI11 | BRCO11 |
| 16 | CPSH11 | XPLG11 |
| 17 | XPLG11 | CPSH11 |
| 18 | TJKB11 | LVBI11 |
| 19 | PMLL11 | HGBS11 |
| 20 | HGBS11 | PMLL11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: BRIP11 449,00 → 600,00 (34%); KNRE11 0,17 → 0,22 (29%); HRDF11 3,49 → 2,80 (-20%); CARE11 5,07 → 6,00 (18%); AROA11 1,15 → 1,35 (17%); OCRE11 74,90 → 67,00 (-11%); PRSV11 27,49 → 25,12 (-9%); RENV11 5,33 → 5,78 (8%)

**Liquidez diária (R$)**: AVUR11 22.535 → 0 (-100%); BTRU11 3,0 mi → 424.414 (-86%); RBRP11 926.593 → 624.612 (-33%); FMOF11 1.943 → 1.358 (-30%); PATC11 31.048 → 22.175 (-29%); PEMA11 2.024 → 1.458 (-28%); CCME11 191.761 → 241.425 (26%); RBRI11 124 → 155 (25%)

**Volatilidade 1 ano (%)**: GFDL11 1,5 → 1,6 (4%); CXRI11 33,7 → 32,4 (-4%); CARE11 62,5 → 64,8 (4%); AROA11 59,7 → 61,6 (3%); HRDF11 89,7 → 92,3 (3%); RZZR11 17,8 → 17,4 (-2%); ALZC11 14,7 → 14,4 (-2%); FPAB11 60,9 → 59,8 (-2%)

**Maior queda 1 ano (%)**: LSOI11 -1,1 → -2,0 (93%); ZAVC11 -14,3 → -13,0 (-9%); MCLO11 -12,5 → -11,8 (-6%); BBFO11 -21,6 → -22,1 (3%); EGAF11 -32,6 → -33,4 (2%); VCRA11 -33,1 → -33,8 (2%); HGRE11 -16,9 → -17,1 (2%); HRDF11 -56,0 → -56,8 (1%)

**DY 12 meses (%)**: KNRE11 0,73 → 0,56 (-23%); AROA11 7,79 → 6,63 (-15%); OCRE11 6,03 → 6,75 (12%); RENV11 18,01 → 16,61 (-8%); FISC11 11,13 → 10,39 (-7%); RBOP11 6,54 → 6,93 (6%); FPAB11 11,77 → 11,07 (-6%); VTOT11 19,34 → 18,30 (-5%)

**P/VP**: BRIP11 0,84 → 1,12 (34%); KNRE11 0,50 → 0,65 (29%); HRDF11 0,46 → 0,37 (-20%); CARE11 0,15 → 0,17 (18%); AROA11 1,22 → 1,43 (17%); OCRE11 0,57 → 0,51 (-11%); PRSV11 0,30 → 0,28 (-9%); RENV11 0,37 → 0,40 (8%)

