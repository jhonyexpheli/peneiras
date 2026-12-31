# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-31 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-29 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,33 | 2026-12-29 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,0% | 15 | 1 |
| Liquidez diária (R$) | 370 | 5,3% | 197 | 18 |
| Volatilidade 1 ano (%) | 396 | 0,0% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 6 | 2 |
| Valor de mercado (R$) | 582 | 0,0% | 15 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 240 | 10,6% | 13,0% | 151 |
| 2 meses so dias com negocio | 240 | 10,6% | 13,0% | 151 |
| 21 pregoes | 240 | -5,2% | 5,4% | 38 |
| 42 pregoes | 240 | 17,1% | 18,5% | 167 |
| 63 pregoes | 240 | 45,8% | 46,3% | 220 |

### O que muda no resultado do método

Ranqueados: 105 antes, 104 depois. Entraram 0, saíram 1, continuaram 104.

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| MELK3 | 41º  | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi |

**Top 20**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | VIVA3 | VIVA3 |
| 7 | FESA4 | FESA4 |
| 8 | BMGB4 | ABCB4 |
| 9 | GMAT3 | BMGB4 |
| 10 | JHSF3 | GMAT3 |
| 11 | BBDC4 | JHSF3 |
| 12 | ALOS3 | ALOS3 |
| 13 | VULC3 | VULC3 |
| 14 | BLAU3 | GOAU4 |
| 15 | GOAU4 | BLAU3 |
| 16 | SYNE3 | SYNE3 |
| 17 | GGBR4 | GGBR4 |
| 18 | VALE3 | VALE3 |
| 19 | POMO4 | POMO4 |
| 20 | ABCB4 | BBDC4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: MAPT4 3,80 → 2,00 (-47%); ONCO3 0,45 → 0,51 (13%); BRKM6 3,50 → 3,09 (-12%); INEP4 0,81 → 0,90 (11%); PDTC3 1,65 → 1,80 (9%); AGXY3 0,12 → 0,11 (-8%); MBRF3 18,54 → 20,01 (8%); CTAX3 1,04 → 1,11 (7%)

**Liquidez diária (R$)**: RPAD3 152 → 364 (139%); MSPA4 152 → 0 (-100%); PATI3 1.367 → 400 (-71%); CRPG6 685 → 266 (-61%); BOBR4 8.087 → 4.642 (-43%); CGAS3 16.080 → 9.624 (-40%); ISAE4 295,4 mi → 186,7 mi (-37%); BDLL4 723 → 476 (-34%)

**Volatilidade 1 ano (%)**: LOGG3 39,8 → 37,8 (-5%); IFCM3 86,1 → 83,7 (-3%); RDOR3 40,8 → 39,7 (-3%); LAND3 42,1 → 41,2 (-2%); ABCB4 35,1 → 35,6 (2%); ABEV3 27,4 → 26,9 (-2%); CEBR6 29,7 → 29,3 (-1%); MBRF3 47,6 → 48,2 (1%)

**Maior queda 1 ano (%)**: DEXP3 -27,0 → -21,1 (-22%); DEXP4 -27,1 → -21,7 (-20%); MRSA6B -36,0 → -28,9 (-20%); MRSA5B -31,2 → -25,2 (-19%); GSHP3 -42,3 → -45,4 (7%); MRSA3B -26,0 → -24,7 (-5%); SHUL4 -32,8 → -33,9 (3%); AGRO3 -32,4 → -33,2 (2%)

**Valor de mercado (R$)**: MAPT4 3,5 mi → 1,8 mi (-47%); ONCO3 510,8 mi → 578,9 mi (13%); BRKM6 2,43 bi → 2,15 bi (-12%); INEP4 42,1 mi → 46,8 mi (11%); PDTC3 131,1 mi → 143,0 mi (9%); AGXY3 2,4 mi → 2,2 mi (-8%); MBRF3 25,59 bi → 27,62 bi (8%); CTAX3 8,3 mi → 8,9 mi (7%)

## Peneira FIIs

