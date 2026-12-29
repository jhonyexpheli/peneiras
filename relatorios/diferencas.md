# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-29 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-24 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,25 | 2026-12-23 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 33 | 1 |
| Liquidez diária (R$) | 372 | 2,1% | 78 | 10 |
| Volatilidade 1 ano (%) | 396 | 0,1% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 6 | 2 |
| Valor de mercado (R$) | 582 | 0,1% | 33 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 238 | 5,3% | 10,7% | 123 |
| 2 meses so dias com negocio | 238 | 5,3% | 10,7% | 123 |
| 21 pregoes | 238 | -1,7% | 2,2% | 7 |
| 42 pregoes | 238 | 22,2% | 23,3% | 191 |
| 63 pregoes | 238 | 37,4% | 38,2% | 212 |

### O que muda no resultado do método

Ranqueados: 105 antes, 105 depois. Entraram 1, saíram 1, continuaram 104.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| DIRR3 | Volatilidade de 48.3% a.a. entre os 20% mais voláteis (corte em 48.1%) | 24º  |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| BEEF3 | 83º  | Volatilidade de 48.2% a.a. entre os 20% mais voláteis (corte em 47.5%) |

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | VIVA3 | VIVA3 |
| 7 | GMAT3 | BMGB4 |
| 8 | JHSF3 | GMAT3 |
| 9 | FESA4 | FESA4 |
| 10 | BMGB4 | JHSF3 |
| 11 | ALOS3 | ABCB4 |
| 12 | VULC3 | ALOS3 |
| 13 | BLAU3 | VULC3 |
| 14 | GOAU4 | BLAU3 |
| 15 | ABCB4 | GOAU4 |
| 16 | GGBR4 | SYNE3 |
| 17 | SYNE3 | GGBR4 |
| 18 | VALE3 | VALE3 |
| 19 | BBDC4 | POMO4 (novo) |
| 20 | WIZC3 | BBDC4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: OSXB3 0,28 → 0,19 (-32%); AZEV3 17,22 → 13,80 (-20%); MOVI3 6,37 → 5,50 (-14%); MGLU3 8,96 → 10,07 (12%); BDLL3 4,50 → 5,00 (11%); AZEV4 0,76 → 0,68 (-11%); PCAR3 3,83 → 4,19 (9%); SOND6 77,00 → 70,00 (-9%)

**Liquidez diária (R$)**: SOND6 1.119 → 3.620 (224%); SOND5 752 → 1.881 (150%); EQPA7 31 → 0 (-100%); EQPA5 33 → 0 (-100%); CEGR3 2.645 → 907 (-66%); OSXB3 1.290 → 1.729 (34%); COCE3 1.345 → 1.779 (32%); MGEL4 6.866 → 9.035 (32%)

**Volatilidade 1 ano (%)**: GGPS3 43,6 → 40,6 (-7%); DIRR3 48,3 → 46,2 (-4%); MELK3 45,3 → 43,5 (-4%); COCE5 27,6 → 28,7 (4%); NEXP3 44,7 → 45,6 (2%); MOVI3 75,1 → 76,5 (2%); RCSL4 117,5 → 115,5 (-2%); AZEV3 124,7 → 126,7 (2%)

**Maior queda 1 ano (%)**: CGRA3 -37,0 → -28,2 (-24%); CGRA4 -35,9 → -27,4 (-24%); BALM3 -35,9 → -29,5 (-18%); BALM4 -46,0 → -38,2 (-17%); NEXP3 -49,2 → -52,8 (7%); ALPA3 -38,1 → -40,1 (5%); ALPA4 -46,5 → -48,8 (5%); OSXB3 -87,7 → -91,6 (5%)

**Valor de mercado (R$)**: OSXB3 881.451 → 598.127 (-32%); AZEV3 1,92 bi → 1,53 bi (-20%); MOVI3 2,71 bi → 2,34 bi (-14%); MGLU3 6,95 bi → 7,81 bi (12%); BDLL3 5,7 mi → 6,3 mi (11%); AZEV4 84,5 mi → 75,6 mi (-11%); PCAR3 1,89 bi → 2,06 bi (9%); SOND6 137,8 mi → 125,3 mi (-9%)

## Peneira FIIs

Universo: 581 antes, 582 depois (580 em comum; só na base nova: IVCI11, LSII11; só na base antiga: ).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 580 | 0,0% | 9 | 0 |
| Liquidez diária (R$) | 353 | 1,0% | 41 | 12 |
| Volatilidade 1 ano (%) | 315 | 0,1% | 0 | 0 |
| Maior queda 1 ano (%) | 344 | 0,0% | 3 | 0 |
| DY 12 meses (%) | 383 | 0,4% | 35 | 7 |
| P/VP | 466 | 0,1% | 8 | 0 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 193 | -4,5% | 7,3% | 62 |
| 2 meses so dias com negocio | 193 | -4,4% | 7,4% | 67 |
| 21 pregoes | 193 | -9,4% | 15,8% | 127 |
| 42 pregoes | 193 | -0,5% | 1,0% | 2 |
| 63 pregoes | 193 | -2,7% | 9,4% | 93 |

### O que muda no resultado do método

Ranqueados: 60 antes, 59 depois. Entraram 1, saíram 2, continuaram 58.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| HABT11 | Volatilidade de 21.0% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.4%) | 1º (papel) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| HSAF11 | 2º (papel) | Liquidez média diária R$ 0,49 mi abaixo de R$ 0,5 mi |
| BCIA11 | 7º (fof) | Liquidez média diária R$ 0,49 mi abaixo de R$ 0,5 mi |

