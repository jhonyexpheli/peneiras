# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-15 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-14 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | – | – | HTTPSConnectionPool(host='www.tesourotransparente.gov.br', port=443): Max retries exceeded with url: /ckan/dataset/df56aa42-484a-4a59-8184-7676580c81e3/resource/796d2059-14e9-44e3-80c9-2d9e30b405c1/do |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 21 | 0 |
| Liquidez diária (R$) | 375 | 2,4% | 103 | 23 |
| Volatilidade 1 ano (%) | 396 | 0,2% | 0 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 9 | 0 |
| Valor de mercado (R$) | 582 | 0,1% | 20 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 246 | 0,1% | 6,4% | 81 |
| 2 meses so dias com negocio | 246 | 0,1% | 6,4% | 81 |
| 21 pregoes | 246 | -1,6% | 2,4% | 10 |
| 42 pregoes | 246 | 21,9% | 23,3% | 185 |
| 63 pregoes | 246 | 26,5% | 27,6% | 205 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 0, saíram 0, continuaram 107.

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | BMGB4 | BMGB4 |
| 6 | VLID3 | VLID3 |
| 7 | DEXP3 | DEXP3 |
| 8 | VIVA3 | VIVA3 |
| 9 | GMAT3 | FESA4 |
| 10 | FESA4 | GMAT3 |
| 11 | JHSF3 | ALOS3 |
| 12 | ALOS3 | JHSF3 |
| 13 | BLAU3 | BBDC4 |
| 14 | GOAU4 | GOAU4 |
| 15 | ABCB4 | BLAU3 |
| 16 | VULC3 | GGBR4 |
| 17 | BBDC4 | VULC3 |
| 18 | BRBI11 | SYNE3 |
| 19 | GGBR4 | BRBI11 |
| 20 | SYNE3 | VALE3 (novo) |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: PMAM3 0,13 → 0,11 (-15%); NUTR3 2,92 → 2,49 (-15%); AGXY3 0,17 → 0,15 (-12%); HAPV3 5,95 → 5,42 (-9%); EALT3 9,91 → 10,72 (8%); HAGA4 1,62 → 1,75 (8%); TCSA3 5,95 → 6,39 (7%); BHIA3 0,60 → 0,64 (7%)

**Liquidez diária (R$)**: PEAB3 633 → 1.269 (100%); USIM6 26 → 0 (-100%); RPAD5 748 → 1.376 (84%); GSHP3 423 → 775 (83%); RPAD3 543 → 107 (-80%); CASN3 262 → 66 (-75%); UCAS3 79.452 → 32.117 (-60%); DOHL4 3.063 → 4.829 (58%)

**Volatilidade 1 ano (%)**: SEER3 53,5 → 51,0 (-5%); ALOS3 30,7 → 29,5 (-4%); MULT3 33,6 → 32,3 (-4%); HYPE3 33,7 → 32,6 (-3%); IGTI11 34,4 → 33,3 (-3%); PGMN3 56,5 → 54,8 (-3%); PNVL3 39,3 → 38,3 (-2%); YDUQ3 51,8 → 50,6 (-2%)

**Maior queda 1 ano (%)**: CALI3 -14,8 → -17,4 (18%); PEAB4 -20,1 → -23,3 (16%); EKTR4 -17,1 → -19,0 (11%); KLBN3 -31,4 → -34,2 (9%); BRAP3 -33,0 → -35,6 (8%); MNPR3 -30,5 → -28,2 (-8%); BRAP4 -38,2 → -41,0 (7%); KLBN4 -32,1 → -34,2 (7%)

**Valor de mercado (R$)**: PMAM3 548,3 mi → 463,9 mi (-15%); NUTR3 38,7 mi → 33,0 mi (-15%); AGXY3 3,4 mi → 3,0 mi (-12%); HAPV3 2,99 bi → 2,72 bi (-9%); EALT3 217,7 mi → 235,5 mi (8%); HAGA4 22,2 mi → 23,9 mi (8%); TCSA3 43,8 mi → 47,0 mi (7%); BHIA3 608,3 mi → 648,8 mi (7%)

## Peneira FIIs

Universo: 657 antes, 658 depois (657 em comum; só na base nova: TSNC11).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 657 | 0,4% | 23 | 0 |
| Liquidez diária (R$) | 615 | 0,8% | 75 | 13 |
| Volatilidade 1 ano (%) | 531 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 597 | 0,0% | 24 | 4 |
| DY 12 meses (%) | 301 | 0,7% | 59 | 23 |
| P/VP | 374 | 0,4% | 20 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 376 | -3,9% | 12,7% | 219 |
| 2 meses so dias com negocio | 376 | -3,2% | 12,8% | 220 |
| 21 pregoes | 376 | -7,7% | 17,4% | 265 |
| 42 pregoes | 376 | -0,2% | 0,9% | 11 |
| 63 pregoes | 376 | -6,1% | 9,9% | 184 |

### O que muda no resultado do método

