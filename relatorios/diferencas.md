# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-11 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-09 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,30 | 2026-12-10 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 40 | 0 |
| Liquidez diária (R$) | 377 | 1,7% | 79 | 18 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 15 | 0 |
| Valor de mercado (R$) | 582 | 0,1% | 40 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 251 | 0,8% | 5,1% | 56 |
| 2 meses so dias com negocio | 251 | 0,8% | 5,1% | 56 |
| 21 pregoes | 251 | -0,7% | 1,6% | 10 |
| 42 pregoes | 251 | 24,8% | 25,0% | 200 |
| 63 pregoes | 251 | 23,0% | 24,4% | 204 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 0, saíram 0, continuaram 107.

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | MDIA3 | ALLD3 |
| 4 | ALLD3 | MDIA3 |
| 5 | BMGB4 | BMGB4 |
| 6 | VLID3 | VLID3 |
| 7 | EUCA4 | EUCA4 |
| 8 | DEXP3 | DEXP3 |
| 9 | VIVA3 | VIVA3 |
| 10 | GMAT3 | GMAT3 |
| 11 | JHSF3 | FESA4 |
| 12 | FESA4 | JHSF3 |
| 13 | BLAU3 | ALOS3 |
| 14 | ABCB4 | BLAU3 |
| 15 | ALOS3 | ABCB4 |
| 16 | GOAU4 | GOAU4 |
| 17 | SYNE3 | VULC3 |
| 18 | BRBI11 | BBDC4 (novo) |
| 19 | GGBR4 | BRBI11 |
| 20 | VULC3 | SYNE3 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: TCSA3 5,53 → 6,35 (15%); AZEV3 11,91 → 10,25 (-14%); RCSL4 0,42 → 0,46 (10%); AGXY3 0,21 → 0,19 (-10%); NUTR3 2,55 → 2,79 (9%); TOKY3 5,25 → 4,80 (-9%); CSNA3 3,16 → 2,89 (-9%); ONCO3 0,48 → 0,44 (-8%)

**Liquidez diária (R$)**: DTCY3 26 → 77 (191%); MRSA5B 809 → 0 (-100%); BGIP3 1.840 → 0 (-100%); MRSA6B 952 → 219 (-77%); CASN3 633 → 262 (-59%); TXRX3 136 → 57 (-58%); MRSA3B 5.693 → 2.767 (-51%); USIM6 52 → 26 (-50%)

**Volatilidade 1 ano (%)**: UNIP3 32,1 → 30,4 (-5%); TCSA3 67,1 → 68,5 (2%); KLBN11 23,3 → 23,7 (2%); BEES4 19,0 → 19,4 (2%); KLBN4 23,7 → 24,1 (2%); GRND3 43,3 → 42,5 (-2%); LOGN3 35,4 → 34,8 (-2%); MATD3 38,5 → 39,1 (2%)

**Maior queda 1 ano (%)**: UNIP6 -34,4 → -39,0 (13%); KLBN3 -28,0 → -31,4 (12%); KLBN11 -29,2 → -32,6 (12%); KLBN4 -28,7 → -32,1 (12%); ARND3 -70,3 → -63,3 (-10%); LOGN3 -42,5 → -38,3 (-10%); UNIP5 -37,8 → -41,5 (10%); DTCY3 -37,3 → -40,7 (9%)

**Valor de mercado (R$)**: TCSA3 40,7 mi → 46,7 mi (15%); AZEV3 1,32 bi → 1,14 bi (-14%); RCSL4 13,4 mi → 14,6 mi (10%); AGXY3 4,2 mi → 3,8 mi (-10%); NUTR3 33,8 mi → 37,0 mi (9%); TOKY3 14,2 mi → 13,0 mi (-9%); CSNA3 4,19 bi → 3,83 bi (-9%); HETA4 22,5 mi → 24,4 mi (8%)

## Peneira FIIs

Universo: 580 antes, 580 depois (579 em comum; só na base nova: BINR11; só na base antiga: ).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,0% | 9 | 0 |
| Liquidez diária (R$) | 354 | 0,9% | 40 | 13 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 342 | 0,0% | 12 | 1 |
| DY 12 meses (%) | 382 | 0,4% | 24 | 7 |
| P/VP | 470 | 0,1% | 8 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 196 | -5,7% | 13,0% | 115 |
| 2 meses so dias com negocio | 196 | -5,1% | 13,2% | 116 |
| 21 pregoes | 196 | -8,7% | 18,6% | 140 |
| 42 pregoes | 196 | -0,4% | 1,0% | 9 |
| 63 pregoes | 196 | -5,7% | 9,2% | 89 |

