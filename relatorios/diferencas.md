# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-19 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-17 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,24 | 2026-12-17 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 17 | 0 |
| Liquidez diária (R$) | 374 | 2,1% | 82 | 16 |
| Volatilidade 1 ano (%) | 396 | 0,0% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 4 | 0 |
| Valor de mercado (R$) | 582 | 0,1% | 17 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 246 | 4,4% | 7,3% | 101 |
| 2 meses so dias com negocio | 246 | 4,5% | 7,3% | 101 |
| 21 pregoes | 246 | -0,7% | 1,9% | 18 |
| 42 pregoes | 246 | 24,3% | 24,8% | 210 |
| 63 pregoes | 246 | 32,8% | 33,2% | 212 |

### O que muda no resultado do método

Ranqueados: 106 antes, 106 depois. Entraram 1, saíram 1, continuaram 105.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| ROMI3 | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi | 78º  |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| DEXP3 | 6º  | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | DEXP3 | BMGB4 |
| 7 | BMGB4 | VIVA3 |
| 8 | VIVA3 | FESA4 |
| 9 | FESA4 | ABCB4 |
| 10 | ABCB4 | JHSF3 |
| 11 | GMAT3 | GMAT3 |
| 12 | JHSF3 | ALOS3 |
| 13 | ALOS3 | VULC3 |
| 14 | VULC3 | BLAU3 |
| 15 | GOAU4 | GOAU4 |
| 16 | BLAU3 | GGBR4 |
| 17 | SYNE3 | SYNE3 |
| 18 | GGBR4 | BRBI11 |
| 19 | BRBI11 | VALE3 |
| 20 | VALE3 | POMO4 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: PMAM3 0,11 → 0,13 (18%); TOKY3 4,51 → 5,07 (12%); ECOM3 0,80 → 0,88 (10%); YDUQ3 10,87 → 9,81 (-10%); BDLL3 4,98 → 4,50 (-10%); BDLL4 3,29 → 3,00 (-9%); HETA4 5,53 → 6,00 (8%); TEND3 17,06 → 15,80 (-7%)

**Liquidez diária (R$)**: PEAB4 1.115 → 28.227 (2.433%); ARND3 111 → 0 (-100%); AMBP3 16.208 → 6.425 (-60%); SOND6 2.912 → 1.476 (-49%); RCSL3 106.346 → 57.516 (-46%); PEAB3 1.269 → 1.744 (37%); BALM3 314 → 205 (-35%); BSLI3 699 → 477 (-32%)

**Volatilidade 1 ano (%)**: CEBR6 32,2 → 30,4 (-6%); CEBR3 26,9 → 26,1 (-3%); LEVE3 30,4 → 29,7 (-2%); YDUQ3 50,8 → 51,9 (2%); ORVR3 34,6 → 34,0 (-2%); ECOM3 71,4 → 72,5 (2%); CRPG5 55,9 → 55,1 (-1%); PGMN3 54,9 → 54,2 (-1%)

**Maior queda 1 ano (%)**: BALM3 -33,3 → -35,9 (8%); CLSC4 -16,8 → -17,9 (7%); UNIP5 -40,1 → -42,6 (6%); AERI3 -57,9 → -54,5 (-6%); CLSC3 -14,7 → -15,3 (4%); NEXP3 -43,1 → -44,8 (4%); TGMA3 -41,0 → -42,3 (3%); JFEN3 -65,5 → -63,7 (-3%)

**Valor de mercado (R$)**: PMAM3 463,9 mi → 548,3 mi (18%); TOKY3 12,2 mi → 13,7 mi (12%); ECOM3 32,0 mi → 35,2 mi (10%); YDUQ3 2,98 bi → 2,69 bi (-10%); BDLL3 6,3 mi → 5,7 mi (-10%); BDLL4 6,3 mi → 5,8 mi (-9%); HETA4 20,8 mi → 22,5 mi (8%); TEND3 2,09 bi → 1,94 bi (-7%)

## Peneira FIIs

Universo: 659 antes, 581 depois (380 em comum; só na base nova: , AEFI11, AERO11, AFCR11, AFOF11, AGCX11, ALZM11, ALZT11, AQPA11, ARCT11, ASMT11, ASRF11, BARI11, BBFI11, BBPO11; só na base antiga: AAGR11, ABTC11, ACWI11, AGGX11, AGRI11, ALUG11, APXR11, APXU11, ARGE11, AURO11, AUVP11, AZIN11, BBOI11, BBOV11, BBSD11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 380 | 0,5% | 16 | 2 |
| Liquidez diária (R$) | 356 | 0,7% | 31 | 3 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 2 | 0 |
| Maior queda 1 ano (%) | 346 | 0,0% | 9 | 1 |
| DY 12 meses (%) | 293 | 10,4% | 204 | 115 |
| P/VP | 344 | 0,5% | 16 | 2 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 197 | -4,3% | 8,1% | 81 |
| 2 meses so dias com negocio | 197 | -3,9% | 8,8% | 85 |
| 21 pregoes | 197 | -9,1% | 14,2% | 136 |
| 42 pregoes | 197 | 0,0% | 0,8% | 0 |
| 63 pregoes | 197 | -3,4% | 8,1% | 83 |

### O que muda no resultado do método

Ranqueados: 59 antes, 60 depois. Entraram 4, saíram 3, continuaram 56.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| PSEC11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 1º (fof) |
| IRIM11 | Volatilidade de 21.6% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.6%) | 5º (papel) |
| TVRI11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 6º (tijolo) |
| PMLL11 | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII | 20º (tijolo) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| RBRX11 | 4º (fof) | Volatilidade de 22.0% a.a., entre os 20% mais voláteis do grupo fof (corte em 21.8%) |
| VGIP11 | 5º (papel) | Volatilidade de 20.6% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.4%) |
| CYCR11 | 8º (papel) | não está na base nova |

