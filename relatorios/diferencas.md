# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-16 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-15 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,31 | 2026-12-15 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,0% | 25 | 1 |
| Liquidez diária (R$) | 374 | 2,0% | 87 | 14 |
| Volatilidade 1 ano (%) | 396 | 0,0% | 2 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 9 | 0 |
| Valor de mercado (R$) | 582 | 0,0% | 25 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 245 | 1,1% | 6,5% | 81 |
| 2 meses so dias com negocio | 245 | 1,1% | 6,5% | 80 |
| 21 pregoes | 245 | -1,1% | 2,1% | 11 |
| 42 pregoes | 245 | 24,1% | 24,4% | 193 |
| 63 pregoes | 245 | 28,8% | 29,4% | 208 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 0, saíram 0, continuaram 107.

**Top 20**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | VLID3 |
| 5 | BMGB4 | MDIA3 |
| 6 | VLID3 | DEXP3 |
| 7 | DEXP3 | BMGB4 |
| 8 | VIVA3 | VIVA3 |
| 9 | FESA4 | FESA4 |
| 10 | GMAT3 | BBDC4 |
| 11 | ALOS3 | GMAT3 |
| 12 | JHSF3 | JHSF3 |
| 13 | BBDC4 | ALOS3 |
| 14 | GOAU4 | GOAU4 |
| 15 | BLAU3 | VULC3 |
| 16 | GGBR4 | GGBR4 |
| 17 | VULC3 | SYNE3 |
| 18 | SYNE3 | BRBI11 |
| 19 | BRBI11 | VALE3 |
| 20 | VALE3 | BLAU3 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: AZEV4 0,71 → 0,87 (23%); PDGR3 0,14 → 0,12 (-14%); BALM4 14,50 → 16,00 (10%); NORD3 1,14 → 1,25 (10%); FESA3 8,11 → 8,89 (10%); PMAM3 0,11 → 0,12 (9%); COCE3 30,50 → 28,00 (-8%); HOOT4 7,39 → 7,99 (8%)

**Liquidez diária (R$)**: COCE3 145 → 412 (184%); JOPA3 95 → 0 (-100%); DOHL3 29 → 59 (100%); HBTS5 779 → 1.553 (99%); WLMM3 607 → 229 (-62%); CRPG6 1.304 → 685 (-47%); FHER3 10.384 → 6.108 (-41%); BSLI3 2.946 → 2.082 (-29%)

**Volatilidade 1 ano (%)**: UNIP3 30,1 → 27,8 (-8%); UNIP6 34,2 → 31,6 (-7%); IRBR3 35,6 → 34,3 (-4%); PDGR3 75,3 → 76,7 (2%); AZEV4 107,6 → 109,5 (2%); CAMB3 32,3 → 32,9 (2%); RCSL4 120,4 → 118,5 (-2%); UGPA3 32,2 → 31,7 (-1%)

**Maior queda 1 ano (%)**: CAMB3 -39,5 → -43,2 (9%); RAPT3 -46,0 → -49,1 (7%); BRSR6 -39,7 → -42,3 (6%); ITUB3 -22,9 → -24,3 (6%); ITUB4 -24,0 → -25,5 (6%); PSSA3 -26,0 → -27,4 (6%); DEXP3 -28,2 → -29,7 (5%); BBSE3 -19,8 → -20,9 (5%)

**Valor de mercado (R$)**: AZEV4 79,0 mi → 96,8 mi (23%); PDGR3 3,8 mi → 3,3 mi (-14%); BALM4 169,1 mi → 186,5 mi (10%); NORD3 7,5 mi → 8,3 mi (10%); FESA3 2,02 bi → 2,21 bi (10%); PMAM3 463,9 mi → 506,1 mi (9%); COCE3 2,08 bi → 1,91 bi (-8%); HOOT4 58,3 mi → 63,1 mi (8%)

## Peneira FIIs

Universo: 658 antes, 580 depois (380 em comum; só na base nova: AEFI11, AERO11, AFCR11, AFOF11, AGCX11, ALZM11, ALZT11, AQPA11, ARCT11, ASMT11, ASRF11, BARI11, BBFI11, BBPO11, BBVJ11; só na base antiga: AAGR11, ABTC11, ACWI11, AGGX11, AGRI11, ALUG11, APXR11, APXU11, ARGE11, AURO11, AUVP11, AZIN11, BBOI11, BBOV11, BBSD11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 380 | 0,6% | 20 | 0 |
| Liquidez diária (R$) | 354 | 0,7% | 44 | 11 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 3 | 0 |
| Maior queda 1 ano (%) | 344 | 0,0% | 19 | 3 |
| DY 12 meses (%) | 293 | 10,8% | 198 | 120 |
| P/VP | 345 | 0,6% | 17 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 196 | -4,5% | 9,9% | 98 |
| 2 meses so dias com negocio | 196 | -4,3% | 10,2% | 102 |
| 21 pregoes | 196 | -8,3% | 14,3% | 128 |
| 42 pregoes | 196 | -0,0% | 0,7% | 5 |
| 63 pregoes | 196 | -3,2% | 8,8% | 89 |

### O que muda no resultado do método

Ranqueados: 60 antes, 61 depois. Entraram 4, saíram 3, continuaram 57.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| PSEC11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 1º (fof) |
| VGIP11 | Volatilidade de 20.6% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.1%) | 4º (papel) |
| TVRI11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 4º (tijolo) |
| PMLL11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 20º (tijolo) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| HSAF11 | 4º (papel) | Liquidez média diária R$ 0,5 mi abaixo de R$ 0,5 mi |
| RBRX11 | 5º (fof) | Volatilidade de 21.9% a.a., entre os 20% mais voláteis do grupo fof (corte em 21.6%) |
| CYCR11 | 7º (papel) | não está na base nova |

