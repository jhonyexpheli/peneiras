# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | – | – | 502 Server Error: Bad Gateway for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.432/dados?formato=json&dataInicial=14/08/2026&dataFinal=12/12/2026 |
| CDI (% a.a.) | – | – | 503 Server Error: Service Unavailable for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.4389/dados?formato=json&dataInicial=14/08/2026&dataFinal=12/12/2026 |
| IPCA 12 meses (%) | – | – | 503 Server Error: Service Unavailable for url: https://api.bcb.gov.br/dados/serie/bcdata.sgs.13522/dados?formato=json&dataInicial=14/08/2026&dataFinal=12/12/2026 |
| NTN-B, juro real (% a.a.) | – | – | HTTPSConnectionPool(host='www.tesourotransparente.gov.br', port=443): Max retries exceeded with url: /ckan/dataset/df56aa42-484a-4a59-8184-7676580c81e3/resource/796d2059-14e9-44e3-80c9-2d9e30b405c1/do |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,0% | 23 | 1 |
| Liquidez diária (R$) | 375 | 1,7% | 66 | 9 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 8 | 1 |
| Valor de mercado (R$) | 582 | 0,0% | 23 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 248 | 0,0% | 5,6% | 64 |
| 2 meses so dias com negocio | 248 | 0,0% | 5,6% | 64 |
| 21 pregoes | 248 | -1,0% | 1,7% | 8 |
| 42 pregoes | 248 | 22,5% | 23,5% | 195 |
| 63 pregoes | 248 | 24,3% | 25,6% | 205 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 1, saíram 1, continuaram 106.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| DIRR3 | Volatilidade de 48.8% a.a. entre os 20% mais voláteis (corte em 48.4%) | 24º  |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| EUCA4 | 7º  | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | BMGB4 | BMGB4 |
| 6 | VLID3 | VLID3 |
| 7 | EUCA4 | DEXP3 |
| 8 | DEXP3 | VIVA3 |
| 9 | VIVA3 | GMAT3 |
| 10 | GMAT3 | FESA4 |
| 11 | FESA4 | JHSF3 |
| 12 | JHSF3 | ALOS3 |
| 13 | ALOS3 | BLAU3 |
| 14 | BLAU3 | GOAU4 |
| 15 | ABCB4 | ABCB4 |
| 16 | GOAU4 | VULC3 |
| 17 | VULC3 | BBDC4 |
| 18 | BBDC4 | BRBI11 |
| 19 | BRBI11 | GGBR4 (novo) |
| 20 | SYNE3 | SYNE3 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: ESPA3 5,38 → 6,79 (26%); ONCO3 0,44 → 0,38 (-14%); MAPT3 2,51 → 2,85 (14%); BALM4 17,50 → 15,35 (-12%); AGXY3 0,19 → 0,17 (-11%); HAPV3 6,64 → 5,95 (-10%); CVCB3 0,73 → 0,67 (-8%); AZEV4 0,62 → 0,67 (8%)

**Liquidez diária (R$)**: MAPT3 12 → 82 (589%); PEAB4 170 → 808 (376%); CLSC3 32.889 → 9.676 (-71%); BSLI3 6.393 → 3.127 (-51%); CALI3 2.220 → 1.339 (-40%); BSLI4 3.014 → 1.834 (-39%); LEVE3 31,6 mi → 21,8 mi (-31%); MRSA3B 2.767 → 2.036 (-26%)

**Volatilidade 1 ano (%)**: ESPA3 59,8 → 64,3 (7%); BIOM3 71,5 → 69,3 (-3%); BALM4 59,3 → 60,7 (2%); LOGN3 34,8 → 34,1 (-2%); AGXY3 53,1 → 54,0 (2%); FHER3 41,5 → 40,8 (-2%); PRIO3 38,4 → 39,0 (2%); LAND3 42,0 → 41,4 (-1%)

