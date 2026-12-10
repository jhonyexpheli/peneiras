# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-10 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-08 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,40 | 2026-12-08 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 23 | 1 |
| Liquidez diária (R$) | 378 | 1,5% | 81 | 11 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 8 | 1 |
| Valor de mercado (R$) | 582 | 0,1% | 23 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 252 | 0,9% | 4,3% | 44 |
| 2 meses so dias com negocio | 252 | 0,9% | 4,3% | 44 |
| 21 pregoes | 252 | -0,6% | 1,3% | 7 |
| 42 pregoes | 252 | 26,3% | 26,3% | 211 |
| 63 pregoes | 252 | 22,0% | 23,2% | 201 |

### O que muda no resultado do método

Ranqueados: 108 antes, 107 depois. Entraram 0, saíram 1, continuaram 107.

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| DIRR3 | 22º  | Volatilidade de 48.9% a.a. entre os 20% mais voláteis (corte em 48.4%) |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | MDIA3 |
| 4 | MDIA3 | ALLD3 |
| 5 | VLID3 | BMGB4 |
| 6 | EUCA4 | VLID3 |
| 7 | BMGB4 | EUCA4 |
| 8 | DEXP3 | DEXP3 |
| 9 | VIVA3 | VIVA3 |
| 10 | GMAT3 | GMAT3 |
| 11 | JHSF3 | JHSF3 |
| 12 | FESA4 | FESA4 |
| 13 | ABCB4 | BLAU3 |
| 14 | BLAU3 | ABCB4 |
| 15 | ALOS3 | ALOS3 |
| 16 | BBDC4 | GOAU4 |
| 17 | GOAU4 | SYNE3 |
| 18 | BRBI11 | BRBI11 |
| 19 | SYNE3 | GGBR4 |
| 20 | GGBR4 | VULC3 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: AZEV3 9,16 → 11,91 (30%); HETA4 5,40 → 6,00 (11%); IFCM3 0,75 → 0,68 (-9%); SEQL3 5,65 → 5,20 (-8%); WEST3 3,72 → 3,43 (-8%); IGTI4 9,95 → 10,70 (8%); RNEW3 0,68 → 0,63 (-7%); HBRE3 1,38 → 1,48 (7%)

**Liquidez diária (R$)**: BMIN4 1.073 → 2.170 (102%); CASN4 119 → 0 (-100%); MWET4 832 → 1.432 (72%); HETA4 281 → 481 (71%); BRSR6 19,7 mi → 32,2 mi (64%); BAUH4 21.737 → 35.309 (62%); CASN3 1.215 → 633 (-48%); BSLI4 5.833 → 4.195 (-28%)

**Volatilidade 1 ano (%)**: WHRL4 23,6 → 24,0 (2%); RCSL3 83,9 → 82,6 (-2%); VBBR3 32,6 → 33,1 (1%); MILS3 25,4 → 25,1 (-1%); AFLT3 51,4 → 50,7 (-1%); DASA3 88,3 → 87,1 (-1%); LUXM4 58,0 → 57,3 (-1%); PFRM3 44,1 → 43,6 (-1%)

**Maior queda 1 ano (%)**: SCAR3 -62,1 → -33,4 (-46%); KLBN11 -26,9 → -29,2 (8%); LOGN3 -46,1 → -42,5 (-8%); RNEW3 -49,3 → -53,0 (8%); KLBN4 -26,8 → -28,7 (7%); UNIP3 -29,9 → -31,6 (6%); KLBN3 -26,6 → -28,0 (5%); BMEB4 -38,6 → -40,5 (5%)

**Valor de mercado (R$)**: AZEV3 1,02 bi → 1,32 bi (30%); HETA4 20,3 mi → 22,5 mi (11%); IFCM3 20,9 mi → 19,0 mi (-9%); SEQL3 240,0 mi → 220,8 mi (-8%); WEST3 41,4 mi → 38,1 mi (-8%); IGTI4 6,74 bi → 7,24 bi (8%); RNEW3 321,4 mi → 297,7 mi (-7%); HBRE3 142,4 mi → 152,7 mi (7%)

## Peneira FIIs

