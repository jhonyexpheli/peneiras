# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-03 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-01 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,32 | 2026-12-01 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,3% | 46 | 1 |
| Liquidez diária (R$) | 377 | 2,6% | 91 | 20 |
| Volatilidade 1 ano (%) | 395 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 400 | 0,0% | 1 | 1 |
| Valor de mercado (R$) | 582 | 0,3% | 46 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 255 | -1,8% | 2,5% | 8 |
| 2 meses so dias com negocio | 255 | -1,8% | 2,5% | 8 |
| 21 pregoes | 255 | -1,8% | 2,5% | 8 |
| 42 pregoes | 255 | 27,9% | 28,3% | 216 |
| 63 pregoes | 255 | 14,9% | 19,8% | 184 |

### O que muda no resultado do método

Ranqueados: 108 antes, 107 depois. Entraram 0, saíram 1, continuaram 107.

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| EUCA4 | 6º  | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | MDIA3 | MDIA3 |
| 4 | ALLD3 | ALLD3 |
| 5 | VLID3 | VLID3 |
| 6 | EUCA4 | BMGB4 |
| 7 | BMGB4 | DEXP3 |
| 8 | DEXP3 | BLAU3 |
| 9 | ABCB4 | FESA4 |
| 10 | BLAU3 | JHSF3 |
| 11 | GMAT3 | GMAT3 |
| 12 | JHSF3 | VIVA3 |
| 13 | VIVA3 | ABCB4 |
| 14 | ALOS3 | ALOS3 |
| 15 | FESA4 | GOAU4 |
| 16 | GOAU4 | GGBR4 |
| 17 | GGBR4 | SYNE3 |
| 18 | SYNE3 | VALE3 |
| 19 | VALE3 | PFRM3 (novo) |
| 20 | BBDC4 | BBDC4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: TOKY3 7,60 → 6,05 (-20%); PLAS3 3,38 → 3,93 (16%); LJQQ3 1,54 → 1,32 (-14%); MWET4 22,00 → 19,00 (-14%); MEAL3 0,68 → 0,77 (13%); MGLU3 12,04 → 10,70 (-11%); AZEV3 11,50 → 10,35 (-10%); MRSA6B 42,00 → 46,00 (10%)

**Liquidez diária (R$)**: GEPA3 157 → 319 (103%); RAIZ4 488.203 → 0 (-100%); MAPT3 12 → 24 (100%); NEXP3 1.092 → 2.147 (97%); IGTI4 5.785 → 10.286 (78%); GEPA4 39.804 → 11.831 (-70%); WIZC3 4,3 mi → 7,3 mi (69%); CEEB3 87.527 → 28.897 (-67%)

**Volatilidade 1 ano (%)**: POMO3 41,6 → 39,4 (-5%); POMO4 42,7 → 40,9 (-4%); MEAL3 54,0 → 55,4 (3%); DASA3 90,6 → 88,4 (-2%); TOKY3 99,4 → 101,7 (2%); GRND3 42,3 → 43,2 (2%); LJQQ3 84,3 → 85,8 (2%); GOAU4 31,8 → 32,3 (2%)

**Maior queda 1 ano (%)**: BMKS3 -31,4 → -15,7 (-50%); KLBN4 -22,5 → -23,4 (4%); DOTZ3 -60,6 → -62,6 (3%); AERI3 -58,2 → -60,0 (3%); EALT3 -27,9 → -28,6 (2%); EKTR4 -16,2 → -16,5 (2%); KLBN11 -23,4 → -23,8 (2%); VULC3 -48,3 → -49,2 (2%)

**Valor de mercado (R$)**: TOKY3 20,6 mi → 16,4 mi (-20%); PLAS3 42,0 mi → 48,8 mi (16%); LJQQ3 300,4 mi → 257,5 mi (-14%); MWET4 45,1 mi → 39,0 mi (-14%); MEAL3 194,9 mi → 220,7 mi (13%); MGLU3 9,34 bi → 8,30 bi (-11%); AZEV3 1,28 bi → 1,15 bi (-10%); MRSA6B 16,96 bi → 18,58 bi (10%)

## Peneira FIIs