**Top 14 fof**: 13 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | JSAF11 | PSEC11 |
| 2 | PSEC11 | JSAF11 |
| 3 | CPTS11 | CPTS11 |
| 4 | BTHF11 | BTHF11 |
| 5 | XPSF11 | XPSF11 |
| 6 | HFOF11 | HFOF11 |
| 7 | BCIA11 | GARE11 |
| 8 | GARE11 | KFOF11 |
| 9 | KFOF11 | RINV11 |
| 10 | RINV11 | SNEL11 |
| 11 | SNEL11 | HGBL11 |
| 12 | HGBL11 | RZLC11 |
| 13 | RZLC11 | SNME11 |
| 14 | SNME11 |  |

**Top 20 papel**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | RZAK11 | HABT11 (novo) |
| 2 | HSAF11 | RZAK11 |
| 3 | VRTA11 | VGIR11 |
| 4 | IRIM11 | VRTA11 |
| 5 | VGIR11 | IRIM11 |
| 6 | PORD11 | BTCI11 |
| 7 | RBRY11 | PORD11 |
| 8 | BTCI11 | RBRY11 |
| 9 | CLIN11 | CLIN11 |
| 10 | KCRE11 | KCRE11 |
| 11 | XPCI11 | XPCI11 |
| 12 | HGCR11 | HGCR11 |
| 13 | HREC11 | HREC11 |
| 14 | KNHY11 | KNIP11 |
| 15 | KNIP11 | KNHY11 |
| 16 | MCCI11 | MCCI11 |
| 17 | KNSC11 | MXRF11 |
| 18 | KNUQ11 | KNSC11 |
| 19 | MXRF11 | AFHI11 |
| 20 | AFHI11 | KNUQ11 |

**Top 20 tijolo**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | TVRI11 |
| 5 | JSRE11 | JSRE11 |
| 6 | RCRB11 | RCRB11 |
| 7 | RBRP11 | RBRP11 |
| 8 | FATN11 | FATN11 |
| 9 | PLAG11 | PLAG11 |
| 10 | VILG11 | VILG11 |
| 11 | AJFI11 | AJFI11 |
| 12 | XPLG11 | XPLG11 |
| 13 | TJKB11 | TJKB11 |
| 14 | BRCO11 | BRCO11 |
| 15 | KNHF11 | KNHF11 |
| 16 | CPSH11 | CPSH11 |
| 17 | LVBI11 | LVBI11 |
| 18 | HGRE11 | HGRE11 |
| 19 | HGRU11 | HGBS11 (novo) |
| 20 | PMLL11 | HGRU11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: CXTL11 384,39 → 350,01 (-9%); CYLD11 120,00 → 130,00 (8%); FZDA11 108,55 → 100,24 (-8%); DPRO11 4,68 → 5,02 (7%); SCPF11 2,73 → 2,54 (-7%); HOFC11 31,31 → 29,21 (-7%); KNRE11 0,15 → 0,16 (7%); TELM11 9,60 → 9,01 (-6%)

**Liquidez diária (R$)**: PDBM11 1.160 → 2.639 (127%); AURB11 59.230 → 130.657 (121%); LRDI11 444 → 917 (106%); EBTA11 0 → 1 (100%); FZDB11 235 → 83 (-65%); OIAG11 237.752 → 343.437 (44%); PMFO11 17.028 → 10.111 (-41%); OCRE11 1.990 → 1.309 (-34%)

**Volatilidade 1 ano (%)**: ZAVI11 23,1 → 22,1 (-4%); JFLL11 22,4 → 23,2 (3%); TELM11 24,4 → 25,2 (3%); EMET11 74,2 → 71,8 (-3%); HUCG11 68,6 → 66,8 (-3%); GRWA11 26,2 → 25,6 (-2%); NEXG11 25,9 → 25,4 (-2%); EGAF11 16,9 → 17,2 (2%)

**Maior queda 1 ano (%)**: HBCR11 -7,6 → -8,8 (16%); TELM11 -11,2 → -12,5 (12%); HOSI11 -20,8 → -22,5 (8%); RECM11 -38,5 → -39,7 (3%); TJKB11 -11,0 → -10,7 (-3%); DAYM11 -14,9 → -15,2 (2%); RBIR11 -36,3 → -36,5 (1%); FVPQ11 -49,8 → -49,5 (-1%)

**DY 12 meses (%)**: PCIP11 15,26 → 6,73 (-56%); IVBP11 1,91 → 2,76 (44%); BTSI11 8,95 → 12,63 (41%); SNME11 3,27 → 4,30 (31%); EXES11 16,61 → 12,34 (-26%); CYLD11 24,78 → 30,89 (25%); VVRI11 3,04 → 3,68 (21%); BCIA11 12,95 → 15,51 (20%)

**P/VP**: CXTL11 0,90 → 0,82 (-9%); CYLD11 1,09 → 1,18 (8%); FZDA11 1,15 → 1,06 (-8%); DPRO11 0,50 → 0,54 (7%); HOFC11 0,54 → 0,51 (-7%); KNRE11 0,44 → 0,47 (7%); TELM11 0,91 → 0,85 (-6%); JFLL11 0,40 → 0,43 (6%)