**Top 14 fof**: 13 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | PSEC11 (novo) |
| 2 | CPTS11 | CPTS11 |
| 3 | HFOF11 | JSAF11 |
| 4 | BCIA11 | HFOF11 |
| 5 | RBRX11 | BTHF11 |
| 6 | KFOF11 | BCIA11 |
| 7 | BTHF11 | KFOF11 |
| 8 | GARE11 | GARE11 |
| 9 | SNEL11 | SNEL11 |
| 10 | HGBL11 | RINV11 |
| 11 | SEED11 | HGBL11 |
| 12 | RINV11 | RZLC11 |
| 13 | RZLC11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RECR11 | RZAK11 |
| 3 | VRTA11 | RECR11 |
| 4 | HSAF11 | VGIP11 (novo) |
| 5 | RZAK11 | VGIR11 |
| 6 | PORD11 | VRTA11 |
| 7 | CYCR11 | RBRY11 |
| 8 | KCRE11 | PORD11 |
| 9 | VGIR11 | BTCI11 |
| 10 | BTCI11 | CLIN11 |
| 11 | RBRY11 | KCRE11 |
| 12 | ICRI11 | XPCI11 |
| 13 | XPCI11 | ICRI11 |
| 14 | HGCR11 | HGCR11 |
| 15 | CLIN11 | MCCI11 |
| 16 | KNIP11 | KNIP11 |
| 17 | KNHY11 | KNHY11 |
| 18 | KNSC11 | KNSC11 |
| 19 | MCCI11 | HREC11 (novo) |
| 20 | KNUQ11 | KNUQ11 |

**Top 20 tijolo**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | FAED11 |
| 2 | FAED11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | TVRI11 (novo) |
| 5 | HGRE11 | JSRE11 |
| 6 | RCRB11 | HGRE11 |
| 7 | VILG11 | RCRB11 |
| 8 | FATN11 | RBRP11 |
| 9 | RBRP11 | FATN11 |
| 10 | CPSH11 | VILG11 |
| 11 | KNHF11 | AJFI11 |
| 12 | BRCO11 | CPSH11 |
| 13 | AJFI11 | KNHF11 |
| 14 | HGRU11 | HGRU11 |
| 15 | TJKB11 | BRCO11 |
| 16 | XPLG11 | XPLG11 |
| 17 | HGBS11 | TJKB11 |
| 18 | LVBI11 | HGBS11 |
| 19 | KNRI11 | LVBI11 |
| 20 | HGLG11 | PMLL11 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: HRDF11 2,79 → 2,29 (-18%); CXRI11 63,88 → 54,06 (-15%); RBDS11 1,75 → 1,55 (-11%); PLTB11 1,00 → 0,90 (-10%); NEWU11 114,97 → 104,00 (-10%); PDBM11 105,00 → 115,00 (10%); URHF11 57,99 → 52,50 (-9%); FZDA11 100,00 → 109,11 (9%)

**Liquidez diária (R$)**: PDBM11 5 → 38 (640%); TSNC11 1 → 6 (300%); ATSA11 30.030 → 567 (-98%); CXRI11 19.006 → 35.527 (87%); DAYM11 3.615 → 5.435 (50%); RZLC11 1,2 mi → 1,7 mi (40%); CARE11 8.870 → 5.845 (-34%); CNES11 313.551 → 414.950 (32%)

**Volatilidade 1 ano (%)**: CXRI11 32,5 → 36,5 (12%); VVMR11 21,3 → 22,9 (7%); NEWU11 30,2 → 31,9 (5%); FAED11 17,5 → 18,4 (5%); URHF11 32,2 → 33,6 (4%); VGRI11 27,1 → 27,9 (3%); CPTS11 15,1 → 15,5 (3%); AFHI11 9,1 → 9,4 (3%)

**Maior queda 1 ano (%)**: FAED11 -11,2 → -16,0 (42%); RBIC11 -5,5 → -7,2 (32%); CXRI11 -20,9 → -26,9 (29%); KNCR11 -6,7 → -7,7 (15%); HRDF11 -56,9 → -64,7 (14%); PATA11 -16,4 → -14,3 (-13%); KNSC11 -14,1 → -15,6 (11%); HGRE11 -21,5 → -23,7 (10%)

**DY 12 meses (%)**: CYLD11 -0,00 → 26,76 (-4,2 mi%); IBCR11 -0,00 → 20,09 (-1,1 mi%); RZZI11 -0,01 → 6,26 (-98.715%); RDLI11 0,70 → 41,54 (5.817%); EDGA11 0,22 → 6,52 (2.893%); CNES11 0,17 → 3,41 (1.888%); EXES11 0,97 → 16,34 (1.582%); GCRI11 1,29 → 18,31 (1.318%)

**P/VP**: HRDF11 0,37 → 0,30 (-18%); CXRI11 0,83 → 0,70 (-15%); RBDS11 0,07 → 0,06 (-11%); NEWU11 1,23 → 1,11 (-10%); PDBM11 0,93 → 1,02 (10%); URHF11 0,60 → 0,54 (-9%); FZDA11 1,06 → 1,15 (9%); VVRI11 0,84 → 0,91 (9%)