### O que muda no resultado do método

Ranqueados: 61 antes, 61 depois. Entraram 0, saíram 0, continuaram 61.

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | JSAF11 | JSAF11 |
| 3 | CPTS11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | HFOF11 | HFOF11 |
| 6 | BCIA11 | BCIA11 |
| 7 | KFOF11 | KFOF11 |
| 8 | GARE11 | GARE11 |
| 9 | SNEL11 | SNEL11 |
| 10 | RINV11 | RINV11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SEED11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | RZAK11 |
| 3 | VRTA11 | RECR11 |
| 4 | VGIP11 | VRTA11 |
| 5 | RECR11 | VGIP11 |
| 6 | HSAF11 | HSAF11 |
| 7 | RBRY11 | RBRY11 |
| 8 | PORD11 | VGIR11 |
| 9 | VGIR11 | PORD11 |
| 10 | BTCI11 | BTCI11 |
| 11 | CLIN11 | CLIN11 |
| 12 | XPCI11 | XPCI11 |
| 13 | ICRI11 | ICRI11 |
| 14 | HGCR11 | HGCR11 |
| 15 | KNHY11 | KNHY11 |
| 16 | KNIP11 | KNIP11 |
| 17 | HREC11 | HREC11 |
| 18 | KNSC11 | KNSC11 |
| 19 | KNUQ11 | MCCI11 |
| 20 | MCCI11 | KNUQ11 |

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
| 9 | FATN11 | FATN11 |
| 10 | RBRP11 | RBRP11 |
| 11 | AJFI11 | CPSH11 |
| 12 | CPSH11 | AJFI11 |
| 13 | KNHF11 | KNHF11 |
| 14 | HGRU11 | TJKB11 |
| 15 | TJKB11 | HGRU11 |
| 16 | LVBI11 | BRCO11 |
| 17 | BRCO11 | LVBI11 |
| 18 | XPLG11 | HGBS11 |
| 19 | HGBS11 | XPLG11 |
| 20 | PMLL11 | PMLL11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: RRES11 8,50 → 10,00 (18%); PRSV11 25,00 → 28,43 (14%); ICDI11 94,00 → 105,00 (12%); HOFC11 28,00 → 30,42 (9%); IBBP11 7,10 → 6,53 (-8%); RBRI11 150,00 → 138,00 (-8%); OCRE11 67,00 → 61,64 (-8%); EDGA11 13,00 → 12,10 (-7%)

**Liquidez diária (R$)**: NVHO11 654 → 3.234 (395%); ADSH11 1,6 mi → 4,3 mi (165%); LASC11 110.934 → 225.035 (103%); JPPA11 38.040 → 0 (-100%); CJCT11 175.163 → 12.930 (-93%); VVDI11 50.012 → 80.060 (60%); RBRI11 193 → 291 (51%); PQDP11 586.465 → 783.588 (34%)

**Volatilidade 1 ano (%)**: BTHI11 27,9 → 26,8 (-4%); CXCO11 19,9 → 19,2 (-3%); SPXS11 17,4 → 17,8 (3%); IBBP11 36,8 → 37,7 (2%); FPAB11 55,0 → 53,8 (-2%); OIAG11 20,4 → 20,8 (2%); VGIR11 15,8 → 16,1 (2%); RECR11 19,6 → 20,0 (2%)

**Maior queda 1 ano (%)**: VGRH11 -6,7 → -8,5 (28%); NEWU11 -12,7 → -15,2 (20%); IBBP11 -32,3 → -37,8 (17%); PORD11 -13,1 → -14,6 (11%); GCRA11 -22,8 → -24,9 (9%); OIAG11 -28,7 → -30,9 (8%); PLCA11 -22,7 → -24,4 (7%); SPXS11 -25,1 → -26,9 (7%)

**DY 12 meses (%)**: VIML11 0,56 → 9,12 (1.528%); RBIC11 1,59 → 19,52 (1.128%); CFII11 53,38 → 80,27 (50%); VVDI11 4,00 → 5,00 (25%); LPLP11 45,04 → 34,62 (-23%); EMET11 14,10 → 11,12 (-21%); BCIA11 13,08 → 15,70 (20%); IBBP11 7,46 → 8,88 (19%)

**P/VP**: PRSV11 0,28 → 0,32 (14%); ICDI11 0,94 → 1,05 (12%); HOFC11 0,46 → 0,50 (9%); IBBP11 0,80 → 0,74 (-8%); RBRI11 0,54 → 0,50 (-8%); OCRE11 0,51 → 0,46 (-8%); EDGA11 0,31 → 0,29 (-7%); VTOT11 0,74 → 0,71 (-5%)

