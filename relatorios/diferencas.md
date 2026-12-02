# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-02 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-11-30 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,63 | 2026-10-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,28 | 2026-11-30 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,3% | 43 | 2 |
| Liquidez diária (R$) | 377 | 2,3% | 98 | 17 |
| Volatilidade 1 ano (%) | 394 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 400 | 0,0% | 3 | 1 |
| Valor de mercado (R$) | 582 | 0,3% | 43 | 2 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 255 | -2,7% | 3,6% | 26 |
| 2 meses so dias com negocio | 255 | -2,7% | 3,7% | 26 |
| 21 pregoes | 255 | -1,6% | 2,5% | 8 |
| 42 pregoes | 255 | 26,4% | 27,4% | 213 |
| 63 pregoes | 255 | 13,5% | 18,4% | 178 |

### O que muda no resultado do método

Ranqueados: 108 antes, 108 depois. Entraram 0, saíram 0, continuaram 108.

**Top 20**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | ALLD3 | LREN3 |
| 3 | LREN3 | MDIA3 |
| 4 | MDIA3 | ALLD3 |
| 5 | VLID3 | VLID3 |
| 6 | EUCA4 | EUCA4 |
| 7 | BMGB4 | BMGB4 |
| 8 | DEXP3 | DEXP3 |
| 9 | BLAU3 | ABCB4 |
| 10 | GMAT3 | BLAU3 |
| 11 | JHSF3 | GMAT3 |
| 12 | ABCB4 | JHSF3 |
| 13 | ALOS3 | VIVA3 |
| 14 | FESA4 | ALOS3 |
| 15 | GOAU4 | FESA4 |
| 16 | VIVA3 | GOAU4 |
| 17 | GGBR4 | GGBR4 |
| 18 | WIZC3 | SYNE3 |
| 19 | SYNE3 | VALE3 (novo) |
| 20 | RECV3 | BBDC4 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: FASA3 5,75 → 3,01 (-48%); MAPT4 2,20 → 2,90 (32%); AZEV3 14,16 → 11,50 (-19%); PMAM3 0,20 → 0,17 (-15%); HBOR3 1,10 → 1,25 (14%); IGTI3 3,01 → 3,40 (13%); RSID3 1,70 → 1,92 (13%); MOVI3 8,06 → 7,05 (-13%)

**Liquidez diária (R$)**: MAPT4 44 → 178 (306%); CEEB5 543 → 1.230 (127%); GEPA3 1.212 → 157 (-87%); TOKY3 45.559 → 79.421 (74%); MNDL3 3.255 → 4.905 (51%); RAIZ4 987.377 → 488.203 (-51%); RSID3 16.381 → 23.308 (42%); IGTI4 4.273 → 5.785 (35%)

**Volatilidade 1 ano (%)**: IGTI3 42,3 → 43,7 (3%); LAND3 42,7 → 41,7 (-2%); RSID3 57,5 → 58,8 (2%); RENT4 50,4 → 51,5 (2%); RENT3 47,0 → 48,0 (2%); ENMT4 62,6 → 61,3 (-2%); CGAS5 20,9 → 20,5 (-2%); CBAV3 21,0 → 20,6 (-2%)

**Maior queda 1 ano (%)**: CEEB5 -15,6 → -19,8 (27%); EKTR4 -14,4 → -16,2 (13%); RAPT3 -38,5 → -40,5 (5%); POMO4 -53,8 → -52,5 (-2%); POMO3 -53,6 → -52,6 (-2%); TELB3 -36,3 → -36,9 (2%); DOTZ3 -60,1 → -60,6 (1%); ENMT3 -54,1 → -53,6 (-1%)

**Valor de mercado (R$)**: FASA3 252,2 mi → 132,0 mi (-48%); MAPT4 2,0 mi → 2,7 mi (32%); AZEV3 1,57 bi → 1,28 bi (-19%); PMAM3 843,5 mi → 717,0 mi (-15%); HBOR3 147,2 mi → 167,3 mi (14%); IGTI3 6,39 bi → 7,21 bi (13%); RSID3 34,5 mi → 38,9 mi (13%); MOVI3 3,43 bi → 3,00 bi (-13%)

## Peneira FIIs

