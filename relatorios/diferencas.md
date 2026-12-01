# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-01 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-11-27 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | – | – | ('Connection aborted.', ConnectionResetError(104, 'Connection reset by peer')) |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,3% | 33 | 2 |
| Liquidez diária (R$) | 378 | 3,2% | 127 | 20 |
| Volatilidade 1 ano (%) | 394 | 0,0% | 1 | 0 |
| Maior queda 1 ano (%) | 400 | 0,0% | 2 | 0 |
| Valor de mercado (R$) | 582 | 0,3% | 33 | 2 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 258 | 24,2% | 24,8% | 210 |
| 2 meses so dias com negocio | 258 | 24,2% | 24,5% | 210 |
| 21 pregoes | 258 | -2,7% | 3,2% | 17 |
| 42 pregoes | 258 | 22,2% | 22,9% | 205 |
| 63 pregoes | 258 | 9,8% | 15,7% | 170 |

### O que muda no resultado do método

Ranqueados: 109 antes, 108 depois. Entraram 0, saíram 1, continuaram 108.

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| BRST3 | 73º  | Liquidez média diária R$ 0,9 mi abaixo de R$ 1 mi |

**Top 20**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | ALLD3 | ALLD3 |
| 3 | LREN3 | LREN3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | EUCA4 | EUCA4 |
| 7 | BMGB4 | BMGB4 |
| 8 | DEXP3 | DEXP3 |
| 9 | BLAU3 | BLAU3 |
| 10 | ABCB4 | GMAT3 |
| 11 | GMAT3 | JHSF3 |
| 12 | JHSF3 | ABCB4 |
| 13 | ALOS3 | ALOS3 |
| 14 | GOAU4 | FESA4 |
| 15 | FESA4 | GOAU4 |
| 16 | GGBR4 | VIVA3 |
| 17 | VIVA3 | GGBR4 |
| 18 | SYNE3 | WIZC3 (novo) |
| 19 | VALE3 | SYNE3 |
| 20 | PFRM3 | RECV3 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: TOKY3 3,23 → 7,10 (120%); MEAL3 0,79 → 0,63 (-20%); CVCB3 0,79 → 0,92 (16%); MGLU3 10,59 → 12,16 (15%); WEST3 3,69 → 4,22 (14%); LUXM4 2,87 → 3,27 (14%); VVEO3 0,53 → 0,60 (13%); AZEV3 16,25 → 14,16 (-13%)

**Liquidez diária (R$)**: FIEI3 26 → 0 (-100%); MAPT4 394 → 44 (-89%); MAPT3 48 → 12 (-75%); HETA4 147 → 250 (70%); CEEB5 1.640 → 543 (-67%); NEXP3 695 → 1.104 (59%); MEAL3 258.676 → 378.881 (46%); BRSR5 780 → 1.095 (40%)

**Volatilidade 1 ano (%)**: MEAL3 48,5 → 53,4 (10%); LUXM4 56,4 → 57,9 (3%); AGXY3 50,9 → 52,0 (2%); WEST3 67,0 → 68,3 (2%); CVCB3 73,1 → 74,4 (2%); HBRE3 59,1 → 60,0 (2%); HOOT4 53,3 → 54,2 (2%); MGLU3 74,6 → 75,7 (2%)

**Maior queda 1 ano (%)**: TXRX4 -24,7 → -26,9 (9%); NEXP3 -38,8 → -40,9 (5%); CTAX3 -63,2 → -60,0 (-5%); AZZA3 -55,3 → -53,4 (-3%); OBTC3 -49,2 → -50,4 (2%); FRAS3 -31,7 → -32,3 (2%); INEP3 -60,7 → -61,5 (1%); POMO3 -54,2 → -53,6 (-1%)

