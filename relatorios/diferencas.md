# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-22 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-18 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,23 | 2026-12-18 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 27 | 3 |
| Liquidez diária (R$) | 373 | 2,2% | 78 | 17 |
| Volatilidade 1 ano (%) | 396 | 0,0% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 4 | 0 |
| Valor de mercado (R$) | 582 | 0,1% | 26 | 3 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 243 | 3,5% | 8,0% | 101 |
| 2 meses so dias com negocio | 243 | 3,5% | 8,0% | 101 |
| 21 pregoes | 243 | -1,7% | 2,1% | 7 |
| 42 pregoes | 243 | 22,8% | 23,8% | 200 |
| 63 pregoes | 243 | 32,7% | 33,2% | 206 |

### O que muda no resultado do método

Ranqueados: 106 antes, 105 depois. Entraram 0, saíram 1, continuaram 105.

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| ROMI3 | 78º  | Liquidez média diária R$ 1 mi abaixo de R$ 1 mi |

**Top 20**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | MDIA3 | MDIA3 |
| 5 | VLID3 | VLID3 |
| 6 | BMGB4 | BMGB4 |
| 7 | VIVA3 | VIVA3 |
| 8 | FESA4 | FESA4 |
| 9 | ABCB4 | JHSF3 |
| 10 | JHSF3 | GMAT3 |
| 11 | GMAT3 | ALOS3 |
| 12 | ALOS3 | ABCB4 |
| 13 | VULC3 | BLAU3 |
| 14 | BLAU3 | VULC3 |
| 15 | GOAU4 | GOAU4 |
| 16 | GGBR4 | GGBR4 |
| 17 | SYNE3 | SYNE3 |
| 18 | BRBI11 | BRBI11 |
| 19 | VALE3 | VALE3 |
| 20 | POMO4 | POMO4 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: OSXB3 1,62 → 1,00 (-38%); AZEV3 10,82 → 14,25 (32%); RCSL3 1,40 → 1,70 (21%); WDCN3 2,10 → 2,50 (19%); MRSA5B 43,46 → 49,79 (15%); CRPG5 6,60 → 7,30 (11%); CSNA3 2,77 → 3,06 (10%); IGTI3 2,97 → 3,28 (10%)

**Liquidez diária (R$)**: WDCN3 37.765 → 1,6 mi (4.132%); TXRX3 31 → 62 (100%); BSLI4 371 → 0 (-100%); BSLI3 477 → 0 (-100%); AMBP3 6.425 → 0 (-100%); OSXB3 643 → 928 (44%); ESTR4 431 → 269 (-38%); PEAB3 1.744 → 1.111 (-36%)

**Volatilidade 1 ano (%)**: WDCN3 46,7 → 49,9 (7%); EALT4 30,6 → 31,8 (4%); IGTI3 43,3 → 44,4 (2%); RCSL3 80,7 → 82,6 (2%); AERI3 39,5 → 38,7 (-2%); RSUL4 33,7 → 33,1 (-2%); CRPG5 55,1 → 56,1 (2%); RECV3 38,1 → 38,7 (2%)

**Maior queda 1 ano (%)**: TRIS3 -57,1 → -48,9 (-14%); BIOM3 -44,6 → -39,4 (-12%); SYNE3 -52,6 → -49,5 (-6%); RAPT3 -59,9 → -63,4 (6%); VITT3 -49,4 → -48,5 (-2%); SCAR3 -36,5 → -36,9 (1%); INEP3 -67,1 → -67,9 (1%); VIVR3 -59,4 → -58,8 (-1%)

**Valor de mercado (R$)**: OSXB3 5,1 mi → 3,1 mi (-38%); AZEV3 1,20 bi → 1,58 bi (32%); RCSL3 44,6 mi → 54,1 mi (21%); WDCN3 133,3 mi → 158,7 mi (19%); MRSA5B 16,63 bi → 19,05 bi (15%); CRPG5 258,7 mi → 286,2 mi (11%); CSNA3 3,67 bi → 4,06 bi (10%); IGTI3 6,30 bi → 6,96 bi (10%)

## Peneira FIIs

Universo: 581 antes, 581 depois (581 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 581 | 0,0% | 15 | 0 |
| Liquidez diária (R$) | 358 | 1,0% | 50 | 16 |
| Volatilidade 1 ano (%) | 317 | 0,2% | 3 | 0 |
| Maior queda 1 ano (%) | 345 | 0,0% | 5 | 3 |
| DY 12 meses (%) | 383 | 0,4% | 14 | 2 |
| P/VP | 468 | 0,6% | 33 | 7 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 197 | -3,9% | 8,2% | 81 |
| 2 meses so dias com negocio | 197 | -3,7% | 8,6% | 87 |
| 21 pregoes | 197 | -7,8% | 15,0% | 131 |
| 42 pregoes | 197 | 0,1% | 1,0% | 9 |
| 63 pregoes | 197 | -2,8% | 7,8% | 85 |

### O que muda no resultado do método

Ranqueados: 60 antes, 61 depois. Entraram 3, saíram 2, continuaram 58.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| HSAF11 | Liquidez média diária R$ 0,49 mi abaixo de R$ 0,5 mi | 3º (papel) |
| XPSF11 | Liquidez média diária R$ 0,45 mi abaixo de R$ 0,5 mi | 5º (fof) |
| PLAG11 | Liquidez média diária R$ 0,16 mi abaixo de R$ 0,5 mi | 10º (tijolo) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| HABT11 | 1º (papel) | Volatilidade de 20.8% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.3%) |
| ICRI11 | 12º (papel) | Volatilidade de 20.8% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.3%) |

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | JSAF11 | CPTS11 |
| 3 | CPTS11 | JSAF11 |
| 4 | BTHF11 | BTHF11 |
| 5 | HFOF11 | XPSF11 (novo) |
| 6 | BCIA11 | HFOF11 |
| 7 | KFOF11 | KFOF11 |
| 8 | GARE11 | BCIA11 |
| 9 | SNEL11 | GARE11 |
| 10 | RINV11 | RINV11 |
| 11 | HGBL11 | SNEL11 |
| 12 | RZLC11 | HGBL11 |
| 13 | SEED11 | RZLC11 |
| 14 | SNME11 | SEED11 |
| 15 |  | SNME11 |