Ranqueados: 60 antes, 60 depois. Entraram 0, saíram 0, continuaram 60.

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | JSAF11 |
| 2 | CPTS11 | CPTS11 |
| 3 | HFOF11 | HFOF11 |
| 4 | KFOF11 | BCIA11 |
| 5 | BCIA11 | RBRX11 |
| 6 | RBRX11 | KFOF11 |
| 7 | BTHF11 | BTHF11 |
| 8 | SNEL11 | GARE11 |
| 9 | GARE11 | SNEL11 |
| 10 | HGBL11 | HGBL11 |
| 11 | SEED11 | SEED11 |
| 12 | RINV11 | RINV11 |
| 13 | RZLC11 | RZLC11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RECR11 | RECR11 |
| 3 | VRTA11 | VRTA11 |
| 4 | HSAF11 | HSAF11 |
| 5 | RZAK11 | RZAK11 |
| 6 | PORD11 | PORD11 |
| 7 | CYCR11 | CYCR11 |
| 8 | KCRE11 | KCRE11 |
| 9 | VGIR11 | VGIR11 |
| 10 | BTCI11 | BTCI11 |
| 11 | ICRI11 | RBRY11 |
| 12 | RBRY11 | ICRI11 |
| 13 | XPCI11 | XPCI11 |
| 14 | KNIP11 | HGCR11 |
| 15 | HGCR11 | CLIN11 |
| 16 | CLIN11 | KNIP11 |
| 17 | KNHY11 | KNHY11 |
| 18 | KNSC11 | KNSC11 |
| 19 | KNUQ11 | MCCI11 (novo) |
| 20 | HREC11 | KNUQ11 |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRCR11 | BRCR11 |
| 2 | FAED11 | FAED11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | JSRE11 |
| 5 | HGRE11 | HGRE11 |
| 6 | RCRB11 | RCRB11 |
| 7 | VILG11 | VILG11 |
| 8 | RBRP11 | FATN11 |
| 9 | FATN11 | RBRP11 |
| 10 | AJFI11 | CPSH11 |
| 11 | CPSH11 | KNHF11 |
| 12 | KNHF11 | BRCO11 |
| 13 | HGRU11 | AJFI11 |
| 14 | BRCO11 | HGRU11 |
| 15 | LVBI11 | TJKB11 |
| 16 | HGBS11 | XPLG11 |
| 17 | TJKB11 | HGBS11 |
| 18 | XPLG11 | LVBI11 |
| 19 | HGLG11 | KNRI11 |
| 20 | KNRI11 | HGLG11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: KFEN11 850,00 → 1.000,00 (18%); NEWU11 100,00 → 114,97 (15%); CARE11 6,92 → 6,00 (-13%); VVRI11 7,50 → 6,51 (-13%); PRSV11 28,49 → 25,06 (-12%); PLRI11 5,73 → 5,11 (-11%); BSLT11 64,00 → 70,00 (9%); TRNT11 115,99 → 106,14 (-8%)

**Liquidez diária (R$)**: CYLD11 20 → 163 (714%); GFDL11 7.079 → 30.658 (333%); HJCT11 66 → 6 (-91%); BTHI11 177.063 → 333.028 (88%); ZAGH11 129.298 → 224.518 (74%); LAFI11 346 → 166 (-52%); OBRA11 99.329 → 51.797 (-48%); XDIV11 259 → 376 (45%)

**Volatilidade 1 ano (%)**: NEWU11 26,9 → 30,2 (12%); GCDL11 1,9 → 1,8 (-5%); GCRI11 19,1 → 19,9 (4%); NEXG11 27,9 → 27,1 (-3%); GLPF11 5,0 → 5,2 (3%); SMAB11 27,6 → 26,8 (-3%); MCCI11 14,1 → 14,5 (3%); APTO11 34,0 → 34,9 (3%)

**Maior queda 1 ano (%)**: HYPL11 -5,3 → -9,1 (72%); HCST11 -36,6 → -25,0 (-32%); TRNT11 -20,6 → -26,7 (30%); GCRI11 -17,4 → -22,0 (26%); MCCI11 -11,7 → -13,8 (18%); OLEO11 -15,4 → -17,3 (13%); FAED11 -10,0 → -11,2 (12%); VIGT11 -24,2 → -27,0 (12%)

**DY 12 meses (%)**: CNES11 0,73 → 0,17 (-77%); NMKS11 0,10 → 0,03 (-69%); EDGA11 0,63 → 0,22 (-65%); EXES11 2,27 → 0,97 (-57%); GCRI11 2,76 → 1,29 (-53%); CEOC11 2,35 → 1,15 (-51%); FCFL11 1,53 → 0,76 (-50%); BMLC11 1,45 → 0,73 (-50%)

**P/VP**: RBRR11 0,68 → 0,89 (32%); TRNT11 0,68 → 0,55 (-20%); KFEN11 0,90 → 1,06 (18%); NEWU11 1,07 → 1,23 (15%); CARE11 0,20 → 0,17 (-14%); PRSV11 0,32 → 0,28 (-12%); VVCO11 0,81 → 0,90 (12%); PLRI11 0,50 → 0,44 (-11%)