**Top 14 fof**: 13 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | PSEC11 (novo) |
| 2 | CPTS11 | JSAF11 |
| 3 | HFOF11 | CPTS11 |
| 4 | RBRX11 | BTHF11 |
| 5 | BTHF11 | HFOF11 |
| 6 | BCIA11 | BCIA11 |
| 7 | SNEL11 | KFOF11 |
| 8 | KFOF11 | GARE11 |
| 9 | GARE11 | SNEL11 |
| 10 | HGBL11 | RINV11 |
| 11 | SEED11 | HGBL11 |
| 12 | RINV11 | RZLC11 |
| 13 | SNME11 | SEED11 |
| 14 | RZLC11 | SNME11 |

**Top 20 papel**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | VRTA11 | RZAK11 |
| 3 | RZAK11 | VRTA11 |
| 4 | PORD11 | VGIR11 |
| 5 | VGIP11 | IRIM11 (novo) |
| 6 | VGIR11 | PORD11 |
| 7 | KCRE11 | BTCI11 |
| 8 | CYCR11 | RBRY11 |
| 9 | XPCI11 | KCRE11 |
| 10 | BTCI11 | CLIN11 |
| 11 | ICRI11 | XPCI11 |
| 12 | RBRY11 | ICRI11 |
| 13 | HGCR11 | HGCR11 |
| 14 | CLIN11 | MCCI11 |
| 15 | KNSC11 | KNHY11 |
| 16 | MCCI11 | KNSC11 |
| 17 | KNIP11 | KNIP11 |
| 18 | KNHY11 | HREC11 (novo) |
| 19 | KNUQ11 | KNUQ11 |
| 20 | MXRF11 | MXRF11 |

**Top 20 tijolo**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | JSRE11 |
| 5 | HGRE11 | HGRE11 |
| 6 | RBRP11 | TVRI11 (novo) |
| 7 | RCRB11 | RBRP11 |
| 8 | VILG11 | RCRB11 |
| 9 | XPLG11 | FATN11 |
| 10 | FATN11 | XPLG11 |
| 11 | HGRU11 | VILG11 |
| 12 | AJFI11 | HGRU11 |
| 13 | KNHF11 | AJFI11 |
| 14 | CPSH11 | CPSH11 |
| 15 | BRCO11 | KNHF11 |
| 16 | HGBS11 | TJKB11 |
| 17 | TJKB11 | BRCO11 |
| 18 | LVBI11 | HGBS11 |
| 19 | KNRI11 | LVBI11 |
| 20 | HGLG11 | PMLL11 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: EDGA11 12,07 → 15,99 (32%); HGAG11 19,48 → 15,00 (-23%); CARE11 5,00 → 6,00 (20%); CBOP11 30,65 → 26,00 (-15%); RECR11 45,05 → 50,42 (12%); PEMA11 23,36 → 21,00 (-10%); DAMA11 4,90 → 4,46 (-9%); HAAA11 50,00 → 53,99 (8%)

**Liquidez diária (R$)**: BTWR11 4 → 0 (-100%); DAYM11 6.281 → 8.136 (30%); PEMA11 594 → 423 (-29%); LAFI11 169 → 200 (19%); FAMB11 9.627 → 11.394 (18%); NVHO11 3.297 → 3.876 (18%); SJAU11 785 → 665 (-15%); EDGA11 16.167 → 18.140 (12%)

**Volatilidade 1 ano (%)**: IRIM11 21,6 → 19,3 (-11%); RECR11 30,9 → 32,9 (7%); VGIR11 17,6 → 18,5 (5%); GARE11 12,3 → 12,9 (5%); SMRE11 28,6 → 27,3 (-5%); CBOP11 54,5 → 56,9 (4%); CARE11 68,6 → 71,0 (3%); KNUQ11 10,2 → 10,5 (3%)

**Maior queda 1 ano (%)**: NAUI11 -10,6 → -1,6 (-85%); DAYM11 -13,5 → -15,5 (15%); EQIR11 -13,5 → -14,9 (11%); PEMA11 -48,1 → -53,3 (11%); NEWL11 -15,7 → -17,4 (10%); ICDI11 -14,1 → -15,5 (10%); JASC11 -18,1 → -16,5 (-9%); GAME11 -15,4 → -16,6 (8%)

**DY 12 meses (%)**: CYLD11 -0,00 → 24,78 (-3,9 mi%); IBCR11 -0,00 → 20,91 (-1,2 mi%); RZZI11 -0,01 → 6,26 (-98.715%); RDLI11 0,70 → 41,54 (5.817%); EDGA11 0,23 → 4,92 (2.060%); CNES11 0,16 → 3,55 (2.057%); EXES11 0,97 → 16,60 (1.609%); BTHI11 0,79 → 11,45 (1.342%)

**P/VP**: EDGA11 0,29 → 0,38 (32%); HGAG11 0,83 → 0,64 (-23%); CARE11 0,14 → 0,17 (20%); CBOP11 0,43 → 0,36 (-15%); RECR11 0,51 → 0,57 (12%); PEMA11 0,38 → 0,34 (-10%); DAMA11 0,74 → 0,68 (-9%); HAAA11 0,74 → 0,79 (8%)