Universo: 582 antes, 582 depois (582 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 582 | 0,0% | 26 | 3 |
| Liquidez diária (R$) | 359 | 1,1% | 49 | 7 |
| Volatilidade 1 ano (%) | 317 | 0,1% | 7 | 0 |
| Maior queda 1 ano (%) | 349 | 0,0% | 4 | 0 |
| DY 12 meses (%) | 384 | 0,1% | 22 | 3 |
| P/VP | 467 | 0,0% | 25 | 2 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 195 | -2,5% | 4,0% | 22 |
| 2 meses so dias com negocio | 195 | -2,3% | 4,4% | 39 |
| 21 pregoes | 195 | -8,9% | 14,9% | 128 |
| 42 pregoes | 195 | -1,0% | 1,3% | 6 |
| 63 pregoes | 195 | 1,2% | 9,8% | 97 |

### O que muda no resultado do método

Ranqueados: 59 antes, 59 depois. Entraram 1, saíram 1, continuaram 58.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| RBRX11 | Volatilidade de 22.6% a.a., entre os 20% mais voláteis do grupo fof (corte em 22.0%) | 3º (fof) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| HGBL11 | 11º (fof) | Liquidez média diária R$ 0,5 mi abaixo de R$ 0,5 mi |

**Top 13 fof**: 12 de 13 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | JSAF11 | JSAF11 |
| 3 | CPTS11 | RBRX11 (novo) |
| 4 | BTHF11 | CPTS11 |
| 5 | XPSF11 | BTHF11 |
| 6 | HFOF11 | XPSF11 |
| 7 | KFOF11 | HFOF11 |
| 8 | GARE11 | KFOF11 |
| 9 | RINV11 | GARE11 |
| 10 | SNEL11 | RINV11 |
| 11 | HGBL11 | SNEL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SNME11 | SNME11 |

**Top 20 papel**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | RZAK11 |
| 3 | VRTA11 | VRTA11 |
| 4 | VGIR11 | IRIM11 |
| 5 | IRIM11 | VGIR11 |
| 6 | BTCI11 | PORD11 |
| 7 | PORD11 | BTCI11 |
| 8 | RBRY11 | RBRY11 |
| 9 | CLIN11 | CLIN11 |
| 10 | KCRE11 | KCRE11 |
| 11 | XPCI11 | XPCI11 |
| 12 | HGCR11 | HGCR11 |
| 13 | HREC11 | KNHY11 |
| 14 | KNIP11 | HREC11 |
| 15 | KNHY11 | KNIP11 |
| 16 | MCCI11 | MCCI11 |
| 17 | KNUQ11 | AFHI11 |
| 18 | MXRF11 | KNUQ11 |
| 19 | AFHI11 | MXRF11 |
| 20 | KNSC11 | KNSC11 |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | TVRI11 |
| 5 | JSRE11 | JSRE11 |
| 6 | RCRB11 | RCRB11 |
| 7 | RBRP11 | FATN11 |
| 8 | FATN11 | VILG11 |
| 9 | PLAG11 | PLAG11 |
| 10 | VILG11 | TJKB11 |
| 11 | TJKB11 | RBRP11 |
| 12 | AJFI11 | AJFI11 |
| 13 | XPLG11 | XPLG11 |
| 14 | BRCO11 | KNHF11 |
| 15 | KNHF11 | BRCO11 |
| 16 | CPSH11 | HGRE11 |
| 17 | LVBI11 | LVBI11 |
| 18 | HGRE11 | CPSH11 |
| 19 | HGBS11 | HGBS11 |
| 20 | HGRU11 | HGRU11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: VVRI11 5,99 → 10,94 (83%); RECD11 5,00 → 6,50 (30%); IBBP11 6,20 → 7,79 (26%); CXRI11 59,01 → 70,00 (19%); GZIT11 31,80 → 35,99 (13%); BICE11 355,00 → 400,12 (13%); RBHY11 47,98 → 42,30 (-12%); URPR11 14,66 → 13,00 (-11%)

**Liquidez diária (R$)**: RSPD11 14.496 → 24.104 (66%); RECD11 2.819 → 4.396 (56%); ATSA11 639 → 286 (-55%); PEMA11 421 → 544 (29%); LASC11 183.683 → 131.961 (-28%); DPRO11 682 → 540 (-21%); IBBP11 119.424 → 144.162 (21%); BROF11 1,4 mi → 1,7 mi (20%)

**Volatilidade 1 ano (%)**: IBBP11 36,1 → 42,8 (19%); RBHY11 19,6 → 23,2 (18%); CXRI11 36,6 → 40,0 (9%); GZIT11 30,4 → 32,8 (8%); TORD11 29,0 → 30,8 (6%); RBIR11 22,9 → 24,3 (6%); GAME11 19,8 → 20,9 (6%); URPR11 36,6 → 38,2 (4%)

**Maior queda 1 ano (%)**: RBHY11 -41,7 → -47,4 (14%); PEMA11 -53,3 → -57,8 (8%); TORD11 -56,7 → -61,2 (8%); DAYM11 -15,2 → -14,0 (-8%); TRXF11 -52,0 → -54,1 (4%); URPR11 -67,7 → -70,0 (3%); SPTW11 -49,7 → -50,8 (2%); HOSI11 -22,5 → -22,6 (1%)

**DY 12 meses (%)**: VVRI11 4,01 → 2,19 (-45%); RECD11 18,25 → 14,04 (-23%); IBBP11 10,81 → 8,60 (-20%); CXRI11 12,78 → 10,78 (-16%); RBHY11 25,03 → 28,39 (13%); LMAI11 8,14 → 9,19 (13%); URPR11 25,85 → 29,15 (13%); RBRS11 4,34 → 4,85 (12%)

**P/VP**: VVRI11 0,78 → 1,42 (83%); IBBP11 0,78 → 0,98 (26%); CXRI11 0,76 → 0,90 (19%); GZIT11 0,37 → 0,41 (13%); BICE11 0,45 → 0,51 (13%); RBHY11 0,51 → 0,45 (-12%); URPR11 0,17 → 0,15 (-11%); DPRO11 0,54 → 0,60 (11%)

