# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-18 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-16 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,32 | 2026-12-16 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 23 | 1 |
| Liquidez diária (R$) | 373 | 2,0% | 79 | 19 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 2 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 4 | 1 |
| Valor de mercado (R$) | 582 | 0,1% | 22 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 246 | 3,2% | 7,5% | 97 |
| 2 meses so dias com negocio | 246 | 3,2% | 7,4% | 97 |
| 21 pregoes | 246 | -0,9% | 2,0% | 15 |
| 42 pregoes | 246 | 23,8% | 25,5% | 210 |
| 63 pregoes | 246 | 31,7% | 32,6% | 213 |

### O que muda no resultado do método

Ranqueados: 107 antes, 106 depois. Entraram 1, saíram 2, continuaram 105.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| EZTC3 | Volatilidade de 52.7% a.a. entre os 20% mais voláteis (corte em 48.2%) | 35º  |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| DIRR3 | 24º  | Volatilidade de 48.5% a.a. entre os 20% mais voláteis (corte em 48.2%) |
| ROMI3 | 80º  | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | BMGB4 | MDIA3 |
| 5 | MDIA3 | VLID3 |
| 6 | VLID3 | DEXP3 |
| 7 | DEXP3 | BMGB4 |
| 8 | GMAT3 | VIVA3 |
| 9 | VIVA3 | FESA4 |
| 10 | FESA4 | ABCB4 |
| 11 | JHSF3 | GMAT3 |
| 12 | ALOS3 | JHSF3 |
| 13 | GOAU4 | ALOS3 |
| 14 | VULC3 | VULC3 |
| 15 | ABCB4 | GOAU4 |
| 16 | GGBR4 | BLAU3 |
| 17 | SYNE3 | SYNE3 |
| 18 | BLAU3 | GGBR4 |
| 19 | BBDC4 | BRBI11 |
| 20 | BRBI11 | VALE3 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: AGXY3 0,14 → 0,17 (21%); HETA4 6,50 → 5,53 (-15%); BDLL3 4,40 → 4,98 (13%); BDLL4 2,91 → 3,29 (13%); TPIS3 14,40 → 15,82 (10%); PLPL3 4,18 → 4,57 (9%); BALM4 16,00 → 14,61 (-9%); BRKM5 1,63 → 1,76 (8%)

**Liquidez diária (R$)**: CASN3 66 → 22 (-67%); BSLI3 1.655 → 699 (-58%); HETA4 512 → 793 (55%); RPAD5 1.123 → 1.730 (54%); RPAD3 145 → 219 (51%); BSLI4 937 → 513 (-45%); HBSA3 7,3 mi → 4,7 mi (-36%); AALR3 166.319 → 117.323 (-29%)

**Volatilidade 1 ano (%)**: EZTC3 52,7 → 47,2 (-10%); AGXY3 55,4 → 59,2 (7%); SMTO3 47,5 → 45,6 (-4%); BRST3 40,3 → 38,7 (-4%); ITSA3 29,7 → 28,6 (-3%); SYNE3 41,9 → 40,9 (-2%); PDGR3 76,7 → 74,9 (-2%); ITSA4 32,5 → 31,9 (-2%)

**Maior queda 1 ano (%)**: CLSC4 -13,6 → -16,8 (23%); EALT3 -31,9 → -35,1 (10%); NEXP3 -46,5 → -43,1 (-7%); EKTR4 -19,0 → -20,2 (6%); AERI3 -60,8 → -57,9 (-5%); SHUL4 -31,1 → -32,3 (4%); FIEI3 -64,7 → -66,7 (3%); ALPA3 -36,4 → -37,4 (3%)

**Valor de mercado (R$)**: AGXY3 2,8 mi → 3,4 mi (21%); HETA4 24,4 mi → 20,8 mi (-15%); BDLL3 5,5 mi → 6,3 mi (13%); BDLL4 5,6 mi → 6,3 mi (13%); TPIS3 633,6 mi → 696,1 mi (10%); PLPL3 852,3 mi → 931,8 mi (9%); BALM4 186,5 mi → 170,3 mi (-9%); BRKM5 1,30 bi → 1,40 bi (8%)

## Peneira FIIs