Universo: 580 antes, 580 depois (580 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 580 | 0,0% | 11 | 0 |
| Liquidez diária (R$) | 357 | 1,1% | 34 | 7 |
| Volatilidade 1 ano (%) | 317 | 0,1% | 2 | 0 |
| Maior queda 1 ano (%) | 342 | 0,0% | 3 | 1 |
| DY 12 meses (%) | 382 | 0,2% | 10 | 0 |
| P/VP | 470 | 0,1% | 10 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 199 | -7,1% | 13,3% | 125 |
| 2 meses so dias com negocio | 199 | -6,6% | 13,9% | 125 |
| 21 pregoes | 199 | -10,8% | 18,2% | 148 |
| 42 pregoes | 199 | -0,9% | 1,2% | 6 |
| 63 pregoes | 199 | -7,0% | 9,2% | 88 |

### O que muda no resultado do método

Ranqueados: 63 antes, 61 depois. Entraram 1, saíram 3, continuaram 60.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| VGIP11 | Volatilidade de 20.5% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.1%) | 4º (papel) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| VCJR11 | 2º (papel) | Liquidez média diária R$ 0 mi abaixo de R$ 0,5 mi |
| RBRR11 | 5º (papel) | Liquidez média diária R$ 0 mi abaixo de R$ 0,5 mi |
| KCRE11 | 12º (papel) | Liquidez média diária R$ 0,5 mi abaixo de R$ 0,5 mi |

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | JSAF11 | JSAF11 |
| 3 | CPTS11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | HFOF11 | HFOF11 |
| 6 | KFOF11 | BCIA11 |
| 7 | BCIA11 | KFOF11 |
| 8 | GARE11 | GARE11 |
| 9 | SNEL11 | SNEL11 |
| 10 | RINV11 | RINV11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SEED11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 17 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | VCJR11 | RZAK11 |
| 3 | RZAK11 | VRTA11 |
| 4 | VRTA11 | VGIP11 (novo) |
| 5 | RBRR11 | RECR11 |
| 6 | RECR11 | HSAF11 |
| 7 | HSAF11 | RBRY11 |
| 8 | RBRY11 | PORD11 |
| 9 | VGIR11 | VGIR11 |
| 10 | PORD11 | BTCI11 |
| 11 | BTCI11 | CLIN11 |
| 12 | KCRE11 | XPCI11 |
| 13 | CLIN11 | ICRI11 |
| 14 | XPCI11 | HGCR11 |
| 15 | ICRI11 | KNHY11 |
| 16 | HGCR11 | KNIP11 |
| 17 | KNIP11 | HREC11 |
| 18 | KNHY11 | KNSC11 |
| 19 | HREC11 | KNUQ11 (novo) |
| 20 | KNSC11 | MCCI11 (novo) |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | BRCR11 |
| 2 | BRCR11 | FAED11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | JSRE11 |
| 5 | JSRE11 | TVRI11 |
| 6 | HGRE11 | HGRE11 |
| 7 | RCRB11 | RCRB11 |
| 8 | FATN11 | VILG11 |
| 9 | VILG11 | FATN11 |
| 10 | RBRP11 | RBRP11 |
| 11 | AJFI11 | AJFI11 |
| 12 | TJKB11 | CPSH11 |
| 13 | KNHF11 | KNHF11 |
| 14 | CPSH11 | HGRU11 |
| 15 | HGRU11 | TJKB11 |
| 16 | BRCO11 | LVBI11 |
| 17 | LVBI11 | BRCO11 |
| 18 | XPLG11 | XPLG11 |
| 19 | PMLL11 | HGBS11 |
| 20 | HGBS11 | PMLL11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: RRES11 10,25 → 8,50 (-17%); KNRE11 0,22 → 0,20 (-9%); IBBP11 7,78 → 7,10 (-9%); HOFC11 30,60 → 28,00 (-8%); AROA11 1,25 → 1,35 (8%); DAMT11 11,86 → 11,01 (-7%); XPCM11 6,56 → 6,94 (6%); CBOP11 26,36 → 27,87 (6%)

**Liquidez diária (R$)**: VCJR11 1,7 mi → 0 (-100%); RPRI11 405.726 → 0 (-100%); RBRR11 2,1 mi → 0 (-100%); CXTL11 3.721 → 5.754 (55%); IBCR11 104.030 → 64.416 (-38%); HLOG11 47.823 → 36.139 (-24%); NVHO11 535 → 654 (22%); HOFC11 473.759 → 379.235 (-20%)

**Volatilidade 1 ano (%)**: IBBP11 39,1 → 36,8 (-6%); FPAB11 58,0 → 55,0 (-5%); HOFC11 45,9 → 46,7 (2%); SNFZ11 13,2 → 13,0 (-2%); BTAL11 22,6 → 22,9 (2%); DCRA11 27,3 → 27,7 (1%); BTRA11 24,9 → 24,6 (-1%); NEWL11 18,0 → 17,7 (-1%)

**Maior queda 1 ano (%)**: RRES11 -13,0 → -26,1 (100%); ZAVC11 -12,2 → -11,3 (-7%); RBRI11 -82,3 → -76,9 (-7%); PRSV11 -35,8 → -34,2 (-5%); VVCR11 -28,3 → -27,2 (-4%); SNEL11 -23,4 → -24,1 (3%); VRTM11 -33,1 → -34,0 (3%); CEOC11 -14,6 → -15,0 (3%)

**DY 12 meses (%)**: RRES11 11,45 → 13,57 (19%); KNRE11 0,56 → 0,62 (11%); IBBP11 6,81 → 7,46 (10%); DAMT11 10,38 → 11,18 (8%); AROA11 7,16 → 6,63 (-7%); ARTE11 20,03 → 21,20 (6%); CBOP11 9,26 → 8,76 (-5%); EDGA11 6,39 → 6,05 (-5%)

**P/VP**: KNRE11 0,65 → 0,59 (-9%); IBBP11 0,88 → 0,80 (-9%); HOFC11 0,50 → 0,46 (-8%); AROA11 1,32 → 1,43 (8%); DAMT11 0,84 → 0,78 (-7%); XPCM11 0,41 → 0,44 (6%); CBOP11 0,37 → 0,39 (6%); MMPD11 1,01 → 0,95 (-6%)

