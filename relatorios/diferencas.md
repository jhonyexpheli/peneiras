# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-09 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-07 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,33 | 2026-12-07 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,2% | 29 | 0 |
| Liquidez diária (R$) | 378 | 1,8% | 82 | 12 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 9 | 1 |
| Valor de mercado (R$) | 582 | 0,2% | 29 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 251 | 1,1% | 3,9% | 23 |
| 2 meses so dias com negocio | 251 | 1,1% | 3,9% | 22 |
| 21 pregoes | 251 | -0,8% | 1,9% | 14 |
| 42 pregoes | 251 | 26,7% | 26,9% | 214 |
| 63 pregoes | 251 | 21,3% | 23,0% | 198 |

### O que muda no resultado do método

Ranqueados: 108 antes, 108 depois. Entraram 0, saíram 0, continuaram 108.

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | EUCA4 | EUCA4 |
| 7 | BMGB4 | BMGB4 |
| 8 | DEXP3 | DEXP3 |
| 9 | VIVA3 | VIVA3 |
| 10 | GMAT3 | GMAT3 |
| 11 | JHSF3 | JHSF3 |
| 12 | FESA4 | FESA4 |
| 13 | BLAU3 | ABCB4 |
| 14 | ALOS3 | BLAU3 |
| 15 | ABCB4 | ALOS3 |
| 16 | GOAU4 | BBDC4 |
| 17 | BBDC4 | GOAU4 |
| 18 | SYNE3 | BRBI11 (novo) |
| 19 | GGBR4 | SYNE3 |
| 20 | VULC3 | GGBR4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: PCAR3 3,52 → 4,05 (15%); PLAS3 3,93 → 3,37 (-14%); AZEV3 10,38 → 9,16 (-12%); TXRX4 1,60 → 1,75 (9%); AZUL3 10,59 → 11,57 (9%); WHRL4 2,90 → 2,64 (-9%); INEP3 1,02 → 0,93 (-9%); SIMH3 6,64 → 6,06 (-9%)

**Liquidez diária (R$)**: BALM4 11.311 → 31.553 (179%); GSHP3 197 → 549 (179%); HOOT4 2.667 → 5.787 (117%); COCE3 557 → 145 (-74%); BMIN4 711 → 1.073 (51%); MILS3 14,8 mi → 20,9 mi (41%); PLAS3 567 → 756 (33%); SOJA3 5,9 mi → 7,6 mi (28%)

**Volatilidade 1 ano (%)**: WHRL4 21,7 → 23,6 (9%); WHRL3 30,1 → 31,2 (4%); CBAV3 19,9 → 19,3 (-3%); HBSA3 39,8 → 40,8 (3%); VLID3 36,3 → 35,4 (-2%); AZTE3 104,2 → 102,2 (-2%); BBAS3 36,2 → 36,9 (2%); PCAR3 74,4 → 75,7 (2%)

**Maior queda 1 ano (%)**: BMKS3 -15,7 → -19,6 (25%); EUCA3 -28,2 → -32,7 (16%); WHRL4 -39,8 → -45,2 (14%); LAND3 -24,6 → -27,7 (13%); FESA3 -36,1 → -40,7 (12%); WHRL3 -44,1 → -48,6 (10%); MNPR3 -34,4 → -30,9 (-10%); ECOM3 -48,1 → -51,9 (8%)

**Valor de mercado (R$)**: PCAR3 1,73 bi → 1,99 bi (15%); PLAS3 48,8 mi → 41,9 mi (-14%); AZEV3 1,15 bi → 1,02 bi (-12%); TXRX4 15,8 mi → 17,3 mi (9%); AZUL3 4,24 bi → 4,64 bi (9%); WHRL4 4,48 bi → 4,07 bi (-9%); INEP3 56,3 mi → 51,3 mi (-9%); SIMH3 3,88 bi → 3,54 bi (-9%)

## Peneira FIIs