Universo: 580 antes, 659 depois (380 em comum; só na base nova: AAGR11, ABTC11, ACWI11, AGGX11, AGRI11, ALUG11, APXR11, APXU11, ARGE11, AURO11, AUVP11, AZIN11, BBOI11, BBOV11, BBSD11; só na base antiga: AEFI11, AERO11, AFCR11, AFOF11, AGCX11, ALZM11, ALZT11, AQPA11, ARCT11, ASMT11, ASRF11, BARI11, BBFI11, BBPO11, BBVJ11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 380 | 0,4% | 12 | 0 |
| Liquidez diária (R$) | 356 | 0,7% | 41 | 9 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 347 | 0,0% | 21 | 1 |
| DY 12 meses (%) | 282 | 9,7% | 185 | 102 |
| P/VP | 344 | 0,5% | 11 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 196 | -4,0% | 9,0% | 88 |
| 2 meses so dias com negocio | 196 | -3,4% | 9,1% | 90 |
| 21 pregoes | 196 | -9,7% | 15,6% | 135 |
| 42 pregoes | 196 | -0,0% | 0,7% | 8 |
| 63 pregoes | 196 | -3,1% | 8,5% | 83 |

### O que muda no resultado do método

Ranqueados: 61 antes, 59 depois. Entraram 2, saíram 4, continuaram 57.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| RBRX11 | Volatilidade de 21.9% a.a., entre os 20% mais voláteis do grupo fof (corte em 21.7%) | 4º (fof) |
| CYCR11 | não estava na base | 8º (papel) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| PSEC11 | 1º (fof) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |
| PCIP11 | 4º (papel) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |
| TVRI11 | 4º (tijolo) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |
| PMLL11 | 20º (tijolo) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |

**Top 14 fof**: 13 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | JSAF11 |
| 2 | JSAF11 | CPTS11 |
| 3 | CPTS11 | HFOF11 |
| 4 | BTHF11 | RBRX11 (novo) |
| 5 | HFOF11 | BTHF11 |
| 6 | BCIA11 | BCIA11 |
| 7 | KFOF11 | SNEL11 |
| 8 | GARE11 | KFOF11 |
| 9 | SNEL11 | GARE11 |
| 10 | RINV11 | HGBL11 |
| 11 | HGBL11 | SEED11 |
| 12 | RZLC11 | RINV11 |
| 13 | SEED11 | SNME11 |
| 14 | SNME11 | RZLC11 |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | VRTA11 |
| 3 | VGIP11 | RZAK11 |
| 4 | PCIP11 | PORD11 |
| 5 | VGIR11 | VGIP11 |
| 6 | VRTA11 | VGIR11 |
| 7 | RBRY11 | KCRE11 |
| 8 | BTCI11 | CYCR11 (novo) |
| 9 | PORD11 | XPCI11 |
| 10 | KCRE11 | BTCI11 |
| 11 | CLIN11 | ICRI11 |
| 12 | XPCI11 | RBRY11 |
| 13 | ICRI11 | HGCR11 |
| 14 | HGCR11 | CLIN11 |
| 15 | MCCI11 | KNSC11 |
| 16 | KNIP11 | MCCI11 |
| 17 | KNSC11 | KNIP11 |
| 18 | KNHY11 | KNHY11 |
| 19 | KNUQ11 | KNUQ11 |
| 20 | MXRF11 | MXRF11 |

**Top 20 tijolo**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | JSRE11 |
| 5 | JSRE11 | HGRE11 |
| 6 | HGRE11 | RBRP11 |
| 7 | RCRB11 | RCRB11 |
| 8 | RBRP11 | VILG11 |
| 9 | FATN11 | XPLG11 |
| 10 | XPLG11 | FATN11 |
| 11 | VILG11 | HGRU11 |
| 12 | CPSH11 | AJFI11 |
| 13 | KNHF11 | KNHF11 |
| 14 | AJFI11 | CPSH11 |
| 15 | HGRU11 | BRCO11 |
| 16 | TJKB11 | HGBS11 |
| 17 | HGBS11 | TJKB11 |
| 18 | BRCO11 | LVBI11 |
| 19 | LVBI11 | KNRI11 (novo) |
| 20 | PMLL11 | HGLG11 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: CARE11 5,76 → 5,00 (-13%); RECR11 51,71 → 45,05 (-13%); CBOP11 27,89 → 30,65 (10%); RBDS11 1,55 → 1,70 (10%); PRSV11 27,63 → 25,03 (-9%); SPTW11 21,16 → 22,50 (6%); EMET11 8,89 → 9,44 (6%); CXTL11 364,00 → 385,00 (6%)

**Liquidez diária (R$)**: CXTL11 6.744 → 134.733 (1.898%); PDBM11 38 → 169 (347%); ICNE11 47 → 71 (50%); ADSH11 4,3 mi → 5,8 mi (35%); PEMA11 903 → 594 (-34%); RRES11 63 → 81 (30%); GSFI11 1,8 mi → 2,3 mi (28%); MIDW11 6,1 mi → 7,7 mi (27%)

**Volatilidade 1 ano (%)**: RECR11 27,7 → 30,9 (11%); SMRE11 29,9 → 28,6 (-4%); SNCI11 17,3 → 17,9 (4%); PLRI11 90,8 → 87,8 (-3%); XPLG11 17,2 → 17,7 (3%); HSAF11 17,1 → 17,6 (3%); CARE11 67,1 → 68,6 (2%); RECM11 23,8 → 24,3 (2%)

**Maior queda 1 ano (%)**: RECR11 -38,1 → -46,1 (21%); SNCI11 -19,4 → -23,2 (19%); HGBL11 -12,0 → -13,9 (16%); HSAF11 -18,8 → -21,5 (14%); XPLG11 -23,1 → -26,2 (13%); IRIM11 -27,4 → -23,7 (-13%); GARE11 -15,7 → -17,3 (10%); BTCI11 -21,4 → -23,0 (7%)

**DY 12 meses (%)**: BTAL11 2,47 → 35,07 (1.318%); IAAG11 2,13 → 21,52 (910%); OBAL11 8,47 → 41,51 (390%); BTRA11 1,97 → 9,31 (373%); LAFI11 2,46 → 10,09 (310%); HAAA11 1,10 → 4,02 (265%); FTCE11 2,64 → 8,18 (210%); PDBM11 4,50 → 12,15 (170%)

**P/VP**: CARE11 0,17 → 0,14 (-13%); RECR11 0,59 → 0,51 (-13%); CBOP11 0,39 → 0,43 (10%); RBDS11 0,06 → 0,07 (10%); PRSV11 0,31 → 0,28 (-9%); SPTW11 0,39 → 0,41 (6%); CXTL11 0,86 → 0,91 (6%); KOPA11 0,16 → 0,15 (-5%)