**Maior queda 1 ano (%)**: PEAB4 -15,0 → -20,1 (34%); EALT3 -28,8 → -31,9 (11%); MNDL3 -21,1 → -19,0 (-10%); HYPE3 -27,1 → -24,7 (-9%); SMFT3 -43,2 → -39,5 (-8%); CEAB3 -53,0 → -48,9 (-8%); RECV3 -33,8 → -36,0 (7%); CYRE3 -56,2 → -53,3 (-5%)

**Valor de mercado (R$)**: ESPA3 194,4 mi → 245,4 mi (26%); ONCO3 499,4 mi → 431,3 mi (-14%); MAPT3 2,3 mi → 2,6 mi (14%); BALM4 204,0 mi → 179,0 mi (-12%); AGXY3 3,8 mi → 3,4 mi (-11%); HAPV3 3,34 bi → 2,99 bi (-10%); CVCB3 383,7 mi → 352,1 mi (-8%); AZEV4 69,0 mi → 74,5 mi (8%)

## Peneira FIIs

Universo: 580 antes, 657 depois (379 em comum; só na base nova: AAGR11, ABTC11, ACWI11, AGGX11, AGRI11, ALUG11, APXR11, APXU11, ARGE11, AURO11, AUVP11, AZIN11, BBOI11, BBOV11, BBSD11; só na base antiga: AEFI11, AERO11, AFCR11, AFOF11, AGCX11, ALZM11, ALZT11, AQPA11, ARCT11, ASMT11, ASRF11, BARI11, BBFI11, BBPO11, BBVJ11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 379 | 0,3% | 10 | 0 |
| Liquidez diária (R$) | 353 | 1,0% | 43 | 12 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 343 | 0,0% | 6 | 0 |
| DY 12 meses (%) | 284 | 9,3% | 186 | 102 |
| P/VP | 346 | 0,3% | 10 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 195 | -5,6% | 12,1% | 110 |
| 2 meses so dias com negocio | 195 | -5,4% | 12,2% | 111 |
| 21 pregoes | 195 | -8,2% | 16,7% | 134 |
| 42 pregoes | 195 | -0,5% | 1,1% | 5 |
| 63 pregoes | 195 | -4,6% | 8,7% | 87 |

### O que muda no resultado do método

Ranqueados: 61 antes, 60 depois. Entraram 3, saíram 4, continuaram 57.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| RBRX11 | Volatilidade de 21.8% a.a., entre os 20% mais voláteis do grupo fof (corte em 21.6%) | 6º (fof) |
| CYCR11 | não estava na base | 7º (papel) |
| KCRE11 | Liquidez média diária R$ 0,5 mi abaixo de R$ 0,5 mi | 8º (papel) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| PSEC11 | 1º (fof) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |
| VGIP11 | 5º (papel) | Volatilidade de 20.6% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.1%) |
| TVRI11 | 5º (tijolo) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |
| PMLL11 | 20º (tijolo) | Sem informe mensal de FII na CVM: Fiagro, FI-Infra ou fundo sem cadastro como FII |

**Top 14 fof**: 13 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | JSAF11 |
| 2 | JSAF11 | CPTS11 |
| 3 | CPTS11 | HFOF11 |
| 4 | BTHF11 | KFOF11 |
| 5 | HFOF11 | BCIA11 |
| 6 | BCIA11 | RBRX11 (novo) |
| 7 | KFOF11 | BTHF11 |
| 8 | GARE11 | SNEL11 |
| 9 | SNEL11 | GARE11 |
| 10 | RINV11 | HGBL11 |
| 11 | HGBL11 | SEED11 |
| 12 | RZLC11 | RINV11 |
| 13 | SEED11 | RZLC11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | RECR11 |
| 3 | RECR11 | VRTA11 |
| 4 | VRTA11 | HSAF11 |
| 5 | VGIP11 | RZAK11 |
| 6 | HSAF11 | PORD11 |
| 7 | RBRY11 | CYCR11 (novo) |
| 8 | VGIR11 | KCRE11 (novo) |
| 9 | PORD11 | VGIR11 |
| 10 | BTCI11 | BTCI11 |
| 11 | CLIN11 | ICRI11 |
| 12 | XPCI11 | RBRY11 |
| 13 | ICRI11 | XPCI11 |
| 14 | HGCR11 | KNIP11 |
| 15 | KNHY11 | HGCR11 |
| 16 | KNIP11 | CLIN11 |
| 17 | HREC11 | KNHY11 |
| 18 | KNSC11 | KNSC11 |
| 19 | MCCI11 | KNUQ11 |
| 20 | KNUQ11 | HREC11 |