Universo: 576 antes, 576 depois (576 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 576 | 0,0% | 13 | 1 |
| Liquidez diária (R$) | 355 | 0,7% | 38 | 6 |
| Volatilidade 1 ano (%) | 322 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 348 | 0,0% | 4 | 1 |
| DY 12 meses (%) | 380 | 3,2% | 177 | 20 |
| P/VP | 468 | 0,1% | 13 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 201 | -6,3% | 17,6% | 136 |
| 2 meses so dias com negocio | 201 | -4,8% | 17,6% | 136 |
| 21 pregoes | 201 | -6,3% | 17,6% | 136 |
| 42 pregoes | 201 | -0,0% | 0,6% | 0 |
| 63 pregoes | 201 | -7,8% | 9,6% | 95 |

### O que muda no resultado do método

Ranqueados: 62 antes, 62 depois. Entraram 1, saíram 1, continuaram 61.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| KCRE11 | Liquidez média diária R$ 0,48 mi abaixo de R$ 0,5 mi | 12º (papel) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| VGIP11 | 5º (papel) | Volatilidade de 20.6% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.1%) |

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | JSAF11 |
| 2 | PSEC11 | CPTS11 |
| 3 | CPTS11 | PSEC11 |
| 4 | BTHF11 | BTHF11 |
| 5 | BCIA11 | BCIA11 |
| 6 | HFOF11 | HFOF11 |
| 7 | KFOF11 | KFOF11 |
| 8 | RINV11 | GARE11 |
| 9 | GARE11 | RINV11 |
| 10 | SNEL11 | SNEL11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SEED11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | VCJR11 | RZAK11 |
| 3 | RZAK11 | VCJR11 |
| 4 | RBRR11 | RBRR11 |
| 5 | VGIP11 | VRTA11 |
| 6 | VRTA11 | RECR11 |
| 7 | RECR11 | RBRY11 |
| 8 | VGIR11 | VGIR11 |
| 9 | RBRY11 | HSAF11 |
| 10 | HSAF11 | BTCI11 |
| 11 | BTCI11 | PORD11 |
| 12 | PORD11 | KCRE11 (novo) |
| 13 | CLIN11 | XPCI11 |
| 14 | XPCI11 | ICRI11 |
| 15 | ICRI11 | CLIN11 |
| 16 | HGCR11 | KNHY11 |
| 17 | KNIP11 | KNIP11 |
| 18 | KNHY11 | HREC11 |
| 19 | HREC11 | HGCR11 |
| 20 | KNUQ11 | KNUQ11 |

**Top 20 tijolo**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | FAED11 | FAED11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | TVRI11 |
| 5 | TVRI11 | JSRE11 |
| 6 | HGRE11 | HGRE11 |
| 7 | RCRB11 | RCRB11 |
| 8 | VILG11 | VILG11 |
| 9 | RBRP11 | RBRP11 |
| 10 | FATN11 | FATN11 |
| 11 | TJKB11 | TJKB11 |
| 12 | KNHF11 | HGRU11 |
| 13 | LVBI11 | BRCO11 |
| 14 | HGRU11 | KNHF11 |
| 15 | BRCO11 | CPSH11 |
| 16 | XPLG11 | LVBI11 |
| 17 | CPSH11 | XPLG11 |
| 18 | HGBS11 | PMLL11 |
| 19 | PMLL11 | HGBS11 |
| 20 | KNRI11 | HGLG11 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: KFEN11 1.100,00 → 830,00 (-25%); HRDF11 3,00 → 3,49 (16%); HUCG11 90,00 → 77,00 (-14%); EDGE11 805,00 → 700,06 (-13%); URHF11 55,00 → 61,92 (13%); BRIP11 361,00 → 400,50 (11%); SJAU11 0,86 → 0,79 (-8%); OCRE11 74,90 → 70,01 (-7%)

**Liquidez diária (R$)**: HUCG11 1.695 → 5.284 (212%); EDGE11 78 → 144 (86%); RSPD11 7.096 → 9.935 (40%); FPNG11 132 → 90 (-32%); RRES11 85 → 62 (-28%); LRDI11 582 → 426 (-27%); AURB11 49.702 → 59.230 (19%); XLPR11 25.406 → 20.635 (-19%)

**Volatilidade 1 ano (%)**: URHF11 29,7 → 31,9 (7%); HUCG11 68,0 → 69,8 (3%); BBRC11 16,5 → 16,8 (2%); EGAF11 14,8 → 15,1 (2%); RZTR11 22,7 → 23,2 (2%); HRDF11 88,2 → 89,7 (2%); RBRS11 53,4 → 52,5 (-2%); GCRA11 20,7 → 21,0 (1%)

**Maior queda 1 ano (%)**: EDGE11 -26,8 → -36,4 (36%); DAMA11 -53,8 → -49,2 (-8%); GCRA11 -21,2 → -22,8 (7%); RECM11 -32,0 → -34,3 (7%); ANCR11 -73,1 → -71,3 (-2%); BBFO11 -20,3 → -20,7 (2%); VCRA11 -32,8 → -33,1 (1%); RBIR11 -34,2 → -34,5 (1%)

**DY 12 meses (%)**: VGRH11 1,67 → 2,68 (60%); RBOP11 13,54 → 6,54 (-52%); INHF11 4,60 → 6,94 (51%); CYLD11 17,83 → 26,76 (50%); GSFI11 1,95 → 2,84 (46%); PLTB11 2,08 → 2,93 (41%); CPOF11 4,42 → 6,16 (39%); ANCR11 0,72 → 1,00 (39%)

**P/VP**: KFEN11 1,17 → 0,88 (-25%); HRDF11 0,39 → 0,46 (16%); HUCG11 0,71 → 0,60 (-14%); EDGE11 0,80 → 0,70 (-13%); URHF11 0,57 → 0,64 (13%); BRIP11 0,67 → 0,75 (11%); SJAU11 0,06 → 0,05 (-8%); OCRE11 0,57 → 0,53 (-7%)