Universo: 576 antes, 576 depois (576 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 576 | 0,0% | 29 | 0 |
| Liquidez diária (R$) | 356 | 0,7% | 37 | 13 |
| Volatilidade 1 ano (%) | 322 | 0,2% | 10 | 1 |
| Maior queda 1 ano (%) | 348 | 0,0% | 5 | 2 |
| DY 12 meses (%) | 382 | 4,0% | 161 | 19 |
| P/VP | 468 | 0,2% | 28 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 202 | -4,9% | 18,3% | 136 |
| 2 meses so dias com negocio | 202 | -3,9% | 18,2% | 135 |
| 21 pregoes | 202 | -4,5% | 17,2% | 139 |
| 42 pregoes | 202 | 0,3% | 0,7% | 9 |
| 63 pregoes | 202 | -7,8% | 9,1% | 89 |

### O que muda no resultado do método

Ranqueados: 61 antes, 62 depois. Entraram 1, saíram 0, continuaram 61.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| FAED11 | Liquidez média diária R$ 0,19 mi abaixo de R$ 0,5 mi | 2º (tijolo) |

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | CPTS11 | JSAF11 |
| 2 | PSEC11 | PSEC11 |
| 3 | JSAF11 | CPTS11 |
| 4 | BCIA11 | BTHF11 |
| 5 | BTHF11 | BCIA11 |
| 6 | HFOF11 | HFOF11 |
| 7 | KFOF11 | KFOF11 |
| 8 | GARE11 | RINV11 |
| 9 | RINV11 | GARE11 |
| 10 | SNEL11 | SNEL11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SEED11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | VCJR11 | HABT11 |
| 2 | HABT11 | VCJR11 |
| 3 | RZAK11 | RZAK11 |
| 4 | RBRR11 | RBRR11 |
| 5 | VGIP11 | VGIP11 |
| 6 | RECR11 | VRTA11 |
| 7 | HSAF11 | RECR11 |
| 8 | VRTA11 | VGIR11 |
| 9 | VGIR11 | RBRY11 |
| 10 | RBRY11 | HSAF11 |
| 11 | PORD11 | BTCI11 |
| 12 | BTCI11 | PORD11 |
| 13 | CLIN11 | CLIN11 |
| 14 | XPCI11 | XPCI11 |
| 15 | ICRI11 | ICRI11 |
| 16 | KNIP11 | HGCR11 |
| 17 | HGCR11 | KNIP11 |
| 18 | KNHY11 | KNHY11 |
| 19 | HREC11 | HREC11 |
| 20 | MCCI11 | KNUQ11 (novo) |

**Top 20 tijolo**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | GTWR11 | FAED11 (novo) |
| 3 | TVRI11 | GTWR11 |
| 4 | JSRE11 | JSRE11 |
| 5 | HGRE11 | TVRI11 |
| 6 | RCRB11 | HGRE11 |
| 7 | VILG11 | RCRB11 |
| 8 | FATN11 | VILG11 |
| 9 | RBRP11 | RBRP11 |
| 10 | TJKB11 | FATN11 |
| 11 | HGRU11 | TJKB11 |
| 12 | BRCO11 | KNHF11 |
| 13 | CPSH11 | LVBI11 |
| 14 | LVBI11 | HGRU11 |
| 15 | KNHF11 | BRCO11 |
| 16 | HGBS11 | XPLG11 |
| 17 | PMLL11 | CPSH11 |
| 18 | XPLG11 | HGBS11 |
| 19 | HGLG11 | PMLL11 |
| 20 | KNRI11 | KNRI11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: RBDS11 1,50 → 1,75 (17%); KNRE11 0,19 → 0,16 (-16%); VRTM11 5,96 → 5,18 (-13%); APTO11 5,40 → 6,06 (12%); RENV11 5,28 → 5,92 (12%); WPLZ11 48,00 → 43,01 (-10%); BICE11 405,21 → 365,00 (-10%); CNES11 1,64 → 1,48 (-10%)

**Liquidez diária (R$)**: FAED11 193.529 → 879.923 (355%); PMRL11 3.932 → 7.873 (100%); PRSN11 3 → 0 (-100%); LRDI11 2.048 → 582 (-72%); ZAGH11 433.608 → 130.183 (-70%); PNPR11 508.958 → 699.433 (37%); LAFI11 819 → 544 (-34%); BFCC11 8 → 5 (-33%)

**Volatilidade 1 ano (%)**: VRTM11 19,8 → 24,2 (22%); BRCR11 22,5 → 24,1 (7%); FIIB11 12,0 → 12,9 (7%); APTO11 30,9 → 33,1 (7%); MANA11 14,0 → 14,7 (5%); RURA11 14,5 → 15,3 (5%); SNME11 17,0 → 17,9 (5%); KNHF11 14,3 → 15,0 (5%)

**Maior queda 1 ano (%)**: GFDL11 -0,1 → -0,3 (343%); WPLZ11 -18,6 → -22,9 (23%); BICE11 -55,6 → -59,4 (7%); SMRE11 -30,1 → -28,1 (-6%); KNRE11 -54,0 → -56,8 (5%); IAGR11 -24,8 → -25,6 (3%); RZZR11 -12,6 → -12,2 (-3%); XPCM11 -30,0 → -30,6 (2%)

**DY 12 meses (%)**: IRDM11 2,14 → 0,00 (-100%); BBFI11 99,06 → 0,00 (-100%); HYPI11 62,84 → 0,63 (-99%); LAFI11 5,33 → 2,52 (-53%); VVMR11 0,51 → 0,26 (-50%); IAAG11 3,89 → 2,01 (-48%); VGII11 7,81 → 5,18 (-34%); RBFF11 2,83 → 1,88 (-34%)

**P/VP**: RBDS11 0,06 → 0,07 (17%); KNRE11 0,56 → 0,47 (-16%); VRTM11 0,65 → 0,57 (-13%); APTO11 0,71 → 0,79 (12%); RENV11 0,37 → 0,41 (12%); WPLZ11 0,88 → 0,79 (-10%); BICE11 0,52 → 0,47 (-10%); CNES11 0,26 → 0,23 (-10%)

