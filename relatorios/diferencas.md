# Quadro de diferenças: fontes oficiais × base atual

Gerado pelo robô do GitHub Actions a cada execução do coletor. Não é recomendação de investimento.

## Indicadores de referência

| Indicador | Valor | Data | Fonte |
|---|---|---|---|
| Selic meta (% a.a.) | 13,75 | 2026-12-17 | Banco Central, SGS série 432 |
| CDI (% a.a.) | 13,65 | 2026-12-15 | Banco Central, SGS série 4389 |
| IPCA 12 meses (%) | 4,82 | 2026-11-01 | Banco Central, SGS série 13522 |
| NTN-B, juro real (% a.a.) | 7,31 | 2026-12-15 | Tesouro Transparente, preços e taxas do Tesouro Direto |

## Peneira de Valor (ações)

Universo: 617 antes, 617 depois (617 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 579 | 0,1% | 26 | 1 |
| Liquidez diária (R$) | 373 | 2,3% | 108 | 19 |
| Volatilidade 1 ano (%) | 396 | 0,0% | 1 | 0 |
| Maior queda 1 ano (%) | 401 | 0,0% | 2 | 1 |
| Valor de mercado (R$) | 582 | 0,1% | 26 | 1 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 21 pregões nas ações.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 245 | 2,3% | 7,1% | 92 |
| 2 meses so dias com negocio | 245 | 2,3% | 7,1% | 91 |
| 21 pregoes | 245 | -1,0% | 2,0% | 10 |
| 42 pregoes | 245 | 25,5% | 26,0% | 203 |
| 63 pregoes | 245 | 30,5% | 31,9% | 210 |

### O que muda no resultado do método

Ranqueados: 107 antes, 107 depois. Entraram 0, saíram 0, continuaram 107.

**Top 20**: 19 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | BRSR6 | BRSR6 |
| 2 | LREN3 | LREN3 |
| 3 | ALLD3 | ALLD3 |
| 4 | VLID3 | BMGB4 |
| 5 | MDIA3 | MDIA3 |
| 6 | DEXP3 | VLID3 |
| 7 | BMGB4 | DEXP3 |
| 8 | VIVA3 | GMAT3 |
| 9 | FESA4 | VIVA3 |
| 10 | BBDC4 | FESA4 |
| 11 | GMAT3 | JHSF3 |
| 12 | JHSF3 | ALOS3 |
| 13 | ALOS3 | GOAU4 |
| 14 | GOAU4 | VULC3 |
| 15 | VULC3 | ABCB4 (novo) |
| 16 | GGBR4 | GGBR4 |
| 17 | SYNE3 | SYNE3 |
| 18 | BRBI11 | BLAU3 |
| 19 | VALE3 | BBDC4 |
| 20 | BLAU3 | BRBI11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: ONCO3 0,35 → 0,44 (26%); RAPT3 5,58 → 4,50 (-19%); AZEV4 0,87 → 0,72 (-17%); DTCY3 1,75 → 2,00 (14%); AMER3 3,47 → 3,91 (13%); TEND3 14,67 → 16,42 (12%); PATI4 35,45 → 31,47 (-11%); IGTI4 9,51 → 10,50 (10%)

**Liquidez diária (R$)**: GEPA3 481 → 1.108 (130%); SOND5 1.905 → 0 (-100%); IGTI3 91.845 → 175.958 (92%); PATI4 338 → 632 (87%); HOOT4 6.974 → 11.977 (72%); DTCY3 77 → 125 (62%); TXRX3 57 → 31 (-46%); BDLL4 1.088 → 658 (-39%)

**Volatilidade 1 ano (%)**: RAPT3 39,3 → 44,7 (14%); MNPR3 42,4 → 40,6 (-4%); TEND3 57,8 → 58,9 (2%); CGAS5 20,0 → 20,4 (2%); ONCO3 126,1 → 128,3 (2%); RCSL3 82,6 → 81,2 (-2%); AZEV4 109,5 → 111,1 (1%); ENGI3 38,3 → 38,8 (1%)

**Maior queda 1 ano (%)**: RAPT3 -49,1 → -59,0 (20%); CGAS3 -17,1 → -19,7 (15%); UNIP3 -35,0 → -36,5 (4%); UNIP5 -38,4 → -40,1 (4%); UNIP6 -39,9 → -40,9 (2%); CRPG5 -66,4 → -67,8 (2%); BIOM3 -46,4 → -45,6 (-2%); SYNE3 -52,0 → -52,9 (2%)

**Valor de mercado (R$)**: ONCO3 397,3 mi → 499,4 mi (26%); RAPT3 1,95 bi → 1,57 bi (-19%); AZEV4 96,8 mi → 80,1 mi (-17%); DTCY3 45,4 mi → 51,9 mi (14%); AMER3 694,9 mi → 783,0 mi (13%); TEND3 1,80 bi → 2,01 bi (12%); PATI4 683,9 mi → 607,1 mi (-11%); IGTI4 6,44 bi → 7,11 bi (10%)

## Peneira FIIs

Universo: 580 antes, 580 depois (580 em comum).

### Campos que vieram da fonte nova

Variação relativa entre a base atual e a nova, nos ativos com o campo preenchido nas duas.

| Campo | Comparados | Diferença mediana | Acima de 5% | Acima de 20% |
|---|---|---|---|---|
| Preço (R$) | 580 | 0,0% | 18 | 2 |
| Liquidez diária (R$) | 357 | 1,2% | 53 | 13 |
| Volatilidade 1 ano (%) | 316 | 0,1% | 4 | 1 |
| Maior queda 1 ano (%) | 345 | 0,0% | 18 | 5 |
| DY 12 meses (%) | 383 | 0,3% | 16 | 3 |
| P/VP | 469 | 0,1% | 16 | 2 |

### Qual medida de liquidez da B3 bate com a fonte antiga

Ativos com liquidez antiga acima de R$ 100 mil. Em todas as janelas, pregão sem negócio conta zero. A peneira usa a janela do arquivo de critérios: 42 pregões nos FIIs.

| Janela | Ativos | Diferença mediana | Diferença mediana (absoluta) | Acima de 10% |
|---|---|---|---|---|
| 2 meses | 197 | -4,4% | 9,9% | 95 |
| 2 meses so dias com negocio | 197 | -4,3% | 10,0% | 98 |
| 21 pregoes | 197 | -9,9% | 15,7% | 142 |
| 42 pregoes | 197 | -0,0% | 1,2% | 10 |
| 63 pregoes | 197 | -2,8% | 8,6% | 89 |

### O que muda no resultado do método

Ranqueados: 61 antes, 61 depois. Entraram 1, saíram 1, continuaram 60.

**Entraram no ranking**

| Ativo | Antes saía por | Posição agora |
|---|---|---|
| PCIP11 | Volatilidade de 21.4% a.a., entre os 20% mais voláteis do grupo papel (corte em 20.6%) | 4º (papel) |

**Saíram do ranking**

| Ativo | Posição antes | Motivo agora |
|---|---|---|
| RECR11 | 3º (papel) | Volatilidade de 27.7% a.a., entre os 20% mais voláteis do grupo papel (corte em 21.4%) |

**Top 14 fof**: 14 de 14 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | PSEC11 | PSEC11 |
| 2 | CPTS11 | JSAF11 |
| 3 | JSAF11 | CPTS11 |
| 4 | HFOF11 | BTHF11 |
| 5 | BTHF11 | HFOF11 |
| 6 | BCIA11 | BCIA11 |
| 7 | KFOF11 | KFOF11 |
| 8 | GARE11 | GARE11 |
| 9 | SNEL11 | SNEL11 |
| 10 | RINV11 | RINV11 |
| 11 | HGBL11 | HGBL11 |
| 12 | RZLC11 | RZLC11 |
| 13 | SEED11 | SEED11 |
| 14 | SNME11 | SNME11 |

**Top 20 papel**: 18 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | HABT11 | HABT11 |
| 2 | RZAK11 | RZAK11 |
| 3 | RECR11 | VGIP11 |
| 4 | VGIP11 | PCIP11 (novo) |
| 5 | VGIR11 | VGIR11 |
| 6 | VRTA11 | VRTA11 |
| 7 | RBRY11 | RBRY11 |
| 8 | PORD11 | BTCI11 |
| 9 | BTCI11 | PORD11 |
| 10 | CLIN11 | KCRE11 |
| 11 | KCRE11 | CLIN11 |
| 12 | XPCI11 | XPCI11 |
| 13 | ICRI11 | ICRI11 |
| 14 | HGCR11 | HGCR11 |
| 15 | MCCI11 | MCCI11 |
| 16 | KNIP11 | KNIP11 |
| 17 | KNHY11 | KNSC11 |
| 18 | KNSC11 | KNHY11 |
| 19 | HREC11 | KNUQ11 |
| 20 | KNUQ11 | MXRF11 (novo) |

**Top 20 tijolo**: 20 de 20 continuam.

| # | Antes | Depois |
|---|---|---|
| 1 | FAED11 | FAED11 |
| 2 | BRCR11 | BRCR11 |
| 3 | GTWR11 | GTWR11 |
| 4 | TVRI11 | TVRI11 |
| 5 | JSRE11 | JSRE11 |
| 6 | HGRE11 | HGRE11 |
| 7 | RCRB11 | RCRB11 |
| 8 | RBRP11 | RBRP11 |
| 9 | FATN11 | FATN11 |
| 10 | VILG11 | XPLG11 |
| 11 | AJFI11 | VILG11 |
| 12 | CPSH11 | CPSH11 |
| 13 | KNHF11 | KNHF11 |
| 14 | HGRU11 | AJFI11 |
| 15 | BRCO11 | HGRU11 |
| 16 | XPLG11 | TJKB11 |
| 17 | TJKB11 | HGBS11 |
| 18 | HGBS11 | BRCO11 |
| 19 | LVBI11 | LVBI11 |
| 20 | PMLL11 | PMLL11 |

### Maiores diferenças por campo

Para conferir na fonte: o valor antigo, o novo e a variação.

**Preço (R$)**: SEQR11 54,70 → 37,00 (-32%); DAMA11 4,07 → 5,10 (25%); RECR11 62,61 → 51,71 (-17%); KOPA11 181,38 → 160,11 (-12%); URHF11 52,50 → 58,29 (11%); PRSV11 25,07 → 27,63 (10%); RECD11 6,09 → 5,57 (-9%); VVRI11 7,07 → 6,51 (-8%)

**Liquidez diária (R$)**: BICE11 64 → 9.690 (15.001%); LSOP11 19.526 → 42.266 (116%); NEWL11 148.628 → 314.147 (111%); STRY11 333.823 → 0 (-100%); VHFA11 23.876 → 2.418 (-90%); MCLO11 171.125 → 81.611 (-52%); IBCR11 68.305 → 34.617 (-49%); RECM11 80.324 → 110.647 (38%)

**Volatilidade 1 ano (%)**: RECR11 20,1 → 27,7 (38%); SNEL11 15,2 → 16,2 (7%); XPLG11 16,2 → 17,2 (6%); DAMA11 67,9 → 71,5 (5%); URHF11 33,6 → 35,1 (4%); KOPA11 40,2 → 42,0 (4%); RZZR11 17,5 → 16,7 (-4%); FPAB11 52,6 → 50,8 (-3%)

**Maior queda 1 ano (%)**: SEQR11 -11,0 → -34,3 (212%); RECR11 -25,1 → -38,1 (52%); HAAA11 -11,7 → -16,7 (43%); XPLG11 -18,8 → -23,1 (23%); BLOG11 -40,1 → -31,0 (-23%); SNCI11 -16,7 → -19,4 (16%); SNEL11 -26,1 → -30,1 (16%); FLRP11 -12,5 → -14,0 (13%)

**DY 12 meses (%)**: SEQR11 12,89 → 19,05 (48%); RECR11 17,25 → 20,89 (21%); DAMA11 13,57 → 10,83 (-20%); URHF11 22,53 → 20,30 (-10%); RECD11 14,99 → 16,39 (9%); VVRI11 2,69 → 2,92 (9%); OCRE11 6,75 → 7,29 (8%); CYLD11 26,76 → 24,78 (-7%)

**P/VP**: SEQR11 0,56 → 0,38 (-32%); DAMA11 0,62 → 0,77 (25%); RECR11 0,71 → 0,59 (-17%); KOPA11 0,18 → 0,16 (-12%); URHF11 0,54 → 0,60 (11%); PRSV11 0,28 → 0,31 (10%); VVRI11 0,91 → 0,84 (-8%); OCRE11 0,51 → 0,47 (-7%)