**Top 20 papel**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | RZAK11 |
| 2 | RZAK11 | VRTA11 |
| 3 | VRTA11 | HSAF11 (novo) |
| 4 | VGIR11 | IRIM11 |
| 5 | IRIM11 | VGIR11 |
| 6 | PORD11 | BTCI11 |
| 7 | BTCI11 | PORD11 |
| 8 | RBRY11 | RBRY11 |
| 9 | KCRE11 | CLIN11 |
| 10 | CLIN11 | KCRE11 |
| 11 | XPCI11 | XPCI11 |
| 12 | ICRI11 | HGCR11 |
| 13 | HGCR11 | HREC11 |
| 14 | MCCI11 | KNIP11 |
| 15 | KNHY11 | KNSC11 |
| 16 | KNSC11 | MCCI11 |
| 17 | KNIP11 | KNHY11 |
| 18 | HREC11 | MXRF11 |
| 19 | KNUQ11 | KNUQ11 |
| 20 | MXRF11 | AFHI11 (novo) |

**Top 20 tijolo**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | JSRE11 | JSRE11 |
| 5 | HGRE11 | TVRI11 |
| 6 | TVRI11 | RCRB11 |
| 7 | RBRP11 | RBRP11 |
| 8 | RCRB11 | FATN11 |
| 9 | FATN11 | VILG11 |
| 10 | XPLG11 | PLAG11 (novo) |
| 11 | VILG11 | AJFI11 |
| 12 | HGRU11 | XPLG11 |
| 13 | AJFI11 | TJKB11 |
| 14 | CPSH11 | HGRE11 |
| 15 | KNHF11 | KNHF11 |
| 16 | TJKB11 | CPSH11 |
| 17 | BRCO11 | HGRU11 |
| 18 | HGBS11 | BRCO11 |
| 19 | LVBI11 | LVBI11 |
| 20 | PMLL11 | HGBS11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: VVRI11 6,73 → 5,50 (-18%); RSPD11 650,00 → 595,00 (-8%); MCCI11 82,63 → 88,78 (7%); HAAA11 53,99 → 50,00 (-7%); ITRI11 64,42 → 68,93 (7%); RBRP11 43,65 → 46,58 (7%); ICRI11 78,82 → 83,97 (7%); HUSC11 94,00 → 100,00 (6%)

**Liquidez diária (R$)**: BRIP11 672 → 2.358 (251%);  25 → 84 (236%); PLAG11 159.153 → 516.728 (225%); PDBM11 183 → 572 (212%); BINR11 22 → 44 (100%); PNDL11 11.032 → 0 (-100%); SCPF11 954 → 1.619 (70%); HJCT11 6 → 9 (50%)

**Volatilidade 1 ano (%)**: MCCI11 14,7 → 16,4 (11%); KNSC11 13,4 → 14,2 (6%); ICRI11 19,8 → 20,8 (5%); KNHY11 13,5 → 14,2 (5%); ITRI11 22,7 → 23,7 (4%); KNRI11 19,4 → 20,1 (4%); RBRP11 23,5 → 24,4 (4%); GAME11 19,0 → 19,8 (4%)

**Maior queda 1 ano (%)**: LSOI11 -2,0 → -3,8 (87%); JASC11 -16,5 → -11,0 (-33%); VVRI11 -36,3 → -46,2 (27%); RSPD11 -31,0 → -33,9 (9%); RBRL11 -30,8 → -33,2 (8%); BBFO11 -23,5 → -24,6 (5%); IBBP11 -40,0 → -41,9 (5%); BIME11 -41,6 → -43,3 (4%)

**DY 12 meses (%)**: VGII11 5,18 → 12,32 (138%); VVRI11 2,82 → 3,45 (22%); RSPD11 14,36 → 15,69 (9%); HAAA11 1,02 → 1,10 (8%); MCCI11 14,52 → 13,52 (-7%); ITRI11 15,99 → 14,94 (-7%); RBRP11 10,42 → 9,77 (-6%); ICRI11 15,80 → 14,83 (-6%)

**P/VP**: HIRE11 0,00 → 1,00 (99.723%); HILG11 1,22 → 9,11 (646%); KEVE11 2,79 → 4,94 (77%); PATL11 202,59 → 96,32 (-52%); GCOI11 1,02 → 1,45 (43%); VCJR11 0,66 → 0,87 (31%); CFII11 2,91 → 2,14 (-26%); VVRI11 0,87 → 0,71 (-18%)