**Top 20 tijolo**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | FAED11 | FAED11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | JSRE11 |
| 5 | TVRI11 | HGRE11 |
| 6 | HGRE11 | RCRB11 |
| 7 | RCRB11 | VILG11 |
| 8 | VILG11 | RBRP11 |
| 9 | FATN11 | FATN11 |
| 10 | RBRP11 | AJFI11 |
| 11 | CPSH11 | CPSH11 |
| 12 | AJFI11 | KNHF11 |
| 13 | KNHF11 | HGRU11 |
| 14 | TJKB11 | BRCO11 |
| 15 | HGRU11 | LVBI11 |
| 16 | BRCO11 | HGBS11 |
| 17 | LVBI11 | TJKB11 |
| 18 | HGBS11 | XPLG11 |
| 19 | XPLG11 | HGLG11 (novo) |
| 20 | PMLL11 | KNRI11 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: RRES11 10,00 → 8,50 (-15%); ICDI11 105,00 → 97,00 (-8%); FZDA11 107,90 → 99,80 (-8%); BICE11 375,00 → 350,00 (-7%); CACR11 8,25 → 8,78 (6%); APTO11 5,93 → 6,30 (6%); VGIR11 8,19 → 7,71 (-6%); VOTS11 87,00 → 91,98 (6%)

**Liquidez diária (R$)**: BTHI11 22.206 → 177.063 (697%); AJFI11 645.754 → 3,1 mi (375%); GSFI11 654.061 → 1,8 mi (169%); TRNT11 18.951 → 28.482 (50%); FPNG11 65 → 97 (50%); BTSI11 8 → 5 (-33%); PQAG11 3.706 → 2.519 (-32%); VXXV11 12,0 mi → 15,6 mi (29%)

**Volatilidade 1 ano (%)**: VGIR11 16,1 → 17,1 (7%); SAPI11 17,4 → 18,0 (4%); HPDP11 28,1 → 27,3 (-3%); LAFI11 29,0 → 29,7 (3%); RECT11 18,0 → 18,3 (2%); VVMR11 21,0 → 21,3 (2%); ALZR11 12,3 → 12,5 (2%); APTO11 33,4 → 34,0 (2%)

**Maior queda 1 ano (%)**: HGRE11 -18,0 → -21,2 (18%); RECR11 -23,2 → -24,9 (7%); PATC11 -21,0 → -22,3 (6%); ITRI11 -26,6 → -28,1 (6%); KNCR11 -6,4 → -6,7 (5%); VGIR11 -21,4 → -22,5 (5%); RBHY11 -37,3 → -39,1 (5%); IBBP11 -37,8 → -39,5 (5%)

**DY 12 meses (%)**: BTAL11 2,50 → 34,52 (1.281%); IAAG11 2,10 → 21,17 (908%); OBAL11 8,47 → 41,51 (390%); BTRA11 2,00 → 9,40 (370%); LAFI11 2,69 → 9,83 (266%); HAAA11 1,04 → 3,79 (265%); FTCE11 2,64 → 8,18 (210%); PDBM11 4,93 → 13,30 (170%)

**P/VP**: ICDI11 1,05 → 0,97 (-8%); FZDA11 1,14 → 1,05 (-8%); BICE11 0,48 → 0,45 (-7%); CACR11 0,09 → 0,10 (6%); APTO11 0,78 → 0,82 (6%); VGIR11 0,86 → 0,81 (-6%); VOTS11 0,99 → 1,05 (6%); LAFI11 0,98 → 1,03 (5%)