Universo: 580 antes, 580 depois (580 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 580 | 0,0% | 15 | 1 |
| Liquidez diária (R$) | 358 | 1,3% | 44 | 10 |
| Volatilidade 1 ano (%) | 320 | 0,1% | 2 | 0 |
| Maior queda 1 ano (%) | 345 | 0,0% | 7 | 1 |
| DY 12 meses (%) | 382 | 0,3% | 11 | 1 |
| P/VP | 470 | 0,1% | 12 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 202 | -8,4% | 15,4% | 133 |
| 2 meses so dias com negocio | 202 | -7,3% | 15,4% | 134 |
| 21 pregoes | 202 | -11,5% | 20,1% | 155 |
| 42 pregoes | 202 | -1,2% | 1,5% | 4 |
| 63 pregoes | 202 | -7,6% | 10,0% | 101 |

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
| 9 | RINV11 | SNEL11 |
| 10 | SNEL11 | RINV11 |
| 11 | HGBL11 | HGBL11 |
| 12 | SEED11 | RZLC11 |
| 13 | RZLC11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | VCJR11 | VCJR11 |
| 3 | RZAK11 | RZAK11 |
| 4 | VRTA11 | VRTA11 |
| 5 | RBRR11 | RBRR11 |
| 6 | PORD11 | RECR11 |
| 7 | HSAF11 | HSAF11 |
| 8 | RBRY11 | RBRY11 |
| 9 | RECR11 | VGIR11 |
| 10 | VGIR11 | PORD11 |
| 11 | KCRE11 | BTCI11 |
| 12 | BTCI11 | KCRE11 |
| 13 | ICRI11 | CLIN11 |
| 14 | XPCI11 | XPCI11 |
| 15 | CLIN11 | ICRI11 |
| 16 | HGCR11 | HGCR11 |
| 17 | KNHY11 | KNIP11 |
| 18 | KNIP11 | KNHY11 |
| 19 | HREC11 | HREC11 |
| 20 | KNSC11 | KNSC11 |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | FAED11 |
| 2 | FAED11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | TVRI11 |
| 5 | TVRI11 | JSRE11 |
| 6 | HGRE11 | HGRE11 |
| 7 | RCRB11 | RCRB11 |
| 8 | FATN11 | FATN11 |
| 9 | RBRP11 | VILG11 |
| 10 | VILG11 | RBRP11 |
| 11 | AJFI11 | AJFI11 |
| 12 | TJKB11 | TJKB11 |
| 13 | HGRU11 | KNHF11 |
| 14 | KNHF11 | CPSH11 |
| 15 | CPSH11 | HGRU11 |
| 16 | LVBI11 | BRCO11 |
| 17 | BRCO11 | LVBI11 |
| 18 | PMLL11 | XPLG11 |
| 19 | XPLG11 | PMLL11 |
| 20 | HGBS11 | HGBS11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: KNRE11 0,17 → 0,22 (29%); CARE11 6,30 → 7,00 (11%); ONDA11 6,90 → 6,22 (-10%); FZDA11 99,75 → 108,20 (8%); VIML11 52,00 → 48,00 (-8%); HOFC11 33,09 → 30,60 (-8%); FMOF11 18,63 → 19,96 (7%); OIAG11 7,40 → 6,89 (-7%)

**Liquidez diária (R$)**: IVBP11 109.524 → 0 (-100%); BICE11 1.542 → 65 (-96%); JASC11 214.944 → 24.468 (-89%); HPDP11 9.513 → 2.892 (-70%); FPAB11 5.996 → 8.882 (48%); CXTL11 5.832 → 3.721 (-36%); RBOP11 3.827 → 4.875 (27%); RSPD11 12.774 → 15.610 (22%)

**Volatilidade 1 ano (%)**: OIAG11 19,1 → 20,4 (7%); PLCA11 16,8 → 17,7 (6%); IBBP11 41,0 → 39,1 (-4%); SPXS11 16,8 → 17,3 (3%); FPAB11 59,6 → 58,0 (-3%); RZLC11 4,9 → 4,8 (-3%); NSLU11 18,7 → 18,2 (-3%); CEOC11 17,9 → 18,3 (2%)

**Maior queda 1 ano (%)**: VIML11 -7,4 → -9,3 (26%); VGRH11 -5,6 → -6,7 (20%); PLCA11 -19,1 → -22,3 (17%); RSPD11 -37,3 → -32,4 (-13%); GCRI11 -16,0 → -17,4 (9%); GLPF11 -1,3 → -1,4 (7%); VRTM11 -31,2 → -33,1 (6%); HGLG11 -12,3 → -12,0 (-3%)

**DY 12 meses (%)**: KNRE11 0,73 → 0,56 (-23%); REME11 6,77 → 5,69 (-16%); ONDA11 15,59 → 17,29 (11%); VIML11 0,55 → 0,59 (7%); RECD11 15,44 → 16,56 (7%); VTOT11 19,54 → 18,17 (-7%); FMOF11 24,45 → 22,82 (-7%); CNES11 3,51 → 3,73 (6%)

**P/VP**: KNRE11 0,50 → 0,65 (29%); CARE11 0,18 → 0,20 (11%); FZDA11 1,05 → 1,14 (8%); VIML11 0,41 → 0,38 (-8%); HOFC11 0,54 → 0,50 (-8%); FMOF11 0,87 → 0,93 (7%); OIAG11 0,75 → 0,70 (-7%); VTOT11 0,71 → 0,75 (6%)