**Valor de mercado (R$)**: TOKY3 8,8 mi → 19,2 mi (120%); MEAL3 226,5 mi → 180,6 mi (-20%); CVCB3 415,2 mi → 483,5 mi (16%); MGLU3 8,22 bi → 9,44 bi (15%); WEST3 41,0 mi → 46,9 mi (14%); LUXM4 66,5 mi → 75,8 mi (14%); VVEO3 681,8 mi → 771,8 mi (13%); AZEV3 1,81 bi → 1,57 bi (-13%)

## Peneira FIIs

Universo: 650 antes, 576 depois (377 em comum; só na base nova: AEFI11, AERO11, AFCR11, AFOF11, AGCX11, ALZM11, ALZT11, AQPA11, ARCT11, ASMT11, BARI11, BBFI11, BBPO11, BBVJ11, BCFF11; só na base antiga: AAGR11, ABTC11, ACWI11, AGGX11, AGRI11, ALUG11, APXR11, APXU11, ARGE11, AUMT11, AURO11, AUVP11, AZIN11, BBOI11, BBOV11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 377 | 0,6% | 21 | 1 |
| Liquidez diária (R$) | 352 | 0,8% | 41 | 14 |
| Volatilidade 1 ano (%) | 321 | 0,1% | 5 | 0 |
| Maior queda 1 ano (%) | 347 | 0,0% | 4 | 0 |
| DY 12 meses (%) | 290 | 10,1% | 192 | 115 |
| P/VP | 344 | 0,7% | 19 | 3 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 202 | 2,1% | 3,0% | 14 |
| 2 meses so dias com negocio | 202 | 2,4% | 3,1% | 31 |
| 21 pregoes | 202 | -4,3% | 16,8% | 138 |
| 42 pregoes | 202 | 0,2% | 0,8% | 6 |
| 63 pregoes | 202 | -7,5% | 9,3% | 96 |

### O que muda no resultado do método

Ranqueados: 60 antes, 61 depois. Entraram 4, saíram 3, continuaram 57.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| PSEC11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 2º (fof) |
| TVRI11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 3º (tijolo) |
| VGIP11 | Volatilidade de 20.6% a.a., entre os 20% mais voláteis do grupo papel (corte em 19.7%) | 5º (papel) |
| PMLL11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 17º (tijolo) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| LIFE11 | 2º (tijolo) | Volatilidade de 25.2% a.a., entre os 20% mais voláteis do grupo tijolo (corte em 23.3%) |
| RBRX11 | 6º (fof) | Volatilidade de 21.4% a.a., entre os 20% mais voláteis do grupo fof (corte em 20.8%) |
| CYCR11 | 8º (papel) | não está na base nova |

**Top 14 fof**: 13 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | CPTS11 |
| 2 | CPTS11 | PSEC11 (novo) |
| 3 | BCIA11 | JSAF11 |
| 4 | HFOF11 | BCIA11 |
| 5 | KFOF11 | BTHF11 |
| 6 | RBRX11 | HFOF11 |
| 7 | BTHF11 | KFOF11 |
| 8 | GARE11 | GARE11 |
| 9 | HGBL11 | RINV11 |
| 10 | SEED11 | SNEL11 |
| 11 | SNEL11 | HGBL11 |
| 12 | RINV11 | RZLC11 |
| 13 | SNME11 | SEED11 |
| 14 | RZLC11 | SNME11 |

**Top 20 papel**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | VCJR11 |
| 2 | VCJR11 | HABT11 |
| 3 | HSAF11 | RZAK11 |
| 4 | RECR11 | RBRR11 |
| 5 | VRTA11 | VGIP11 (novo) |
| 6 | RZAK11 | RECR11 |
| 7 | PORD11 | HSAF11 |
| 8 | CYCR11 | VRTA11 |
| 9 | XPCI11 | VGIR11 |
| 10 | RBRY11 | RBRY11 |
| 11 | RBRR11 | PORD11 |
| 12 | ICRI11 | BTCI11 |
| 13 | BTCI11 | CLIN11 |
| 14 | VGIR11 | XPCI11 |
| 15 | CLIN11 | ICRI11 |
| 16 | HGCR11 | KNIP11 |
| 17 | KNIP11 | HGCR11 |
| 18 | KNHY11 | KNHY11 |
| 19 | HREC11 | HREC11 |
| 20 | KNSC11 | MCCI11 (novo) |

**Top 20 tijolo**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | LIFE11 | GTWR11 |
| 3 | GTWR11 | TVRI11 (novo) |
| 4 | JSRE11 | JSRE11 |
| 5 | HGRE11 | HGRE11 |
| 6 | RCRB11 | RCRB11 |
| 7 | VILG11 | VILG11 |
| 8 | FATN11 | FATN11 |
| 9 | RBRP11 | RBRP11 |
| 10 | TJKB11 | TJKB11 |
| 11 | CPSH11 | HGRU11 |
| 12 | HGRU11 | BRCO11 |
| 13 | BRCO11 | CPSH11 |
| 14 | KNHF11 | LVBI11 |
| 15 | LVBI11 | KNHF11 |
| 16 | HGBS11 | HGBS11 |
| 17 | XPLG11 | PMLL11 (novo) |
| 18 | HGLG11 | XPLG11 |
| 19 | KNRI11 | HGLG11 |
| 20 | ALZR11 | KNRI11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: CARE11 4,25 → 5,50 (29%); HGAG11 16,50 → 19,79 (20%); HRDF11 3,51 → 2,85 (-19%); RECD11 5,55 → 6,51 (17%); REIT11 61,01 → 51,01 (-16%); BGRB11 115,00 → 130,00 (13%); ERPA11 125,48 → 140,00 (12%); BPML11 84,11 → 92,89 (10%)

**Liquidez diária (R$)**: CYLD11 3 → 14 (400%); GFDL11 3.183 → 6.318 (98%); OXRL11 157.593 → 5.400 (-97%); GLPF11 60.532 → 104.902 (73%); PNPR11 318.482 → 508.958 (60%); PMRL11 2.732 → 3.932 (44%); HRDF11 1.572 → 2.081 (32%); CXTL11 4.502 → 5.851 (30%)

**Volatilidade 1 ano (%)**: SNME11 15,1 → 17,0 (13%); BPML11 20,8 → 23,0 (11%); BRCR11 20,8 → 22,5 (8%); AZPL11 7,0 → 7,4 (6%); HAAA11 70,6 → 67,0 (-5%); APTO11 29,5 → 30,9 (5%); FIIB11 11,5 → 12,0 (5%); EGAF11 14,2 → 14,8 (4%)

**Maior queda 1 ano (%)**: HRDF11 -49,7 → -56,0 (13%); SMRE11 -32,0 → -30,1 (-6%); HAAA11 -12,2 → -11,6 (-5%); RECM11 -33,8 → -32,0 (-5%); IAGR11 -24,0 → -24,8 (3%); SJAU11 -96,7 → -96,3 (-0%); RZZR11 -12,7 → -12,6 (-0%); ZAVI11 -21,7 → -21,7 (0%)

**DY 12 meses (%)**: CYLD11 -0,00 → 17,83 (-3,0 mi%); IBCR11 -0,00 → 19,95 (-1,2 mi%); RZZI11 -0,01 → 6,26 (-116.135%); LSOP11 0,01 → 3,23 (26.530%); RDLI11 0,70 → 41,54 (5.866%); CFII11 3,64 → 53,38 (1.365%); LRDI11 3,58 → 39,73 (1.010%); EDGA11 0,60 → 5,91 (890%)

**P/VP**: HIRE11 201,13 → 0,00 (-100%); LSOP11 201,03 → 1,07 (-99%); CARE11 0,12 → 0,16 (29%); HGAG11 0,70 → 0,84 (20%); HRDF11 0,46 → 0,37 (-19%); REIT11 0,21 → 0,17 (-16%); BRCR11 0,49 → 0,55 (13%); ERPA11 0,76 → 0,85 (12%)

